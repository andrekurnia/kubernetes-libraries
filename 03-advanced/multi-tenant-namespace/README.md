# Advanced: Multi-Tenant Namespace (RBAC + ResourceQuota + LimitRange)

Everything needed to hand one namespace to a team safely: who may do what
(RBAC), how much the team may consume in total (ResourceQuota), and sane
per-container defaults and caps (LimitRange).

All manifests live in [manifests.yaml](manifests.yaml).

---

## The three controls (and why they work together)

| Control | Question it answers | Scope |
|---|---|---|
| **RBAC** (Role + RoleBinding) | *Who* can do *what* in this namespace? | Namespaced permissions |
| **ResourceQuota** | *How much in total* may the namespace consume? | Aggregate limits per namespace |
| **LimitRange** | *Defaults and bounds per container* | Per container/pod |

**Why Quota and LimitRange travel together:** a ResourceQuota that includes
`requests.cpu` / `requests.memory` (or limits) **rejects any pod that doesn't
declare them**. Developers will forget. The LimitRange injects default
requests/limits into containers that omit them, so pods are admitted and still
counted against the quota. It also caps any single container (`max: 2 CPU`)
so one pod can't hog the whole team budget.

## What's inside

| Resource | Purpose |
|---|---|
| Namespace `team-alpha` | The tenant boundary (`team: alpha` label) |
| ServiceAccount `developer` | Machine identity for the team (CI/CD, kubeconfig) |
| Role `app-manager` | Full control over app resources **inside team-alpha only** |
| RoleBinding `developer-binding` | Grants the Role to the `developer` SA **and** the OIDC group `team-alpha-devs` |
| ResourceQuota `team-quota` | Total CPU/memory, object counts, storage, service-type caps |
| LimitRange `team-defaults` | Default requests/limits (100m/128Mi, 500m/512Mi) + min/max per container |
| Deployment `demo-app` | Demo pod with no resources set — admitted thanks to LimitRange |

What the Role deliberately **does not** grant: creating/editing RoleBindings,
ResourceQuotas, LimitRanges, or anything cluster-scoped (nodes, CRDs,
ClusterRoles, StorageClasses). So a team member cannot raise their own quota
or permissions.

## 1. Deploy

```bash
kubectl apply -f manifests.yaml
kubectl get resourcequota,limitrange -n team-alpha
kubectl describe resourcequota team-quota -n team-alpha
```

## 2. Verify LimitRange defaults were injected

```bash
kubectl get pod -n team-alpha -l app=demo \
  -o jsonpath='{.items[0].spec.containers[0].resources}'; echo
# {"limits":{"cpu":"500m","memory":"512Mi"},"requests":{"cpu":"100m","memory":"128Mi"}}
```

Quota now shows usage for 1 pod / 100m CPU / 128Mi memory against the hard
limits.

## 3. Verify RBAC

```bash
# allowed inside the tenant namespace
kubectl auth can-i create deployments -n team-alpha \
  --as=system:serviceaccount:team-alpha:developer
# -> yes

# not allowed outside it
kubectl auth can-i create deployments -n default \
  --as=system:serviceaccount:team-alpha:developer
# -> no

# cannot escalate: no role/permission/quota management
kubectl auth can-i create rolebindings -n team-alpha \
  --as=system:serviceaccount:team-alpha:developer
# -> no
kubectl auth can-i create resourcequotas -n team-alpha \
  --as=system:serviceaccount:team-alpha:developer
# -> no

# see everything this identity can do
kubectl auth can-i --list -n team-alpha \
  --as=system:serviceaccount:team-alpha:developer
```

Get a token for the ServiceAccount (short-lived, for testing as "the team"):

```bash
kubectl create token developer -n team-alpha --duration=2h
```

In real clusters, humans authenticate via OIDC/SAML and land in the group
`team-alpha-devs`, which the RoleBinding already grants — no per-user rules
needed.

## 4. Verify the quota actually stops runaway usage

Ask for more pods than the budget allows:

```bash
kubectl scale deployment demo-app -n team-alpha --replicas=45
kubectl get pods -n team-alpha | wc -l              # capped (40 pods max)
kubectl describe resourcequota team-quota -n team-alpha
kubectl get events -n team-alpha --sort-by=.lastTimestamp | tail -5
# FailedCreate ... exceeded quota: team-quota, requested: pods=1, limited: pods=40
# (you may also hit requests.cpu or limits.cpu first — same outcome)
```

Clean up the test:

```bash
kubectl scale deployment demo-app -n team-alpha --replicas=1
```

## 5. Customize

- **Sizing**: adjust the `hard` values. Remember every pod now consumes quota
  because LimitRange fills in defaults — size budgets with that in mind.
- **Blocking expensive service types**: `services.loadbalancers: "0"` forbids
  cloud load balancers in the tenant; `services.nodeports: "2"` limits NodePorts.
- **Storage**: `persistentvolumeclaims` + `requests.storage` cap total claims.
- **Read-only role**: add a second Role with only `get/list/watch` verbs for
  auditors/on-call and bind it to another group.
- **Default service account**: `default` SA in the namespace has **no** RBAC
  grants — pods get no API token permissions until you bind a Role to a SA.
  Don't bind `app-manager` to `default` (every pod in the namespace would gain
  it).
- **Hardening per tenant**: add the Pod Security Admission labels from
  `../pod-security-standards/` to the tenant namespace, and default-deny
  NetworkPolicies from `../network-policy-lockdown/`.

## Limits of namespace-based multi-tenancy (know this)

- RBAC in a namespace allows **pods/exec** and reading **secrets** in that
  namespace. A tenant with pod-creation rights can mount any secret present
  there — so **never place secrets from another team in the same namespace**.
- NetworkPolicy is needed to stop tenants in different namespaces from talking
  to each other (see `../network-policy-lockdown/`).
- This model isolates **trusted teams** from accidental damage and noisy
  neighbours. For **hostile** tenants (untrusted code), use separate clusters
  or sandboxed runtimes, not namespaces.

## 6. Debug

```bash
kubectl auth can-i <verb> <resource> -n team-alpha --as=<subject>   # permission check
kubectl get rolebinding developer-binding -n team-alpha -o yaml     # who is bound
kubectl get ns team-alpha --show-labels
kubectl describe resourcequota team-quota -n team-alpha            # Used vs Hard
kubectl get limitrange team-defaults -n team-alpha -o yaml
```

- Pod rejected "must specify limits" -> that object was created before the
  LimitRange existed, or by a controller without defaults; re-apply the
  LimitRange.
- "exceeded quota" -> compare `kubectl describe resourcequota` Used vs Hard,
  then lower requests/replicas or raise the budget.
- `auth can-i` says `no` unexpectedly -> check you're using
  `--as=system:serviceaccount:<ns>:<name>` for SAs, and that the RoleBinding
  subject namespace matches.

## 7. Clean up

```bash
kubectl delete -f manifests.yaml
```
