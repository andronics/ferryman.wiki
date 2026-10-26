A **unit** is one rclone remote served by one rclone process that ferryman supervises. Most units are FUSE mounts of a Google Drive shared drive; a unit with `mount: false` is a transfer-only process with no mount at all.

### Defining a unit

```yaml
units:
  media-tv:
    drive_id: 0AMN8oIdNrZNRUk9PVA   # shared drive id
    mountpoint: media/tv            # relative to roots.remote (and roots.local)
    pool: uploads                   # which key pool authenticates it
    cache_max_size: 150G            # per-mount VFS cache cap
```

| Field | Default | Description |
|-------|---------|-------------|
| `mountpoint` | *(required)* | Path relative to `roots.remote` where it mounts, and relative to `roots.local` where its staged files live. No `..`, not absolute. Unique among mount units. |
| `backend` | `drive` | rclone backend type. Anything other than `drive` is rendered verbatim from `options` (the tests use `alias`). |
| `pool` | — | Key pool. Required for `drive` units. |
| `drive_id` | — | Shared drive id (rclone's `team_drive`). Omit for a service account's own My Drive. |
| `options` | `{}` | Extra rclone remote options, written into the unit's `rclone.conf` as-is. |
| `mount` | `true` | `false`: run `rclone rcd` instead of `rclone mount` — transfers and rotation only, no FUSE. |
| `uid`, `gid` | `defaults.uid/gid` | Owner shown for files in the mount, and owner of mount directories ferryman creates. |
| `cache_max_size` | `defaults.cache_max_size` (10G) | `--vfs-cache-max-size` for this mount. |
| `warm` | `defaults.warm` (true) | Load the whole directory tree after start — see [Warm-up](#warm-up). |
| `buffer_size` | `defaults.buffer_size` (16M) | `--buffer-size`: in-memory read-ahead per open file. See [Read settings](#read-settings). |
| `vfs_cache_mode` | `defaults.vfs_cache_mode` (full) | `--vfs-cache-mode`: `off`, `minimal`, `writes` or `full`. |
| `vfs_read_chunk_size` | `defaults.vfs_read_chunk_size` (128M) | `--vfs-read-chunk-size`: size of each ranged read from the remote. |
| `vfs_read_ahead` | `defaults.vfs_read_ahead` (0) | `--vfs-read-ahead`: extra on-disk read-ahead; `full` cache mode only. |
| `mount_args` | `[]` | Extra arguments appended to `rclone mount`. They come last, so a flag here overrides one ferryman sets (rclone takes the last value of a repeated flag); prefer the settings above, which are validated and show in status. |

Unit names must match `^[A-Za-z0-9][A-Za-z0-9_.-]*$`.

### What a unit's process looks like

ferryman renders a one-remote `rclone.conf` per unit (mode 0600, in `<paths.runtime>/units/<unit>/`), authenticated by the pool's current key, and starts:

```
rclone mount media-tv: /pool/remote/media/tv \
  --config <runtime>/units/media-tv/rclone.conf --cache-dir <cache>/media-tv \
  --log-level INFO --log-file <logs>/media-tv.log \
  --rc --rc-addr unix://<runtime>/units/media-tv/rc.sock --rc-no-auth \
  --allow-non-empty --allow-other --default-permissions --umask 002 \
  --buffer-size 16M --dir-cache-time 1000h --poll-interval 15s \
  --vfs-cache-mode full --vfs-read-chunk-size 128M --vfs-read-ahead 0 \
  --vfs-cache-max-age 336h --vfs-cache-max-size 150G \
  --vfs-cache-poll-interval 5m --vfs-cache-min-free-space 100G \
  [--uid ... --gid ...] [mount_args...]
```

These flags are carried over from `remote`, where they were tuned against real library scanners:

- **Small read buffer, no `--vfs-read-ahead`** (the [read settings](#read-settings)' defaults). Scanners open every video just to probe its header; a large read-ahead downloads that window into the cache on every open. At 256M+256M that churned ~600G through a 64G cache in under three days.
- **`--dir-cache-time 1000h`.** The directory cache is in memory and `--poll-interval 15s` keeps it correct, so expiry would only make directories cold again after a warm-up.
- **`--vfs-cache-max-size` is per mount**, so it doesn't bound total disk use; `--vfs-cache-min-free-space` (`defaults.cache_min_free_space`, 100G) guards the shared cache disk.

For `drive` units the remote also gets `scope = drive`, a `chunk_size` (the active [tuning profile](Upload-Tuning)'s, else `128M`: Drive charges a round trip per chunk, and at the 8M default a stream idled half the time; `options.chunk_size` overrides both — give it a suffix, a bare number is KiB to rclone) and `stop_on_upload_limit = true` (the daily cap becomes a fatal error ferryman can see, instead of hours of silent retries).

### Read settings

How a mount reads is four settings, set in `defaults` for every mount and overridable per unit:

```yaml
defaults:
  buffer_size: 16M            # these four are the built-ins
  vfs_cache_mode: full
  vfs_read_chunk_size: 128M
  vfs_read_ahead: "0"
units:
  media-music:                # many small random reads
    drive_id: 0AD...
    mountpoint: media/music
    pool: uploads
    buffer_size: "0"          # no in-memory read-ahead
    vfs_read_chunk_size: 4M   # small ranged reads instead of 128M ones
```

The built-ins suit media libraries that are streamed and scanned. They don't suit a unit whose readers make many small random reads (music tags, photo thumbnails, archives read piecemeal): there the 16M buffer and `full` cache mode fetched about seven times the bytes actually read. For such a unit, start with `buffer_size: "0"` and a smaller `vfs_read_chunk_size`, and measure. `vfs_cache_mode: writes` stops reads landing in the cache altogether, at the cost of cached re-reads.

- **`vfs_cache_mode: off`** streams reads straight from Drive with nothing on disk. Writes then have to be sequential, whole-file ones: apps that seek while writing or save in place get errors, and a failed upload (the daily cap included) fails the write instead of retrying. A bare `off` is YAML for `false`; ferryman reads it as `off`.
- **Sizes need a suffix** (`4M`, `1G`); only `0` may go without. rclone reads a bare number as KiB, so `16777216` would mean 16G — it's rejected at load.
- `vfs_read_ahead` above `0` is rejected unless the unit's cache mode is `full`, the only mode that uses it, and read settings on a `mount: false` unit are rejected too.
- `ferryman status` lists every unit whose read settings differ from the built-ins, with where each value comes from (`unit` or `defaults`); `/v1/status` carries all four for every mount under `read`.

### Transfer-only units

```yaml
units:
  backups:
    drive_id: 0ACZjQ...
    mountpoint: backups     # still required: names the default transfer source
    pool: uploads
    mount: false
```

The process is `rclone rcd` with the same config, cache and rc socket, so [transfers](Transfers) and [rotation](Key-Pools-and-Rotation) work identically. Use it for backup targets nothing needs to browse.

### Warm-up

rclone's directory cache lives in memory, so after every (re)start the first walk of the tree — a library scan — pays one Drive round trip per directory. With `warm: true`, once the mount is ready ferryman runs a recursive `vfs/refresh` job that fetches the whole drive in bulk pages, follows it to the end, and retries once on failure. Per-directory errors in its output count as a failure.

`ferryman status` shows each unit's last warm-up (`running`, `done` or `failed`, with duration). A second failure raises a `warm.failed` [notification](Notifications).

### Mount directories

Directories ferryman creates under `roots.remote` — a mountpoint and any missing parents — get the unit's `uid`/`gid` and `defaults.dir_mode` (0775). Existing directories are left alone. Write the mode as YAML octal (`0775`, `02775`), not `0o775`. This matters under mergerfs: a root-owned 0755 parent on one branch can shadow writable copies on others.

### Lifecycle states

| State | Meaning |
|-------|---------|
| `starting` | Process launched; waiting for the mount to appear and rc to answer (up to 120s) |
| `ready` | Mounted and answering rc. Transfers may run. |
| `backoff` | The process died or failed to start; waiting 5s, doubling to 300s, before the next attempt |
| `stopping` | Unmounting / terminating |
| `stopped` | Not running |

Details in [Health and Supervision](Health-and-Supervision).

### See Also

- [Transfers](Transfers) — what runs inside a unit's process
- [Key Pools and Rotation](Key-Pools-and-Rotation) — how a unit's key changes without a remount
- [In-Depth Configuration](In-Depth-Configuration) — `defaults`, `paths`, `roots`
