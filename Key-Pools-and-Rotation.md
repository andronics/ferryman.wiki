Google Drive caps uploads at roughly **750G per identity per rolling 24 hours**. A **pool** is an ordered list of service-account keys that are all members of the same shared drives; uploads use the pool's current key until Drive reports the cap, then the pool advances and every unit on it switches to the next key — live, without a remount.

### Defining a pool

```yaml
pools:
  uploads:
    keys_dir: /etc/ferryman/keys          # <client_email>.json per key
    keys:
      - sa-01@proj.iam.gserviceaccount.com
      - sa-02@proj.iam.gserviceaccount.com
      - sa-03@proj.iam.gserviceaccount.com
    quota_window: 86400                   # seconds a key stays exhausted
```

| Field | Default | Description |
|-------|---------|-------------|
| `keys_dir` | *(required for local pools)* | Directory holding `<client_email>.json` for each key |
| `keys` | *(required for local pools)* | Order of use. No duplicates. |
| `quota_window` | `86400` | How long a key that hit the cap is skipped |
| `coordinator` | `false` | `true`: the pool lives on the [coordinator](Coordinator); no `keys`/`keys_dir` here |

A single-key pool works but never rotates; a cap hit then simply fails the transfer.

Every key file is checked before rclone sees it: it must parse as JSON with `type: service_account` and a `client_email` matching its name. An encrypted (git-crypt), truncated or misnamed file fails `ferryman verify` and shows as `BAD` in `ferryman pool`.

### The cap, exactly

ferryman rotates on the exact string **`User rate limit exceeded.`** — case-sensitive. That's the message rclone's drive backend treats as the daily cap and, with `stop_on_upload_limit = true`, makes fatal. The per-request throttle reads `User Rate Limit Exceeded` (different case) and is retried by rclone, not rotated.

Two places watch for it:

- **Transfers** — a job that fails with the cap advances the pool and resubmits ([Transfers](Transfers#what-happens-on-a-run)).
- **The health check** — a cap hit nothing handled (a write through the mount, uploaded by VFS writeback) sits in the process's `lastError`; the periodic check rotates on it. Units with a running transfer are skipped, since the transfer handles its own hits.

### Rotating once, not N times

When eight parallel uploads hit the cap together, the pool must advance once. Every report carries the key it was using (`expected`); if the pool has already moved past that key, the report is a no-op that returns the current key. The same rule holds across hosts on a coordinator pool.

Advancing marks the current key exhausted with a timestamp, then picks the **next available key after it, wrapping around** — so a pool is consumed in order rather than always restarting from the top. A key becomes available again `quota_window` seconds after it was marked. When every key is exhausted, the pool reports when the earliest frees:

```
pool uploads: every key is exhausted; earliest frees at 2026-10-26 03:14:07
```

### Switching keys live

Rotation calls rclone's `backend/command set` on every ready unit in the pool, pointing `service_account_file` at the new key. The process keeps running: the VFS cache and directory cache survive, a transfer job carries on under the new key, and an upload in flight on the old key fails once and is retried. The unit's runtime `rclone.conf` is rewritten so it keeps saying what the process runs on. A unit that can't be switched is restarted; units not ready at the time pick up the current key when they next start.

### State

A local pool's state is a small JSON file at `<paths.state>/pools/<pool>.json`:

```json
{"current": "sa-02@...", "exhausted": {"sa-01@...": 1792886850.4}, "rotated_at": 1792886850.4, "epoch": 3}
```

`epoch` counts rotations; it's how watchers (and [metrics](Metrics)) notice a change.

### Inspecting and rotating by hand

```bash
ferryman pool
```
```
uploads (window 86400s, epoch 3)
    sa-01@proj.iam.gserviceaccount.com                                 ok   exhausted, frees 2026-10-26 03:14:07
  * sa-02@proj.iam.gserviceaccount.com                                 ok   available
    sa-03@proj.iam.gserviceaccount.com                                 ok   available
```

```bash
ferryman rotate uploads      # mark the current key exhausted and move on
```

A manual rotation burns the current key's quota window. On a pool nobody has used yet it moves past the first key, not onto it.

### Local or shared?

The cap belongs to the *identity*, across every host and drive it touches. If two hosts upload with the same keys from separate local pools, one can exhaust a key the other still thinks is fresh. Put shared keys on the [Coordinator](Coordinator) instead: one rotation state, leased to every agent, and a cap hit on one host moves them all.

### See Also

- [Coordinator](Coordinator) — shared pools
- [Transfers](Transfers) — the cap-hit retry loop
- [Security](Security#keys) — where key files live and who can read them
