Prometheus metrics, served by the agent's optional TCP listener (and its unix socket) and by the coordinator. Rendered at scrape time from live state — there's no client library and nothing to enable beyond the listener.

### Enabling on the agent

```yaml
api:
  listen: {host: 0.0.0.0, port: 9470}
```

The listener serves only `/healthz`, `/readyz` and `/metrics` — control stays on the unix socket. `listen` defaults to port 8470 if you give only a host; set the port explicitly when the coordinator runs on the same machine.

```yaml
# prometheus.yml
scrape_configs:
  - job_name: ferryman
    static_configs:
      - targets: ["pve-01:9470", "pve-02:9470"]
  - job_name: ferryman-coordinator
    static_configs:
      - targets: ["127.0.0.1:8470"]
```

A scrape asks each ready unit's rclone for its stats (5s timeout each, in parallel). It never calls the coordinator.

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
| `ferryman_transfer_blocked` | gauge | 1 if the coordinator refused its claim |
| `ferryman_transfer_last_success` | gauge | 1 if the last real (non-dry) run succeeded |
| `ferryman_transfer_last_run_timestamp_seconds` | gauge | When the last run finished |
| `ferryman_transfer_last_success_timestamp_seconds` | gauge | When a run last succeeded **since the agent started** |
| `ferryman_transfer_next_run_timestamp_seconds` | gauge | Next scheduled run |
| `ferryman_transfer_runs_total` | counter | Runs, label `result` = `ok` / `skipped` / `failed` |
| `ferryman_transfer_bytes_total` | counter | Bytes moved by successful runs |
| `ferryman_transfer_files_total` | counter | Files moved by successful runs |

**Pools** — label `pool`:

| Metric | Type | Description |
|--------|------|-------------|
| `ferryman_pool_keys` | gauge | Keys in the pool (local pools) |
| `ferryman_pool_keys_available` | gauge | Keys usable now: not exhausted in the quota window and with a good key file (local pools) |
| `ferryman_pool_keys_bad` | gauge | Keys whose file is missing or invalid (local pools) |
| `ferryman_pool_epoch` | gauge | Rotations so far |
| `ferryman_pool_rotated_timestamp_seconds` | gauge | Last rotation (local pools) |
| `ferryman_pool_current_key` | gauge | 1, label `key` = the key in use |
| `ferryman_pool_frees_timestamp_seconds` | gauge | When the first key of an all-exhausted pool frees |
| `ferryman_pool_key_probe_timestamp_seconds` | gauge | When a key was last [probed](Key-Pools-and-Rotation#probing-exhausted-keys), labelled `key` and `result` (`ok`, `capped`, `error`) (coordinator) |
| `ferryman_coordinator_reachable` | gauge | Coordinator pools: 1 if the coordinator answered the last request |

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

### Coordinator metrics

| Metric | Labels | Description |
|--------|--------|-------------|
| `ferryman_coordinator_info` | `version` | Always 1 |
| `ferryman_pool_*` | `pool` | As above, for every shared pool |
| `ferryman_agent_last_report_timestamp_seconds` | `agent` | Absent until the agent reported |
| `ferryman_agent_units`, `ferryman_agent_units_ready` | `agent` | From the agent's last report |
| `ferryman_claims` | `agent` | Granted transfer claims |

The coordinator's `/metrics` is unauthenticated; scrape it on its private address and don't route it through Traefik.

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
      - alert: FerrymanCoordinatorUnreachable
        expr: ferryman_coordinator_reachable == 0
        for: 5m
```

### Cardinality

Labels are unit, transfer, pool and key names, mount paths and server addresses from your config, plus a fixed set of states, kinds and results — bounded by the config. Nothing is labelled by a file name inside a mount.

### See Also

- [Notifications](Notifications) — alerts without Prometheus
- [HTTP API Reference](HTTP-API-Reference#agent-probes) — `/healthz` and `/readyz`
