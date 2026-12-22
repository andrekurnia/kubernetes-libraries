# Advanced: GitOps Continuous Delivery (Argo CD)

Instead of running `kubectl apply` by hand, you commit manifests to Git and a
controller inside the cluster continuously reconciles reality to match the
repo. Argo CD is the most widely used implementation of this pattern. This
template shows the one object you actually create: an `Application`.

Manifest: [application.yaml](application.yaml). It points at the
`kustomize-overlays/overlays/prod` overlay from this library, so you get a
real, multi-resource app to watch Argo CD manage.

---

## How it works

```
 Git repo (desired state)  <--- poll / webhook ---  [ Argo CD application-controller ]
                                                            |  applies / prunes / reverts drift
                                                            v
                                                   [ Kubernetes API ]  namespace prod:
                                                   Deployment web, Service, HPA, PDB
```

- **Desired state** lives in Git. **The Application CR** is the one hand-written
  bridge: repo + path + destination cluster/namespace + sync policy.
- **Automated sync** applies new commits on its own; **selfHeal** reverts manual
  changes made outside Git (drift); **prune** deletes resources removed from Git.
- **Sync status** (`Synced` / `OutOfSync`) and **health** (`Healthy` /
  `Progressing` / `Degraded`) are computed continuously, not on deploy.

---

## Prerequisites

- A Kubernetes cluster you can reach with `kubectl`.
- **Argo CD installed** (below) — the `Application` CRD and controller live in
  the `argocd` namespace.
- A **Git repository** you control containing a `kustomize-overlays` folder
  like the one in this library (`03-advanced/kustomize-overlays/` inside this
  repository). Push your copy and note the repo URL + path.
- The Argo CD UI/CLI is optional (`kubectl` is enough to verify).

## 1. Install Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd rollout status deployment/argocd-server --timeout=300s
kubectl -n argocd get pods
# argocd-server, argocd-repo-server, argocd-application-controller,
# argocd-applicationset-controller, argocd-redis, argocd-dex-server ...
```

`install.yaml` includes the CRDs (`applications.argoproj.io`, etc.) and the
controller runs with cluster-wide permissions by default.

## 2. Open the UI (optional but recommended)

```bash
kubectl -n argocd port-forward service/argocd-server 8080:443
# open https://localhost:8080  (accept the self-signed cert)
```

```bash
# user: admin
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 --decode; echo
```

Change that password after first login. (CLI alternative: `argocd login localhost:8080`.)

## 3. Register your app

Edit [application.yaml](application.yaml):

- `spec.source.repoURL` -> your repo (public repo needs no credentials; a
  **private repo** needs a repository Secret — see Customize)
- `spec.source.path` -> the path inside the repo to the prod overlay
  (in this repository: `03-advanced/kustomize-overlays/overlays/prod`)
- `spec.source.targetRevision` -> branch/tag/commit (e.g. `main`)

Then apply:

```bash
kubectl apply -f application.yaml
kubectl -n argocd get applications
# NAME       SYNC STATUS   HEALTH STATUS
# web-prod   OutOfSync     Healthy        (initially) -> Synced + Healthy after the first sync
```

Argo CD syncs within a minute or two. Watch it:

```bash
kubectl -n argocd get application web-prod -w
kubectl -n prod get deploy,svc,hpa,pdb,pods
```

Expected: `web` Deployment (3 replicas), Service `web`, HPA, PDB and
`web-...` pods running in namespace `prod` — created entirely by Argo CD, not
by you.

## 4. Prove the GitOps loop

**Drift (manual change) is reverted.** Scale the Deployment by hand:

```bash
kubectl -n prod scale deployment/web --replicas=5
kubectl -n prod get deploy web          # 5 for a moment...
# wait up to ~3 minutes (default selfHeal resync)
kubectl -n prod get deploy web          # back to 3 replicas — Argo re-applied Git's state
```

**Git changes are applied.** Raise replicas in the repo (e.g. edit
`overlays/prod/kustomization.yaml` `count: 3` -> `4`), commit and push. Within
the next reconciliation Argo CD rolls the Deployment out and the UI shows the
new revision.

**Removed resources are pruned.** Delete `pdb.yaml` from the overlay's
`resources:` list, push, and the PDB disappears from the cluster because
`prune: true` is set.

## 5. Customize

- **Private repository** (HTTPS): create a repo credential Secret in `argocd`:

  ```bash
  kubectl -n argocd create secret generic repo-creds \
    --from-literal=type=git \
    --from-literal=url=https://github.com/your-org/your-repo.git \
    --from-literal=username=<user> \
    --from-literal=password=<token>
  kubectl -n argocd label secret repo-creds argocd.argoproj.io/secret-type=repository
  ```

  (SSH repos use `sshPrivateKey` instead; prefer a deploy key or bot token
  with read-only repo scope.)
- **Webhook for instant sync**: with polling only, a commit takes up to ~3 min
  to be noticed. Configure a GitHub/GitLab webhook to
  `https://<argocd-host>/api/webhook` (set `ARGOCD_SERVER_WEBHOOK` or use the
  shared secret) to sync within seconds.
- **Don't auto-sync prod**: remove `automated` from `syncPolicy` — then Argo
  shows `OutOfSync` and a human clicks **Sync** (or `argocd app sync web-prod`)
  when the new revision is approved. Same GitOps loop, manual gate.
- **Many apps**: put multiple `Application` YAMLs in a repo folder and create
  one "app of apps" Application pointing at it; or use an `ApplicationSet`
  for per-environment/per-cluster templates. The `project: default` field is
  an `AppProject` — create projects to restrict which repos/namespaces an app
  may touch.
- **Helm instead of Kustomize**: set `spec.source.helm.values` etc. and point
  `path` at a chart; Argo renders Helm itself.
- **Declarative install of Argo CD itself**: install it via its own Helm chart
  (`argo/argo-cd`) and manage that with Git as well.
- **Alternative**: Flux (CNCF GitOps toolkit) fulfills the same loop with
  different CRDs (`GitRepository`, `Kustomization`, `HelmRelease`). Pick one;
  don't run both for the same workloads.

## 6. Debug

```bash
kubectl -n argocd get application web-prod -o yaml | grep -A20 -E 'status:|conditions:' | head -60
kubectl -n argocd logs deployment/argocd-application-controller --tail=50
kubectl -n argocd logs deployment/argocd-repo-server --tail=50
```

- `ComparisonError` with `repository not found` / auth error -> repo URL is
  private and has no credential Secret (or the URL doesn't match the secret's
  `url=` exactly; use prefix matching intentionally).
- `ComparisonError` with `kustomize build ... failed` -> the overlay doesn't
  build; test locally with `kubectl kustomize overlays/prod` and fix the
  overlay in Git.
- `SyncError` with `namespaces "prod" is forbidden` / RBAC -> don't install
  Argo CD with namespace-scoped manifests unless you configure AppProject
  destination namespaces; the default install is cluster-wide.
- App stuck `OutOfSync` and auto-sync not firing -> `automated` block missing or
  a manual sync window; check the `syncPolicy` in the Application.
- App stuck `Progressing` -> a resource (e.g. PDB with `minAvailable: 2` when
  only 1 pod is Available) is not healthy; `kubectl -n prod describe` the
  Deployment. Also check `kubectl -n prod get pdb` for the reason.

## 7. Clean up

Deleting the Application with the cascade finalizer removes the **resources it
created** (everything in namespace `prod`):

```bash
kubectl delete -f application.yaml
# the finalizer makes Argo cascade-delete the synced Deployment/Service/HPA/PDB
kubectl get ns prod                      # may remain; delete if empty
```

Uninstall Argo CD itself (optional):

```bash
kubectl delete -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl delete namespace argocd
```

Warning: with `prune: true`, anything you created manually in `prod` that is
*not* in Git might be pruned when it matches an app-managed resource type;
keep namespaces dedicated per app.
