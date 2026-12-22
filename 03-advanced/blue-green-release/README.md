# Advanced: Blue-Green Release

Run two complete versions of the app side by side. Only the "active" color
receives production traffic; switching to the new version is a single Service
selector change — and rollback is switching it back.

All manifests live in [manifests.yaml](manifests.yaml).

---

## How it works

```
 [ Service: web ] --selector: app=web, track=blue--+
        |                                          |
        | (traffic follows the selector)           v
        +--> currently ONLY blue pods     [ web-blue  x2 ]  (live)
                                          [ web-green x2 ]  (staged, no traffic)
```

- Two Deployments: `web-blue` (version 1) and `web-green` (version 2), each
  with its own content ConfigMap and 2 replicas.
- One Service `web` whose `spec.selector` includes `track: blue` or
  `track: green`. Endpoints follow the selector automatically.
- Both colors pass readiness probes before the switch, so the new version is
  fully warm when traffic moves.

### Compared to other strategies

| Strategy | Traffic on old+new at once? | Rollback | Cost |
|---|---|---|---|
| RollingUpdate (`01-functions/*`) | Yes, briefly | `rollout undo` | 1x |
| Canary (`../canary-release/`) | Yes, small % | remove canary | ~1x |
| **Blue-Green (this)** | Never | instant selector flip | 2x (both run) |

### Requirements / caveats

- **Double the resources** while both colors are running.
- **Database changes must be backward compatible** with both versions
  (expand-contract pattern: add new columns/tables first, migrate data, drop
  old schema only in a later release).
- The switch is instant for *new connections*; long-lived connections
  (WebSockets, keep-alive) stay on the old color until they reconnect.
- Ingress, if used, points at the same `web` Service — no Ingress change needed.

## 1. Deploy both colors

```bash
kubectl apply -f manifests.yaml
kubectl rollout status deployment/web-blue -n bluegreen
kubectl rollout status deployment/web-green -n bluegreen
kubectl get pods -n bluegreen --show-labels
```

You should see 2 blue pods and 2 green pods, all Ready.

## 2. Verify BLUE is live (the traffic color)

In a terminal:

```bash
kubectl port-forward -n bluegreen service/web 8080:80
```

In another terminal:

```bash
curl -s http://localhost:8080 | grep -o "<h1>.*</h1>"
# -> BLUE — version 1 (current production)
```

Confirm endpoints only contain blue pod IPs:

```bash
kubectl get endpoints web -n bluegreen
```

Test GREEN directly (no production traffic, just you):

```bash
kubectl port-forward -n bluegreen deployment/web-green 8081:8080
curl -s http://localhost:8081 | grep -o "<h1>.*</h1>"
# -> GREEN — version 2 (staged, not live yet)
```

## 3. Cut over to GREEN

```bash
kubectl patch service web -n bluegreen \
  -p '{"spec":{"selector":{"app":"web","track":"green"}}}'
```

> Restart the Service port-forward (Ctrl+C, run it again). A service
> port-forward binds to the pod it resolved when it started, so an existing
> tunnel keeps showing the old color.

```bash
kubectl port-forward -n bluegreen service/web 8080:80
curl -s http://localhost:8080 | grep -o "<h1>.*</h1>"
# -> GREEN — version 2 (staged, not live yet)
kubectl get endpoints web -n bluegreen     # now only green pod IPs
```

## 4. Roll back (instant)

```bash
kubectl patch service web -n bluegreen \
  -p '{"spec":{"selector":{"app":"web","track":"blue"}}}'
```

Reconnect port-forward -> BLUE is live again. No image pulls, no pod restarts.

## 5. Releasing again (the repeating cycle)

1. The inactive color is now `blue`. Update it to your next version (edit
   `blue-content`, or change the image in `web-blue`), then:

   ```bash
   kubectl apply -f manifests.yaml
   kubectl rollout status deployment/web-blue -n bluegreen
   ```

2. Test it directly with `kubectl port-forward deployment/web-blue -n bluegreen 8082:8080`.
3. Flip the Service selector to `blue` (step 3 above).
4. Verify; rollback if needed.

## 6. Clean up

```bash
kubectl delete -f manifests.yaml
```

## Automating it

Doing this by hand is fine for learning; in production use a rollout
controller — **Argo Rollouts** (supports `blueGreen` strategy with pre-promotion
analysis) or **Flagger** — which does the staging, smoke tests, switch and
rollback automatically. The underlying idea stays the same: two versions
behind one stable Service.
