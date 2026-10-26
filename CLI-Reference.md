One binary, four roles: `ferryman agent` is the daemon on each host, `ferryman controller` is the [controller](Controller), `verify`, `token` and `migrate` work without a running agent, and every other command is a client of the local agent's unix socket.

### Global options

| Option | Env | Default | Description |
|--------|-----|---------|-------------|
| `-c`, `--config` | `FERRYMAN_CONFIG` | `/etc/ferryman/agent.yaml` | The agent's own file. Client commands read it only to find the socket. |
| `--socket` | `FERRYMAN_SOCKET` | `<paths.runtime>/api.sock` | Talk to this socket instead |
| `--json` | | off | Print the raw API response |

Global options go **before** the command: `ferryman --json status`, `ferryman -c /tmp/fm/agent.yaml run docs`.

The socket lives in the 0700 runtime directory, so in practice client commands run as root (`sudo ferryman status`).

### Daemons

#### `ferryman agent [--log-level LEVEL]`

Runs the agent in the foreground. Logs go to stderr; under systemd (`JOURNAL_STREAM` set) timestamps are left to the journal.

At start it asks the controller for its [slice](Controller#slices) (10s timeout) and checks it on the host: placeholders expand, the [path rules](Units#mount-paths), secret files, ports against its own `api.listen`. Then:

| Controller | Cached slice (`<paths.state>/controller/slice.json`) | What happens |
|------------|------------------------------------------------------|--------------|
| Answers, slice passes | — | Starts from it and caches it |
| Answers, slice fails the host checks | Yes | Starts from the cached one; the new one is reported `rejected` |
| Answers, slice fails the host checks | No | Exits 1: `the controller's config for this host can't run here, and there is no previous one to fall back on` |
| Unreachable (or the token is refused) | Yes | Starts from the cached one; see [Outages and the cache](Controller#outages-and-the-cache) |
| Unreachable | No | Waits and retries, 5s doubling to 60s. Nothing runs yet, not even the API: client commands and `/readyz` don't answer. |

Once running it follows the controller with a long poll and [applies new slices in place](Controller#applying-a-new-config). It refuses to start if another agent is listening on the socket.

#### `ferryman controller [-c FILE] [--log-level LEVEL]`

Runs the controller. `-c` defaults to `$FERRYMAN_CONTROLLER_CONFIG` or `/etc/ferryman/controller.yaml`. It refuses to start on a config that fails to load. Once running it re-reads the file on `SIGHUP` (`systemctl reload ferryman-controller`) and whenever the file changes; an invalid new config leaves the previous one in force. See [Reloading the controller](Controller#reloading-the-controller).

`ferryman coordinator` was renamed in 0.3. It's kept as a hidden command that only says so:

```
`ferryman coordinator` was renamed in 0.3: run `ferryman controller` (config: controller.yaml, state: /var/lib/ferryman-controller)
```

### Without the agent

#### `ferryman verify`

Checks this host against the controller, without the agent: the rclone binary, the token file, the controller, and the slice the controller has for this host, built and checked exactly as the agent would. Exits 1 on any failure.

The slice checks (the same ones the agent runs on every slice it applies):

- every mount path's and transfer's placeholders expand;
- no mount path on or under a system directory, or overlapping ferryman's own `paths.*` ([rules](Units#mount-paths));
- no path mounted twice, and no mount inside another;
- no transfer `source` inside a mount, or containing one;
- every server's `pass_file`, `htpasswd`, `cert`, `key` and `host_key` exists, and `pass_file`, `key` and `host_key` aren't readable by everyone ([Serving](Serving)).

```
[PASS] rclone: rclone v1.75.1
[PASS] token /etc/ferryman/token
[PASS] controller https://ferryman.example.org: config version 34b8ba86a10753b8
[FAIL] unit media-tv: mount path /srv is a system directory: mounting there would hide what is in it
[FAIL] unit media-photos: ftp serve on 0.0.0.0:2121: pass_file /etc/ferryman/secrets/photos-ftp is readable by everyone
```

A passing host ends with `[PASS] 6 unit(s), 3 transfer(s), pools: uploads`. If the controller can't be reached, `verify` checks the cached slice instead and says so:

```
[WARN] controller https://ferryman.example.org: controller unreachable: ...; checking the config cached at /var/lib/ferryman/controller/slice.json (version 34b8ba86a10753b8)
```

Key files are checked on the controller, which holds them, at its start; `ferryman pool` shows bad ones.

#### `ferryman token`

Generates an agent token and its sha256: the token for the agent's `token_file`, the hash for `agents.<name>.token_sha256` in the controller's config. See [Controller](Controller#agents-and-tokens).

#### `ferryman migrate HOST=CONFIG... [--coordinator FILE] [--controller-url URL] [--out DIR]`

Turns 0.2 (and 0.1) configs into 0.3: one `HOST=CONFIG` per host, naming the agent and its 0.2 agent config, plus the 0.2 coordinator's config if there was one.

| Option | Default | |
|--------|---------|-|
| `--coordinator` | — | The 0.2 coordinator's config: its pools, probes and agent tokens carry over |
| `--controller-url` | — | The controller's URL for each host's `agent.yaml`, needed for hosts that had no coordinator |
| `--out` | `ferryman-0.3` | Where to write |

It writes `<out>/controller.yaml` (0640), `<out>/agents/<host>.yaml` for each host, and `<out>/tokens/<host>` (0600) for each host that had no coordinator token. Then it prints where each file goes and notes on what to do by hand (key files to copy to the controller, the state directory to move):

```
wrote ferryman-0.3/controller.yaml
wrote ferryman-0.3/agents/pve-01.yaml
wrote ferryman-0.3/tokens/pve-01

pve-01: install ferryman-0.3/agents/pve-01.yaml as /etc/ferryman/agent.yaml; its new token is in ferryman-0.3/tokens/pve-01
note: controller state: mv /var/lib/ferryman-coordinator /var/lib/ferryman-controller (pool rotation state and probes)
note: pool uploads: copy its key files from pve-01:/etc/ferryman/keys to the controller's /etc/ferryman/keys
```

It refuses (exit 1, `cannot migrate:` and the reasons) when two hosts define one unit name differently, or one pool name with different keys. The whole procedure is in [Deployment → 0.2 to 0.3](Deployment#02-to-03).

### Status

| Command | What it shows |
|---------|---------------|
| `ferryman status` | Every unit (state, since, restarts, warm-up, last error); a MOUNT section with every mount path, its unit and state (`mounted (rclone)`, `mounted (bind, ro)`, `failed: ...`); a SERVE section with every server's type, address, unit and state; read settings that differ from the built-ins, with where each comes from (`binding`, `unit`, `defaults`); and every transfer (mode, state, next run, last run) |
| `ferryman stats [PATTERN]` | Live rclone stats per ready unit: speed, bytes, files, errors, last error |
| `ferryman jobs [PATTERN]` | rc jobs running inside each unit's process (transfers, warm-ups) |
| `ferryman pool` | The pools this host's units use, as the controller sees them: current key, exhausted until when, key file ok (a bad one is skipped) |
| `ferryman events [--limit N]` | This agent's recent [events](Notifications#events) — failures, recoveries, rotations — newest last (default 50, at most the last 200). The controller keeps every agent's. |
| `ferryman health` | Runs the [health check](Health-and-Supervision#the-health-check) now and prints each unit's verdict, including any mount re-made or server restarted in place |

`PATTERN` selects units: a glob (`media-*`), a comma list (`media-tv,media-movies`), an exact name, or nothing for all.

### Actions

| Command | What it does |
|---------|--------------|
| `ferryman run TRANSFER [--dry-run] [--no-wait]` | Run a transfer now. `--dry-run` sets rclone's DryRun; `--no-wait` returns once started. Exits 1 if the run fails. `ferryman sync` is a hidden alias. |
| `ferryman restart UNIT` | Restart a unit's rclone process, with all its mounts and servers |
| `ferryman rotate POOL` | Move the pool to its next usable key, on the controller, and every running unit onto it (on every host). The key it leaves keeps its quota; fails if no other key is usable. |
| `ferryman tune [--unit U] [--dry-run] [--apply\|--suggest] [--no-wait]` | [Measure upload throughput](Upload-Tuning) and store a profile; apply it with `--apply` (default: `tuning.apply`). `--dry-run` prints the probe plan and the most it could upload. Probes count against the key's daily cap. |
| `ferryman tune --use-latest` | Apply the latest stored profile without probing |
| `ferryman tune --show` | The latest and active profiles, a running tune's progress, and each unit's chunk size and transfer's transfers/checkers with where they come from |
| `ferryman throttle PATTERN RATE` | `core/bwlimit` on matching ready units: `10M`, `5M:1M` (upload:download), or `off`. Lasts until the process restarts. |

What the agent runs — units, transfers, settings — is changed in the controller's config, not from the CLI. See [Controller](Controller#applying-a-new-config).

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
- [Controller](Controller) — where the config lives now
- [Transfers](Transfers#running-on-demand) — run semantics
