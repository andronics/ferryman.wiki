Google Drive caps uploads at roughly **750G per identity per rolling 24 hours**. A **pool** is an ordered list of service-account keys that are all members of the same shared drives; uploads use the pool's current key until Drive reports the cap, then the pool advances and every unit on it switches to the next key — live, without a remount.

### Defining a pool

Pools live in the [controller's](Controller) config, with the key files on the controller's host:

```yaml
pools:
  uploads:
    keys_dir: /etc/ferryman/keys          # sa-01.json or sa-01@proj.iam.gserviceaccount.com.json per key
    keys:
      - sa-01@proj.iam.gserviceaccount.com
      - sa-02@proj.iam.gserviceaccount.com
      - sa-03@proj.iam.gserviceaccount.com
    quota_window: 86400                   # seconds a key stays exhausted
units:
  media-tv: {drive_id: 0AMN8oIdNrZNRUk9PVA, pool: uploads}
```

| Field | Default | Description |
|-------|---------|-------------|
| `keys_dir` | *(required)* | Directory on the controller holding each key's file: `<client_email>.json` or `<local part>.json` — see [Key files](#key-files) |
| `keys` | *(required)* | Order of use. No duplicates. |
| `quota_window` | `86400` | How long a key that hit the cap is skipped |
| `probe` | — | Test exhausted keys and return them early — see [Probing exhausted keys](#probing-exhausted-keys) |

Units name their pool (`pool: uploads`); a `drive` unit needs one. An agent may lease exactly the pools of the units bound to it, and nothing else (403). Every pool is shared: there are no per-host pools since 0.3, and the old `coordinator: true` (now `controller:`) key is never set.

A single-key pool works but never rotates; a cap hit then simply fails the transfer.

#### Key files

Each key in `keys` is a file in `keys_dir`, named either way:

| Name | For `sa-01@proj.iam.gserviceaccount.com` |
|------|------------------------------------------|
| `<client_email>.json` | `sa-01@proj.iam.gserviceaccount.com.json` |
| `<local part>.json` (before the `@`) | `sa-01.json` |

On Kubernetes use the short form: a Secret's file names can't contain `@`, so the files you create `ferryman-keys` from must be named `sa-01.json` and so on ([Deployment](Deployment#talos--kubernetes)). Either way, `keys` lists the full `client_email`, and the file's own `client_email` is checked against it.

Every key file is checked on the controller before an agent sees it: it must parse as JSON with `type: service_account` and a `client_email` matching the key it's for. An encrypted (git-crypt), truncated or misnamed file is logged when the controller starts, shows as `BAD … skipped` in `ferryman pool`, and is **skipped**: the pool never rotates or settles onto it. Files are re-read on every check, so a fixed file is back in rotation without a restart. If the current key's file goes bad, the pool moves to the next good key.

### The cap, exactly

ferryman rotates on the exact string **`User rate limit exceeded.`** — case-sensitive. That's the message rclone's drive backend treats as the daily cap and, with `stop_on_upload_limit = true`, makes fatal. The per-request throttle reads `User Rate Limit Exceeded` (different case) and is retried by rclone, not rotated.

Two places watch for it:

- **Transfers** — a job that fails with the cap advances the pool and resubmits ([Transfers](Transfers#what-happens-on-a-run)).
- **The health check** — a cap hit nothing handled (a write through the mount, uploaded by VFS writeback) sits in the process's `lastError`; the periodic check rotates on it. Units with a running transfer are skipped, since the transfer handles its own hits.

### Rotating once, not N times

When eight parallel uploads hit the cap together, the pool must advance once. Every report carries the key it was using (`expected`); if the pool has already moved past that key, the report is a no-op that returns the current key. The same rule holds across hosts: the controller does the advancing for all of them.

A cap hit marks the key exhausted with a timestamp, then picks the **next available key after it, wrapping around** — so a pool is consumed in order rather than always restarting from the top. *Available* means not exhausted and with a good key file. A key becomes available again `quota_window` seconds after it was marked. When every key is exhausted, the pool reports when the earliest frees:

```
pool uploads: every key is exhausted; earliest frees at 2026-10-26 03:14:07
```

When no key is exhausted but every key file is bad, the error says so instead: `pool uploads: no usable key: every key file is bad`.

### Leases

An agent asks the controller for a pool's current key and gets its credentials, the pool's size and its epoch: a **lease**. rclone's `backend set` needs a key *file*, so the agent writes the key to `<paths.state>/controller/keys/<pool>/<client_email>.json` (0600, directory 0700, root-only), and deletes a superseded key as soon as it moves off it.

The lease is kept across restarts on purpose: if the controller is away when the agent starts, its units mount on the cached key ([Controller → Outages](Controller#outages-and-the-cache)). When no unit bound to the agent uses a pool any more, the agent stops following it and deletes its key.

Every agent follows each of its pools' epoch with a long poll (answered within the controller's `watch_timeout`, 30s). A cap hit on any agent is reported to the controller with the key it was using; the pool advances once, and every agent's watch returns the new lease within moments.

### Switching keys live

Rotation calls rclone's `backend/command set` on every ready unit in the pool, pointing `service_account_file` at the new key. The process keeps running: the VFS cache and directory cache survive, a transfer job carries on under the new key, and an upload in flight on the old key fails once and is retried. The unit's runtime `rclone.conf` is rewritten so it keeps saying what the process runs on. A unit that can't be switched is restarted; units not ready at the time pick up the current key when they next start.

### State

Each pool's state is a small JSON file on the controller, at `<state>/pools/<pool>.json` (`/var/lib/ferryman-controller/pools/` by default):

```json
{"current": "sa-02@...", "exhausted": {"sa-01@...": 1792886850.4}, "rotated_at": 1792886850.4, "epoch": 3}
```

`epoch` counts rotations; it's how watchers (and [metrics](Metrics)) notice a change. A reload of the controller's config carries every pool on where it was.

### Inspecting and rotating by hand

```bash
ferryman pool                # on any agent: the pools it leases, as the controller sees them
```
```
uploads (window 86400s, epoch 3)
    sa-01@proj.iam.gserviceaccount.com                                 ok   exhausted, frees 2026-10-26 03:14:07
  * sa-02@proj.iam.gserviceaccount.com                                 ok   available
    sa-03@proj.iam.gserviceaccount.com                                 ok   available
    sa-04@proj.iam.gserviceaccount.com                                 BAD  skipped
```

```bash
ferryman rotate uploads      # move to the next usable key, on every host
```

The [Web UI](Web-UI)'s **Rotate** button does the same on the controller.

A manual rotation is not a cap hit: the key it leaves keeps its quota and stays available, so rotating by hand costs nothing. If no other key is usable, the pool stays where it is and the command fails with `no other usable key; staying on <key>`. On a pool nobody has used yet it moves past the first key, not onto it.

If you rotate because a key really is capped and ferryman missed it, that key comes round again in turn; its next upload hits the cap, which marks it exhausted and moves on.

### Probing exhausted keys

The daily cap is widely reported to *roll*: each upload counts against a key for 24 hours from when it was made, with no fixed reset, so a key that hit the cap often has room again well before its `quota_window` ends. A pool with `probe:` finds out:

```yaml
pools:
  uploads:
    keys_dir: /etc/ferryman/keys
    keys: [sa-01@proj.iam.gserviceaccount.com, sa-02@proj.iam.gserviceaccount.com]
    probe:
      interval: 3600                  # default; at least 300
      size: 1K                        # default
      drive: first                    # default; or rotate
      # drive_id: 0AAAAAAAAAAAAAAAAAA # a specific shared drive; wins over drive
units:
  media-tv: {drive_id: 0AMN8oIdNrZNRUk9PVA, pool: uploads}
```

Probes upload to a shared drive every key in the pool can write to. The controller knows every unit, so it can take one from them:

| Setting | Drive used | Suits |
|---------|-----------|-------|
| `drive: first` (default) | The drive of the first unit on the pool, in config order | Predictability: the same drive every time |
| `drive: rotate` | Each probe the next of the pool's units' drives, in turn | Spreading probe files; keeps working if one drive's permissions change |
| `drive_id: <id>` | That drive, whatever `drive` says | A dedicated scratch drive, kept apart from media |

A probing pool with no `drive_id` and no unit with a drive is refused at load: `pool uploads: probe needs a drive_id, or a unit on the pool with one`.

An hour after a key is marked exhausted, and every hour after that, the controller uploads `size` random bytes with it to `.ferryman-probe/` on that drive (`rclone rcat`, so the controller needs rclone — the image has it), then deletes them:

- **Lands** — the key is available again, at its place in the key order: the pool reaches it when rotation next comes round to it, and the controller raises `probe.recovered`. If the pool had no available key, it moves straight onto this one, every agent's watch picks it up, and `pool.recovered` follows.
- **`User rate limit exceeded.`** — still capped; tried again next interval.
- **Anything else** (no access to the drive, network) — inconclusive: logged and shown, and the key stays exhausted.

`quota_window` still applies: a key whose probes never land frees when it ends, as before.

A probe proves the key has *some* room, not how much. A key back early with little room left can cap again part-way through a large upload; the upload fails once, is retried on the next key, and the key is marked exhausted again.

### Why every pool is shared

The cap belongs to the *identity*, across every host and drive it touches. Two hosts uploading with the same keys from separate state could each think a key is fresh after the other exhausted it. So since 0.3 pools exist only on the controller: one rotation state, leased to every agent, and a cap hit on one host moves them all. When every key is capped the controller raises `pool.exhausted`, and `pool.recovered` once one can upload again ([Notifications](Notifications#events)).

### See Also

- [Controller](Controller) — where pools live, and leases during an outage
- [Transfers](Transfers) — the cap-hit retry loop
- [Security](Security#keys) — where key files live and who can read them
