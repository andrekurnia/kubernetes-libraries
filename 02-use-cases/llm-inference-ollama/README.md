# Use Case: Self-Hosted LLM Inference (Ollama)

Serve open-weight language models inside the cluster on plain CPUs — no GPU
and no external API. Ollama exposes an OpenAI-compatible REST API on port 11434
and stores model weights on a PVC so they survive restarts.

All manifests live in [manifests.yaml](manifests.yaml).

---

## Architecture

```
 [ client / app pod ] --HTTP--> [ Service: ollama ] :11434
                                      |
                              [ Deployment: ollama ]
                                      |
                              [ PVC: ollama-models 30Gi ]  /models/<model files>
```

## What's inside

| Resource | Purpose |
|---|---|
| PVC `ollama-models` (30Gi) | Model weights (each model is 0.6–8 GB+) |
| Deployment `ollama` | 1 replica, **Recreate** (RWO PVC), 4 CPU / 8 GiB cap |
| Service `ollama` | ClusterIP :11434 — the API endpoint |

Key points:

- **CPU-only works, just slowly.** Tiny models (e.g. `tinyllama`) answer in a
  few seconds; 7–8B models are usable but slow. For real throughput, schedule
  on a GPU node (see Customize).
- **Sizing**: a model needs roughly its file size in RAM — `tinyllama` ~0.7 GB,
  `llama3.1:8b` ~4.7 GB (look at `requests`/`limits` and raise memory to fit).
- **`Recreate`** because the model PVC is `ReadWriteOnce`. Do not scale this
  Deployment above 1 without moving to shared storage (RWX) or external DB.
- **Pin the image for production**: `ollama/ollama:latest` is used here so the
  demo never goes stale; pin a specific tag in your cluster.
- The image runs as root by default (it needs to write model blobs); it is not
  part of the hardened templates.
- **No authentication.** Never expose this Service publicly without a proxy
  that enforces auth (the API can pull models and burn your disk/CPU).

## Prerequisites

- Default StorageClass (30Gi PVC).
- A node with at least ~4 GiB free RAM and 2+ free CPUs (8 GiB RAM for 8B models).

## 1. Deploy

```bash
kubectl apply -f manifests.yaml
kubectl rollout status deployment/ollama -n ai --timeout=180s
kubectl get svc -n ai
```

## 2. Pull a small model

Models download into `/models` on the PVC. Pull the tiny demo model first:

```bash
kubectl exec -n ai deployment/ollama -- ollama pull tinyllama
kubectl exec -n ai deployment/ollama -- ollama list
```

> First pull downloads ~640 MB — takes a while depending on egress. Try
> `llama3.1:8b` afterwards if your node has ~8 GiB RAM free (watch it evict/oom
> otherwise).

## 3. Call the API

```bash
kubectl port-forward -n ai service/ollama 11434:11434
```

In a second terminal:

```bash
curl -s http://localhost:11434/api/tags

curl -s http://localhost:11434/api/generate -d '{
  "model": "tinyllama",
  "prompt": "Why is the sky blue?",
  "stream": false
}'
```

The JSON response has a `response` field with the generated text. To consume
from another pod in the cluster, use `http://ollama.ai.svc.cluster.local:11434`
and the OpenAI-compatible endpoint:

```bash
curl -s http://localhost:11434/v1/chat/completions -d '{
  "model": "tinyllama",
  "messages": [{"role": "user", "content": "Say hello"}]
}'
```

## 4. Customize

- **GPU inference**: add a GPU to the container and a toleration for your GPU
  nodes (needs the NVIDIA driver + container toolkit / GPU Operator):

  ```yaml
  tolerations:
    - key: nvidia.com/gpu
      operator: Exists
      effect: NoSchedule
  containers:
    - name: ollama
      resources:
        limits:
          nvidia.com/gpu: 1
  ```

  (and remove the CPU/memory limits or keep generous values). The same pattern
  as `../gpu-training-job/`.
- **Bigger models**: increase `limits.memory` to model size + ~1–2 GiB for
  overhead, and `limits.cpu`; requests should cover what the model needs to
  actually fit.
- **Web UI**: run Open WebUI (openwebui.com image) as another Deployment in
  `ai` pointing at `http://ollama.ai.svc.cluster.local:11434` (`OLLAMA_BASE_URL`
  env) with its own PVC.
- **Auth + exposure**: put an Ingress with auth (e.g. basic auth annotations
  or an auth proxy) in front; never expose 11434 directly.
- **Pull models at startup**: an initContainer or a CronJob running
  `ollama pull <model>` keeps models current; since weights live on the PVC
  it only downloads when the model/tag changes.
- **Embeddings**: `POST /api/embeddings` with `all-minilm` (tiny) for RAG;
  store vectors in a DB rather than in Ollama.

## 5. Debug

```bash
kubectl logs -n ai deployment/ollama --tail=50
kubectl describe pod -n ai -l app=ollama
kubectl exec -n ai deployment/ollama -- df -h /models
```

- Pod `OOMKilled` while loading a model -> memory limit too low; raise
  `limits.memory` or use a smaller model/quantized tag.
- `ollama pull` fails with disk full -> PVC too small; delete unused models
  with `ollama rm <model>` or grow the PVC.
- `curl` connection refused -> port-forward ended or pod not Ready; re-run and
  check `kubectl get pods -n ai`.
- Slow first token -> normal on CPU; check `kubectl top pod -n ai`.

## 6. Clean up

```bash
kubectl delete -f manifests.yaml
kubectl delete pvc -n ai ollama-models
```

The PVC keeps all downloaded model weights until deleted.
