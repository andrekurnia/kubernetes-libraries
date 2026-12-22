# Advanced: Debugging Without a Shell (Ephemeral Containers)

Modern images are often minimal on purpose — distroless, `scratch`, static Go
binaries — and have no shell, no `ls`, no `curl`. When one of those pods
misbehaves, `kubectl exec` fails. **Ephemeral containers** (via `kubectl debug`)
let you attach a temporary debug container to a running pod — sharing its
network (and optionally process) namespace — without restarting or rebuilding
the image.

Manifest: [manifests.yaml](manifests.yaml) — a deliberately shell-less
`hashicorp/http-echo` pod and its Service.

---

## How it works

```
 Pod web (http-echo image: no shell, no exec)
   |
   +-- ephemeral container (busybox)   <- added at runtime by `kubectl debug`
         shares the pod network namespace  -> localhost:8080 reaches the app
         --target=web shares process ns    -> ps shows the app process
         has its own root filesystem       -> YOUR debug tools, not the app's
```

An ephemeral container is appended to the pod's `ephemeralContainers` list
(PATCH `pods/ephemeralcontainers`). It runs inside the existing pod, cannot be
removed or restarted, and dies with the pod. Three `kubectl debug` modes:

| Mode | Command shape | Use it for |
|---|---|---|
| **Attach ephemeral container** | `kubectl debug -it <pod> --image=<tools> --target=<container>` | Inspect a *running* pod: network, processes, config |
| **Copy the pod** | `kubectl debug -it <pod> --copy-to=<name> --image=<tools> -- sh` | Replace the image/entrypoint (CrashLoopBackOff, need a shell as the entrypoint) |
| **Node debugger** | `kubectl debug node/<node> -it --image=<tools>` | Look at the node's filesystem/logs via `/host` |

## What's inside

| Resource | Purpose |
|---|---|
| Deployment `web` | `hashicorp/http-echo:0.2.3` (scratch-based, no shell) echoing "hello from web" on :8080 |
| Service `web` | :80 -> :8080, so you can prove the app itself is healthy |

## Prerequisites

- Kubernetes >= 1.25 (ephemeral containers are stable).
- `kubectl` able to PATCH `pods/ephemeralcontainers` in the namespace (your
  admin user usually can; CI service accounts often cannot).
- The debug image (e.g. `busybox:1.36`) must be pullable by the node.

## 1. Deploy and confirm the app is fine

```bash
kubectl apply -f manifests.yaml
kubectl -n debug rollout status deployment/web --timeout=60s

kubectl -n debug port-forward service/web 8080:80
# second terminal:
curl -s http://localhost:8080
# -> hello from web      (Ctrl-C the port-forward afterwards)
```

## 2. Try `exec` — it fails

```bash
kubectl -n debug exec deploy/web -- sh
# error: Internal error occurred: error executing command in container:
#   ... exec: "sh": executable file not found in $PATH
```

The container is running fine; there is simply no shell in the image. (The
exact wording depends on the container runtime.)

## 3. Attach an ephemeral debug container

```bash
POD=$(kubectl -n debug get pods -l app=web -o jsonpath='{.items[0].metadata.name}')
kubectl debug -it -n debug "$POD" --image=busybox:1.36 --target=web
```

You land in a `busybox` shell inside the pod's namespaces. Try:

```sh
# shared network namespace: localhost is the app pod's loopback
wget -qO- http://localhost:8080
# -> hello from web

# shared process namespace with --target=web: you see the app's processes
ps
# -> PID 1 is the http-echo process ... (details depend on the image)

# BUT the filesystem is busybox's own, not the app's
ls /
# -> busybox rootfs; the app's files are not here (unless you inspect /proc/1/root)
ls /proc/1/root
```

Type `exit` to end the session. The ephemeral container stays in the pod spec
as a terminated entry; the original pod was never restarted:

```bash
kubectl -n debug get "$POD" -o jsonpath='{.spec.ephemeralContainers[*].name}'; echo
# debugger-xxxxx
kubectl -n debug get pods -l app=web      # still 1/1 Running, same pod name
```

## 4. Copy the pod with a different entrypoint

When the app container is crashing or you need the pod's *image filesystem*
with a shell, create a copy (new pod, same spec) with a debugging image and a
shell command:

```bash
kubectl debug -it -n debug "$POD" --copy-to=web-debugger --image=busybox:1.36 -- sh
```

You are now in a **separate pod** (`web-debugger`) that inherits the spec
(volumes, labels) but runs `busybox` with `sh`. It does not share namespaces
with the original, so `localhost:8080` is not the app here — use this mode to
inspect mounted volumes or reproduce startup errors with the same config. The
original pod is untouched.

```bash
# in another terminal while the copy exists
kubectl -n debug get pods
```

Delete the copy when done (it keeps the `app: web` label, so don't leave it
around):

```bash
kubectl -n debug delete pod web-debugger
```

## 5. Debug a node

```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[0].metadata.name}')
kubectl debug "node/$NODE" -it --image=busybox:1.36 -- sh
```

Inside, the node's root filesystem is mounted at `/host` and the container
runs with host namespaces (network, PID):

```sh
ls /host/var/log
chroot /host                     # host shell if the node has one (not Windows)
# crictl ps / journalctl / df -h — whatever the node provides
exit
```

This creates a pod named `node-debugger-<node>-xxxxx` in your current
namespace that is **not** auto-deleted:

```bash
kubectl get pods -A | grep node-debugger
kubectl delete pod node-debugger-<node>-xxxxx
```

## 6. Customize

- **Pick a better toolbox image**: `busybox` for shell/wget/ps; `nicolaka/netshoot`
  for `curl`, `dig`, `tcpdump`, `nslookup`, `ss`, `ip` — the standard network
  debugging image; `alpine` + install tools, or a distroless-debug image
  matching your app's runtime.
- **`--target` matters**: without it the ephemeral container gets its own
  process namespace (you still share networking). With `--target=<container>`
  you see that container's processes (`ps`, `/proc/<pid>/...`) — names must
  match the app container name (`web` here; in multi-container pods choose).
- **Targeting a workload directly**: newer `kubectl` versions accept a
  workload like `kubectl debug -it deploy/web ...` and operate on its pod(s).
  The `POD=...` form above works on every version that supports `kubectl debug`
  and is never wrong.
- **Ephemeral container limits**: it has its own filesystem and cannot define
  ports, readiness/liveness probes, or resource requests/limits; it cannot be
  removed or restarted — a hung debug container can only be fixed by deleting
  the pod (or using `--copy-to` for a throwaway pod instead).
- **Ephemeral container has no app data**: to read files the app sees, use
  `/proc/1/root/...` in the debug container (root of the target's mount
  namespace) or debug copies that mount the same volumes. Bind to `localhost`
  for the app's ports.
- **Automation / alternatives**: commit debug pods as YAML for repeatable
  triage; `kubectl debug --profile=sysadmin` for a privileged debug pod;
  `kubectl debug --copy-to` with the same volumes plus `restartPolicy: Never`
  is a common data-inspection trick.

## 7. Debug the debugger

```bash
kubectl -n debug describe pods -l app=web | tail -30
kubectl -n debug get events --sort-by=.lastTimestamp | tail -10
```

- `forbidden` / `cannot patch pods/ephemeralcontainers` -> your RBAC user
  lacks permission; ask an admin or use an admin kubeconfig.
- `container web not found in pod` -> `--target` must be the exact container
  name from `kubectl get pod <pod> -o jsonpath='{.spec.containers[*].name}'`.
- `ephemeral container ... image pull` errors -> the node can't pull the debug
  image (air-gapped cluster: mirror the image into your registry).
- Pod in `CrashLoopBackOff` or already Completed -> attaching an ephemeral
  container may fail or show no app processes; use the `--copy-to` + `-- sh`
  mode (step 4) to inspect its filesystem with the crashing entrypoint out of
  the way.
- `kubectl debug node/...` pod stuck Pending -> nodes need the debug image
  pullable and enough room; check `kubectl describe pod node-debugger-...`.

## 8. Clean up

```bash
kubectl delete -f manifests.yaml
kubectl -n debug delete pod web-debugger --ignore-not-found
kubectl get pods -A | grep node-debugger    # delete any node debugger pod you left behind
```
