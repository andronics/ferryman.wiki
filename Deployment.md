ferryman doesn't ship images or manifests; it assumes Linux, Python ≥ 3.13, FUSE, a pinned rclone ≥ 1.75 on `PATH`, and writable runtime/cache/state directories. This page covers the supported path — a venv under systemd — and what's known about Proxmox and Talos.

### Requirements

| Need | Why |
|------|-----|
| rclone ≥ 1.75 | Distribution packages are far older (Debian: 1.60). Install the upstream binary and pin it. |
| FUSE 3 (`/dev/fuse`, `fusermount3`) | Mount units |
| Root (or `CAP_SYS_ADMIN` + `/dev/fuse`) | Mounting; writing under the roots |
| `stat`, `fusermount3`/`umount` on `PATH` | Health probes and stale-mount cleanup |
| A tmpfs `paths.runtime` | Sockets and leased keys; `/run/ferryman` by default |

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
#RequiresMountsFor=/pool/local /var/cache/ferryman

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
# Set RequiresMountsFor= to your roots.local and paths.cache.
ferryman -c /etc/ferryman/config.yaml verify
systemctl daemon-reload && systemctl enable --now ferryman
journalctl -u ferryman -f
```

- **`Type=notify`**: the agent sends `READY=1` once its socket is up and units are launched (they finish mounting in the background), `STOPPING=1` on shutdown, `WATCHDOG=1` at half of `WatchdogSec`.
- **`RequiresMountsFor=`**: if staging or cache live on another filesystem (a ZFS pool, Ceph), the agent must wait for it — otherwise it would stage into, and cache onto, the empty directory underneath.
- **`TimeoutStopSec=90`**: units unmount in parallel; a busy mount is detached lazily.
- **No sandboxing.** `ProtectSystem=` and friends are untested with FUSE and the roots.
- **Timezone.** Cron schedules and time [placeholders](Placeholders) use the host's local time; a UTC container shifts them by the host's offset.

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

### Proxmox VE

- Run the agent on the node itself (or in a privileged LXC with `/dev/fuse` passed through) under systemd as above.
- Replace Debian's rclone with a pinned upstream binary.
- Backups are `sync` or `copy` transfers on a `mount: false` unit, with `dest: proxmox/{hostname}/...` so one config serves every node. Schedule the transfer after vzdump's window, and `exclude` vzdump's in-progress files. See [Examples](Examples#proxmox-backups-on-every-node).
- With several nodes sharing keys, use the [coordinator](Coordinator): one rotation state, and claims that stop two nodes' syncs from overlapping.

### Talos / Kubernetes

No manifests ship yet. A spike (`spike/talos-fuse.yaml` in the repo) established what works on Talos:

- **FUSE works in a privileged pod.**
- **`/var/mnt` is read-only to the kubelet; use a hostPath under `/var/lib`** (e.g. `/var/lib/ferryman`).
- **Mount propagation works:** the mounting container uses `mountPropagation: Bidirectional`; consumer pods mount the same hostPath with `HostToContainer` (read-only is fine) and see the FUSE mount.
- **A pod killed without cleanup leaves a dead endpoint** on the host; ferryman detaches stale endpoints before mounting, so this heals on restart.

Shape of an agent DaemonSet, from those findings:

```yaml
securityContext: {privileged: true}
env:
  - name: FERRYMAN_HOSTNAME                        # {hostname} = the node, not the pod
    valueFrom: {fieldRef: {fieldPath: spec.nodeName}}
volumeMounts:
  - {name: mounts, mountPath: /var/lib/ferryman/remote, mountPropagation: Bidirectional}
  - {name: cache, mountPath: /var/cache/ferryman}
volumes:
  - {name: mounts, hostPath: {path: /var/lib/ferryman/remote, type: DirectoryOrCreate}}
```

with `roots.remote: /var/lib/ferryman/remote`, `api.listen` on for `/readyz` as the readiness probe, the [webhook](Notifications#webhook) for alerts (pods have no MTA), and coordinator pools so no key file is ever stored in the cluster.

### See Also

- [Quick Start](Quick-Start) — a first run before any of this
- [In-Depth Configuration](In-Depth-Configuration#paths) — what lives where
- [Security](Security)
