# Use Case: ETL Batch Pipeline (Extract CronJob -> Transform Job)

A classic batch ETL pattern: a scheduled job drops a dated raw file onto a
shared volume, and a separate processing Job reads the latest partition,
transforms it, and writes a summary. Both stages are plain Jobs — easy to
reason about, easy to rerun, and the same shape works with real scripts.

Manifests: [manifests.yaml](manifests.yaml) (namespace, PVC, extract CronJob)
and [transform-job.yaml](transform-job.yaml) (on-demand transform Job).

---

## Architecture

```
 [ CronJob: extract-orders ]  (03:00 daily, Forbid overlap)
        |  writes /data/raw/YYYYMMDD/orders.csv  (id,amount)
        v
 [ PVC: etl-data 1Gi ]  /data/raw/...  /data/processed/summary-YYYYMMDD.txt
        ^
        |  reads newest /data/raw/* partition, aggregates
 [ Job: transform-orders ]  (run manually / by a scheduler / CI step)
```

## What's inside

| Resource | Purpose |
|---|---|
| PVC `etl-data` (1Gi) | Landing zone shared by extract and transform stages |
| CronJob `extract-orders` | Daily extract — generates a demo `orders.csv` partition |
| Job `transform-orders` | One-off transform: reads the newest partition, writes a summary |

Key points:

- **Stages are decoupled through the filesystem**, not a message queue. A
  failed transform can be rerun without re-extracting; a failed extract leaves
  the previous partition intact.
- **Partition by date** (`/data/raw/YYYYMMDD/`) — idempotent for the extract
  (writing the same day overwrites the same file) and the transform reads
  `ls /data/raw | sort | tail -n 1` (the newest).
- **The demo data is deterministic**: 20 orders of 10, 20, ..., 200 -> rows=20,
  total=2100, avg=105.0. That makes the verify step unambiguous.
- **PVC is RWO**: only one of extract/transform can hold the volume at a time
  on most storage drivers. The CronJob is `Forbid` (never overlaps itself) and
  the transform is run manually after extract — real clusters that need
  parallel stages should use RWX storage (NFS/EFS/CephFS) or object storage.
- **`ttlSecondsAfterFinished: 600`** removes the finished transform Job
  automatically; the CronJob's `successfulJobsHistoryLimit: 3` bounds extract
  history.

## Prerequisites

- Default StorageClass.

## 1. Deploy the pipeline skeleton

```bash
kubectl apply -f manifests.yaml
kubectl get cronjob,pvc -n etl
```

## 2. Run the extract stage now

Don't wait for 03:00 — trigger it manually:

```bash
kubectl create job --from=cronjob/extract-orders extract-manual-1 -n etl
kubectl wait --for=condition=complete job/extract-manual-1 -n etl --timeout=60s
kubectl logs -n etl job/extract-manual-1
# -> extracted 21 lines to /data/raw/<YYYYMMDD>/orders.csv   (header + 20 rows)
```

## 3. Run the transform stage

```bash
kubectl apply -f transform-job.yaml
kubectl wait --for=condition=complete job/transform-orders -n etl --timeout=60s
kubectl logs -n etl job/transform-orders
# -> transforming partition <YYYYMMDD>
# -> date=<YYYYMMDD> rows=20 total=2100 avg=105.0
```

## 4. Verify the processed output

The summary was written to the PVC as `/data/processed/summary-<date>.txt`.
Confirm it on disk with a tiny check Job that mounts the same PVC:

```bash
cat <<EOF | kubectl apply -f -
apiVersion: batch/v1
kind: Job
metadata:
  name: etl-check
  namespace: etl
spec:
  backoffLimit: 0
  ttlSecondsAfterFinished: 600
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: check
          image: busybox:1.36
          command: ["sh", "-c", "find /data -type f; echo ---; cat /data/processed/summary-*.txt"]
          volumeMounts:
            - name: data
              mountPath: /data
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: etl-data
EOF

kubectl wait --for=condition=complete job/etl-check -n etl --timeout=60s
kubectl logs -n etl job/etl-check
# -> /data/raw/<YYYYMMDD>/orders.csv
# -> /data/processed/summary-<YYYYMMDD>.txt
# -> date=<YYYYMMDD> rows=20 total=2100 avg=105.0
```

Rerunning the transform is blocked by the Job's name until you delete it:

```bash
kubectl delete job transform-orders -n etl
kubectl apply -f transform-job.yaml
```

## 5. Customize

- **Real extract**: replace the line generator with your actual source —
  `curl` an API, `psql -c "COPY (SELECT ...) TO STDOUT CSV" > /data/raw/...`,
  `aws s3 cp s3://bucket/dt=$D/ ...`, etc. Put credentials in a Secret and use
  `secretKeyRef` env vars (see `../../01-functions/cronjob/`).
- **Real transform**: swap the `awk` for Python/Spark/dbt — any image that
  reads the partition and writes processed output. Keep the same
  "read newest partition -> write dated output" contract.
- **Chaining / dependencies**: this template is deliberately a 2-stage manual
  chain. When you have many stages with retries, branching and history, move
  to **Argo Workflows** (CRD-based DAG pipelines on K8s) or Airflow running on
  Kubernetes; the Job/PVC ideas carry over.
- **Object storage**: for durable, multi-writer, cluster-independent staging
  use an S3-compatible bucket (MinIO in-cluster or cloud) instead of a PVC.
  `mc`/`aws s3`/`rclone` in the job scripts.
- **Data quality gate**: fail the transform Job (`exit 1`) when row counts
  or nulls are out of bounds so `backoffLimit`/alerts fire.
- **Schedule the transform**: make the transform itself a CronJob at 03:30, or
  chain it right after extract in one Job with two containers (initContainer
  runs extract, main container runs transform).

## 6. Debug

```bash
kubectl get cronjob,jobs,pods -n etl
kubectl logs -n etl job/extract-manual-1
kubectl logs -n etl job/transform-orders
kubectl describe pvc etl-data -n etl
```

- Transform: `ls: /data/raw: No such file or directory` -> run the extract
  stage first; the PVC is only populated after at least one extract.
- Transform hangs in `Pending` -> the RWO volume is still attached to another
  pod (e.g. a long-running extract); wait or delete the finished pod.
- `multi-attach` / mount errors on some storage drivers -> RWO volume moved
  between nodes; delete completed pods and retry, or switch to RWX storage.
- `AlreadyExists` on `kubectl apply -f transform-job.yaml` -> the previous Job
  still exists (TTL 600s); delete it first as in step 4.

## 7. Clean up

```bash
kubectl delete -f manifests.yaml
kubectl delete -f transform-job.yaml
kubectl delete pvc -n etl etl-data
```

The PVC holds all raw and processed data; delete it only when you don't need
the output.
