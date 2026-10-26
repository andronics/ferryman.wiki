This page maps the codebase: which module does what, and how a config, a run, a rotation, an event and a command cross process boundaries. For the user-facing model, start at [Introduction](Introduction) and [Controller](Controller).

### Module Map

All under `src/ferryman/`:

| Module | Responsibility |
|--------|----------------|
| `cli.py` | Typer entry point. `agent` and `controller` start daemons; `verify` checks this host against the controller's config for it; `token` and `migrate` run offline; every other command is a blocking HTTP client of the agent's unix socket. A hidden `coordinator` command says it was renamed |
| `config.py` | Pydantic models (frozen, `extra=forbid`). The controller's side: `ControllerConfig`, `UnitSpec` (what a unit is), `Binding` (how one agent runs it), `HostDefaults`, `AgentSpec`, the notification models (`Notifications`, `Channel`, `Rule`, `RuleMatch`, `RuleWhen`), `Probe`; load-time validation including the sync-overlap check; `slice()`, which renders one agent's part with its `version`. The agent's side: `AgentBootstrap` (its own file), `effective_config()` (bootstrap + slice → the flat `Config` and `Unit` the agent runs), `read_settings`, `unit_spec` (what a unit restart depends on), and `Layout` — every path ferryman derives, plus `check_paths`, the host-side checks of mount paths, transfer sources and secret files |
| `placeholders.py` | Parsing, validation and expansion of `{hostname}`, `{env:NAME}`, `{now:...}` etc.; the fixed prefix of a destination that the overlap check compares |
| `bootstrap.py` | Starting an agent: fetch its slice (`GET /v2/config`), check it on the host (`build`), cache it in `<state>/controller/slice.json`, or start from that cache when the controller can't be reached |
| `agent.py` | The `Agent`: builds pools, unit supervisors and transfer runners; runs the health loop, schedules, and with the controller the config, report, command and event loops; `on_slice`/`apply_config`/`reconcile` put a new slice in force in place; applies rotations to units; read-only views (`status`, `stats`, `jobs`) |
| `unit.py` | `UnitSupervisor`: renders `rclone.conf` and argv, starts/stops/restarts one rclone process with backoff, readiness, joining extra mounts (rc `mount/mount` or a read-only bind) and starting servers (`serve/start`), healing both in place, warm-up, cleanup |
| `transfer.py` | `TransferRunner`: one transfer's run (source, sync rails, rc job, cap-hit retry), its schedule, its counters. It keeps its own copy of the transfer's config, so a new slice never changes a run under way |
| `rc.py` | Async client for rclone's rc API over a unix socket (`call`, job wait/stop, stats, bwlimit, `backend set`) |
| `mountutil.py` | `/proc/self/mountinfo` parsing, bounded `stat` probes in a subprocess, unmount/detach, read-only bind and unbind, stale-endpoint clearing, creating a mount's last directory (owned, never its parents) |
| `pool.py` | The `Pool` protocol, `LocalPool` (JSON state file, advance-if-current, wrap-around order, quota window, probe bookkeeping), quota-message detection |
| `controller_pool.py` | Agent side of the controller: `ControllerClient` (bearer auth, error mapping) and `ControllerPool` (leases written to 0600 files under `<state>/controller/keys/<pool>/` and kept across restarts, watch long poll, reachability events) |
| `controller.py` | The controller: auth, slices and their long poll, reload on file change or SIGHUP, leases, shared rotation with epoch conditions, probes, reports, the command queue, tune locks, its own events (`agent.silent`, `config.invalid`, ...), UI routes |
| `events.py` | `Outbox` (an agent's events not yet acknowledged, numbered and fsynced to `outbox.jsonl`) and `EventStore` (the controller's log of every agent's events and its own, deduplicated by agent and sequence) |
| `alerts.py` | The controller's notifications: rules (`match`, `when`, `per`), problems and recoveries, batching per channel, backlog summaries, and the SMTP, sendmail and webhook channels |
| `notify.py` | `Event` and the agent's `Notifier`: a short in-memory history (`ferryman events`) and a sink, the outbox. It sends nothing |
| `migrate.py` | `ferryman migrate`: 0.2 (and 0.1) agent and coordinator configs to a controller config, `agent.yaml`s and new tokens |
| `probe.py` | A key probe: a small `rclone rcat` upload with the key, and its verdict |
| `tuning.py` | `Tuner`: upload probes, profiles, applying them live, drift, the uplink lock |
| `api.py` | The agent's Starlette app on the unix socket, the probes-only TCP app, and uvicorn wiring with signal handling left to the agent |
| `metrics.py` | Prometheus text exposition for agent and controller, rendered from live state at scrape time |
| `sdnotify.py` | Minimal `sd_notify`: `READY`, `STOPPING`, `WATCHDOG` |
| `patterns.py` | Unit selection for CLI commands: globs, comma lists |
| `ui.html` | The controller's single-page UI, plain HTML/JS, shipped as package data |

### Process Model

- **Agent:** one asyncio event loop runs everything — one supervisor task per unit, one schedule task per scheduled transfer, the health loop, the watchdog, and the controller tasks: a config long poll, a pool watch per pool, the report loop, the command long poll and the event sender. Blocking filesystem probes (`stat`, `fusermount`) always run as subprocesses with timeouts: a hung `os.stat` on the loop would freeze every unit.
- **rclone:** one child per unit (`rclone mount` at the unit's primary path, or `rclone rcd` without mounts), in its own session, without systemd's notify environment, listening on its own rc socket with `--rc-no-auth`. The unit's other mounts join it over rc (`mount/mount`) or as kernel read-only binds of the primary, and its servers run inside it (`serve/start`): one connection and one VFS cache per unit. Losing the primary restarts the process; the others are re-made in place by the health check.
- **Controller:** one uvicorn process; state in memory plus JSON files (pool state, events, open problems) written atomically. Background tasks check the config file every 10s, probe exhausted keys, watch for silent agents and recovered pools, and send notifications. Long polls (config, pool watches, commands) wait on `asyncio.Condition`s.

### Starting an agent

1. `ferryman agent` loads `agent.yaml` (`AgentBootstrap`) and asks the controller for its slice (`GET /v2/config`, 10s timeout).
2. `bootstrap.build` turns bootstrap + slice into the flat `Config` (`effective_config`, which runs every model check) and runs `Layout.check_paths` on the host. A slice that passes is cached (`slice.json`, 0600) and used.
3. If the controller can't be reached, the cached slice is used (state `cached`); its leased keys are already on disk. With no cache, it retries with backoff (5s to 60s) before anything else starts. If the controller's slice fails the host checks, the cached one is used and the state is `rejected`.
4. `Agent.run` starts the API, the units and the loops, and sends `READY=1`.

### Applying a new slice

1. The config loop's long poll (`GET /v2/config?version=<v>`) answers as soon as the controller has a different version for this agent, or after `watch_timeout` with just `{"version": v}`.
2. `Agent.on_slice` builds and checks it as at startup. A failure records `rejected` with the error and the offered version, and the running config stays; the next report carries it, and the controller raises `agent.config_rejected`.
3. `apply_config` saves the slice to the cache and calls `reconcile`, which compares each unit's `unit_spec` (the resolved unit, read settings, uid/gid/cache, `cache_min_free_space`, `dir_mode`, `stat_timeout`, rclone settings) in the old and new config: new units start, changed ones are stopped and their replacement started, removed ones stop, unchanged ones are only handed the new config object. A unit with a running transfer, and a transfer that is running, are left for later and listed as `pending`.
4. New pools are watched; pools no unit uses any more stop being watched and their leased key is deleted. The tuning schedule is replaced if it changed.
5. When a run ends, `TransferRunner` calls `Agent.on_transfer_done`, which calls `reconcile` again while anything is pending; the state becomes `applied`.

### A transfer run

1. A schedule tick, `POST /v1/transfers/{name}/run`, or a controller command calls `TransferRunner.run`, which holds the runner's lock (one run at a time).
2. `_run` checks the source, the sync rails and unit readiness, resets the `transfer-<name>` stats group, and expands the dest once.
3. It submits `sync/move|copy|sync` to the unit's rc socket with `_async`, `_group`, `_config` and `_filter`, then polls `job/status`.
4. On a quota error it calls `Agent.rotate(pool, expected=key)` → `pool.exhausted()` → `Agent.apply()`, which runs `backend set` on every ready unit in the pool, then resubmits.
5. The result is stored as `last`, counted for metrics, and turned into an event.

Cancellation (agent shutdown) stops the rc job before re-raising, so nothing keeps running inside rclone unobserved.

### A rotation across hosts

1. Agent A's transfer hits the cap and POSTs `/v2/pools/p/exhausted {"expected": key}`.
2. The controller's `LocalPool.advance` moves on unless someone already did, bumps the epoch, and notifies the pool's condition.
3. Every agent's `ControllerPool.watch` long poll returns the new lease; the agent writes the key file and calls `Agent.apply`.
4. Agent A gets the same lease in the `exhausted` response and applies it directly.

### An event

1. Something on an agent calls `Notifier.emit(Event(...))`: it goes into the in-memory history and is appended, with the next sequence number, to `outbox.jsonl` and fsynced before anything else happens.
2. The event loop posts the oldest unacknowledged events (up to 500) to `POST /v2/events` with the outbox's id. On failure it retries from the same event, with backoff up to 60s.
3. The controller's `EventStore.ingest` stores each event it hasn't seen (by agent, outbox id and sequence) in `events.jsonl` and passes it to `Alerts.on_event`; it answers with the last sequence stored, and the agent drops everything up to it.
4. `Alerts` matches the rules, counts `when` windows by the time each event happened, opens or closes problems (`problems.json`), and queues what to send per channel. What arrived late is held to the end of the batch, so a problem that opened and closed inside it becomes one summary line.
5. `Alerts.run` sends each channel's queue as one message, `batch` seconds after the first item.

The controller's own events (`EventStore.emit`) take steps 3–5 directly.

### A UI command

1. `POST /ui/api/agents/a/units/u/restart` → `Controller.queue` appends a pending command and notifies agent `a`'s condition.
2. Agent `a`'s `_command_loop` long poll on `GET /v2/commands` returns it (marked `sent`).
3. `Agent.execute` restarts the unit (deduplicated through `UnitSupervisor.restart_soon`) and POSTs the result to `/v2/commands/{id}`.
4. The next report carries the unit's new state to the UI.

### Where state lives

| State | Where | Survives restart |
|-------|-------|------------------|
| The last applied slice | agent `<state>/controller/slice.json` | yes |
| Leased keys | agent `<state>/controller/keys/<pool>/<key>.json` and `lease` | yes; deleted when no unit uses the pool |
| Undelivered events | agent `<state>/controller/outbox.jsonl`, `outbox.meta` (id, last sequence) | yes |
| Tuning profiles | agent `<state>/tuning/` | yes |
| Pool rotation and probe results | controller `state/pools/<pool>.json` | yes |
| Probe scratch files | controller `state/probe/` | — |
| Events | controller `state/events.jsonl`, `events-seq.json` (last sequence per agent) | yes, `events.retention_days` |
| Open problems | controller `state/problems.json` | yes |
| Unit/transfer status, recent events, counters | agent memory | no |
| Reports, commands, tune locks, rule and channel status | controller memory | no |

### See Also

- [Testing Guide](Testing-Guide) — how each of these paths is tested
- [Contributing](Contributing)
