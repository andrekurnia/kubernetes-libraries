# 01 — Functions (building blocks by workload purpose)

One template per Kubernetes workload pattern. Each answers a single question —
*"what kind of work does this thing do?"* — and is the smallest complete,
production-shaped example of it. These are the building blocks the use-case
templates in `02-use-cases/` are assembled from.

| Folder | Function | Kubernetes object | Teaches |
|---|---|---|---|
| [web-static/](web-static/README.md) | Serve static files | Deployment | ConfigMap content, hardened non-root nginx, probes, rolling update |
| [api-service/](api-service/README.md) | HTTP API / backend | Deployment | Service, Ingress + TLS, HPA, PDB, ConfigMap + Secret wiring |
| [worker-queue/](worker-queue/README.md) | Background queue consumer | Deployment (no Service) | Graceful shutdown on SIGTERM, long-running job patterns |
| [cronjob/](cronjob/README.md) | Scheduled task | CronJob | Schedule, concurrency policy, history limits, timezone |
| [job-migration/](job-migration/README.md) | One-shot task | Job | Retries, deadlines, TTL cleanup, CI gate with `kubectl wait` |
| [statefulset-db/](statefulset-db/README.md) | Stateful data service | StatefulSet | Headless Service, volumeClaimTemplates, persistence checks |
| [daemonset-agent/](daemonset-agent/README.md) | Node-level agent | DaemonSet | hostNetwork, hostPath mounts, tolerating all taints |
| [sidecar-proxy/](sidecar-proxy/README.md) | Helper container beside an app | Deployment (2 containers) | Shared localhost, shared volumes, per-container settings |

## Quick chooser

- Receives requests from users/services -> `web-static` or `api-service`
- Pulls work from a queue, serves nothing -> `worker-queue`
- Runs on a clock, then exits -> `cronjob`
- Runs once, then exits -> `job-migration`
- Owns disk data, stable identity -> `statefulset-db`
- Must run on every node -> `daemonset-agent`
- Adds a helper container to another container -> `sidecar-proxy`

## Using them

Every folder is self-contained (own Namespace, demo images that run on any
cluster) and follows the same README structure: **What's inside -> Deploy ->
Verify -> Customize -> Debug -> Clean up**.

```bash
cd <folder>
kubectl apply -f manifests.yaml
kubectl rollout status <kind>/<name> -n <namespace>
kubectl delete -f manifests.yaml
```
