This page maps the codebase: which module does what, and how a run, a rotation and a command cross process boundaries. For the user-facing model, start at [Introduction](Introduction).

### Module Map

All under `src/ferryman/`:

| Module | Responsibility |
|--------|----------------|
| `cli.py` | Typer entry point. `agent` and `coordinator` start daemons; `verify` and `token` run offline; every other command is a blocking HTTP client of the agent's unix socket |
| `config.py` | Pydantic models for both configs (frozen, `extra=forbid`), cross-reference validation (including server auth and port overlaps, and naming the replacement for keys removed in 0.2), and `Layout` — every path ferryman derives, plus `check_paths`, the host-side checks of mount paths, transfer sources and secret files |
| `placeholders.py` | Parsing, validation and expansion of `{hostname}`, `{env:NAME}`, `{now:...}` etc.; the fixed claim prefix |
| `agent.py` | The `Agent`: builds pools, unit supervisors and transfer runners; runs the health loop, schedules, claims loop, coordinator reports and command loop; applies rotations to units; read-only views (`status`, `stats`, `jobs`) |
| `unit.py` | `UnitSupervisor`: renders `rclone.conf` and argv, starts/stops/restarts one rclone process with backoff, readiness, joining extra mounts (rc `mount/mount` or a read-only bind) and starting servers (`serve/start`), healing both in place, warm-up, cleanup |
| `transfer.py` | `TransferRunner`: one transfer's run (claim, source, sync rails, rc job, cap-hit retry), its schedule, its counters |
| `rc.py` | Async client for rclone's rc API over a unix socket (`call`, job wait/stop, stats, bwlimit, `backend set`) |
| `mountutil.py` | `/proc/self/mountinfo` parsing, bounded `stat` probes in a subprocess, unmount/detach, read-only bind and unbind, stale-endpoint clearing, creating a mount's last directory (owned, never its parents) |
| `pool.py` | The `Pool` protocol, `LocalPool` (JSON state file, advance-if-current, wrap-around order, quota window), quota-message detection |
| `coordinator_pool.py` | Agent side of the coordinator: `CoordinatorClient` (bearer auth, error mapping) and `CoordinatorPool` (leases to 0600 files, watch long poll, reachability events) |
| `coordinator.py` | The coordinator: auth, leases, shared rotation with epoch conditions, claims, reports, command queue, UI routes |
| `api.py` | The agent's Starlette app on the unix socket, the probes-only TCP app, and uvicorn wiring with signal handling left to the agent |
| `notify.py` | `Event`, the in-memory history, dedupe/batching, mail (sendmail) and webhook sinks |
| `metrics.py` | Prometheus text exposition for agent and coordinator, rendered from live state at scrape time |
| `sdnotify.py` | Minimal `sd_notify`: `READY`, `STOPPING`, `WATCHDOG` |
| `patterns.py` | Unit selection for CLI commands: globs, comma lists |
| `ui.html` | The coordinator's single-page UI, plain HTML/JS, shipped as package data |

### Process Model

- **Agent:** one asyncio event loop runs everything — one supervisor task per unit, one schedule task per scheduled transfer, the health loop, the watchdog, and with a coordinator the watch/claims/report/command tasks. Blocking filesystem probes (`stat`, `fusermount`) always run as subprocesses with timeouts: a hung `os.stat` on the loop would freeze every unit.
- **rclone:** one child per unit (`rclone mount` at the unit's primary path, or `rclone rcd` without mounts), in its own session, without systemd's notify environment, listening on its own rc socket with `--rc-no-auth`. The unit's other mounts join it over rc (`mount/mount`) or as kernel read-only binds of the primary, and its servers run inside it (`serve/start`): one connection and one VFS cache per unit. Losing the primary restarts the process; the others are re-made in place by the health check.
- **Coordinator:** one uvicorn process; state in memory plus JSON files (pool state, claims) written atomically. Long polls wait on `asyncio.Condition`s.

### A transfer run

1. A schedule tick, `POST /v1/transfers/{name}/run`, or a coordinator command calls `TransferRunner.run`, which holds the runner's lock (one run at a time).
2. `_run` checks claims, source, the sync rails and unit readiness, resets the `transfer-<name>` stats group, and expands the dest once.
3. It submits `sync/move|copy|sync` to the unit's rc socket with `_async`, `_group`, `_config` and `_filter`, then polls `job/status`.
4. On a quota error it calls `Agent.rotate(pool, expected=key)` → `pool.exhausted()` → `Agent.apply()`, which runs `backend set` on every ready unit in the pool, then resubmits.
5. The result is stored as `last`, counted for metrics, and turned into an event.

Cancellation (agent shutdown) stops the rc job before re-raising, so nothing keeps running inside rclone unobserved.

### A rotation across hosts

1. Agent A's transfer hits the cap and POSTs `/v1/pools/p/exhausted {"expected": key}`.
2. The coordinator's `LocalPool.advance` moves on unless someone already did, bumps the epoch, and notifies the pool's condition.
3. Every agent's `CoordinatorPool.watch` long poll returns the new lease; the agent writes the key file and calls `Agent.apply`.
4. Agent A gets the same lease in the `exhausted` response and applies it directly.

### A UI command

1. `POST /ui/api/agents/a/units/u/restart` → `Coordinator.queue` appends a pending command and notifies agent `a`'s condition.
2. Agent `a`'s `_command_loop` long poll on `GET /v1/commands` returns it (marked `sent`).
3. `Agent.execute` restarts the unit (deduplicated through `UnitSupervisor.restart_soon`) and POSTs the result to `/v1/commands/{id}`.
4. The next report carries the unit's new state to the UI.

### Where state lives

| State | Where | Survives restart |
|-------|-------|------------------|
| Pool rotation (local) | `<state>/pools/<pool>.json` | yes |
| Pool rotation (shared) | coordinator `state/pools/<pool>.json` | yes |
| Granted claims | agent `<state>/claims.json`, coordinator `state/claims.json` | yes |
| Leased keys | agent `<runtime>/keys/<pool>/` | deleted on stop |
| Unit/transfer status, events, counters | agent memory | no |
| Reports, commands | coordinator memory | no |

### See Also

- [Testing Guide](Testing-Guide) — how each of these paths is tested
- [Contributing](Contributing)
