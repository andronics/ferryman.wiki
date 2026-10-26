Every agent turns state changes worth a person's attention into **events** and delivers them all to the [controller](Controller). Agents never notify anyone themselves, not even while the controller is unreachable. The controller stores every agent's events and its own, and its **rules** decide which become a mail or a webhook call, through which **channels**.

```
agent: event → outbox (on disk) → POST /v2/events → controller: event store → rules → problems → channels
```

### Events

An agent emits these:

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
| `transfer.recovered` | info (recovery) | A failing transfer succeeded |
| `pool.rotated` | info | A pool moved to its next key (from this agent's cap hit or `rotate`) |
| `pool.exhausted` | error | Every key in a pool has hit the cap, as this agent found on a cap hit |
| `controller.unreachable` | warning | A lease or watch on the controller failed. Delivered once the controller is back. |
| `controller.recovered` | info (recovery) | The controller answers again |
| `tune.failed` | error | An [upload tune](Upload-Tuning) failed (probe process died, cap hit, runaway memory) |
| `tune.drift` | warning | Several large transfer runs in a row ran well below the tuning profile's rate ([drift](Upload-Tuning#drift)) |
| `tune.done` | info (recovery) | A tune finished |
| `tune.recovered` | info (recovery) | A transfer ran at the profile's rate again |
| `events.dropped` | error | The [outbox](#the-outbox) filled up during a long outage and dropped its oldest events. Says how many, and from when to when. |

The controller raises these itself (`agent` is `controller`):

| Event | Severity | When |
|-------|----------|------|
| `agent.silent` | warning | An agent hasn't reported for `events.silent_after` (120s), or not since the controller started. Subject: the agent. |
| `agent.recovered` | info (recovery) | That agent reports again |
| `agent.config_rejected` | error | An agent refused its [slice](Controller#slices): the message has the version, the version still in force, and the error |
| `agent.config_applied` | info (recovery) | That agent has applied a slice since |
| `config.invalid` | error | A reload of the controller's config failed; the previous config stays in force ([Reloading](Controller#reloading-the-controller)) |
| `config.reloaded` | info (recovery) | The file is valid again and in force |
| `pool.exhausted` | error | Every key in a pool is capped |
| `pool.recovered` | info (recovery) | A key in that pool can upload again (its window ended, or a probe found it) |
| `probe.recovered` | info | A [probe](Key-Pools-and-Rotation#probing-exhausted-keys) returned a key early |

The agent's own events in 0.2, `coordinator.unreachable`/`coordinator.recovered`, are now `controller.*`, and `transfer.blocked` is gone with transfer claims.

Each agent keeps its own last 200 events, whether or not they've been delivered:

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

The controller keeps every agent's in `<state>/events.jsonl`, for `events.retention_days` (30) — trimmed when the controller starts — and shows the latest in the [Web UI](Web-UI)'s events table.

### The outbox

An agent writes every event to its **outbox**, `<paths.state>/controller/outbox.jsonl` (0600), before anything else happens with it, and flushes it to disk. A sender loop posts the outbox to the controller's `/v2/events`, oldest first, in batches of up to 500, and removes a batch only once the controller acknowledges it.

- **Through outages.** If the controller is down, events wait in the outbox, through an agent restart too, and arrive late with the time they happened. A failed post is retried from the first unacknowledged event, after 5s, doubling to 60s: nothing is skipped or reordered.
- **Numbered.** Each event gets a sequence number, kept in `outbox.meta` beside it, so numbering carries on across restarts. The controller stores events by agent, outbox and sequence number, so a batch sent twice (a lost acknowledgement) is stored once. An agent whose state directory was wiped starts a new outbox, with a new id, and isn't mistaken for one repeating itself.
- **Bounded.** The outbox keeps the newest 10,000 events from the last 7 days. When it's full, the oldest are dropped and an `events.dropped` event records how many and from when, so the gap shows on the controller.

The `ferryman_events_undelivered` [metric](Metrics) counts what's waiting.

### Channels

Channels say how to reach someone. Each is exactly one of `smtp`, `sendmail` or `webhook`:

```yaml
notify:
  channels:
    ops:
      smtp:
        host: smtp.example.org
        port: 587
        starttls: true
        user: ferryman
        pass_file: /etc/ferryman/smtp.pass
        from: ferryman@example.org
        to: [ops@example.org]
    ha:
      webhook:
        url: https://ha.example.org/api/webhook/ferryman
        headers: {Authorization: Bearer xyz}
    local:
      sendmail: {to: [root]}
```

| Type | Field | Default | |
|------|-------|---------|-|
| `smtp` | `host` | *(required)* | |
| | `port` | `587` | |
| | `starttls` | `true` | STARTTLS on a plain connection |
| | `ssl` | `false` | TLS from the start (465). Set `starttls: false` with it: they're alternatives. |
| | `user`, `pass_file` | — | Together. The password is read from the file at each send. |
| | `from` | *(required)* | |
| | `to` | *(required)* | List of addresses |
| `sendmail` | `sendmail` | `/usr/sbin/sendmail` | Called as `sendmail -t -oi` on the controller's host |
| | `from` | `ferryman@<controller's host name>` | |
| | `to` | *(required)* | List of addresses |
| `webhook` | `url` | *(required)* | Receives a JSON POST; any 2xx is success |
| | `headers` | `{}` | e.g. `Authorization` |

The controller usually runs in a container or a sandboxed unit with no MTA, so `smtp` is the usual way to send mail. With no channels, nothing is sent; events are still stored.

### Rules

Rules say what is worth sending, and to which channels:

```yaml
notify:
  batch: 60                         # collect this long, then one message per channel
  repeat: 6h                        # re-send a problem still open after this long
  channels:
    ops: {smtp: {host: smtp.example.org, from: ferryman@example.org, to: [ops@example.org]}}
    ha: {webhook: {url: https://ha.example.org/api/webhook/ferryman}}
  rules:
    - name: errors                  # every error, once, then every `repeat`
      match: {severity: error}
      send: [ops]
    - name: crash-loop              # 3 failures of one unit on one agent in 15 minutes
      match: {kind: unit.failed}
      when: {count: 3, within: 15m, per: [agent, subject]}
      send: [ops, ha]
    - name: down-everywhere         # every agent bound to the unit failed it within 5 minutes
      match: {kind: unit.failed}
      when: {agents: all-bound, within: 5m}
      send: [ha]
    - name: quiet-agent
      match: {kind: agent.silent, agent: controller}
      send: [ha]
```

| Field | | |
|-------|-|-|
| `name` | *(required)* | Unique |
| `match` | `{}` (everything) | `kind`, `severity`, `agent`, `subject`; all that are set must hold. `kind`, `agent` and `subject` are exact or globs (`unit.*`, `pve-*`); `severity` is the least that matches (`info`, `warning`, `error`). The controller's own events have `agent: controller`. |
| `when` | — | Without it, every matching event fires the rule. With it, the rule fires once the condition holds within `within`: |
| `when.count` | | N matching events |
| `when.agents` | | Matching events from N distinct agents, or `all-bound`: from every agent the subject unit is bound to (for events whose subject is a unit, such as `unit.failed`) |
| `when.within` | *(required with `when`)* | The window: seconds, or `90s`, `15m`, `6h`, `2d` |
| `when.per` | `[agent, subject]` with `count`; `[subject]` with `agents` | Count separately for each value of these fields (`agent`, `subject`, `kind`). `agents` can't be counted per agent. |
| `send` | *(required)* | Channel names |

Set exactly one of `count` and `agents`. Windows count events by when they **happened**, not when they arrived, so a backlog delivered at once doesn't look like a burst.

**The default rule.** With `rules` unset (`null`), one rule named `default` sends every `warning` and `error` to every channel: what a 0.2 agent did with `level: warning`. `rules: []` sends nothing.

`batch` and `repeat` take seconds or a duration (`60`, `6h`). A config with a rule naming an unknown channel, two rules with one name, or a `when` with both or neither of `count` and `agents` fails to load. See [In-Depth Configuration](In-Depth-Configuration#notify).

### Problems and recoveries

A firing rule on a `warning` or `error` event opens a **problem**, keyed by the rule, the event's family (`unit`, `mount`, `serve`, `transfer`, `pool`, `warm`, `tune`, `agent`, `config`, …) and its `per` values (by default the agent and the subject).

- **Sent once.** A new problem is sent at once (in the next batch). While it stays open, further matches only count; it's sent again, with the count and since when, at most every `repeat` (6h).
- **Closed by its recovery.** A recovery event of the same family, agent and subject (`unit.recovered` for `unit.failed`) closes it and is sent to the same channels. A recovery is sent only if its problem was: nothing announces the end of something nobody was told about.
- **Info events** that aren't recoveries open nothing: each match is sent, every time.
- **Kept.** Open problems are kept in `<state>/problems.json`, so a controller restart doesn't send them all again. Removing a rule closes its problems quietly.

### Batching

Matches for a channel collect for `batch` seconds (60) after the first one, then go out as **one message per channel**: a network blip that restarts every unit on every host is one mail. Anything queued is flushed when the controller stops. A failed delivery is logged (`notify: channel ops failed: ...`) and kept as the channel's last error in the [UI state](HTTP-API-Reference#controller-api); the controller carries on.

### Backlogs

When an agent reaches the controller again — after a controller outage, a network split, or its own restart — it sends its outbox from the oldest event. Rules see the backlog in order, at the times the events happened.

An event that arrives more than two minutes after it happened came in a backlog. What a backlog batch produces is held until the batch is stored, then:

- A problem that **opened and closed inside the backlog** (`unit.failed`, then `unit.recovered`, all while the controller couldn't hear) isn't sent as an alarm and a recovery. It goes out as one summary per agent and channel:

  ```
  while pve-01 couldn't reach the controller (2026-10-26 14:02:10 - 2026-10-26 14:31:00):
      unit.failed media-tv x3, recovered 2026-10-26 14:20:00
  ```

- A problem **still open** at the end is sent as normal.

**Nothing notifies while the controller is down.** Events wait in the agents' outboxes and arrive when it's back. Watch the controller itself from outside ferryman: Prometheus can scrape its `/healthz` and `/metrics`, and every agent exports `ferryman_controller_reachable` and `ferryman_events_undelivered` ([Metrics](Metrics)).

### Mail

A plain-text message. One item gets a specific subject; several get a count:

```
Subject: [ferryman] 2 problem(s), 1 recovered
To: ops@example.org

2026-10-25 01:07:40  ERROR    pve-01: unit.failed docs: rclone exited with -9
2026-10-25 01:07:41  ERROR    pve-01: transfer.failed dump: unit backups is not ready (backoff)
2026-10-25 01:07:46  INFO     pve-01: unit.recovered docs: ready again
```

```
Subject: [ferryman] unit failed docs on pve-01
```

A problem sent again reads `... (still, 4x since 2026-10-25 01:07:40)`.

### Webhook

A JSON POST; any 2xx is success:

```json
{
  "title": "[ferryman] unit failed docs on pve-01",
  "text": "2026-10-25 01:07:40  ERROR    pve-01: unit.failed docs: rclone exited with -9\n",
  "events": [
    {"seq": 42, "kind": "unit.failed", "subject": "docs", "message": "rclone exited with -9",
     "severity": "error", "resolves": false, "at": 1792886860.1,
     "agent": "pve-01", "received": 1792886860.4}
  ]
}
```

`events` holds the events behind the message (not backlog summaries). The controller's own events have `"agent": null` and no `seq`. 0.2's top-level `host` is gone: each event names its agent. Point the webhook at Home Assistant, or a small relay into ntfy, Gotify or Slack.

### See Also

- [Controller](Controller) — events, outages and the cache
- [Metrics](Metrics) — alerting from Prometheus instead, and watching the controller
- [Health and Supervision](Health-and-Supervision) — what triggers `unit.*`
- [Troubleshooting](Troubleshooting#issue-no-notifications-arrive)
