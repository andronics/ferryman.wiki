One binary, three roles: `ferryman agent` is the daemon, `ferryman coordinator` is the [coordinator](Coordinator), and every other command is a client of the local agent's unix socket (except `verify` and `token`, which work offline).

### Global options

| Option | Env | Default | Description |
|--------|-----|---------|-------------|
| `-c`, `--config` | `FERRYMAN_CONFIG` | `/etc/ferryman/config.yaml` | Agent config. Client commands read it only to find the socket. |
| `--socket` | `FERRYMAN_SOCKET` | `<paths.runtime>/api.sock` | Talk to this socket instead |
| `--json` | | off | Print the raw API response |

Global options go **before** the command: `ferryman --json status`, `ferryman -c /tmp/fm.yaml run docs`.

The socket lives in the 0700 runtime directory, so in practice client commands run as root (`sudo ferryman status`).

### Daemons

#### `ferryman agent [--log-level LEVEL]`

Runs the agent in the foreground. Logs go to stderr; under systemd (`JOURNAL_STREAM` set) timestamps are left to the journal. Refuses to start if another agent is listening on the socket, or if any of the path checks `verify` runs fails (an unset `{env:NAME}` [placeholder](Placeholders), an unsafe mount path, a source overlapping a mount, a missing secret file).

#### `ferryman coordinator [-c FILE] [--log-level LEVEL]`

Runs the coordinator. `-c` defaults to `$FERRYMAN_COORDINATOR_CONFIG` or `/etc/ferryman/coordinator.yaml`.

### Offline

#### `ferryman verify`

Checks the config without the agent: the rclone binary, the coordinator token file, every local pool's key files, `sendmail` if mail notifications are on, and the paths as they expand on this host. Exits 1 on any failure.

The path checks (the same ones the agent runs at start):

- every mount path's and transfer's placeholders expand;
- no mount path on or under a system directory, or overlapping ferryman's own `paths.*` ([rules](Units#mount-paths));
- no path mounted twice, and no mount inside another;
- no transfer `source` inside a mount, or containing one;
- every server's `pass_file`, `htpasswd`, `cert` and `key` exists, and `pass_file` and `key` aren't readable by everyone ([Serving](Serving)).

```
[PASS] rclone: rclone v1.75.1
[PASS] coordinator https://ferryman.example.org: token /etc/ferryman/token
[PASS] pool uploads: served by the coordinator
[FAIL] pool local-keys: 2 key(s)
  - pool local-keys: /etc/ferryman/keys/sa-02@proj.iam.gserviceaccount.com.json is not a service-account key for sa-02@...
[PASS] notify: mail to ops@example.org via /usr/sbin/sendmail
[FAIL] unit media-tv: mount path /srv is a system directory: mounting there would hide what is in it
[FAIL] unit media-photos: ftp serve on 0.0.0.0:2121: pass_file /etc/ferryman/secrets/photos-ftp is readable by everyone
[PASS] 6 unit(s), 3 transfer(s)
```

#### `ferryman token`

Generates an agent token and its sha256 for the coordinator config. See [Coordinator](Coordinator#tokens).

### Status

| Command | What it shows |
|---------|---------------|
| `ferryman status` | Every unit (state, since, restarts, warm-up, last error); a MOUNT section with every mount path, its unit and state (`mounted (rclone)`, `mounted (bind, ro)`, `failed: ...`); a SERVE section with every server's type, address, unit and state; read settings that differ from the built-ins; and every transfer (mode, state, next run, last run) |
| `ferryman stats [PATTERN]` | Live rclone stats per ready unit: speed, bytes, files, errors, last error |
| `ferryman jobs [PATTERN]` | rc jobs running inside each unit's process (transfers, warm-ups) |
| `ferryman pool` | Every pool's keys: current, exhausted until when, key file ok (a bad one is skipped) |
| `ferryman events [--limit N]` | Recent [events](Notifications) — failures, recoveries, rotations — newest last (default 50) |
| `ferryman health` | Runs the [health check](Health-and-Supervision#the-health-check) now and prints each unit's verdict, including any mount re-made or server restarted in place |

`PATTERN` selects units: a glob (`media-*`), a comma list (`media-tv,media-movies`), an exact name, or nothing for all.

### Actions

| Command | What it does |
|---------|--------------|
| `ferryman run TRANSFER [--dry-run] [--no-wait]` | Run a transfer now. `--dry-run` sets rclone's DryRun; `--no-wait` returns once started. Exits 1 if the run fails. `ferryman sync` is a hidden alias. |
| `ferryman restart UNIT` | Restart a unit's rclone process, with all its mounts and servers |
| `ferryman rotate POOL` | Move the pool to its next usable key and every running unit onto it. The key it leaves keeps its quota; fails if no other key is usable. |
| `ferryman tune [--unit U] [--dry-run] [--apply\|--suggest] [--no-wait]` | [Measure upload throughput](Upload-Tuning) and store a profile; apply it with `--apply` (default: `tuning.apply`). `--dry-run` prints the probe plan and the most it could upload. Probes count against the key's daily cap. |
| `ferryman tune --use-latest` | Apply the latest stored profile without probing |
| `ferryman tune --show` | The latest and active profiles, a running tune's progress, and each unit's chunk size and transfer's transfers/checkers with where they come from |
| `ferryman throttle PATTERN RATE` | `core/bwlimit` on matching ready units: `10M`, `5M:1M` (upload:download), or `off`. Lasts until the process restarts. |

### Exit codes and errors

Commands exit 0 on success and 1 on failure, with the agent's error in red on stderr:

```
$ ferryman run pve-dump
transfer pve-dump failed: unit backups is not ready (backoff)
$ ferryman restart nope
not found: nope
$ ferryman status
cannot reach the agent on /run/ferryman/api.sock: [Errno 2] No such file or directory
```

### See Also

- [HTTP API Reference](HTTP-API-Reference) — what each command calls
- [Transfers](Transfers#running-on-demand) — run semantics
