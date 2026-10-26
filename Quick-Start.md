This walks you from nothing to a mounted shared drive with a working upload, trying everything first against a local directory so no Drive key is involved until you're ready.

### Prerequisites

- Linux with FUSE (`/dev/fuse`, `fusermount3`)
- Python ≥ 3.13 and [uv](https://docs.astral.sh/uv/)
- rclone ≥ 1.75 on `PATH` (distribution packages are often far older — Debian ships 1.60)
- Root, for the real agent: it mounts FUSE filesystems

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

rclone's `alias` backend makes any local directory look like a remote, which is the safest way to see ferryman work. Create `/tmp/fm/config.yaml`:

```yaml
paths:
  runtime: /tmp/fm/run
  cache: /tmp/fm/cache
  state: /tmp/fm/state
  logs: /tmp/fm/logs
units:
  docs:
    backend: alias                       # stands in for a shared drive
    options: {remote: /tmp/fm/drive}
    mounts:
      - path: /tmp/fm/mnt/docs           # absolute; ferryman creates docs, /tmp/fm/mnt must exist
transfers:
  docs:
    unit: docs
    source: /tmp/fm/staging/docs         # required, absolute; moved into the unit on demand
```

```bash
mkdir -p /tmp/fm/drive /tmp/fm/mnt && echo hello > /tmp/fm/drive/hello.txt
ferryman -c /tmp/fm/config.yaml verify
sudo ferryman -c /tmp/fm/config.yaml agent      # foreground; Ctrl-C stops it cleanly
```

**Expected output:**
```
INFO ferryman.api: API listening on /tmp/fm/run/api.sock
INFO ferryman.agent: ferryman agent ready: 1 unit(s), 1 transfer(s)
INFO ferryman.unit: unit docs: started rclone (pid 103426)
INFO ferryman.unit: unit docs: ready
INFO ferryman.unit: unit docs: dir cache refresh finished in 0s
```

In a second terminal:

```bash
cat /tmp/fm/mnt/docs/hello.txt                   # the mount
sudo ferryman -c /tmp/fm/config.yaml status

mkdir -p /tmp/fm/staging/docs && echo up > /tmp/fm/staging/docs/up.txt
sudo ferryman -c /tmp/fm/config.yaml run docs --dry-run   # what would move
sudo ferryman -c /tmp/fm/config.yaml run docs              # move it
ls /tmp/fm/drive                                           # hello.txt  up.txt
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

#### More paths, and a server

A unit can appear at several paths, all sharing one process and one cache, and serve itself over the network. Give the `docs` unit a second mount and a `serve` list, then restart the agent:

```yaml
    mounts:
      - path: /tmp/fm/mnt/docs
      - path: /tmp/fm/mnt/docs-ro
        read_only: true                  # a kernel read-only bind of the first (root only)
    serve:
      - type: webdav
        addr: 127.0.0.1:8081             # loopback: no auth needed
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

See [Units](Units#one-process-several-paths) and [Serving](Serving).

### Switching to Google Drive

1. **Service accounts.** Create one or more service accounts, add each as a member of the shared drives you want, and save each key as `<client_email>.json` in one directory (e.g. `/etc/ferryman/keys`, mode 0700). Several keys let ferryman rotate past the daily cap; one key works but never rotates.
2. **A pool and a drive unit:**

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
       cache_max_size: 150G
       mounts:
         - path: /pool/google/media/tv    # /pool/google must exist
   transfers:
     media-tv:
       unit: media-tv
       source: /pool/staging/tv           # not inside a mount
       schedule: "0 */4 * * *"
       min_age: 5m                        # leave files still being written
   ```

3. **Verify** — every key file is parsed and checked against its `client_email`, and every mount path and source against the [path rules](Units#mount-paths):

   ```bash
   ferryman -c /etc/ferryman/config.yaml verify
   ```
   ```
   [PASS] rclone: rclone v1.75.1
   [PASS] pool uploads: 2 key(s)
   [PASS] 1 unit(s), 1 transfer(s)
   ```

4. **Run it under systemd** — see [Deployment](Deployment).

Continue with [Units](Units) and [Transfers](Transfers) for what each setting does, or [Examples](Examples) for complete configs.
