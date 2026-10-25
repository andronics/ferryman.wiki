The agent supervises every unit's rclone process: it starts it, decides when it's ready, notices when it dies or wedges, cleans up after it and starts it again.

### Starting a unit

1. Clear a stale FUSE endpoint at the mountpoint, if one is left from a crashed run (mounted but not answering a bounded `stat`): detach it with `fusermount3 -uz` (or `fusermount -uz`, or `umount -l`).
2. Create the mountpoint and missing parents, owned by the unit's uid/gid ([Units](Units#mount-directories)).
3. Lease the pool's current key and write the unit's `rclone.conf` (0600).
4. Remove a leftover rc socket, then launch rclone in its own session, with output appended to `<paths.logs>/<unit>.log`. The child does not inherit `NOTIFY_SOCKET`: `rclone mount` sends `READY=1` itself, which would tell systemd ferryman was ready early.
5. Wait until the mount appears in `/proc/self/mountinfo` (mount units) **and** rc answers `rc/noop`. Give up after 120s.
6. Mark the unit `ready` and start the [warm-up](Units#warm-up) in the background.

### When a process dies

Any exit the agent didn't ask for — a crash, `SIGKILL`, a startup failure — is a failure:

- The unit goes to `backoff`, its rc socket is removed and any FUSE endpoint left behind is detached.
- It is restarted after **5s, doubling to a maximum of 300s**. A process that stayed up for 10 minutes resets the backoff.
- `restarts` counts each restart; `last_error` keeps the reason.
- A `unit.failed` [notification](Notifications) goes out; `unit.recovered` follows once it's ready again.

### The health check

Every `health.interval` seconds (120 by default) — or on demand with `ferryman health` — each ready unit is checked:

| Check | Why |
|-------|-----|
| Mounted (mount units) | The FUSE endpoint vanished |
| A `stat` of the mountpoint returns within `health.stat_timeout` (10s) | A wedged FUSE endpoint — network drop, revoked key — stays in the mount table while every I/O hangs |
| rc answers | Transfers and rotation both go through rc |

The `stat` runs in a subprocess with a timeout, never in the agent's own event loop: one hung `stat` would otherwise freeze every unit.

A unit failing any check is restarted (`unhealthy: mountpoint not responding`). Restarts are deduplicated: if the health loop, a manual `ferryman health` and a failed key switch all trigger one at once, the unit restarts once, and the report shows `restarting`.

Healthy units are also checked for an [unhandled cap hit](Key-Pools-and-Rotation#the-cap-exactly).

```bash
ferryman health
```
```
media-tv                 healthy
media-movies             restarted: mountpoint not responding
backups                  restarting
```

### Stopping

On `SIGTERM`/`SIGINT` the agent sends `STOPPING=1` to systemd, cancels scheduled runs and stops any running transfer job inside rclone, then stops all units in parallel:

- A ready mount is unmounted (`fusermount3 -u`, falling back to a lazy detach if busy); `rclone mount` exits on its own once unmounted.
- A unit still starting, or a transfer-only `rcd`, is terminated directly.
- Anything still running after 15s is killed.

Leased coordinator keys are deleted, and the API socket is removed.

### systemd integration

Under `Type=notify` the agent sends `READY=1` once its API socket is up and its units are launched (they finish mounting in the background), and `WATCHDOG=1` at half of `WatchdogSec`. See [Deployment](Deployment).

### Restarting by hand

```bash
ferryman restart media-tv
```

Or the Restart button in the [Web UI](Web-UI). The mount drops for a few seconds.

### See Also

- [Units](Units) — states and warm-up
- [Troubleshooting](Troubleshooting) — units stuck in `backoff` or `starting`
- [Metrics](Metrics) — `ferryman_unit_ready`, `ferryman_unit_restarts_total`
