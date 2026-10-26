ferryman has three HTTP surfaces:

| Surface | Where | Auth | Purpose |
|---------|-------|------|---------|
| [Agent control API](#agent-control-api) | Unix socket `<paths.runtime>/api.sock` | Filesystem permissions | Everything the CLI does |
| [Agent probes](#agent-probes) | Optional TCP `api.listen` | None | `/healthz`, `/readyz`, `/metrics` only — no control |
| [Controller API](#controller-api) | TCP `listen` (behind Traefik) | Bearer token per agent; the UI trusts the auth proxy | Slices, events, leases, rotation, reports, commands, UI |

All bodies are JSON. Errors are `{"error": "..."}` with a non-200 status.

The agent's own API stays at `/v1`. The controller's moved to `/v2` in 0.3: agents and controller upgrade together.

### Agent control API

Reach it with any HTTP client that speaks unix sockets:

```bash
curl --unix-socket /run/ferryman/api.sock http://ferryman/v1/status
```

| Method | Path | Body / query | Returns |
|--------|------|--------------|---------|
| GET | `/healthz` | | `{"ok": true}` |
| GET | `/readyz` | | See [probes](#agent-probes) |
| GET | `/metrics` | | Prometheus text, see [Metrics](Metrics) |
| GET | `/v1/status` | | `{hostname, units: [...], transfers: [...], tuning: {...}}` |
| GET | `/v1/stats` | `?pattern=` | Per ready unit: `{unit, speed, bytes, files, errors, last_error}` |
| GET | `/v1/jobs` | `?pattern=` | Running rc jobs: `{unit, jobid, group, duration}` |
| GET | `/v1/events` | `?limit=50` | This agent's recent [events](Notifications#events), oldest first |
| GET | `/v1/pools` | | Each pool's description as the controller has it, or `{pool, error}` |
| POST | `/v1/units/{name}/restart` | | The unit's status after restarting |
| POST | `/v1/transfers/{name}/run` | `{"dry_run": false, "wait": true}` | The run's result, or `{"started": true}` with `wait: false` |
| POST | `/v1/pools/{name}/rotate` | | `{pool, current}` |
| GET | `/v1/tune` | | `{running, progress, profile, active, last, next_run, drifting, units, transfers}` — see [Upload Tuning](Upload-Tuning) |
| POST | `/v1/tune` | `{"unit": null, "dry_run": false, "apply": null, "wait": true}` | `{ok, profile, applied}`, the plan with `dry_run`, or `{"started": true}` |
| POST | `/v1/tune/apply` | | `{applied: [{unit, chunk_size, live, was}]}` |
| POST | `/v1/throttle` | `{"pattern": "media-*", "rate": "10M"}` | `[{unit, rate}]` |
| POST | `/v1/health` | | `{unit: verdict}` |

**Status codes:** 404 for an unknown unit/transfer/pool, 409 for a transfer already running, a pool error (e.g. every key exhausted), or a tune that can't run now (one running, a transfer using the link, no ready drive unit, the uplink locked).

**A unit in `/v1/status`:**
```json
{"unit": "media-tv", "state": "ready", "since": 1792886850.4, "pid": 103426,
 "key": "sa-02@proj.iam.gserviceaccount.com", "pool": "uploads",
 "mounts": [
   {"path": "/pool/google/media/tv", "primary": true, "kind": "rclone", "read_only": false, "state": "mounted"},
   {"path": "/pool/google/pve-01/tv", "primary": false, "kind": "rc", "read_only": false, "state": "mounted"},
   {"path": "/srv/emby/tv", "primary": false, "kind": "bind", "read_only": true, "state": "failed: read_only mounts are kernel bind mounts, which need root"}],
 "serves": [{"type": "webdav", "addr": "127.0.0.1:8081", "state": "running"}],
 "restarts": 1, "last_error": null,
 "warm": {"state": "done", "started": 1792886851.0, "finished": 1792886915.2, "error": null},
 "read": {"buffer_size": {"value": "64M", "source": "binding"},
          "vfs_cache_mode": {"value": "full", "source": "built-in"},
          "vfs_read_chunk_size": {"value": "4M", "source": "unit"},
          "vfs_read_ahead": {"value": "0", "source": "built-in"}}}
```

- `mounts` lists every mount path in config order, placeholders expanded. `kind` is `rclone` (the process's own mount, `primary: true`), `rc` (joined over rc) or `bind` (a `read_only` kernel bind); see [Units](Units#one-process-several-paths). `state` is `mounted`, `down` (not mounted: the unit isn't ready) or `failed: <why>`.
- `serves` lists every [server](Serving): `state` is `running`, `down` or `failed: <why>`.
- `read` is `null` for a unit with neither mounts nor servers. Each setting's `source` is where its value came from: `binding` (this host's binding of the unit), `unit`, `defaults` or `built-in` ([Precedence](Controller#precedence)).

**A transfer in `/v1/status`:**
```json
{"transfer": "pve-dump", "unit": "backups", "mode": "sync",
 "source": "/var/lib/vz/dump", "dest": "proxmox/pve-01/sun",
 "schedule": "30 3 * * *", "running": false, "jobid": null, "started": null,
 "next_run": 1792900200.0, "last_ok_at": 1792813800.9,
 "last": {"ok": true, "dest": "proxmox/pve-01/sat", "files": 4, "bytes": 41234567,
          "errors": 0, "started": 1792813800.1, "finished": 1792813800.9, "dry_run": false}}
```

A run is owned by the agent, not the request: a client that disconnects doesn't abort it.

### Agent probes

Enabled by `api.listen` in the agent's own file ([In-Depth Configuration](In-Depth-Configuration#api)). Serves exactly three paths:

| Path | Returns |
|------|---------|
| `/healthz` | 200 `{"ok": true}` while the process is alive |
| `/readyz` | 200 `{"ready": true, "waiting": {}}` once every unit is ready; 503 with `{"waiting": {"media-tv": "backoff"}}` otherwise |
| `/metrics` | Prometheus text exposition |

Anything else is 404 — there is deliberately no control over TCP. An agent still waiting for its first config (no controller, nothing cached) serves nothing yet, so the probes don't answer at all.

### Controller API

Every `/v2/` route needs `Authorization: Bearer <token>` (see [Controller](Controller#agents-and-tokens)). The token names the agent; an agent only ever sees its own slice, commands and the pools of the units bound to it.

| Method | Path | Body / query | Returns |
|--------|------|--------------|---------|
| GET | `/healthz` | | `{"ok": true}` (no auth) |
| GET | `/metrics` | | Prometheus text (no auth — don't route it publicly) |
| GET | `/v2/config` | `?version=V` | This agent's [slice](Controller#slices) at once if its version isn't `V` (or no `version` is given); otherwise waits until it changes, or `watch_timeout` (30s) and answers `{"version": "V"}` |
| POST | `/v2/events` | `{"outbox": "<id>", "events": [{seq, kind, subject, message, severity, resolves, at}, ...]}` | `{"acked": N}`: the highest sequence number stored. See [the outbox](Notifications#the-outbox). |
| PUT | `/v2/report` | The agent's status, see below | `{"ok": true}` |
| GET | `/v2/commands` | | This agent's pending commands, waiting up to `watch_timeout` for one |
| POST | `/v2/commands/{id}` | `{"ok": bool, ...}` | Records a command's result |
| POST | `/v2/tune-lock/{uplink}` | `{"ttl": seconds}` | `{granted, holder, until}` — one tuning agent per [uplink](Controller#uplink-locks) |
| DELETE | `/v2/tune-lock/{uplink}` | | Releases this agent's lock |
| GET | `/v2/pools` | | Descriptions of the pools this agent may use |
| GET | `/v2/pools/{pool}` | | One pool's description |
| GET | `/v2/pools/{pool}/lease` | | `{pool, key, epoch, size, credentials}` |
| POST | `/v2/pools/{pool}/exhausted` | `{"expected": "<key>"}` | A cap hit on `expected`: marks it exhausted and returns a lease on the key to move to (no-op if already past it). Without `expected`, a rotation by hand: nothing is marked |
| GET | `/v2/pools/{pool}/watch` | `?epoch=N` | A lease, as soon as the epoch differs from `N` or after `watch_timeout` |
| any | `/v1/...` | | 410 `{"error": "this controller speaks /v2 (ferryman 0.3): upgrade the agent"}` |

The 0.2 claim routes (`/v1/claims`) are gone: the controller checks overlapping syncs when it loads its config ([Overlapping syncs](Controller#overlapping-syncs)).

**A report** (`PUT /v2/report`, every `controller.report_interval`):

```json
{"version": "0.3.0",
 "status": {"hostname": "pve-01", "units": [...], "transfers": [...], "tuning": {...}},
 "stats": [{"unit": "media-tv", "speed": 0, "bytes": 0, "files": 0, "errors": 0, "last_error": null}],
 "pools": [],
 "config": {"version": "9f2c1a0b3d4e5f60", "state": "pending", "error": null,
            "pending": ["restart unit media-tv after transfer tv-staging"]},
 "outbox": 0}
```

`config.state` is `applied`, `pending` (applied except what waits for a running transfer, listed in `pending`), `rejected` (the slice `offered` failed on this host, `error` says why, `version` stays in force) or `cached` (running the cached slice; the controller hasn't confirmed it yet). See [Applying a new config](Controller#applying-a-new-config). `outbox` counts events not yet delivered. Reports no longer carry events: those go through `/v2/events`.

**Status codes:** 401 missing/unknown token, 403 pool not allowed for this agent, 404 unknown pool/command, or an agent no longer in the config, 409 every key exhausted (with `frees_at`, a Unix timestamp) or a rotation by hand with no other usable key, 410 a `/v1/` route, 500 a pool error such as every key file being bad.

**UI routes** (only with `ui.enabled`; need the auth proxy's user header; POSTs also need `X-Ferryman-UI: 1`):

| Method | Path | Body | Does |
|--------|------|------|------|
| GET | `/` | | Redirects to `/ui/` |
| GET | `/ui/` | | The page |
| GET | `/ui/api/state` | | `{user, page, now, agents, pools, config_error, events, alerts, commands, tune_locks}`, see below |
| POST | `/ui/api/agents/{agent}/units/{name}/restart` | | Queues a restart command |
| POST | `/ui/api/agents/{agent}/transfers/{name}/run` | `{"dry_run": false}` | Queues a run command |
| POST | `/ui/api/agents/{agent}/tune` | `{"apply": null}` | Queues a tune command |
| POST | `/ui/api/pools/{pool}/rotate` | | Rotates a pool to its next usable key now; the current key keeps its quota |

In `/ui/api/state`:

- `agents`: each configured agent with the pools it may lease and, once it has reported, `at` and its last `report` (above, including `config`).
- `events`: the controller's [event store](Notifications#events), newest first by when each happened, at most 200. An event an agent sent has `agent`, `seq` and `received`; the controller's own have `agent: null`.
- `alerts`: `{problems, rules, channels}`: open [problems](Notifications#problems-and-recoveries), each rule's last firing, each channel's last delivery or error.
- `config_error`: why the controller's config file isn't in force, after a failed reload; else `null`.

Commands go only to units and transfers the agent has reported. See [Web UI](Web-UI).

### See Also

- [CLI Reference](CLI-Reference) — the same operations from the shell
- [Controller](Controller) — slices, reloads and outages
- [Security](Security) — who can reach which surface
