Complete configs for the common setups. Each loads as-is (`ferryman -c FILE verify`) once you fill in your own drive ids, key names and token hashes.

### Media server: mounts plus staged uploads

The workstation pattern `remote` was built for: several shared drives mounted for media apps, with downloads staged locally and moved up every few hours.

```yaml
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
  media-tv:
    drive_id: 0AMN8oIdNrZNRUk9PVA
    pool: uploads
    cache_max_size: 150G
    mounts:
      - path: /pool/google/media/tv
      - path: /srv/emby/tv
        read_only: true               # Emby gets a path it can't write to
  media-movies:
    drive_id: 0AEbxk2Vfh8qZUk9PVA
    pool: uploads
    cache_max_size: 150G
    mounts:
      - path: /pool/google/media/movies
      - path: /srv/emby/movies
        read_only: true
  media-audiobooks:
    drive_id: 0AF3hT9Zp1nUuUk9PVA
    pool: uploads
    mounts:
      - path: /pool/google/media/audiobooks
transfers:
  media-tv:     {unit: media-tv, source: /pool/staging/tv, schedule: "0 */4 * * *", min_age: 5m}
  media-movies: {unit: media-movies, source: /pool/staging/movies, schedule: "15 */4 * * *", min_age: 5m}
notify:
  mail: {to: [ops@example.org]}
```

- Emby reads `/srv/emby/*`: read-only binds of the same mounts, sharing their cache, so a read through either path is cached for both. Binds need the agent to run as root, and `/pool/google/media` and `/srv/emby` must exist (ferryman creates only the last directory).
- Sonarr/Radarr import into `/pool/staging/*` (or a mergerfs union of staging and the writable mount).
- Audiobooks are mount-only: no transfer.
- Staggered schedules keep the two moves from competing for the uplink.

### Proxmox backups on every node

One config deployed to every node; each node mirrors its own dump directory into its own folder, with a week of rolling copies.

```yaml
pools:
  backups:
    keys_dir: /etc/ferryman/keys
    keys: [proxmox-backups@proj.iam.gserviceaccount.com]
units:
  backups:
    drive_id: 0ACZjQ8dkr0XEUk9PVA
    pool: backups                     # no mounts: nothing browses it, an rclone rcd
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
pools:
  uploads: {coordinator: true}
units:
  backups: {drive_id: 0ACZjQ8dkr0XEUk9PVA, pool: uploads}   # no mounts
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
  url: http://ferryman-coordinator:8470   # the coordinator's Service
  token_file: /run/secrets/ferryman/token # this node's token, copied in by the init container
paths:
  cache: /var/cache/ferryman         # a hostPath on the node's fast disk
api:
  listen: {host: 0.0.0.0, port: 8470}
notify:
  webhook: {url: http://alert-relay.monitoring.svc:8080/ferryman}
pools:
  uploads: {coordinator: true}
units:
  media-tv:
    drive_id: 0AMN8oIdNrZNRUk9PVA
    pool: uploads
    mounts:
      - path: /var/lib/drive/media-tv      # under the Bidirectional hostPath /var/lib/drive
  media-movies:
    drive_id: 0AEbxk2Vfh8qZUk9PVA
    pool: uploads
    mounts:
      - path: /var/lib/drive/media-movies
```

This is `contrib/k8s/agent/config.yaml` with a second unit. Mount paths go under `/var/lib/drive`, the DaemonSet's Bidirectional hostPath, never under `/var/lib/ferryman` (`paths.state`); the media apps mount `/var/lib/drive` with `HostToContainer`. See [Deployment → Talos](Deployment#talos--kubernetes).

### Serving a drive without FUSE

A photo library shared over WebDAV to a reverse proxy and over FTPS to the LAN, from a host with no `/dev/fuse`:

```yaml
pools:
  uploads:
    keys_dir: /etc/ferryman/keys
    keys: [sa-01@proj.iam.gserviceaccount.com, sa-02@proj.iam.gserviceaccount.com]
units:
  photos:
    drive_id: 0AEEEEEEEEEEEEEEEEE
    pool: uploads
    cache_max_size: 50G
    buffer_size: "0"                   # thumbnails: many small reads
    vfs_read_chunk_size: 4M
    serve:
      - type: webdav
        addr: 127.0.0.1:8081           # Traefik in front does TLS and auth
      - type: ftp
        addr: :2121
        passive_port: 30000-30099
        user: photos
        pass_file: /etc/ferryman/secrets/photos-ftp       # 0600
        cert: /etc/ferryman/tls/photos.crt                # implicit FTPS: ftps://
        key: /etc/ferryman/tls/photos.key
transfers:
  photos-upload:
    unit: photos
    source: /srv/staging/photos
    schedule: "*/30 * * * *"
    min_age: 10m
```

- The unit has no mounts, so its process is an `rclone rcd`; ferryman gives it the unit's read settings and cache size before starting the servers.
- Both servers and the upload share one cache and one key: a file uploaded from staging shows over WebDAV and FTP at once.
- The FTP server is reachable beyond loopback, so it must have `user` + `pass_file`; the WebDAV server needs none on `127.0.0.1`. See [Serving](Serving).

### See Also

- [Units](Units), [Serving](Serving), [Transfers](Transfers) and [Placeholders](Placeholders) — every option used above
- [In-Depth Configuration](In-Depth-Configuration) — the full reference
