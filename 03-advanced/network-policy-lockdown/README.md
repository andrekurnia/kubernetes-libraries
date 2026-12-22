# Advanced: NetworkPolicy Lockdown (default deny + explicit allows)

Zero-trust networking inside a namespace: block all ingress and egress by
default, then open only the exact paths you need. Demo topology:

```
 Internet/Ingress (namespace ingress-nginx)
        |
        v
      [ web ] --8080--> [ api ] --8080--> [ db ]
```

`web` cannot reach `db` directly. `api` cannot reach `web`. Nothing else can
reach anything. DNS still works.

All manifests live in [manifests.yaml](manifests.yaml).

---

## How NetworkPolicy works (the rules you must know)

1. **Policies are additive allowlists.** There are no "deny" rules. A pod is
   isolated for a direction (Ingress/Egress) the moment *any* policy selects it
   for that direction; from then on only *allowed* traffic passes. All matching
   policies are unioned.
2. **`podSelector: {}` selects every pod** in the namespace — that's how you
   write "default deny".
3. **Both sides must allow the flow.** With default-deny on Egress *and*
   Ingress, `web -> api` needs an Egress allow on `web` **and** an Ingress allow
   on `api`. That is why this template has pairs of policies.
4. **DNS is just another egress destination.** Under default-deny Egress, name
   resolution breaks unless you allow UDP/TCP 53 to the cluster DNS pods
   (policy `allow-dns`).
5. **Selectors determine peers:**
   - `podSelector` alone = pods in **the same** namespace.
   - `namespaceSelector` alone = all pods in matching namespaces.
   - Both in the **same** `from`/`to` item = pods in matching namespaces
     **and** matching labels (logical AND).
6. **The CNI must enforce policies.** Calico, Cilium, Antrea and k3s's default
   controller enforce them. kind's default `kindnet`, plain flannel, and
   default minikube CNI do **not** — policies are silently ignored, so every
   test below will "pass" (traffic flows) and that tells you enforcement is
   off.

## What's inside

| Resource | Purpose |
|---|---|
| Namespace `secure` + 3 busybox httpd Deployments (`web`, `api`, `db`) | Target apps on port 8080 |
| 3 Services (`web`, `api`, `db`) | Stable DNS names for tests |
| NetworkPolicy `default-deny` | Deny all ingress and egress for every pod |
| NetworkPolicy `allow-dns` | Allow UDP/TCP 53 to kube-dns in `kube-system` |
| NetworkPolicy `allow-ingress-to-web` | Allow port 8080 into `web` from the `ingress-nginx` namespace |
| NetworkPolicy `allow-web-to-api` + `allow-web-to-api-ingress` | Allow `web -> api:8080` (egress side + ingress side) |
| NetworkPolicy `allow-api-to-db` + `allow-api-to-db-ingress` | Allow `api -> db:8080` (egress side + ingress side) |

> Health probes are intentionally omitted from these demo pods: under a
> default-deny policy some CNIs (notably Calico) also block kubelet probes
> unless you allow your node CIDR. In real clusters add the probe back and an
> Ingress allow from the node network.

## 1. Deploy

```bash
kubectl apply -f manifests.yaml
kubectl get pods -n secure
kubectl get networkpolicy -n secure
```

## 2. Verify the allowed paths

```bash
# web -> api: ALLOWED
kubectl exec -n secure deploy/web -- wget -T 3 -qO- http://api:8080
# -> API service

# api -> db: ALLOWED
kubectl exec -n secure deploy/api -- wget -T 3 -qO- http://db:8080
# -> DB service

# DNS still works
kubectl exec -n secure deploy/web -- nslookup api.svc.cluster.local
```

## 3. Verify the blocked paths

```bash
# web -> db: BLOCKED (no policy allows it) -> times out after 3s
kubectl exec -n secure deploy/web -- wget -T 3 -qO- http://db:8080

# api -> web: BLOCKED -> times out
kubectl exec -n secure deploy/api -- wget -T 3 -qO- http://web:8080

# from outside the namespace: BLOCKED (only ingress-nginx ns may reach web)
kubectl run probe -n default --rm -it --restart=Never --image=busybox:1.36 -- \
  wget -T 3 -qO- http://web.secure.svc.cluster.local:8080
```

Expected for blocked calls: `wget: download timed out` and a non-zero exit
code. Traffic is *silently dropped*, not rejected — that's why it times out.

> If the "blocked" tests return content, your CNI is not enforcing
> NetworkPolicy (see rule 6). Switch CNI (e.g. kind with `--config` disabling
> default CNI and installing Calico/Cilium, or minikube `--cni=calico`) and
> retry — the manifests don't need changes.

## 4. Common variations

- **Allow monitoring to scrape everything on 9090** (add a policy in `secure`):

  ```yaml
  apiVersion: networking.k8s.io/v1
  kind: NetworkPolicy
  metadata:
    name: allow-monitoring-scrape
    namespace: secure
  spec:
    podSelector: {}
    policyTypes: [Ingress]
    ingress:
      - from:
          - namespaceSelector:
              matchLabels:
                kubernetes.io/metadata.name: monitoring
        ports:
          - protocol: TCP
            port: 9090
  ```

- **Allow egress to the internet only on 443** (e.g. API calling external
  services): add an Egress rule with `to: [ipBlock: {cidr: 0.0.0.0/0, except:
  [10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, 169.254.169.254/32]}]` and port
  443. Always exclude the cloud metadata IP `169.254.169.254`. (Whether
  `except` matches cluster-internal ranges depends on your pod/service CIDR —
  check `kubectl cluster-info dump | grep -E "cluster-cidr|service-cluster-ip-range"`.)
- **Database reachable only from one app**: replace `allow-api-to-db` selectors
  with your real app labels; remember to update the Egress side too.
- **Whole-cluster baseline**: apply a default-deny in every namespace via a
  GitOps controller; never rely on remembering per app.

## 5. Debug

NetworkPolicy drops are invisible in `kubectl` — they happen at the CNI:

- Cilium: `hubble observe --namespace secure --verdict DROPPED` (with Hubble
  enabled) or Cilium agent logs.
- Calico: `calicoctl` / policy verdict logs.
- Always re-check selectors: pod labels (`kubectl get pods -n secure --show-labels`),
  namespace labels (`kubectl get ns --show-labels`), and that the port in the
  policy matches the **container port** (8080 here), not the Service port.
- `kubectl get networkpolicy -n secure -o yaml` to confirm what was applied.

## 6. Clean up

```bash
kubectl delete -f manifests.yaml
```
