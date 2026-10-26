### First steps

```bash
ferryman verify                          # offline: config, keys, rclone, paths, secret files
sudo ferryman status                     # every unit and transfer
sudo ferryman events                     # what changed recently
journalctl -u ferryman -n 100            # the agent
tail -n 100 /var/log/ferryman/<unit>.log # rclone itself
```

Raise detail with `ferryman agent --log-level DEBUG` (agent) or `rclone: {log_level: DEBUG}` (rclone).

### Common Issues

#### Issue: `cannot reach the agent on /run/ferryman/api.sock`

- The agent isn't running: `systemctl status ferryman`.
- You're not root: the socket lives in a 0700 directory — `sudo ferryman status`.
- The CLI read a different config than the agent: pass the same `-c`, or `--socket` directly.

#### Issue: `another ferryman agent is listening on ...`

A second agent was started with the same `paths.runtime`. Stop the other one; a leftover socket from a crash is cleaned up automatically, only a live one blocks.

#### Issue: Unit stuck in `backoff`

**Symptoms:** `status` shows `backoff`, `restarts` climbing, `last_error` set.

1. Read the unit's rclone log, `<paths.logs>/<unit>.log` — the reason is almost always there.
2. `rclone exited with 1 during startup` with `failed to mount FUSE fs`: `/dev/fuse` missing (container without it), or `fusermount3` not installed.
3. `not ready after 120s`: rclone started but the mount never appeared or rc never answered — check the log for auth errors (wrong key, service account not a member of the drive).
4. `listen unix .../rc.sock: bind: invalid argument`: the socket path is longer than 107 bytes. Shorten `paths.runtime`.

Backoff doubles up to 5 minutes; `ferryman restart <unit>` retries now.

#### Issue: `Transport endpoint is not connected`

A FUSE endpoint left by a killed rclone. ferryman detaches these before every start and on stop, so a restart fixes it: `ferryman restart <unit>`. By hand: `fusermount3 -uz <mount path>` (a read-only bind: `umount -l <path>`).

#### Issue: Config fails to load: `roots was removed in 0.2`

The config predates 0.2. `roots`, a unit's `mountpoint` and `mount: false` are gone, and every transfer needs a `source`:

- Each unit with a mount gets `mounts: [{path: /absolute/path}]` — what used to be `<roots.remote>/<mountpoint>`.
- A unit that had `mount: false` simply has no `mounts`.
- Each transfer gets `source: /absolute/path` — what used to default to `<roots.local>/<mountpoint>`.

Then run `ferryman verify`: paths are no longer confined to one tree, so it also checks the [mount path rules](Units#mount-paths).

#### Issue: `... does not exist (ferryman creates only the mount directory itself)`

A mount path's parent is missing. ferryman creates only the last directory, so a typo can't build a tree at `/`. Create the parent (or fix the path). For the primary mount the unit backs off and retries; for any other mount the health check retries it.

#### Issue: `verify` says a mount path `is a system directory` or `overlaps ferryman's own ...`

Mounting there would hide what's in it. Use a directory below `/srv`, `/mnt` and the like (not the top-level directory itself), outside `paths.*`. See [Units](Units#mount-paths).

#### Issue: A read-only mount shows `failed: read_only mounts are kernel bind mounts, which need root`

`read_only` mounts are bind mounts, which only root can make. Run the agent as root, or drop `read_only` and use a separate unit with `mount_args: [--read-only]`. The unit's other mounts are unaffected.

#### Issue: A mount or server shows `failed` while the unit is `ready`

Only the primary mount holds up the unit. The others are retried at every health check; `ferryman health` retries now and prints what happened. The reason is in the state (`ferryman status`) and in the unit's rclone log for rc mounts and servers.

#### Issue: Config fails to load: `... serve on ... is reachable beyond this host without authentication`

Add `user` + `pass_file` (or `htpasswd` for http/webdav/restic), bind the server to `127.0.0.1`, or, for `nfs`/`dlna`, which have no auth, set `allow_unauthenticated: true`. See [Serving](Serving#authentication).

#### Issue: A server shows `failed: ... is not available (Address already in use)`

Something else holds the port. ferryman test-binds it before each start, since rclone would panic on a clash. Overlaps between ferryman's own servers are caught at load (`... overlaps ...`), including FTP passive ranges.

#### Issue: FTP clients connect but listings hang

The client can't reach the passive data ports. Open the server's `passive_port` range in the firewall and, behind NAT, set `options: {public_ip: <address clients use>}`. With `cert`/`key` the server is implicit FTPS: connect with `ftps://`, not explicit `AUTH TLS`.

#### Issue: Mount is ready but slow to list directories after a restart

The directory cache is cold. Check the warm-up in `status`: `running` means it's still loading, `failed` shows why (e.g. `context deadline exceeded` on a huge drive — it retries once). With `warm: false` every first walk is cold.

#### Issue: Transfer fails with `unit X is not ready`

The unit is in `starting` or `backoff` — fix the unit first (above). Scheduled runs simply try again next time.

#### Issue: Sync fails with `... is empty; a sync from it would delete everything at the destination`

Working as intended: the source directory exists but is empty, and mirroring it would wipe the backup. Check whatever fills it (vzdump ran? the NFS/Ceph mount is up?). If an empty source really should empty the destination, set `allow_empty: true`.

#### Issue: Config fails to load: `a sync into a folder that changes every run`

The `dest` of a `sync` uses `{date}` or a `{now:...}` format that changes more often than weekly. Use `{weekday}` for rolling copies, or `mode: copy` for dated archives. See [Placeholders](Placeholders#sync-and-time-placeholders).

#### Issue: `{env:NAME}: $NAME is not set`

The agent refuses to start (and `verify` fails) when a mount path or transfer uses an unset variable. Set it in the unit's environment (`Environment=` in systemd, `env:` in a pod).

#### Issue: Transfer fails with `awaiting a claim from the coordinator`

A new or changed transfer on a coordinator pool hasn't been granted a claim yet — the coordinator is unreachable, or the agent just started. It clears as soon as the coordinator answers. Check `ferryman pool` for reachability.

#### Issue: Transfer fails with `destination overlaps <agent>'s transfer <name> on the same drive`

The coordinator refused the claim: this transfer's destination contains, or is inside, another host's, and one of them is a `sync`. Give each host its own folder (`dest: backups/{hostname}`), or make both `copy`/`move`. See [Coordinator](Coordinator#transfer-claims).

#### Issue: `pool X: every key is exhausted; earliest frees at ...`

Every key hit the daily cap within `quota_window`. Uploads resume once the first key frees; add keys to the pool to raise the daily ceiling. Check `ferryman pool` for when each frees.

#### Issue: Key file errors in `verify` or `ferryman pool` shows `BAD`

The pool skips a key with a bad file until the file is fixed; it's re-read on every check, so no restart is needed. When every file is bad, uploads fail with `no usable key: every key file is bad`.


- `key file missing`: the file must be `<keys_dir>/<client_email>.json`.
- `unreadable key file ...`: the file isn't JSON — often it's still git-crypt encrypted. Unlock the repository on that host.
- `is not a service-account key for <key>`: the file's `client_email` doesn't match its name, or `type` isn't `service_account`.

#### Issue: Coordinator returns 401 / 403

- 401: no token, or its sha256 isn't in `agents:` — regenerate with `ferryman token` and update both sides.
- 403: the agent isn't allowed that pool — add it to the agent's `pools:` on the coordinator.

#### Issue: Rotations on one host don't reach the others

Agents follow the epoch with 30s long polls. A proxy with a shorter response timeout cuts every poll; check Traefik's `respondingTimeouts` and the agents' logs for repeated `watch failed`.

#### Issue: Web UI says `no X-authentik-username header`

The request didn't come through the auth proxy (or the proxy doesn't pass that header). Check the forward-auth middleware on the `/ui/` router, or set `ui.user_header` to the header your proxy actually sets.

#### Issue: UI button says `sent` but nothing happens

The command is waiting for the agent: the agent may be offline (its report age turns red), or it has `coordinator.commands: false`. Pending commands are lost if the coordinator restarts.

#### Issue: No notifications arrive

1. `ferryman events` — were events recorded at all?
2. Is the event at or above `notify.level`? Rotations are `info`; the default level is `warning`.
3. Was it a repeat? An open problem is re-sent only every `repeat` seconds.
4. The agent log shows `notify: mail failed: ...` or `webhook failed: ...` on delivery errors — e.g. `sendmail` missing (`verify` checks it) or a non-2xx webhook.

#### Issue: rclone log shows an ERROR about `stats-reset` on a transfer's first run

Harmless: ferryman resets the transfer's stats group before each run, and rclone logs an error when the group doesn't exist yet.

#### Issue: Talos: `mkdir /var/mnt/...: read-only file system`

`/var/mnt` is read-only to the kubelet. Put hostPaths under `/var/lib` (e.g. `/var/lib/ferryman`). See [Deployment](Deployment#talos--kubernetes).

### Still stuck?

Open an [issue](https://github.com/andronics/ferryman/issues) with the ferryman version (`uv pip show --python /opt/ferryman/bin/python ferryman`, or the `ferryman_info` metric), `rclone version`, the relevant config (never post keys or tokens), the agent log and the unit's rclone log.
