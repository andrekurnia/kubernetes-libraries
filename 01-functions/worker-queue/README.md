# Worker / Queue Consumer — Kubernetes Library Template

Background worker that pulls jobs from a queue (no inbound traffic, so no
Service). Demonstrates graceful shutdown — the part most worker deployments
get wrong.

All manifests live in [manifests.yaml](manifests.yaml).

---

## When to use

- Celery / Sidekiq / Bull / Kafka consumer / any "pull and process" workload.
- You need horizontal scaling by adding replicas (or with KEDA based on queue
  depth).

## What's inside

| Resource | Name | Purpose |
|---|---|---|
| Namespace | `worker` | Isolation |
| ConfigMap | `worker-config` | Queue URL, log level |
| Deployment | `worker` | 2 replicas, no Service |

Key settings:

- **No Service** — workers never receive requests; the Deployment alone is
  enough. Prometheus scraping still works via pod annotations if needed.
- `terminationGracePeriodSeconds: 30` + SIGTERM trap — the pod gets 30s to
  finish the in-flight job after Kubernetes sends SIGTERM. Set this to slightly
  more than your longest job.
- `maxUnavailable: 1`, `maxSurge: 1` — old workers drain while new ones start.
- Config injected via `envFrom` → edit the ConfigMap + `rollout restart`.

## Deploy

```bash
kubectl apply -f manifests.yaml
kubectl rollout status deployment/worker -n worker
```

## Verify

```bash
kubectl get deployment,pods -n worker
kubectl logs -n worker deployment/worker --tail=20
```

Expect a `processing job...` line every ~5 seconds per pod.

Prove graceful shutdown works:

```bash
kubectl delete pod -n worker -l app=worker --wait=false
# logs should show: SIGTERM received, finishing current job
```

## Customize

Replace the demo command with your real worker image/command, e.g.:

```yaml
image: myregistry/worker:1.0.0
command: ["celery", "-A", "app", "worker", "--loglevel=info"]
```

- **Long-running jobs**: raise `terminationGracePeriodSeconds` to match; make
  the app handle SIGTERM (stop fetching, finish current job, exit 0).
- **Queue-depth autoscaling**: with KEDA, attach a ScaledObject on your queue
  metric instead of a static replica count.
- **No probes by default**: workers have no HTTP endpoint. If your worker
  exposes a metrics/health port, add an `httpGet` liveness probe; otherwise a
  `exec` probe checking the process is enough.
- **Secrets**: follow the same `secretRef` pattern as `api-service`.

## Debug

```bash
kubectl logs -n worker deployment/worker -f
kubectl exec -it -n worker deployment/worker -- sh
kubectl get events -n worker --sort-by=.lastTimestamp
```

## Clean up

```bash
kubectl delete -f manifests.yaml
```
