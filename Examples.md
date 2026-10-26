Complete configs for the common setups. Each is a controller config (`/etc/ferryman/controller.yaml`) that loads as-is once you fill in your own drive ids, key names and token hashes (`ferryman token` makes a token and its hash); every host then needs only its own `agent.yaml` pointing at the controller. See [Controller](Controller#the-config-model) for units, bindings and how they combine.

The agent's file is the same shape everywhere:

```yaml
# /etc/ferryman/agent.yaml
controller:
  url: https://ferryman.example.org      # Traefik in front of the controller
  token_file: /etc/ferryman/token        # this host's token; its sha256 is in controller.yaml
```

### Media server: mounts plus staged uploads

The workstation pattern `remote` was built for: several shared drives mounted for media apps, with downloads staged locally and moved up every few hours. One host, `media-01`.

```yaml
pools:
  uploads:
    keys_dir: /etc/ferryman/keys
    keys:
      - sa-01@proj.iam.gserviceaccount.com
      - sa-02@proj.iam.gserviceaccount.com
      - sa-03@proj.iam.gserviceaccount.com
units:
  media-tv:     {drive_id: 0AMN8oIdNrZNRUk9PVA, pool: uploads}
  media-movies: {drive_id: 0AEbxk2Vfh8qZUk9PVA, pool: uploads}
  media-audiobooks: {drive_id: 0AF3hT9Zp1nUuUk9PVA, pool: uploads}
agents:
  media-01:
    token_sha256: <sha256 from ferryman token>
    defaults:                         # this host's own
      uid: 1000
      gid: 984
      cache_max_size: 10G
      dir_mode: 0775
    units:
      media-tv:
        cache_max_size: 150G
        mounts:
          - path: /pool/google/media/tv
          - path: /srv/emby/tv
            read_only: true           # Emby gets a path it can't write to
      media-movies:
        cache_max_size: 150G
        mounts:
          - path: /pool/google/media/movies
          - path: /srv/emby/movies
            read_only: true
      media-audiobooks:
        mounts:
          - path: /pool/google/media/audiobooks
    transfers:
      media-tv:     {unit: media-tv, source: /pool/staging/tv, schedule: "0 */4 * * *", min_age: 5m}
      media-movies: {unit: media-movies, source: /pool/staging/movies, schedule: "15 */4 * * *", min_age: 5m}
notify:
  channels:
    ops:
      smtp: {host: smtp.example.org, from: ferryman@example.org, to: [ops@example.org]}
```

- Emby reads `/srv/emby/*`: read-only binds of the same mounts, sharing their cache, so a read through either path is cached for both. Binds need the agent to run as root, and `/pool/google/media` and `/srv/emby` must exist (ferryman creates only the last directory).
- Sonarr/Radarr import into `/pool/staging/*` (or a mergerfs union of staging and the writable mount).
- Audiobooks are mount-only: no transfer.
- Staggered schedules keep the two moves from competing for the uplink.
- With no `rules`, the default rule mails every warning and error once, as 0.2 did ([Notifications](Notifications#rules)).

### Proxmox backups on every node

Every node mirrors its own dump directory into its own folder, with a week of rolling copies. The nodes are alike, so they share one agent entry through a YAML anchor and differ only in their token.

```yaml
pools:
  backups:
    keys_dir: /etc/ferryman/keys
    keys: [proxmox-backups@proj.iam.gserviceaccount.com]
units:
  backups:
    drive_id: 0ACZjQ8dkr0XEUk9PVA
    pool: backups
agents:
  pve-01: &node
    token_sha256: <sha256 of pve-01's token>
    units:
      backups: {}                     # no mounts: nothing browses it, an rclone rcd
    transfers:
      pve-dump:
        unit: backups
        mode: sync
        source: /var/lib/vz/dump
        dest: proxmox/{hostname}/dump/{weekday}
        exclude: ["*.tmp", "*.dat", "*.log"]
        min_age: 10m
        max_delete: 50
        schedule: "30 4 * * *"        # after the vzdump window
      pve-etc:
        unit: backups
        mode: copy
        source: /etc/pve
        dest: proxmox/{hostname}/etc/{now:%Y-%m}
        schedule: "0 5 1 * *"
  pve-02: {<<: *node, token_sha256: <sha256 of pve-02's token>}
  pve-03: {<<: *node, token_sha256: <sha256 of pve-03's token>}
```

- `{weekday}` gives seven rolling mirrors per node with no pruning; a date-based sync would be rejected ([why](Placeholders#sync-and-time-placeholders)).
- Each node expands `{hostname}` to its own name, so the three syncs land in `proxmox/pve-01/dump`, `proxmox/pve-02/dump` and `proxmox/pve-03/dump`. The controller checks that when it loads the config, taking each agent's name as its `{hostname}`: name the agents after the nodes. A node configured with `dest: proxmox` would be refused, since its sync would delete the others' backups ([Controller](Controller#overlapping-syncs)).
- An empty `/var/lib/vz/dump` (a failed mount, a wiped directory) is refused rather than mirrored.
- The monthly `/etc/pve` copy keeps every month: `copy` may use any time placeholder. The dumps get a folder of their own (`dump/`) for it: the controller cuts a sync's destination at its first time placeholder, so a sync into `proxmox/{hostname}/{weekday}` would count as owning all of `proxmox/{hostname}`, and the copy beside it would be refused.
- For metrics, give each node's `agent.yaml` an `api: {listen: {host: 0.0.0.0, port: 9470}}`.

### One drive, bound differently on several hosts

A Proxmox host mounts and serves `media-tv` and uploads to it; an Emby container mounts the same drive read-only as its own user. The unit is written once; each agent's binding says how that host runs it. A cap hit on either host rotates the shared pool once and moves both.

```yaml
pools:
  uploads:
    keys_dir: /etc/ferryman/keys
    keys:
      - sa-01@proj.iam.gserviceaccount.com
      - sa-02@proj.iam.gserviceaccount.com
      - sa-03@proj.iam.gserviceaccount.com
    probe: {interval: 3600}           # return exhausted keys early (drive: the first unit's)
units:
  media-tv:
    drive_id: 0AMN8oIdNrZNRUk9PVA
    pool: uploads
    vfs_read_chunk_size: 128M         # the unit's read policy, on every host
agents:
  pve-01:
    token_sha256: <sha256 of pve-01's token>
    defaults: {cache_max_size: 50G, cache_min_free_space: 200G}
    units:
      media-tv:
        mounts:
          - path: /pool/google/media/tv
        serve:
          - {type: webdav, addr: "127.0.0.1:8081"}   # Traefik in front does TLS and auth
    transfers:
      tv-uploads: {unit: media-tv, source: /pool/incoming/tv, schedule: "*/15 * * * *", min_age: 5m}
  emby-01:
    token_sha256: <sha256 of emby-01's token>
    units:
      media-tv:
        mounts:
          - path: /media/tv
            read_only: true
        uid: 1001                     # Emby's user, in its container
        gid: 1001
        buffer_size: 64M              # this host only: over the unit's read policy
```

- `pve-01`'s host defaults raise every one of its units' cache; a binding's `cache_max_size` would win over them.
- `emby-01`'s `buffer_size` overrides the unit for that host alone. An agent's `defaults` can't do that: only a binding changes a unit's read policy ([Controller](Controller#precedence)).
- No key file lives on either host's config: each agent leases the current key from the controller and caches it, root-only, in its state directory.
- Adding a third host is an entry under `agents`; the controller reloads and the other agents are untouched.

### Talos: mounts for the cluster's media apps

This is `contrib/k8s/controller/controller.yaml` with a second unit. Every node runs the agent from the same `agent/agent.yaml`:

```yaml
controller:
  url: http://ferryman-controller:8470    # the controller's Service
  token_file: /run/secrets/ferryman/token # this node's token, copied in by the init container
api:
  listen: {host: 0.0.0.0, port: 8470}     # /readyz and /healthz for the pod's probes
```

```yaml
listen: {host: 0.0.0.0, port: 8470, forwarded_allow_ips: "*"}
state: /var/lib/ferryman-controller
pools:
  uploads:
    keys_dir: /etc/ferryman-keys          # the ferryman-keys Secret
    keys:
      - sa-01@proj.iam.gserviceaccount.com
      - sa-02@proj.iam.gserviceaccount.com
units:
  media-tv:     {drive_id: 0AMN8oIdNrZNRUk9PVA, pool: uploads}
  media-movies: {drive_id: 0AEbxk2Vfh8qZUk9PVA, pool: uploads}
agents:
  talos-01: &node
    token_sha256: <sha256 of talos-01's token>
    defaults: {uid: 1000, gid: 1000}      # the media apps' user
    units:
      media-tv:
        mounts: [{path: /var/lib/drive/media-tv}]       # under the Bidirectional hostPath
      media-movies:
        mounts: [{path: /var/lib/drive/media-movies}]
  talos-02: {<<: *node, token_sha256: <sha256 of talos-02's token>}
  talos-03: {<<: *node, token_sha256: <sha256 of talos-03's token>}
notify:
  channels:
    ops:
      webhook: {url: http://alert-relay.monitoring.svc:8080/ferryman}
```

Mount paths go under `/var/lib/drive`, the DaemonSet's Bidirectional hostPath, never under `/var/lib/ferryman` (`paths.state`); the media apps mount `/var/lib/drive` with `HostToContainer`. `{hostname}` on each node is its node name (`FERRYMAN_HOSTNAME` from `spec.nodeName`). See [Deployment → Talos](Deployment#talos--kubernetes).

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
    buffer_size: "0"                   # thumbnails: many small reads
    vfs_read_chunk_size: 4M
agents:
  nas-01:
    token_sha256: <sha256 from ferryman token>
    units:
      photos:
        cache_max_size: 50G
        serve:
          - type: webdav
            addr: 127.0.0.1:8081           # Traefik in front does TLS and auth
          - type: ftp
            addr: :2121
            passive_port: 30000-30099
            user: photos
            pass_file: /etc/ferryman/secrets/photos-ftp       # 0600, on nas-01
            cert: /etc/ferryman/tls/photos.crt                # implicit FTPS: ftps://
            key: /etc/ferryman/tls/photos.key
    transfers:
      photos-upload:
        unit: photos
        source: /srv/staging/photos
        schedule: "*/30 * * * *"
        min_age: 10m
```

- The binding has no mounts, so the unit's process is an `rclone rcd`; ferryman gives it the unit's read settings and cache size before starting the servers.
- Both servers and the upload share one cache and one key: a file uploaded from staging shows over WebDAV and FTP at once.
- The FTP server is reachable beyond loopback, so it must have `user` + `pass_file`; the WebDAV server needs none on `127.0.0.1`. The secret files are paths on `nas-01`, checked there when it applies the config. See [Serving](Serving).

### Notifications by rule

Added to any of the configs above: mail for anything that fails repeatedly or everywhere, a webhook for silent agents.

```yaml
notify:
  batch: 60
  repeat: 6h
  channels:
    ops:
      smtp:
        host: smtp.example.org
        port: 587
        user: ferryman
        pass_file: /etc/ferryman/smtp.pass
        from: ferryman@example.org
        to: [ops@example.org]
    ha:
      webhook: {url: https://ha.example.org/api/webhook/ferryman}
  rules:
    - name: errors                    # every error, once, then every `repeat`
      match: {severity: error}
      send: [ops]
    - name: crash-loop                # 3 failures of one unit on one agent in 15 minutes
      match: {kind: unit.failed}
      when: {count: 3, within: 15m, per: [agent, subject]}
      send: [ops, ha]
    - name: down-everywhere           # every agent bound to the unit failed it
      match: {kind: unit.failed}
      when: {agents: all-bound, within: 5m}
      send: [ha]
    - name: quiet-agent
      match: {kind: agent.silent, agent: controller}
      send: [ha]
```

See [Notifications](Notifications) for what each part does.

### See Also

- [Controller](Controller) — units, bindings, precedence and live apply
- [Units](Units), [Serving](Serving), [Transfers](Transfers) and [Placeholders](Placeholders) — every option used above
- [In-Depth Configuration](In-Depth-Configuration) — the full reference
