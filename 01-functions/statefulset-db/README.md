# StatefulSet + PVC (Database) — Kubernetes Library Template

Stateful workload with stable identity and persistent storage. This template
runs a single-node PostgreSQL 16 with its data on a PersistentVolumeClaim that
survives pod restarts and rescheduling.

All manifests live in [manifests.yaml](manifests.yaml).

---

## When to use

- Single-instance database, caching server, message broker, or any service
  with disk state that must outlive the pod.
- **Production HA databases**: use an operator instead (CloudNativePG for
  Postgres, Strimzi for Kafka, etc.) — they handle replication, failover,
  backups. This template is the right base for dev/staging or simple setups.

## What's inside

| Resource | Name | Purpose |
|---|---|---|
| Namespace | `data` | Isolation |
| Secret | `postgres-secret` | DB password |
| Service | `postgres` (headless, `clusterIP: None`) | Stable DNS: `postgres-0.postgres.data.svc.cluster.local` |
| StatefulSet | `postgres` | 1 replica, ordered identity, per-pod PVC |
| PVC (via `volumeClaimTemplates`) | `pgdata-postgres-0` | Auto-created by the StatefulSet |

Key settings:

- **Headless Service** — required by `serviceName`; gives each pod a stable
  DNS name even when pods are recreated.
- **`volumeClaimTemplates`** — every replica gets its own PVC (`pgdata-<sts>-<ordinal>`)
  from the cluster's default StorageClass.
- **`PGDATA=/var/lib/postgresql/data/pgdata`** — a subdirectory of the mount.
  Required because some volume drivers leave `lost+found` in a fresh volume,
  which makes `initdb` refuse to run.
- **Serial pod management** — by default `OrderedReady`; pods start/stop one
  at a time so state is safe.

## Deploy

```bash
kubectl apply -f manifests.yaml
kubectl rollout status statefulset/postgres -n data
```

## Verify

```bash
kubectl get statefulset,pods,pvc -n data
kubectl get pvc -n data          # should be Bound
kubectl logs -n data postgres-0 --tail=20
```

Connect from inside the cluster (or via a temporary client pod):

```bash
kubectl run pg-client -n data -it --rm --restart=Never \
  --image=postgres:16-alpine -- \
  psql -h postgres -U app -d appdb -c '\dt'
# password: whatever is in postgres-secret
```

Or port-forward:

```bash
kubectl port-forward -n data service/postgres 5432:5432
```

Your app (in another namespace) connects to
`postgres.data.svc.cluster.local:5432`.

## Persistence check

```bash
kubectl delete pod postgres-0 -n data
kubectl wait --for=condition=Ready pod/postgres-0 -n data --timeout=120s
kubectl get pvc -n data          # same PVC, still Bound, data intact
```

## Customize

- **Size/storage class**: edit `volumeClaimTemplates.spec.resources.requests.storage`
  and optionally `storageClassName` (omit to use the default).
- **Scaling replicas**: StatefulSet scales, but this single-node Postgres
  image does **not** replicate — replicas > 1 will not share data. For HA use
  an operator.
- **Credentials**: move the Secret out of git (same pattern as `api-service`);
  DB name/user are plain env in the StatefulSet.
- **Backups**: out of scope for the template — use `pg_dump` from a CronJob
  (`cronjob/`) or your storage layer's snapshots.
- **Upgrading major version**: `volumeClaimTemplates` is immutable, and you
  cannot downgrade. Dump → deploy new major → restore.

## Clean up (careful — PVCs are NOT deleted with the StatefulSet)

```bash
kubectl delete statefulset postgres -n data
kubectl delete pvc -n data -l app=postgres     # only if you want data gone
kubectl delete namespace data
```

This is deliberate Kubernetes behavior: deleting the StatefulSet keeps the
data. To wipe everything:

```bash
kubectl delete -f manifests.yaml
kubectl delete pvc -n data -l app=postgres
```

## Debug

```bash
kubectl describe pod -n data postgres-0
kubectl logs -n data postgres-0 --previous
kubectl get events -n data --sort-by=.lastTimestamp
```

`Pending` pod with `unbound immediate PersistentVolumeClaims` usually means the
cluster has no default StorageClass or no provisioner.
