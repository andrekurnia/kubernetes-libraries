# DaemonSet (Node Agent) — Kubernetes Library Template

Runs exactly one pod on every node, including ones added later. This template
deploys Prometheus `node-exporter` to collect host-level CPU, memory, disk, and
network metrics.

All manifests live in [manifests.yaml](manifests.yaml).

---

## When to use

- Node-level agents: log shippers (Fluent Bit / Vector), metrics exporters
  (node-exporter), CNI/CSI plugins, security agents.
- Anything that must see the host, not just serve traffic.

## What's inside

| Resource | Name | Purpose |
|---|---|---|
| Namespace | `monitoring` | Isolation |
| DaemonSet | `node-exporter` | One pod per node |

Key settings:

- **`tolerations: - operator: Exists`** — tolerates every taint, so the agent
  also lands on control-plane nodes (`node-role.kubernetes.io/control-plane`).
  Remove this if you only want worker nodes.
- **`hostNetwork: true` / `hostPort: 9100`** — the pod binds the node's port
  9100 directly; you scrape `http://<node-ip>:9100/metrics`.
- **`hostPID: true`** + read-only `/proc`, `/sys`, `/` hostPath mounts — gives
  the exporter visibility into host processes and filesystems without write
  access.
- `mountPropagation: HostToContainer` on `/` — keeps host mounts visible.
- Prometheus scrape annotations on the pod template (`prometheus.io/scrape`).

## Deploy

```bash
kubectl apply -f manifests.yaml
kubectl rollout status daemonset/node-exporter -n monitoring
```

## Verify

```bash
kubectl get daemonset -n monitoring
# DESIRED should equal the number of nodes, READY must match
kubectl get pods -n monitoring -o wide   # one pod per node
```

Check metrics:

```bash
kubectl port-forward -n monitoring ds/node-exporter 9100:9100
curl -s http://localhost:9100/metrics | head
```

Or directly from a node: `curl -s http://<node-ip>:9100/metrics`.

## Customize

- **Different agent** (Fluent Bit, etc.): swap image/args. Log shippers
  usually mount `/var/log` and `/var/lib/docker/containers` read-only instead
  of `/proc`, and don't need `hostNetwork`.
- **Only worker nodes**: delete the `tolerations` block (or narrow it to the
  taints you actually want to tolerate).
- **Resource cost**: one agent pod per node — keep requests small, as here.
- **With Prometheus Operator**: instead of annotations, create a
  `ServiceMonitor` or `Probe` pointing at the node IPs.

## Debug

```bash
kubectl logs -n monitoring ds/node-exporter --tail=50
kubectl describe pod -n monitoring -l app=node-exporter
kubectl get pods -n monitoring -o wide    # compare nodes vs nodes Ready
```

A pod `Pending` on some node means the taint filter or resource requests
blocked scheduling there.

## Clean up

```bash
kubectl delete -f manifests.yaml
```
