ferryman runs two ways: from a venv under systemd, or from the [Docker image](#docker) (`ghcr.io/andronics/ferryman`), which bundles Python, a pinned rclone and FUSE. Either way it needs Linux, FUSE for mounts, and writable runtime/cache/state directories. This page covers both, Proxmox, and Kubernetes (Talos), for which manifests ship in `contrib/k8s`.

| Way | Good for |
|-----|----------|
| [Venv under systemd](#install-into-a-venv) | A host or LXC you manage: Proxmox nodes, a NAS. The most tested path. |
| [Docker / Compose](#docker) | Hosts that already run containers; no Python or rclone to install. |
| [Talos / Kubernetes](#talos--kubernetes) | The agent as a DaemonSet and the coordinator, from [`contrib/k8s`](https://github.com/andronics/ferryman/tree/main/contrib/k8s). |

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

`contrib/systemd/ferryman.service`:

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
install -Dm644 contrib/systemd/ferryman.service /etc/systemd/system/ferryman.service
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

The coordinator needs no root: it reads its config and the key files and writes its `state`. `contrib/systemd/ferryman-coordinator.service` runs it as a `ferryman` system user, sandboxed (`systemd-analyze security` rates it 1.2, "OK"):

```bash
install -Dm644 contrib/systemd/ferryman.sysusers /etc/sysusers.d/ferryman.conf
systemd-sysusers                                   # creates the ferryman user and group

# The user needs to read the config and keys, nothing more.
chgrp -R ferryman /etc/ferryman/coordinator.yaml /etc/ferryman/keys
chmod 0640 /etc/ferryman/coordinator.yaml /etc/ferryman/keys/*.json
chmod 0750 /etc/ferryman/keys

install -Dm644 contrib/systemd/ferryman-coordinator.service /etc/systemd/system/ferryman-coordinator.service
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

[`contrib/docker/docker-compose.yml`](https://github.com/andronics/ferryman/blob/main/contrib/docker/docker-compose.yml) in the repo runs the agent, and the coordinator under a profile:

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

[`contrib/k8s`](https://github.com/andronics/ferryman/tree/main/contrib/k8s) is a Kustomize base: the agent as a privileged DaemonSet, and the coordinator that leases it keys, so no key file is stored on a node. Tested on Talos 1.14 (Kubernetes 1.37, Cilium): mounts, propagation to other pods, per-node coordinator tokens, clean and forced pod restarts.

| File | What |
|------|------|
| `namespace.yaml` | `ferryman`, with the `privileged` Pod Security level the agent needs |
| `agent/daemonset.yaml` | The agent on every node |
| `agent/config.yaml` | Its config, generated into the `ferryman-config` Secret |
| `coordinator/deployment.yaml` | The coordinator: one replica, non-root, read-only root filesystem, no capabilities |
| `coordinator/coordinator.yaml` | Its config, generated into a Secret (it holds token hashes) |
| `coordinator/pvc.yaml`, `service.yaml` | Its state (1Gi, default StorageClass), and `ferryman-coordinator:8470` |
| `coordinator/networkpolicy.yaml` | Only the agents and the `traefik` namespace reach the coordinator: leases carry keys over plain HTTP |

```bash
# 1. Edit agent/config.yaml (units, mount paths) and coordinator/coordinator.yaml (pools, keys).
# 2. One token per node, and the keys. Neither is generated from files in
#    the repo: create them, or SOPS-encrypt them for Flux.
mkdir tokens
for n in $(kubectl get nodes -o name | cut -d/ -f2); do
  docker run --rm ghcr.io/andronics/ferryman token   # token -> tokens/$n, sha256 -> agents.$n in coordinator.yaml
done
kubectl create namespace ferryman
kubectl -n ferryman create secret generic ferryman-agent-tokens --from-file=tokens/
kubectl -n ferryman create secret generic ferryman-keys --from-file=keys/   # <client_email>.json each
# 3.
kubectl apply -k contrib/k8s
kubectl -n ferryman get pods -o wide
kubectl -n ferryman exec ds/ferryman-agent -c agent -- ferryman status
```

Point Flux at a copy of the directory (or reference it as a remote base and patch it) the same way. The image tag is set once, in `kustomization.yaml` (`images:`).

**How the agent pod is built:**

- **Privileged**, for FUSE and the bind mounts behind `read_only` mounts.
- **Mounts live under `/var/lib/drive`**, one hostPath with `mountPropagation: Bidirectional`, so a mount made in the pod shows on the node. Units list paths under it (`/var/lib/drive/media-tv`). On Talos `/var/mnt` is read-only to the kubelet; `/var/lib` works. Not under `/var/lib/ferryman`: that's `paths.state`, and `verify` refuses it.
- **State, cache and logs** are hostPaths at the default `paths` (`/var/lib/ferryman`, `/var/cache/ferryman`, `/var/log/ferryman`), so a restarted pod keeps its tuning profiles and cache.
- **`/run/ferryman`** (sockets, leased keys) is a memory-backed `emptyDir`.
- **One coordinator token per node.** The coordinator keys reports and backup claims by agent, so pods sharing a token would overwrite each other. An init container copies the token stored under the node's name in `ferryman-agent-tokens` into a memory `emptyDir`, and `token_file` points there. The coordinator lists one agent per node (`talos-01`, …).
- **`{hostname}`** is the node's name: `FERRYMAN_HOSTNAME` comes from `spec.nodeName`.
- **Probes:** `api.listen` is on (`0.0.0.0:8470` in the pod's network); `/readyz` is the readiness probe (every unit ready), `/healthz` the liveness probe.
- **`terminationGracePeriodSeconds: 120`**: the agent unmounts within 90s; the default 30s could kill it mid-way. A pod deleted normally takes its mounts off the node; one killed without cleanup leaves a dead endpoint, which the next pod detaches before mounting.
- **Transfers** read from paths inside the pod: add a hostPath volume per source to the DaemonSet, at the same path as the config's `source`.
- **Servers** listen in the pod's network. Expose them with a Service, or set `hostNetwork: true` (with `dnsPolicy: ClusterFirstWithHostNet`, so the coordinator's Service name still resolves); an FTP server's `passive_port` range is simplest that way.
- **Alerts:** pods have no MTA; use the [webhook](Notifications#webhook).

**Pods that read the mounts** mount the parent, `/var/lib/drive`, with `HostToContainer` propagation, not a single mount path: when the agent restarts, the new mount reaches them only through the parent.

```yaml
volumeMounts:
  - {name: drive, mountPath: /media/drive, mountPropagation: HostToContainer, readOnly: true}
volumes:
  - {name: drive, hostPath: {path: /var/lib/drive, type: Directory}}
```

They should start after the agent is ready on their node: an init container that waits for `/media/drive/<unit>` to be a mount, or simply a restart policy that tolerates a missing library at first.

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
