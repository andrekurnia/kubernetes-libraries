# Advanced: Automatic TLS Certificates with cert-manager

Handling certificate expiry manually does not scale. With cert-manager you
describe the certificate you want in an `Ingress`, and the controller issues
it, stores it in a Secret, and renews it before it expires. This template
shows the full wiring with a **self-signed** issuer so it works on any cluster
with no public DNS, then explains how to switch to a real CA.

All manifests live in [manifests.yaml](manifests.yaml).

---

## How it works

```
 Ingress (tls: hosts [tls.example.com], secretName web-tls)
        |  annotation: cert-manager.io/cluster-issuer: selfsigned
        v
 cert-manager ingress-shim creates a Certificate -> Talks to ClusterIssuer
        |  signs (here: self-signed; in prod: CA / ACME / Vault)
        v
 Secret web-tls (type kubernetes.io/tls: tls.crt, tls.key, ca.crt)
        |
 ingress-nginx serves it for SNI tls.example.com  +  auto-renews before expiry
```

## What's inside

| Resource | Purpose |
|---|---|
| Deployment `web` + Service | Hardened nginx (uid 101, read-only rootfs) serving a ConfigMap page |
| ClusterIssuer `selfsigned` | Cluster-wide issuer that signs certificates with themselves (no CA) |
| Ingress `web` | Routes `tls.example.com` and requests a cert via the annotation |

Key points:

- **One annotation is the request**: `cert-manager.io/cluster-issuer: selfsigned`
  on the Ingress tells cert-manager to create a `Certificate` for the hosts in
  the `tls:` block and write the result to `secretName`. You never create the
  `Certificate` or the `Secret` yourself.
- **ClusterIssuer vs Issuer**: `ClusterIssuer` is cluster-scoped (no
  `namespace:`), usable from every namespace; `Issuer` is namespaced and uses
  the annotation `cert-manager.io/issuer`. A `ClusterIssuer` can only
  reference Secrets in the `cert-manager` namespace (important for CA keys).
- **Self-signed = no trust chain.** The cert works for encryption but browsers
  and clients will reject it unless they trust it or the issuing CA. It is
  ideal to prove the plumbing (this demo) and for throwaway internal domains.
- The Ingress targets namespace `tls-demo`, which this manifest also creates,
  so `kubectl apply -f manifests.yaml` works standalone.

## Prerequisites

- **cert-manager installed** (v1.15+ shown; any recent v1.x works) and its
  CRDs present. Check:

  ```bash
  kubectl get crd | grep cert-manager
  # certificates.cert-manager.io, clusterissuers.cert-manager.io, issuers.cert-manager.io, ...
  ```

  Install with Helm if missing:

  ```bash
  helm repo add jetstack https://charts.jetstack.io
  helm repo update
  helm install cert-manager jetstack/cert-manager \
    --namespace cert-manager --create-namespace \
    --set crds.enabled=true
  kubectl -n cert-manager rollout status deployment/cert-manager --timeout=180s
  # older charts (< 1.15) use --set installCRDs=true instead
  ```

- **ingress-nginx** installed (the Ingress uses `ingressClassName: nginx`).
  If you use another controller, change `ingressClassName` (and for ACME,
  the solver) accordingly.

## 1. Deploy

```bash
kubectl apply -f manifests.yaml
kubectl -n tls-demo rollout status deployment/web --timeout=120s
kubectl get clusterissuer selfsigned
kubectl -n tls-demo get ingress
```

## 2. Verify the certificate was issued

Within seconds-to-a-minute of the Ingress existing:

```bash
kubectl -n tls-demo get certificate
# NAME      READY   SECRET    AGE
# web-tls   True    web-tls   ...
```

`READY True` means the cert was signed and stored in Secret `web-tls`:

```bash
kubectl -n tls-demo get secret web-tls
kubectl -n tls-demo describe certificate web-tls | tail -25   # Events + Status
```

## 3. Verify TLS actually works

Forward the ingress-nginx controller port (needs ingress-nginx; if the
controller is behind a LoadBalancer you can curl its IP instead):

```bash
kubectl -n ingress-nginx port-forward service/ingress-nginx-controller 8443:443
```

In a second terminal — `--resolve` makes curl connect to localhost while
sending SNI and `Host: tls.example.com`:

```bash
curl -sk --resolve tls.example.com:8443:127.0.0.1 https://tls.example.com:8443/
# -> <h1>Served over HTTPS via cert-manager</h1>
```

`-k` is required because the leaf cert is self-signed. Inspect what was served:

```bash
echo | openssl s_client -connect 127.0.0.1:8443 -servername tls.example.com 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
# subject=CN=tls.example.com ; issuer=CN=tls.example.com (self-signed: issuer == subject)
# notBefore/notAfter span the cert lifetime (default 90 days)
```

The certificate console (in `kubectl describe certificate`) and self-heal:
delete the Secret and watch it get re-issued:

```bash
kubectl -n tls-demo delete secret web-tls
sleep 5; kubectl -n tls-demo get secret web-tls   # recreated automatically
```

## 4. Customize

- **Internal CA (recommended for internal services)** — sign everything with
  one CA you distribute to clients. Create a self-signed CA Issuer, a CA
  Certificate in `cert-manager` (ClusterIssuer reads its key only from there),
  and a CA ClusterIssuer:

  ```yaml
  apiVersion: cert-manager.io/v1
  kind: Issuer
  metadata: {name: selfsigned-ca, namespace: cert-manager}
  spec: {selfSigned: {}}
  ---
  apiVersion: cert-manager.io/v1
  kind: Certificate
  metadata: {name: internal-ca, namespace: cert-manager}
  spec:
    isCA: true
    commonName: internal-ca
    secretName: internal-ca
    duration: 8760h            # 1 year
    issuerRef: {name: selfsigned-ca, kind: Issuer}
  ---
  apiVersion: cert-manager.io/v1
  kind: ClusterIssuer
  metadata: {name: internal-ca}
  spec:
    ca: {secretName: internal-ca}
  ```

  Then change the Ingress annotation to `cert-manager.io/cluster-issuer: internal-ca`
  and distribute `ca.crt` (from Secret `cert-manager/internal-ca`) to clients.
- **Public certificates (Let's Encrypt ACME)** — requires the hostname to
  resolve publicly to your ingress and port 80 reachable for HTTP-01:

  ```yaml
  apiVersion: cert-manager.io/v1
  kind: ClusterIssuer
  metadata: {name: letsencrypt-prod}
  spec:
    acme:
      server: https://acme-v02.api.letsencrypt.org/directory
      email: you@example.com
      privateKeySecretRef: {name: letsencrypt-prod-account-key}
      solvers:
        - http01:
            ingress:
              ingressClassName: nginx
  ```

  Test against the staging server first
  (`https://acme-staging-v02.api.letsencrypt.org/directory`) to avoid rate
  limits, then switch the annotation to `cert-manager.io/cluster-issuer: letsencrypt-prod`.
  Wildcards require **DNS-01** with a DNS provider solver.
- **DNS-01 with a cloud DNS**: add `dns01` solver with provider credentials
  in a Secret (Route53, Cloudflare, Google Cloud DNS all supported) — needed
  for wildcard `*.example.com` and for hosts not publicly reachable.
- **Other issuers**: Vault (`vault:`), Venafi, or external issuers; only the
  ClusterIssuer changes.
- **Every Ingress needs the annotation**: there is no cluster-wide default
  issuer; add `cert-manager.io/cluster-issuer` to each Ingress (or the `tls:`
  block is ignored for issuance).
- **Renewal**: automatic. cert-manager renews when about 2/3 of the cert's
  lifetime has passed (default lifetime 90 days). Monitor `certmanager_certificate_expiration_timestamp_seconds`
  and the `cert-manager` Prometheus metrics (pair with `../monitoring-stack/`).

## 5. Debug

```bash
kubectl -n tls-demo get ingress,certificate,secret,certificaterequest,order,challenge
kubectl -n tls-demo describe certificate web-tls
kubectl -n cert-manager logs deployment/cert-manager --tail=50
```

- No `Certificate` object appears after applying the Ingress -> annotation
  typo (`cluster-issuer` vs `issuer`), or cert-manager not running;
  check `kubectl -n cert-manager get pods` and the Ingress events
  (`kubectl -n tls-demo describe ingress web`).
- `Certificate` not READY, condition `IssuerNotFound` -> `ClusterIssuer` name
  in the annotation must exactly match metadata.name; check
  `kubectl get clusterissuer`.
- ACME `Order`/`Challenge` pending -> DNS for the host doesn't point at the
  ingress, port 80 blocked, or wrong `ingressClassName` in the solver;
  `kubectl -n tls-demo describe challenge` has the failure detail.
- Secret `web-tls` never created -> namespaced `Issuer` used in annotation
  while only a `ClusterIssuer` exists (or vice versa: use `cert-manager.io/issuer`
  for namespaced Issuer).
- Existing non-managed Secret with the same name: cert-manager errors
  ("secret ... already exists and is not managed"); delete the pre-existing
  Secret so cert-manager can own it.
- Controller not routing the host -> `ingressClassName` mismatch with what's
  installed (`kubectl get ingressclass`); fix or remove so the default class
  is used.

## 6. Clean up

```bash
kubectl delete -f manifests.yaml
kubectl -n tls-demo delete secret web-tls --ignore-not-found
```

The Certificate is owned by the Ingress and is garbage-collected with it; the
Secret may persist — delete it explicitly if so. Keep cert-manager itself:
it's cluster infrastructure, uninstall only if nothing else uses it:

```bash
helm uninstall cert-manager -n cert-manager
```

Note: the `selfsigned` ClusterIssuer is shared cluster-wide; uninstall it via
`kubectl delete -f manifests.yaml` only if no other template/user relies on it.
