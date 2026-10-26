The controller is where ferryman's configuration lives. `ferryman controller` holds one YAML file describing every host: which drives exist, and how each host runs them. It hands each agent its part, owns the service-account keys and every pool's rotation state, collects every agent's events and decides what to notify, and serves the [Web UI](Web-UI).

Every agent needs a controller. An agent's own file, `/etc/ferryman/agent.yaml`, says only where the controller is, which token to use, and what belongs to the machine itself (its paths, its API socket, its rclone binary). Everything else comes from the controller.

### What it does

- **Config.** It reads `/etc/ferryman/controller.yaml` and renders each agent's [slice](#slices): that agent's units, transfers and settings, resolved. Agents follow their slice with a long poll and [apply a new one in place](#applying-a-new-config), restarting only what changed. The controller [reloads](#reloading-the-controller) its file when it changes.
- **Leases.** An agent asks for a pool's current key and gets its credentials, the pool's size and its epoch. It may lease only the pools of the units bound to it. See [Key Pools and Rotation](Key-Pools-and-Rotation).
- **Shared rotation.** A cap hit on any agent is reported to the controller, with the key it was using, so concurrent hits rotate once. Every agent follows each pool's epoch with a long poll (`watch`, answered within `watch_timeout`, 30s), so a rotation triggered on one host moves every host's mounts within moments, without a remount.
- **Key probes.** With `probe:` on a pool, the controller tests each exhausted key every hour with a small upload and returns it to the pool as soon as one lands. See [Key Pools and Rotation](Key-Pools-and-Rotation#probing-exhausted-keys).
- **Events and notifications.** Agents deliver every event to the controller, in order, through outages. The controller stores them, raises events of its own, and is the only part of ferryman that notifies anyone. See [Events](#events) and [Notifications](Notifications).
- **Reports and commands.** Agents report their status every `report_interval` seconds and collect commands from the UI with long polls. See [Web UI](Web-UI).
- **Uplink locks.** Agents behind one uplink [tune](Upload-Tuning) one at a time. See [Uplink locks](#uplink-locks).

```bash
ferryman controller -c /etc/ferryman/controller.yaml
```

It needs no root, and rclone only for key probes. [Deployment](Deployment#the-controller-under-systemd) has the systemd unit, the container and the Kubernetes manifests.

### The config model

A **unit** says *what* is mounted: the drive, its key pool and how it is read. A **binding** says *how one agent runs it*: where it is mounted, as which uid, with what cache and which servers. The same unit can be bound differently on a Proxmox host, inside an Emby container and on a Talos node.

```yaml
# /etc/ferryman/controller.yaml
listen: {host: 127.0.0.1, port: 8470, forwarded_allow_ips: 127.0.0.1}
defaults:
  uid: 1000
  gid: 1000
pools:
  uploads:
    keys_dir: /etc/ferryman/keys
    keys: [sa-01@proj.iam.gserviceaccount.com, sa-02@proj.iam.gserviceaccount.com]
    probe: {interval: 3600}             # test exhausted keys hourly, on the first unit's drive
units:                                  # WHAT: no paths, no hosts
  media-tv:
    drive_id: 0AAAAAAAAAAAAAAAAAA
    pool: uploads
  backups:
    drive_id: 0ACCCCCCCCCCCCCCCCC
    pool: uploads
agents:
  pve-01:                               # a Proxmox host: mounts, serves, uploads
    token_sha256: <64 hex chars from ferryman token>
    defaults: {cache_max_size: 50G, cache_min_free_space: 200G}
    units:
      media-tv:
        mounts:
          - path: /pool/google/media/tv
          - {path: /srv/media/tv, read_only: true}
        serve: [{type: webdav, addr: "127.0.0.1:8081"}]
      backups: {}                       # no mounts: an rclone rcd for transfers
    transfers:
      pve-dump:
        unit: backups
        mode: sync
        source: /var/lib/vz/dump
        dest: proxmox/{hostname}/{weekday}
        schedule: "30 4 * * *"
  emby-01:                              # inside the Emby container: read-only, its own uid
    token_sha256: <64 hex chars from ferryman token>
    units:
      media-tv:
        mounts: [{path: /media/tv, read_only: true}]
        uid: 1001
        buffer_size: 64M                # this host only: overrides the unit's read policy
```

| Section | What |
|---------|------|
| `pools` | Service-account keys and their rotation. See [Key Pools and Rotation](Key-Pools-and-Rotation). |
| `units` | What each unit is: `backend`, `drive_id`, `pool`, `options`, and its read policy (`buffer_size`, `vfs_cache_mode`, `vfs_read_chunk_size`, `vfs_read_ahead`, `warm`). No paths and no hosts. See [Units](Units). |
| `agents.<a>.token_sha256` | The sha256 of the agent's token. See [Agents and tokens](#agents-and-tokens). |
| `agents.<a>.units` | That agent's bindings: `mounts`, `serve`, `uid`, `gid`, `cache_max_size`, `mount_args`, and, for this host only, any of the unit's read policy. A unit that no agent binds runs nowhere. |
| `agents.<a>.transfers` | That agent's [transfers](Transfers): each reads a source on that host, through a unit bound on it. |
| `agents.<a>.defaults` | That host's own defaults: `uid`, `gid`, `cache_max_size`, `cache_min_free_space`, `dir_mode`. |
| `agents.<a>.tuning` | That host's [tuning](Upload-Tuning), field by field over the controller's (its `uplink`, its `max_memory`). |
| `defaults`, `tuning`, `health` | For every agent. |
| `events`, `notify` | The controller's event store and [notifications](Notifications). |
| `listen`, `state`, `watch_timeout`, `ui`, `rclone` | The controller itself. |

Every key with its default is in [In-Depth Configuration](In-Depth-Configuration#controller-config), and [`contrib/controller.example.yaml`](https://github.com/andronics/ferryman/blob/main/contrib/controller.example.yaml) lists them all. Unknown keys are errors, so a typo fails loudly.

Identical hosts can share one binding with YAML anchors:

```yaml
units:
  media-tv: {drive_id: 0AAAAAAAAAAAAAAAAAA, pool: uploads}
agents:
  talos-01: &node
    token_sha256: <64 hex chars>
    units:
      media-tv: {mounts: [{path: /var/lib/drive/media-tv}]}
  talos-02: {<<: *node, token_sha256: <64 hex chars>}
  talos-03: {<<: *node, token_sha256: <64 hex chars>}
```

#### The agent's own file

```yaml
# /etc/ferryman/agent.yaml
controller:
  url: https://ferryman.example.org
  token_file: /etc/ferryman/token
hostname: null            # {hostname}: $FERRYMAN_HOSTNAME, else the system's name
paths: {state: /var/lib/ferryman, cache: /var/cache/ferryman, logs: /var/log/ferryman, runtime: /run/ferryman}
api: {listen: null}
rclone: {binary: rclone, log_level: INFO}
```

It holds what describes the machine and what the agent needs before it can reach the controller. An agent file that still has `pools`, `units`, `transfers`, `defaults` or `tuning` fails to load with `... moved to the controller's config in 0.3 (see ferryman migrate)`. The agent reads it once at start: change it, then restart the agent. Reference in [In-Depth Configuration](In-Depth-Configuration#agent-config).

### Precedence

Two kinds of setting resolve differently:

| Settings | Resolved, last wins |
|----------|---------------------|
| **Host settings**: `uid`, `gid`, `cache_max_size` | built-in → controller `defaults` → `agents.<a>.defaults` → the binding |
| **Host settings**: `cache_min_free_space`, `dir_mode` | built-in → controller `defaults` → `agents.<a>.defaults` |
| **A unit's policy**: `buffer_size`, `vfs_cache_mode`, `vfs_read_chunk_size`, `vfs_read_ahead`, `warm` | built-in → controller `defaults` → the unit → the binding |

An agent's `defaults` never change a unit's policy; only a binding of that unit does. That stops a host default from silently changing how one unit reads. `ferryman status` and `/v1/status` say where each read setting came from: `binding`, `unit`, `defaults` or `built-in`. See [Units](Units#read-settings).

### Agents and tokens

Every agent authenticates with its own bearer token. The controller stores only the token's sha256:

```bash
ferryman token
```
```
token:        mJ0x9...            -> the agent's token_file
token_sha256: 3f1c...             -> agents.<name>.token_sha256 in controller.yaml
```

- **The token is the agent's identity.** Whichever host presents it gets that agent's slice. `controller.agent` in the agent's file is informational only.
- **One token per agent.** Two agents with the same hash is a load error (`agent b: token shared with another agent`). On Kubernetes, that means one token per node: the controller keys slices, reports and events by agent.
- **Name each agent after its host's `{hostname}`.** The controller can't see an agent's hostname, so its [overlap check](#overlapping-syncs) takes `{hostname}` as the agent's name.
- **Pools follow bindings.** An agent may lease the pools of the units bound to it, and no others (403).
- Tokens are compared in constant time against every configured agent. Keep the agent's `token_file` 0600.

**An unknown or revoked token never stops an agent's units.** A typo in a hash must not unmount a host. The agent keeps running what it has, keeps retrying, and its events wait in its outbox until it is accepted again.

### Slices

For each agent the controller renders a **slice**: what that agent needs, resolved. That is its bindings merged with their units and the defaults, its transfers, the tuning and health settings, and the names of the pools it may lease. There is no key material in it (keys are leased separately) and no notification settings (agents don't notify).

```json
{"schema": 1, "version": "34b8ba86a10753b8", "agent": "emby-01",
 "units": {"media-tv": {"unit": {"backend": "drive", "pool": "uploads", "drive_id": "0AAAAAAAAAAAAAAAAAA",
                                 "mounts": [{"path": "/media/tv", "read_only": true}], "uid": 1001,
                                 "buffer_size": "64M", "...": "..."},
                        "set_by": {"buffer_size": "binding"}}},
 "transfers": {}, "pools": ["uploads"], "defaults": {"...": "..."}, "tuning": {"...": "..."}, "health": {"...": "..."}}
```

- **`version`** is a hash of the rendered slice. Editing another agent's binding leaves this agent's version unchanged, so it isn't woken for nothing.
- **`schema`** changes only when the shape of the slice does. An agent refuses a schema it doesn't know and keeps what it has; upgrade the controller and the agents together.
- **`set_by`** records whether each read setting came from the unit or the binding.

On receipt, the agent combines its own file and the slice into the flat config it runs, checks it on the host, and applies it.

### Applying a new config

When its slice changes, an agent applies it in place. Mounts that didn't change are never touched.

1. **Check.** The agent runs the checks only the host can make (see [Validation](#validation)). A slice that fails is rejected: nothing is applied, and the previous config stays in force.
2. **Start** new units.
3. **Restart** units whose spec changed. A unit with a transfer running on it is left alone until the run ends: a restart would abort the upload.
4. **Stop** removed units, unmounting them. A unit a running transfer still uses waits for the run to end.
5. **Transfers.** A new one is scheduled. A changed or removed one finishes its current run first, then its runner is replaced or dropped. A config change never kills a run.
6. **Tuning and health** apply in place; a changed tuning schedule is rescheduled.
7. **Pools.** The agent starts watching new pools, and stops watching unused ones and deletes their cached key.
8. **Save** the slice to the cache.

**What restarts a unit.** A unit's *spec* is everything its rclone process is built from: the resolved unit (backend, `pool`, `drive_id`, `options`, mounts, servers, `mount_args`), its read settings, uid/gid, cache size and warm-up, `cache_min_free_space`, `dir_mode`, `health.stat_timeout`, and the agent's `rclone` settings. A unit restarts only if its spec changed, so the same value arriving from somewhere else (a binding instead of the defaults) restarts nothing. Moving a unit to another pool does restart it. A new key in the same pool never does: rotation moves running units with `backend set`.

**The agent's config state**, reported to the controller with every status report:

| State | Meaning |
|-------|---------|
| `applied` | The current slice is fully in force |
| `pending` | Applied, except what waits for a running transfer, listed as e.g. `restart unit media-tv after transfer media-tv` or `update transfer pve-dump after its run`. It goes ahead when the run ends. |
| `rejected` | A newer slice failed this host's checks. The previous version stays in force; the error says why. |
| `cached` | Running the slice cached on disk, not yet confirmed by the controller (it started during an outage) |

The agent logs each step (`applying config version ...`, `unit media-tv: restarting for the new config`, `config version ... rejected, ... stays in force: ...`). The controller raises `agent.config_rejected` when an agent refuses its slice, and `agent.config_applied` once it applies one again. The current UI doesn't show the config state yet; it is in each agent's report in `/ui/api/state`.

### Reloading the controller

The controller re-reads its file:

- **on its own**, when the file changes: it checks every 10 seconds. That covers a Kubernetes Secret update, which swaps the file in place;
- **on `SIGHUP`**, at once: `systemctl reload ferryman-controller`, or `docker kill -s HUP ferryman-controller`.

If the new file is valid, it is put in force, and every agent whose slice changed is woken and applies it. Pool state carries on across a reload, and open problems carry on unless their rule is gone.

If it is **invalid**, the previous config stays in force. The controller logs `config not reloaded, the previous one stays in force: ...`, raises a `config.invalid` event (and `config.reloaded` once a later version loads), and shows the error as `config_error` in the UI's state. Agents see nothing of a config that didn't load. At startup there is no previous config, so an invalid file stops `ferryman controller` with the error.

### Validation

The controller refuses a config at load, or on a reload, that fails any of these:

- **Names and references.** Pool, unit and agent names match `^[A-Za-z0-9][A-Za-z0-9_.-]*$`. Every reference resolves: a binding names a known unit (`agent a: unknown unit 'nope'`), a transfer a unit bound on the same agent (`agent a: transfer d: unit 'backups' is not bound on this agent`), a unit a known pool.
- **Fields.** Every mount, server and transfer as described in [Units](Units), [Serving](Serving) and [Transfers](Transfers).
- **Each unit and binding combined.** `nfs` needs `vfs_cache_mode` `writes` or `full`; read settings need a mount or a server; `vfs_read_ahead` needs `full` cache mode; a `read_only` mount's FUSE options match the mount it binds.
- **Ports**, within each agent: no two servers on overlapping ports, FTP passive ranges included.
- **Tokens:** valid sha256 hex, one per agent.
- **Probes:** a probing pool has a drive (`pool uploads: probe needs a drive_id, or a unit on the pool with one`).
- **[Overlapping syncs](#overlapping-syncs)**, across agents and within one.

Each agent's slice is checked as that agent would build it, short of the host itself. The rest needs the host, so the agent checks it each time it applies a slice, and `ferryman verify` checks it on demand:

- [placeholders](Placeholders) expand (an unset `{env:NAME}` is an error);
- the [mount path rules](Units#mount-paths): no system directories, nothing over ferryman's own paths, no path mounted twice or inside another, transfer sources clear of mounts;
- server secret files exist, with safe modes;
- no server on the agent's own `api.listen` port.

#### Overlapping syncs

Two transfers *moving* or *copying* into the same folder is harmless: each only adds its own files. A `sync` mirrors its source and deletes whatever else is at its destination, so a sync whose destination contains, or is inside, another transfer's destination on the same drive would delete that transfer's uploads.

The controller sees every transfer, so it refuses such a config at load:

```
agent pve-01's transfer pve-dump (sync to /proxmox) and agent pve-02's transfer pve-dump (sync to /proxmox/pve-02) overlap on 0ACCCCCCCCCCCCCCCCC: a sync deletes what it doesn't have, so give each its own folder
```

Two transfers clash when they target the same drive (the unit's `drive_id`, or its pool without one), one destination contains the other or equals it, and either is a `sync`. Each destination is compared by its fixed part:

- `{hostname}` is taken as the **agent's name**, `{transfer}` and `{unit}` as theirs;
- a destination is cut back to the last whole directory before `{env:NAME}` (the controller can't see an agent's environment) or a time placeholder. `proxmox/{hostname}/{weekday}` on agent `pve-01` is compared as `proxmox/pve-01`; `{env:NODE}/dumps` as the whole drive.

An uncertain case counts as a clash. Give each host its own folder, with `{hostname}` and agents named after their hosts. This replaces the 0.2 coordinator's runtime claims (`/v1/claims`, `claims.json`), which are gone.

### Outages and the cache

An agent keeps the last slice it applied and its current key on disk, in its state directory:

| File | What |
|------|------|
| `<paths.state>/controller/slice.json` (0600) | The last applied slice |
| `<paths.state>/controller/keys/<pool>/<key>.json` (0600, root-only) | The current leased key: the file rclone reads |
| `<paths.state>/controller/outbox.jsonl` | Events not yet delivered to the controller |

**At startup** the agent asks the controller for its slice, with a 10s timeout:

1. If it answers, the agent checks the slice and starts from it.
2. If it doesn't and a cached slice exists, the agent starts from the cache and the cached key. It reports `cached` until the controller answers again, then applies whatever is current.
3. With neither, the agent starts nothing and retries with backoff (5s, doubling to 60s). Until it has a config it doesn't serve its API: `ferryman status` can't reach it, `/readyz` doesn't answer, and systemd's `READY=1` waits.

If the controller's slice fails this host's checks at startup, the agent starts from the cached slice instead and reports `rejected`; with no cache it exits with the error.

**While the controller is down:**

| Keeps working | Waits for the controller |
|---------------|--------------------------|
| Mounts, servers, scheduled transfers | Rotation: a cap hit fails the transfer instead |
| Unit restarts, on the cached key, after a crash or an agent restart | Config changes |
| Health checks, healing mounts and servers in place | Events: they queue in the outbox and arrive late, in order |
| The local CLI | Notifications: only the controller sends them |
| | UI commands and uplink locks |

Watches, reports and the config poll retry with backoff from 5s to 60s. Agents record `controller.unreachable` and `controller.recovered` in their own history, and export `ferryman_controller_reachable` per pool; see [Metrics](Metrics).

The cache is replaced only by a newer applied slice and is never deleted automatically. The key cache means a root-only key file sits on the agent's disk: see [Security](Security#keys).

### Events

Agents never notify anyone. Every event an agent emits (`unit.failed`, `transfer.failed`, `pool.rotated`, `tune.drift`, ...) goes into its outbox, numbered in order, and a sender posts the outbox to the controller, oldest first, through outages and restarts. The controller stores every agent's events and its own in `<state>/events.jsonl` for `events.retention_days` (30), evaluates its rules over them, and sends notifications.

It raises these itself:

| Event | When |
|-------|------|
| `agent.silent` / `agent.recovered` | No report for `events.silent_after` (120s) / reporting again |
| `agent.config_rejected` / `agent.config_applied` | An agent refused its slice (with why) / applies one again |
| `config.invalid` / `config.reloaded` | A reload of `controller.yaml` failed, the previous config stays / a later version loaded |
| `pool.exhausted` / `pool.recovered` | Every key in a pool is capped / one is usable again |
| `probe.recovered` | A probe returned a key early |

The catch of controller-only notifications is that **nothing notifies while the controller is down**. Watch the controller itself from outside ferryman: Prometheus can scrape its `/healthz` and `ferryman_controller_*` metrics. See [Notifications](Notifications).

### Decommissioning an agent

Removing an agent from the config doesn't stop its units: like an unknown token, it never unmounts a host. Take a host out in two steps:

1. Give it no units, `units: {}` (and no transfers). On the next reload it stops and unmounts everything, and deletes its cached keys.
2. Then remove the agent from the config, and stop and disable `ferryman` on the host.

### Behind Traefik

The controller speaks plain HTTP; put Traefik in front of it to terminate TLS. A file-provider sketch:

```yaml
http:
  routers:
    ferryman-api:
      rule: Host(`ferryman.example.org`) && PathPrefix(`/v2/`)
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

- `/v2/` must **not** sit behind forward-auth: agents bring their own tokens.
- Leave `/metrics` unrouted (scrape it on the private address).
- Response timeouts must allow 30s long polls (`watch_timeout`): the config poll, pool watches and commands all wait that long. Traefik's defaults do; a tight `respondingTimeouts` would delay config changes, rotation and UI commands.
- Set `forwarded_allow_ips` to Traefik's address so logs show agents' real IPs.
- Keys cross the Traefik → controller hop in plain HTTP. Bind the controller to `127.0.0.1` when Traefik runs on the same host, otherwise keep that hop on a trusted network. See [Security](Security#controller).

### Uplink locks

Agents whose `tuning.uplink` names the same uplink [tune](Upload-Tuning) one at a time: each takes a lease on the uplink from the controller before probing and releases it after. Set it per agent (`agents.<a>.tuning: {uplink: home}`). Leases live in memory and expire on their own (a tune's worst case plus five minutes, two hours at most).

### Controller HTTP API

Listed in [HTTP API Reference](HTTP-API-Reference#controller-api). Everything is under `/v2`; a 0.2 agent calling `/v1` gets a 410 telling it to upgrade.

### See Also

- [In-Depth Configuration](In-Depth-Configuration#controller-config) — every key of `controller.yaml` and `agent.yaml`
- [Units](Units) — units, bindings and read settings
- [Key Pools and Rotation](Key-Pools-and-Rotation) — the rotation rules the controller applies
- [Notifications](Notifications) — rules, channels and the outbox
- [Deployment](Deployment#upgrading) — running it, and upgrading from the 0.2 coordinator
- [Security](Security) — tokens, the plain-HTTP hop, the cached keys
