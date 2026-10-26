The agent turns state changes worth a person's attention into **events**, keeps a short history of them, and sends the important ones by mail, a JSON webhook, or both.

### Events

| Event | Severity | When |
|-------|----------|------|
| `unit.failed` | error | A unit's process died, failed to start, or failed the [health check](Health-and-Supervision#the-health-check) |
| `unit.recovered` | info (recovery) | That unit is ready again |
| `mount.lost` | warning | One of a unit's other mount paths (an rc mount or read-only bind) couldn't be mounted, or was lost and is being [re-mounted in place](Health-and-Supervision#the-health-check). Subject `<unit>:<path>`. |
| `mount.recovered` | info (recovery) | That path is mounted again |
| `serve.lost` | warning | A unit's [server](Serving) couldn't start, or stopped and is being restarted in place. Subject `<unit>:<type>@<addr>`. |
| `serve.recovered` | info (recovery) | That server runs again |
| `warm.failed` | warning | A unit's [warm-up](Units#warm-up) failed twice |
| `warm.done` | info (recovery) | A warm-up finished |
| `transfer.failed` | error | A transfer run failed (dry runs excluded) |
| `transfer.blocked` | error | The coordinator refused a transfer's [claim](Coordinator#transfer-claims) |
| `transfer.recovered` | info (recovery) | A failing transfer succeeded |
| `pool.rotated` | info | A pool moved to its next key (from this agent's cap hit or `rotate`) |
| `pool.exhausted` | error | Every key in a pool has hit the cap |
| `coordinator.unreachable` | warning | A coordinator pool's lease or watch failed |
| `coordinator.recovered` | info (recovery) | The coordinator answers again |
| `tune.failed` | error | An [upload tune](Upload-Tuning) failed (probe process died, cap hit, runaway memory) |
| `tune.drift` | warning | Several large transfer runs in a row ran well below the tuning profile's rate ([drift](Upload-Tuning#drift)) |
| `tune.done` | info (recovery) | A tune finished |
| `tune.recovered` | info (recovery) | A transfer ran at the profile's rate again |

Every event is kept (the last 200) whether or not anything is sent:

```bash
ferryman events --limit 5
```
```
2026-10-25 01:07:09  INFO     warm.done docs: took 0s
2026-10-25 01:07:40  ERROR    unit.failed docs: rclone exited with -9
2026-10-25 01:07:41  ERROR    transfer.failed dump: /var/lib/vz/dump is empty; a sync from it would ...
2026-10-25 01:07:46  INFO     unit.recovered docs: ready again
2026-10-25 01:07:46  INFO     warm.done docs: took 0s
```

The last 20 also travel in the agent's report to the [Web UI](Web-UI).

### Configuring delivery

```yaml
notify:
  level: warning      # info | warning | error: the least severe to send
  batch: 60           # seconds to collect events into one message
  repeat: 21600       # re-send a problem still open after this long
  mail:
    to: [ops@example.org]
    from: ferryman@pve-01.example.org     # default ferryman@<hostname>
    sendmail: /usr/sbin/sendmail          # the default
  webhook:
    url: https://hooks.example.org/ferryman
    headers: {Authorization: Bearer xyz}
```

With neither `mail` nor `webhook`, events are only recorded. `ferryman verify` checks the sendmail binary exists.

### What gets sent

- **Batched.** The first event starts a `batch`-second window; everything in it goes out as one message. A network blip that restarts twenty units produces one mail.
- **Problems are sent once.** An open problem — a unit crash-looping, a transfer failing every run — is sent the first time and then at most every `repeat` seconds while it stays open. A problem is identified by family (`unit`, `mount`, `serve`, `transfer`, `pool`, `warm`, `coordinator`) and subject, so `transfer.blocked` and `transfer.failed` for the same transfer count as one problem.
- **Recoveries only follow sent problems.** `unit.recovered` is sent only if the matching `unit.failed` was. Below-`level` problems never open, so their recoveries are never sent either.
- **Info events** (rotations) are sent only with `level: info`, every time.
- **On shutdown** anything queued is flushed before the agent exits.

Failures to deliver are logged (`notify: mail failed: ...`) and never stop the agent.

### Mail

A plain-text message through `sendmail -t -oi` — the host's postfix or any sendmail-compatible MTA:

```
Subject: [ferryman] pve-01: 2 problem(s), 1 recovered
To: ops@example.org

2026-10-25 01:07:40  ERROR    unit.failed docs: rclone exited with -9
2026-10-25 01:07:41  ERROR    transfer.failed dump: unit backups is not ready (backoff)
2026-10-25 01:07:46  INFO     unit.recovered docs: ready again
```

A single event gets a specific subject: `[ferryman] pve-01: unit failed docs`.

### Webhook

A JSON POST; any 2xx is success:

```json
{
  "host": "pve-01",
  "title": "[ferryman] pve-01: unit failed docs",
  "text": "2026-10-25 01:07:40  ERROR    unit.failed docs: rclone exited with -9\n",
  "events": [
    {"kind": "unit.failed", "subject": "docs", "message": "rclone exited with -9",
     "severity": "error", "resolves": false, "at": 1792886860.1}
  ]
}
```

In a pod with no MTA, the webhook is the way out — point it at a small relay into ntfy, Gotify, Slack or mail.

### See Also

- [Metrics](Metrics) — alerting from Prometheus instead
- [Health and Supervision](Health-and-Supervision) — what triggers `unit.*`
- [Troubleshooting](Troubleshooting#issue-no-notifications-arrive)
