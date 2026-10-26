A **unit** is one rclone remote served by one rclone process that ferryman supervises. Most units are a Google Drive shared drive mounted with FUSE at one or more paths. A unit can also [serve](Serving) its remote over WebDAV, FTP and the like, or have no mounts at all and only run [transfers](Transfers).

### Units and bindings

A unit is defined once, in the [controller's config](Controller#the-config-model), and run by every agent that **binds** it. The unit says *what* is mounted: the drive, its key pool and how it is read. A binding says *how one agent runs it*: where it is mounted, its servers, as which uid, with what cache. So the same drive can be mounted read-write on a Proxmox host, read-only inside an Emby container and at a node-local path on a Talos node, from one config:

```yaml
units:
  media-tv:                           # WHAT: no paths, no hosts
    drive_id: 0AMN8oIdNrZNRUk9PVA     # shared drive id
    pool: uploads                     # which key pool authenticates it
agents:
  pve-01:
    token_sha256: <sha256 from ferryman token>
    units:
      media-tv:                       # HOW pve-01 runs it
        cache_max_size: 150G          # VFS cache cap on this host
        mounts:
          - path: /pool/google/media/tv   # absolute; the process's own mount
          - path: /srv/emby/tv
            read_only: true               # a kernel read-only bind of the first
  emby-01:
    token_sha256: <sha256 from ferryman token>
    units:
      media-tv:
        mounts: [{path: /media/tv, read_only: true}]
        uid: 1001
        buffer_size: 64M              # this host only: overrides the unit's read policy
```

An agent runs exactly the units bound to it, one rclone process each. A unit nobody binds runs nowhere. Each agent gets its bindings merged with their units as its [slice](Controller#slices), and applies a change to them [in place](Controller#applying-a-new-config): only units whose resolved settings changed restart.

### Defining a unit

Under `units:` in the controller's config:

| Field | Default | Description |
|-------|---------|-------------|
| `backend` | `drive` | rclone backend type. Anything other than `drive` is rendered verbatim from `options` (the tests use `alias`). |
| `pool` | — | Key pool. Required for `drive` units. |
| `drive_id` | — | Shared drive id (rclone's `team_drive`). Omit for a service account's own My Drive. |
| `options` | `{}` | Extra rclone remote options, written into the unit's `rclone.conf` as-is. |
| `warm` | `defaults.warm` (true) | Load the whole directory tree after start — see [Warm-up](#warm-up). |
| `buffer_size` | `defaults.buffer_size` (16M) | `--buffer-size`: in-memory read-ahead per open file. See [Read settings](#read-settings). |
| `vfs_cache_mode` | `defaults.vfs_cache_mode` (full) | `--vfs-cache-mode`: `off`, `minimal`, `writes` or `full`. |
| `vfs_read_chunk_size` | `defaults.vfs_read_chunk_size` (128M) | `--vfs-read-chunk-size`: size of each ranged read from the remote. |
| `vfs_read_ahead` | `defaults.vfs_read_ahead` (0) | `--vfs-read-ahead`: extra on-disk read-ahead; `full` cache mode only. |

Unit names must match `^[A-Za-z0-9][A-Za-z0-9_.-]*$`.

### Bindings

Under `agents.<agent>.units.<unit>`. The unit must exist; an empty binding (`backups: {}`) runs it with no mounts and no servers.

| Field | Default | Description |
|-------|---------|-------------|
| `mounts` | `[]` | The paths the remote is mounted at on this host — see [Mounts](#mounts). None: no FUSE, the process is an `rclone rcd`. |
| `serve` | `[]` | Servers started inside the unit's process — see [Serving](Serving). |
| `uid`, `gid` | the agent's `defaults`, else the controller's | Owner shown for files in every mount and server, and owner of mount directories ferryman creates. |
| `cache_max_size` | the agent's `defaults`, else the controller's (10G) | `--vfs-cache-max-size` for the unit's one VFS cache. |
| `mount_args` | `[]` | Extra arguments appended to the process's own `rclone mount`. They come last, so a flag here overrides one ferryman sets (rclone takes the last value of a repeated flag); prefer the settings above, which are validated and show in status. |
| `warm`, `buffer_size`, `vfs_cache_mode`, `vfs_read_chunk_size`, `vfs_read_ahead` | the unit's | This host only: override the unit's policy. See [Read settings](#read-settings). |

### Where a setting comes from

Two orders, depending on whose the setting is ([Controller → Precedence](Controller#precedence)):

| Settings | First match wins |
|----------|------------------|
| **Policy**: the read settings and `warm` | binding → unit → controller `defaults` → built-in |
| **Host**: `uid`, `gid`, `cache_max_size` | binding → `agents.<a>.defaults` → controller `defaults` → built-in |
| **Host**: `cache_min_free_space`, `dir_mode` | `agents.<a>.defaults` → controller `defaults` → built-in |

An agent's `defaults` never change a unit's policy; only a binding of that unit does. That way a host default can't silently change how one unit reads.

In 0.2 all of these sat on one unit in each host's config. `mountpoint` and `mount` were removed in 0.2, along with the top-level `roots`; [`ferryman migrate`](Deployment#02-to-03) converts 0.2 (and 0.1) configs, splitting each unit into a unit and a binding.

### Mounts

Each entry in a binding's `mounts` is one path the unit's remote appears at on that host:

| Field | Default | Description |
|-------|---------|-------------|
| `path` | *(required)* | Absolute, no `..`. Takes the [placeholders](Placeholders) `{hostname}`, `{unit}` and `{env:NAME}`. |
| `allow_other` | `true` | Users other than root may use the mount (a media server, say). FUSE's `allow_other`. |
| `default_permissions` | `true` | The kernel checks the files' mode bits. FUSE's `default_permissions`. |
| `read_only` | `false` | A kernel bind of the unit's writable mount, remounted read-only. See [Read-only mounts](#read-only-mounts). |

### One process, several paths

Every path of a unit belongs to the same rclone process. They share its connection, its key and its one VFS cache, so a file written through one path shows through the others at once, and a key rotation moves them all.

Each mount has a **kind**, shown in `ferryman status`, `/v1/status` and the `ferryman_unit_mount_up` metric:

| Kind | Which mount | How it's made |
|------|-------------|---------------|
| `rclone` | The first mount that isn't `read_only` (the *primary*) | The process itself: `rclone mount <unit>: <path>` |
| `rc` | Every other writable mount | Added to the running process over rc (`mount/mount`), with FUSE options only |
| `bind` | Every `read_only` mount | `mount --bind` of the primary, then `mount -o remount,bind,ro` |

If every mount is `read_only`, the first one is the process's own mount, started with `--read-only`, and the rest bind to it.

### What can differ per mount

Only `allow_other`, `default_permissions` and `read_only`. Everything else is per unit on the host (the unit plus its binding):

- **VFS settings** — `uid`/`gid`, the umask, the [read settings](#read-settings), `cache_max_size`. An rc mount that asked for different VFS options would get a VFS of its own: a second cache on the same cache directory, and the paths would stop seeing each other's writes. So ferryman passes rc mounts no VFS options at all, and they reuse the process's VFS.
- **`mount_args`** go to the process's own `rclone mount` command line only.

Two paths on one host that need different VFS settings belong in two units. Different hosts are no problem: each binding is its own process.

### Read-only mounts

A `read_only: true` mount is a kernel bind mount of the primary, remounted read-only. It's the same files, connection and cache; the kernel refuses writes to it, root's included. rclone has no per-path read-only that keeps the cache shared: its VFS `read_only` would split the cache, and the FUSE `ro` option is ignored by both of its mount implementations here.

- **Needs root.** Bind mounts do. Without root the unit still runs, and each `read_only` mount reports `failed: read_only mounts are kernel bind mounts, which need root`.
- **Inherits the primary's FUSE options.** A bind shares the FUSE mount it binds, so its `allow_other` and `default_permissions` are the primary's. Setting either to a different value on a `read_only` mount is a load error; leave them out, or set them on the primary.
- **Dies with the process.** A bind points at the old process's mount, so after a crash it stays dead (`Transport endpoint is not connected`). Every start drops the binds and makes them again, and the [health check](Health-and-Supervision#the-health-check) re-binds one that was lost on its own.
- **Comes off first.** A bind holds the process's FUSE connection open, and rclone would not exit under it, so on stop the binds are unmounted before anything else.

### Mount paths

A mount hides whatever is at its path, and paths are not confined to one tree, so the agent checks them as they expand on its host, each time it gets a [slice](Controller#slices) from the controller, and `ferryman verify` runs the same checks. A slice that fails any of them is **rejected**: the agent keeps running the config it has, and the controller raises `agent.config_rejected` with the reasons ([Controller](Controller#applying-a-new-config)). At a first start with no previous config to fall back on, the agent exits with the error instead.

- **Not a system directory.** Nothing on or under `/proc`, `/sys`, `/dev`, `/etc`, `/usr`, `/boot`, `/bin`, `/sbin`, `/lib`, `/lib32`, `/lib64`; and not exactly `/`, `/var`, `/run`, `/home`, `/root`, `/srv`, `/mnt`, `/media`, `/opt`, `/tmp`, `/var/lib`, `/var/cache` or `/var/log` (a directory below those is fine).
- **Not ferryman's own.** Not on, under or above any of the agent's [`paths.*`](In-Depth-Configuration#paths) (`/run/ferryman`, `/var/cache/ferryman`, `/var/lib/ferryman`, `/var/log/ferryman` by default).
- **Mounted once.** No path twice, in one unit or across the host's units, and no mount inside another mount (the unit's own included).
- **Clear of transfer sources.** A [transfer](Transfers)'s `source` on the same host may not be inside a mount (it would move files from Drive to Drive) or contain one (a run would walk into the mount).
- **Placeholders expand.** An unset `{env:NAME}` is an error.

What doesn't depend on the host — absolute paths without `..`, known placeholders, read-only binds matching the primary — the controller checks when it loads its config, so such a mistake never reaches an agent.

```
[FAIL] unit media-tv: mount path /mnt is a system directory: mounting there would hide what is in it
[FAIL] units media-tv and media-movies both mount /pool/google/media
[FAIL] transfer media-tv: source /pool/google/media/tv/incoming is inside unit media-tv's mount /pool/google/media/tv: it would move files from Drive to Drive
```

#### Mount directories

ferryman creates only a mount's **last** directory, never its parents: a typo should fail rather than build a tree at `/`. A missing parent is an error (`/pool/google does not exist (ferryman creates only the mount directory itself)`): for the primary the unit fails to start and backs off; for any other mount that path reports `failed`.

A directory ferryman creates gets the unit's `uid`/`gid` and the host's `dir_mode` (0775; set in the controller's `defaults` or the agent's). Existing directories are left alone. Write the mode as YAML octal (`0775`, `02775`), not `0o775`. This matters under mergerfs: a root-owned 0755 directory on one branch can shadow writable copies on others.

Mounting over a non-empty directory is allowed (`--allow-non-empty`); what was there is hidden until the mount goes away.

### What a unit's process looks like

ferryman renders a one-remote `rclone.conf` per unit (mode 0600, in `<paths.runtime>/units/<unit>/`), authenticated by the pool's current key, and starts:

```
rclone mount media-tv: /pool/google/media/tv \
  --config <runtime>/units/media-tv/rclone.conf --cache-dir <cache>/media-tv \
  --log-level INFO --log-file <logs>/media-tv.log \
  --rc-addr unix://<runtime>/units/media-tv/rc.sock --rc-no-auth --rc \
  --allow-non-empty --buffer-size 16M --dir-cache-time 1000h --poll-interval 15s \
  --umask 002 --vfs-cache-mode full --vfs-read-chunk-size 128M --vfs-read-ahead 0 \
  --vfs-cache-max-age 336h --vfs-cache-max-size 150G \
  --vfs-cache-poll-interval 5m --vfs-cache-min-free-space 100G \
  --allow-other --default-permissions [--read-only] [--uid ... --gid ...] [mount_args...]
```

`--allow-other` and `--default-permissions` follow the primary mount's settings; `--read-only` is there only when every mount is `read_only`. Once the process is ready, ferryman adds the other mounts and starts the [servers](Serving).

These flags are carried over from `remote`, where they were tuned against real library scanners:

- **Small read buffer, no `--vfs-read-ahead`** (the [read settings](#read-settings)' defaults). Scanners open every video just to probe its header; a large read-ahead downloads that window into the cache on every open. At 256M+256M that churned ~600G through a 64G cache in under three days.
- **`--dir-cache-time 1000h`.** The directory cache is in memory and `--poll-interval 15s` keeps it correct, so expiry would only make directories cold again after a warm-up.
- **`--vfs-cache-max-size` is per unit**, so it doesn't bound total disk use; `--vfs-cache-min-free-space` (`defaults.cache_min_free_space`, 100G) guards the shared cache disk.

For `drive` units the remote also gets `scope = drive`, a `chunk_size` (the active [tuning profile](Upload-Tuning)'s, else `128M`: Drive charges a round trip per chunk, and at the 8M default a stream idled half the time; `options.chunk_size` overrides both — give it a suffix, a bare number is KiB to rclone) and `stop_on_upload_limit = true` (the daily cap becomes a fatal error ferryman can see, instead of hours of silent retries).

### Read settings

How a unit reads is four settings: built-in defaults, overridable in the controller's `defaults` for every unit, per unit, and per binding for one host. They apply to all of a unit's mounts and servers on that host, which share one VFS:

```yaml
defaults:
  buffer_size: 16M            # these four are the built-ins
  vfs_cache_mode: full
  vfs_read_chunk_size: 128M
  vfs_read_ahead: "0"
units:
  media-music:                # many small random reads
    drive_id: 0ADDDDDDDDDDDDDDDDD
    pool: uploads
    buffer_size: "0"          # no in-memory read-ahead
    vfs_read_chunk_size: 4M   # small ranged reads instead of 128M ones
agents:
  pve-01:
    token_sha256: <sha256 from ferryman token>
    units:
      media-music:
        mounts:
          - path: /pool/google/media/music
        vfs_cache_mode: writes  # this host only: don't cache reads
```

The built-ins suit media libraries that are streamed and scanned. They don't suit a unit whose readers make many small random reads (music tags, photo thumbnails, archives read piecemeal): there the 16M buffer and `full` cache mode fetched about seven times the bytes actually read. For such a unit, start with `buffer_size: "0"` and a smaller `vfs_read_chunk_size`, and measure. `vfs_cache_mode: writes` stops reads landing in the cache altogether, at the cost of cached re-reads.

- **`vfs_cache_mode: off`** streams reads straight from Drive with nothing on disk. Writes then have to be sequential, whole-file ones: apps that seek while writing or save in place get errors, and a failed upload (the daily cap included) fails the write instead of retrying. A bare `off` is YAML for `false`; ferryman reads it as `off`.
- **Sizes need a suffix** (`4M`, `1G`); only `0` may go without. rclone reads a bare number as KiB, so `16777216` would mean 16G — it's rejected at load.
- `vfs_read_ahead` above `0` is rejected unless the unit's cache mode is `full`, the only mode that uses it. Read settings on a binding with neither mounts nor servers are rejected too. The controller checks both on each unit and binding combined, when it loads its config.
- `ferryman status` lists every unit whose read settings differ from the built-ins, with where each value comes from (`binding`, `unit`, `defaults` or `built-in`); `/v1/status` carries all four under `read` for every unit with mounts or servers.

### Units without mounts

```yaml
units:
  backups:
    drive_id: 0ACZjQ8dkr0XEUk9PVA
    pool: uploads
agents:
  pve-01:
    token_sha256: <sha256 from ferryman token>
    units:
      backups: {}             # no mounts: an rclone rcd
```

The process is `rclone rcd` with the same config, cache and rc socket, so [transfers](Transfers) and [rotation](Key-Pools-and-Rotation) work identically. Use it for backup targets nothing needs to browse, or for a drive that is only [served](Serving) over the network, with no FUSE at all.

### Warm-up

rclone's directory cache lives in memory, so after every (re)start the first walk of the tree — a library scan — pays one Drive round trip per directory. With `warm: true`, once a unit with mounts or servers is ready, ferryman runs a recursive `vfs/refresh` job that fetches the whole drive in bulk pages, follows it to the end, and retries once on failure. Per-directory errors in its output count as a failure. The cache is the unit's, so one warm-up serves every mount and server.

`ferryman status` shows each unit's last warm-up (`running`, `done` or `failed`, with duration). A second failure raises a `warm.failed` [notification](Notifications).

### Lifecycle states

| State | Meaning |
|-------|---------|
| `starting` | Process launched; waiting for the primary mount to appear and rc to answer (up to 120s), then adding the other mounts and starting the servers |
| `ready` | Mounted and answering rc. Transfers may run. A mount or server that failed doesn't hold this back: it shows `failed` in status and the health check retries it. |
| `backoff` | The process died or failed to start; waiting 5s, doubling to 300s, before the next attempt |
| `stopping` | Stopping servers, unmounting, terminating |
| `stopped` | Not running |

Details in [Health and Supervision](Health-and-Supervision).

### See Also

- [Serving](Serving) — WebDAV, FTP, S3 and more from the unit's process
- [Transfers](Transfers) — what runs inside a unit's process
- [Key Pools and Rotation](Key-Pools-and-Rotation) — how a unit's key changes without a remount
- [Controller](Controller) — where units and bindings live, and how a change reaches each host
- [In-Depth Configuration](In-Depth-Configuration) — `defaults` and `paths`
