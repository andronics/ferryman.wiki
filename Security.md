ferryman handles service-account keys that can read and write whole shared drives, runs as root, mounts filesystems, and can serve those drives over the network. This page is where each secret lives, who can reach each surface, and what to keep off the network.

### Keys

- **On the controller.** Every pool is the [controller](Controller)'s: it reads keys from `keys_dir` as `<client_email>.json` or `<local part>.json`. Keep the directory readable only by the controller's user (0750 to the `ferryman` group, files 0640, as [Deployment](Deployment#the-controller-under-systemd) sets up). Keys stored with git-crypt must be decrypted on that host; an encrypted file fails validation before rclone ever sees it.
- **Leased to agents.** An agent receives the current key's credentials in a lease, only for pools of units bound to it, and writes them to a 0600 file under `<paths.state>/controller/keys/<pool>/` (directory 0700, root-only), because rclone's `backend set` needs a file. Keys the pool has moved off are deleted as soon as the agent moves off them, and a pool's key is removed once no unit on the agent uses it.
- **Kept across restarts.** Unlike 0.2, where a leased key lived on tmpfs and was deleted on shutdown, the current key now stays in the state directory, so an agent restarted during a controller outage can still mount ([Outages and the cache](Controller#outages-and-the-cache)). That's one root-only key file per pool on each agent's disk: the same exposure a 0.2 local pool had.
- **Each unit's `rclone.conf`** (in `<paths.runtime>/units/<unit>/`, mode 0600) holds the *path* to the current key, never its contents.

On Kubernetes, key files live only in the controller's `ferryman-keys` Secret, but each node's agent keeps its current lease in its state hostPath (`/var/lib/ferryman/controller/keys/`). Treat that directory on the node like the key itself.

### The agent

- **Runs as root.** It mounts FUSE filesystems (`/dev/fuse`, `CAP_SYS_ADMIN`), makes the kernel bind mounts behind `read_only` mounts, and creates mount directories. `contrib/systemd/ferryman.service` has no sandboxing; a hardened unit hasn't been tested.
- **Its config comes from the controller.** Whoever can change the controller's config decides what every agent mounts, serves and uploads, as root. The agent's own `agent.yaml` holds only the controller's URL, its token file, paths and its API settings.
- **Every slice is checked on the host** before it's applied: mount paths never on or under a system directory, never over ferryman's own paths, never inside another mount ([rules](Units#mount-paths)), secret files present with safe modes. A slice that fails is rejected and the previous one keeps running. Only a mount's last directory is created, so a typo can't build a tree at `/`.
- **Cached state.** `<paths.state>/controller/` (0700) holds the last applied slice (`slice.json`, 0600), the leased keys, and the event outbox (`outbox.jsonl`, 0600). The slice has mount paths, server addresses and secret-file *paths*, no secrets; the outbox has event messages.
- **`allow_other`** (the default) lets every local user reach a mount, subject to the files' mode bits with `default_permissions` (also the default). Set `allow_other: false` on a path only root should use. A `read_only` mount refuses writes in the kernel, root's included.
- **Control socket** `<paths.runtime>/api.sock`, mode `api.socket_mode` (0660), inside the runtime directory ferryman creates 0700 — in practice root-only. Anyone who can reach it can restart units, run transfers, rotate pools and throttle.
- **rclone rc sockets** run with `--rc-no-auth` (required for `vfs/refresh`); their only protection is living in that 0700 directory. There is no TCP rc listener.
- **The optional TCP listener** (`api.listen`) serves `/healthz`, `/readyz` and `/metrics` without auth and nothing else. Metrics expose unit, transfer and pool names and the current key's `client_email` — not secrets, but bind it to an internal address.

### Servers

A unit's [servers](Serving) open TCP ports straight into the drive, with the unit's key behind them.

- **Auth is required beyond loopback.** A server on any address other than `localhost`, `127.0.0.0/8` or `::1` without `user` + `pass_file`, `htpasswd` (http, webdav, restic) or sftp `authorized_keys` fails at load, unless `allow_unauthenticated: true`.
- **`nfs` and `dlna` have no auth at all** in rclone. Beyond loopback they need `allow_unauthenticated: true`, and then anyone who can reach the port can use the drive (read and write, for nfs). Firewall them to the hosts that need them.
- **Plaintext unless `cert`/`key`.** `ftp`, `http`, `webdav`, `restic` and `s3` without a certificate send passwords and data in the clear. With one, `ftp` is implicit FTPS (`ftps://`). Otherwise keep the server on `127.0.0.1` behind a TLS-terminating proxy.
- **Secrets stay out of the config.** Passwords and S3 secret keys live in `pass_file` on the agent's host, read when the server starts; the controller's config only names the file. `verify` and every slice check fail if a `pass_file` or TLS `key` is readable by everyone; keep them 0600, root-owned.
- **Ports are checked for overlaps** within each agent when the controller loads its config (rclone panics on a clash rather than failing cleanly), against the agent's own `api.listen` when it applies a slice, and test-bound before each start.

### Controller

- **It holds everyone's config.** `controller.yaml` describes every host: its units, mount paths, servers, transfer sources and destinations, token hashes, notification channels. No key material or passwords (those are in `keys_dir` and `pass_file`s), but keep it 0640, readable only by the controller's group. On Kubernetes it's a Secret for that reason.
- **Agent auth** is a bearer token per agent. The config stores only sha256 hashes; tokens are compared in constant time against every agent, and each agent may only fetch its own slice and lease the pools of the units bound to it (403 otherwise). Generate with `ferryman token`; keep the agent's `token_file` 0600. Two agents may not share a token.
- **A refused token never stops an agent.** An agent whose token is unknown or revoked (401) keeps running what it has and keeps retrying, so a typo in a hash can't unmount a host. To take an agent out, give it `units: {}` first, then remove it ([Decommissioning](Controller#decommissioning-an-agent)).
- **Plain HTTP.** The controller expects Traefik to terminate TLS. Leases carry key credentials, so the **Traefik → controller hop carries keys unencrypted**: bind the controller to `127.0.0.1` when Traefik runs on the same host, otherwise keep that hop on a trusted network.
- **`/metrics` and `/healthz` are unauthenticated.** Don't route them through Traefik.
- **State** in `state` (pool rotation state, probes, `events.jsonl`, `problems.json`) contains no secrets. Event messages can name paths and keys' `client_email`s.
- **Mail credentials.** An `smtp` channel's password is in its `pass_file` on the controller's host, read at each send. Keep it readable only by the controller's user.

### Web UI

- No login of its own: it trusts the auth proxy's user header (`ui.user_header`, `X-authentik-username` by default) and refuses requests without it. Anyone who can reach the controller's port *directly* can forge that header — which is one more reason only Traefik may reach it.
- Every POST needs `X-Ferryman-UI: 1`, which a cross-site form can't send: the CSRF guard for the forward-auth cookie.
- Commands are recorded with the user who sent them and logged by the controller.
- Everything an agent reports is HTML-escaped by the page.
- Off by default.

### Transfers that delete

`sync` deletes destination files that aren't in the source. The rails — empty source refused, `max_delete`, no date-based sync destinations, and overlapping syncs refused when the controller loads its config — are described in [Transfers](Transfers#sync-safety-rails) and [Controller](Controller#overlapping-syncs). `move` deletes *source* files once uploaded; point it only at staging directories.

### Logs

rclone logs (`<paths.logs>/<unit>.log`) and the agent's and controller's own logs contain file paths and key `client_email`s, never key material or tokens.

### Reporting a vulnerability

Please don't open a public issue for a security problem; contact the maintainer privately through GitHub.

### See Also

- [Controller](Controller#behind-traefik) — routing that keeps `/v2/` and `/metrics` straight
- [Web UI](Web-UI#authentication)
- [Deployment](Deployment)
