# Use Case: Full-Stack Web App (frontend + API + PostgreSQL + Redis)

A complete three-tier application wired together inside one namespace:
static frontend, backend API, PostgreSQL database, Redis cache, and an Ingress
that routes `/api` to the backend and everything else to the frontend.

This is the "assemble the pieces" template: it combines the building blocks
from `01-functions/` into a realistic stack.

All manifests live in [manifests.yaml](manifests.yaml).

---

## Architecture

```
                    Internet
                       |
                   [ Ingress ]  host: shop.example.com
                   /         \
        path /api                path /
             |                       |
      [ Service: api ]        [ Service: frontend ]
             |                       |
      [ Deployment: api ]     [ Deployment: frontend ]
             |  (reads config/secrets)
      +------+------+
      |             |
 [ Service: redis ]  [ Service: postgres (headless) ]
      |                    |
 [ Deployment: redis ]  [ StatefulSet: postgres ] -- PVC (8Gi)
```

## What's inside

| Resource | Name | Purpose |
|---|---|---|
| Namespace | `fullstack` | Isolates the whole app |
| Secret | `app-secrets` | Postgres user/password/db name |
| ConfigMap | `app-config` | DB/Redis host+port for the API |
| ConfigMap | `frontend-content` | Frontend HTML (calls `/api`) |
| StatefulSet + PVC | `postgres` | Database with persistent storage |
| Service | `postgres` | Headless DNS for the DB |
| Deployment | `redis` | Cache (ephemeral, no PVC) |
| Service | `redis` | In-cluster cache address |
| Deployment | `api` | 2 replicas, rolling updates, zero-downtime |
| Service | `api` | ClusterIP :80 |
| Deployment | `frontend` | 2 replicas hardened nginx serving HTML |
| Service | `frontend` | ClusterIP :80 |
| Ingress | `shop` | `/api` -> api, `/` -> frontend |

The API is the `hashicorp/http-echo` demo image — it does not really query
Postgres/Redis, it just proves the wiring (env injected, service reachable).
Swap it for your own image to make the stack do real work.

## Prerequisites

- A default StorageClass (the Postgres PVC needs a provisioner; check with
  `kubectl get storageclass`). No StorageClass? Delete the
  `volumeClaimTemplates` block and use `emptyDir` — data will not persist.
- Optional: an ingress-nginx controller for the Ingress. Without it, the
  Ingress is ignored and everything else still runs.

## 1. Deploy

```bash
kubectl apply -f manifests.yaml
```

Watch each layer come up (the DB takes a few seconds to initialize):

```bash
kubectl rollout status statefulset/postgres -n fullstack
kubectl rollout status deployment/redis -n fullstack
kubectl rollout status deployment/api -n fullstack
kubectl rollout status deployment/frontend -n fullstack
```

## 2. Verify

```bash
kubectl get all,pvc,ingress,configmap,secret -n fullstack
```

All pods `Running` with `READY` matching their containers; PVC `Bound`.

Test each layer with port-forward (or directly with curl):

```bash
# API layer
kubectl port-forward -n fullstack service/api 8081:80 &
curl -s http://localhost:8081          # hello from the shop API

# Frontend layer
kubectl port-forward -n fullstack service/frontend 8080:80 &
curl -s http://localhost:8080 | grep -o "<h1>.*</h1>"
```

> The frontend's JavaScript calls `/api` on the same origin. Through a
> port-forward to the frontend only, `/api` does not exist (404) — that is
> expected. It works once traffic enters through the Ingress.

**Full path through the Ingress** (ingress-nginx):

```bash
kubectl port-forward -n ingress-nginx service/ingress-nginx-controller 8888:80 &
curl -s -H "Host: shop.example.com" http://localhost:8888/        # frontend HTML
curl -s -H "Host: shop.example.com" http://localhost:8888/api     # hello from the shop API
```

With a real cluster: point `shop.example.com` DNS at the ingress controller's
IP, or put `127.0.0.1 shop.example.com` in `/etc/hosts` when testing locally.

**Prove persistence survives a pod restart:**

```bash
kubectl delete pod postgres-0 -n fullstack
kubectl wait --for=condition=Ready pod/postgres-0 -n fullstack --timeout=120s
kubectl get pvc -n fullstack           # pgdata-postgres-0 still Bound
```

**Prove config is wired into the API pod:**

```bash
kubectl describe pod -n fullstack -l app=api | grep -A8 "Environment Variables"
```

## 3. Customize for your app

1. **Replace the API**: change `image` in `deployment/api`, remove the
   `http-echo` `args`, keep `envFrom` (your app reads `DB_HOST`, `REDIS_HOST`,
   etc.), and update probes/ports to match your app. Your API must serve under
   `/api` OR add a rewrite annotation to the Ingress:

   ```yaml
   nginx.ingress.kubernetes.io/rewrite-target: /$2
   ```
   with path `/api(/|$)(.*)` and `pathType: ImplementationSpecific`.

2. **Replace the frontend**: either build your own image (e.g. an SPA bundle
   in nginx) and drop the `frontend-content` ConfigMap/volume, or edit the HTML
   in `frontend-content` + `kubectl rollout restart deployment/frontend -n fullstack`.

3. **Add TLS**: with cert-manager, add to the Ingress:

   ```yaml
   annotations:
     cert-manager.io/cluster-issuer: letsencrypt-prod
   tls:
     - hosts: ["shop.example.com"]
       secretName: shop-tls
   ```

4. **Autoscaling**: add an HPA for `api`/`frontend` (see
   `01-functions/api-service/`) — requires metrics-server.

5. **Make Redis persistent**: convert the Redis Deployment into a StatefulSet
   with a `volumeClaimTemplate` (same pattern as Postgres) if the cache must
   survive restarts.

6. **Real secrets**: don't commit `app-secrets` with real values; create it
   out of band with `kubectl create secret generic ...`.

7. **Network hardening**: apply default-deny NetworkPolicies (see
   `03-advanced/network-policy-lockdown/`) so only frontend->api and api->db
   traffic is allowed.

## 4. Update & roll back

```bash
# Content: edit ConfigMap, then
kubectl rollout restart deployment/frontend -n fullstack

# API image
kubectl set image deployment/api api=myregistry/shop-api:1.1.0 -n fullstack
kubectl rollout status deployment/api -n fullstack

# Back out
kubectl rollout undo deployment/api -n fullstack
```

## 5. Debug layer by layer

```bash
kubectl get pods -n fullstack -o wide
kubectl logs -n fullstack deployment/api --tail=50
kubectl logs -n fullstack statefulset/postgres --tail=50
kubectl logs -n fullstack postgres-0 --tail=50
kubectl describe pod -n fullstack -l app=frontend
kubectl get events -n fullstack --sort-by=.lastTimestamp
kubectl exec -it -n fullstack deploy/redis -- redis-cli ping
```

Typical failures:

- API pod `CrashLoopBackOff` -> wrong image args or probe path.
- Postgres pod `Pending` -> no default StorageClass / no provisioner.
- Ingress `/api` returns 404 -> backend service name/port mismatch, or no
  ingress controller running.
- Everything works via port-forward but not via Ingress -> host header mismatch
  (the Ingress matches `shop.example.com`).

## 6. Clean up

```bash
kubectl delete -f manifests.yaml
kubectl delete pvc -n fullstack -l app=postgres   # StatefulSet PVCs are kept on purpose
```

## Production notes (what this demo intentionally skips)

- **HA database**: this is a single Postgres instance; for production use an
  operator such as CloudNativePG (replication, failover, backups).
- **Backups**: schedule `pg_dump` with a CronJob (see `01-functions/cronjob/`).
- **Secrets management**: external secret stores instead of manifests.
- **Observability**: metrics/logs/alerting stack (see `monitoring-stack/`).
