# Use Case: WordPress Blog (WordPress + MySQL, both persistent)

A classic self-hosted CMS: WordPress (Apache + PHP) on a persistent volume,
backed by MySQL 8.4 on a persistent volume, wired via Secret and Service.

All manifests live in [manifests.yaml](manifests.yaml).

---

## Architecture

```
 [ Service: wordpress :80 ]
        |
 [ Deployment: wordpress ] -- PVC wordpress-data (5Gi, /var/www/html)
        |
        |  mysql:3306 (headless Service DNS)
        v
 [ StatefulSet: mysql ] -- PVC mysql-data-mysql-0 (10Gi, /var/lib/mysql)
```

## What's inside

| Resource | Name | Purpose |
|---|---|---|
| Namespace | `blog` | Isolation |
| Secret | `blog-secrets` | MySQL root/DB/user/password |
| Service | `mysql` (headless) | Stable DB address `mysql.blog.svc.cluster.local` |
| StatefulSet | `mysql` | MySQL 8.4, PVC via `volumeClaimTemplates` |
| PVC | `wordpress-data` | WordPress core + uploads + plugins |
| Service | `wordpress` | ClusterIP :80 |
| Deployment | `wordpress` | WordPress 6 on Apache, 1 replica |

Why some choices were made:

- **WordPress is `Recreate`, not `RollingUpdate`.** Its PVC is
  `ReadWriteOnce` — a rolling update would start a second pod that cannot
  mount the same volume on another node. `Recreate` stops the old pod first.
  (Scaling WordPress horizontally needs `ReadWriteMany` storage or moving
  uploads to object storage, plus sticky sessions or a shared user table.)
- **MySQL is a StatefulSet** so its PVC and identity (`mysql-0`) survive pod
  rescheduling.
- **DB credentials live in a Secret** and are referenced by both workloads.
- **MySQL init variables only apply on first start** — `MYSQL_DATABASE`,
  `MYSQL_USER`, `MYSQL_PASSWORD` are used only when the data directory is
  empty. Changing them later does not change the database.

## Prerequisites

- A default StorageClass (`kubectl get storageclass`).
- Images are large (~700 MB WordPress, ~150 MB MySQL); first pull takes a while.

## 1. Deploy

```bash
kubectl apply -f manifests.yaml
kubectl rollout status statefulset/mysql -n blog --timeout=300s
kubectl rollout status deployment/wordpress -n blog --timeout=300s
```

## 2. Verify

```bash
kubectl get pods,pvc,svc -n blog
kubectl logs -n blog mysql-0 --tail=20
kubectl logs -n blog deployment/wordpress --tail=20
```

Wait until `mysql-0` is `1/1 Ready` before checking WordPress — WordPress
logs connection retries until MySQL accepts connections, which is normal.

## 3. Open the site

**Port-forward (works anywhere):**

```bash
kubectl port-forward -n blog service/wordpress 8080:80
# open http://localhost:8080 -> WordPress install page -> create admin account
```

**NodePort (any cluster):**

```bash
kubectl patch service wordpress -n blog -p '{"spec":{"type":"NodePort"}}'
kubectl get svc wordpress -n blog        # note the 3xxxxx port
# open http://<node-ip>:<nodeport>
```

**Ingress (needs ingress-nginx):**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: blog
  namespace: blog
spec:
  ingressClassName: nginx
  rules:
    - host: blog.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: wordpress
                port:
                  number: 80
```

> WordPress saves the site address in the database the first time you finish
> the installer. If you later change the hostname/port you access it with,
> update **Settings -> General** (WordPress Address / Site Address) in wp-admin
> or the redirects will point at the old address.

## 4. Customize

- **Credentials**: edit `blog-secrets` values *before* first start, or create
  the secret out of band. After first init, change MySQL passwords with SQL,
  not by editing the env.
- **Resources / storage**: raise PVC sizes, MySQL memory limits for real
  traffic.
- **Theme/plugin uploads**: they land in `wordpress-data` PVC under
  `/var/www/html/wp-content`; back that volume up.
- **TLS**: add cert-manager + Ingress annotations as in `../fullstack-app/`.
- **Upgrades**: bump image tags (`wordpress:6.x-apache`, `mysql:8.4.x`) one at
  a time and watch rollout. Dump the DB before major version jumps. MySQL
  major version upgrades are not in-place safe with raw tags — test restores.

## 5. Backup & restore basics

Database dump:

```bash
kubectl exec -n blog statefulset/mysql -- \
  sh -c 'mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" --databases wordpress' > backup.sql
```

Files: snapshot or copy the two PVCs (`wordpress-data`, `mysql-data-mysql-0`)
via your storage layer. For scheduled backups, wrap the dump in a CronJob
(see `../../01-functions/cronjob/`).

## 6. Debug

```bash
kubectl exec -it -n blog mysql-0 -- \
  sh -c 'mysql -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE" -e "SHOW TABLES;"'
kubectl exec -it -n blog deploy/wordpress -- ls -la /var/www/html
kubectl describe pod -n blog -l app=mysql
kubectl get events -n blog --sort-by=.lastTimestamp
```

- MySQL pod `Pending` with unbound PVC -> no StorageClass.
- WordPress `Error establishing a database connection` -> MySQL not Ready yet
  or secret values don't match what MySQL was initialized with (delete the
  MySQL PVC to re-initialize from scratch if you changed secrets before first
  run — that wipes the DB).
- WordPress pod stuck in `Terminating` -> `Recreate` strategy plus slow pod
  shutdown; wait for `terminationGracePeriodSeconds` (30s) to elapse.

## 7. Clean up

```bash
kubectl delete -f manifests.yaml
kubectl delete pvc -n blog wordpress-data mysql-data-mysql-0
```

> PVCs are kept on purpose when you delete the workloads. Only delete them if
> you really want to lose the site and its database.

## Production notes

- Single MySQL pod is not HA. For production, a managed database (RDS/Cloud
  SQL) or a MySQL operator is strongly preferred; point `WORDPRESS_DB_HOST` at
  it and drop the MySQL resources.
- WordPress serves HTTP only; terminate TLS at the Ingress/LB.
- Consider object storage (S3-compatible plugin + offloaded media) if you need
  more than one WordPress replica.
