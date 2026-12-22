# Advanced: HPA Behavior Tuning (fast scale-up, slow scale-down)

The HorizontalPodAutoscaler scales replicas from metrics. The `behavior` block
is what makes it feel right in production: **react fast to load, come back
down slowly**. This template burns CPU intentionally so you can watch a
2 -> 6 scale-up, then turn the load off and watch a controlled 1-pod-per-minute
scale-down.

All manifests live in [manifests.yaml](manifests.yaml).

---

## How HPA decides

```
 every 15s:  usage% = avg CPU usage / CPU request        (per pod, averaged)
 desired    = ceil(currentReplicas * usage% / target%)   (target = 50 here)
 clamp to [minReplicas, maxReplicas]  -> then apply behavior policies
```

- **Utilization is relative to `requests`, not `limits`.** A pod with request
  `100m` and limit `300m` that pegs its limit shows **300%** — not 100%.
- **`requests` are mandatory.** Without a CPU request, utilization is
  `<unknown>` and the HPA cannot scale on CPU.
- **10% tolerance**: if the computed ratio is within ~10% of target, no action.
- **`behavior` shapes the steps** after the math:
  - `scaleUp.stabilizationWindowSeconds: 0` — use the highest recommendation
    right away (no waiting); `selectPolicy: Max` picks the policy that allows
    the *most* change; `Percent 100/15s` = may double quickly, `Pods 2/15s` =
    may add 2 pods per 15s. Both are allowed; the most permissive wins.
  - `scaleDown.stabilizationWindowSeconds: 300` — ignore any lower
    recommendation for 5 minutes (the highest recommendation seen during the
    window wins), so a brief dip doesn't cause flapping; then `Pods 1/60s`
    removes one pod at a time, a minute apart.
  - `selectPolicy` can be `Max` (most change allowed), `Min` (fewest), or
    `Disabled` (ignore this direction's policies entirely — e.g. scale up
    freely but never scale down automatically).

In this template: each burning pod uses its full `300m` limit against a
`100m` request -> **300%** utilization vs a 50% target -> the HPA wants 12
replicas -> clamped to **maxReplicas 6**. `Percent 100/15s` doubles 2 -> 4,
then the cap is reached. All 6 pods stay pegged (300m each), so the HPA holds
at 6 until the load is removed.

## What's inside

| Resource | Purpose |
|---|---|
| Deployment `loadwork` | 2 replicas; `BURN=on` spins CPU in a tight loop, `BURN=off` idles |
| HPA `loadwork` (`autoscaling/v2`) | CPU 50% target, 2..6 replicas, aggressive up / gentle down `behavior` |
| requests / limits | `100m`/`300m` CPU, `32Mi`/`64Mi` memory — requests are what the % is computed against |

## Prerequisites

- **metrics-server** running in the cluster, otherwise `kubectl top` and the
  HPA show `<unknown>`:

  ```bash
  kubectl top pods -n kube-system | grep metrics-server
  # if missing:
  #   minikube: minikube addons enable metrics-server
  #   kind:     kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
  #             (on kind you may also need --kubelet-insecure-tls in the Deployment args)
  #   most cloud clusters: already installed
  ```

- Free CPU capacity for 6 small pods (600m requests, 1.8 cores of limits).

## 1. Deploy

```bash
kubectl apply -f manifests.yaml
kubectl -n hpa rollout status deployment/loadwork --timeout=60s
```

## 2. Watch the scale-up (2 -> 6)

```bash
kubectl -n hpa get hpa loadwork -w
```

In a second terminal, watch the pods and their actual usage:

```bash
kubectl -n hpa get pods -w
kubectl top pods -n hpa
# NAME                         CPU(cores)   MEMORY(bytes)
# loadwork-...                 299m          ~1-3Mi    <- 300m against 100m request = 300%
```

Expected HPA output (first column is current / desired replicas):

```
NAME       REFERENCE             TARGETS    MINPODS   MAXPODS   REPLICAS
loadwork   Deployment/loadwork   300%/50%   2         6         2
loadwork   Deployment/loadwork   300%/50%   2         6         4
loadwork   Deployment/loadwork   300%/50%   2         6         6
```

The jump 2 -> 4 -> 6 happens in roughly 30-60 seconds: `Percent 100/15s` lets
it double each 15s cycle, then `maxReplicas` stops it. Leave `Ctrl-C` on the
watch when done.

## 3. Watch the scale-down (6 -> 2, slowly)

Remove the load by switching the env var — this rolls the pods and the new
ones run the `idle mode` branch at ~0 CPU:

```bash
kubectl -n hpa set env deployment/loadwork BURN=off
kubectl -n hpa rollout status deployment/loadwork --timeout=120s
kubectl -n hpa get hpa loadwork -w
```

Now observe the deliberate slowness:

- On the next metric cycle the HPA reports `0%/50%` and desired drops to `2`,
  but **`REPLICAS` stays at 6 for ~5 minutes** — scaleDown
  `stabilizationWindowSeconds: 300` holds the highest recommendation seen in
  that window.
- After the window, `Pods 1/60s` removes **one pod per minute**: 6 -> 5 -> 4
  -> 3 -> 2 over roughly the next 4 minutes.

Total time from `BURN=off` to 2 replicas: ~9 minutes. That is intentional:
brief load dips never cause unnecessary restarts, and the cluster drains
capacity in small steps.

> In a hurry to reset the demo? `kubectl -n hpa scale deployment/loadwork --replicas=2`
> works, but remember the HPA owns the replica count while it exists and will
> reconcile it; or set `BURN=on` again and watch it scale back up quickly.

## 4. Customize

- **Tune the policies for your app**:
  - fast bursty APIs: `scaleUp: {stabilizationWindowSeconds: 0, selectPolicy: Max, policies: [{type: Percent, value: 100, periodSeconds: 15}, {type: Pods, value: 4, periodSeconds: 60}]}` —
    double every 15s, and in any case at most 4 pods added per minute.
  - cost-sensitive: `scaleDown: {stabilizationWindowSeconds: 600, selectPolicy: Min, policies: [{type: Pods, value: 1, periodSeconds: 120}]}`
    — 10-minute memory of high recommendations, slow drain.
  - never scale down: set `scaleDown: {selectPolicy: Disabled}`.
- **Add a memory metric**: add another `Resource` metric for `memory` — but
  be careful: most runtimes don't release memory, so memory-based HPA scales
  up and never down. Prefer CPU + custom metrics (queue depth, RPS) for
  scaling decisions.
- **Custom / external metrics**: install **Prometheus Adapter** (exposes
  Prometheus queries as `custom`/`external` metrics for HPA) or **KEDA**,
  which wraps HPA and adds queue/event-driven scalers *and scale-to-zero*
  — see `../keda-queue-autoscaling/`.
- **HPA cannot scale to zero**: `minReplicas` must be >= 1. Use KEDA
  `minReplicaCount: 0` if you need it.
- **Don't fight the HPA**: once it owns `scaleTargetRef`, `spec.replicas` in
  Git is only the initial value; with GitOps/Argo CD, configure the
  `ignoreDifferences` for `spec.replicas` (see `../gitops-argocd/`) or don't
  manage `replicas` there.
- **Capacity must exist**: HPA scales the Deployment; the scheduler still
  needs nodes with free requests. Pair with a **Cluster Autoscaler** (cloud
  node pools, Karpenter) so pods Pending due to capacity can trigger new nodes.
- **Protect availability**: add a PDB (see `../ha-scheduling/`) so scale-down
  and drains don't take all replicas; add graceful shutdown
  (`../graceful-shutdown/`) so removed pods finish in-flight requests.

## 5. Debug

```bash
kubectl -n hpa describe hpa loadwork
kubectl -n hpa get hpa loadwork -o yaml | sed -n '/status:/,$p'
kubectl -n hpa top pods
kubectl -n kube-system logs deployment/metrics-server --tail=20
```

- `TARGETS <unknown>/50%` in HPA -> metrics-server missing/not Ready, or the
  Deployment lacks `resources.requests.cpu`. Check the HPA events in
  `describe` (`unable to get resource metric ...`).
- HPA shows `ScalingActive False` with `FailedGetResourceMetric` ->
  same cause: metrics pipeline. `kubectl top pods -n hpa` is the quickest
  smoke test.
- Utilization looks wrong (e.g. `5%/50%` while `top` shows 300m) -> the
  request isn't what you think; utilization = usage / **request** of each pod,
  averaged over all pods of the Deployment.
- Replicas don't go up -> already at `maxReplicas`, or pods are Pending
  (insufficient CPU on nodes) — `kubectl -n hpa get pods -o wide` and
  `describe pod`.
- Replicas don't come down -> expected for 5 minutes after load stops
  (stabilization window), then 1 pod/min; check `behavior.scaleDown`.
- Scale-up is slower than expected -> every change is gated by the HPA loop
  (~15s) plus pod scheduling/readiness; and a new pod must report metrics
  before it counts.

## 6. Clean up

```bash
kubectl delete -f manifests.yaml
```
