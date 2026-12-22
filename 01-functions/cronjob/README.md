# CronJob — Kubernetes Library Template

Scheduled task that runs on a cron schedule in its own pod, then disappears.
Use for nightly cleanup, report generation, backups, sync jobs.

All manifests live in [manifests.yaml](manifests.yaml).

---

## What's inside

| Resource | Name | Purpose |
|---|---|---|
| Namespace | `cron` | Isolation |
| CronJob | `nightly-cleanup` | Runs `0 2 * * *` Asia/Jakarta (02:00 daily) |

Key settings:

- `concurrencyPolicy: Forbid` — skip the new run if the previous one is still
  running (use `Replace` to kill the old one instead).
- `startingDeadlineSeconds: 300` — if the controller was down at schedule
  time, still run as long as it's within 5 minutes late.
- `backoffLimit: 2` — retry the pod at most twice before marking the run failed.
- `activeDeadlineSeconds: 600` — hard kill any run exceeding 10 minutes.
- `successfulJobsHistoryLimit: 3`, `failedJobsHistoryLimit: 1` — auto-prune old
  Job pods so they don't pile up.
- `timeZone` requires Kubernetes v1.27+; on older clusters remove it (schedule
  is then in controller-manager UTC time).

## Deploy

```bash
kubectl apply -f manifests.yaml
kubectl get cronjob -n cron
```

## Verify

Trigger a run immediately without waiting for the schedule:

```bash
kubectl create job --from=cronjob/nightly-cleanup manual-run-1 -n cron
kubectl get jobs,pods -n cron
kubectl logs -n cron job/manual-run-1
```

Check schedule and last run status:

```bash
kubectl get cronjob nightly-cleanup -n cron -o wide
# LAST SCHEDULE column should fill in after the first run
```

## Customize

- **Schedule**: standard 5-field cron (`min hour day-of-month month day-of-week`).
- **Suspend / resume** without deleting:

  ```bash
  kubectl patch cronjob nightly-cleanup -n cron -p '{"spec":{"suspend":true}}'
  kubectl patch cronjob nightly-cleanup -n cron -p '{"spec":{"suspend":false}}'
  ```

- **Real workload**: point to your image/command; use `restartPolicy: OnFailure`
  if the job is short and you want the container to retry in place.
- **Talking to a DB/queue**: add `env`/`envFrom` like `api-service` and a
  `secretRef` for credentials.
- **Manual one-off with the same spec**: `kubectl create job --from=cronjob/...`
  works even when the CronJob is suspended.

## Debug

```bash
kubectl get jobs -n cron
kubectl describe job -n cron <job-name>
kubectl logs -n cron job/<job-name>
kubectl get events -n cron --sort-by=.lastTimestamp
```

## Clean up

```bash
kubectl delete -f manifests.yaml
```

Cascading delete removes the CronJob and its Jobs/pods.
