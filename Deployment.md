ferryman runs two ways: from a venv under systemd, or from the [Docker image](#docker) (`ghcr.io/andronics/ferryman`), which bundles Python, a pinned rclone and FUSE. Either way it needs Linux, FUSE for mounts, and writable runtime/cache/state directories. This page covers both, and what's known about Proxmox and Talos. No Kubernetes manifests ship.

| Way | Good for |
|-----|----------|
| [Venv under systemd](#install-into-a-venv) | A host or LXC you manage: Proxmox nodes, a NAS. The most tested path. |
| [Docker / Compose](#docker) | Hosts that already run containers; no Python or rclone to install. |
| [Talos / Kubernetes](#talos--kubernetes) | A privileged DaemonSet with the same image. |

### Requirements

| Need | Why |
|------|-----|
| rclone ≥ 1.75 | Distribution packages are far older (Debian: 1.60). Install the upstream binary and pin it. The image ships one. |
| FUSE 3 (`/dev/fuse`, `fusermount3`) | Units with mounts (not needed for units that only transfer or [serve](Serving)) |
| Root (or `CAP_SYS_ADMIN` + `/dev/fuse`) | Mounting; the kernel bind mounts behind `read_only` mounts (root only); creating mount directories |
| `stat`, `fusermount3`/`umount`, `mount` on `PATH` | Health probes, stale-mount cleanup, read-only binds |
| A tmpfs `paths.runtime` | Sockets and leased keys; `/run/ferryman` by default |

The image has everything in the table but the root and `/dev/fuse`, which the container gets from `privileged: true`.

### Install into a venv

From a checkout, using the lock file:

```bash
# Where uv puts a Python it downloads (e.g. on Debian 12, whose 3.11 is too
# old); outside /root, so the sandboxed coordinator unit can reach it.
export UV_PYTHON_INSTALL_DIR=/opt/uv-python
uv venv --python ">=3.13" /opt/ferryman
uv export --frozen --no-dev --no-emit-project -o /tmp/ferryman-requirements.txt
uv pip install --python /opt/ferryman/bin/python -r /tmp/ferryman-requirements.txt .
ln -s /opt/ferryman/bin/ferryman /usr/local/bin/ferryman
```

Upgrade by pulling and re-running the last two commands, then `systemctl restart ferryman`.

### The agent under systemd

`contrib/ferryman.service`:

```ini
[Unit]
Description=ferryman: Google Drive mounts and local->Drive moves (rclone)
Wants=network-online.target
After=network-online.target
# The filesystems holding your mount paths' parents, transfer sources and
# paths.cache must be mounted first: list them here.
#RequiresMountsFor=/pool/google /pool/ceph /var/cache/ferryman

[Service]
Type=notify
NotifyAccess=main
ExecStart=/usr/local/bin/ferryman -c /etc/ferryman/config.yaml agent
WatchdogSec=120
Restart=on-failure
RestartSec=10
TimeoutStopSec=90

[Install]
WantedBy=multi-user.target
```

```bash
install -Dm644 contrib/ferryman.service /etc/systemd/system/ferryman.service
# Set RequiresMountsFor= to the filesystems holding mount parents, sources and paths.cache.
ferryman -c /etc/ferryman/config.yaml verify
systemctl daemon-reload && systemctl enable --now ferryman
journalctl -u ferryman -f
```

- **`Type=notify`**: the agent sends `READY=1` once its socket is up and units are launched (they finish mounting in the background), `STOPPING=1` on shutdown, `WATCHDOG=1` at half of `WatchdogSec`.
- **`RequiresMountsFor=`**: list every filesystem that holds a mount path's parent, a transfer source or `paths.cache` (a ZFS pool, Ceph). The agent must wait for them — otherwise it would mount onto, move from, and cache onto the empty directory underneath. A missing parent fails the mount rather than being created, since ferryman makes only a mount's last directory.
- **`TimeoutStopSec=90`**: units unmount in parallel; a busy mount is detached lazily.
- **No sandboxing.** `ProtectSystem=` and friends are untested with FUSE, bind mounts and absolute mount paths anywhere on the host.
- **Timezone.** Cron schedules and time [placeholders](Placeholders) use the host's local time; a UTC container shifts them by the host's offset.
- **Servers open ports.** Each [server](Serving) listens on its `addr` (and an FTP server on its `passive_port` range too). Open in the host firewall only what clients need; the [Security](Security#servers) page has the auth rules.

Apps that read the mounts should order after it, e.g. `After=ferryman.service` plus a check that `ferryman status` shows the unit ready, or a probe of `/readyz` when `api.listen` is on.

### The coordinator under systemd

The coordinator needs no root: it reads its config and the key files and writes its `state`. `contrib/ferryman-coordinator.service` runs it as a `ferryman` system user, sandboxed (`systemd-analyze security` rates it 1.2, "OK"):

```bash
install -Dm644 contrib/ferryman.sysusers /etc/sysusers.d/ferryman.conf
systemd-sysusers                                   # creates the ferryman user and group

# The user needs to read the config and keys, nothing more.
chgrp -R ferryman /etc/ferryman/coordinator.yaml /etc/ferryman/keys
chmod 0640 /etc/ferryman/coordinator.yaml /etc/ferryman/keys/*.json
chmod 0750 /etc/ferryman/keys

install -Dm644 contrib/ferryman-coordinator.service /etc/systemd/system/ferryman-coordinator.service
systemctl daemon-reload && systemctl enable --now ferryman-coordinator
curl -s 127.0.0.1:8470/healthz
```

- **State** goes to `/var/lib/ferryman-coordinator` (`StateDirectory=`, mode 0700), which is the config's default `state:`.
- **Sandbox:** `ProtectSystem=strict`, `ProtectHome=yes`, `PrivateTmp`, `PrivateDevices`, no capabilities, `MemoryDenyWriteExecute`, a `@system-service` syscall filter, and only `AF_INET`/`AF_INET6`/`AF_UNIX` sockets. It listens on an unprivileged port, so nothing more is needed.
- **The venv's Python must live outside home directories**, because `ProtectHome=` hides `/root` and `/home`. Install as shown below, with `UV_PYTHON_INSTALL_DIR` set.
- **Keys outside `/etc/ferryman/keys`** need read access for the `ferryman` group, wherever they are.
- **Stopping** takes a moment: in-flight long polls are cut after 2s, and agents just retry.

Run it close to Traefik: the same host or LXC is ideal, bound to `127.0.0.1`. See [Coordinator](Coordinator#behind-traefik) and [Security](Security#coordinator).

### Docker

The image is `ghcr.io/andronics/ferryman`, for `linux/amd64` and `linux/arm64`: Python 3.13, ferryman, rclone 1.75.2 (pinned, checksum-verified) and `fuse3`. One image runs either the agent or the coordinator:

| Tag | Points at |
|-----|-----------|
| `latest` | The newest release |
| `0.2.0`, `0.2` | A release, and the newest release of that minor version |
| `edge` | `main` |

Pin a version (`0.2.0`) in production: a minor release can change the config (0.2 [removed `roots`](#upgrading)).

#### Docker Compose

[`docker-compose.yml`](https://github.com/andronics/ferryman/blob/main/docker-compose.yml) in the repo runs the agent, and the coordinator under a profile:

```yaml
services:
  ferryman:
    image: ghcr.io/andronics/ferryman:0.2.0
    container_name: ferryman
    restart: unless-stopped
    command: ["agent"]
    privileged: true                  # FUSE, and the bind mounts behind read_only mounts
    network_mode: host                # servers and api.listen bind on the host
    init: true                        # reap rclone's helpers
    stop_grace_period: 90s            # units unmount in parallel
    volumes:
      - /etc/ferryman:/etc/ferryman:ro                # config.yaml, keys, secrets
      - /var/lib/ferryman:/var/lib/ferryman           # paths.state
      - /var/cache/ferryman:/var/cache/ferryman       # paths.cache
      - /var/log/ferryman:/var/log/ferryman           # paths.logs
      - type: bind                                    # mount paths' parent
        source: /pool/google
        target: /pool/google
        bind: {propagation: rshared}
      - /pool/ceph/staging:/pool/ceph/staging         # transfer sources
    tmpfs:
      - /run/ferryman:mode=0700                       # paths.runtime
    environment:
      FERRYMAN_HOSTNAME: pve-01       # {hostname}: the host, not the container id
      TZ: Europe/London               # cron schedules and time placeholders
```

```bash
docker compose up -d
docker exec ferryman ferryman verify
docker exec ferryman ferryman status
docker compose --profile coordinator up -d       # the coordinator too
```

- **Same paths inside and out.** Bind every mount path's parent and every transfer source at the path the config names, so one config is valid on both sides and in `verify`.
- **`rshared` is what makes mounts visible.** A FUSE mount (or `read_only` bind) made inside the container reaches the host, and other containers, only through a shared bind of its parent. The host side must be a shared mount, which it is under systemd (`findmnt -o TARGET,PROPAGATION /pool/google` shows `shared`). Consumer containers bind the same directory with `rslave`.
- **Privileged.** FUSE alone needs `cap_add: [SYS_ADMIN]`, `devices: [/dev/fuse]` and `security_opt: [apparmor:unconfined]`, but the kernel bind mounts behind `read_only` mounts can need more under a strict seccomp or AppArmor policy. `privileged: true` covers both.
- **Host network.** [Servers](Serving) and `api.listen` bind on the host as their `addr` says; an FTP server's whole `passive_port` range must be reachable, which port mappings make awkward.
- **The agent runs as root** in the container, as under systemd. Units' `uid`/`gid` set who owns the files in a mount.
- **The CLI runs inside**: `docker exec ferryman ferryman <command>`. The API socket is in the container's `/run/ferryman`.
- **Health check:** the image's `HEALTHCHECK` runs `ferryman status`, which succeeds once the agent's API answers.
- **Stopping:** `docker stop` sends SIGTERM; the agent stops its servers, unmounts in parallel and exits. A killed container leaves dead FUSE endpoints on the host; the next start detaches them before mounting.
- **Timezone.** Cron schedules and time [placeholders](Placeholders) use local time: set `TZ`, or the container runs in UTC.

#### The coordinator in Docker

`command: ["coordinator"]` with `/etc/ferryman/coordinator.yaml` mounted. It needs no root: the image starts it as root only to give its state directory (`/var/lib/ferryman-coordinator`) to `PUID:PGID` (default `1000:1000`, the image's `ferryman` user) with mode 0700, then drops to that user. Started with `--user` or a Kubernetes `runAsUser`, it runs as that user and leaves ownership alone.

- The config must `listen` on `0.0.0.0` inside the container; publish the port on `127.0.0.1` for Traefik on the same host (`127.0.0.1:8470:8470`).
- The key files must be readable by `PUID:PGID`.
- If the config sets another `state:`, set `FERRYMAN_COORDINATOR_STATE` to it so its ownership is fixed at start.
- Its health check is `GET /healthz` (the compose file overrides the image's agent check).

### Proxmox VE

- Run the agent on the node itself (or in a privileged LXC with `/dev/fuse` passed through) under systemd as above. The node has no Docker; inside a VM or LXC that runs Docker, the image works as above.
- Replace Debian's rclone with a pinned upstream binary.
- Backups are `sync` or `copy` transfers on a unit without mounts, with `dest: proxmox/{hostname}/...` so one config serves every node. Schedule the transfer after vzdump's window, and `exclude` vzdump's in-progress files. See [Examples](Examples#proxmox-backups-on-every-node).
- With several nodes sharing keys, use the [coordinator](Coordinator): one rotation state, and claims that stop two nodes' syncs from overlapping.

### Talos / Kubernetes

No manifests ship; the [image](#docker) is the one to run. A spike (`spike/talos-fuse.yaml` in the repo) established what works on Talos:

- **FUSE works in a privileged pod.**
- **`/var/mnt` is read-only to the kubelet; use a hostPath under `/var/lib`** (e.g. `/var/lib/ferryman`).
- **Mount propagation works:** the mounting container uses `mountPropagation: Bidirectional`; consumer pods mount the same hostPath with `HostToContainer` (read-only is fine) and see the FUSE mount.
- **A pod killed without cleanup leaves a dead endpoint** on the host; ferryman detaches stale endpoints before mounting, so this heals on restart.

Shape of an agent DaemonSet, from those findings:

```yaml
image: ghcr.io/andronics/ferryman:0.2.0
args: ["agent"]
securityContext: {privileged: true}                # FUSE, and root for read_only binds
env:
  - name: FERRYMAN_HOSTNAME                        # {hostname} = the node, not the pod
    valueFrom: {fieldRef: {fieldPath: spec.nodeName}}
volumeMounts:                                      # one per mount path, Bidirectional
  - {name: media-tv, mountPath: /var/lib/drive/media-tv, mountPropagation: Bidirectional}
  - {name: media-movies, mountPath: /var/lib/drive/media-movies, mountPropagation: Bidirectional}
  - {name: cache, mountPath: /var/cache/ferryman}
  - {name: config, mountPath: /etc/ferryman, readOnly: true}   # a Secret: config.yaml
volumes:
  - {name: media-tv, hostPath: {path: /var/lib/drive/media-tv, type: DirectoryOrCreate}}
  - {name: media-movies, hostPath: {path: /var/lib/drive/media-movies, type: DirectoryOrCreate}}
  - {name: cache, hostPath: {path: /var/cache/ferryman, type: DirectoryOrCreate}}
  - {name: config, secret: {secretName: ferryman-config}}
```

- **One volume per mount path**, each with `mountPropagation: Bidirectional`, so the FUSE mount (or read-only bind) made inside the pod shows on the node. The units list the same paths under `mounts:`. Consumer pods mount the hostPath with `HostToContainer`.
- **Keep mount paths out of `/var/lib/ferryman`**: that's `paths.state` by default, and a mount there fails the [path checks](Units#mount-paths).
- **`read_only` mounts** are bind mounts, which need root: the privileged pod has it.
- **Servers** listen inside the pod's network namespace. Expose them with a Service or `hostPort`, or run the pod with `hostNetwork`; an FTP server needs its whole `passive_port` range reachable, which is simplest with `hostNetwork`.

Turn `api.listen` on for `/readyz` as the readiness probe, use the [webhook](Notifications#webhook) for alerts (pods have no MTA), and coordinator pools so no key file is ever stored in the cluster.

### Upgrading

- **Venv:** pull, re-run the two `uv` commands from [Install into a venv](#install-into-a-venv), then `systemctl restart ferryman`.
- **Docker:** change the image tag, then `docker compose pull`, `docker compose run --rm ferryman verify` (the new version against your config, with the same binds, so the path checks see your directories), and `docker compose up -d`. Mounts drop for a few seconds while the container restarts.
- **Check the release notes** ([Releases](https://github.com/andronics/ferryman/releases)) before a minor version: while ferryman is 0.x, a minor release can change the config. For a venv, run `verify` from a checkout of the new tag before restarting.

#### 0.1 to 0.2

`roots`, a unit's `mountpoint` and `mount: false` are gone, and transfers need a `source`. The old keys fail at load with a message saying what replaces them:

```yaml
# 0.1
roots: {local: /pool/local, remote: /pool/google}
units:
  media-tv: {drive_id: 0AAA..., pool: uploads, mountpoint: media/tv}
  backups: {drive_id: 0ACC..., pool: uploads, mountpoint: backups, mount: false}
transfers:
  media-tv: {unit: media-tv, mode: move}

# 0.2
units:
  media-tv:
    drive_id: 0AAA...
    pool: uploads
    mounts: [{path: /pool/google/media/tv}]       # roots.remote + mountpoint
  backups: {drive_id: 0ACC..., pool: uploads}     # no mounts: transfer-only
transfers:
  media-tv: {unit: media-tv, mode: move, source: /pool/local/media/tv}   # roots.local + mountpoint
```

ferryman no longer creates a mount path's parents, so they must exist; `verify` checks that and the other [path rules](Units#mount-paths). A mount path under `paths.state` (`/var/lib/ferryman`), as the old Talos example had, now fails those checks: move it, e.g. to `/var/lib/drive/<unit>`.

### See Also

- [Quick Start](Quick-Start) — a first run before any of this
- [In-Depth Configuration](In-Depth-Configuration#paths) — what lives where
- [Security](Security)
- [Serving](Serving) — ports in containers
