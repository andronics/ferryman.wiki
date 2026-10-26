A unit can **serve** its remote over the network: WebDAV, HTTP, FTP(S), SFTP, S3, NFS, DLNA or restic. Each server runs inside the unit's own rclone process (rc `serve/start`), not as a second rclone, so it shares the unit's connection, key and VFS cache with its mounts.

Servers belong to a host, so they're part of a [binding](Units#bindings): `agents.<agent>.units.<unit>.serve`. One unit can be served by one host and only mounted by another.

### Defining a server

```yaml
units:
  media-photos:
    drive_id: 0AEEEEEEEEEEEEEEEEE
    pool: uploads
agents:
  pve-01:
    token_sha256: <sha256 from ferryman token>
    units:
      media-photos:
        serve:
          - type: webdav
            addr: 127.0.0.1:8081            # loopback: a reverse proxy in front
          - type: ftp
            addr: 0.0.0.0:2121              # beyond loopback: auth required
            passive_port: 30000-30099
            user: photos
            pass_file: /etc/ferryman/secrets/photos-ftp
```

| Field | Default | Description |
|-------|---------|-------------|
| `type` | *(required)* | `dlna`, `ftp`, `http`, `nfs`, `restic`, `s3`, `sftp` or `webdav` |
| `addr` | *(required)* | `host:port`. `:8081` listens on every address; IPv6 as `[::1]:8081`. Required because every type's default port would clash between servers. |
| `user` | — | User name; goes with `pass_file`. For `s3`, the access key id. |
| `pass_file` | — | File holding the password (for `s3`, the secret key). Read each time the server starts, so the secret never sits in the config. |
| `htpasswd` | — | An htpasswd file, instead of `user`/`pass_file`. `http`, `webdav` and `restic` only. |
| `cert`, `key` | — | TLS certificate and key, together. `ftp`, `http`, `restic`, `s3` and `webdav` only. See [TLS and FTPS](#tls-and-ftps). |
| `host_key` | — | `sftp` only: the SSH host key file. Unset, rclone makes one and keeps it in the unit's cache dir. |
| `passive_port` | — | FTP's passive data port range, e.g. `30000-30099`. Required for `ftp`, refused for anything else. |
| `allow_unauthenticated` | `false` | Allow a server without auth on an address beyond loopback. See [Authentication](#authentication). |
| `options` | `{}` | Passed to rclone's `serve/start` as-is — see [Options](#options). |

The files live on the agent's host, so the agent checks them each time it gets a [slice](Controller#slices) (rejecting one that fails), and `ferryman verify` does too: every `pass_file`, `htpasswd`, `cert`, `key` and `host_key` must exist, and `pass_file`, `key` and `host_key` must not be readable by everyone.

### Authentication

| Type | Auth ferryman can configure |
|------|----------------------------|
| `http`, `webdav`, `restic` | `user` + `pass_file`, or `htpasswd` |
| `ftp` | `user` + `pass_file` |
| `s3` | `user` + `pass_file`: the access key id and secret key |
| `sftp` | `user` + `pass_file`, or `options: {authorized_keys: <file>}` |
| `nfs`, `dlna` | None: rclone has no auth for these. `user` or `htpasswd` on them is a load error. |

A server on an address **beyond loopback without auth is refused when the controller loads its config**:

```
ftp serve on 0.0.0.0:2121 is reachable beyond this host without authentication: add user +
pass_file (or htpasswd), bind it to 127.0.0.1, or set allow_unauthenticated: true
```

Loopback means `localhost`, `127.0.0.0/8` or `::1`. Any other host name counts as beyond loopback, since it could resolve anywhere. `nfs` and `dlna` can only be reached from other hosts with `allow_unauthenticated: true`. An unauthenticated `sftp` server is started with rclone's `no_auth`, which it otherwise refuses to start without.

### TLS and FTPS

With `cert` and `key`, `http`, `webdav`, `restic` and `s3` speak HTTPS. `ftp` becomes **implicit FTPS**: TLS from the first byte, so clients connect with `ftps://`. Explicit FTPS (a plain connection upgraded with `AUTH TLS`) is not supported. `sftp` uses SSH and `nfs`/`dlna` have no TLS, so `cert`/`key` on them is a load error.

Without `cert`/`key`, a server speaks plain HTTP or FTP: passwords cross the network in the clear. Bind such a server to `127.0.0.1` behind a TLS-terminating proxy, or give it a certificate.

### FTP passive ports

Every `ftp` server needs its own `passive_port` range for data connections, and clients must be able to reach it as well as `addr`. Behind NAT, tell rclone the address to advertise with `options: {public_ip: ...}`:

```yaml
agents:
  pve-01:
    token_sha256: <sha256 from ferryman token>
    units:
      media-photos:
        serve:
          - type: ftp
            addr: :2121
            passive_port: 30000-30099
            user: photos
            pass_file: /etc/ferryman/secrets/photos-ftp
            cert: /etc/ferryman/tls/photos.crt     # implicit FTPS: ftps://host:2121
            key: /etc/ferryman/tls/photos.key
            options:
              public_ip: 203.0.113.10
units:
  media-photos: {drive_id: 0AEEEEEEEEEEEEEEEEE, pool: uploads}
```

### Ports

Two servers on one port make rclone panic with a nil pointer rather than report "address in use", so overlaps are refused, **across all of an agent's bindings**: the same port on the same host, or on a wildcard host (`:port`, `0.0.0.0`, `[::]`) against any host, including every port of an FTP passive range. The controller checks each agent's servers when it loads its config; servers on different agents never clash. The agent's own `api.listen` lives in its `agent.yaml`, which the controller can't see, so the agent checks against it when it applies a slice and rejects one that clashes.

```
unit media-photos's ftp serve (0.0.0.0:30050-30050) overlaps unit media-tv's ftp serve's (0.0.0.0:30000-30099)
```

Ports used by something other than ferryman can't be checked in advance. Before each start ferryman test-binds the port, so a clash fails that server with `127.0.0.1:8081 is not available (Address already in use)` instead of a panic.

### Options

`options` go to `serve/start` unchanged: rclone's flag names for that serve type, with `_` for `-` (`--public-ip` is `public_ip`, `--authorized-keys` is `authorized_keys`). Values may be strings, numbers, booleans or lists of strings.

Some keys are refused:

- **VFS settings** — anything starting `vfs_`, plus `buffer_size`, `read_only`, `uid`, `gid`, `umask`, `dir_perms`, `file_perms`, `link_perms`, `dir_cache_time`, `poll_interval`, `no_modtime`, `no_seek`, `no_checksum`, `links`, `case_insensitive`, `attr_timeout`. A server with VFS options of its own would get its own VFS: a second cache on the unit's cache directory, and rc `vfs/*` calls (the [warm-up](Units#warm-up)) would fail as ambiguous. Set these on the unit or its binding instead.
- **Serve fields** — `fs`, `type`, `addr`, `user`, `pass`, `htpasswd`, `cert`, `key`, `passive_port`, `auth_key`: use the fields above.

### Sharing the unit's process

A server is one more user of the unit's VFS:

- **One cache.** A file written over WebDAV shows through the unit's mounts at once, and the other way round.
- **The unit's settings.** The [read settings](Units#read-settings), `uid`/`gid` and `cache_max_size` apply to its servers like to its mounts. `nfs` needs `vfs_cache_mode` `writes` or `full`; with less, rclone would serve it read-only, so the controller refuses it at load.
- **Rotation, tuning and throttling.** A [key rotation](Key-Pools-and-Rotation) or applied [tuning profile](Upload-Tuning) switches the server along with the mounts and transfers, and `ferryman throttle` limits the whole process.
- **Read-only.** If the unit's process runs with `--read-only` (every mount `read_only`), its servers are read-only too.

### Serving without a mount

A unit with no `mounts` can serve, with no FUSE involved: Drive over WebDAV or FTP on a host or container without `/dev/fuse`.

```yaml
units:
  photos:
    drive_id: 0AEEEEEEEEEEEEEEEEE
    pool: uploads
    vfs_cache_mode: full
agents:
  nas-01:
    token_sha256: <sha256 from ferryman token>
    units:
      photos:
        serve:
          - type: webdav
            addr: 127.0.0.1:8081
            htpasswd: /etc/ferryman/secrets/photos.htpasswd
```

Such a unit's process is an `rclone rcd`, which takes no VFS flags. Before starting the first server, ferryman sets the unit's read settings, `uid`/`gid` and cache size as the process's VFS defaults (`options/set`), so its servers behave as they would beside a mount. The warm-up runs for it too.

### Health and shutdown

- **Start.** Servers start once the unit's mounts are up. A server that fails to start doesn't stop the unit: it shows `failed: <why>` in status and raises `serve.lost`.
- **Health check.** Every `health.interval`, ferryman asks rclone which servers it runs (`serve/list`) and starts any configured one that's missing, in place: the mounts, transfers and caches carry on. That raises `serve.lost`, then `serve.recovered` once it runs again. See [Notifications](Notifications).
- **Stop.** Servers are stopped first (`serve/stopall`), before any mount comes off.
- **Status.** `ferryman status` has a SERVE section; `/v1/status` lists each unit's `serves` with `type`, `addr` and `state` (`running`, `down` or `failed: ...`); the `ferryman_unit_serve_up` metric is 1 per running server. The [Web UI](Web-UI) shows each server under its unit.

```
SERVE    ADDRESS                                 UNIT                     STATE
webdav   127.0.0.1:8081                          media-photos             running
ftp      0.0.0.0:2121                            media-photos             running
```

### Security notes

- Every server opens a TCP port into a drive whose key can read and write all of it. Keep servers on `127.0.0.1` unless they have to be reached from elsewhere, and firewall what isn't.
- Plain `ftp`, `http` and `webdav` send passwords in the clear: use `cert`/`key`, or a TLS proxy in front of a loopback server.
- `pass_file` and `key` should be mode 0600 and owned by root; `verify` fails if they're readable by everyone.
- `nfs` and `dlna` have no auth at all. With `allow_unauthenticated: true`, anyone who can reach the port can use the drive.

More in [Security](Security#servers).

### Examples

**WebDAV for a reverse proxy, and DLNA for the LAN, beside a mount:**

```yaml
units:
  media-tv: {drive_id: 0AMN8oIdNrZNRUk9PVA, pool: uploads}
agents:
  pve-01:
    token_sha256: <sha256 from ferryman token>
    units:
      media-tv:
        mounts:
          - path: /pool/google/media/tv
        serve:
          - type: webdav
            addr: 127.0.0.1:8081           # Traefik in front does TLS and auth
          - type: dlna
            addr: :7879
            allow_unauthenticated: true     # anyone on the LAN may browse
```

**S3 for tools that speak it:**

```yaml
units:
  archive: {drive_id: 0AFFFFFFFFFFFFFFFFF, pool: uploads}
agents:
  nas-01:
    token_sha256: <sha256 from ferryman token>
    units:
      archive:
        serve:
          - type: s3
            addr: 10.0.100.5:9000
            user: AKFERRYMAN                # access key id
            pass_file: /etc/ferryman/secrets/archive-s3   # secret key
            cert: /etc/ferryman/tls/archive.crt
            key: /etc/ferryman/tls/archive.key
```

**SFTP with keys, and a restic repository:**

```yaml
units:
  backups: {drive_id: 0ACZjQ8dkr0XEUk9PVA, pool: uploads}
agents:
  nas-01:
    token_sha256: <sha256 from ferryman token>
    units:
      backups:
        serve:
          - type: sftp
            addr: :2022
            options:
              authorized_keys: /etc/ferryman/secrets/sftp_authorized_keys
          - type: restic
            addr: 127.0.0.1:8000
            htpasswd: /etc/ferryman/secrets/restic.htpasswd
```

### See Also

- [Units](Units) — units, bindings, mounts, read settings and the unit's process
- [Security](Security#servers) — what each server exposes
- [Health and Supervision](Health-and-Supervision) — the health check that restarts servers
- [Deployment](Deployment) — ports in containers
