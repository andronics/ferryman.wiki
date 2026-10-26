This walks you from nothing to a mounted shared drive with a working upload, trying everything first against a local directory so no Drive key is involved until you're ready. You run two processes: the [controller](Controller), which holds the config, and an agent, which runs its part of it. On one machine both fit side by side.

### Prerequisites

- Linux with FUSE (`/dev/fuse`, `fusermount3`)
- Python ≥ 3.13 and [uv](https://docs.astral.sh/uv/)
- rclone ≥ 1.75 on `PATH` (distribution packages are often far older — Debian ships 1.60)
- Root, for the real agent: it mounts FUSE filesystems. The controller needs no root.

### Installation

ferryman installs into a virtualenv from its lock file:

```bash
git clone https://github.com/andronics/ferryman.git && cd ferryman
export UV_PYTHON_INSTALL_DIR=/opt/uv-python   # if uv must download a Python: keep it out of /root
uv venv --python ">=3.13" /opt/ferryman
uv export --frozen --no-dev --no-emit-project -o /tmp/ferryman-requirements.txt
uv pip install --python /opt/ferryman/bin/python -r /tmp/ferryman-requirements.txt .
ln -s /opt/ferryman/bin/ferryman /usr/local/bin/ferryman
```

### A first run without Drive

rclone's `alias` backend makes any local directory look like a remote, which is the safest way to see ferryman work.

**1. A token for the agent.** The agent authenticates to the controller with a token; the controller keeps only its sha256:

```bash
mkdir -p /tmp/fm/drive /tmp/fm/mnt && echo hello > /tmp/fm/drive/hello.txt
ferryman token
```
```
token:        mJ0x9...
token_sha256: 3f1c...
```

Save the token for the agent (`echo mJ0x9... > /tmp/fm/token && chmod 600 /tmp/fm/token`) and put the sha256 in the controller's config.

**2. The controller's config**, `/tmp/fm/controller.yaml`. A **unit** says what a drive is; the agent's **binding** says how that host runs it:

```yaml
state: /tmp/fm/controller
units:
  docs:
    backend: alias                       # stands in for a shared drive
    options: {remote: /tmp/fm/drive}
agents:
  local:
    token_sha256: <token_sha256 from ferryman token>
    units:
      docs:                              # the binding: how this host runs the unit
        mounts:
          - path: /tmp/fm/mnt/docs       # absolute; ferryman creates docs, /tmp/fm/mnt must exist
    transfers:
      docs:
        unit: docs
        source: /tmp/fm/staging/docs     # required, absolute; moved into the unit on demand
```

**3. The agent's own file**, `/tmp/fm/agent.yaml`. It says where the controller is and where the agent keeps its files, nothing more:

```yaml
controller:
  url: http://127.0.0.1:8470
  token_file: /tmp/fm/token
paths:
  runtime: /tmp/fm/run
  cache: /tmp/fm/cache
  state: /tmp/fm/state
  logs: /tmp/fm/logs
```

**4. Run them.** The controller in one terminal, the agent in another:

```bash
ferryman controller -c /tmp/fm/controller.yaml     # foreground, on 127.0.0.1:8470
```
```bash
sudo ferryman -c /tmp/fm/agent.yaml verify
sudo ferryman -c /tmp/fm/agent.yaml agent          # foreground; Ctrl-C stops it cleanly
```

**Expected output:**
```
[PASS] rclone: rclone v1.75.1
[PASS] token /tmp/fm/token
[PASS] controller http://127.0.0.1:8470: config version 34b8ba86a10753b8
[PASS] 1 unit(s), 1 transfer(s), pools: none
```
```
INFO ferryman.api: API listening on /tmp/fm/run/api.sock
INFO ferryman.agent: ferryman agent ready: 1 unit(s), 1 transfer(s)
INFO ferryman.unit: unit docs: started rclone (pid 103426)
INFO ferryman.unit: unit docs: ready
INFO ferryman.unit: unit docs: dir cache refresh finished in 0s
```

In a third terminal:

```bash
cat /tmp/fm/mnt/docs/hello.txt                   # the mount
sudo ferryman -c /tmp/fm/agent.yaml status

mkdir -p /tmp/fm/staging/docs && echo up > /tmp/fm/staging/docs/up.txt
sudo ferryman -c /tmp/fm/agent.yaml run docs --dry-run   # what would move
sudo ferryman -c /tmp/fm/agent.yaml run docs              # move it
ls /tmp/fm/drive                                          # hello.txt  up.txt
```

```
UNIT                     STATE            SINCE RESTARTS  WARM                          LAST ERROR
docs                     ready        0m14s ago        0  done 0m00s, 0m14s ago

MOUNT                                            UNIT                     STATE
/tmp/fm/mnt/docs                                 docs                     mounted (rclone)

TRANSFER                 MODE  STATE            NEXT  LAST RUN
docs                     move  idle                -  0m01s ago: 1 file(s), 3B, 0 error(s)
```

Try killing the unit's rclone (`sudo kill -9 <pid from status --json>`): the supervisor detaches the dead mount and brings it back within seconds. See [Health and Supervision](Health-and-Supervision).

Then stop the controller with Ctrl-C. The agent carries on: its mount stays up, and it keeps the config it was given on disk, so even a restarted agent starts without the controller. See [Outages and the cache](Controller#outages-and-the-cache).

#### More paths, and a server, without a restart

A unit can appear at several paths, all sharing one process and one cache, and serve itself over the network. With the controller running, give the `docs` binding a second mount and a `serve` list in `/tmp/fm/controller.yaml`:

```yaml
state: /tmp/fm/controller
units:
  docs:
    backend: alias
    options: {remote: /tmp/fm/drive}
agents:
  local:
    token_sha256: <token_sha256 from ferryman token>
    units:
      docs:
        mounts:
          - path: /tmp/fm/mnt/docs
          - path: /tmp/fm/mnt/docs-ro
            read_only: true              # a kernel read-only bind of the first (root only)
        serve:
          - type: webdav
            addr: 127.0.0.1:8081         # loopback: no auth needed
    transfers:
      docs:
        unit: docs
        source: /tmp/fm/staging/docs
```

Save it. Within 10 seconds the controller reloads its file and the agent applies its new slice: only the `docs` unit restarts, because only its binding changed.

```
INFO ferryman.agent: applying config version 9f2c41d07a5e8b13
INFO ferryman.agent: unit docs: restarting for the new config
```

```bash
touch /tmp/fm/mnt/docs-ro/x                   # Read-only file system
curl -s http://127.0.0.1:8081/hello.txt       # hello: the same files over WebDAV
```

```
MOUNT                                            UNIT                     STATE
/tmp/fm/mnt/docs                                 docs                     mounted (rclone)
/tmp/fm/mnt/docs-ro                              docs                     mounted (bind, ro)

SERVE    ADDRESS                                 UNIT                     STATE
webdav   127.0.0.1:8081                          docs                     running
```

A config the controller can't load (a typo, a bad reference) changes nothing: it logs the error and keeps the previous one. See [Applying a new config](Controller#applying-a-new-config), [Units](Units#one-process-several-paths) and [Serving](Serving).

### Switching to Google Drive

1. **Service accounts.** Create one or more service accounts, add each as a member of the shared drives you want, and save each key as `<client_email>.json` (or just `<local part>.json`, e.g. `sa-01.json`; see [Key files](Key-Pools-and-Rotation#key-files)) in one directory **on the controller's host** (e.g. `/etc/ferryman/keys`, mode 0700). Agents never hold key files of their own: they lease the current key from the controller. Several keys let ferryman rotate past the daily cap; one key works but never rotates.
2. **A pool, a drive unit and its binding**, in the controller's config:

   ```yaml
   pools:
     uploads:
       keys_dir: /etc/ferryman/keys
       keys:
         - sa-01@proj.iam.gserviceaccount.com
         - sa-02@proj.iam.gserviceaccount.com
   units:
     media-tv:
       drive_id: 0AMN8oIdNrZNRUk9PVA      # the shared drive's id
       pool: uploads
   agents:
     pve-01:                              # name it after the host
       token_sha256: <token_sha256 from ferryman token>
       units:
         media-tv:
           cache_max_size: 150G
           mounts:
             - path: /pool/google/media/tv    # /pool/google must exist
       transfers:
         media-tv:
           unit: media-tv
           source: /pool/staging/tv       # not inside a mount
           schedule: "0 */4 * * *"
           min_age: 5m                    # leave files still being written
   ```

   The controller checks every key file when it starts and logs any that is missing or isn't the service account it's named after; `sudo ferryman pool` on a host shows each key's state.

3. **Verify on the host** — the controller is reachable, the token accepted, and the host's slice passes the [path rules](Units#mount-paths):

   ```bash
   ferryman verify
   ```
   ```
   [PASS] rclone: rclone v1.75.1
   [PASS] token /etc/ferryman/token
   [PASS] controller https://ferryman.example.org: config version 5d0e8a1c93b27f46
   [PASS] 1 unit(s), 1 transfer(s), pools: uploads
   ```

4. **Run both under systemd** — see [Deployment](Deployment).

Continue with [Controller](Controller) for how the config reaches every host, [Units](Units) and [Transfers](Transfers) for what each setting does, or [Examples](Examples) for complete configs.
