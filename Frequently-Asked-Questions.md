**[General](#general-questions)**
- [Why not just rclone and systemd units?](#q-why-not-just-rclone-mount-units-and-a-timer)
- [Why one rclone process per unit?](#q-why-one-rclone-process-per-unit)
- [Why run transfers inside the mount's process?](#q-why-do-transfers-run-inside-the-mounts-process)
- [Does it replace `remote`?](#q-does-it-replace-remote-on-the-workstation)

**[Keys and the cap](#keys-and-the-cap)**
- [Does rotation remount anything?](#q-does-rotation-remount-anything)
- [What if every key is exhausted?](#q-what-happens-when-every-key-is-exhausted)
- [Why rotate on such a specific string?](#q-why-only-user-rate-limit-exceeded)
- [Do I need the controller?](#q-do-i-need-the-controller)
- [What if the controller goes down?](#q-what-happens-if-the-controller-is-down)

**[Transfers](#transfer-questions)**
- [`move`, `copy` or `sync`?](#q-move-copy-or-sync)
- [Can two hosts upload to the same folder?](#q-can-two-hosts-upload-into-the-same-folder)
- [How do I keep a week of backups?](#q-how-do-i-keep-a-week-of-backups)
- [Why was my sync refused?](#q-why-was-my-sync-refused)
- [What happens to a transfer when ferryman stops?](#q-what-happens-to-a-running-transfer-when-ferryman-stops)

**[Operations](#operations-questions)**
- [What does warm-up cost?](#q-what-does-the-warm-up-cost)
- [Does a throttle survive a restart?](#q-does-throttle-survive-a-restart)
- [Can I change the config without a restart?](#q-can-i-reload-the-config)
- [Why does a host keep its old config?](#q-why-is-a-host-still-running-the-old-config)
- [Does it run on Talos?](#q-does-it-run-on-talos--kubernetes)

---

### General Questions

#### Q: Why not just rclone mount units and a timer?

That's what `remote` was, and it needed ~2.5k lines of shell and a systemd unit plus timers per mount. ferryman adds what rclone doesn't do: shared key rotation that switches live mounts, stale-FUSE recovery, a health check that catches wedged mounts (not just dead ones), sync safety rails, one config for every host with overlapping syncs refused before they run, and one place to see and control it all.

#### Q: Why one rclone process per unit?

Isolation. A wedged FUSE endpoint — a network drop, a revoked key — hangs every I/O on that mount. With one process per unit, the health check restarts that unit and every other mount keeps serving.

#### Q: Why do transfers run inside the mount's process?

One fs instance and one credential per unit: a key rotation via `backend set` moves the mount and the running upload together. And the job's outcome comes back over rc as structured data, instead of an exit code and a log grep.

#### Q: Does it replace `remote` on the workstation?

Not yet; `remote` stays there. ferryman covers the same core for Proxmox and Talos, where `remote` can't run, and can run on a workstation too.

### Keys and the Cap

#### Q: Does rotation remount anything?

No. The new key is applied to each running process with `backend/command set`. VFS and directory caches survive; an upload in flight on the old key fails once and is retried.

#### Q: What happens when every key is exhausted?

Transfers fail with `every key is exhausted; earliest frees at <time>` and a `pool.exhausted` notification goes out. Mounts keep working for reads. Keys come back `quota_window` seconds (24h) after each hit.

#### Q: Why only `User rate limit exceeded.`?

It's the exact message rclone's drive backend treats as the daily cap. The similar-looking `User Rate Limit Exceeded` (capitalised) is the per-request throttle, which rclone retries — rotating on it would burn keys for nothing.

#### Q: Do I need the controller?

Yes, from 0.3 every agent takes its config and keys from one, even on a single host. It's small, needs no root, and runs anywhere the agents can reach: beside Traefik, or on the host itself ([Quick Start](Quick-Start), [Deployment](Deployment)). In return one file says what every host runs, keys live in one place, and one rotation state serves every host: the cap belongs to the identity, so two hosts using the same keys must share it.

#### Q: What happens if the controller is down?

Agents carry on with what they have. Mounts, servers and transfers keep running on the last leased key, and an agent that restarts starts from the config and key it cached on disk. While the controller is away there is no rotation (a cap hit fails the transfer), no config change reaches the agents, and nothing is notified: each agent's events wait in its outbox and are delivered, in order and with their original times, once it's back. An agent that has never had a config waits for the controller. Watch the controller itself from outside ferryman, e.g. Prometheus on its `/healthz`. See [Controller](Controller#outages-and-the-cache).

### Transfer Questions

#### Q: `move`, `copy` or `sync`?

- **Staging** (downloads, imports): `move` — the local copy goes once it's uploaded.
- **Archives** that should only grow: `copy`.
- **Backups** that should match a directory exactly: `sync`, which also deletes what the source no longer has.

#### Q: Can two hosts upload into the same folder?

With `move` or `copy`, yes — each only adds its own files. If either is a `sync`, the controller refuses the config when it loads it, because the sync would delete the other host's files; it keeps running the previous config and says why. Use `{hostname}` in the dest to give each host its own folder. See [Controller](Controller#overlapping-syncs).

#### Q: How do I keep a week of backups?

`mode: sync` with `dest: .../{weekday}`: seven folders, each overwritten a week later. See [Placeholders](Placeholders#sync-and-time-placeholders).

#### Q: Why was my sync refused?

One of: the source directory is empty (set `allow_empty: true` if that's intended, a run-time failure), or the controller refused the config at load because the dest uses a time placeholder that doesn't repeat weekly, or overlaps another transfer's destination on the same drive. The error says which.

#### Q: What happens to a running transfer when ferryman stops?

The job is stopped inside rclone and recorded as `aborted`. The next run picks up where it left off — a `move`'s finished files are already gone from the source.

### Operations Questions

#### Q: What does the warm-up cost?

One recursive listing of the drive in bulk pages after each start — far fewer API calls than a library scan walking a cold tree directory by directory. Large drives can take minutes; `status` shows how long it took. Turn it off per unit with `warm: false`.

#### Q: Does `throttle` survive a restart?

No. `core/bwlimit` lasts until the unit's process restarts; nothing persists it. For a permanent limit on a unit with mounts, add `--bwlimit` to its `mount_args`; it applies to the whole process, servers and transfers included.

#### Q: Can I reload the config?

Yes. Edit `/etc/ferryman/controller.yaml`: the controller re-reads it within 10 seconds (or at once on `systemctl reload ferryman-controller`), and every agent whose part changed applies it in place. Only units whose settings changed restart; mounts that didn't change are never touched, and a unit or transfer that a running transfer uses waits for that run to end. An invalid file changes nothing: the previous config stays in force. See [Controller](Controller#applying-a-new-config).

The agent's own `agent.yaml` (the controller's URL, the token, paths) is read once: change it and restart the agent (`systemctl restart ferryman`). Mounts drop for a few seconds; a new agent detaches anything stale before remounting.

#### Q: Why is a host still running the old config?

It refused the new one, or it is waiting. An agent checks its part of a new config on the host (placeholders, mount paths, secret files, ports) and rejects it if anything fails, keeping the previous one and raising `agent.config_rejected`; `ferryman verify` on that host shows why. A config that would restart a unit or change a transfer while a transfer is running is applied once the run ends. See [Troubleshooting](Troubleshooting#issue-a-host-rejected-its-config).

#### Q: Does it run on Talos / Kubernetes?

Yes: `contrib/k8s` has Kustomize manifests (the agent as a privileged DaemonSet with its mounts under a Bidirectional hostPath in `/var/lib`, plus the controller holding every node's config), tested on Talos. See [Deployment](Deployment#talos--kubernetes).
