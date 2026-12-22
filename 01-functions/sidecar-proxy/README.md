# Multi-container Pod / Sidecar Pattern — Kubernetes Library Template

Two containers in one pod: an `app` container serving traffic on `8000`, and
an nginx `proxy` sidecar listening on `8080` that forwards to it over
`127.0.0.1`. Shows shared pod networking, shared volumes, and per-container
storage mounts.

All manifests live in [manifests.yaml](manifests.yaml).

---

## When to use

- **Sidecar** — add a proxy, TLS terminator, log shipper, or metrics exporter
  beside an app you don't want to modify. Containers in a pod share network
  (`localhost`) and volumes.
- **Init container** — run setup *before* the app starts (same pattern, but
  under `spec.initContainers`; it must exit 0).

## What's inside

| Resource | Name | Purpose |
|---|---|---|
| Namespace | `sidecar` | Isolation |
| ConfigMap | `proxy-config` | nginx `default.conf` reverse-proxy config |
| ConfigMap | `app-content` | HTML served by the app container |
| Deployment | `sidecar-demo` | 2 pods × (app + proxy) containers |
| Service | `sidecar-demo` | ClusterIP :80 → proxy :8080 |

Key settings:

- **Shared network namespace** — proxy reaches app at `127.0.0.1:8000`; only
  the proxy port is exposed in the Service, so the app is not directly
  reachable. (Ports must differ within a pod.)
- **Shared volume** — both containers could mount the same volume; here only
  config/content are mounted, each read-only where appropriate.
- **Liveness/readiness probe on nginx only** — if the app dies, nginx returns
  502, so a probe on `/` would still pass. For real traffic gating, probe the
  app port directly or add a `proxy_pass` health path. The app also has a
  readiness probe here so the pod isn't Ready until both work.
- **Independent resources and securityContext per container** — each container
  has its own limits; proxy is fully hardened (`readOnlyRootFilesystem`, no
  caps), app drops caps but keeps default root FS (busybox httpd -f needs
  nothing writable, so you could harden it the same way).

## Deploy

```bash
kubectl apply -f manifests.yaml
kubectl rollout status deployment/sidecar-demo -n sidecar
```

## Verify

```bash
kubectl get pods -n sidecar
# each pod shows 2/2 Ready
kubectl port-forward service/sidecar-demo 8080:80 -n sidecar
curl -s http://localhost:8080
# should return the HTML from app-content
```

Confirm the app port is not exposed through the Service (only 8080 is):

```bash
kubectl exec -n sidecar deployment/sidecar-demo -c proxy -- \
  wget -qO- http://127.0.0.1:8000 | head -3
```

## Customize

- **Replace the app** with your own image; keep the container name `app`, set
  its port, and update `proxy_pass` in `proxy-config` if it listens elsewhere.
- **TLS at proxy**: add `listen 8443 ssl;` and cert mounts to `proxy-config`.
- **Log sidecar**: mount an `emptyDir` into both containers, have the app write
  logs there and the sidecar tail/ship them.
- **Init container**:

  ```yaml
  initContainers:
    - name: init-db-check
      image: busybox:1.36
      command: ["sh", "-c", "until nc -z postgres.data 5432; do sleep 2; done"]
  ```

- **Config change rollout**: ConfigMaps don't restart pods; after editing
  `proxy-config` or `app-content`, run
  `kubectl rollout restart deployment/sidecar-demo -n sidecar`.

## Debug

```bash
kubectl logs -n sidecar deployment/sidecar-demo -c proxy --tail=50
kubectl logs -n sidecar deployment/sidecar-demo -c app --tail=50
kubectl exec -it -n sidecar deployment/sidecar-demo -c proxy -- sh
kubectl describe pod -n sidecar -l app=sidecar-demo
```

## Clean up

```bash
kubectl delete -f manifests.yaml
```
