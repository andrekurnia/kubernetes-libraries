# Advanced: Graceful Shutdown (preStop + SIGTERM handling)

Every pod dies eventually — rollouts, scale-downs, node drains, evictions.
With defaults, a container gets `SIGTERM` and is force-killed (`SIGKILL`) 30
seconds later. If the app is still mid-request or never handles `SIGTERM`, the
request fails. This template makes the shutdown sequence explicit and
observable.

All manifests live in [manifests.yaml](manifests.yaml).

---

## The termination sequence

When a pod is deleted (rollout, scale down, `kubectl delete pod`, node drain):

1. **API server marks the pod `Terminating`.** In parallel it is removed from
   Service endpoints — but that propagates asynchronously to kube-proxy,
   ingress controllers and load balancers (usually fast, not instant).
2. **kubelet runs `preStop`** (if defined) — here `sleep 5`, during which the
   app keeps running and can still finish requests that were routed to it
   before the endpoint update landed.
3. **kubelet sends `SIGTERM`** to the container's main process (PID 1) once
   preStop completes.
4. **The app handles `SIGTERM`** — stops accepting new work, finishes in-flight
   work, exits 0. In this template the trap logs, sleeps 3s ("in-flight work"),
   then exits.
5. **If the process is still alive when `terminationGracePeriodSeconds`
   expires, kubelet sends `SIGKILL`.**

```
t=0s   Terminating + endpoint removal start (async)
       preStop: sleep 5 .......................... running, draining traffic
t=5s   SIGTERM -> trap runs -> 3s of in-flight work
t=8s   exit 0 -> container stops -> pod deleted   (22s of the 30s budget unused)
t=30s  hard deadline: SIGKILL for anything still running
```

The grace period covers **preStop + SIGTERM handling combined**, so leave
enough headroom: `terminationGracePeriodSeconds > preStop + slowest request`.

## What's inside

| Field | Value | Why |
|---|---|---|
| `terminationGracePeriodSeconds` | 30 | Total budget before SIGKILL |
| `lifecycle.preStop` | `sleep 5` | Keeps the app serving while endpoints propagate |
| Shell `trap ... TERM` | logs + 3s work + exit 0 | Simulates an app that drains in-flight work |
| `replicas` | 2 | Keeps a pod serving while the other terminates |

Key point: **PID 1 must handle signals.** A shell script only runs traps if
the shell itself is PID 1 (which it is here, `sh -c '...'`) and the signal
arrives while it's not blocked in an untrappable syscall; common images
(nginx, node, gunicorn, Spring Boot) have built-in `SIGTERM` handling. If your
entrypoint is a wrapper script that `exec`s nothing, signals may never reach
the app — use `exec` or `tini`/`dumb-init`.

## 1. Deploy

```bash
kubectl apply -f manifests.yaml
kubectl -n drain rollout status deployment/graceful --timeout=60s
kubectl -n drain get pods
kubectl -n drain logs deployment/graceful --prefix | grep started
```

## 2. Observe a graceful termination

Pick one pod, follow its logs, and delete it:

```bash
POD=$(kubectl -n drain get pods -l app=graceful -o jsonpath='{.items[0].metadata.name}')
kubectl -n drain logs -f "$POD" &
sleep 1
kubectl -n drain delete pod "$POD"
wait
```

Expected output (a new pod is created by the ReplicaSet afterwards):

```
started on graceful-6f7c... at 10:00:00
SIGTERM received at 10:00:05, finishing in-flight work
exiting cleanly at 10:00:08
```

Read the timestamps: the **5 second gap** before `SIGTERM received` is the
preStop; the **3 second gap** to `exiting cleanly` is the in-flight work.
The pod disappeared *before* the 30s grace period — no `SIGKILL`.

Contrast with what a non-handling app would show: no `SIGTERM...` lines at
all; the pod would sit `Terminating` for the full 30s and then be killed.

## 3. What this protects

- **During rolling updates** (`kubectl rollout restart deployment/graceful -n drain`):
  old pods spend 5s still serving traffic after being marked terminating, then
  drain cleanly; the Service keeps routing to the other ready pod meanwhile.
- **During node drains** (`kubectl drain --ignore-daemonsets`): same sequence
  per pod; evictions respect `terminationGracePeriodSeconds`.
- **Slow uploads / long requests**: set `terminationGracePeriodSeconds` above
  your longest request, and have the app stop accepting new connections on
  `SIGTERM` (e.g. a readiness gate flipped to unhealthy) while finishing
  existing ones.

## 4. Customize

- **nginx**: don't rely on default SIGTERM fast shutdown; use the classic
  preStop:

  ```yaml
  lifecycle:
    preStop:
      exec:
        command: ["/bin/sh", "-c", "nginx -s quit"]  # graceful worker drain
  ```

  Keep `terminationGracePeriodSeconds` above the longest request; the
  `nginx -s quit` drains then exits, then kubelet sends SIGTERM/waits.
- **Add an endpoint-propagation delay only when needed**: 5s sleep suits most
  in-cluster setups; if an external load balancer is slow to deregister,
  raise it (measure it; every second is added to every rollout).
- **Spring Boot / Java**: `server.shutdown=graceful` +
  `spring.lifecycle.timeout-per-shutdown-phase=20s`; set grace to match.
- **Node.js**: `process.on('SIGTERM', () => server.close(() => process.exit(0)))`;
  make sure the image's entrypoint is `exec node ...` or uses `node` directly.
- **Python**: gunicorn/uvicorn handle SIGTERM by draining; avoid bare
  `python app.py` unless you register a signal handler.
- **Consumers / queues**: stop fetching new messages on SIGTERM and finish the
  current one — see `../../01-functions/worker-queue/`.
- **StatefulSet**: same mechanics, but pods restart in reverse ordinal order
  during rollouts; a slow/blocked preStop delays the whole rollout.
- **Debugging force**: `kubectl delete pod <p> --force --grace-period=0`
  **skips** preStop and SIGTERM entirely (immediate SIGKILL) — this is not
  graceful, use it only to remove wedged pods.

## 5. Debug

```bash
kubectl -n drain get pods
kubectl -n drain describe pod -l app=graceful | grep -A3 -E 'Termination|State|Last State'
kubectl -n drain get events --sort-by=.lastTimestamp | tail -10
```

- Pod stuck `Terminating` for the full grace period -> app ignores SIGTERM
  (bad PID 1/wrapper) or preStop is hanging; `kubectl logs` the pod right
  after deletion (old container logs are gone once the pod is removed).
- `SIGTERM received` never logged -> the trap isn't in PID 1; check the
  `command`/`args` (use `sh -c` with `exec` for the real app).
- Kill takes 30s even with the trap -> check the trap actually calls `exit`
  (busybox sh keeps running the main loop otherwise).
- preStop itself is capped by the grace period; a preStop longer than
  `terminationGracePeriodSeconds` gets SIGKILLed mid-way.

## 6. Clean up

```bash
kubectl delete -f manifests.yaml
```
