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
roots:
  local: /tmp/fm/local      # staged files
  remote: /tmp/fm/remote    # mounts
units:
  docs:
    mountpoint: docs
    backend: alias                       # stands in for a shared drive
    options: {remote: /tmp/fm/drive}
transfers:
  docs: {unit: docs}                     # move local/docs -> the unit, on demand
```

```bash
mkdir -p /tmp/fm/drive && echo hello > /tmp/fm/drive/hello.txt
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
cat /tmp/fm/remote/docs/hello.txt                # the mount
sudo ferryman -c /tmp/fm/config.yaml status

mkdir -p /tmp/fm/local/docs && echo up > /tmp/fm/local/docs/up.txt
sudo ferryman -c /tmp/fm/config.yaml run docs --dry-run   # what would move
sudo ferryman -c /tmp/fm/config.yaml run docs              # move it
ls /tmp/fm/drive                                           # hello.txt  up.txt
```

```
UNIT                     STATE            SINCE RESTARTS  WARM                          LAST ERROR
docs                     ready        0m14s ago        0  done 0m00s, 0m14s ago

TRANSFER                 MODE  STATE            NEXT  LAST RUN
docs                     move  idle                -  0m01s ago: 1 file(s), 3B, 0 error(s)
```

Try killing the unit's rclone (`sudo kill -9 <pid from status --json>`): the supervisor detaches the dead mount and brings it back within seconds. See [Health and Supervision](Health-and-Supervision).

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
       mountpoint: media/tv
       pool: uploads
       cache_max_size: 150G
   transfers:
     media-tv:
       unit: media-tv
       schedule: "0 */4 * * *"
       min_age: 5m                        # leave files still being written
   ```

3. **Verify** — every key file is parsed and checked against its `client_email`:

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
