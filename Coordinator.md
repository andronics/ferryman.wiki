When several hosts upload with the same service-account keys, the daily cap belongs to all of them, so rotation has to be shared. `ferryman coordinator` owns the keys and each pool's rotation state, leases the current key to agents, arbitrates backup destinations between hosts, and serves the [Web UI](Web-UI).

It is optional: a single host is fully served by local pools.

### What it does

- **Leases.** An agent asks for a pool's current key and gets its credentials, the pool's size and its epoch. The agent writes the key to a 0600 file under `<paths.runtime>/keys/<pool>/` (rclone's `backend set` needs a file), deletes superseded keys as soon as it moves off them, and deletes all of them on shutdown.
- **Shared rotation.** A cap hit on any agent is reported to the coordinator (with the key it was using, so concurrent hits rotate once). Every agent follows each pool's epoch with a long poll (`/watch`, answered within `watch_timeout`, 30s), so a rotation triggered on one host moves every host's mounts within moments — without a remount.
- **Outages.** If the coordinator is down, agents keep their last lease and lose only rotation. Units restart on the cached key; watches retry with backoff from 5s to 60s; a `coordinator.unreachable` [notification](Notifications) goes out.
- **Key probes.** With `probe:` on a pool, the coordinator tests each exhausted key every hour with a small upload and returns it to the pool as soon as one lands. See [Key Pools and Rotation](Key-Pools-and-Rotation#probing-exhausted-keys).
- **Transfer claims.** See below.
- **Reports and commands.** Agents report their status every `report_interval` seconds and collect commands from the UI with long polls. See [Web UI](Web-UI).

### Coordinator config

```yaml
# /etc/ferryman/coordinator.yaml
listen: {host: 127.0.0.1, port: 8470, forwarded_allow_ips: 127.0.0.1}
state: /var/lib/ferryman-coordinator
watch_timeout: 30
ui: {enabled: false, user_header: X-authentik-username}
pools:
  uploads:
    keys_dir: /etc/ferryman/keys
    keys: [sa-01@proj.iam.gserviceaccount.com, sa-02@proj.iam.gserviceaccount.com]
    probe: {drive_id: 0AAAAAAAAAAAAAAAAAA}   # optional: test exhausted keys hourly
agents:
  pve-node-01: {token_sha256: 3f1c..., pools: [uploads]}
  talos-01:    {token_sha256: 9a0e..., pools: [uploads]}   # one per node, also for a DaemonSet
```

Pools are defined exactly like an agent's local pools (see [Key Pools and Rotation](Key-Pools-and-Rotation)). Each agent may lease only the pools listed for it. Full field reference in [In-Depth Configuration](In-Depth-Configuration#coordinator-config).

```bash
ferryman coordinator -c /etc/ferryman/coordinator.yaml
```

### Agent config

```yaml
coordinator:
  url: https://ferryman.example.org
  token_file: /etc/ferryman/token
  report_interval: 15     # seconds between status reports
  commands: true          # take restart/run commands from the web UI
pools:
  uploads: {coordinator: true}
```

A coordinator pool has no `keys` or `keys_dir` on the agent; units refer to it by name like any other pool.

### Tokens

Every agent authenticates with its own bearer token. The coordinator stores only the token's sha256:

```bash
ferryman token
```
```
token:        mJ0x9...            -> the agent's token_file
token_sha256: 3f1c...             -> agents.<name>.token_sha256 on the coordinator
```

Tokens are compared in constant time against every configured agent. Two agents may not share a token.

### Transfer claims

Two hosts *moving* or *copying* into the same folder is harmless: each only adds its own files. A `sync`, though, mirrors its source and deletes whatever else is at the destination — so a sync overlapping another host's transfer would delete that host's uploads.

Every transfer on a coordinator pool must therefore hold a **claim** before it runs. An agent submits its claims at startup and every 10 minutes after; each is `(target, dest, mode)`, where the target is the unit's `drive_id` (or `pool:<name>` without one) and `dest` is the [fixed part](Placeholders#claims) of the destination. The coordinator refuses a claim when, for another agent's claim:

- the target is the same drive, **and**
- one destination contains the other (or they're equal), **and**
- either side is a `sync`.

A refused transfer never runs; it fails with `destination overlaps pve-node-02's transfer pve-dump on the same drive` and raises a `transfer.blocked` notification. Granted claims are saved to `<paths.state>/claims.json`, so after a restart an agent runs what was granted before even if the coordinator is unreachable. A new or changed transfer waits (`awaiting a claim from the coordinator`) until the coordinator answers.

### Behind Traefik

The coordinator speaks plain HTTP; put Traefik in front of it to terminate TLS. A file-provider sketch:

```yaml
http:
  routers:
    ferryman-api:
      rule: Host(`ferryman.example.org`) && PathPrefix(`/v1/`)
      service: ferryman
      tls: {}
    ferryman-ui:
      rule: Host(`ferryman.example.org`) && (PathPrefix(`/ui/`) || Path(`/`))
      service: ferryman
      middlewares: [authentik]
      tls: {}
  services:
    ferryman:
      loadBalancer:
        servers: [{url: "http://127.0.0.1:8470"}]
```

- `/v1/` must **not** sit behind forward-auth: agents bring their own tokens.
- Leave `/metrics` unrouted (scrape it on the private address).
- Response timeouts must allow 30s long polls — Traefik's defaults do; a tight `respondingTimeouts` would break rotation propagation and UI commands.
- Set `forwarded_allow_ips` to Traefik's address so logs show agents' real IPs.
- Keys cross the Traefik → coordinator hop in plain HTTP. Bind the coordinator to `127.0.0.1` when Traefik runs on the same host, otherwise keep that hop on a trusted network. See [Security](Security#coordinator).

### Uplink locks

Agents whose `tuning.uplink` names the same uplink [tune](Upload-Tuning) one at a time: each takes a lease on the uplink from the coordinator before probing and releases it after. Leases live in memory and expire on their own (a tune's worst case plus five minutes, two hours at most).

### Coordinator HTTP API

Listed in [HTTP API Reference](HTTP-API-Reference#coordinator-api).

### See Also

- [Key Pools and Rotation](Key-Pools-and-Rotation) — the rotation rules the coordinator applies
- [Web UI](Web-UI) — what the coordinator serves to people
- [Security](Security) — tokens, the plain-HTTP hop, the UI's trust model
