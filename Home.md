# ferryman

**Keep Google Drive mounted, keep uploads moving, and never hit the daily cap by hand.** ferryman supervises rclone mounts of Google Drive shared drives, serves them over WebDAV, FTP and friends, moves staged files and backups up to them, and rotates a pool of service-account keys when Drive's ~750G/day upload cap hits — switching every running mount to the next key in place, without a remount.

```yaml
pools:
  uploads:
    keys_dir: /etc/ferryman/keys
    keys: [sa-01@proj.iam.gserviceaccount.com, sa-02@proj.iam.gserviceaccount.com]
units:
  media-tv:
    drive_id: 0AMN8oIdNrZNRUk9PVA
    pool: uploads
    mounts:
      - path: /pool/google/media/tv
transfers:
  media-tv: {unit: media-tv, source: /pool/staging/tv, schedule: "0 */4 * * *"}
```

That's a complete config: `/pool/google/media/tv` is a mounted shared drive, and anything dropped into `/pool/staging/tv` is moved up every four hours. A few things it's used for:

- 🎬 **Serve media libraries** from Drive to Emby, Audiobookshelf and friends, with a warm directory cache after every restart, at as many paths as they need (read-only ones included)
- 📡 **Share a drive over the network** with WebDAV, FTP(S), SFTP, S3, NFS, DLNA or restic, from the same process and cache — no FUSE needed ([Serving](Serving))
- ⬆️ **Upload staged files** without babysitting the 750G/day cap
- 🗄️ **Back up Proxmox** dumps to Drive, one config for every node (`proxmox/{hostname}/dump`)
- 🌐 **Share one key pool** between several hosts through the [Coordinator](Coordinator), so a cap hit on one moves them all
- 📊 **Watch it all** from Prometheus, mail alerts, or the [Web UI](Web-UI)

One daemon, one YAML file, rclone does the data path. **[Get started →](Quick-Start)**

## Table of Contents

- [Introduction](Introduction)
- [Quick Start](Quick-Start)
- **Core Concepts**
  - [Units](Units)
  - [Serving](Serving)
  - [Transfers](Transfers)
  - [Placeholders](Placeholders)
  - [Key Pools and Rotation](Key-Pools-and-Rotation)
  - [Coordinator](Coordinator)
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
