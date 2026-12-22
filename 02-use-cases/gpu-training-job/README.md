# Use Case: GPU Training / Batch ML Job

Run-to-completion machine-learning workload on a GPU node: a PyTorch container
requests one GPU, trains a tiny demo loop, and writes a checkpoint to a
PersistentVolumeClaim so the result outlives the pod.

All manifests live in [manifests.yaml](manifests.yaml).

---

## Important: this template needs GPU infrastructure

Unlike the other templates, this one **will not run on a CPU-only cluster** —
the pod stays `Pending` with `Insufficient nvidia.com/gpu`. That is the
correct Kubernetes behaviour, not a bug.

Requirements:

1. Worker nodes with NVIDIA GPUs and drivers installed.
2. An NVIDIA device plugin / GPU Operator exposing `nvidia.com/gpu` as a
   schedulable resource. Confirm with:

   ```bash
   kubectl describe node <gpu-node> | grep -i -A2 "Capacity\|Allocatable" | grep nvidia
   # or
   kubectl get nodes -o custom-columns='NAME:.metadata.name,GPU:.status.allocatable.nvidia\.com/gpu'
   ```

   If `nvidia.com/gpu` is missing, install the NVIDIA GPU Operator or the
   NVIDIA device plugin first.
3. A default StorageClass for the 20Gi PVC.

If you just want to see the mechanics work on CPU, change the image to
`pytorch/pytorch:2.4.1-cpu`, delete the `nvidia.com/gpu` line and the
tolerations, and run it — the script falls back to CPU automatically.

## What's inside

| Resource | Name | Purpose |
|---|---|---|
| Namespace | `ml` | Isolation |
| PVC | `training-data` (20Gi, ReadWriteOnce) | Dataset + checkpoint storage |
| Job | `train` | One-shot GPU training pod |

Key settings:

- **`limits: nvidia.com/gpu: 1`** — GPUs are extended resources: whole numbers
  only, and `requests` defaults to `limits` when omitted. The scheduler places
  the pod only on a node with a free GPU.
- **`tolerations` on `nvidia.com/gpu`** — GPU nodes are often tainted to keep
  normal workloads off them; this lets the training pod land there.
- **`restartPolicy: Never` + `backoffLimit: 1`** — a crashed training run is
  retried once as a fresh pod, then the Job is marked Failed.
- **`activeDeadlineSeconds: 3600`** — kills the run after 1 hour so a hung
  training job cannot occupy a GPU indefinitely. Raise for real workloads.
- **`ttlSecondsAfterFinished: 86400`** — the finished Job and its pod are
  garbage-collected after 24 hours. The PVC is **not** deleted.
- **Checkpoint to `/data/model.pt`** — written to the PVC, survives pod
  cleanup, and can be mounted by an inference or evaluation job later.

## 1. Deploy & run

```bash
kubectl apply -f manifests.yaml
kubectl get pod -n ml -w
# expect: Running on a GPU node
```

Watch the logs:

```bash
kubectl logs -n ml job/train -f
```

Expected output: `cuda available: True`, a GPU device name, ten `step n/10`
lines, then `training complete, saving checkpoint to /data/model.pt`.

Check completion and confirm the checkpoint landed on the PVC:

```bash
kubectl get job train -n ml          # COMPLETIONS 1/1
kubectl get pvc -n ml                # training-data Bound

kubectl run fs-check -n ml --rm -it --restart=Never --image=busybox:1.36 \
  --overrides='{"spec":{"containers":[{"name":"fs-check","image":"busybox:1.36","command":["ls","-la","/data"],"volumeMounts":[{"name":"data","mountPath":"/data"}]}],"volumes":[{"name":"data","persistentVolumeClaim":{"claimName":"training-data"}}]}}'
```

## 2. Customize

- **Your training code**: replace the inline `python -c` script with your
  entrypoint (`command: ["python", "train.py"]`) or bake it into your image.
  Keep writing artifacts to `/data` (the PVC mount): model checkpoints,
  metrics, logs.
- **More GPUs on one pod**: raise `nvidia.com/gpu` to 2/4/8 and adapt the code
  (`torch.cuda.device_count()`, `DistributedDataParallel`).
- **More than one pod / multi-node training**: this Job runs a single pod.
  For multi-node use an Indexed Job (`completionMode: Indexed` with
  `parallelism`/`completions`), or a training operator such as Kubeflow
  Training Operator, Ray, or Kueue for queuing and gang scheduling.
- **Datasets too big for the PVC**: mount an object-storage CSI driver
  (S3/GCS/Azure Blob) or preload data into the PVC with an initContainer.
- **Shared dataset across jobs**: `ReadWriteOnce` only mounts on one node at a
  time; use a `ReadWriteMany` StorageClass (NFS/CephFS) if multiple pods on
  different nodes must share it.
- **GPU sharing**: configuring the device plugin for time-slicing or MIG lets
  multiple small pods share one GPU. The pod spec stays the same.
- **Scheduling fairness**: on shared clusters, pair GPU Jobs with
  priorityClasses or a queue manager (Kueue) so training doesn't starve
  inference services. See `../03-advanced/ha-scheduling/` for priority classes.

## 3. Re-running the Job

A Job's pod template is immutable and its name is fixed, so re-applying after
editing does not create a new run:

```bash
kubectl delete job train -n ml --ignore-not-found
kubectl apply -f manifests.yaml
```

## 4. Debug

```bash
kubectl describe pod -n ml -l app=train
kubectl logs -n ml -l app=train --tail=100
kubectl get events -n ml --sort-by=.lastTimestamp
```

Typical failures:

- `Pending`, event `Insufficient nvidia.com/gpu` -> no GPU nodes, device
  plugin missing, or the GPU is held by another pod.
- `Pending`, event `didn't match Pod's node affinity/selector` or untolerated
  taint -> the GPU node has a different taint key than `nvidia.com/gpu`.
- `ContainerCannotRun` / CUDA errors -> node driver vs CUDA version mismatch;
  the `pytorch/...cuda12.4...` image needs a recent NVIDIA driver (>= 550).
- `DeadlineExceeded` -> run exceeded `activeDeadlineSeconds`; raise it for
  longer training.

## 5. Clean up

```bash
kubectl delete -f manifests.yaml
```

This deletes the Job, the Namespace, **and the PVC** (it is listed in the
manifest) — the checkpoint is lost. To keep the data, delete only the Job:

```bash
kubectl delete job train -n ml
```
