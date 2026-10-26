Every key in the controller's config and in the agent's own file, with defaults. Both are YAML. Unknown keys are errors, so a typo fails loudly instead of being ignored.

- **`controller.yaml`** holds everything: pools, units, every agent's bindings and transfers, the defaults, tuning, health, events and notifications. The controller [reloads it](Controller#reloading-the-controller) when it changes; agents apply their part in place.
- **`agent.yaml`** holds only what the host itself knows and what the agent needs before it can reach the controller. The agent reads it once at start: changes need an agent restart.

[`contrib/controller.example.yaml`](https://github.com/andronics/ferryman/blob/main/contrib/controller.example.yaml) and [`contrib/agent.example.yaml`](https://github.com/andronics/ferryman/blob/main/contrib/agent.example.yaml) list every setting with its default.

### Controller config

Default location `/etc/ferryman/controller.yaml` (`-c`, or `$FERRYMAN_CONTROLLER_CONFIG`).

```yaml
listen:
  host: 127.0.0.1
  port: 8470
  forwarded_allow_ips: 127.0.0.1   # Traefik's address(es), trusted for X-Forwarded-For
state: /var/lib/ferryman-controller
watch_timeout: 30                  # seconds a long poll (config, watch, commands) waits
ui:
  enabled: false
  user_header: X-authentik-username   # null disables the check (testing only)
rclone:
  binary: rclone                   # runs key probes; needed only with `probe:`
  log_level: INFO
events:
  retention_days: 30               # how long the controller keeps events
  silent_after: 120                # seconds without a report before agent.silent
notify:
  batch: 60                        # collect this long, then one message per channel
  repeat: 6h                       # re-send a problem still open after this long
  channels: {}
  rules: null                      # null: the default rule (every warning and error, to every channel)
actions:
  enabled: true                    # false: rules' `do` only record what they'd do (action.planned)
health:                   # every agent's
  interval: 120                    # seconds between health checks
  stat_timeout: 10                 # seconds a stat of a mount path may take
tuning:                   # every agent's; agents.<a>.tuning overrides it field by field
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
defaults:                 # see Precedence below
  uid: null
  gid: null
  cache_max_size: 10G
  cache_min_free_space: 100G
  warm: true
  dir_mode: 0775
  buffer_size: 16M                 # mount read settings (see Units)
  vfs_cache_mode: full
  vfs_read_chunk_size: 128M
  vfs_read_ahead: "0"
pools: {}
units: {}
agents: {}
```

Names of pools, units, agents and transfers must match `^[A-Za-z0-9][A-Za-z0-9_.-]*$`.

#### `listen`, `state`, `watch_timeout`, `ui`, `rclone`

| Key | Default | |
|-----|---------|-|
| `listen.host` | `127.0.0.1` | Bind address. `0.0.0.0` in a container. Keep it reachable only by Traefik and the agents: see [Security](Security#controller). |
| `listen.port` | `8470` | |
| `listen.forwarded_allow_ips` | `127.0.0.1` | Proxies whose `X-Forwarded-For` is trusted, for logging |
| `state` | `/var/lib/ferryman-controller` | Pool rotation state, probes, events, open problems (see [below](#the-controllers-state)) |
| `watch_timeout` | `30` | Seconds a long poll waits before answering "no change" |
| `ui.enabled` | `false` | The [Web UI](Web-UI) at `/ui/` |
| `ui.user_header` | `X-authentik-username` | Header the auth proxy sets; requests without it are refused. `null` disables the check (testing only). |
| `rclone.binary`, `rclone.log_level` | `rclone`, `INFO` | For [key probes](Key-Pools-and-Rotation#probing-exhausted-keys) only |

#### `defaults`

| Key | Default | |
|-----|---------|-|
| `uid`, `gid` | — | `--uid`/`--gid` for a unit's mounts and servers; owner of created mount dirs |
| `cache_max_size` | `10G` | Per-unit `--vfs-cache-max-size` (a unit's mounts and servers share one cache) |
| `cache_min_free_space` | `100G` | `--vfs-cache-min-free-space` for every unit |
| `warm` | `true` | Warm the dir cache after each start |
| `dir_mode` | `0775` | Mode of mount dirs ferryman creates (the last directory only; its parent must exist). YAML octal: `0775`, `02775`. |
| `buffer_size` | `16M` | `--buffer-size`: in-memory read-ahead per open file |
| `vfs_cache_mode` | `full` | `--vfs-cache-mode`: `off`, `minimal`, `writes`, `full` |
| `vfs_read_chunk_size` | `128M` | `--vfs-read-chunk-size`: size of each ranged read |
| `vfs_read_ahead` | `0` | `--vfs-read-ahead`, `full` mode only. Sizes need a suffix (a bare number is KiB to rclone). See [Units](Units#read-settings). |

How these combine with a unit, an agent's `defaults` and a binding:

| Settings | Resolved, last wins |
|----------|---------------------|
| `uid`, `gid`, `cache_max_size` | built-in → `defaults` → `agents.<a>.defaults` → the binding |
| `cache_min_free_space`, `dir_mode` | built-in → `defaults` → `agents.<a>.defaults` |
| `buffer_size`, `vfs_cache_mode`, `vfs_read_chunk_size`, `vfs_read_ahead`, `warm` | built-in → `defaults` → the unit → the binding |

An agent's `defaults` never change a unit's read policy. See [Controller](Controller#precedence).

#### `tuning`

Every agent's [upload tuning](Upload-Tuning). An agent's `tuning:` overrides it field by field: typically its `uplink`, `max_memory` or `schedule`.

| Key | Default | |
|-----|---------|-|
| `budget` | `32G` | Most a whole tune may upload (counts against the daily cap) |
| `probe_bytes` | `2G` | Most one probe run may upload |
| `max_memory` | `2G` | Transfers × chunk size never exceeds this |
| `warmup`, `window` | `3`, `15` | Seconds discarded, then measured, per probe run |
| `repeats` | `2` | Runs per setting; the best counts |
| `chunk_sizes` | `8M` … `256M` | Step A's grid, ascending |
| `transfers` | `1, 2, 4, 8, 12, 16` | Step B's grid, ascending, starting at 1 |
| `apply` | `suggest` | `auto`: apply non-noisy results and re-tune on drift |
| `schedule` | — | Cron expression for re-tunes |
| `uplink` | — | Shared-uplink name for the controller's [tune locks](Controller#uplink-locks) |
| `drift`, `drift_runs` | `0.6`, `3` | Runs in a row below this fraction of the profile's rate raise `tune.drift` |

#### `health`

| Key | Default | |
|-----|---------|-|
| `interval` | `120` | Seconds between every agent's [health checks](Health-and-Supervision#the-health-check) |
| `stat_timeout` | `10` | Seconds a `stat` of a mount path may take before the mount counts as wedged |

#### `events`

| Key | Default | |
|-----|---------|-|
| `retention_days` | `30` | Days of events the controller keeps in `<state>/events.jsonl` |
| `silent_after` | `120` | Seconds without a report before the controller raises `agent.silent` (at least 30) |

#### `notify`

Only the controller notifies. See [Notifications](Notifications) for channels and rules.

| Key | Default | |
|-----|---------|-|
| `batch` | `60` | Collect notifications this long, then send one message per channel. Seconds, or a duration (`90s`, `15m`, `6h`, `2d`). |
| `repeat` | `6h` | Re-send a problem still open after this long |
| `channels` | `{}` | Name → exactly one of `smtp`, `sendmail`, `webhook` |
| `rules` | `null` | `null`: one default rule sending every warning and error to every channel. `[]`: nothing is sent. A rule's `do` makes it act: see [Rules that act](Notifications#rules-that-act). |

#### `actions`

| Key | Default | |
|-----|---------|-|
| `enabled` | `true` | `false`: every rule's `do` only records what it would have done (`action.planned`); the rules keep notifying. A kill switch, and a way to try new rules. |

#### `pools`

Field by field in [Key Pools and Rotation](Key-Pools-and-Rotation#defining-a-pool): `keys_dir`, `keys`, `quota_window`, `probe`. The controller's pools are the only ones; leave out `controller`, which is always `false` here.

#### `units`

What each unit is, wherever it runs: `backend`, `pool`, `drive_id`, `options`, `warm` and the four read settings. Field by field in [Units](Units#defining-a-unit).

#### `agents`

One entry per agent:

| Key | Default | |
|-----|---------|-|
| `token_sha256` | *(required)* | The sha256 of the agent's token, 64 lowercase hex characters (`ferryman token`). One per agent. |
| `defaults` | `{}` | This host's `uid`, `gid`, `cache_max_size`, `cache_min_free_space`, `dir_mode`. Nothing else: an agent's defaults never change a unit's read policy. |
| `tuning` | `{}` | Field-by-field overrides of `tuning` |
| `units` | `{}` | Bindings: unit name → how this agent runs it. Fields in [Units](Units#bindings) and [Serving](Serving#defining-a-server). |
| `transfers` | `{}` | This agent's transfers; each `unit` must be bound on this agent. Fields in [Transfers](Transfers#defining-a-transfer). |

An agent may lease the pools of the units bound to it, and no others.

#### Checks at load

The controller refuses a config, at start or on a reload, that fails any of these. On a reload the previous config stays in force. Details in [Controller](Controller#validation).

- Names are valid; every reference resolves: a binding to a unit, a transfer to a unit bound on the same agent, a unit to a pool. `drive` units need a pool.
- Tokens are 64 hex characters; no two agents share one.
- Read sizes need a suffix; `vfs_read_ahead` needs `vfs_cache_mode: full`; read settings only on a unit bound with mounts or servers; `nfs` needs `vfs_cache_mode` `writes` or `full`. These are checked for each binding with its unit.
- Mount paths and transfer sources are absolute, without `..`; a `read_only` mount can't set `allow_other` or `default_permissions` differently from the mount it binds.
- A server beyond loopback needs auth (or `allow_unauthenticated`); server ports may not overlap within an agent, FTP passive ranges included; server `options` may not set VFS settings ([Serving](Serving)).
- `schedule` (and `tuning.schedule`) must be a valid cron expression; `allow_empty`/`max_delete` only with `mode: sync`; a sync's `dest` may only use weekly time placeholders; [placeholders](Placeholders) must be known names, with time ones only in `dest`.
- No [sync overlaps](Controller#overlapping-syncs) another transfer's destination on the same drive, across agents or within one.
- A pool with `probe` has a drive: its `drive_id`, or a unit on the pool with one; `probe.interval` is at least 300s.

What depends on the host is checked by the agent each time it applies its slice, and by `ferryman verify`: placeholders expand, mount paths avoid system directories and ferryman's own paths, no path is mounted twice or inside another, transfer sources don't overlap mounts, server secret files exist with safe modes, and no server takes the agent's own `api.listen` port. See [CLI Reference](CLI-Reference#ferryman-verify).

#### The controller's state

| Path | What |
|------|------|
| `<state>/pools/<pool>.json` | Each pool's rotation state |
| `<state>/probe/` | Scratch space for [key probes](Key-Pools-and-Rotation#probing-exhausted-keys) |
| `<state>/events.jsonl` | Every agent's events and the controller's own, trimmed to `retention_days` at start and daily |
| `<state>/events-seq.json` | The last event stored from each agent's outbox, so a resent batch is stored once |
| `<state>/problems.json` | Open [problems](Notifications#problems-and-recoveries), so a restart doesn't re-send them |
| `<state>/actions.json` | [Actions](Notifications#rules-that-act) waiting out their `delay`, and the counts behind each `limit` |

None of it is secret. Reports, commands and uplink locks live in memory: agents re-report within seconds of a restart. Commands expire if their agent doesn't collect them within 10 minutes.

### Agent config

Default location `/etc/ferryman/agent.yaml` (`-c`, or `$FERRYMAN_CONFIG`).

```yaml
controller:
  url: https://ferryman.example.org   # required
  token_file: /etc/ferryman/token     # required
  agent: null                     # informational; the token identifies the agent
  report_interval: 15             # seconds between status reports
  commands: true                  # take restart/run/tune commands from the web UI
hostname: null            # what {hostname} expands to; default $FERRYMAN_HOSTNAME, else the system's
paths:
  runtime: /run/ferryman          # sockets, rendered rclone.conf (use tmpfs)
  cache: /var/cache/ferryman      # VFS cache, one dir per unit
  state: /var/lib/ferryman        # the controller's last config and leased key, the outbox, tuning profiles
  logs: /var/log/ferryman         # one rclone log per unit
api:
  socket: null                    # default <paths.runtime>/api.sock
  socket_mode: 0660
  listen: null                    # {host, port}: TCP /healthz, /readyz, /metrics
rclone:
  binary: rclone
  log_level: INFO                 # rclone's --log-level
```

Nothing else is accepted. `pools`, `units`, `transfers`, `defaults` and `tuning` fail with `... moved to the controller's config in 0.3 (see ferryman migrate)`; `notify` and `health` are unknown keys. See [Upgrading from 0.2](#upgrading-from-02).

#### `controller`

| Key | Default | |
|-----|---------|-|
| `url` | *(required)* | e.g. `https://ferryman.example.org` |
| `token_file` | *(required)* | File holding this agent's token (0600) |
| `agent` | — | Informational; the token identifies the agent |
| `report_interval` | `15` | Seconds between status reports |
| `commands` | `true` | Accept restart/run/tune commands from the web UI |

#### `paths`

Every file the agent keeps for itself is derived from these:

| Path | What |
|------|------|
| `<runtime>/api.sock` | The control socket (unless `api.socket`) |
| `<runtime>/units/<unit>/rc.sock` | The unit's rclone rc socket |
| `<runtime>/units/<unit>/rclone.conf` | The unit's rendered rclone config (0600) |
| `<cache>/<unit>/` | The unit's VFS cache |
| `<state>/controller/slice.json` | The last config applied, for a start during a controller outage (0600) |
| `<state>/controller/keys/<pool>/` | The key leased from the controller, and which it is (0600, directory 0700) |
| `<state>/controller/outbox.jsonl`, `outbox.meta` | [Events](Notifications#the-outbox) not yet delivered to the controller, and the sequence count (0600) |
| `<state>/tuning/` | [Tuning profiles](Upload-Tuning#profiles-and-precedence) |
| `<logs>/<unit>.log` | rclone's log for the unit |

Keep `paths.state` on persistent storage: it is what lets an agent start without the controller. Unix socket paths are limited to 107 bytes, so keep `paths.runtime` short (`/run/ferryman` is fine; a deep temp directory is not).

Mount paths and transfer sources are not derived from `paths`: each is given in full in a binding or transfer, and may not overlap any of these ([rules](Units#mount-paths)).

#### `api`

`listen` takes `{host: 127.0.0.1, port: 8470}` (those are the defaults when you give an empty mapping). Bind to `0.0.0.0` for Prometheus or Kubernetes probes, and pick another port when the controller runs on the same host. It never serves control endpoints. See [HTTP API Reference](HTTP-API-Reference#agent-probes).

#### Upgrading from 0.2

In 0.3 each host's config moved into the controller's. `ferryman migrate` does the conversion ([Deployment](Deployment#02-to-03)); this is where each 0.2 setting went:

| 0.2 | 0.3 |
|-----|-----|
| unit `backend`, `drive_id`, `pool`, `options` | controller `units.<u>` |
| unit `vfs_cache_mode`, `vfs_read_chunk_size`, `vfs_read_ahead`, `buffer_size`, `warm` | controller `units.<u>`, overridable in a binding |
| unit `mounts`, `serve`, `uid`, `gid`, `cache_max_size`, `mount_args` | a binding, `agents.<a>.units.<u>` |
| `defaults.*` | controller `defaults`; the host fields (`uid`, `gid`, `cache_max_size`, `cache_min_free_space`, `dir_mode`) also `agents.<a>.defaults` |
| `transfers.*` | `agents.<a>.transfers` |
| `pools.*` (local) | controller `pools`: local pools are gone |
| `tuning` | controller `tuning`, overridable field by field in `agents.<a>.tuning` |
| `notify` | controller `notify`: channels and rules ([Notifications](Notifications)) |
| `health` | controller `health`, for every agent |
| `hostname`, `paths`, `api`, `rclone` | `agent.yaml` |
| `coordinator: {url, token_file, ...}` | `agent.yaml` `controller: {url, token_file, ...}` |
| coordinator `agents.<a>.pools` | Gone: an agent may lease the pools of the units bound to it |
| coordinator `probe.drive_id` | Optional: `probe.drive: first` (default) or `rotate` takes the drive from the pool's units |

#### Upgrading from 0.1

0.2 removed `roots` and every path ferryman derived from it. `ferryman migrate` reads 0.1 configs too, resolving those paths the way 0.1 did. For reference:

| 0.1 | 0.2 and later |
|-----|---------------|
| `roots: {local: ..., remote: ...}` | Gone. Each path is written out in full. |
| unit `mountpoint: media/tv` | `mounts: [{path: /pool/remote/media/tv}]` — the old `<roots.remote>/<mountpoint>`, or anywhere else |
| unit `mount: false` | No `mounts` (an `rclone rcd`) |
| transfer without `source` (defaulted to `<roots.local>/<mountpoint>`) | `source:` is required: the old default, written out, e.g. `/pool/local/media/tv` |
| relative transfer `source` (under `roots.local`) | An absolute `source` |
| `/v1/status` unit `mount` string | `mounts` list, plus `serves` ([HTTP API](HTTP-API-Reference#agent-control-api)) |

ferryman no longer creates a mount path's parents, so they must exist: run `ferryman verify` after converting. It checks the [path rules](Units#mount-paths), which `roots` used to make unnecessary.

### Environment variables

| Variable | Used by | |
|----------|---------|-|
| `FERRYMAN_CONFIG` | CLI, agent | Default agent config path (`/etc/ferryman/agent.yaml`) |
| `FERRYMAN_CONTROLLER_CONFIG` | controller | Default controller config path (`/etc/ferryman/controller.yaml`) |
| `FERRYMAN_CONTROLLER_STATE` | the image's entrypoint | The controller's state directory, given to `PUID:PGID` at start, when the config sets another `state:` |
| `FERRYMAN_SOCKET` | CLI | Agent socket to talk to |
| `FERRYMAN_HOSTNAME` | agent | `{hostname}` when `hostname:` is unset |
| `NOTIFY_SOCKET`, `WATCHDOG_USEC` | agent | Set by systemd; not passed on to rclone |
| `JOURNAL_STREAM` | agent | Set by systemd; drops timestamps from log lines |

Any other variable can be read into a mount path or a transfer's paths with `{env:NAME}`. It is expanded on the agent, from the agent's environment.

### See Also

- [Controller](Controller) — the config model, slices and reloads
- [Examples](Examples) — complete configs
- [Deployment](Deployment)
