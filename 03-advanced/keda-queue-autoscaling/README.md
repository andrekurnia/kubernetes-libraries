# Advanced: Event-Driven Autoscaling with KEDA (scale on queue depth)

A plain HorizontalPodAutoscaler only reacts to CPU/memory. Real workers need
to scale on **queue length**. KEDA (Kubernetes Event-driven Autoscaling)
bridges external metrics like Redis lists, RabbitMQ, Kafka, SQS, Prometheus —
and can even scale to zero.

This template scales a worker Deployment based on the length of a Redis list:
**1 replica per 5 queued jobs** (up to 10).

All manifests live in [manifests.yaml](manifests.yaml).

---

## Prerequisite: install KEDA (once per cluster)

The `ScaledObject` kind is a KEDA CRD — `kubectl apply` fails without KEDA:

```bash
helm repo add kedacore https://kedacore.github.io/charts
helm repo update
helm install keda kedacore/keda --namespace keda --create-namespace

kubectl get pods -n keda                 # keda-operator + keda-operator-metrics-apiserver Running
kubectl get crd scaledobjects.keda.sh    # exists
```

No Helm? Install the release manifest from the KEDA GitHub releases page
(`kubectl apply -f keda-<version>.yaml`) instead.

Check before deploying this template:

```bash
kubectl get crd scaledobjects.keda.sh
```

## How it works

```
 [ Redis list "jobs" ] <-- monitored (pollingInterval 10s) -- [ KEDA operator ]
                                                                   |
                                  creates/manages an HPA named      v
                                  keda-hpa-worker-scaler --> [ HPA ] --> scales [ Deployment: worker ]
                                  target replicas = ceil(listLen / listLength)  (5 jobs per replica), clamped 1..10
```

- KEDA translates the Redis trigger into external metric values and creates an
  HPA (named `keda-hpa-<scaledobject-name>`) that drives the Deployment's
  scale subresource. You never write an HPA yourself.
- `listLength: "5"` is the per-replica threshold: 30 queued jobs -> 6 replicas,
  5 jobs -> 1 replica.
- `minReplicaCount: 1` keeps one worker warm. Set 0 to scale to zero when idle
  (pods start cold on the next job).
- `pollingInterval: 10` — how often KEDA checks Redis.
- `cooldownPeriod: 60` — seconds to wait after the last trigger activity
  before scaling back to `minReplicaCount`.

## 1. Deploy

```bash
kubectl apply -f manifests.yaml
kubectl rollout status deployment/redis -n autoscale
kubectl rollout status deployment/worker -n autoscale
kubectl get scaledobject,hpa -n autoscale
```

Expect one ScaledObject `worker-scaler`, one HPA `keda-hpa-worker-scaler`,
and 1 worker pod. (If the ScaledObject was rejected: is KEDA installed?)

## 2. Watch it scale with queue depth

Current spec for the test: `maxReplicaCount: 10`, threshold 5 jobs/replica,
demo worker doesn't actually consume the list.

Load 30 jobs:

```bash
kubectl exec -n autoscale deploy/redis -- sh -c \
  'for i in $(seq 1 30); do redis-cli LPUSH jobs task-$i >/dev/null; done; redis-cli LLEN jobs'
# -> 30
```

Watch the pods:

```bash
kubectl get pods -n autoscale -w
```

Within ~10-30s (polling + HPA sync) the worker Deployment scales to
6 replicas (`ceil(30 / 5)`). Inspect the metric:

```bash
kubectl describe hpa keda-hpa-worker-scaler -n autoscale
kubectl get hpa -n autoscale
```

## 3. Watch it scale back down

```bash
kubectl exec -n autoscale deploy/redis -- redis-cli DEL jobs
# wait cooldownPeriod (60s) + a few polling cycles
kubectl get pods -n autoscale -w
```

Replicas return to `minReplicaCount` (1).

## 4. Customize

- **Real worker**: replace the busybox loop with your image/command; your
  worker should pop jobs (e.g. `BRPOP jobs 5`). The ScaledObject does not need
  to change — only the queue name/length threshold.
- **Threshold tuning**: `listLength` is "jobs per replica". Smaller -> more
  replicas for the same backlog. Watch your worker's throughput and memory to
  pick it.
- **Scale to zero**: `minReplicaCount: 0`.
- **Auth-protected Redis**: keep the password in a Secret and add a
  `TriggerAuthentication` referenced by `authenticationRef` from the trigger;
  the KEDA Redis scaler supports `passwordFromEnv` / `secretKeyRef`
  (see KEDA docs for the exact metadata keys of your installed version).
- **Other triggers**: KEDA supports `rabbitmq`, `kafka`, `aws-sqs-queue`,
  `prometheus`, `cron`, `cpu`, `memory`, and 60+ more via the same
  `triggers:` list. Mix several triggers in one ScaledObject (scales on the
  highest computed replica count).
- **HPA + KEDA**: don't add your own HPA for the same Deployment — KEDA owns
  it. For custom HPA behaviors use `advanced.horizontalPodAutoscalerConfig`.
- **Version note**: trigger metadata keys vary slightly between KEDA
  versions — check https://keda.sh/docs for your version if a trigger is
  rejected. `kubectl describe scaledobject worker-scaler -n autoscale` shows
  the validation error.

## 5. Debug

```bash
kubectl describe scaledobject worker-scaler -n autoscale     # status, conditions, errors
kubectl describe hpa keda-hpa-worker-scaler -n autoscale     # scaling decisions/events
kubectl get pods -n autoscale
kubectl logs -n keda deployment/keda-operator --tail=50
```

- ScaledObject `Ready: False` -> read the condition message (wrong Redis
  address, missing auth, CRD version mismatch).
- HPA shows `<unknown>` external metric -> KEDA can't reach Redis; check the
  Service DNS `redis.autoscale.svc.cluster.local:6379` and KEDA operator logs.
- Scaling works but pods `Pending` -> not enough cluster capacity; pair with a
  cluster autoscaler (node-level scaling) or lower `maxReplicaCount`.
- Scale-up oscillation -> raise `cooldownPeriod` / `pollingInterval`.

## 6. Clean up

```bash
kubectl delete -f manifests.yaml
```

Deleting the ScaledObject removes the HPA KEDA generated. KEDA itself stays
installed cluster-wide (`helm uninstall keda -n keda` if you want it gone).
