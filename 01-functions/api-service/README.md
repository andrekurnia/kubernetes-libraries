# API Service — Kubernetes Library Template

Full production-shaped stack for a stateless HTTP API: rolling Deployment,
in-cluster Service, external Ingress with TLS, autoscaling, and a disruption
budget. Demo image is `hashicorp/http-echo` (returns a fixed text reply), so
the whole template runs as-is on any cluster.

All manifests live in [manifests.yaml](manifests.yaml).

---

## What's inside

| Resource | Name | Purpose |
|---|---|---|
| Namespace | `api` | Isolation |
| ConfigMap | `api-config` | Non-secret env (`APP_ENV`, `LOG_LEVEL`) |
| Secret | `api-secret` | Sensitive env (`API_TOKEN`) |
| Deployment | `api` | 2 replicas, zero-downtime rolling update |
| Service | `api` | ClusterIP on port 80 |
| Ingress | `api` | External HTTPS access for `api.example.com` |
| HorizontalPodAutoscaler | `api` | 2-10 pods, target 70% CPU |
| PodDisruptionBudget | `api` | At least 1 pod stays up during node drains |

Key Deployment settings:

- `maxUnavailable: 0`, `maxSurge: 1` — never drop capacity during rollouts.
- Probes on `/` (readiness gates traffic, liveness restarts stuck pods).
- Env injected via `envFrom` from ConfigMap and Secret — swap values
  without editing the Deployment.
- `allowPrivilegeEscalation: false`, `drop: ["ALL"]` — hardened container.
- HPA `minReplicas: 2` matches Deployment `replicas: 2`; HPA takes ownership
  of replica count after first apply.

---

## 1. Deploy

```bash
kubectl apply -f manifests.yaml
kubectl rollout status deployment/api -n api
```

Change `api.example.com` and `api-tls` in the Ingress before applying if you
have a real domain. Without an ingress controller, the Ingress is ignored and
the rest still works.

## 2. Verify

```bash
kubectl get all -n api
kubectl get ingress -n api
kubectl get hpa -n api
kubectl get pdb -n api
```

Test without Ingress:

```bash
kubectl port-forward service/api 8080:80 -n api
curl -s http://localhost:8080
# expect: hello from api
```

Confirm the ConfigMap/Secret are wired in (container env is resolved from them):

```bash
kubectl describe pod -n api -l app=api | grep -A6 "Environment Variables"
```

Test through Ingress (once DNS + TLS are set):

```bash
curl -s https://api.example.com
```

## 3. Customize

- **Your own image**: replace `hashicorp/http-echo:0.2.3` (and its `args`),
  set `containerPort` and Service `targetPort` to match, adjust probes.
- **Real secrets**: don't keep `stringData` in git. Create the Secret out of
  band:

  ```bash
  kubectl create secret generic api-secret -n api \
    --from-literal=API_TOKEN='<real-token>'
  ```

  then remove the Secret block from the manifest and keep it in your secret
  manager (Sealed Secrets, External Secrets Operator, Vault).
- **TLS**: with cert-manager, annotate the Ingress with
  `cert-manager.io/cluster-issuer: letsencrypt-prod` and the `api-tls` cert is
  provisioned automatically.
- **Autoscaling**: requires metrics-server (`kubectl top pods -n api` should
  work). Without it, remove the HPA and set replicas manually.
- **Request limits**: add `nginx.ingress.kubernetes.io/proxy-body-size: "10m"`
  to Ingress annotations if you upload larger bodies.

## 4. Release updates

```bash
kubectl set image deployment/api api=myregistry/api:1.4.0 -n api
kubectl rollout status deployment/api -n api
```

## 5. Rollback

```bash
kubectl rollout history deployment/api -n api
kubectl rollout undo deployment/api -n api --to-revision=2
```

## 6. Debug

```bash
kubectl logs -n api deployment/api --tail=100
kubectl describe pod -n api -l app=api
kubectl get events -n api --sort-by=.lastTimestamp
```

## 7. Clean up

```bash
kubectl delete -f manifests.yaml
```

Deletes Ingress, HPA, PDB, Service, Deployment, Secret, ConfigMap, Namespace.
