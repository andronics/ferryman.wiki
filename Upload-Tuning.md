How fast a host can push to Drive depends on that host: its uplink, its distance to Google, its CPU, the time of day. `ferryman tune` measures it instead of trusting fixed numbers, and picks the upload **chunk size** and the number of parallel **transfers** from what it saw.

### Why chunk size and transfers

Drive takes an upload in resumable chunks, each its own HTTPS request, and a stream waits for every chunk's acknowledgement before sending the next. With small chunks a stream spends much of its time waiting: on the workstation `remote` ran on, 8M chunks left each stream idle about half the time, pinned at ~20 MiB/s while the uplink had room for twice the total. Bigger chunks amortise that wait; more streams fill the link once one stream can't.

Both cost memory — every stream buffers a whole chunk — and a bigger chunk means a bigger retry when one fails. So the goal is the *cheapest* setting that reaches the link's rate, not the biggest.

### How a tune works

```
$ ferryman tune
  CHUNK XFERS        RATE  PER STREAM               RUNS   CPU     RSS
   8.0M     1     24.4M/s     24.4M/s        24.4M/24.4M  0.06  119.2M
  16.0M     1     33.1M/s     33.1M/s        30.0M/33.1M  0.08  151.4M
  32.0M     1     36.2M/s     36.2M/s        36.2M/34.7M  0.08  183.4M
  16.0M     2     62.2M/s     31.1M/s        60.9M/62.2M  0.14  185.8M
  16.0M     4     93.0M/s     23.2M/s        84.0M/93.0M  0.21  254.9M
  16.0M     8    105.8M/s     13.2M/s             105.8M  0.25  349.2M  <- chosen

chosen: 16.0M chunks x 8 transfers, 105.8M/s (needs 128.0M of buffers)
limit:  budget: the byte budget ran out before the rate stopped growing
chunks: one stream ran 1.35x faster at the chosen chunk size than at the smallest
ran:    2026-10-26 00:21:06 via bak on sa-10@proj.iam.gserviceaccount.com, rclone v1.75.1, 5.5G uploaded
```

1. **A throwaway `rclone rcd`** starts on the current key of a ready drive unit (the first, or `--unit`). Probes never run in a unit's own process, so live mounts and transfers neither skew the numbers nor run with probe settings.
2. **Step A — chunk size.** One stream, chunk sizes from `tuning.chunk_sizes` in order, until a step adds less than 10%. Above, 32M added 9% over 16M, so 16M is the knee.
3. **Step B — transfers.** That chunk size, transfer counts from `tuning.transfers`, until the total adds less than 10% (the link is full), the next step would exceed `max_memory`, or Google answers with rate limits.
4. **The cheapest setting within 5% of the best rate** is chosen: least memory, then fewest transfers.

Each probe uploads random data (from a 1G file, hardlinked once per stream under `<paths.cache>/.tune/`) into `.ferryman-tune/<hostname>/` on the unit's drive, discards the first `warmup` seconds, measures for `window` seconds or until `probe_bytes`, and is stopped. Every setting runs `repeats` times and keeps its best run: identical back-to-back probes have differed by ~25%. Afterwards the scratch folder goes to the drive's trash.

### What limited the rate

| `limit` | Meaning |
|---------|---------|
| `nic` | Host TX reached ≥85% of the NIC's link speed: the network card is the ceiling |
| `path` | More streams stopped helping below the NIC's speed: the uplink beyond this host, or Google |
| `api` | Google rate-limited as streams were added |
| `cpu` | The probe process used ≥90% of the cores |
| `memory` | More streams would exceed `max_memory` |
| `budget` | The byte budget ran out while the rate was still growing — raise `budget` for a full answer |
| `transfers` | The rate still grew at the largest transfer count tried — add a bigger step |

`chunks` reports what bigger chunks bought one stream: well above 1x means the link is latency-bound and chunk size matters; near 1x means it doesn't.

A tune whose repeated probes disagree by more than 20% is marked **noisy**: the link was changing under it. `apply: auto` never applies a noisy profile.

### Cost

**Probe bytes count against the key's daily upload cap** like any upload. A tune uploads at most `budget` (32G by default, ~4% of a 750G key), usually far less; `ferryman tune --dry-run` prints the worst case before anything is sent. A cap hit during a tune aborts it. A tune also refuses to start while a transfer on a drive unit is running, since it would measure a shared link.

### Profiles and precedence

The result is stored in `<paths.state>/tuning/drive.json` (the **latest** profile). Applying it copies it to `drive.active.json` (the **active** profile); only the active one changes anything, so a tune that is only suggested never leaves status describing settings the units aren't running.

| Setting | Comes from, first match wins |
|---------|------------------------------|
| A drive unit's chunk size | The unit's `options.chunk_size` → the active profile → `128M` |
| A transfer's `Transfers` | The transfer's `transfers` → the active profile (drive units) → `8` |
| A transfer's `Checkers` | The transfer's `checkers` → the active profile's transfer count → `8` |

Applying switches every ready drive unit without its own `chunk_size` **live**, with `backend set` (the same mechanism as key rotation: no remount, caches kept), and renders it into the unit's conf so restarts keep it. Transfers pick up the new count on their next run.

| | How |
|-|-----|
| Apply automatically | `tuning.apply: auto` (skips noisy profiles) |
| Apply this run's result | `ferryman tune --apply` |
| Record only | `ferryman tune --suggest`, or the default `apply: suggest` |
| Apply the latest stored profile | `ferryman tune --use-latest` |
| See what's in effect and why | `ferryman tune --show` |
| Go back to defaults | Stop the agent, delete `tuning/drive.active.json`, start it |

### Drift

After every successful transfer run on a drive unit, its rate (bytes over rclone's `transferTime`) is compared with the active profile (or the latest, if none is active). Runs under 1G, or whose files average under 4 chunks, are ignored: small files are bound by API round trips, not bandwidth. When `drift_runs` (3) qualifying runs in a row land under `drift` (60%) of the profile's rate, a `tune.drift` warning goes out; a normal run resolves it. With `apply: auto` the agent also queues a re-tune, which waits until no transfer is using the link.

### Scheduled re-tunes and shared uplinks

`tuning.schedule` re-tunes on a cron expression (skipped, with a log line, while the link is busy).

Hosts behind the same uplink would measure each other's probes. Give them the same `uplink` and only one tunes at a time: each takes a lock on the uplink from the [controller](Controller#uplink-locks) first, held until it finishes (or the tune's worst case plus five minutes, two hours at most).

### Configuration

Tuning is set in the [controller's config](In-Depth-Configuration#tuning) for every agent, and overridden per agent, field by field, for what differs between hosts (an uplink, the memory to spare):

```yaml
tuning:
  budget: 32G               # most a whole tune may upload
  probe_bytes: 2G           # most one probe run may upload
  max_memory: 2G            # transfers x chunk size never exceeds this
  warmup: 3                 # seconds discarded at each probe's start
  window: 15                # seconds measured after that
  repeats: 2                # runs per setting; the best counts
  chunk_sizes: [8M, 16M, 32M, 64M, 128M, 256M]
  transfers: [1, 2, 4, 8, 12, 16]   # must start at 1
  apply: suggest            # or auto
  schedule: null            # e.g. "0 4 * * 0"
  uplink: null              # e.g. home
  drift: 0.6
  drift_runs: 3
agents:
  pve-01:
    token_sha256: <sha256 from ferryman token>
    tuning:                 # over the controller's, field by field
      uplink: home
      max_memory: 4G
```

A change reaches the agent with its next [slice](Controller#applying-a-new-config) and applies without a restart: a new `schedule` replaces the old one at once, and the other fields count from the next tune. Profiles stay on each agent (below), since they measure that host.

### Gotchas

- **Size units.** rclone reads a bare number as **KiB**: `chunk_size: 8388608` is 8G, not 8M, and a probe at that size grew to 29G of RAM before the kernel killed it. ferryman always writes sizes as `<bytes>B`, and aborts a tune whose probe process passes `2 x max_memory + 512M`. Write your own `options.chunk_size` with a suffix (`64M`).
- **`backend set` takes plain bytes** (`67108864`); it rejects `64M`. ferryman handles this.
- **The scratch folder goes to the trash.** A purge with `use_trash = false` fails with a 404 for service accounts on shared drives. Nothing big is left there: stopped probe uploads never complete, and a completed file's space is reclaimed when the trash empties (30 days).
- **Only Drive** is tuned: chunk size is a Drive backend option. Other units keep their settings.
- **Reads aren't tuned.** The mount's read-ahead settings are there to stop library scanners churning the cache (see [Units](Units)), not for throughput.

### See Also

- [Transfers](Transfers) — where `transfers` and `checkers` apply
- [Units](Units) — the rendered remote and its chunk size
- [Controller](Controller#uplink-locks) — uplink locks, and the web UI's Tune button
- [Metrics](Metrics) — `ferryman_tune_*`
