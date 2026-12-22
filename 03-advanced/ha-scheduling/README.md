# Advanced: High-Availability Scheduling (spread + PDB + priority)

Make a stateless service survive node failures and maintenance: replicas are
spread across nodes and zones, a PodDisruptionBudget protects it during
voluntary evictions (drains/upgrades), and a PriorityClass lets it preempt
less important workloads when capacity is tight.

All manifests live in [manifests.yaml](manifests.yaml).

---

## The three mechanisms

| Mechanism | Protects against | How it works |
|---|---|---|
| **topologySpreadConstraints** | Losing all pods on one node/zone | Scheduler spreads pods evenly across `topologyKey` domains; `maxSkew` is the allowed difference between domains |
| **PodDisruptionBudget** | Draining a node takes the whole service down | Kubelet's eviction API refuses to evict below `minAvailable` (or above `maxUnavailable`) |
| **PriorityClass** | Getting starved out when the cluster is full | Higher-priority pending pods may **preempt** (evict) lower-priority pods to get scheduled |

Key facts to keep straight:

- **PDB only guards voluntary disruptions** — `kubectl drain`, cluster
  autoscaler scale-down, node upgrades. Crashes, `kubectl delete pod`, or a
  node dying do **not** consult the PDB. Replica count + spreading handle those.
- **`whenUnsatisfiable: ScheduleAnyway` = soft** (try to spread, but schedule
  even if it can't). `DoNotSchedule` = hard (leave the pod `Pending` instead of
  violating `maxSkew`). This template uses soft so pods never hang on small
  clusters; switch to `DoNotSchedule` when capacity is guaranteed.
- **`maxSkew: 1`** — the most-populated domain may have at most 1 more pod than
  the least-populated one.
- **`topology.kubernetes.io/zone` is only real on multi-zone clusters** (most
  cloud providers label nodes with it). On a single-zone/on-prem cluster
  without that label, the zone rule is trivially satisfied (one domain) and
  only the hostname rule has effect. Check your nodes:

  ```bash
  kubectl get nodes -L topology.kubernetes.io/zone,kubernetes.io/hostname
  ```

- **Priority values**: higher number = more important; `100000` is above
  defaults (default pods have priority 10000 or the global default). Preemption
  is enabled by default (`preemptionPolicy: PreemptLowerPriority`).
- **`minAvailable: 4` of 6 replicas** allows up to 2 pods to be voluntarily
  disrupted at once (e.g. one node draining its 2-3 pods, then it must wait
  until replacements are Ready on other nodes).

## What's inside

| Resource | Purpose |
|---|---|
| PriorityClass `ha-critical` (cluster-scoped) | Priority 100000 for critical services |
| Namespace `ha` | Isolation |
| ConfigMap `web-content` | Demo page |
| Deployment `web` | 6 replicas, spread across nodes + zones, `minReadySeconds: 10`, priority `ha-critical` |
| PDB `web` | At least 4 pods always available during drains |
| Service `web` | ClusterIP :80 |

## 1. Deploy

```bash
kubectl apply -f manifests.yaml
kubectl rollout status deployment/web -n ha
kubectl get pods -n ha -o wide
kubectl get pdb -n ha
kubectl get priorityclass ha-critical
```

## 2. Verify spreading

On a multi-node cluster (`kubectl get nodes` shows > 1), pods should be
distributed roughly equally:

```bash
kubectl get pods -n ha -o wide --sort-by=.spec.nodeName
```

With fewer than 6 nodes some nodes hold 2 pods, but `maxSkew: 1` keeps the
counts within 1 of each other while capacity allows. On a single-node cluster
(e.g. default kind/minikube), all 6 pods land on the one node and the PDB
shows `ALLOWED DISRUPTIONS: 0` — expected, since evicting would dip below 4
and there is nowhere else to go.

Inspect the scheduler's view of a pod:

```bash
kubectl describe pod -n ha -l app=web | grep -A4 "Topology Spread Constraints\|Priority"
```

## 3. Verify the PDB during a drain (multi-node cluster)

```bash
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data
```

- The node's pods are evicted one by one while `minAvailable: 4` holds.
- If draining would push Ready pods below 4, the eviction hangs (kubectl
  reports it cannot evict); it proceeds once the 6 original pods are
  re-created and Ready on the remaining nodes.
- Recover the node:

```bash
kubectl uncordon <node-name>
```

Watch the PDB state during the drain:

```bash
kubectl get pdb web -n ha -w
# ALLOWED DISRUPTIONS: counts how many evictions are permitted right now (ready - minAvailable)
```

## 4. Verify priority preemption (optional, needs a filled cluster)

Priority only matters when a node cannot fit a new pod. Rough test: on a small
cluster, temporarily create several low-priority pods that fill remaining
capacity, then scale `web` up. The pending `web` pods (priority 100000) preempt
(evict) the low-priority pods to fit:

```bash
kubectl scale deployment/web -n ha --replicas=8
kubectl get events -n ha --sort-by=.lastTimestamp | grep -i preempt
# SuccessfulCreate / ... Preempted by default/web-xxxx on node ...
```

Clean up: `kubectl scale deployment/web -n ha --replicas=6`.

Preemption is for **critical services**. Do not give high priority to batch
jobs; it is safer to put batch work in lower priority classes instead.

## 5. Customize

- **Hard spreading**: change `whenUnsatisfiable: DoNotSchedule`. Pods stay
  `Pending` rather than co-locating when the constraint can't be met — use on
  clusters with guaranteed capacity across zones.
- **Why not podAntiAffinity?** `requiredDuringScheduling` anti-affinity with
  `topologyKey: hostname` is the older way to say "one pod per node" (hard, no
  skew tolerance). Soft spread is preferred for N replicas; anti-affinity is
  useful when you need strict one-per-node.
- **`maxSkew`/replicas**: with 6 replicas and `maxSkew: 1` on 3 zones you get
  2 per zone; on 4 zones you'd get 2/2/1/1.
- **PDB as `maxUnavailable: 1`** is an alternative when you want "at most one
  pod evicted at a time" regardless of replica count.
- **Deployment strategy**: `maxUnavailable: 0`, `maxSurge: 1`, plus
  `minReadySeconds: 10` — rollout continues only after new pods stay Ready for
  10 seconds, limiting flapping releases.

## 6. Debug

```bash
kubectl describe pod -n ha -l app=web | sed -n '/Events:/,$p'
kubectl get events -n ha --sort-by=.lastTimestamp
```

- Pods `Pending` with `topology-spread` in the event -> you set
  `DoNotSchedule` and the cluster lacks nodes/zones/labels; check the event
  message for `maxSkew` details.
- `kubectl drain` stuck -> `kubectl get pdb web -n ha` shows
  `ALLOWED DISRUPTIONS: 0`; wait for pods to reschedule, or (deliberately)
  `kubectl drain --disable-eviction` to bypass PDBs — avoid in production.
- Zone spread not visible -> nodes lack `topology.kubernetes.io/zone` labels.

## 7. Clean up

```bash
kubectl delete -f manifests.yaml
kubectl delete priorityclass ha-critical
```

(PriorityClass is cluster-scoped and is in the manifest, so `delete -f`
removes it too — the second line is a safety net.)
