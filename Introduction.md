ferryman is a small daemon that sits on top of [rclone](https://rclone.org) and does the parts rclone leaves to you: keeping a set of Google Drive mounts alive, serving them over the network, moving files up to them on a schedule, and dealing with Drive's daily upload cap. A controller holds one config for every host; an agent on each host runs its part of it.

### Why it exists

ferryman is a standalone rewrite of `remote`, a zsh tool built on a dotfiles library and systemd user units. `remote` worked well on one workstation, but it couldn't run where it was needed next: Proxmox nodes and a Talos Kubernetes cluster, which have no zsh and no systemd for workloads. ferryman keeps `remote`'s tuned behaviour — the same mount flags, the same drive options, the same rotation rules — and replaces the shell, the per-unit systemd units and timers with one supervised process per host and one config for all of them.

### The pieces

| Piece | What it is |
|-------|------------|
| **Unit** | One Drive remote: the shared drive, its key pool and how it is read. On each host that runs it, it is one rclone process. See [Units](Units). |
| **Binding** | How one host runs a unit: usually mounted with FUSE at one or more absolute paths, which share one cache, as which uid, with what cache and servers. With no mounts the process is an `rclone rcd` for transfers or serving. The same unit can be bound differently on every host. See [Units](Units#bindings). |
| **Server** | WebDAV, HTTP, FTP(S), SFTP, S3, NFS, DLNA or restic, started inside a unit's process and sharing its cache. See [Serving](Serving). |
| **Transfer** | A `move`, `copy` or `sync` from a host's local directory into a unit's remote, run inside that unit's process on a cron schedule or on demand. See [Transfers](Transfers). |
| **Pool** | An ordered list of service-account keys. When Drive says `User rate limit exceeded.`, the pool advances and every unit on it switches key live. See [Key Pools and Rotation](Key-Pools-and-Rotation). |
| **Controller** | `ferryman controller`: holds the config for every host and hands each agent its slice, owns the keys and every pool's rotation state, collects every agent's events and sends notifications, and serves the web UI. Every agent needs one. See [Controller](Controller). |
| **Agent** | `ferryman agent`: the daemon on each host. Fetches its slice of the config and applies it live, supervises units, schedules transfers, runs health checks, serves the control API. Its own file holds only the controller's URL, a token and its local paths. |
| **CLI** | Every other `ferryman` command: a client of the local agent's unix socket. See [CLI Reference](CLI-Reference). |

### What ferryman does *not* do

- **Move data itself.** Every byte goes through rclone; ferryman drives rclone's remote-control (rc) API over a unix socket.
- **Deploy itself.** It needs Linux, FUSE for mounts, and writable runtime/cache/state directories. [Deployment](Deployment) covers a venv under systemd, the Docker image (Python, a pinned rclone and FUSE included) with a Compose file, Kustomize manifests for Kubernetes (tested on Talos), and notes for Proxmox. Packaging for distributions is out of scope.
- **Union filesystems.** mergerfs or similar layers over a staging directory and a mount are yours to set up; ferryman only owns its mount paths.

### Design choices worth knowing up front

- **One rclone process per unit.** A wedged FUSE endpoint takes down one unit, not every mount, and the supervisor restarts it with backoff. A unit's further mount paths and its servers join that process rather than start their own, so they share one connection, one key and one VFS cache.
- **Transfers run inside the unit's process, as rc jobs.** One credential per unit, so a key rotation moves the mounts, servers and any running upload together, and job results come back over the socket instead of an exit code and a log grep.
- **Rotation is `backend set`, not a remount.** The VFS cache and directory cache survive a key change.
- **Declarative.** Units, bindings and transfers live in the controller's config; each agent reconciles to its slice, restarting only what changed. There is no `enable`/`disable` per unit.
- **Agents keep running on their own.** An agent caches its last config and key on disk, so a controller outage costs rotation and config changes, not mounts. See [Outages and the cache](Controller#outages-and-the-cache).

**[Next: Quick Start →](Quick-Start)**
