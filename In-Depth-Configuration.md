Every key in the agent and coordinator configs, with defaults. Both are YAML, loaded once at startup — changes need a restart. Unknown keys are errors, so a typo fails loudly instead of being ignored.

### Agent config

Default location `/etc/ferryman/config.yaml` (`-c`, or `$FERRYMAN_CONFIG`).

```yaml
hostname: null            # what {hostname} expands to; default $FERRYMAN_HOSTNAME, else the system's
coordinator: null         # see below
paths:
  runtime: /run/ferryman          # sockets, rendered rclone.conf, leased keys (use tmpfs)
  cache: /var/cache/ferryman      # VFS cache, one dir per unit
  state: /var/lib/ferryman        # pool state, granted claims
  logs: /var/log/ferryman         # one rclone log per unit
api:
  socket: null                    # default <paths.runtime>/api.sock
  socket_mode: 0660
  listen: null                    # {host, port}: TCP /healthz, /readyz, /metrics
rclone:
  binary: rclone
  log_level: INFO                 # rclone's --log-level
health:
  interval: 120                   # seconds between health checks
  stat_timeout: 10                # seconds a stat of a mount path may take
notify:
  level: warning
  batch: 60
  repeat: 21600
  mail: null                      # {to: [...], from, sendmail}
  webhook: null                   # {url, headers}
defaults:                 # for every unit unless it says otherwise
  uid: null
  gid: null
  cache_max_size: 10G
  cache_min_free_space: 100G
  warm: true
  dir_mode: 0775
  buffer_size: 16M                # mount read settings (see Units)
  vfs_cache_mode: full
  vfs_read_chunk_size: 128M
  vfs_read_ahead: "0"
tuning:                   # see Upload Tuning
  budget: 32G
  probe_bytes: 2G
  max_memory: 2G
  warmup: 3
  window: 15
  repeats: 2
  chunk_sizes: [8M, 16M, 32M, 64M, 128M, 256M]
  transfers: [1, 2, 4, 8, 12, 16]
  apply: suggest
  schedule: null
  uplink: null
  drift: 0.6
  drift_runs: 3
pools: {}
units: {}
transfers: {}
```

Names of pools, units and transfers must match `^[A-Za-z0-9][A-Za-z0-9_.-]*$`.

#### `paths`

Every file ferryman touches is derived from these:

| Path | What |
|------|------|
| `<runtime>/api.sock` | The control socket (unless `api.socket`) |
| `<runtime>/units/<unit>/rc.sock` | The unit's rclone rc socket |
| `<runtime>/units/<unit>/rclone.conf` | The unit's rendered rclone config (0600) |
| `<runtime>/keys/<pool>/<key>.json` | Keys leased from the coordinator (0600) |
| `<cache>/<unit>/` | The unit's VFS cache |
| `<state>/pools/<pool>.json` | A local pool's rotation state |
| `<state>/claims.json` | Claims the coordinator granted |
| `<logs>/<unit>.log` | rclone's log for the unit |

Unix socket paths are limited to 107 bytes: keep `paths.runtime` short (`/run/ferryman` is fine; a deep temp directory is not).

Mount paths and transfer sources are not derived from `paths`: each is given in full on its unit or transfer, and may not overlap any of these ([rules](Units#mount-paths)).

#### Upgrading from 0.1

0.2 removed `roots` and every path ferryman derived from it. The old keys fail at load with a message naming the replacement:

| 0.1 | 0.2 |
|-----|-----|
| `roots: {local: ..., remote: ...}` | Gone. Each path is written out in full. |
| unit `mountpoint: media/tv` | `mounts: [{path: /pool/remote/media/tv}]` — the old `<roots.remote>/<mountpoint>`, or anywhere else |
| unit `mount: false` | No `mounts` (an `rclone rcd`) |
| transfer without `source` (defaulted to `<roots.local>/<mountpoint>`) | `source:` is required: the old default, written out, e.g. `/pool/local/media/tv` |
| relative transfer `source` (under `roots.local`) | An absolute `source` |
| `/v1/status` unit `mount` string | `mounts` list, plus `serves` ([HTTP API](HTTP-API-Reference#agent-control-api)) |

```
roots was removed in 0.2: give each unit `mounts: [{path: /absolute/path}]` and each transfer an absolute `source`
unit media-tv: mountpoint removed in 0.2: use `mounts: [{path: /absolute/path}]` (no mounts: no FUSE)
transfer media-tv: source is required since 0.2 (an absolute path)
```

Run `ferryman verify` after converting: it checks the new [path rules](Units#mount-paths), which `roots` used to make unnecessary.

#### `api`

`listen` takes `{host: 127.0.0.1, port: 8470}` (those are the defaults when you give an empty mapping). Bind to `0.0.0.0` for Prometheus or Kubernetes probes. It never serves control endpoints. See [HTTP API Reference](HTTP-API-Reference#agent-probes).

#### `notify`

See [Notifications](Notifications#configuring-delivery).

| Key | Default | |
|-----|---------|-|
| `level` | `warning` | `info`, `warning` or `error`: least severe to send |
| `batch` | `60` | Seconds to collect events into one message |
| `repeat` | `21600` | Re-send an open problem after this long |
| `mail.to` | *(required with mail)* | List of addresses |
| `mail.from` | `ferryman@<hostname>` | |
| `mail.sendmail` | `/usr/sbin/sendmail` | Called as `sendmail -t -oi` |
| `webhook.url` | *(required with webhook)* | Receives a JSON POST |
| `webhook.headers` | `{}` | e.g. `Authorization` |

#### `defaults`

| Key | Default | |
|-----|---------|-|
| `uid`, `gid` | — | `--uid`/`--gid` for a unit's mounts and servers; owner of created mount dirs |
| `cache_max_size` | `10G` | Per-unit `--vfs-cache-max-size` (a unit's mounts and servers share one cache) |
| `cache_min_free_space` | `100G` | `--vfs-cache-min-free-space` for every unit |
| `warm` | `true` | Warm the dir cache after each start |
| `dir_mode` | `0775` | Mode of mount dirs ferryman creates (the last directory only; its parent must exist). YAML octal: `0775`, `02775`. |
| `buffer_size` | `16M` | `--buffer-size` for every unit: in-memory read-ahead per open file |
| `vfs_cache_mode` | `full` | `--vfs-cache-mode`: `off`, `minimal`, `writes`, `full` |
| `vfs_read_chunk_size` | `128M` | `--vfs-read-chunk-size`: size of each ranged read |
| `vfs_read_ahead` | `0` | `--vfs-read-ahead`, `full` mode only. Sizes need a suffix (a bare number is KiB to rclone). Each is overridable per unit; see [Units](Units#read-settings). |

#### `tuning`

| Key | Default | |
|-----|---------|-|
| `budget` | `32G` | Most a whole [tune](Upload-Tuning) may upload (counts against the daily cap) |
| `probe_bytes` | `2G` | Most one probe run may upload |
| `max_memory` | `2G` | Transfers × chunk size never exceeds this |
| `warmup`, `window` | `3`, `15` | Seconds discarded, then measured, per probe run |
| `repeats` | `2` | Runs per setting; the best counts |
| `chunk_sizes` | `8M` … `256M` | Step A's grid, ascending |
| `transfers` | `1, 2, 4, 8, 12, 16` | Step B's grid, ascending, starting at 1 |
| `apply` | `suggest` | `auto`: apply non-noisy results and re-tune on drift |
| `schedule` | — | Cron expression for re-tunes |
| `uplink` | — | Shared-uplink name for coordinator tune locks |
| `drift`, `drift_runs` | `0.6`, `3` | Runs in a row below this fraction of the profile's rate raise `tune.drift` |

#### `pools`, `units`, `transfers`

Field-by-field in [Key Pools and Rotation](Key-Pools-and-Rotation#defining-a-pool), [Units](Units#defining-a-unit), [Serving](Serving#defining-a-server) and [Transfers](Transfers#defining-a-transfer). Cross-checks at load:

- A unit's `pool` must exist; `drive` units need one.
- Read sizes need a suffix; `vfs_read_ahead` needs `vfs_cache_mode: full`; read settings only on units with mounts or servers.
- Mount paths and transfer sources are absolute, without `..`.
- A `read_only` mount can't set `allow_other` or `default_permissions` differently from the mount it binds.
- A server beyond loopback needs auth (or `allow_unauthenticated`); `nfs` needs `vfs_cache_mode` `writes` or `full`; server ports may not overlap across units, FTP passive ranges included; server `options` may not set VFS settings ([Serving](Serving)).
- `roots`, `mountpoint`, `mount` and a missing transfer `source` are refused with the 0.2 replacement.
- A transfer's `unit` must exist; `schedule` (and `tuning.schedule`) must be a valid cron expression.
- `allow_empty`/`max_delete` only with `mode: sync`; a sync's `dest` may only use weekly time placeholders.
- [Placeholders](Placeholders) must be known names, with time ones only in `dest`.

Some checks depend on the host and run in `ferryman verify` and at agent start instead: placeholders expand, mount paths avoid system directories and ferryman's own paths, no path is mounted twice or inside another, transfer sources don't overlap mounts, and server secret files exist with safe modes. See [CLI Reference](CLI-Reference#ferryman-verify).
- A local pool needs `keys_dir` and at least one key, no duplicates; a `coordinator: true` pool has neither, and requires a `coordinator:` block.

#### `coordinator`

| Key | Default | |
|-----|---------|-|
| `url` | *(required)* | e.g. `https://ferryman.example.org` |
| `token_file` | *(required)* | File holding this agent's token |
| `agent` | — | Informational; the token identifies the agent |
| `report_interval` | `15` | Seconds between status reports |
| `commands` | `true` | Accept restart/run/tune commands from the web UI |

### Coordinator config

Default location `/etc/ferryman/coordinator.yaml` (`-c`, or `$FERRYMAN_COORDINATOR_CONFIG`).

```yaml
listen:
  host: 127.0.0.1
  port: 8470
  forwarded_allow_ips: 127.0.0.1   # Traefik's address(es), trusted for X-Forwarded-For
state: /var/lib/ferryman-coordinator
watch_timeout: 30                  # seconds a long poll (watch, commands) waits
ui:
  enabled: false
  user_header: X-authentik-username   # null disables the check (testing only)
rclone:
  binary: rclone                   # runs key probes; needed only with `probe:`
  log_level: INFO
pools:                             # same shape as an agent's local pools
  uploads:
    keys_dir: /etc/ferryman/keys
    keys: [sa-01@proj.iam.gserviceaccount.com, sa-02@proj.iam.gserviceaccount.com]
    probe:                         # optional; coordinator pools only
      drive_id: 0AAAAAAAAAAAAAAAAAA   # a shared drive every key can write to
      interval: 3600               # seconds between probes of an exhausted key (min 300)
      size: 1K                     # each probe's upload
agents:
  pve-node-01:
    token_sha256: <64 hex chars from ferryman token>
    pools: [uploads]               # pools this agent may lease
```

Checks at load: pools are local pools (no `coordinator: true`), `probe.interval` is at least 300s, agents reference existing pools, agent names are valid, no two agents share a token hash. At startup every key file is validated and each pool's current key logged.

### Environment variables

| Variable | Used by | |
|----------|---------|-|
| `FERRYMAN_CONFIG` | CLI, agent | Default agent config path |
| `FERRYMAN_COORDINATOR_CONFIG` | coordinator | Default coordinator config path |
| `FERRYMAN_SOCKET` | CLI | Agent socket to talk to |
| `FERRYMAN_HOSTNAME` | agent | `{hostname}` when `hostname:` is unset |
| `NOTIFY_SOCKET`, `WATCHDOG_USEC` | agent | Set by systemd; not passed on to rclone |
| `JOURNAL_STREAM` | agent | Set by systemd; drops timestamps from log lines |

Any other variable can be read into a mount path or a transfer's paths with `{env:NAME}`.

### See Also

- [Examples](Examples) — complete configs
- [Deployment](Deployment)
