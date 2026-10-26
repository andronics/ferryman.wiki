Prometheus metrics, served by the agent's optional TCP listener (and its unix socket) and by the controller. Rendered at scrape time from live state — there's no client library and nothing to enable beyond the listener.

### Enabling on the agent

```yaml
# agent.yaml
controller: {url: https://ferryman.example.org, token_file: /etc/ferryman/token}
api:
  listen: {host: 0.0.0.0, port: 9470}
```

The listener serves only `/healthz`, `/readyz` and `/metrics` — control stays on the unix socket. `listen` defaults to port 8470 if you give only a host; set the port explicitly when the controller runs on the same machine. `api` is in the agent's own `agent.yaml`, not the controller's config.

```yaml
# prometheus.yml
scrape_configs:
  - job_name: ferryman
    static_configs:
      - targets: ["pve-01:9470", "pve-02:9470"]
  - job_name: ferryman-controller
    static_configs:
      - targets: ["127.0.0.1:8470"]
```

A scrape asks each ready unit's rclone for its stats (5s timeout each, in parallel). It never calls the controller.

### Agent metrics

**Units** — label `unit`:

| Metric | Type | Description |
|--------|------|-------------|
| `ferryman_unit_ready` | gauge | 1 if the process is ready |
| `ferryman_unit_state` | gauge | 1 for the current state; label `state` (`stopped`, `starting`, `ready`, `backoff`, `stopping`) |
| `ferryman_unit_state_since_timestamp_seconds` | gauge | When the unit entered its state |
| `ferryman_unit_restarts_total` | counter | Restarts of the process |
| `ferryman_unit_mount_up` | gauge | 1 per mount path while the unit is ready and the path is mounted; labels `path` and `kind` (`rclone`, `rc` or `bind`, see [Units](Units#one-process-several-paths)) |
| `ferryman_unit_serve_up` | gauge | 1 per [server](Serving) while the unit is ready and the server runs; labels `type` and `addr` |
| `ferryman_unit_warm_success` | gauge | 1 if the last warm-up worked (absent until one finished) |
| `ferryman_unit_warm_duration_seconds` | gauge | How long it took |
| `ferryman_rclone_speed_bytes` | gauge | Current transfer rate of the process, bytes/s |
| `ferryman_rclone_transferring` | gauge | Files in flight |
| `ferryman_rclone_bytes` | gauge | Bytes moved since start or stats reset — **not** monotonic, transfers reset their group |
| `ferryman_rclone_errors` | gauge | Errors since start or stats reset |

**Transfers** — label `transfer`:

| Metric | Type | Description |
|--------|------|-------------|
| `ferryman_transfer_running` | gauge | 1 while it runs |
| `ferryman_transfer_last_success` | gauge | 1 if the last real (non-dry) run succeeded |
| `ferryman_transfer_last_run_timestamp_seconds` | gauge | When the last run finished |
| `ferryman_transfer_last_success_timestamp_seconds` | gauge | When a run last succeeded **since the agent started** |
| `ferryman_transfer_next_run_timestamp_seconds` | gauge | Next scheduled run |
| `ferryman_transfer_runs_total` | counter | Runs, label `result` = `ok` / `skipped` / `failed` |
| `ferryman_transfer_bytes_total` | counter | Bytes moved by successful runs |
| `ferryman_transfer_files_total` | counter | Files moved by successful runs |

**Pools** — label `pool`. Every pool is the controller's, so an agent exports only what it knows locally; the full pool metrics come from the [controller](#controller-metrics):

| Metric | Type | Description |
|--------|------|-------------|
| `ferryman_pool_epoch` | gauge | Rotations so far, as of the agent's current lease |
| `ferryman_pool_current_key` | gauge | 1, label `key` = the key this agent's units use |
| `ferryman_controller_reachable` | gauge | 1 if the controller answered this pool's last lease or watch |

An agent whose units use no pool (an `alias` unit, say) has none of these, `ferryman_controller_reachable` included; on such an agent, a growing `ferryman_events_undelivered` is the sign the controller is unreachable.

**Events:**

| Metric | Type | Description |
|--------|------|-------------|
| `ferryman_events_undelivered` | gauge | Events in the [outbox](Notifications#the-outbox), not yet acknowledged by the controller. Grows while the controller is unreachable. |

**Upload tuning** — labels `backend` and `profile` = `latest` (the last [tune](Upload-Tuning)) or `active` (the one in effect):

| Metric | Type | Description |
|--------|------|-------------|
| `ferryman_tune_running` | gauge | 1 while a tune runs (label `backend` only) |
| `ferryman_tune_rate_bytes` | gauge | Rate the profile's chosen setting reached, bytes/s |
| `ferryman_tune_chunk_size_bytes` | gauge | The profile's chunk size |
| `ferryman_tune_transfers` | gauge | The profile's transfer count |
| `ferryman_tune_noisy` | gauge | 1 if its repeated probes disagreed by more than 20% |
| `ferryman_tune_limit` | gauge | 1, label `limit` = what capped the rate (`nic`, `path`, `api`, ...) |
| `ferryman_tune_timestamp_seconds` | gauge | When the profile was measured |

Plus `ferryman_info{version, hostname} 1`.

### Controller metrics

| Metric | Labels | Description |
|--------|--------|-------------|
| `ferryman_controller_info` | `version` | Always 1 |
| `ferryman_pool_keys` | `pool` | Keys in the pool |
| `ferryman_pool_keys_available` | `pool` | Keys usable now: not exhausted in the quota window and with a good key file |
| `ferryman_pool_keys_bad` | `pool` | Keys whose file is missing or invalid |
| `ferryman_pool_epoch` | `pool` | Rotations so far |
| `ferryman_pool_rotated_timestamp_seconds` | `pool` | Last rotation |
| `ferryman_pool_current_key` | `pool`, `key` | 1 for the key in use |
| `ferryman_pool_frees_timestamp_seconds` | `pool` | When the first key of an all-exhausted pool frees |
| `ferryman_pool_key_probe_timestamp_seconds` | `pool`, `key`, `result` | When a key was last [probed](Key-Pools-and-Rotation#probing-exhausted-keys), by result (`ok`, `capped`, `error`) |
| `ferryman_agent_last_report_timestamp_seconds` | `agent` | Absent until the agent reported |
| `ferryman_agent_units`, `ferryman_agent_units_ready` | `agent` | From the agent's last report |

The controller's `/metrics` is unauthenticated; scrape it on its private address and don't route it through Traefik.

### Renamed and removed in 0.3

| 0.2 | 0.3 |
|-----|-----|
| `ferryman_coordinator_info` | `ferryman_controller_info` |
| `ferryman_coordinator_reachable` | `ferryman_controller_reachable` |
| `ferryman_transfer_blocked` | Gone, with transfer claims: overlapping syncs are refused when the controller loads its config |
| `ferryman_claims` | Gone, likewise |
| `ferryman_pool_keys`, `_keys_available`, `_keys_bad`, `_rotated_timestamp_seconds`, `_frees_timestamp_seconds` on agents | On the controller only: agents have no local pools |
| — | `ferryman_events_undelivered` (agent) |

### Alert rules

```yaml
groups:
  - name: ferryman
    rules:
      - alert: FerrymanUnitDown
        expr: ferryman_unit_ready == 0
        for: 10m
      - alert: FerrymanUnitFlapping
        expr: increase(ferryman_unit_restarts_total[1h]) > 3
      - alert: FerrymanMountDown
        expr: ferryman_unit_mount_up == 0 and on(unit) ferryman_unit_ready == 1
        for: 10m
      - alert: FerrymanServerDown
        expr: ferryman_unit_serve_up == 0 and on(unit) ferryman_unit_ready == 1
        for: 10m
      - alert: FerrymanTransferFailing
        expr: ferryman_transfer_last_success == 0
      - alert: FerrymanBackupStale
        # The timestamp is absent after an agent restart until the next
        # success; max_over_time carries the last value across that gap.
        expr: |
          time() - max_over_time(
            ferryman_transfer_last_success_timestamp_seconds{transfer="pve-dump"}[3d]
          ) > 26*3600
      - alert: FerrymanPoolExhausted
        expr: ferryman_pool_keys_available == 0
      - alert: FerrymanAgentSilent
        expr: time() - ferryman_agent_last_report_timestamp_seconds > 120
      - alert: FerrymanControllerUnreachable
        expr: ferryman_controller_reachable == 0
        for: 5m
      - alert: FerrymanEventsUndelivered
        expr: ferryman_events_undelivered > 1000
        for: 15m
      # Nothing notifies while the controller is down: watch it from here.
      - alert: FerrymanControllerDown
        expr: up{job="ferryman-controller"} == 0
        for: 5m
```

### Cardinality

Labels are unit, transfer, pool and key names, mount paths and server addresses from your config, plus a fixed set of states, kinds and results — bounded by the config. Nothing is labelled by a file name inside a mount.

### See Also

- [Notifications](Notifications) — alerts without Prometheus, from the controller
- [HTTP API Reference](HTTP-API-Reference#agent-probes) — `/healthz` and `/readyz`
