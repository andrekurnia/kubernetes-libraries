# Use Case: Centralized Logging (Fluent Bit -> Loki -> Grafana)

Application logs vanish when a pod is deleted. This stack collects every
container's stdout/stderr from every node with a Fluent Bit DaemonSet, ships it
to Loki, and lets you search it in Grafana — no indexing bill, just labels.

All manifests live in [manifests.yaml](manifests.yaml).

---

## Architecture

```
 /var/log/containers/*.log (on every node)
        |
 [ DaemonSet: fluent-bit ]  tail -> label job=fluent-bit -> push to Loki
        |
        v
 [ Deployment: loki ] :3100  -- PVC loki-data (chunks + index, filesystem)
        ^
        |
 [ Deployment: grafana ] :3000  -- Loki datasource pre-provisioned
```

## What's inside

| Resource | Purpose |
|---|---|
| ConfigMap `loki-config` | Loki single-binary, filesystem storage, TSDB schema v13 |
| ConfigMap `fluent-bit-config` | Tail container logs, ship to `loki:3100` |
| ConfigMap `grafana-datasources` | Provision Loki as Grafana's default datasource |
| DaemonSet `fluent-bit` | One log shipper per node (tolerates all taints) |
| Deployment `loki` + Service | Log store, 1 replica, PVC 5Gi |
| Deployment `grafana` + Service | Query UI, PVC 2Gi |

Key points:

- **Fluent Bit mounts the host's `/var/log`** (read-only) where the kubelet
  writes `/var/log/containers/<pod>_<namespace>_<container>.log` symlinks.
  `multiline.parser cri` reassembles multi-line log entries that the CRI
  runtime splits.
- **Loki indexes labels, not text.** The demo output only attaches
  `job=fluent-bit`. In real clusters you'd parse pod metadata (`kubernetes`
  filter in Fluent Bit) and label by namespace/app — but keep label
  cardinality low (never label by request ID or user).
- **`Recreate`** on Loki and Grafana because both PVCs are `ReadWriteOnce`.
- **Grafana UID/GID 472**, **Loki UID/GID 10001** via `securityContext` so the
  PVCs are writable regardless of image defaults.

## Prerequisites

- Default StorageClass for the two PVCs (`loki-data`, `grafana-data`).

## 1. Deploy

```bash
kubectl apply -f manifests.yaml
kubectl rollout status deployment/loki -n logging --timeout=180s
kubectl rollout status deployment/grafana -n logging --timeout=180s
kubectl rollout status daemonset/fluent-bit -n logging --timeout=180s
kubectl get pods -n logging -o wide
```

You should see one `fluent-bit-xxxxx` pod per node, plus `loki` and `grafana`.

## 2. Generate some logs

Run a short-lived pod that prints recognizable lines:

```bash
kubectl run loggen -n logging --image=busybox:1.36 --restart=Never -- \
  sh -c 'for i in 1 2 3; do echo hello-loki-$i; sleep 1; done'
kubectl wait --for=condition=completed pod/loggen -n logging --timeout=60s
```

Wait ~10 seconds (Fluent Bit flushes every 5s), then check Loki received
something (forward Loki's HTTP port and query its API from your machine):

```bash
kubectl -n logging port-forward service/loki 3100:3100 &
sleep 2
curl -s http://localhost:3100/loki/api/v1/labels
# -> {"status":"success","data":["job", ...]}
kill %1
```

## 3. Query in Grafana

```bash
kubectl port-forward -n logging service/grafana 3000:3000
# open http://localhost:3000  (user: admin / password: change-me-loki)
```

Go to **Explore** -> select **Loki** datasource -> enter query:

```logql
{job="fluent-bit"} |= "hello-loki"
```

Click **Run query**. You should see your three `hello-loki-*` lines, plus the
logs from `loki`/`grafana` pods themselves.

To also see logs from the website template, deploy it and filter by keyword:
`{job="fluent-bit"} |= "GET /"`.

## 4. Customize

- **Label by namespace/app** (recommended for real use): add the built-in
  Kubernetes filter so Loki gets labels like `namespace`, `pod`, `container`:

  ```
  [FILTER]
      Name                kubernetes
      Match               kube.*
      Kube_URL            https://kubernetes.default.svc:443
      Kube_Token_File     /var/run/secrets/kubernetes.io/serviceaccount/token
      Merge_Log           On
      Keep_Log            On
      K8S-Logging.Parser  On
      K8S-Logging.Exclude On
  ```

  and add `Labels namespace=$kubernetes['namespace_name'], app=$kubernetes['labels']['app'], job=fluent-bit`
  to the `[OUTPUT]` block. This also requires a ServiceAccount + `ClusterRole`
  for Fluent Bit to list pods. Without labels, explore by keyword only.
- **Ship to an external Loki/Grafana Cloud**: change `Host`/`Port` in the
  Fluent Bit output and add auth headers via Secret; delete the in-cluster Loki.
  (Grafana Cloud Loki uses basic auth + a `x-scope-orgid` header.)
- **Alternative collector**: Grafana Alloy is the successor to Promtail;
  Fluent Bit remains the most common lightweight DaemonSet.
- **Retention**: add `limits_config: { retention_period: 168h }` and a
  `compactor` block to `loki-config` to bound disk use (default is unlimited).
- **Metrics**: pair with `../monitoring-stack/`; Loki exposes Prometheus
  metrics on `:3100/metrics`.

## 5. Debug

```bash
kubectl logs -n logging daemonset/fluent-bit --tail=50
kubectl logs -n logging deployment/loki --tail=50
kubectl logs -n logging deployment/grafana --tail=50
```

- No logs in Loki -> Fluent Bit logs show `cannot connect` to
  `loki.logging.svc.cluster.local:3100`: make sure Loki's `/ready` is green
  (`kubectl port-forward -n logging svc/loki 3100:3100` then open `/ready`).
- Fluent Bit `CrashLoopBackOff` with config error -> YAML indentation inside
  the ConfigMap literal block is off; check `kubectl logs`.
- Loki `CrashLoopBackOff` with permission denied on `/loki` -> your
  StorageClass ignores `fsGroup`; pre-create the volume owned by 10001.
- Grafana shows "Loki datasource not found" -> check the `grafana-datasources`
  ConfigMap is mounted at `/etc/grafana/provisioning/datasources` and valid
  YAML (`kubectl logs` shows provisioning errors).

## 6. Clean up

```bash
kubectl delete -f manifests.yaml
kubectl delete pvc -n logging loki-data grafana-data
```

Note: Fluent Bit also writes *container log files* on the node (kubelet-managed);
the DaemonSet itself stores nothing.
