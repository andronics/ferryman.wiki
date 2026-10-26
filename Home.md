# ferryman

**Keep Google Drive mounted, keep uploads moving, and never hit the daily cap by hand.** ferryman supervises rclone mounts of Google Drive shared drives, serves them over WebDAV, FTP and friends, moves staged files and backups up to them, and rotates a pool of service-account keys when Drive's ~750G/day upload cap hits — switching every running mount to the next key in place, without a remount.

```yaml
# /etc/ferryman/controller.yaml
pools:
  uploads:
    keys_dir: /etc/ferryman/keys
    keys: [sa-01@proj.iam.gserviceaccount.com, sa-02@proj.iam.gserviceaccount.com]
units:
  media-tv: {drive_id: 0AMN8oIdNrZNRUk9PVA, pool: uploads}
agents:
  pve-01:
    token_sha256: 3f1c…
    units:
      media-tv:
        mounts:
          - path: /pool/google/media/tv
    transfers:
      media-tv: {unit: media-tv, source: /pool/staging/tv, schedule: "0 */4 * * *"}
```

That's a complete config. The [controller](Controller) holds it; the agent on `pve-01`, given only the controller's URL and a token, mounts the shared drive at `/pool/google/media/tv` and moves anything dropped into `/pool/staging/tv` up every four hours. A few things it's used for:

- 🎬 **Serve media libraries** from Drive to Emby, Audiobookshelf and friends, with a warm directory cache after every restart, at as many paths as they need (read-only ones included)
- 📡 **Share a drive over the network** with WebDAV, FTP(S), SFTP, S3, NFS, DLNA or restic, from the same process and cache — no FUSE needed ([Serving](Serving))
- ⬆️ **Upload staged files** without babysitting the 750G/day cap
- 🗄️ **Back up Proxmox** dumps to Drive, every node into its own folder (`proxmox/{hostname}/dump`)
- 🌐 **Run every host from one config** through the [Controller](Controller): the same drive bound differently on each host, changes applied live, one key pool for all of them, so a cap hit on one moves them all
- 📊 **Watch it all** from Prometheus, [notifications by rule](Notifications), or the [Web UI](Web-UI)

One controller, one YAML file, an agent on each host; rclone does the data path. **[Get started →](Quick-Start)**

## Table of Contents

- [Introduction](Introduction)
- [Quick Start](Quick-Start)
- **Core Concepts**
  - [Units](Units)
  - [Serving](Serving)
  - [Transfers](Transfers)
  - [Placeholders](Placeholders)
  - [Key Pools and Rotation](Key-Pools-and-Rotation)
  - [Controller](Controller)
  - [Health and Supervision](Health-and-Supervision)
  - [Upload Tuning](Upload-Tuning)
- **Control & Observability**
  - [CLI Reference](CLI-Reference)
  - [HTTP API Reference](HTTP-API-Reference)
  - [Web UI](Web-UI)
  - [Notifications](Notifications)
  - [Metrics](Metrics)
- [Security](Security)
- [In-Depth Configuration](In-Depth-Configuration)
- [Deployment](Deployment)
- [Examples](Examples)
- [Frequently Asked Questions](Frequently-Asked-Questions)
- [Troubleshooting](Troubleshooting)
- **For Developers**
  - [Contributing](Contributing)
  - [Architecture Internals](Architecture-Internals)
  - [Testing Guide](Testing-Guide)
