# Advanced: Pod Security Standards (Pod Security Admission)

Cluster-level guardrail that *rejects* insecure pods before they run — no
webhook or third-party tool needed. This template locks a namespace to the
**restricted** profile and ships a pod that satisfies it.

All manifests live in [manifests.yaml](manifests.yaml).

---

## How Pod Security Admission (PSA) works

PSA is built into Kubernetes (GA since v1.25). You label a **namespace**, and
any pod created in it is checked against one of three profiles:

| Profile | What it allows |
|---|---|
| `privileged` | Anything (no restrictions) |
| `baseline` | Blocks the worst: privileged containers, hostNetwork/hostPID/hostPath, added capabilities beyond a small safe list, etc. |
| `restricted` | Everything in baseline **plus**: must run as non-root, `allowPrivilegeEscalation: false`, drop **ALL** capabilities, seccomp profile must be `RuntimeDefault` or `Localhost`, only safe volume types |

Each profile can run in three **modes**, set by labels:

| Label | Mode | Effect when violated |
|---|---|---|
| `pod-security.kubernetes.io/enforce: restricted` | enforce | **Pod is rejected** (create/update fails) |
| `pod-security.kubernetes.io/audit: restricted` | audit | Allowed; violation recorded in the audit log |
| `pod-security.kubernetes.io:warn: restricted` | warn | Allowed; `kubectl` prints a `Warning:` line |

Optional companion labels `...-version` pin the policy version (e.g. `v1.31`)
or use `latest` to follow the cluster version. Pinning avoids surprise
breakage after a cluster upgrade.

What **restricted** requires from a compliant pod (all present in this
template's Deployment):

- `runAsNonRoot: true` (pod or container level)
- `seccompProfile.type: RuntimeDefault` (or `Localhost`)
- `allowPrivilegeEscalation: false`
- `capabilities.drop: ["ALL"]`
- volumes limited to safe types (`configMap`, `secret`, `emptyDir`, `pvc`,
  `projected`, `downwardAPI`, `ephemeral`, `csi`)
- no privileged mode, no host namespaces, no hostPath

> PSA checks **pod specs at admission time**. Running pods are not affected
> when you label the namespace — they only get evaluated when recreated (which
> is how a rollout can start failing after you tighten a namespace).

## What's inside

| Resource | Purpose |
|---|---|
| Namespace `psa-restricted` | `enforce` + `audit` + `warn` all set to `restricted` |
| Deployment `web` | Compliant pod: non-root hardened nginx-unprivileged |
| Service `web` | ClusterIP :80 -> pod :8080 |

## 1. Deploy the namespace + compliant app

```bash
kubectl apply -f manifests.yaml
kubectl get ns psa-restricted --show-labels
kubectl get pods -n psa-restricted        # 2/2 Ready — admitted under restricted
```

Open it:

```bash
kubectl port-forward -n psa-restricted service/web 8080:80
curl -s http://localhost:8080 | head -3    # nginx welcome page
```

## 2. See a violating pod get rejected

```bash
kubectl run bad --image=nginx -n psa-restricted
```

Expected (message lists exactly what is missing — this is your checklist):

```
Error from server (Forbidden): pods "bad" is forbidden: violates PodSecurity
"restricted:latest": allowPrivilegeEscalation != false (container "bad" must
set securityContext.allowPrivilegeEscalation=false), unrestricted capabilities
(container "bad" must set securityContext.capabilities.drop=["ALL"]),
runAsNonRoot != true (pod or container "bad" must set
securityContext.runAsNonRoot=true), seccompProfile (pod or container "bad"
must set securityContext.seccompProfile.type to "RuntimeDefault" or "Localhost")
```

Fix the pod iteratively until it is admitted — the error output is the spec:

```bash
kubectl run good -n psa-restricted --image=nginxinc/nginx-unprivileged:1.27-alpine \
  --overrides='{"spec":{"securityContext":{"runAsNonRoot":true,"seccompProfile":{"type":"RuntimeDefault"}},"containers":[{"name":"good","image":"nginxinc/nginx-unprivileged:1.27-alpine","securityContext":{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]}}}]}}'
kubectl delete pod good -n psa-restricted
```

## 3. See warn / audit mode

`warn` and `audit` never block; they let you roll out a policy gradually.
Try it on an unlabelled namespace:

```bash
kubectl create namespace psa-demo
kubectl label namespace psa-demo \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/audit=restricted
kubectl run bad --image=nginx -n psa-demo
# Pod is CREATED, but kubectl prints:
# Warning: would violate PodSecurity "restricted:latest": ...
kubectl delete namespace psa-demo
```

Recommended rollout: start with `warn` + `audit` on existing namespaces,
fix workloads, then switch `enforce` on (that's the reverse of what
`kubectl label --dry-run=server` helps you preview):

```bash
kubectl label --dry-run=server --overwrite ns <namespace> \
  pod-security.kubernetes.io/enforce=restricted
# server-side dry run lists existing pods that would violate the profile
```

## 4. Customize

- **Baseline instead of restricted** for legacy apps that need root or host
  paths: set all three labels to `baseline`. Good stepping stone.
- **Exempt namespaces**: system namespaces (`kube-system`, CNI/CSI namespaces)
  typically need `privileged`. Cluster admins configure exemptions and defaults
  via `AdmissionConfiguration` (`PodSecurity` plugin) at the API server level.
- **Pin the version**: set `enforce-version: v1.31` (your cluster minor
  version) to make policy changes explicit on upgrade.
- **Per-pod safety net**: restrict the pod template in your own manifests
  (securityContext blocks like this Deployment) so the app is compliant *by
  construction* — PSA is the enforcement, not the only place you specify it.
  See `01-functions/web-static/` and `01-functions/sidecar-proxy/` for the
  same hardened pattern.

## 5. Debug

- `violates PodSecurity` on Deployment rollout -> the new ReplicaSet's pods are
  rejected; `kubectl get events -n <ns>` shows the FailedCreate message.
- Pod admitted in an `enforce: restricted` namespace unexpectedly -> check
  namespace labels (`kubectl get ns <ns> --show-labels`) and that no
  `AdmissionConfiguration` exempts the namespace or user.
- `runAsNonRoot` rejection on an image whose USER is a non-numeric name ->
  set an explicit numeric `runAsUser` in the securityContext, or use an image
  whose Dockerfile declares a numeric `USER`.

## 6. Clean up

```bash
kubectl delete -f manifests.yaml
```
