# Use Case: Monitoring Stack (Prometheus + Grafana)

Minimal self-hosted observability stack: Prometheus scrapes itself and any pod
annotated with `prometheus.io/scrape`, stores time-series on a PVC, and Grafana
comes pre-provisioned with Prometheus as its default datasource. Both UIs are
protected by health probes and ready to be exposed.

All manifests live in [manifests.yaml](manifests.yaml).

---

## Architecture

```
 [ Pods with annotation              [ Prometheus ]  <--- scrapes ---+
   prometheus.io/scrape: "true" ] -----> (scrape)         |           |
          ^ (discovery via API)                           |           |
          |                                               v           |
 [ ServiceAccount + ClusterRole          [ Grafana ] --> queries ------+
   (get/list/watch pods)                  (datasource auto-provisioned)
```

## What's inside

| Resource | Name | Purpose |
|---|---|---|
| Namespace | `monitoring` | Isolation |
| ServiceAccount + ClusterRole + Binding | `prometheus` | Lets Prometheus discover pods via the Kubernetes API |
| ConfigMap | `prometheus-config` | `prometheus.yml`: self-scrape + annotated-pod scrape |
| PVC | `prometheus-data` (5Gi) | Time-series database storage |
| Deployment + Service | `prometheus` :9090 | The server |
| Secret | `grafana-secret` | Grafana admin password |
| ConfigMap | `grafana-datasources` | Auto-provisioned Prometheus datasource |
| PVC | `grafana-data` (2Gi) | Dashboards, users, settings |
| Deployment + Service | `grafana` :3000 | The UI |

How scraping works:

- `job_name: prometheus` — scrapes itself at `localhost:9090`.
- `job_name: kubernetes-pods` — Prometheus asks the Kubernetes API for all
  pods (that is why it has a ServiceAccount), keeps only pods annotated
  `prometheus.io/scrape: "true"`, and builds the target address from the pod
  IP + `prometheus.io/port`.
- Both Deployments are `Recreate` because they mount `ReadWriteOnce` PVCs.

## Prerequisites

- A default StorageClass (`kubectl get storageclass`) for the two PVCs.
  No StorageClass? Replace the PVC mounts with `emptyDir` (data lost on
  restart, fine for a demo).
- Optionally install an ingress controller if you want to expose Grafana.

## 1. Deploy

```bash
kubectl apply -f manifests.yaml
kubectl rollout status deployment/prometheus -n monitoring --timeout=180s
kubectl rollout status deployment/grafana -n monitoring --timeout=180s
```

## 2. Verify

```bash
kubectl get all,pvc -n monitoring
kubectl auth can-i list pods --as=system:serviceaccount:monitoring:prometheus
# -> yes
```

## 3. Open Prometheus

```bash
kubectl port-forward -n monitoring service/prometheus 9090:9090
```

- http://localhost:9090 -> **Status -> Targets**: `prometheus` target is UP.
- http://localhost:9090/graph -> query `up` — should return series.
- **Status -> Configuration** shows the loaded config.

## 4. Open Grafana

```bash
kubectl port-forward -n monitoring service/grafana 3000:3000
```

- http://localhost:3000 -> login `admin` / `change-me-grafana`
  (the password comes from `grafana-secret`).
- **Connections -> Data sources**: `Prometheus` is already there (provisioned
  from `grafana-datasources`, pointed at
  `http://prometheus.monitoring.svc.cluster.local:9090`).
- Create a dashboard: **Dashboards -> New -> Import**, enter e.g. Grafana
  dashboard ID `1860` (Node Exporter Full — needs node-exporter below) or
  explore with **Explore** and query `up`.

## 5. Add real targets

**Node metrics** — the `daemonset-agent` template in
`../../01-functions/daemonset-agent/` puts a `node-exporter` pod on every node
with the right scrape annotations (`prometheus.io/scrape: "true"`,
`prometheus.io/port: "9100"`), in this same `monitoring` namespace:

```bash
kubectl apply -f ../../01-functions/daemonset-agent/manifests.yaml
kubectl rollout status daemonset/node-exporter -n monitoring
```

Then tell Prometheus to rediscover pods (it scans every 15s-60s, or force it):

```bash
kubectl port-forward -n monitoring service/prometheus 9090:9090 &
# --web.enable-lifecycle makes this reload endpoint available
curl -X POST http://localhost:9090/-/reload
```

Back on **Status -> Targets**, `kubernetes-pods` now lists one `node-exporter`
target per node.

**Your own apps** — add these annotations to any pod template:

```yaml
metadata:
  annotations:
    prometheus.io/scrape: "true"
    prometheus.io/port: "8080"     # the container's metrics port
    prometheus.io/path: "/metrics" # optional, defaults to /metrics
```

## 6. Customize

- **Scrape interval / retention**: edit `prometheus-config` and the
  `--storage.tsdb.retention.time` arg, then
  `kubectl rollout restart deployment/prometheus -n monitoring`.
- **Grafana admin password**: change in `grafana-secret` before first start
  (after first start Grafana keeps the password in its DB — change it from the
  UI or `grafana cli admin reset-admin-password` inside the pod).
- **Persistent dashboards**: dashboards created in the UI live in
  `grafana-data` PVC. For Git-managed dashboards, mount dashboard JSON under
  `/etc/grafana/provisioning/dashboards` (same pattern as datasources).
- **Expose Grafana**: add an Ingress (see `../fullstack-app/` or
  `01-functions/api-service/`) pointing to `grafana:3000`.
- **Alerts**: this template has no Alertmanager. Add one or use
  Grafana alerting.

## 7. Debug

```bash
kubectl logs -n monitoring deployment/prometheus --tail=50
kubectl logs -n monitoring deployment/grafana --tail=50
kubectl describe pod -n monitoring -l app=prometheus
```

- Prometheus `CrashLoopBackOff` after editing config -> config parse error; the
  log shows the exact line. Fix `prometheus-config` and re-apply.
- Prometheus pod `Permission denied` writing `/prometheus` -> your StorageClass
  does not honor `fsGroup`. Pre-provision the volume with ownership for UID
  65534, or switch the mount to `emptyDir` for a quick test.
- Targets page empty -> check the ClusterRoleBinding and the pod annotations.
- Grafana shows "No data" -> datasource test in Connections; confirm the
  Prometheus Service name/namespace in `grafana-datasources`.

## 8. Clean up

```bash
kubectl delete -f manifests.yaml
```

The PVCs are part of the manifest, so they are deleted too (metrics and
dashboards gone). The `monitoring-prometheus` ClusterRole/Binding are cluster
scoped and also removed by the same command.

## Production notes

This is a learning/demo stack: single replicas, no Alertmanager, no
high-availability, no kube-state-metrics. For production use the
`kube-prometheus-stack` Helm chart or a managed service (Grafana Cloud,
Amazon Managed Prometheus, etc.).
