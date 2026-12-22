# Advanced: Kustomize Overlays (dev / prod without copy-paste)

One base set of manifests, per-environment overlays that patch only what
differs (namespace, replicas, resources, extra objects). Kustomize ships
inside `kubectl` — nothing to install.

---

## Folder layout

```
kustomize-overlays/
├── base/                      # shared, environment-agnostic
│   ├── kustomization.yaml
│   ├── deployment.yaml        # web: 2 replicas, small resources, http-echo
│   └── service.yaml           # web: ClusterIP :80
└── overlays/
    ├── dev/                   # namespace dev, 1 replica - everything else from base
    │   ├── kustomization.yaml
    │   └── namespace.yaml
    └── prod/                  # namespace prod, 3 replicas, bigger resources, HPA, PDB
        ├── kustomization.yaml
        ├── namespace.yaml
        ├── hpa.yaml
        ├── pdb.yaml
        └── patch-prod-resources.yaml
```

How a kustomization composes: an overlay lists `../../base` under `resources`
and adds transformations. `namespace: prod` is a transformer: it rewrites the
`metadata.namespace` of every namespaced resource (the `Namespace` object
itself is not affected). `replicas:` patches the named Deployment's replica
count. `patches:` applies a strategic-merge patch file to the named resource.

What each environment ends up with:

| | dev | prod |
|---|---|---|
| Namespace | `dev` | `prod` |
| Replicas | 1 | 3, then HPA adjusts 3-12 |
| CPU / memory | 50m/64Mi req, 250m/128Mi lim | 200m/256Mi req, 1/512Mi lim |
| HPA | no | yes (`web`, 70% CPU) |
| PDB | no | yes (`minAvailable: 2`) |

## 1. Preview the rendered YAML (no cluster changes)

```bash
kubectl kustomize overlays/dev
kubectl kustomize overlays/prod
```

Compare the two outputs: same Deployment/Service names, different namespace,
replicas, resources; prod additionally contains HPA + PDB.

## 2. Deploy

```bash
kubectl apply -k overlays/dev
kubectl apply -k overlays/prod
```

Verify:

```bash
kubectl get deploy,svc,pods -n dev
kubectl get deploy,svc,hpa,pdb,pods -n prod
kubectl get pod -n prod -o jsonpath='{.items[0].spec.containers[0].resources}'; echo
# {"limits":{"cpu":"1","memory":"512Mi"},"requests":{"cpu":"200m","memory":"256Mi"}}
```

Test:

```bash
kubectl port-forward -n dev service/web 8080:80 &
curl -s http://localhost:8080      # hello from kustomize
```

> HPA note: prod requires metrics-server to scale on CPU. Without it the HPA
> reports `<unknown>` metrics and the Deployment simply stays at 3 replicas.
> Also, re-applying the prod overlay resets `replicas` to 3 until the HPA
> re-adjusts — expected, since the HPA owns scaling after creation.

## 3. Day-2 changes

- **New image version**: edit `base/deployment.yaml`, or override per
  environment in `overlays/prod/kustomization.yaml`:

  ```yaml
  images:
    - name: hashicorp/http-echo
      newTag: 0.2.3
  ```

- **New env var (e.g. dev enables debug)**: add a small patch to the dev
  overlay and list it under `patches:`.
- **Add a secret** with `secretGenerator` (better than committing a Secret
  manifest):

  ```yaml
  secretGenerator:
    - name: app-secret
      literals:
        - API_TOKEN=dev-token
  ```

  Kustomize appends a content hash to the generated name and rewrites
  references to it from the resources in the same kustomization — so changing
  the value produces a new Secret name and a rollout. For real secrets use an
  external manager (Sealed Secrets / External Secrets / Vault) instead of
  literals in git.

- **Add a third environment**: copy `overlays/dev` to `overlays/staging` and
  adjust.

- **Preview before applying (diff against live cluster)**:

  ```bash
  kubectl diff -k overlays/prod       # exits 1 when there are differences
  ```

## 4. GitOps with these overlays

Argo CD / Flux consume the same directories directly (paths below assume the
`k8s-library` folder is the repository root):

- Argo CD Application: `source.path: 03-advanced/kustomize-overlays/overlays/prod`
- Flux Kustomization: `spec.path: ./03-advanced/kustomize-overlays/overlays/prod`

Each environment becomes a separate Application/Kustomization pointing at its
overlay — the standard "app-of-apps / base + overlay" pattern.

## 5. Debug

- `kubectl kustomize overlays/prod` fails -> syntax error with file/line;
  the rendered output is also the best debugging tool (`kubectl kustomize | less`).
- Patch not applied -> the patch's `metadata.name`/`kind` must match the base
  resource exactly; strategic-merge patches merge lists by name key (e.g.
  containers by `name`).
- Resource in wrong namespace -> check the overlay has `namespace:` set and
  that the resource is not cluster-scoped (ClusterRole, Namespace, etc. are
  intentionally untouched).
- `kubectl apply -k` conflicts on second apply -> avoid mixing `kubectl apply -f`
  of base files with `kubectl apply -k` of overlays; pick one path per object.

## 6. Clean up

```bash
kubectl delete -k overlays/dev
kubectl delete -k overlays/prod
```

Each removes the namespace (it's part of the overlay resources) and everything
in it. `kill %1` if the dev port-forward is still running.
