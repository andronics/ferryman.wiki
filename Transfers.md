A **transfer** copies files from a local directory into a unit's remote. It runs as an rc job *inside the unit's own rclone process* — not as a second rclone — so a key rotation moves the mount and the running upload together, and the result comes back over the rc socket.

### Defining a transfer

A transfer reads a directory on one host, so it belongs to that host's agent: `agents.<agent>.transfers` in the controller's config. Its `unit` must be bound on the same agent.

```yaml
units:
  media-tv: {drive_id: 0AMN8oIdNrZNRUk9PVA, pool: uploads}
  backups: {drive_id: 0ACZjQ8dkr0XEUk9PVA, pool: uploads}
agents:
  pve-01:
    token_sha256: <sha256 from ferryman token>
    units:
      media-tv:
        mounts: [{path: /pool/google/media/tv}]
      backups: {}
    transfers:
      media-tv:                   # staging: whatever lands locally goes up
        unit: media-tv
        mode: move
        source: /pool/staging/tv
        schedule: "0 */4 * * *"
        min_age: 5m
      pve-dump:                   # a backup: mirror a directory to Drive
        unit: backups
        mode: sync
        source: /var/lib/vz/dump
        dest: proxmox/{hostname}/dump
        exclude: ["*.tmp", "*.dat"]
        max_delete: 20
        schedule: "30 3 * * *"
```

| Field | Default | Description |
|-------|---------|-------------|
| `unit` | *(required)* | The unit whose process runs it; bound on the same agent |
| `mode` | `move` | `move`, `copy` or `sync` — see below |
| `source` | *(required)* | Absolute local directory, no `..`. Takes [fixed placeholders](Placeholders). Not inside a mount, and not containing one — see [below](#the-source). |
| `dest` | `""` (the remote's root) | Path inside the unit's remote. Takes [fixed and time placeholders](Placeholders). |
| `schedule` | — | 5-field cron expression in the host's local timezone. Omit to run on demand only. |
| `transfers` | the active [tuning profile](Upload-Tuning#profiles-and-precedence)'s, else `8` | Parallel file transfers |
| `checkers` | the active tuning profile's transfer count, else `8` | Parallel checkers |
| `exclude` | `[]` | rclone filter patterns of source files to leave alone |
| `min_age` | — | Skip files modified more recently than this (`15m`, `2h`) — ones still being written |
| `allow_empty` | `false` | `sync` only: allow a sync from an empty source |
| `max_delete` | — | `sync` only: abort the job after this many deletions |

### Modes

| Mode | rclone | Source | Destination |
|------|--------|--------|-------------|
| `move` | `sync/move` with `deleteEmptySrcDirs` | Each file deleted once uploaded; emptied directories removed | Files added or replaced |
| `copy` | `sync/copy` | Untouched | Files added or replaced; nothing deleted |
| `sync` | `sync/sync` | Untouched | Made a mirror: **files not in the source are deleted** |

`move` is the staging flow inherited from `remote`: anything dropped into the `source` goes up on the next run. `copy` and `sync` are for backups.

### The source

`source` is required and absolute since 0.2; there is no default staging directory any more. The controller refuses a transfer without one when it loads its config (`agents.pve-01.transfers.media-tv.source: Field required`).

The agent checks it against every one of its units' [mount paths](Units#mount-paths), as they expand on the host, each time it gets a [slice](Controller#slices) (rejecting one that fails), and so does `ferryman verify`:

- **Not inside a mount.** A source under a mount path would move files from Drive to Drive.
- **Not containing a mount.** A run would walk into the mount and upload what's already on Drive.

A source that doesn't exist yet is fine: the run reports nothing to do.

### Sync safety rails

A `sync` deletes whatever is at the destination but not in the source, so:

- **An empty source is refused.** A sync from an empty directory would wipe the destination — a backup job that ran before its dumps landed, or a missing NFS mount that left an empty directory behind. The run fails with `... is empty; a sync from it would delete everything at the destination (set allow_empty to mean it)`.
- **`max_delete`** aborts the job after that many deletions. rclone has already deleted those files by the time it stops; it limits damage, it doesn't prevent it.
- **Date-based destinations are rejected** for `sync` at config load — see [Placeholders](Placeholders#sync-and-time-placeholders).
- **Overlapping syncs are refused at load.** A sync whose destination contains, or is inside, another transfer's destination on the same drive — on any agent, or the same one — would delete that transfer's uploads. The controller sees every transfer, so it refuses such a config outright; it never reaches an agent. See [Controller](Controller#overlapping-syncs).

### What happens on a run

1. **Missing source** → `ok`, "nothing to do". Most units never have anything staged; that's not a failure.
2. **Empty source** with `mode: sync` and no `allow_empty` → fails.
3. **Unit must be `ready`**, otherwise the run fails with `unit X is not ready (backoff)`.
4. The stats group `transfer-<name>` is reset, so the summary covers this run only.
5. The job is submitted with `Transfers`/`Checkers`/`BufferSize 16M`/`DryRun`, plus `MaxDelete` and filters if set. The destination is expanded **once per run**.
6. **On `User rate limit exceeded.`** with a rotating pool: the pool advances (once, however many transfers hit it — see [Key Pools and Rotation](Key-Pools-and-Rotation)), every unit on it switches key, and the job is resubmitted to the same destination. After every key in the pool has hit the cap, the run fails.
7. The result — files, bytes, errors, dest — is kept as the transfer's `last` and logged.

Only one run of a transfer at a time: a scheduled run that would overlap a running one is skipped; an on-demand run returns `transfer X is already running`.

### When the config changes

A new [slice](Controller#applying-a-new-config) never kills a run. A transfer that was changed or removed finishes its current run first; then its runner is replaced (picking up the new settings and schedule) or dropped. A new transfer is scheduled at once. The unit a running transfer uses is left alone too: a restart would abort the upload, so a unit whose settings changed restarts only once the run ends. Until then the agent reports the config as `pending`, with what it waits for (`restart unit backups after transfer pve-dump`).

### Running on demand

```bash
ferryman run pve-dump              # wait for the result
ferryman run pve-dump --dry-run    # rclone DryRun: report what would change
ferryman run pve-dump --no-wait    # start it and return
```

`ferryman sync <transfer>` still works as an alias (it's what `remote` called it). Runs belong to the agent, not the CLI: Ctrl-C on the client doesn't abort the job, and stopping the agent stops the job inside rclone cleanly.

### Results and status

```
TRANSFER                 MODE  STATE            NEXT  LAST RUN
media-tv                 move  idle         in 2h14m  1h45m ago: 12 file(s), 41.3G, 0 error(s)
pve-dump                 sync  idle        in 21h05m  6h29m ago: FAILED /var/lib/vz/dump is empty; ...
```

`ferryman --json status` includes each transfer's resolved `source` and `dest`, `next_run`, `last` result and `last_ok_at`. Failures and recoveries raise [notifications](Notifications); counters and last-success timestamps are in [Metrics](Metrics).

### See Also

- [Placeholders](Placeholders) — `{hostname}`, `{weekday}` and friends in `source`/`dest`
- [Key Pools and Rotation](Key-Pools-and-Rotation) — what a cap hit mid-transfer does
- [Controller](Controller#overlapping-syncs) — overlapping syncs between hosts
- [Examples](Examples) — complete backup configs
