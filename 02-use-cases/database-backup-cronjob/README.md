# Use Case: Scheduled Database Backups (pg_dump CronJob + restore drill)

A database is only as safe as its last tested restore. This template adds a
nightly `pg_dump` CronJob to a PostgreSQL StatefulSet, keeps the 7 newest
dumps on a backup PVC, and walks through a real restore.

All manifests live in [manifests.yaml](manifests.yaml).

---

## Architecture

```
 [ CronJob: pg-dump ]  (01:00 daily, concurrencyPolicy Forbid)
        |  runs postgres:16-alpine, pg_dump --clean --if-exists | gzip
        v
 [ PVC: backup-data ]  /backup/appdb-YYYYMMDD-HHMMSS.sql.gz  (keep 7)
        |
 [ StatefulSet: postgres ]  <-- dump source (headless Service `postgres`)
```

## What's inside

| Resource | Purpose |
|---|---|
| Secret `pg-secret` | DB user/password/name for both the DB and the dump jobs |
| StatefulSet + headless Service `postgres` | The database being backed up |
| PVC `backup-data` (10Gi) | Separate volume for dumps — survives DB volume issues |
| CronJob `pg-dump` | Nightly compressed dump + retention pruning |

Key choices:

- **`--clean --if-exists`** in `pg_dump`: the dump includes `DROP ... IF EXISTS`
  before each object, so restoring over an existing database works instead of
  failing with "already exists".
- **Backups go to their own PVC**, not the DB's volume. If the DB volume is
  lost or corrupted, dumps are still there. (For real disaster recovery, copy
  them off-cluster too — object storage/offsite.)
- **Retention in the job script**: `ls -1t /backup/*.sql.gz | tail -n +8 | xargs -r rm -f`
  keeps the 7 newest files.
- **CronJob hygiene**: `Forbid` (no overlapping dumps),
  `startingDeadlineSeconds: 300`, bounded history, `activeDeadlineSeconds`.
- `PGPASSWORD` from the Secret — no passwords on the command line.

## Prerequisites

- Default StorageClass for both PVCs.

## 1. Deploy

```bash
kubectl apply -f manifests.yaml
kubectl rollout status statefulset/postgres -n dbbackup --timeout=180s
kubectl get cronjob -n dbbackup
```

## 2. Seed a test table

```bash
kubectl exec -n dbbackup statefulset/postgres -- \
  psql -U app -d appdb -c "CREATE TABLE IF NOT EXISTS notes(id serial PRIMARY KEY, body text); INSERT INTO notes(body) VALUES ('backup test row');"
```

## 3. Run a backup now (don't wait for 01:00)

```bash
kubectl create job --from=cronjob/pg-dump manual-backup-1 -n dbbackup
kubectl wait --for=condition=complete job/manual-backup-1 -n dbbackup --timeout=120s
kubectl logs -n dbbackup job/manual-backup-1
```

Expected log: `backup written: /backup/appdb-<stamp>.sql.gz (2.0K)` followed by
the retained file list. Note the file name — you need it in step 5.

## 4. Prove data loss simulation

```bash
kubectl exec -n dbbackup statefulset/postgres -- psql -U app -d appdb -c "DROP TABLE notes;"
kubectl exec -n dbbackup statefulset/postgres -- psql -U app -d appdb -c "\dt"
# -> Did not find any relations.
```

## 5. Restore drill

Create a one-off restore Job that mounts the backup PVC and pipes the dump
back into Postgres. Replace `FILE=` with the name from step 3:

```bash
FILE=$(kubectl logs -n dbbackup job/manual-backup-1 | sed -n 's/^backup written: \/backup\/\(.*\) (.*/\1/p')
echo "restoring: $FILE"

cat <<EOF | kubectl apply -f -
apiVersion: batch/v1
kind: Job
metadata:
  name: pg-restore
  namespace: dbbackup
spec:
  backoffLimit: 0
  ttlSecondsAfterFinished: 600
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: restore
          image: postgres:16-alpine
          env:
            - name: PGPASSWORD
              valueFrom:
                secretKeyRef:
                  name: pg-secret
                  key: POSTGRES_PASSWORD
          command: ["sh", "-c"]
          args:
            - |
              set -e
              gunzip -c "/backup/${FILE}" | psql -v ON_ERROR_STOP=1 -h postgres -U app -d appdb
              echo "restore complete from ${FILE}"
          volumeMounts:
            - name: backup
              mountPath: /backup
      volumes:
        - name: backup
          persistentVolumeClaim:
            claimName: backup-data
EOF

kubectl wait --for=condition=complete job/pg-restore -n dbbackup --timeout=120s
kubectl logs -n dbbackup job/pg-restore | tail -5
```

Verify the data is back:

```bash
kubectl exec -n dbbackup statefulset/postgres -- psql -U app -d appdb -c "SELECT * FROM notes;"
# -> the seeded row(s) are present again
```

Clean up the drill jobs:

```bash
kubectl delete job manual-backup-1 pg-restore -n dbbackup
```

## 6. Customize

- **Different DB**: replace `pg_dump` with `mysqldump`/`mongodump` (same
  CronJob + PVC pattern); swap the image and env names.
- **Off-cluster copies**: add a step that uploads the dump (`aws s3 cp`,
  `rclone`, `mc`) to object storage and add credentials via Secret; or use a
  sidecar. A backup that lives only on the same cluster is not DR.
- **Schedule/retention**: change `schedule` and the `tail -n +8` offset (7
  files kept). Add a `timeZone` field (K8s 1.27+) if you need local time.
- **Larger databases**: `pg_dump` holds a single transaction and can be slow;
  for big DBs consider physical backups (pgBackRest, WAL-G) or a database
  operator with built-in backup CRs (CloudNativePG, Zalando).
- **Encryption**: pipe through `age`/`gpg` before writing; store keys outside
  the cluster.
- **Alerting**: alert on `kube_job_failed` or CronJob missed-start metrics;
  add monitoring from `../monitoring-stack/`.

## 7. Debug

```bash
kubectl get cronjob,jobs,pods -n dbbackup
kubectl describe cronjob pg-dump -n dbbackup     # LAST SCHEDULE, events
kubectl logs -n dbbackup job/manual-backup-1
kubectl get events -n dbbackup --sort-by=.lastTimestamp
```

- `pg_dump: error: connection ... refused` -> Postgres not Ready yet; check
  `kubectl logs -n dbbackup postgres-0`.
- Restore fails on existing objects -> you removed `--clean --if-exists` from
  the dump, or restored into a DB with a different schema; drop/recreate the
  DB before restore in that case.
- CronJob not firing -> check node clock/timezone (schedule is in controller
  time unless `timeZone` is set) and `concurrencyPolicy` blocking.

## 8. Clean up

```bash
kubectl delete -f manifests.yaml
kubectl delete pvc -n dbbackup backup-data pgdata-postgres-0
```
