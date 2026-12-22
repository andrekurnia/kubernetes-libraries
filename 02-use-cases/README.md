# 02 — Use Cases (complete stacks for real scenarios)

Whole systems built by combining the building blocks from `01-functions/`.
Each folder is a working multi-component deployment with its own architecture
diagram, deploy/verify walkthrough, customization guide, and production notes.

The table is ordered **from most common to rarest** — start at the top if
you're new; the bottom rows are specialized (and need special hardware or
niche protocols).

| Tier | Folder | Use case | Components | Extra prerequisites |
|---|---|---|---|---|
| **Common** | [fullstack-app/](fullstack-app/README.md) | Three-tier web app (SaaS starter) | Frontend + API + PostgreSQL + Redis + Ingress | StorageClass (ingress-nginx optional) |
| **Common** | [wordpress-blog/](wordpress-blog/README.md) | Self-hosted CMS / blog | WordPress + MySQL, both on persistent volumes | StorageClass |
| **Common** | [monitoring-stack/](monitoring-stack/README.md) | Observability for the cluster | Prometheus + Grafana + RBAC + auto-discovery | StorageClass |
| **Popular** | [log-pipeline-loki/](log-pipeline-loki/README.md) | Centralized logs from every pod | Fluent Bit DaemonSet -> Loki -> Grafana | StorageClass |
| **Popular** | [database-backup-cronjob/](database-backup-cronjob/README.md) | Scheduled DB backups + tested restore | Postgres StatefulSet + `pg_dump` CronJob + backup PVC + restore Job | StorageClass |
| **Popular** | [git-server-gitea/](git-server-gitea/README.md) | Self-hosted Git server | Gitea + PostgreSQL, persistent repos | StorageClass |
| **Popular** | [llm-inference-ollama/](llm-inference-ollama/README.md) | Self-hosted LLM API (OpenAI-compatible) | Ollama on CPU + model PVC | StorageClass; ~4GiB+ free RAM (GPU optional) |
| **Niche** | [etl-batch-pipeline/](etl-batch-pipeline/README.md) | Scheduled data pipeline | Extract CronJob -> shared PVC -> Transform Job | StorageClass |
| **Niche** | [gpu-training-job/](gpu-training-job/README.md) | Batch ML training on GPUs | GPU Job + checkpoint PVC | **GPU nodes + NVIDIA device plugin** |
| **Rare** | [mqtt-iot-broker/](mqtt-iot-broker/README.md) | IoT telemetry broker | Mosquitto (MQTT + WebSocket) + persistence PVC | StorageClass |

## Tier guide

- **Common** — every cluster team eventually needs these; they are the
  canonical "how do I run X" stacks.
- **Popular** — very frequent in production; each one replaces a paid SaaS
  (logs, backups, Git hosting, LLM API).
- **Niche** — common in data/platform teams but not for the average app.
- **Rare** — specialized domain or hardware (IoT MQTT, GPU training).

## How to read a use-case template

Each README has the same flow so you can pick any folder and start:

1. **Architecture** — ASCII diagram of how traffic/data flows.
2. **What's inside** — resource table + why each design decision was made.
3. **Prerequisites** — what the cluster must have (storage, controller, GPU…).
4. **Deploy / Verify** — exact commands and expected output, including
   "prove it works" tests (persistence after pod deletion, config injection,
   data path end to end).
5. **Customize** — swap demo images for your app, add TLS, backups, scaling.
6. **Debug / Clean up** — plus production notes on what to replace.

## Mixing use cases

The use cases compose — they are designed to run side by side, each in its own
namespace:

| Template | Namespace |
|---|---|
| fullstack-app | `fullstack` |
| wordpress-blog | `blog` |
| monitoring-stack | `monitoring` |
| log-pipeline-loki | `logging` |
| database-backup-cronjob | `dbbackup` |
| git-server-gitea | `git` |
| llm-inference-ollama | `ai` |
| etl-batch-pipeline | `etl` |
| gpu-training-job | `ml` |
| mqtt-iot-broker | `iot` |

Example combinations:

- `monitoring-stack` + `log-pipeline-loki`: metrics and logs in the same
  cluster (the Loki stack ships its own Grafana; point it at the same instance
  if you prefer one UI).
- `database-backup-cronjob` + `git-server-gitea`: the dump CronJob pattern
  (pg_dump + PVC + retention) works for Gitea's PostgreSQL too, plus
  `gitea dump` for repos.
- `git-server-gitea` + `../03-advanced/gitops-argocd/`: host the GitOps repo
  on your own Gitea and let Argo CD sync from it.
- `gpu-training-job` + `llm-inference-ollama`: train on GPUs, serve on the same
  models (add the same GPU toleration/limit to the Ollama Deployment).

> `monitoring-stack` and `01-functions/daemonset-agent` deliberately share the
> `monitoring` namespace — apply the daemonset template as an add-on to give
> Prometheus node metrics (see monitoring-stack README step 5).
