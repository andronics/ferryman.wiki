**[General](#general-questions)**
- [Why not just rclone and systemd units?](#q-why-not-just-rclone-mount-units-and-a-timer)
- [Why one rclone process per unit?](#q-why-one-rclone-process-per-unit)
- [Why run transfers inside the mount's process?](#q-why-do-transfers-run-inside-the-mounts-process)
- [Does it replace `remote`?](#q-does-it-replace-remote-on-the-workstation)

**[Keys and the cap](#keys-and-the-cap)**
- [Does rotation remount anything?](#q-does-rotation-remount-anything)
- [What if every key is exhausted?](#q-what-happens-when-every-key-is-exhausted)
- [Why rotate on such a specific string?](#q-why-only-user-rate-limit-exceeded)
- [Local pool or coordinator?](#q-do-i-need-the-coordinator)
- [What if the coordinator goes down?](#q-what-happens-if-the-coordinator-is-down)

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
- [Does it run on Talos?](#q-does-it-run-on-talos--kubernetes)

---

### General Questions

#### Q: Why not just rclone mount units and a timer?

That's what `remote` was, and it needed ~2.5k lines of shell and a systemd unit plus timers per mount. ferryman adds what rclone doesn't do: shared key rotation that switches live mounts, stale-FUSE recovery, a health check that catches wedged mounts (not just dead ones), sync safety rails, claims between hosts, and one place to see and control it all.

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

#### Q: Do I need the coordinator?

Only if more than one host uploads with the same keys. The cap belongs to the identity, so separate local pools on two hosts can each think a key is fresh after the other exhausted it. One host: local pools.

#### Q: What happens if the coordinator is down?

Agents keep their last lease: mounts and uploads carry on, units restart on the cached key, and transfers whose claims were granted before keep running. You lose rotation (a cap hit fails the transfer) and new or changed transfers wait for a claim. Watches retry with backoff and a `coordinator.unreachable` notification is sent.

### Transfer Questions

#### Q: `move`, `copy` or `sync`?

- **Staging** (downloads, imports): `move` — the local copy goes once it's uploaded.
- **Archives** that should only grow: `copy`.
- **Backups** that should match a directory exactly: `sync`, which also deletes what the source no longer has.

#### Q: Can two hosts upload into the same folder?

With `move` or `copy`, yes — each only adds its own files. If either is a `sync`, the coordinator refuses the second claim, because the sync would delete the other host's files. Use `{hostname}` in the dest to give each host its own folder.

#### Q: How do I keep a week of backups?

`mode: sync` with `dest: .../{weekday}`: seven folders, each overwritten a week later. See [Placeholders](Placeholders#sync-and-time-placeholders).

#### Q: Why was my sync refused?

One of: the source directory is empty (set `allow_empty: true` if that's intended), the dest uses a time placeholder that doesn't repeat weekly (rejected at load), or the coordinator refused its claim because another host's transfer overlaps it. The error says which.

#### Q: What happens to a running transfer when ferryman stops?

The job is stopped inside rclone and recorded as `aborted`. The next run picks up where it left off — a `move`'s finished files are already gone from the source.

### Operations Questions

#### Q: What does the warm-up cost?

One recursive listing of the drive in bulk pages after each start — far fewer API calls than a library scan walking a cold tree directory by directory. Large drives can take minutes; `status` shows how long it took. Turn it off per unit with `warm: false`.

#### Q: Does `throttle` survive a restart?

No. `core/bwlimit` lasts until the unit's process restarts; nothing persists it. For a permanent limit on a unit with mounts, add `--bwlimit` to its `mount_args`; it applies to the whole process, servers and transfers included.

#### Q: Can I reload the config?

Not live: restart the agent (`systemctl restart ferryman`). Mounts drop for a few seconds; a new agent detaches anything stale before remounting.

#### Q: Does it run on Talos / Kubernetes?

Yes, in a privileged pod running the `ghcr.io/andronics/ferryman` image, with a hostPath under `/var/lib` and bidirectional mount propagation — verified by a spike. No manifests ship; see [Deployment](Deployment#talos--kubernetes) for the DaemonSet's shape.
