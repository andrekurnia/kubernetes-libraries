# Website Deployment — Kubernetes Library Template

A production-shaped template for serving a static website on Kubernetes:
namespace + content ConfigMap + Deployment (2 replicas, rolling update,
probes, resource limits, non-root hardened nginx) + ClusterIP Service.

All manifests live in [manifests.yaml](manifests.yaml).

---

## What's inside

| Resource | Name | Purpose |
|---|---|---|
| Namespace | `website` | Isolates everything from other workloads |
| ConfigMap | `website-content` | Holds `index.html` (swap for your own files) |
| Deployment | `website` | Runs nginx, rolls out updates with zero downtime |
| Service | `website` | Stable in-cluster address on port 80 |

Key Deployment settings:

- `replicas: 2` — survives one pod being down.
- `strategy: RollingUpdate` with `maxUnavailable: 0`, `maxSurge: 1` — new pod
  must become Ready before an old one is terminated.
- `readinessProbe` / `livenessProbe` on `/` — traffic only goes to healthy pods,
  and stuck pods get restarted.
- `resources.requests/limits` — scheduler can place pods; container can't eat
  the node.
- `nginx-unprivileged` image listening on `8080` + `readOnlyRootFilesystem` +
  `drop: ALL` capabilities — runs as non-root, no writable root FS (only `/tmp`
  is an `emptyDir`).
- `revisionHistoryLimit: 3` — keeps rollbacks fast without piling up old RS.

---

## 1. Prerequisites

```bash
kubectl version --client
kubectl get nodes          # must be Ready
kubectl config current-context
```

## 2. Deploy

```bash
kubectl apply -f manifests.yaml
```

Watch the rollout finish:

```bash
kubectl rollout status deployment/website -n website
```

## 3. Verify

```bash
kubectl get all -n website
kubectl get pods -n website -o wide
kubectl describe deployment website -n website
```

Expect 2/2 pods `Running` and `READY`.

## 4. Access the site

**Local / any cluster (port-forward):**

```bash
kubectl port-forward service/website 8080:80 -n website
# open http://localhost:8080
```

**Expose externally — pick one:**

- *NodePort*: edit the Service in `manifests.yaml` (or patch it):

  ```bash
  kubectl patch service website -n website -p '{"spec":{"type":"NodePort"}}'
  kubectl get service website -n website   # note the 3xxxxx port
  # open http://<node-ip>:<nodeport>
  ```

- *Ingress* (requires an ingress controller, e.g. ingress-nginx):

  ```yaml
  apiVersion: networking.k8s.io/v1
  kind: Ingress
  metadata:
    name: website
    namespace: website
  spec:
    ingressClassName: nginx
    rules:
      - host: example.com        # replace with your domain
        http:
          paths:
            - path: /
              pathType: Prefix
              backend:
                service:
                  name: website
                  port:
                    number: 80
  ```

  Apply it, point DNS at the ingress controller's IP, and you're live.

## 5. Update website content

ConfigMap changes do **not** restart pods automatically, so edit
`website-content` and then force a rollout:

```bash
# edit in place
kubectl edit configmap website-content -n website
# or re-apply the edited manifests.yaml
kubectl apply -f manifests.yaml
# trigger pods to pick up the new ConfigMap
kubectl rollout restart deployment/website -n website
kubectl rollout status deployment/website -n website
```

> You can add `checksum/updated: "<hash>"` under `spec.template.metadata.annotations`
> if you use Helm/Kustomize so content changes trigger rollouts automatically.

## 6. Swap in your own image (SPA, Node, etc.)

1. Change `spec.template.spec.containers[0].image` to your image.
2. Match `containerPort` to your app's port and update the Service `targetPort`.
3. Remove the `content` volume/ConfigMap and the `/usr/share/nginx/html`
   mount if the app serves its own files.
4. Roll out:

```bash
kubectl set image deployment/website nginx=myregistry/site:1.2.0 -n website
kubectl rollout status deployment/website -n website
```

## 7. Rollback

```bash
kubectl rollout history deployment/website -n website
kubectl rollout undo deployment/website -n website              # previous
kubectl rollout undo deployment/website -n website --to-revision=2
```

## 8. Scale

```bash
kubectl scale deployment/website --replicas=4 -n website
```

Or add an HPA (needs metrics-server):

```bash
kubectl autoscale deployment/website -n website --min=2 --max=10 --cpu-percent=70
```

## 9. Debug

```bash
kubectl logs -n website deployment/website --tail=50
kubectl logs -n website -l app=website --tail=50
kubectl describe pod -n website -l app=website
kubectl get events -n website --sort-by=.lastTimestamp
kubectl exec -it -n website deployment/website -- sh    # shell into pod
```

Common failures:

- `CrashLoopBackOff` -> `kubectl logs`; usually bad image or bad command.
- `ImagePullBackOff` -> wrong image name/tag or missing registry secret.
- Pod `Running` but `0/1 Ready` -> readinessProbe failing; check port/path.
- `Pending` -> insufficient CPU/memory requests on the node.

## 10. Clean up

```bash
kubectl delete -f manifests.yaml
```

Deletes the Deployment, Service, ConfigMap, and Namespace in one shot.
