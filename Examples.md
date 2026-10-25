Complete configs for the common setups. Each loads as-is (`ferryman -c FILE verify`) once you fill in your own drive ids, key names and token hashes.

### Media server: mounts plus staged uploads

The workstation pattern `remote` was built for: several shared drives mounted for media apps, with downloads staged locally and moved up every few hours.

```yaml
roots:
  local: /pool/local
  remote: /pool/remote
defaults:
  uid: 1000
  gid: 984
  cache_max_size: 10G
  dir_mode: 0775
pools:
  uploads:
    keys_dir: /etc/ferryman/keys
    keys:
      - sa-01@proj.iam.gserviceaccount.com
      - sa-02@proj.iam.gserviceaccount.com
      - sa-03@proj.iam.gserviceaccount.com
units:
  media-tv:     {drive_id: 0AMN8oIdNrZNRUk9PVA, mountpoint: media/tv, pool: uploads, cache_max_size: 150G}
  media-movies: {drive_id: 0AEbxk2Vfh8qZUk9PVA, mountpoint: media/movies, pool: uploads, cache_max_size: 150G}
  media-audiobooks: {drive_id: 0AF3hT9Zp1nUuUk9PVA, mountpoint: media/audiobooks, pool: uploads}
transfers:
  media-tv:     {unit: media-tv, schedule: "0 */4 * * *", min_age: 5m}
  media-movies: {unit: media-movies, schedule: "15 */4 * * *", min_age: 5m}
notify:
  mail: {to: [ops@example.org]}
```

- Emby reads `/pool/remote/media/*`; Sonarr/Radarr import into `/pool/local/media/*` (or a mergerfs union of the two).
- Audiobooks are mount-only: no transfer.
- Staggered schedules keep the two moves from competing for the uplink.

### Proxmox backups on every node

One config deployed to every node; each node mirrors its own dump directory into its own folder, with a week of rolling copies.

```yaml
roots:
  local: /var/lib/ferryman/local
  remote: /var/lib/ferryman/remote
pools:
  backups:
    keys_dir: /etc/ferryman/keys
    keys: [proxmox-backups@proj.iam.gserviceaccount.com]
units:
  backups:
    drive_id: 0ACZjQ8dkr0XEUk9PVA
    mountpoint: backups
    pool: backups
    mount: false                      # nothing browses it: an rclone rcd
transfers:
  pve-dump:
    unit: backups
    mode: sync
    source: /var/lib/vz/dump
    dest: proxmox/{hostname}/{weekday}
    exclude: ["*.tmp", "*.dat", "*.log"]
    min_age: 10m
    max_delete: 50
    schedule: "30 4 * * *"            # after the vzdump window
  pve-etc:
    unit: backups
    mode: copy
    source: /etc/pve
    dest: proxmox/{hostname}/etc/{now:%Y-%m}
    schedule: "0 5 1 * *"
api:
  listen: {host: 0.0.0.0, port: 9470}
```

- `{weekday}` gives seven rolling mirrors per node with no pruning; a date-based sync would be rejected ([why](Placeholders#sync-and-time-placeholders)).
- An empty `/var/lib/vz/dump` (a failed mount, a wiped directory) is refused rather than mirrored.
- The monthly `/etc/pve` copy keeps every month: `copy` may use any time placeholder.

### Several hosts sharing keys through a coordinator

**Coordinator** (next to Traefik):

```yaml
listen: {host: 127.0.0.1, port: 8470, forwarded_allow_ips: 127.0.0.1}
state: /var/lib/ferryman-coordinator
ui: {enabled: true}
pools:
  uploads:
    keys_dir: /etc/ferryman/keys
    keys:
      - sa-01@proj.iam.gserviceaccount.com
      - sa-02@proj.iam.gserviceaccount.com
      - sa-03@proj.iam.gserviceaccount.com
agents:
  pve-node-01: {token_sha256: <sha256 from ferryman token>, pools: [uploads]}
  pve-node-02: {token_sha256: <sha256 from ferryman token>, pools: [uploads]}
```

**Every agent:**

```yaml
coordinator:
  url: https://ferryman.example.org
  token_file: /etc/ferryman/token
roots: {local: /var/lib/ferryman/local, remote: /var/lib/ferryman/remote}
pools:
  uploads: {coordinator: true}
units:
  backups: {drive_id: 0ACZjQ8dkr0XEUk9PVA, mountpoint: backups, pool: uploads, mount: false}
transfers:
  pve-dump:
    unit: backups
    mode: sync
    source: /var/lib/vz/dump
    dest: proxmox/{hostname}/{weekday}
    schedule: "30 4 * * *"
```

- A cap hit on either node rotates the pool once and moves both.
- Claims: `proxmox/pve-node-01` and `proxmox/pve-node-02` don't overlap, so both syncs are granted. A third node misconfigured with `dest: proxmox` would be refused — it would delete the others' backups.
- No key file lives on the nodes; leases sit in `/run/ferryman/keys` and vanish on shutdown.

### Talos: mounts for the cluster's media apps

```yaml
hostname: null                       # FERRYMAN_HOSTNAME comes from spec.nodeName
coordinator:
  url: https://ferryman.example.org
  token_file: /etc/ferryman/token    # a Secret mounted read-only
paths:
  cache: /var/cache/ferryman         # a hostPath on the node's fast disk
roots:
  local: /var/lib/ferryman/local
  remote: /var/lib/ferryman/remote   # hostPath, Bidirectional propagation
api:
  listen: {host: 0.0.0.0, port: 9470}
notify:
  webhook: {url: http://alert-relay.monitoring.svc:8080/ferryman}
pools:
  uploads: {coordinator: true}
units:
  media-tv:     {drive_id: 0AMN8oIdNrZNRUk9PVA, mountpoint: media/tv, pool: uploads}
  media-movies: {drive_id: 0AEbxk2Vfh8qZUk9PVA, mountpoint: media/movies, pool: uploads}
```

See [Deployment → Talos](Deployment#talos--kubernetes) for the pod shape.

### See Also

- [Transfers](Transfers) and [Placeholders](Placeholders) — every option used above
- [In-Depth Configuration](In-Depth-Configuration) — the full reference
