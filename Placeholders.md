Mount paths and a transfer's `source` and `dest` can contain placeholders, so one config can serve every node and backups can be laid out by date.

### Reference

| Placeholder | Allowed in | Expands to | Example |
|-------------|-----------|------------|---------|
| `{hostname}` | mount path, source, dest | The top-level `hostname:` key, else `$FERRYMAN_HOSTNAME`, else the system hostname | `pve-01` |
| `{transfer}` | source, dest | The transfer's name | `pve-dump` |
| `{unit}` | mount path, source, dest | The unit's name (for a transfer, its unit's) | `backups` |
| `{env:NAME}` | mount path, source, dest | Environment variable `NAME` | `{env:NODE_NAME}` → `talos-w2` |
| `{now:FORMAT}` | dest | The run's start time through [strftime](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-format-codes) | `{now:%Y/%m}` → `2026/10` |
| `{date}` | dest | `YYYY-MM-DD` | `2026-10-25` |
| `{weekday}` | dest | `mon` … `sun`, whatever the locale | `sun` |

The first four are **fixed**: filled in once for the agent's lifetime. The last three are **time** placeholders: filled in once per run, in the host's local time — the same clock the cron `schedule`s use.

```yaml
transfers:
  pve-dump:
    unit: backups
    mode: sync
    source: /mnt/ceph/dumps/{hostname}
    dest: proxmox/{hostname}/{weekday}
  photos-archive:
    unit: archive
    mode: copy
    source: /srv/photos
    dest: photos/{now:%Y/%m}
units:
  archive:
    drive_id: 0AFFFFFFFFFFFFFFFFF
    pool: uploads
    mounts:
      - path: /pool/google/{hostname}/archive   # each node its own path
```

Mount paths and sources are absolute: a placeholder can't make them relative, and `..` is refused.

### Rules checked at config load

- Only the names above; no attribute or index access (`{hostname.upper}`, `{0}`), no conversions (`{hostname!r}`).
- `{env:NAME}` needs a variable name; `{now:FORMAT}` needs a format; the others take no format.
- Time placeholders are not allowed in `source` or mount paths, and `{transfer}` not in mount paths.
- A literal brace is written `{{` / `}}`; a literal `%` inside `{now:...}` is `%%`.

An unset `{env:NAME}` is caught when the agent starts and by `ferryman verify`, not at run time. The same checks expand every mount path and source on the host and apply the [path rules](Units#mount-paths) to the result:

```
[FAIL] transfer dump: {env:NODE_NAME}: $NODE_NAME is not set
```

### Sync and time placeholders

A `sync` into a folder whose name changes every run uploads a full copy each time and never deletes the old ones — against a 750G/day cap. So a `sync` may only use time placeholders that **repeat weekly**: `{weekday}`, or `{now:...}` built only from `%a`, `%A`, `%u` and `%w`. Anything else fails at load:

```
dest 'dumps/{date}': a sync into a folder that changes every run uploads a full copy each
time and never removes the old ones; use {weekday} for rolling copies, or mode: copy for
dated archives
```

`dumps/{hostname}/{weekday}` is the useful pattern: seven rolling mirrors, each overwritten a week later, with no pruning code — at the cost of seven copies' worth of space and upload. `move` and `copy` take any time placeholder.

### One destination per run

The destination is expanded once when a run starts. If a cap hit forces a key rotation and a resubmit, the retry lands in the same folder even if midnight passed in between. The run's result records the `dest` it used; `status` shows what the dest would be right now.

### Claims

On a [coordinator](Coordinator) pool, a transfer's claim covers the directory in front of the first time placeholder: `dumps/{hostname}/{weekday}` claims `dumps/pve-01`; `{date}/x` claims the whole drive. Fixed placeholders are expanded first, so two nodes sharing a `{hostname}` config claim different folders and never conflict.

### Hostnames in containers

In a pod the system hostname is the pod's name, which changes. Set `FERRYMAN_HOSTNAME` from the downward API, or use `{env:NODE_NAME}` directly:

```yaml
env:
  - name: FERRYMAN_HOSTNAME
    valueFrom: {fieldRef: {fieldPath: spec.nodeName}}
```

### See Also

- [Transfers](Transfers) — modes and the sync safety rails
- [Coordinator](Coordinator#transfer-claims) — how claims are compared
- [Examples](Examples) — per-node backups with one config
