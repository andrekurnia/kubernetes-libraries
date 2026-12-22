# Advanced: Parallel Batch Work (Indexed Job)

A normal Job runs one pod to completion. An **Indexed Job** runs *N* pods,
each with a unique index `0..N-1`, and lets you run only some of them at a
time. It is the simplest way to shard a dataset across workers without a
queue: the pod index decides which slice of work it owns.

All manifests live in [manifests.yaml](manifests.yaml).

---

## How it works

```
 Job: completionMode Indexed, completions 10, parallelism 3
   pod index 0  ->  JOB_COMPLETION_INDEX=0   (process-items-0-xxxxx)
   pod index 1  ->  JOB_COMPLETION_INDEX=1   (process-items-1-xxxxx)
   pod index 2  ->  JOB_COMPLETION_INDEX=2   (process-items-2-xxxxx)
   ... one pod per index, at most 3 running at once
   exits -> next index starts -> ... -> 10/10 completions
```

- **`completions: 10`** — there are 10 work units (indices 0 through 9).
- **`parallelism: 3`** — at most 3 pods run simultaneously -> 4 waves
  (3 + 3 + 3 + 1) with a 5s sleep each -> roughly 20 seconds total.
- **Each pod knows its index** from the injected env var
  `JOB_COMPLETION_INDEX` (and the annotation
  `batch.kubernetes.io/job-completion-index`); its pod name embeds the index
  (`process-items-<index>-<random>`). Requires a reasonably modern cluster
  (Indexed mode is stable since Kubernetes 1.27; the env var has been injected
  since 1.24).
- **Retries keep the index**: if pod with index 4 fails, the Job replaces it
  with a new pod of index 4; other indices are unaffected. `backoffLimit: 2`
  caps total retries before the Job is marked Failed.
- **`ttlSecondsAfterFinished: 600`** deletes the finished Job and its pods
  10 minutes after completion.

## What's inside

| Field | Value | Why |
|---|---|---|
| `completionMode` | `Indexed` | One pod per index, injects `JOB_COMPLETION_INDEX` |
| `completions` | 10 | Number of shards/work units |
| `parallelism` | 3 | Concurrency cap |
| `backoffLimit` | 2 | Retries per failed pod attempt |
| `ttlSecondsAfterFinished` | 600 | Auto-cleanup of finished Job |
| `restartPolicy` | `Never` | A failed pod is replaced by a fresh pod |

## Prerequisites

- None beyond the cluster; enough free CPU for 3 pods x 50m requests.

## 1. Run the Job

```bash
kubectl apply -f manifests.yaml
kubectl -n batch get jobs
# NAME            STATUS    COMPLETIONS   DURATION
# process-items   Running   0/10          ...
```

## 2. Watch the waves

```bash
kubectl -n batch get pods -w -l job-name=process-items
```

You will see at most 3 pods at a time, with indices in their names:
`process-items-0-xxxxx`, `process-items-1-xxxxx`, `process-items-2-xxxxx`
first, then `-3-`, `-4-`, `-5-`, then `-6-`, `-7-`, `-8-`, and finally
`-9-`.

## 3. Verify completion and per-index output

```bash
kubectl -n batch get job process-items
# COMPLETIONS: 10/10

kubectl -n batch logs -l job-name=process-items --prefix | sort
# [pod/process-items-0-xxxxx/worker] worker started: index=0 pod=process-items-0-xxxxx at ...
# [pod/process-items-0-xxxxx/worker] processed item 0 at ...
# ... one started + one processed line for every index 0..9
```

Each index appears exactly once as "processed" — that is the guarantee indexed
mode gives you. The Job object (and pods) disappear ~10 minutes after
completion because of the TTL.

## 4. Rerun or scale the pattern

Running the same Job name again is refused while the Job exists:

```bash
kubectl -n batch delete job process-items
kubectl apply -f manifests.yaml
```

- **All at once**: set `parallelism: 10` (equal to `completions`) — 10 pods
  start together. Keep `parallelism <= completions`; higher values are clamped.
- **Change the shard size**: update `completions`; the index range is always
  `0..completions-1`.

## 5. Customize for real work — static sharding

Replace the echo/sleep with work selected by the index. Two common shapes:

- **Row ranges** in a database:

  ```sh
  IDX=${JOB_COMPLETION_INDEX}
  START=$((IDX * 10000))
  END=$((START + 10000))
  psql "$DATABASE_URL" -c "UPDATE items SET processed=true WHERE id >= $START AND id < $END"
  ```

  (with `DATABASE_URL` from a Secret).
- **File lists** — list objects, then take every Nth:

  ```sh
  IDX=${JOB_COMPLETION_INDEX}
  ls /data/input | awk -v i="$IDX" -v n=10 'NR % n == i' | while read f; do
    process "/data/input/$f"
  done
  ```

  (needs the input on a mounted volume — PVC or object storage sync).
- **Idempotency**: a retried pod re-runs its slice, so make each shard
  idempotent (upserts, "skip if processed", overwrite output by index key).
- **Indexed vs work-queue Jobs**:
  - *Indexed* — work is statically splittable into `completions` shards and the
    index is the shard ID. No coordination service. This template.
  - *Work-queue* (`completionMode` left at default, working pods pull tasks
    from a Redis/RabbitMQ/SQS queue until empty) — for uneven or dynamically
    arriving work; see `../keda-queue-autoscaling/` for queue consumers.
- **Sharing files/output**: each worker writes to its own path keyed by index
  (`out/part-$IDX`); RWO PVCs can't be mounted by parallel pods on different
  nodes — use object storage or RWX volumes. See `../../02-use-cases/etl-batch-pipeline/`
  for the single-worker PVC version.
- **Pod failure policy**: for jobs where some failures are not retryable
  (e.g. exit code 42 = bad input), `spec.podFailurePolicy` can `FailJob` or
  `Ignore` specific exit codes instead of retrying blindly.
- **Bigger orchestrators**: Kueue (queueing/capacity), Volcano or Kubeflow
  (gang scheduling for MPI/ML), Spark-on-Kubernetes or Ray for large datasets —
  they use indexed-like sharding underneath.

## 6. Debug

```bash
kubectl -n batch get job,pods
kubectl -n batch describe job process-items
kubectl -n batch logs -l job-name=process-items --prefix --tail=20
```

- `0/10` with Running pods that never finish -> a pod is stuck; `kubectl logs`
  it. In real workloads a hanging worker blocks all later indices (the Job waits
  for the index to succeed); add `activeDeadlineSeconds` to bound the Job.
- Job Failed, `BackoffLimitExceeded` -> a worker exited non-zero more than
  `backoffLimit` times; read its pod logs (`kubectl logs <pod>`) and exit
  status in `kubectl describe pod`.
- Pods `Pending` -> no capacity for 3 concurrent pods (requests) or a
  ResourceQuota in the namespace; `kubectl describe pod`.
- Index missing from logs -> check `kubectl get pods -o jsonpath` for the pod
  with `batch.kubernetes.io/job-completion-index` annotation; a failed index
  is retried with a new pod name.
- `JOB_COMPLETION_INDEX` empty -> very old cluster (pre-1.24) or
  `completionMode` not `Indexed`; check `kubectl version` and the Job spec.

## 7. Clean up

```bash
kubectl delete -f manifests.yaml
# or, if TTL hasn't removed it yet:
kubectl delete job process-items -n batch --ignore-not-found
```
