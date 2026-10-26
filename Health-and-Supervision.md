The agent supervises every unit's rclone process: it starts it, decides when it's ready, notices when it dies or wedges, cleans up after it and starts it again.

### Starting a unit

1. Clear a stale FUSE endpoint at each mount path, if one is left from a crashed run (mounted but not answering a bounded `stat`): detach it with `fusermount3 -uz` (or `fusermount -uz`, or `umount -l`).
2. Create the primary mount's directory if it's missing — the last directory only, owned by the unit's uid/gid; its parent must exist ([Units](Units#mount-directories)).
3. Lease the pool's current key from the controller (or use the cached lease if it's unreachable) and write the unit's `rclone.conf` (0600).
4. Remove a leftover rc socket, then launch rclone (`rclone mount` at the primary path, or `rclone rcd` for a unit without mounts) in its own session, with output appended to `<paths.logs>/<unit>.log`. The child does not inherit `NOTIFY_SOCKET`: `rclone mount` sends `READY=1` itself, which would tell systemd ferryman was ready early.
5. Wait until the primary mount appears in `/proc/self/mountinfo` **and** rc answers `rc/noop`. Give up after 120s.
6. Join the other mounts, creating each directory the same way: writable ones over rc (`mount/mount`), `read_only` ones as kernel binds of the primary, dropping any bind left from the last process first. One that fails is marked `failed` and raises `mount.lost`; it doesn't stop the unit.
7. Start the [servers](Serving) (`serve/start`). A unit without mounts first gets its read settings as the process's VFS defaults. A server that fails is marked `failed` and raises `serve.lost`.
8. Mark the unit `ready` and start the [warm-up](Units#warm-up) in the background.

### When a process dies

Any exit the agent didn't ask for — a crash, `SIGKILL`, a startup failure — is a failure:

- The unit goes to `backoff`, its rc socket is removed, and whatever is left at its mount paths is detached: rc mounts and the primary lazily, binds with `umount`. All of them belonged to the dead process.
- It is restarted after **5s, doubling to a maximum of 300s**. A process that stayed up for 10 minutes resets the backoff.
- `restarts` counts each restart; `last_error` keeps the reason.
- A `unit.failed` [notification](Notifications) goes out; `unit.recovered` follows once it's ready again.

### The health check

Every `health.interval` seconds (120 by default) — or on demand with `ferryman health` — each ready unit is checked. `health` is set in the [controller's config](In-Depth-Configuration#controller-config) and applies to every agent:

```yaml
health:
  interval: 120          # seconds between health checks
  stat_timeout: 10       # seconds a stat of a mount path may take
```


| Check | Why |
|-------|-----|
| The primary mount is mounted (units with mounts) | The FUSE endpoint vanished |
| A `stat` of the primary path returns within `health.stat_timeout` (10s) | A wedged FUSE endpoint — network drop, revoked key — stays in the mount table while every I/O hangs |
| rc answers | Transfers, rotation, joined mounts and servers all go through rc |

The `stat` runs in a subprocess with a timeout, never in the agent's own event loop: one hung `stat` would otherwise freeze every unit.

A unit failing any check is restarted (`unhealthy: mountpoint not responding`). Restarts are deduplicated: if the health loop, a manual `ferryman health` and a failed key switch all trigger one at once, the unit restarts once, and the report shows `restarting`.

Only the primary mount restarts the unit. The rest are healed **in place**, so the process, its transfers, servers and caches carry on:

- **Joined mounts.** An rc mount or bind that isn't mounted, or doesn't answer a bounded `stat`, is mounted again: an rc mount is dropped from rclone's records and re-added, a bind is unmounted and re-bound. That raises `mount.lost`, then `mount.recovered` once it's back.
- **Servers.** A configured server rclone no longer lists (`serve/list`) is started again (`serve.lost`, then `serve.recovered`).

A mount or server that fails again is retried at every check; the `.lost` event is sent once until it recovers. See [Notifications](Notifications).

Healthy units are also checked for an [unhandled cap hit](Key-Pools-and-Rotation#the-cap-exactly).

```bash
ferryman health
```
```
media-tv                 healthy; /srv/emby/tv not mounted: re-mounted
media-movies             restarted: mountpoint not responding
media-photos             healthy; webdav on 127.0.0.1:8081 not running: restarted
backups                  restarting
```

### Stopping

On `SIGTERM`/`SIGINT` the agent sends `STOPPING=1` to systemd, cancels scheduled runs and stops any running transfer job inside rclone, then stops all units in parallel. A ready unit comes down in this order:

1. **Servers** (`serve/stopall`).
2. **Binds** (`umount`, lazily if busy). They hold the process's FUSE connection open; rclone would not exit under them.
3. **rc mounts** (`fusermount3 -u`, falling back to a lazy detach if busy).
4. **The primary mount**, after which `rclone mount` exits on its own. Unmounting it earlier would end the process and leave the others as dead endpoints.

A unit still starting, or an `rclone rcd`, is terminated directly. Anything still running after 15s is killed.

The API socket is removed. Leased keys stay in `<paths.state>/controller/keys/`, so the next start can mount even if the controller is away then ([Key Pools](Key-Pools-and-Rotation#leases)).

### systemd integration

Under `Type=notify` the agent sends `READY=1` once its API socket is up and its units are launched (they finish mounting in the background), and `WATCHDOG=1` at half of `WatchdogSec`. See [Deployment](Deployment).

### When the config changes

A new config from the controller restarts a unit only if something its process is built from changed: the unit and its binding (drive, pool, options, mounts, servers, `mount_args`), its resolved read settings, uid/gid, cache sizes and `dir_mode`, `health.stat_timeout`, or the agent's `rclone` settings. Everything else applies in place, and units that didn't change are never touched. A unit a running transfer uses waits for the run to end. See [Controller](Controller#applying-a-new-config).

### Restarting by hand

```bash
ferryman restart media-tv
```

Or the Restart button in the [Web UI](Web-UI). The unit's mounts and servers drop for a few seconds.

### See Also

- [Units](Units) — mounts, states and warm-up
- [Serving](Serving) — servers inside a unit's process
- [Troubleshooting](Troubleshooting) — units stuck in `backoff` or `starting`
- [Metrics](Metrics) — `ferryman_unit_ready`, `ferryman_unit_restarts_total`, `ferryman_unit_mount_up`, `ferryman_unit_serve_up`
