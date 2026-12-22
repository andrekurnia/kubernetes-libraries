# 03 — Advanced Scenarios (production operations and safety)

Patterns you reach for *after* the app works: TLS automation and releases,
graceful lifecycle, network and pod security, tenant isolation, high
availability, autoscaling, batch parallelism, GitOps, environment packaging,
and production debugging. Each folder is a focused, self-contained example of
one operational technique.

Ordered **from most common to rarest** — the top rows are things almost every
production cluster needs; the bottom rows are specialized or need extra
infrastructure.

| Tier | Folder | Scenario | What you learn | Extra prerequisite |
|---|---|---|---|---|
| **Common** | [automatic-tls-cert-manager/](automatic-tls-cert-manager/README.md) | HTTPS certificates that issue and renew themselves | cert-manager ClusterIssuer + Ingress annotation -> TLS Secret; self-signed vs CA vs ACME | **cert-manager** + ingress-nginx |
| **Common** | [graceful-shutdown/](graceful-shutdown/README.md) | Zero-dropped-request restarts | preStop + SIGTERM trap + terminationGracePeriodSeconds; observe the timeline | — |
| **Common** | [network-policy-lockdown/](network-policy-lockdown/README.md) | Zero-trust networking | Default-deny + paired egress/ingress allows + DNS allow | CNI that enforces NetworkPolicy |
| **Common** | [pod-security-standards/](pod-security-standards/README.md) | Blocking insecure pods | Pod Security Admission (`restricted`), warn/audit/enforce rollout | Kubernetes >= 1.25 |
| **Common** | [multi-tenant-namespace/](multi-tenant-namespace/README.md) | Handing a namespace to a team | RBAC Role/RoleBinding + ResourceQuota + LimitRange together | — |
| **Common** | [ha-scheduling/](ha-scheduling/README.md) | Survive node loss and drains | topologySpreadConstraints + PodDisruptionBudget + PriorityClass | Multi-node cluster to observe |
| **Common** | [hpa-behavior-tuning/](hpa-behavior-tuning/README.md) | Scale fast on load, shrink slowly after | HPA v2 `behavior` policies, stabilization windows, utilization vs requests | metrics-server |
| **Common** | [gitops-argocd/](gitops-argocd/README.md) | Git as the source of truth | Argo CD `Application`: auto-sync, prune, selfHeal drift reversal | **Argo CD installed** + a Git repo |
| **Common** | [kustomize-overlays/](kustomize-overlays/README.md) | Deploy the same app per environment | base + dev/prod overlays with `kubectl apply -k` | — |
| **Popular** | [blue-green-release/](blue-green-release/README.md) | Instant-cutover releases | Two colors behind one Service; switch/rollback by patching the selector | — |
| **Popular** | [canary-release/](canary-release/README.md) | Weighted traffic split | ingress-nginx canary annotations (weight/header/cookie), gradual rollout | ingress-nginx |
| **Popular** | [keda-queue-autoscaling/](keda-queue-autoscaling/README.md) | Scale workers on queue depth | ScaledObject + Redis list trigger, scale to zero | KEDA installed |
| **Popular** | [parallel-indexed-job/](parallel-indexed-job/README.md) | Shard a batch across workers | Indexed Job: `completionMode: Indexed`, shard index env, waves via parallelism | — |
| **Niche** | [debugging-ephemeral-containers/](debugging-ephemeral-containers/README.md) | Debug pods with no shell | `kubectl debug` ephemeral containers (target/copy/node modes) | Kubernetes >= 1.25 |

## Tier guide

- **Common** — baseline production hygiene; most clusters should have every
  one of these in some form.
- **Popular** — deploy-strategy and scaling patterns that show up in most
  platform teams once they have real traffic or batch load.
- **Niche** — specialized troubleshooting technique used ad hoc during
  incidents.

## Suggested learning order

1. **Lifecycle & release safety** — `graceful-shutdown/`, then
   `blue-green-release/`, `canary-release/`
2. **TLS & edge** — `automatic-tls-cert-manager/`
3. **Security & tenancy** — `pod-security-standards/`,
   `network-policy-lockdown/`, `multi-tenant-namespace/`
4. **Resilience** — `ha-scheduling/`
5. **Scaling & batch** — `hpa-behavior-tuning/`, then
   `keda-queue-autoscaling/` (after `01-functions/worker-queue/`) and
   `parallel-indexed-job/`
6. **Delivery & packaging** — `kustomize-overlays/`, then `gitops-argocd/`
   (which deploys the prod overlay from this library)
7. **On-call debugging** — `debugging-ephemeral-containers/`

## Common pitfalls these templates guard against

- Rolling out to the wrong color / forgetting a stale canary left at 100%.
- NetworkPolicy that blocks DNS (forgot port 53 egress) or allows only one side
  of a connection (policies need both egress on the source and ingress on the
  destination).
- ResourceQuota without LimitRange: pods get rejected for "must specify limits".
- Enforcing `restricted` Pod Security without first testing existing workloads
  (use the `warn`/`audit` modes first).
- Relying on PDB to survive node crashes (PDBs only cover *voluntary*
  disruptions like drains).
- HPA with no `resources.requests` -> `<unknown>` utilization and no scaling;
  or CPU limits mistaken for the utilization base (it's requests).
- Self-signed cert-manager certs treated as trusted (they encrypt but browsers
  still warn; use a CA or ACME for real clients).
- Pods that ignore SIGTERM and get SIGKILLed at the grace deadline.
- Indexed Job shards that are not idempotent (a retry re-runs the same index).
- Deleting an Argo CD `Application` without knowing its finalizer cascades the
  delete to every synced resource.

Each folder's README covers its own pitfalls, verification commands, and
cleanup.
