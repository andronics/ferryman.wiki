### First steps

```bash
ferryman verify                          # agent.yaml, token, the controller, this host's slice, paths, secret files
sudo ferryman status                     # every unit and transfer
sudo ferryman events                     # what changed recently on this host
journalctl -u ferryman -n 100            # the agent
journalctl -u ferryman-controller -n 100 # the controller: reloads, its own events, notifications
tail -n 100 /var/log/ferryman/<unit>.log # rclone itself
```

Raise detail with `ferryman agent --log-level DEBUG` (agent), `ferryman controller --log-level DEBUG`, or `rclone: {log_level: DEBUG}` in `agent.yaml` (rclone).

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

#### Issue: `pools, units moved to the controller's config in 0.3 (see ferryman migrate)`

The agent was given a 0.2 (or 0.1) `config.yaml`. From 0.3 its own file, `/etc/ferryman/agent.yaml`, holds only `controller`, `hostname`, `paths`, `api` and `rclone`; units, transfers and pools live in the controller's config. `ferryman migrate` writes both from the old files, 0.1 `roots` included. See [Deployment](Deployment#02-to-03).

A file with `coordinator:` instead of `controller:` fails with `controller: Field required` and `coordinator: Extra inputs are not permitted`: the key was renamed.

#### Issue: `` `ferryman coordinator` was renamed in 0.3 ``

Run `ferryman controller`, with `/etc/ferryman/controller.yaml` and the state in `/var/lib/ferryman-controller`. The old coordinator config has no units or bindings: convert it with `ferryman migrate --coordinator coordinator.yaml ...` ([Deployment](Deployment#02-to-03)).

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

The agent rejects a config (and `verify` fails) when a mount path or transfer uses an unset variable. Set it in the agent's environment (`Environment=` in systemd, `env:` in a pod), then restart the agent.

#### Issue: Controller config refused: `... overlap on <drive>: a sync deletes what it doesn't have, so give each its own folder`

```
agent pve-01's transfer pve-dump (sync to /proxmox) and agent pve-02's transfer pve-dump (sync to /proxmox/pve-02) overlap on 0ACZjQ8dkr0XEUk9PVA: a sync deletes what it doesn't have, so give each its own folder
```

Two transfers on the same drive (on one agent or two) have destinations where one contains the other, and at least one is a `sync`, which would delete the other's uploads. Give each its own folder (`dest: backups/{hostname}`), or make both `copy`/`move`. The controller takes `{hostname}` as the agent's name, and cuts a destination at `{env:...}` and at the first time placeholder, so `proxmox/{weekday}` counts as all of `proxmox`. Name agents after their hosts. See [Controller](Controller#overlapping-syncs).

#### Issue: `pool X: every key is exhausted; earliest frees at ...`

Every key hit the daily cap within `quota_window`. Uploads resume once the first key frees; add keys to the pool to raise the daily ceiling. Check `ferryman pool` for when each frees.

#### Issue: `ferryman pool` shows a key `BAD`

Key files live on the controller, in each pool's `keys_dir`. The pool skips a key with a bad file until the file is fixed; it's re-read on every check, so no restart is needed. The controller logs each bad file at startup. When every file is bad, uploads fail with `no usable key: every key file is bad`.

- `key file missing`: the file must be `<keys_dir>/<client_email>.json` or `<keys_dir>/<local part>.json` (`sa-01.json`; the only form a Kubernetes Secret allows, since its file names can't contain `@`), readable by the controller's user (the `ferryman` group under systemd, `PUID:PGID` in Docker).
- `unreadable key file ...`: the file isn't JSON — often it's still git-crypt encrypted. Unlock the repository on the controller's host.
- `is not a service-account key for <key>`: the file's `client_email` isn't the key listed in `keys`, or `type` isn't `service_account`.

#### Issue: Controller returns 401 / 403 / 404

The agent keeps running what it has and retries, so a bad token never unmounts anything; its pool watches log `pool uploads: watch failed (controller: unauthorized); retrying in 5s`.

- 401: no token, or its sha256 isn't any agent's `token_sha256` in `controller.yaml` — regenerate with `ferryman token` and update both sides. The controller reloads on its own; restart the agent if you changed its token file.
- 403 `agent X may not use pool Y`: an agent may lease only the pools of the units bound to it. Bind a unit on that pool, or check the unit's `pool`.
- 404 `not found: <agent>`: the agent was removed from `controller.yaml` while it was connected. To retire a host, first give it `units: {}` so it stops its units, then remove it ([Controller](Controller#decommissioning-an-agent)).

#### Issue: `this controller speaks /v2 (ferryman 0.3): upgrade the agent`

A 0.2 agent is talking to a 0.3 controller, which answers every `/v1/` request with 410. Upgrade the agent to 0.3 and give it an `agent.yaml` ([Deployment](Deployment#02-to-03)). Behind Traefik, route `/v2/` to the controller, not `/v1/` ([Controller](Controller#behind-traefik)).

#### Issue: Agent waits: `... and no cached config: retrying in Ns`

The agent can't get its config from the controller and has never had one to fall back on, so it starts nothing and retries with backoff up to 60s. Its API isn't up yet, so `ferryman status` can't reach it and `/readyz` doesn't answer. Check `controller.url` in `agent.yaml`, that the controller is up (`curl <url>/healthz`) and that the agent's token is in `controller.yaml`. `ferryman verify` shows which step fails.

Once an agent has applied a config it keeps it in `<paths.state>/controller/slice.json`, with its leased key, and starts from that when the controller is away (`starting from the config cached at ...`).

#### Issue: A host rejected its config

**Symptoms:** a change in `controller.yaml` doesn't reach one host; the agent logs `config version <new> rejected, <old> stays in force: ...`; the controller raises `agent.config_rejected`.

The controller checks everything it can, but some checks need the host: placeholders (`{env:NAME}`), mount paths against system directories, ferryman's own paths and each other, transfer sources against mounts, server secret files and their modes, and ports against the agent's own `api.listen`. A config that fails them is not applied; the host keeps running the previous one. Run `ferryman verify` on that host: it fetches the current config and prints each problem as `[FAIL]`. Fix it in `controller.yaml`; once the host applies a config again the controller raises `agent.config_applied`.

At startup with no previous config, a rejected one stops the agent: `the controller's config for this host can't run here, and there is no previous one to fall back on`.

#### Issue: A config change waits (`pending`)

The agent logs `config version <v>: restart unit media-tv after transfer tv-uploads` (or `update transfer ... after its run`). A unit a running transfer uses is restarted only after the run ends, and a changed or removed transfer finishes its current run first: a config change never kills an upload. Everything else is already applied. It completes on its own when the run ends, and the agent then reports the config `applied`.

#### Issue: Controller config not reloaded (`config.invalid`)

The controller logs `config not reloaded, the previous one stays in force: ...` and raises a `config.invalid` event; the agents keep what they have. Fix the file; the next check (every 10s, or `systemctl reload ferryman-controller`) loads it and raises `config.reloaded`. The error names the agent, unit or field. A config that's invalid when the controller starts stops it: `invalid config /etc/ferryman/controller.yaml: ...`.

#### Issue: Events pile up on an agent (`ferryman_events_undelivered`)

Every event an agent emits goes into its outbox (`<paths.state>/controller/outbox.jsonl`) until the controller acknowledges it. A growing count means the agent can't deliver: the controller is down or unreachable, or rejects the token (401). They arrive in order, with their original times, once it answers again, and problems that began and ended meanwhile are sent as one summary ([Notifications](Notifications#backlogs)). The outbox keeps the newest 10,000 events from the last 7 days; beyond that the oldest are dropped and an `events.dropped` event says how many and from when.

#### Issue: Rotations on one host don't reach the others

Agents follow the epoch with 30s long polls (and their config and commands the same way). A proxy with a shorter response timeout cuts every poll; check Traefik's `respondingTimeouts` and the agents' logs for repeated `watch failed`.

#### Issue: Web UI says `no X-authentik-username header`

The request didn't come through the auth proxy (or the proxy doesn't pass that header). Check the forward-auth middleware on the `/ui/` router, or set `ui.user_header` to the header your proxy actually sets.

#### Issue: UI button says `sent` but nothing happens

The command is waiting for the agent: the agent may be offline (its report age turns red), or it has `controller.commands: false` in its `agent.yaml`. A command its agent doesn't collect within 10 minutes expires (state `expired`); pending commands are also lost if the controller restarts.

#### Issue: A rule didn't act

Look for `action.*` events with the rule's name as subject:

- `action.limited`: the rule hit its `limit` for that target; it acts again once the window has room.
- `action.skipped`: the event came late, in a backlog; rules never act on those.
- `action.cancelled`: the problem closed during `delay` (it recovered by itself).
- `action.planned`: `dry_run: true` on the rule, or `actions: {enabled: false}`.
- `action.expired`: the agent never collected the command (it was away).
- `action.failed`: the agent refused it (a transfer already running, a unit no longer bound there).
- Nothing at all: the rule didn't fire, or the problem was already open (an action is once per problem unless `every` is set), or the config with the rule never loaded (`config.invalid`).

#### Issue: No notifications arrive

Only the controller notifies; agents never do.

1. `ferryman events` on the host — was the event recorded at all? Then `ferryman_events_undelivered` on that agent: has it reached the controller (see above)? The UI's events table shows what the controller has stored.
2. `notify.channels` in `controller.yaml` — with none, nothing is sent.
3. `notify.rules` — without `rules`, the default rule sends every warning and error to every channel; `rules: []` sends nothing. Does a rule's `match` (and `when`) cover the event? Rotations are `info`.
4. Was it a repeat? An open problem is re-sent at most every `repeat`; a recovery is sent only if its problem was.
5. The controller's log shows `notify: channel ops failed: ...` on delivery errors — an SMTP login, a `pass_file` the controller's user can't read, `sendmail` missing (the controller usually has none: use `smtp`), or a non-2xx webhook.
6. Is the controller up? Nothing is notified while it's down; see [Notifications](Notifications).

#### Issue: rclone log shows an ERROR about `stats-reset` on a transfer's first run

Harmless: ferryman resets the transfer's stats group before each run, and rclone logs an error when the group doesn't exist yet.

#### Issue: Talos: `mkdir /var/mnt/...: read-only file system`

`/var/mnt` is read-only to the kubelet. Put hostPaths under `/var/lib` (mounts under `/var/lib/drive`, as the manifests do). See [Deployment](Deployment#talos--kubernetes).

### Still stuck?

Open an [issue](https://github.com/andronics/ferryman/issues) with the ferryman version (`uv pip show --python /opt/ferryman/bin/python ferryman`, or the `ferryman_info` metric), `rclone version`, the relevant part of `controller.yaml` and `agent.yaml` (never post keys, tokens or token hashes), the agent and controller logs and the unit's rclone log.
