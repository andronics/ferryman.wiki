The [controller](Controller) serves a single-page UI at `/ui/` showing every agent that reports to it — units, transfers, warm-ups, events and key pools — with buttons to restart a unit, run or dry-run a transfer, and rotate a pool. It's off by default.

The page is the 0.2 one, with one change: its events table reads the controller's event store.

### Enabling

```yaml
# controller.yaml
ui:
  enabled: true
  user_header: X-authentik-username   # set by the auth proxy; the default
```

Agents report to it on their own (every `controller.report_interval` in their `agent.yaml`, 15s by default); nothing to enable on their side.

### What it shows

- **Agents** — one panel per configured agent: hostname, how long ago it reported (red after 60s of silence), version, then:
  - **Units**: state and since when, current upload speed, restarts, last warm-up, current key, last error, a **Restart** button. Under each unit's name, its mount paths (`(ro)` after a read-only one) and its [servers](Serving) (type and address); one that isn't mounted or running shows in red with its state, e.g. `failed: ...`.
  - **Upload tuning**: the [profile](Upload-Tuning) in effect and the latest one (chunk size × transfers, rate, what limited it), a running tune's progress, drift and the last failure, a **Tune** button
  - **Transfers**: mode, resolved destination, running/idle, schedule and next run, last run (files, bytes, or the error), **Run** and **Dry run** buttons
  - An agent that hasn't reported since the controller started says so.
- **Key pools** — the controller's pools, each with **Rotate**: current key, exhausted keys and when they free, keys skipped for a bad key file, epoch, last rotation. On a pool with [probes](Key-Pools-and-Rotation#probing-exhausted-keys), each exhausted key shows its last probe and when the next is due, and a key a probe returned early says so.
- **Recent events** — the controller's [event store](Notifications#events): every agent's events and the controller's own (`controller` in the Agent column), newest first by when they happened, the latest 40. Events an agent couldn't deliver during an outage appear once they arrive, at the time they happened.
- **Commands** — who asked for what, on which agent, its state (`pending` → `sent` → `done`/`failed`) and result.

The page refreshes every 5 seconds and follows the browser's light/dark preference. When the controller starts serving a different page (after an upgrade), open tabs reload themselves. It's plain HTML and JavaScript with no build step and no external assets.

### How the buttons work

- **Restart / Run / Dry run** queue a command for the agent. The agent collects it on its next long poll (immediately, normally), executes it, and posts the result back. A run reports `started`; the outcome shows in the transfer's *Last run* once the next report arrives.
- **Tune** queues a tune command the same way; the agent refuses (and the command shows `failed` with why) when it can't tune now. Probes count against the key's daily cap — the page asks first.
- **Rotate** acts on the controller directly: the pool moves to its next usable key and every agent's watch moves its units onto it. The key it leaves keeps its quota; with no other usable key, the pool stays put and the page says why.

Commands are only accepted for units and transfers the agent has reported. An agent with `controller.commands: false` in its `agent.yaml` never collects them, so its commands stay `pending`.

Commands and reports are held in memory: a controller restart forgets pending commands (agents re-report within seconds). Events are kept on disk.

### Not shown yet

The controller knows more than the page shows. Each agent's config state (`applied`, `pending`, `rejected`, `cached`), open [problems](Notifications#problems-and-recoveries), each rule's last firing and each channel's last delivery error, and a failed reload of the controller's config are in `/ui/api/state` ([HTTP API](HTTP-API-Reference#controller-api)), but not on the page yet. Events such as `agent.config_rejected` and `config.invalid` do show in the events table.

### Authentication

The UI has **no login of its own**. It's designed to sit behind Traefik's forward-auth (authentik):

- Requests without the `user_header` are refused with 403 — a sign the request didn't come through the proxy.
- The user it names is shown on the page and recorded on every command (`by`), and logged by the controller.
- Every POST must carry `X-Ferryman-UI: 1`. The page's own requests do; a cross-site form can't set a custom header, so the forward-auth cookie can't be used for CSRF.

That header is **only as trustworthy as the network path**: anyone who can reach the controller's port directly can set it. Bind the controller to `127.0.0.1` or a network only Traefik reaches. `user_header: null` disables the check entirely (every user is `ui`) — for local testing only.

Traefik routing is in [Controller → Behind Traefik](Controller#behind-traefik).

### See Also

- [Controller](Controller) — reports, commands, and the routes they use
- [Security](Security#web-ui) — the trust model in one place
- [HTTP API Reference](HTTP-API-Reference#controller-api) — the `/ui/api/*` routes
