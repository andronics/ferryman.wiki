ferryman handles service-account keys that can read and write whole shared drives, runs as root, and mounts filesystems. This page is where each secret lives, who can reach each surface, and what to keep off the network.

### Keys

- **Local pools** read keys from `keys_dir` as `<client_email>.json`. Keep the directory root-only (0700, files 0600). Keys stored with git-crypt must be decrypted on the host; an encrypted file fails validation before rclone ever sees it.
- **Each unit's `rclone.conf`** (in `<paths.runtime>/units/<unit>/`, mode 0600) holds the *path* to the current key, never its contents.
- **Coordinator pools** keep key files on the coordinator only. An agent receives the current key's credentials in a lease and writes them to a 0600 file under `<paths.runtime>/keys/<pool>/` (directory 0700) because rclone's `backend set` needs a file. Keys the pool has moved off are deleted immediately; all of them are deleted when the agent stops. Put `paths.runtime` on tmpfs (`/run` is) so they never touch disk.

That's how the rule "the drive-wide key never enters Kubernetes" can be kept with an agent in the cluster: key files stay on the coordinator outside it, and only the agent's runtime memory-backed directory holds a lease.

### The agent

- **Runs as root.** It mounts FUSE filesystems (`/dev/fuse`, `CAP_SYS_ADMIN`) and writes under the roots. `contrib/ferryman.service` has no sandboxing; a hardened unit hasn't been tested.
- **Control socket** `<paths.runtime>/api.sock`, mode `api.socket_mode` (0660), inside the runtime directory ferryman creates 0700 — in practice root-only. Anyone who can reach it can restart units, run transfers, rotate pools and throttle.
- **rclone rc sockets** run with `--rc-no-auth` (required for `vfs/refresh`); their only protection is living in that 0700 directory. There is no TCP rc listener.
- **The optional TCP listener** (`api.listen`) serves `/healthz`, `/readyz` and `/metrics` without auth and nothing else. Metrics expose unit, transfer and pool names and the current key's `client_email` — not secrets, but bind it to an internal address.

### Coordinator

- **Agent auth** is a bearer token per agent. The coordinator config stores only sha256 hashes; tokens are compared in constant time against every agent, and each agent is limited to its listed pools (403 otherwise). Generate with `ferryman token`; keep the agent's `token_file` 0600.
- **Plain HTTP.** The coordinator expects Traefik to terminate TLS. Leases carry key credentials, so the **Traefik → coordinator hop carries keys unencrypted**: bind the coordinator to `127.0.0.1` when Traefik runs on the same host, otherwise keep that hop on a trusted network.
- **`/metrics` and `/healthz` are unauthenticated.** Don't route them through Traefik.
- **State** in `state` (pool rotation state, claims) contains no secrets.

### Web UI

- No login of its own: it trusts the auth proxy's user header (`ui.user_header`, `X-authentik-username` by default) and refuses requests without it. Anyone who can reach the coordinator's port *directly* can forge that header — which is one more reason only Traefik may reach it.
- Every POST needs `X-Ferryman-UI: 1`, which a cross-site form can't send: the CSRF guard for the forward-auth cookie.
- Commands are recorded with the user who sent them and logged by the coordinator.
- Everything an agent reports is HTML-escaped by the page.
- Off by default.

### Transfers that delete

`sync` deletes destination files that aren't in the source. The rails — empty source refused, `max_delete`, no date-based sync destinations, coordinator claims that refuse overlapping syncs — are described in [Transfers](Transfers#sync-safety-rails). `move` deletes *source* files once uploaded; point it only at staging directories.

### Logs

rclone logs (`<paths.logs>/<unit>.log`) and the agent's own log contain file paths and key `client_email`s, never key material or tokens.

### Reporting a vulnerability

Please don't open a public issue for a security problem; contact the maintainer privately through GitHub.

### See Also

- [Coordinator](Coordinator#behind-traefik) — routing that keeps `/v1/` and `/metrics` straight
- [Web UI](Web-UI#authentication)
- [Deployment](Deployment)
