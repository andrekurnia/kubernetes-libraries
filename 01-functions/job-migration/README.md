# One-shot Job — Kubernetes Library Template

Run-to-completion task: database migrations, seeders, data backfills, one-time
cleanup. Runs once and exits; the pod is never restarted after success.

All manifests live in [manifests.yaml](manifests.yaml).

---

## When to use

- Before a Deployment rollout (run migration → wait for success → deploy).
- One-time admin tasks you want logged and reproducible.

For recurring runs use `cronjob/` instead.

## What's inside

| Resource | Name | Purpose |
|---|---|---|
| Namespace | `app` | Isolation |
| Job | `db-migrate` | Runs the migration once, retries on failure |

Key settings:

- `backoffLimit: 4` — retry failed pod up to 4 times (scaled with your
  retry-friendly migration tool).
- `activeDeadlineSeconds: 300` — abort the job if it hangs past 5 minutes.
- `restartPolicy: OnFailure` — container restarts inside the same pod before
  creating a new pod; use `Never` if you want each attempt as a fresh pod.
- `ttlSecondsAfterFinished: 600` — finished Job and its pods auto-delete after
  10 minutes (keeps logs for a while, then cleans up).

## Run it

```bash
kubectl apply -f manifests.yaml
kubectl wait --for=condition=complete job/db-migrate -n app --timeout=120s
kubectl logs -n app job/db-migrate
```

In CI/CD, the `kubectl wait` line is the gate: it exits non-zero on timeout, so
the pipeline stops before deploying a broken release.

## Verify

```bash
kubectl get job,pods -n app
kubectl describe job db-migrate -n app
kubectl logs -n app job/db-migrate
```

Pod status should be `Completed`.

## Customize

- **Re-running a Job**: a Job's pod template is immutable and a fixed name
  collides on re-apply. Do one of:

  ```bash
  kubectl delete job db-migrate -n app --ignore-not-found
  kubectl apply -f manifests.yaml
  ```

  or use `generateName: db-migrate-` (no fixed `name`) so each apply creates a
  uniquely named Job.

- **Secrets for DB credentials**: add `envFrom` / `secretRef` like
  `api-service`.
- **Init container pattern**: if the migration must run before an app starts
  in the same pod, move the container into `spec.initContainers` of the app
  Deployment instead of using a standalone Job.

## Debug a failed job

```bash
kubectl get pods -n app
kubectl logs -n app <pod-name>
kubectl describe pod -n app <pod-name>
```

If the job is stuck retrying:

```bash
kubectl delete job db-migrate -n app
```

## Clean up

```bash
kubectl delete -f manifests.yaml
```

(or just wait 10 minutes for `ttlSecondsAfterFinished` to do it.)
