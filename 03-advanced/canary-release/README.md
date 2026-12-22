# Advanced: Canary Release (weighted traffic split)

Send a small slice of production traffic (here 20%) to a new version while the
rest keeps hitting the stable version. Watch the canary for errors, then raise
its weight, or delete it to abort — no impact on stable.

All manifests live in [manifests.yaml](manifests.yaml).

---

## How it works

```
                       [ Ingress: web ]  (primary, host canary.example.com)
                              |
                       [ Service: web ] --> [ web-stable x3 ]   ~80% of requests
                              :80
                       [ Ingress: web-canary ]  (canary, weight 20)
                              |
                       [ Service: web-canary ] --> [ web-canary x1 ]  ~20% of requests
```

- `web-stable` (version 1, 3 replicas) and `web-canary` (version 2, 1 replica)
  are separate Deployments with separate Services, so each version scales and
  rolls out independently.
- The **primary Ingress** routes the host to the stable Service.
- The **canary Ingress** targets the same host, has the same
  `ingressClassName`, and carries two ingress-nginx annotations:
  - `nginx.ingress.kubernetes.io/canary: "true"` — marks it as the canary
    backend for that host;
  - `nginx.ingress.kubernetes.io/canary-weight: "20"` — ~20% of requests go
    here (0–100; approximate, per request, not per user).
- **Requires an ingress-nginx controller** — these annotations are specific to
  ingress-nginx (Apache APISIX, Traefik and others have their own equivalents).

### Deterministic testing (header / cookie)

Besides weight, ingress-nginx supports sticky targeting. Precedence is
`canary-by-header` > `canary-by-cookie` > `canary-weight` (weight is ignored
when a header or cookie rule is configured):

```yaml
annotations:
  nginx.ingress.kubernetes.io/canary: "true"
  nginx.ingress.kubernetes.io/canary-by-header: "X-Canary"
  # header value "always" -> canary, "never" -> stable, anything else -> weight rules
```

## Prerequisites

- ingress-nginx installed (`kubectl get pods -n ingress-nginx`). No controller?
  The Deployments and Services still run, but the canary split won't work.

## 1. Deploy

```bash
kubectl apply -f manifests.yaml
kubectl rollout status deployment/web-stable -n canary
kubectl rollout status deployment/web-canary -n canary
kubectl get ingress -n canary
```

## 2. Test the split (no DNS needed)

Route through the ingress controller with the right `Host` header using a
port-forward:

```bash
kubectl port-forward -n ingress-nginx service/ingress-nginx-controller 8080:80 &
```

Send 50 requests and count:

```bash
for i in $(seq 1 50); do
  curl -s -H "Host: canary.example.com" http://localhost:8080 | grep -o "version [0-9]"
done | sort | uniq -c
```

Expect roughly 10 × `version 2` (canary) and 40 × `version 1` (stable).
The numbers fluctuate — it is a probabilistic weight per request.

## 3. Raise the weight gradually

```bash
kubectl annotate ingress web-canary -n canary --overwrite \
  nginx.ingress.kubernetes.io/canary-weight="50"
# re-run the loop: ~50/50 split
kubectl annotate ingress web-canary -n canary --overwrite \
  nginx.ingress.kubernetes.io/canary-weight="100"
# re-run the loop: all canary
```

## 4a. Abort / roll back

Bad metrics from the canary? Remove it from traffic — stable was never touched:

```bash
kubectl delete ingress web-canary -n canary
# optional: stop the canary workload
kubectl delete deployment web-canary service/web-canary -n canary
```

100% of traffic is back on stable immediately.

## 4b. Promote the canary

Once you're confident in version 2:

1. Point the stable Deployment at the new version (apply the same image /
   ConfigMap change to `web-stable`):

   ```bash
   kubectl apply -f manifests.yaml     # after editing stable-content to v2
   kubectl rollout status deployment/web-stable -n canary
   ```

2. Delete the canary Ingress and canary workload:

   ```bash
   kubectl delete ingress web-canary -n canary
   kubectl delete deployment web-canary service/web-canary -n canary
   ```

Now 100% of users run version 2 via the normal stable path.

## 5. Monitoring a canary for real

A weighted split is only useful if you compare error rate/latency between the
two versions. Common signals: HTTP 5xx rate per `track` label, p95 latency,
business metrics — in Prometheus/Grafana (see `../../02-use-cases/monitoring-stack/`).
Automation: **Argo Rollouts** (`Rollout` with `analysis` steps) or **Flagger**
can drive weight 5→20→50→100 with automatic rollback on failed checks.
Service meshes (Istio/Linkerd) do weighted routing without an ingress canary
annotation.

## 6. Clean up

```bash
kubectl delete -f manifests.yaml
kill %1 2>/dev/null    # stop the port-forward job if still running
```
