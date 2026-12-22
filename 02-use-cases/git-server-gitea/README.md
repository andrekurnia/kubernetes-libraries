# Use Case: Self-Hosted Git Server (Gitea + PostgreSQL)

Run your own GitHub/GitLab-style git hosting inside the cluster: Gitea
(web UI, git over HTTP/SSH, issues, pull requests, built-in CI runners) backed
by a persistent PostgreSQL.

All manifests live in [manifests.yaml](manifests.yaml).

---

## Architecture

```
 kubectl port-forward / Ingress
              |
   [ Service: gitea ] :3000 (http) :2222 (ssh)
              |
   [ Deployment: gitea (rootless) ] -- PVC gitea-data 10Gi (/var/lib/gitea)
              |
       postgres:5432 (headless Service DNS)
              |
   [ StatefulSet: postgres ] -- PVC pgdata-postgres-0 5Gi
```

## What's inside

| Resource | Purpose |
|---|---|
| Secret `gitea-secrets` | Postgres user/password/database, shared by both pods |
| StatefulSet + headless Service `postgres` | Database with PVC |
| PVC `gitea-data` (10Gi) | Repositories, attachments, LFS, avatars |
| Deployment `gitea` | `gitea/gitea:1.22-rootless`, 1 replica, **Recreate** strategy (RWO PVC) |
| Service `gitea` | ClusterIP: 3000 (HTTP) + 2222 (SSH) |

Key points:

- **Rootless image**: runs as UID 1000 (set via `runAsUser`/`fsGroup: 1000`
  so the PVC is writable), listens on 3000 and 2222 without privileges.
- **Config via env**: the rootless image's `environment-to-ini` turns
  `GITEA__section__KEY` env vars into `app.ini` settings on every start, so
  the DB connection survives restarts without an editable config volume.
- **`Recreate`** because the data PVC is `ReadWriteOnce` (see `wordpress-blog`
  for the same reasoning).

## Prerequisites

- Default StorageClass for the two PVCs.

## 1. Deploy

```bash
kubectl apply -f manifests.yaml
kubectl rollout status statefulset/postgres -n git --timeout=180s
kubectl rollout status deployment/gitea -n git --timeout=180s
```

## 2. First-run setup

```bash
kubectl port-forward -n git service/gitea 3000:3000 2222:2222
# open http://localhost:3000
```

The installer page opens with the **database settings already filled in** from
the env vars (PostgreSQL, host `postgres:5432`, values from the secret).
Click through to **Install Gitea** — it will create the schema and show the
first-run configuration; then create the administrator account.

> On this page you can set the **Gitea Base URL** to `http://localhost:3000`
> (matching how you access it). If you later serve it via Ingress/domain,
> update `GITEA__server__ROOT_URL` in the manifest or change it in
> Site Administration -> Configuration, otherwise clone URLs will be wrong.

## 3. Verify

```bash
kubectl get pods,pvc -n git
kubectl logs -n git deployment/gitea --tail=20
curl -s http://localhost:3000/api/healthz    # {"status":"pass"} while port-forward runs
```

Create a repository in the UI, then clone it (new terminal):

```bash
git clone http://localhost:3000/<your-user>/<repo>.git
```

SSH clone over the port-forward:

```bash
git clone ssh://git@localhost:2222/<your-user>/<repo>.git
# first connection: accept host key; add your SSH public key in Gitea settings
```

## 4. Customize

- **Domain + TLS via Ingress** (needs ingress-nginx; SSH still needs a
  NodePort/LB or TCP passthrough):

  ```yaml
  apiVersion: networking.k8s.io/v1
  kind: Ingress
  metadata:
    name: git
    namespace: git
  spec:
    ingressClassName: nginx
    rules:
      - host: git.example.com
        http:
          paths:
            - path: /
              pathType: Prefix
              backend:
                service:
                  name: gitea
                  port:
                    number: 3000
  ```
  Then set `GITEA__server__ROOT_URL: "https://git.example.com/"` and
  `GITEA__server__SSH_DOMAIN: "git.example.com"` in the Deployment env and
  re-apply.

- **SSH externally**: patch the Service to NodePort (or a LoadBalancer) for
  port 2222 — HTTP Ingress does not carry SSH:
  `kubectl patch service gitea -n git -p '{"spec":{"type":"NodePort"}}'`
  then set `GITEA__server__SSH_PORT` to the assigned node port.
- **Secrets**: change `gitea-secrets` values before first start; after the DB
  is initialized, change the DB password in Postgres and the secret together.
- **CI runners**: attach `act_runner` (Gitea's runner) as a separate worker
  Deployment later — it registers against this URL with a token from the UI.
- **Backups**: Gitea has `gitea dump` built in — run it from a CronJob
  (see `../database-backup-cronjob/` for the pattern), plus `pg_dump`.

## 5. Debug

```bash
kubectl logs -n git deployment/gitea --tail=50
kubectl logs -n git postgres-0 --tail=50
kubectl exec -it -n git deployment/gitea -- sh
```

- Gitea pod `CrashLoopBackOff` -> logs show DB connection errors; check
  `gitea-secrets` keys match and Postgres is Ready.
- `Permission denied` writing `/var/lib/gitea` -> your StorageClass ignores
  `fsGroup`; use a provisioner that honors it or pre-create the volume with
  UID 1000 ownership.
- Installer page appears but DB fields are empty -> env var names must be
  exactly `GITEA__database__...` (double underscores).

## 6. Clean up

```bash
kubectl delete -f manifests.yaml
kubectl delete pvc -n git gitea-data pgdata-postgres-0
```

PVCs are kept on purpose; delete them only if you want to lose all
repositories and data.
