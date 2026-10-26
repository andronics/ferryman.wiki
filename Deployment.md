ferryman runs two ways: from a venv under systemd, or from the [Docker image](#docker) (`ghcr.io/andronics/ferryman`), which bundles Python, a pinned rclone and FUSE. Either way there are two processes: one [controller](Controller), which holds every host's config and the keys, and an agent on each host, which needs Linux, FUSE for mounts, and writable runtime/cache/state directories. This page covers both ways, Proxmox, and Kubernetes (Talos), for which manifests ship in `contrib/k8s`, and how to [upgrade](#upgrading).

| Way | Good for |
|-----|----------|
| [Venv under systemd](#install-into-a-venv) | A host or LXC you manage: Proxmox nodes, a NAS. The most tested path. |
| [Docker / Compose](#docker) | Hosts that already run containers; no Python or rclone to install. |
| [Talos / Kubernetes](#talos--kubernetes) | The agent as a DaemonSet and the controller, from [`contrib/k8s`](https://github.com/andronics/ferryman/tree/main/contrib/k8s). |

### Requirements

| Need | Why |
|------|-----|
| A controller | Every agent takes its config and keys from one. Run it once, anywhere the agents can reach (usually beside Traefik). |
| rclone ≥ 1.75 | Distribution packages are far older (Debian: 1.60). Install the upstream binary and pin it. The image ships one. The controller needs it only for [key probes](Key-Pools-and-Rotation#probing-exhausted-keys). |
| FUSE 3 (`/dev/fuse`, `fusermount3`) | Units with mounts (not needed for units that only transfer or [serve](Serving)) |
| Root (or `CAP_SYS_ADMIN` + `/dev/fuse`) | The agent: mounting; the kernel bind mounts behind `read_only` mounts (root only); creating mount directories |
| `stat`, `fusermount3`/`umount`, `mount` on `PATH` | Health probes, stale-mount cleanup, read-only binds |
| A tmpfs `paths.runtime` | Sockets and rendered `rclone.conf`s; `/run/ferryman` by default |
| A persistent `paths.state` | The agent's cached config and leased key, its event outbox, tuning profiles; `/var/lib/ferryman` by default |

The image has everything in the table but the root and `/dev/fuse`, which the agent's container gets from `privileged: true`.

### Install into a venv

From a checkout, using the lock file:

```bash
# Where uv puts a Python it downloads (e.g. on Debian 12, whose 3.11 is too
# old); outside /root, so the sandboxed controller unit can reach it.
export UV_PYTHON_INSTALL_DIR=/opt/uv-python
uv venv --python ">=3.13" /opt/ferryman
uv export --frozen --no-dev --no-emit-project -o /tmp/ferryman-requirements.txt
uv pip install --python /opt/ferryman/bin/python -r /tmp/ferryman-requirements.txt .
ln -s /opt/ferryman/bin/ferryman /usr/local/bin/ferryman
```

The same install serves the agent and the controller. Upgrade by pulling and re-running the last two commands, then restarting what runs on that host.

### The controller under systemd

The controller needs no root: it reads its config and the key files, and writes its `state`. `contrib/systemd/ferryman-controller.service` runs it as a `ferryman` system user, sandboxed (`systemd-analyze security` rates it 1.2, "OK"):

```bash
install -Dm644 contrib/systemd/ferryman.sysusers /etc/sysusers.d/ferryman.conf
systemd-sysusers                                   # creates the ferryman user and group

# The user needs to read the config and keys, nothing more.
chgrp -R ferryman /etc/ferryman/controller.yaml /etc/ferryman/keys
chmod 0640 /etc/ferryman/controller.yaml /etc/ferryman/keys/*.json
chmod 0750 /etc/ferryman/keys

install -Dm644 contrib/systemd/ferryman-controller.service /etc/systemd/system/ferryman-controller.service
systemctl daemon-reload && systemctl enable --now ferryman-controller
curl -s 127.0.0.1:8470/healthz
```

- **State** goes to `/var/lib/ferryman-controller` (`StateDirectory=`, mode 0700), which is the config's default `state:`: pool rotation state, probe scratch files, the event store and open problems.
- **Reloading:** the controller re-reads `controller.yaml` by itself within 10s of a change; `systemctl reload ferryman-controller` (SIGHUP) does it at once. An invalid file leaves the previous config in force. See [Controller](Controller#reloading-the-controller).
- **Sandbox:** `ProtectSystem=strict`, `ProtectHome=yes`, `PrivateTmp`, `PrivateDevices`, no capabilities, `MemoryDenyWriteExecute`, a `@system-service` syscall filter, and only `AF_INET`/`AF_INET6`/`AF_UNIX` sockets. It listens on an unprivileged port, so nothing more is needed.
- **The venv's Python must live outside home directories**, because `ProtectHome=` hides `/root` and `/home`. Install as shown above, with `UV_PYTHON_INSTALL_DIR` set.
- **Files it reads** need read access for the `ferryman` group, wherever they are: key files outside `/etc/ferryman/keys`, and an SMTP channel's `pass_file` ([Notifications](Notifications#channels)).
- **Mail:** the controller sends every notification. It usually has no `sendmail`; use an `smtp` channel.
- **Stopping** takes a moment: in-flight long polls are cut after 2s, and agents just retry.

Run it close to Traefik: the same host or LXC is ideal, bound to `127.0.0.1`. See [Controller](Controller#behind-traefik) and [Security](Security#controller).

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
ExecStart=/usr/local/bin/ferryman -c /etc/ferryman/agent.yaml agent
WatchdogSec=120
Restart=on-failure
RestartSec=10
TimeoutStopSec=90

[Install]
WantedBy=multi-user.target
```

```bash
ferryman token                    # the token for agent.yaml's token_file; its sha256 for controller.yaml
install -Dm644 contrib/systemd/ferryman.service /etc/systemd/system/ferryman.service
# Set RequiresMountsFor= to the filesystems holding mount parents, sources and paths.cache.
ferryman verify                   # agent.yaml, the token, the controller, this host's slice
systemctl daemon-reload && systemctl enable --now ferryman
journalctl -u ferryman -f
```

`/etc/ferryman/agent.yaml` holds only what the host needs before it can reach the controller ([In-Depth Configuration](In-Depth-Configuration#agent-config)); everything else comes from the controller.

- **`Type=notify`**: the agent sends `READY=1` once it has a config (from the controller, or the one it cached if the controller is unreachable), its socket is up and its units are launched (they finish mounting in the background); `STOPPING=1` on shutdown, `WATCHDOG=1` at half of `WatchdogSec`. With neither the controller nor a cached config it waits and retries before its API starts. See [Controller](Controller#outages-and-the-cache).
- **`RequiresMountsFor=`**: list every filesystem that holds a mount path's parent, a transfer source or `paths.cache` (a ZFS pool, Ceph). The agent must wait for them — otherwise it would mount onto, move from, and cache onto the empty directory underneath. A missing parent fails the mount rather than being created, since ferryman makes only a mount's last directory.
- **`TimeoutStopSec=90`**: units unmount in parallel; a busy mount is detached lazily.
- **No sandboxing.** `ProtectSystem=` and friends are untested with FUSE, bind mounts and absolute mount paths anywhere on the host.
- **Timezone.** Cron schedules and time [placeholders](Placeholders) use the host's local time; a UTC container shifts them by the host's offset.
- **Servers open ports.** Each [server](Serving) listens on its `addr` (and an FTP server on its `passive_port` range too). Open in the host firewall only what clients need; the [Security](Security#servers) page has the auth rules.
- **Config changes** to what the host runs are made in `controller.yaml` and applied in place, without restarting the agent. Only a change to `agent.yaml` itself needs `systemctl restart ferryman`.

Apps that read the mounts should order after it, e.g. `After=ferryman.service` plus a check that `ferryman status` shows the unit ready, or a probe of `/readyz` when `api.listen` is on.

### Docker

The image is `ghcr.io/andronics/ferryman`, for `linux/amd64` and `linux/arm64`: Python 3.13, ferryman, rclone 1.75.2 (pinned, checksum-verified) and `fuse3`. One image runs either the agent or the controller:

| Tag | Points at |
|-----|-----------|
| `latest` | The newest release |
| `0.3.0`, `0.3` | A release, and the newest release of that minor version |
| `edge` | `main` |
| `next` | The next minor release, in progress |

Pin a version (`0.3.0`) in production: a minor release can change the config (0.3 [moved it to the controller](#02-to-03)). The agents and the controller run the same version.

#### Docker Compose

[`contrib/docker/docker-compose.yml`](https://github.com/andronics/ferryman/blob/main/contrib/docker/docker-compose.yml) in the repo runs the controller and this host's agent:

```yaml
services:
  ferryman:
    image: ghcr.io/andronics/ferryman:latest
    container_name: ferryman
    restart: unless-stopped
    command: ["agent"]
    privileged: true                  # FUSE, and the bind mounts behind read_only mounts
    network_mode: host                # servers and api.listen bind on the host
    init: true                        # reap rclone's helpers
    stop_grace_period: 90s            # units unmount in parallel
    depends_on:                       # ordering only: it starts from its cache without one
      controller:
        condition: service_started
        required: false
    volumes:
      - /etc/ferryman:/etc/ferryman:ro                # agent.yaml, its token, serve secrets
      - /var/lib/ferryman:/var/lib/ferryman           # paths.state: cached config and key, outbox
      - /var/cache/ferryman:/var/cache/ferryman       # paths.cache
      - /var/log/ferryman:/var/log/ferryman           # paths.logs
      - type: bind                                    # mount paths' parent
        source: /pool/google
        target: /pool/google
        bind: {propagation: rshared}
      # - /pool/ceph/staging:/pool/ceph/staging       # transfer sources, at the same paths
    tmpfs:
      - /run/ferryman:mode=0700                       # paths.runtime
    environment:
      FERRYMAN_HOSTNAME: "pve-01"     # {hostname}: the host, not the container id
      TZ: "Europe/London"             # cron schedules and time placeholders

  controller:
    image: ghcr.io/andronics/ferryman:latest
    container_name: ferryman-controller
    restart: unless-stopped
    command: ["controller"]
    ports:
      - "127.0.0.1:8470:8470"         # agents and the UI; Traefik in front for others
    volumes:
      - /etc/ferryman:/etc/ferryman:ro                # controller.yaml, the pool keys, an SMTP pass_file
      - ./controller-state:/var/lib/ferryman-controller
    environment:
      PUID: "1000"
      PGID: "1000"
      TZ: "Europe/London"
```

```bash
docker compose up -d                               # the controller and this host's agent
docker exec ferryman ferryman verify
docker exec ferryman ferryman status
docker compose up -d ferryman                      # on another host: an agent alone
```

This host's agent reaches the controller at `http://127.0.0.1:8470` (its `agent.yaml` says so); agents on other hosts go through Traefik.

- **Same paths inside and out.** Bind every mount path's parent and every transfer source at the path the controller's bindings name, so they are valid on both sides and in `verify`.
- **`rshared` is what makes mounts visible.** A FUSE mount (or `read_only` bind) made inside the container reaches the host, and other containers, only through a shared bind of its parent. The host side must be a shared mount, which it is under systemd (`findmnt -o TARGET,PROPAGATION /pool/google` shows `shared`). Consumer containers bind the same directory with `rslave`.
- **Keep `/var/lib/ferryman`.** It holds the agent's last config and leased key, so a restart while the controller is away still brings the mounts back, and the outbox of events not yet delivered.
- **Privileged.** FUSE alone needs `cap_add: [SYS_ADMIN]`, `devices: [/dev/fuse]` and `security_opt: [apparmor:unconfined]`, but the kernel bind mounts behind `read_only` mounts can need more under a strict seccomp or AppArmor policy. `privileged: true` covers both.
- **Host network.** [Servers](Serving) and `api.listen` bind on the host as their `addr` says; an FTP server's whole `passive_port` range must be reachable, which port mappings make awkward.
- **The agent runs as root** in the container, as under systemd. A binding's `uid`/`gid` set who owns the files in a mount.
- **The CLI runs inside**: `docker exec ferryman ferryman <command>`. The API socket is in the container's `/run/ferryman`.
- **Health check:** the image's `HEALTHCHECK` runs `ferryman status`, which succeeds once the agent's API answers.
- **Stopping:** `docker stop` sends SIGTERM; the agent stops its servers, unmounts in parallel and exits. A killed container leaves dead FUSE endpoints on the host; the next start detaches them before mounting.
- **Timezone.** Cron schedules and time [placeholders](Placeholders) use local time: set `TZ`, or the container runs in UTC.

#### The controller in Docker

`command: ["controller"]` with `/etc/ferryman/controller.yaml` mounted. It needs no root: the image starts it as root only to give its state directory (`/var/lib/ferryman-controller`) to `PUID:PGID` (default `1000:1000`, the image's `ferryman` user) with mode 0700, then drops to that user. Started with `--user` or a Kubernetes `runAsUser`, it runs as that user and leaves ownership alone.

- The config must `listen` on `0.0.0.0` inside the container (`listen: {host: 0.0.0.0, port: 8470}`); publish the port on `127.0.0.1` for Traefik on the same host (`127.0.0.1:8470:8470`).
- The key files, and any SMTP `pass_file`, must be readable by `PUID:PGID`.
- If the config sets another `state:`, set `FERRYMAN_CONTROLLER_STATE` to it so its ownership is fixed at start.
- It re-reads `controller.yaml` when the file changes; `docker kill -s HUP ferryman-controller` forces it.
- Its health check is `GET /healthz` (the compose file overrides the image's agent check).

### Proxmox VE

- Run the agent on the node itself (or in a privileged LXC with `/dev/fuse` passed through) under systemd as above. The node has no Docker; inside a VM or LXC that runs Docker, the image works as above.
- Run the controller once for the cluster: in an LXC beside Traefik, or on one node.
- Replace Debian's rclone with a pinned upstream binary.
- Backups are `sync` or `copy` transfers on a unit bound without mounts, one per node's agent, with `dest: proxmox/{hostname}/...`. Schedule the transfer after vzdump's window, and `exclude` vzdump's in-progress files. The controller refuses two nodes' syncs that would overlap. See [Examples](Examples#proxmox-backups-on-every-node).
- Name each node's agent after its hostname: the controller takes the agent's name as its `{hostname}` when it [checks syncs for overlaps](Controller#overlapping-syncs).

### Talos / Kubernetes

[`contrib/k8s`](https://github.com/andronics/ferryman/tree/main/contrib/k8s) is a Kustomize base: the agent as a privileged DaemonSet, and the controller that holds every node's config and leases it keys, so no key file is stored in a node's config. Tested on Talos 1.14 (Kubernetes 1.37, Cilium): mounts, propagation to other pods, per-node tokens, clean and forced pod restarts.

| File | What |
|------|------|
| `namespace.yaml` | `ferryman`, with the `privileged` Pod Security level the agent needs |
| `agent/daemonset.yaml` | The agent on every node |
| `agent/agent.yaml` | Its own file, the same on every node: the controller's URL, the token path, `api.listen`. Generated into the `ferryman-config` Secret with a hash suffix, so a change rolls the DaemonSet. |
| `controller/deployment.yaml` | The controller: one replica, non-root, read-only root filesystem, no capabilities |
| `controller/controller.yaml` | Its config: pools, units, and each node's bindings and token hash. Generated into the `ferryman-controller-config` Secret **without** a hash suffix, so an apply updates it in place and the controller reloads it live. |
| `controller/pvc.yaml`, `service.yaml` | Its state (`ferryman-controller-state`, 1Gi, default StorageClass), and `ferryman-controller:8470` |
| `controller/networkpolicy.yaml` | Only the agents and the `traefik` namespace reach the controller: leases carry keys over plain HTTP |

```bash
# 1. Edit controller/controller.yaml: the pools, the units, and each node's binding of them.
# 2. One token per node, and the keys. Neither is generated from files in
#    the repo: create them, or SOPS-encrypt them for Flux.
mkdir tokens
for n in $(kubectl get nodes -o name | cut -d/ -f2); do
  docker run --rm ghcr.io/andronics/ferryman token   # token -> tokens/$n, sha256 -> agents.$n in controller.yaml
done
kubectl create namespace ferryman
kubectl -n ferryman create secret generic ferryman-agent-tokens --from-file=tokens/
kubectl -n ferryman create secret generic ferryman-keys --from-file=keys/   # sa-01.json, sa-02.json, ...
# 3.
kubectl apply -k contrib/k8s
kubectl -n ferryman get pods -o wide
kubectl -n ferryman exec ds/ferryman-agent -c agent -- ferryman status
```

Name the key files by their local part (`sa-01.json` for `sa-01@proj.iam.gserviceaccount.com`), not `<client_email>.json`: a Secret's file names can't contain `@`. The controller accepts either form and checks each file's `client_email` against the key it's for; `keys` in `controller.yaml` still lists the full addresses. See [Key files](Key-Pools-and-Rotation#key-files).

Later changes to what the nodes run go in `controller/controller.yaml`: `kubectl apply -k contrib/k8s` again. The kubelet refreshes the mounted Secret within a minute or so, the controller reloads it, and each node applies its part in place, restarting only the units that changed.

Point Flux at a copy of the directory (or reference it as a remote base and patch it) the same way. The image tag is set once, in `kustomization.yaml` (`images:`, `0.3.0`).

**How the agent pod is built:**

- **Privileged**, for FUSE and the bind mounts behind `read_only` mounts.
- **Mounts live under `/var/lib/drive`**, one hostPath with `mountPropagation: Bidirectional`, so a mount made in the pod shows on the node. Bindings list paths under it (`/var/lib/drive/media-tv`). On Talos `/var/mnt` is read-only to the kubelet; `/var/lib` works. Not under `/var/lib/ferryman`: that's `paths.state`, and the agent refuses it.
- **State, cache and logs** are hostPaths at the default `paths` (`/var/lib/ferryman`, `/var/cache/ferryman`, `/var/log/ferryman`), so a restarted pod keeps its cached config and leased key, its event outbox, its tuning profiles and its cache. With the controller down, a new pod starts from that cache.
- **`/run/ferryman`** (sockets, rendered `rclone.conf`s) is a memory-backed `emptyDir`.
- **One token per node.** The controller identifies each agent by its token, and each node has its own bindings and reports, so pods must not share one. An init container copies the token stored under the node's name in `ferryman-agent-tokens` into a memory `emptyDir`, and `token_file` points there. The controller lists one agent per node (`talos-01`, …); identical nodes can share one binding through a YAML anchor.
- **`{hostname}`** is the node's name: `FERRYMAN_HOSTNAME` comes from `spec.nodeName`.
- **Probes:** `api.listen` is on (`0.0.0.0:8470` in the pod's network); `/readyz` is the readiness probe (every unit ready), `/healthz` the liveness probe.
- **`terminationGracePeriodSeconds: 120`**: the agent unmounts within 90s; the default 30s could kill it mid-way. A pod deleted normally takes its mounts off the node; one killed without cleanup leaves a dead endpoint, which the next pod detaches before mounting.
- **Transfers** read from paths inside the pod: add a hostPath volume per source to the DaemonSet, at the same path as the transfer's `source`.
- **Servers** listen in the pod's network. Expose them with a Service, or set `hostNetwork: true` (with `dnsPolicy: ClusterFirstWithHostNet`, so the controller's Service name still resolves); an FTP server's `passive_port` range is simplest that way.
- **Alerts** come from the controller, not the pods: give it an `smtp` or `webhook` [channel](Notifications#channels).

**Pods that read the mounts** mount the parent, `/var/lib/drive`, with `HostToContainer` propagation, not a single mount path: when the agent restarts, the new mount reaches them only through the parent.

```yaml
volumeMounts:
  - {name: drive, mountPath: /media/drive, mountPropagation: HostToContainer, readOnly: true}
volumes:
  - {name: drive, hostPath: {path: /var/lib/drive, type: Directory}}
```

They should start after the agent is ready on their node: an init container that waits for `/media/drive/<unit>` to be a mount, or simply a restart policy that tolerates a missing library at first.

### Upgrading

- **Venv:** pull, re-run the two `uv` commands from [Install into a venv](#install-into-a-venv), then restart the controller (`systemctl restart ferryman-controller`) and each agent (`systemctl restart ferryman`).
- **Docker:** change the image tag, then `docker compose pull`, `docker compose run --rm ferryman verify` (the new version against your config, with the same binds, so the path checks see your directories), and `docker compose up -d`. Mounts drop for a few seconds while the container restarts.
- **Upgrade the controller and the agents together.** They speak one API version: a 0.3 controller answers a 0.2 agent with `410 Gone`, and a 0.2 agent can't use it.
- **Check the release notes** ([Releases](https://github.com/andronics/ferryman/releases)) before a minor version: while ferryman is 0.x, a minor release can change the config. For a venv, run `verify` from a checkout of the new tag before restarting.

#### 0.2 to 0.3

0.3 moves every host's config into the controller's, and renames the coordinator to the controller. In 0.2 each host's `config.yaml` held its own pools, units and transfers; in 0.3 `controller.yaml` holds the units (what each drive is) and, per agent, its bindings (how that host runs them) and transfers, and each host keeps only a small `agent.yaml`. There are no standalone agents: a host that ran alone in 0.2 now needs a controller too. See [Controller](Controller#the-config-model).

`ferryman migrate` writes the 0.3 files from the 0.2 ones (it reads 0.1 configs too, resolving `roots` first). Step by step:

1. **Gather the configs.** On a host with ferryman 0.3 installed, collect every host's 0.2 `/etc/ferryman/config.yaml` and, if you ran one, the coordinator's `coordinator.yaml`.
2. **Migrate.** Name each host by its `{hostname}`: the name becomes the agent's name, which the controller uses for `{hostname}` when it checks syncs for overlaps.

   ```bash
   ferryman migrate pve-01=pve-01/config.yaml pve-02=pve-02/config.yaml emby-01=emby/config.yaml \
     --coordinator coordinator.yaml --controller-url https://ferryman.example.org --out ferryman-0.3
   ```
   ```
   wrote ferryman-0.3/controller.yaml
   wrote ferryman-0.3/agents/pve-01.yaml
   wrote ferryman-0.3/agents/pve-02.yaml
   wrote ferryman-0.3/agents/emby-01.yaml
   wrote ferryman-0.3/tokens/emby-01

   pve-01: install ferryman-0.3/agents/pve-01.yaml as /etc/ferryman/agent.yaml; keeps its coordinator token
   pve-02: install ferryman-0.3/agents/pve-02.yaml as /etc/ferryman/agent.yaml; keeps its coordinator token
   emby-01: install ferryman-0.3/agents/emby-01.yaml as /etc/ferryman/agent.yaml; its new token is in ferryman-0.3/tokens/emby-01
   note: controller state: mv /var/lib/ferryman-coordinator /var/lib/ferryman-controller (pool rotation state and probes)
   note: pool emby-keys: copy its key files from emby-01:/etc/ferryman/keys to the controller's /etc/ferryman/keys
   ```

   - **Units** are split into a unit and each host's binding. Two hosts defining one unit name with a different `backend`, `drive_id`, `pool` or `options` is refused, with the differences listed: rename one, or make them agree.
   - **Read settings** the hosts agree on go on the unit; ones they don't become per-binding overrides (noted).
   - **Pools:** coordinator pools carry over with their probes; local pools become the controller's, and the notes say which key files to copy where.
   - **Tokens:** coordinator tokens are kept. A host that had none gets a new token in `tokens/<host>` (mode 0600), with its hash in `controller.yaml`. A host without a coordinator takes the controller's URL for its `agent.yaml` from `--controller-url`.
   - **Notifications:** each host's `mail` and `webhook` become controller channels (duplicates merged), and their `level` one `default` rule that behaves as 0.2 did. A `mail` channel becomes a `sendmail` channel: the controller sends it now, so give it a sendmail, or change the channel to `smtp`.
   - **Tuning and health** come from the first host; other hosts' tuning differences become per-agent `tuning`, health differences are noted.

   It refuses to write anything if the result doesn't load. Read every note.
3. **Set up the controller** where the coordinator ran (or anywhere the agents can reach):

   ```bash
   systemctl disable --now ferryman-coordinator
   rm /etc/systemd/system/ferryman-coordinator.service
   mv /var/lib/ferryman-coordinator /var/lib/ferryman-controller     # pool state and probes
   install -Dm644 contrib/systemd/ferryman.sysusers /etc/sysusers.d/ferryman.conf && systemd-sysusers
   install -m 0640 -g ferryman ferryman-0.3/controller.yaml /etc/ferryman/controller.yaml
   # copy any local pool's key files the notes list into its keys_dir, readable by the ferryman group
   install -Dm644 contrib/systemd/ferryman-controller.service /etc/systemd/system/
   systemctl daemon-reload && systemctl enable --now ferryman-controller
   ```

   Behind Traefik, change the agents' route from `/v1/` to `/v2/` ([Controller](Controller#behind-traefik)).
4. **On each host:**

   ```bash
   # install ferryman 0.3 (venv: re-run the uv commands)
   install -m 0644 ferryman-0.3/agents/pve-01.yaml /etc/ferryman/agent.yaml
   install -m 0600 ferryman-0.3/tokens/pve-01 /etc/ferryman/token          # only where a new token was made
   install -Dm644 contrib/systemd/ferryman.service /etc/systemd/system/    # -c /etc/ferryman/agent.yaml
   ferryman verify                    # the controller, and this host's slice as the agent will check it
   systemctl daemon-reload && systemctl restart ferryman
   rm /etc/ferryman/config.yaml       # once it runs: it's in controller.yaml now
   ```

   Keys of a local pool can leave the host once the controller has them: the agent leases the current one into `<paths.state>/controller/keys/`.
5. **Check:** `ferryman status` on each host, and the controller's [Web UI](Web-UI) or `/metrics` (`ferryman_agent_last_report_timestamp_seconds`).

An old file fails loudly rather than half-working: a 0.2 `config.yaml` given as `agent.yaml` fails with `pools, units moved to the controller's config in 0.3 (see ferryman migrate)`, and `ferryman coordinator` says it was renamed.

**Docker:** the compose file now runs the controller as a service of its own (no profile) with `./controller-state` as its state, so move the old coordinator state there, mount `controller.yaml` instead of `coordinator.yaml`, and replace each agent's `config.yaml` with `agent.yaml`. `FERRYMAN_COORDINATOR_STATE` is now `FERRYMAN_CONTROLLER_STATE`.

**Kubernetes:** `contrib/k8s/coordinator` is now `contrib/k8s/controller`, and the agent's `agent/config.yaml` is now `agent/agent.yaml`, which keeps only the controller's URL, the token path and `api.listen`. Move the units into `controller/controller.yaml` as units plus one binding per node (the migrated file is a starting point). Delete the old coordinator Deployment, Service, NetworkPolicy and Secret after applying. Its PVC is now `ferryman-controller-state`, so pool rotation state starts fresh unless you copy `ferryman-coordinator-state` into it first; a fresh state only means a capped key is tried again, hits the cap, and is marked exhausted.

**What was renamed:**

| 0.2 | 0.3 |
|-----|-----|
| `ferryman coordinator` | `ferryman controller` |
| `/etc/ferryman/coordinator.yaml` | `/etc/ferryman/controller.yaml` |
| `/var/lib/ferryman-coordinator` | `/var/lib/ferryman-controller` |
| `$FERRYMAN_COORDINATOR_CONFIG`, `$FERRYMAN_COORDINATOR_STATE` | `$FERRYMAN_CONTROLLER_CONFIG`, `$FERRYMAN_CONTROLLER_STATE` |
| `/etc/ferryman/config.yaml` (agent) | `/etc/ferryman/agent.yaml` |
| agent `coordinator: {url, token_file}` | agent `controller: {url, token_file}` |
| `ferryman-coordinator.service` | `ferryman-controller.service` |
| `ferryman_coordinator_*` metrics | `ferryman_controller_*` ([Metrics](Metrics)) |
| `coordinator.unreachable` / `coordinator.recovered` events | `controller.unreachable` / `controller.recovered` |
| `contrib/k8s/coordinator`, Service `ferryman-coordinator` | `contrib/k8s/controller`, Service `ferryman-controller` |
| API `/v1/...` on the coordinator | `/v2/...` on the controller ([HTTP API](HTTP-API-Reference#controller-api)); the agent's own socket API stays `/v1` |

Transfer claims are gone: the controller sees every transfer and refuses overlapping syncs when it loads its config ([Controller](Controller#overlapping-syncs)).

#### 0.1 to 0.2

`roots`, a unit's `mountpoint` and `mount: false` are gone, and transfers need a `source`. `ferryman migrate` reads a 0.1 config directly and resolves them; by hand, this is the change:

```yaml
# 0.1
roots: {local: /pool/local, remote: /pool/google}
units:
  media-tv: {drive_id: 0AAA..., pool: uploads, mountpoint: media/tv}
  backups: {drive_id: 0ACC..., pool: uploads, mountpoint: backups, mount: false}
transfers:
  media-tv: {unit: media-tv, mode: move}
```

```yaml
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
- [Controller](Controller) — the config model, live apply, outages
- [In-Depth Configuration](In-Depth-Configuration#paths) — what lives where
- [Security](Security)
- [Serving](Serving) — ports in containers
