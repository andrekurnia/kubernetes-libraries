# Use Case: MQTT IoT Broker (Eclipse Mosquitto)

A lightweight MQTT broker for IoT devices and telemetry: Mosquitto listens on
1883 (MQTT) and 9001 (WebSocket), persists retained messages and
subscriptions across restarts, and exposes a stable in-cluster Service name.

All manifests live in [manifests.yaml](manifests.yaml).

---

## Architecture

```
 [ device / app ] --MQTT :1883--\
                                +--> [ Service: broker ] --> [ Deployment: broker ]
 [ browser (WS) ] --WS :9001---/            (mosquitto:2)           |
                                                                     +-- ConfigMap mosquitto-config
                                                                     +-- PVC mosquitto-data 1Gi
```

## What's inside

| Resource | Purpose |
|---|---|
| ConfigMap `mosquitto-config` | Listeners (1883 mqtt, 9001 websockets), persistence on, anonymous allowed (demo only) |
| PVC `mosquitto-data` (1Gi) | Persisted retained messages/subscriptions |
| Deployment `broker` | 1 replica, **Recreate** (RWO PVC), tcpSocket probes on 1883 |
| Service `broker` | ClusterIP :1883 (mqtt) + :9001 (ws) |

Key points:

- **`persistence true` + `persistence_location /mosquitto/data/`**: retained
  messages and subscriptions survive pod restarts; the broker reloads them
  from the PVC on start.
- **`allow_anonymous true` is a demo setting.** Anyone who can reach the
  broker can publish and subscribe to anything. See Customize before exposing
  it to devices or outside the cluster.
- **`Recreate`** because the PVC is `ReadWriteOnce`.
- **TCP probes** — Mosquitto has no HTTP health endpoint; a successful TCP
  handshake on 1883 means the listener is accepting connections.
- Mosquitto stores its config at `/mosquitto/config/mosquitto.conf`; the
  ConfigMap is mounted read-only over that directory.

## Prerequisites

- Default StorageClass (1Gi PVC).

## 1. Deploy

```bash
kubectl apply -f manifests.yaml
kubectl rollout status deployment/broker -n iot --timeout=120s
kubectl get pods,svc -n iot
```

## 2. Verify pub/sub round trip

Run a one-off client pod that subscribes to `sensors/#`, then publishes a
message two seconds later and waits for the subscriber to receive it:

```bash
kubectl run mqtt-test -n iot --rm -it --restart=Never --image=eclipse-mosquitto:2 --command -- \
  sh -c 'mosquitto_sub -h broker -t "sensors/#" -C 1 -W 10 & sleep 2; mosquitto_pub -h broker -t sensors/temp -m 23.5; wait'
```

Expected: after a short pause the subscriber prints `23.5` and the pod exits.

- `-C 1` exit after 1 message; `-W 10` give up after 10 seconds.
- If you don't have an interactive terminal, drop `-it` and read the output
  with `kubectl logs -n iot mqtt-test` before it is deleted (`--rm` removes
  it on exit).

## 3. Persistence check (optional)

Publish a **retained** message, delete the pod, and confirm the message is
still there after restart:

```bash
kubectl run mqtt-pub -n iot --rm -it --restart=Never --image=eclipse-mosquitto:2 --command -- \
  mosquitto_pub -h broker -t sensors/status -m online -r
kubectl delete pod -n iot -l app=mqtt
kubectl rollout status deployment/broker -n iot --timeout=120s
kubectl run mqtt-sub -n iot --rm -it --restart=Never --image=eclipse-mosquitto:2 --command -- \
  mosquitto_sub -h broker -t sensors/status -C 1 -W 10
# -> prints "online" immediately because the retained message survived on the PVC
```

## 4. Customize

- **Require authentication** (do this before exposing the broker): remove
  `allow_anonymous true`, create a password file, and mount it from a Secret:

  ```
  allow_anonymous false
  password_file /mosquitto/config/passwords
  ```

  Generate the file with `mosquitto_passwd -c -b passwords <user> <password>`
  (e.g. in a throwaway `eclipse-mosquitto:2` container) and store it in a
  Secret mounted at `/mosquitto/config/passwords` (readOnly). Note the
  password file must not be world-readable.
- **ACL / topic isolation**: add `acl_file /mosquitto/config/acl` so device
  `farm-a/temp` can only publish under `farm-a/#`. Essential for multi-tenant
  IoT.
- **TLS (8883)**: create a TLS Secret with `tls.crt`/`tls.key`/`ca.crt`, mount
  it under `/mosquitto/certs`, and add:

  ```
  listener 8883
  protocol mqtt
  cafile /mosquitto/certs/ca.crt
  certfile /mosquitto/certs/tls.crt
  keyfile /mosquitto/certs/tls.key
  ```

  Certs can come from cert-manager (see
  `../../03-advanced/automatic-tls-cert-manager/`) or your own PKI — devices
  must trust the issuing CA.
- **Expose to real devices**: ClusterIP is cluster-only. Use a `LoadBalancer`
  Service or a NodePort for MQTT (MQTT over WebSocket can go through Ingress
  with WebSocket support). Put TLS + auth in front before exposing.
- **Scale / HA**: Mosquitto is single-node (one broker instance, persistence on
  disk). For clustering, bridging or millions of connections use EMQX,
  VerneMQ or HiveMQ — they have their own Operators/charts.
- **Retained message expiry / limits**: add `max_queued_messages`,
  `message_size_limit`, `persistent_client_expiration` to the config for
  tighter resource bounds.
- **Dashboard**: subscribe from browser JS via `ws://localhost:9001` while
  port-forwarding `kubectl port-forward -n iot service/broker 1883:1883 9001:9001`.

## 5. Debug

```bash
kubectl logs -n iot deployment/broker --tail=50
kubectl describe pod -n iot -l app=mqtt
```

- `Error saving in-memory database, unable to open ...` / permission denied on
  `/mosquitto/data` -> the storage provisioner gave root-only ownership and
  the broker dropped privileges (`user mosquitto` in config). Either remove
  that directive (runs as root) or grant the volume to UID 1883 (e.g. set
  `fsGroup: 1883` and a provisioner that honors it).
- Config errors on start -> `kubectl logs` shows the offending line in
  `mosquitto.conf`; fix the ConfigMap, re-apply it, then
  `kubectl rollout restart deployment/broker -n iot` (Mosquitto only reads its
  config at start, it does not reload on file change).
- Client `Connection Refused` -> pod not Ready yet or wrong service name/port;
  test with `kubectl get endpoints -n iot broker`.

## 6. Clean up

```bash
kubectl delete -f manifests.yaml
kubectl delete pvc -n iot mosquitto-data
```

The PVC keeps retained messages and persisted sessions until deleted.
