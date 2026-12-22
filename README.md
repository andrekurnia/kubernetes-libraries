# Kubernetes Workload Template Library

Copy-pasteable, production-shaped Kubernetes manifests with complete how-to
guides. The library is split into three sections by **what question the
template answers**:

| Section | Question it answers | Contents |
|---|---|---|
| **[01-functions/](01-functions/README.md)** | *"How do I run this kind of workload?"* | 8 single-purpose building blocks, one per Kubernetes workload pattern |
| **[02-use-cases/](02-use-cases/README.md)** | *"How do I build this system?"* | 10 complete stacks assembled from the building blocks |
| **[03-advanced/](03-advanced/README.md)** | *"How do I operate it safely at scale?"* | 14 production patterns: TLS, lifecycle, security, tenancy, HA, autoscaling, batch, GitOps, packaging, debugging |

Every template folder contains a `README.md` and one or more manifest files
(`manifests.yaml` by default; a few templates have extra files such as
`transform-job.yaml` or `application.yaml`). READMEs share the same structure:
**what's inside -> prerequisites -> deploy -> verify -> customize -> debug ->
clean up**.

**Ordering**: `01-functions/` is grouped by workload type; `02-use-cases/` and
`03-advanced/` are ordered **from most common to rarest** (tier column in
their tables) so you can start at the top and go as deep as you need.

---

## 01 — Functions (by workload purpose)

| Template | Use it for | Workload | Key extras |
|---|---|---|---|
| [web-static/](01-functions/web-static/README.md) | Static website / landing page | Deployment | ConfigMap content, hardened nginx, probes |
| [api-service/](01-functions/api-service/README.md) | HTTP API / backend service | Deployment | Service, Ingress + TLS, HPA, PDB, ConfigMap + Secret |
| [worker-queue/](01-functions/worker-queue/README.md) | Queue consumer / background worker | Deployment | Graceful shutdown, no Service |
| [cronjob/](01-functions/cronjob/README.md) | Scheduled task | CronJob | Concurrency policy, history limits, timezone |
| [job-migration/](01-functions/job-migration/README.md) | One-shot task (migrations, backfills) | Job | Retries, deadline, TTL cleanup, CI gate |
| [statefulset-db/](01-functions/statefulset-db/README.md) | Database / stateful service | StatefulSet | Headless Service, volumeClaimTemplate, Postgres |
| [daemonset-agent/](01-functions/daemonset-agent/README.md) | Node-level agent (exporter, log shipper) | DaemonSet | hostNetwork, hostPath, all-taint toleration |
| [sidecar-proxy/](01-functions/sidecar-proxy/README.md) | Helper container beside an app | Deployment (multi-container) | Shared localhost + volumes, nginx proxy |

## 02 — Use Cases (complete stacks, ordered common -> rare)

| Tier | Template | Scenario | Prerequisites |
|---|---|---|---|
| Common | [fullstack-app/](02-use-cases/fullstack-app/README.md) | Frontend + API + PostgreSQL + Redis + Ingress | StorageClass; ingress-nginx optional |
| Common | [wordpress-blog/](02-use-cases/wordpress-blog/README.md) | WordPress + MySQL, persistent | StorageClass |
| Common | [monitoring-stack/](02-use-cases/monitoring-stack/README.md) | Prometheus + Grafana with auto-discovery | StorageClass |
| Popular | [log-pipeline-loki/](02-use-cases/log-pipeline-loki/README.md) | Fluent Bit -> Loki -> Grafana centralized logs | StorageClass |
| Popular | [database-backup-cronjob/](02-use-cases/database-backup-cronjob/README.md) | Nightly `pg_dump` CronJob + retention + restore drill | StorageClass |
| Popular | [git-server-gitea/](02-use-cases/git-server-gitea/README.md) | Gitea + PostgreSQL self-hosted Git | StorageClass |
| Popular | [llm-inference-ollama/](02-use-cases/llm-inference-ollama/README.md) | Ollama LLM API on CPU + model PVC | StorageClass; ~4GiB+ RAM (GPU optional) |
| Niche | [etl-batch-pipeline/](02-use-cases/etl-batch-pipeline/README.md) | Extract CronJob -> shared PVC -> Transform Job | StorageClass |
| Niche | [gpu-training-job/](02-use-cases/gpu-training-job/README.md) | PyTorch training Job on GPU + checkpoint PVC | GPU nodes + NVIDIA device plugin |
| Rare | [mqtt-iot-broker/](02-use-cases/mqtt-iot-broker/README.md) | Mosquitto MQTT + WebSocket broker, persistent | StorageClass |

Full descriptions, tier guide and namespace list:
[02-use-cases/README.md](02-use-cases/README.md).

## 03 — Advanced Scenarios (operations at scale, ordered common -> rare)

| Tier | Template | Scenario | Prerequisites |
|---|---|---|---|
| Common | [automatic-tls-cert-manager/](03-advanced/automatic-tls-cert-manager/README.md) | cert-manager issues + renews Ingress TLS certs (self-signed, CA, ACME) | cert-manager + ingress-nginx |
| Common | [graceful-shutdown/](03-advanced/graceful-shutdown/README.md) | preStop + SIGTERM handling, observable termination timeline | — |
| Common | [network-policy-lockdown/](03-advanced/network-policy-lockdown/README.md) | Default-deny networking + explicit allows | CNI enforcing NetworkPolicy (Calico/Cilium/Antrea, k3s) |
| Common | [pod-security-standards/](03-advanced/pod-security-standards/README.md) | Pod Security Admission `restricted` | Kubernetes >= 1.25 |
| Common | [multi-tenant-namespace/](03-advanced/multi-tenant-namespace/README.md) | RBAC + ResourceQuota + LimitRange for one team | — |
| Common | [ha-scheduling/](03-advanced/ha-scheduling/README.md) | Spread across nodes/zones, PDB, PriorityClass | Multi-node cluster to observe spread/drain |
| Common | [hpa-behavior-tuning/](03-advanced/hpa-behavior-tuning/README.md) | HPA v2 behavior: fast scale-up, slow scale-down | metrics-server |
| Common | [gitops-argocd/](03-advanced/gitops-argocd/README.md) | Argo CD Application: auto-sync, prune, selfHeal | Argo CD installed + a Git repo |
| Common | [kustomize-overlays/](03-advanced/kustomize-overlays/README.md) | base + dev/prod overlays via `kubectl apply -k` | — |
| Popular | [blue-green-release/](03-advanced/blue-green-release/README.md) | Instant-cutover releases, instant rollback | — |
| Popular | [canary-release/](03-advanced/canary-release/README.md) | Weighted traffic split to a new version | ingress-nginx |
| Popular | [keda-queue-autoscaling/](03-advanced/keda-queue-autoscaling/README.md) | Scale workers on Redis queue depth | KEDA installed (Helm; steps in README) |
| Popular | [parallel-indexed-job/](03-advanced/parallel-indexed-job/README.md) | Indexed Job: static sharding across workers | — |
| Niche | [debugging-ephemeral-containers/](03-advanced/debugging-ephemeral-containers/README.md) | `kubectl debug` for pods without a shell, copies, node debug | Kubernetes >= 1.25 |

Full descriptions, tier guide and learning order:
[03-advanced/README.md](03-advanced/README.md).

---

## Which one do I pick?

1. **Just need to run one workload?** Start in `01-functions/`.
2. **Need a whole application?** Start in `02-use-cases/`; it already composes
   the `01` pieces (and shows how), then swap your own images in.
3. **Worried about releases, security, isolation, HA, or scaling?** Add the
   matching pattern from `03-advanced/` to whatever you built in 01 or 02 —
   they are designed to combine. Examples:
   - `api-service` + `blue-green-release` -> safe API releases
   - `api-service` + `graceful-shutdown` + `hpa-behavior-tuning` -> drains
     cleanly and scales on load
   - `fullstack-app` + `network-policy-lockdown` -> only frontend->api->db allowed
   - `fullstack-app` + `automatic-tls-cert-manager` -> HTTPS issued and renewed
     automatically
   - `worker-queue` + `keda-queue-autoscaling` -> workers scale with the queue
   - `multi-tenant-namespace` + `pod-security-standards` -> hardened team namespace
   - `database-backup-cronjob` + `monitoring-stack` -> alert when a dump job fails
   - `git-server-gitea` + `gitops-argocd` -> self-hosted Git that drives GitOps
   - `kustomize-overlays` + `gitops-argocd` -> Argo CD syncs the prod overlay
     from Git (the `gitops-argocd` template does exactly this)
   - `statefulset-db` + `parallel-indexed-job` -> sharded batch processing
   - Any template + `kustomize-overlays` -> one base, dev and prod overlays

## Conventions used everywhere

- **Self-contained**: every template creates its own Namespace and only uses
  small official demo images (busybox, nginx-unprivileged, http-echo, redis,
  postgres, mysql, wordpress, prometheus, grafana, node-exporter, pytorch,
  gitea, loki, fluent-bit, ollama, mosquitto). Nothing gets installed in
  `default` or `kube-system`.
- **Namespaces are unique per template** so templates can be applied side by
  side:
  - 01-functions: `website`, `api`, `worker`, `cron`, `app`, `data`,
    `monitoring`, `sidecar`
  - 02-use-cases: `fullstack`, `blog`, `monitoring`, `logging`, `dbbackup`,
    `git`, `ai`, `etl`, `ml`, `iot`
  - 03-advanced: `bluegreen`, `canary`, `secure`, `team-alpha`,
    `psa-restricted`, `ha`, `autoscale`, `dev`, `prod`, `tls-demo`, `drain`,
    `hpa`, `batch`, `debug`
  - (`monitoring` is shared on purpose by `monitoring-stack` and
    `daemonset-agent` as an add-on pair.)
- **Same README skeleton** in every folder so you always know where to look.
- **Production-shaped, not production-complete**: probes, resources, rolling
  updates, securityContext, PDB/HPA where relevant — but single-instance demo
  databases, placeholder secrets in `stringData`, and no TLS certificates by
  default (except the cert-manager template). Each README's customize section
  lists what to replace for production.
- **Shared assumptions**: Kubernetes **v1.27+** (CronJob `timeZone`, stable Pod
  Security Admission, `autoscaling/v2`, Indexed Jobs); a default StorageClass
  for the templates that create PVCs; `ingress-nginx` where Ingress features
  are used (optional unless stated); a few templates need extra operators
  (cert-manager, Argo CD, KEDA, metrics-server, an enforcing CNI) — each lists
  the prerequisite and, where practical, the install commands.

## Common workflow

```bash
cd <section>/<template>

kubectl apply -f manifests.yaml          # deploy
kubectl get all -n <namespace>           # verify
kubectl apply -f manifests.yaml          # re-apply after edits
kubectl delete -f manifests.yaml         # tear down (READMEs note PVCs that survive)
```

For `kustomize-overlays/` use `-k <overlay-dir>` instead of `-f manifests.yaml`.
A few templates have additional files the README applies explicitly:
`etl-batch-pipeline/transform-job.yaml`, `gitops-argocd/application.yaml`.

## Shared building blocks across templates

| Need | Pattern | See |
|---|---|---|
| Config without rebuilding the image | ConfigMap + `envFrom` / volume mount | `api-service`, `web-static`, `fullstack-app` |
| Secrets | Secret + `secretKeyRef` (create out of band, never commit real values) | `api-service`, `wordpress-blog`, `statefulset-db` |
| Zero-downtime rollout | `maxUnavailable: 0` + readinessProbe | `web-static`, `api-service`, `fullstack-app` |
| Graceful termination | preStop + SIGTERM handling + terminationGracePeriodSeconds | `graceful-shutdown`, `worker-queue` |
| Health checks | readiness (traffic gate) + liveness (restart) | all long-running templates |
| Resource safety | `requests` (scheduling) + `limits` (cap) | all templates |
| Hardening | non-root, `readOnlyRootFilesystem`, `drop: ALL`, no privilege escalation | `web-static`, `sidecar-proxy`, `pod-security-standards` |
| External traffic | Service + Ingress (or NodePort) | `api-service`, `fullstack-app` |
| HTTPS certificates | cert-manager ClusterIssuer + Ingress annotation | `automatic-tls-cert-manager` |
| Rollback | `rollout undo`, blue-green selector flip, canary abort | `api-service`, `blue-green-release`, `canary-release` |
| Autoscaling | HPA v2 + `behavior` policies; KEDA for queue depth | `hpa-behavior-tuning`, `keda-queue-autoscaling` |
| Database backups | `pg_dump` CronJob + separate PVC + retention + restore drill | `database-backup-cronjob` |
| Centralized logs | Fluent Bit DaemonSet -> Loki -> Grafana | `log-pipeline-loki` |
| Batch parallelism | Indexed Job shards (`JOB_COMPLETION_INDEX`) | `parallel-indexed-job` |
| GitOps delivery | Argo CD `Application` with auto-sync/selfHeal/prune | `gitops-argocd` |
| Debug pods without a shell | `kubectl debug` ephemeral containers | `debugging-ephemeral-containers` |

## Deliberately not bundled (use the dedicated tool)

The library *integrates* with these tools where a template needs them
(cert-manager, Argo CD, KEDA, metrics-server are installed as prerequisites in
the relevant READMEs) but does not try to replace them:

- **Chart packaging / templating**: Helm; Kustomize overlays are covered in
  `03-advanced/kustomize-overlays/`.
- **HA databases, Kafka, Elasticsearch, etc.**: operators (CloudNativePG,
  Strimzi, ECK…) — the templates use single-instance demo databases on
  purpose.
- **Production log/metrics/trace platforms at scale**: the Loki and
  Prometheus+Grafana stacks here are single-replica demos on filesystem PVCs;
  for production use their Helm charts / Grafana Alloy / object storage.
- **Service mesh / progressive delivery automation**: Istio, Linkerd, Argo
  Rollouts, Flagger (the canary/blue-green templates use plain Kubernetes +
  ingress-nginx so you can see the mechanics).
- **Full GitOps platforms**: Argo CD's ApplicationSet/app-of-apps, Flux, and
  policies beyond the single Application shown.

## Validating the manifests in this library

These manifests follow Kubernetes API schemas for v1.27+, but they are
templates and were not applied to a live cluster when written. Every push is
checked by a GitHub Actions workflow
([.github/workflows/validate-manifests.yaml](.github/workflows/validate-manifests.yaml)):
all YAML files are validated with `kubeconform -strict` (custom resources
without a public schema are skipped via `-ignore-missing-schemas`), and the
`kustomize-overlays` dev/prod overlays are built with `kubectl kustomize` and
validated too. Before trusting a template on a shared cluster, still run a
server-side dry run:

```bash
kubectl apply --dry-run=server -f manifests.yaml
```

For CRD-based templates, install the prerequisite first:
`automatic-tls-cert-manager` needs cert-manager, `gitops-argocd` needs Argo CD,
`keda-queue-autoscaling` needs KEDA, `gpu-training-job` needs GPU nodes +
device plugin, and `llm-inference-ollama` pulls models at runtime.

## Adding your own template

1. Pick the section and copy an existing folder as the starting shape
   (`manifests.yaml` + `README.md`).
2. Keep the README skeleton: what's inside -> prerequisites -> deploy ->
   verify -> customize -> debug -> clean up.
3. Use a unique Namespace and small official images; keep secrets as
   placeholders in `stringData` (`change-me-...`).
4. Add a row to that section's README table (with its tier) and commit — the
   validate workflow checks the YAML on push.

## License

MIT — see [LICENSE](LICENSE). Use, modify and share freely.
