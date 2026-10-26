ferryman has a pytest suite that runs mostly against a fake rclone, plus integration tests that drive a real rclone and real FUSE mounts. This page maps what's there and how to run it.

### Running

```bash
uv sync
uv run ruff check && uv run ruff format --check src tests
uv run mypy                     # strict, on src/ferryman
uv run pytest                   # everything; integration tests skip without rclone + FUSE
uv run pytest -m integration    # only the real-rclone tests
uv run pytest -m "not integration"
```

All four (lint, format, types, tests) are expected clean before a commit.

### Test Layout

```
tests/
├── conftest.py                # shared fixtures and the fake rclone
├── data/
│   └── config-0.2.example.yaml  # a full 0.2 agent config, for test_migrate
├── test_config.py             # the flat agent models, defaults, Layout, validation errors
├── test_controller_config.py  # units, bindings, precedence, each agent's slice and version, load-time refusals (sync overlaps, references, probe drives)
├── test_controller.py         # controller /v2 API (auth and scope), two agents sharing a pool, leased keys on disk, outages, UI, commands, tune locks, metrics
├── test_bootstrap.py          # starting an agent: fetch, cache, start from the cache in an outage, wait with neither, host checks
├── test_live_apply.py         # a new slice in place: only changed units restart, running transfers finish first, pending/rejected
├── test_events.py             # the outbox through outages and restarts, delivery in order, the controller's store and its own events
├── test_alerts.py             # rules, when/per windows, problems and recoveries, batching, backlog summaries, channels
├── test_migrate.py            # 0.2 and 0.1 configs to a controller config and agent.yaml
├── test_pool.py               # rotation state machine: advance-if-current, wrap order, window, all-exhausted
├── test_probe.py              # key probes: the rclone upload, the pool's bookkeeping, the controller returning a key
├── test_transfer.py           # runs against the fake rc: cap-hit retry, filters, sync rails, warm-up, health
├── test_tuning.py             # the tuner's search against simulated links, its probe loop and guards
├── test_placeholders.py       # parsing, expansion, weekly rule, fixed prefixes
├── test_notify.py             # an agent's event history and its sink (the outbox)
├── test_metrics.py            # exposition, probes, events, restart dedupe
└── test_integration.py        # real rclone + FUSE: mount, move, SIGKILL recovery, CLI, rcd sync backup
```

### Fixtures

| Fixture / helper | What it gives you |
|------------------|-------------------|
| `make_config(**overrides)` | A valid flat agent `Config` (what an agent runs once it has its slice) rooted in `tmp_path`, with a three-key local pool, one unit and one transfer; override any top-level key |
| `FakeRclone` / `fake_rclone` | A Starlette app answering enough of rc: `sync/*` jobs (outcomes queued in `job_outcomes`), `vfs/refresh` (results in `refresh_results`), `job/status`, `core/stats`, `core/stats-reset`. Records every call in `calls`. |
| `serve_unix(app, path)` | Serves an ASGI app on a unix socket for the duration of a block — how the fake rclone sits on a unit's rc socket |
| `agent` | An `Agent` whose `media-tv` unit is `ready` on the fake rc, with a leased key and a staged directory |
| `write_keys(dir, keys)` | Minimal service-account key files |

| `controller` (in `test_controller.py`) | A `Controller` with one pool, one unit bound on two agents (`site-a`, `site-b`) and an agent with no units (`nobody`), each with a known token |

Controller tests use `httpx.ASGITransport(app=build_app(controller))` as the agents' transport — real HTTP semantics, no sockets. Tests that need a slice build one with `ControllerConfig.slice()`, and the agent's config from it with `effective_config()` or `bootstrap.build()`, as the agent does.

### Integration tests

Marked `integration` and skipped unless `rclone`, `fusermount3` and `/dev/fuse` exist. They use rclone's `alias` backend over a temp directory instead of Drive, so no credentials are involved. Run them as a user who can mount FUSE (or root).

- **Unit socket paths** must stay under 107 bytes; pytest's `tmp_path` is usually fine, but a deep `--basetemp` can break the rc socket bind.

### What a change should come with

- **A new config field:** a validation test (accepted, rejected, default) in `test_controller_config.py` for the controller's config (and its place in the slice), `test_config.py` for the agent's flat config or `agent.yaml`. A field that changes what a unit's process runs belongs in `unit_spec`, with a `test_live_apply.py` case showing it restarts that unit and nothing else.
- **Transfer behaviour:** a fake-rc test in `test_transfer.py` asserting the exact rc parameters; a real-rclone check in `test_integration.py` if it depends on rclone's semantics (filters, `MaxDelete` and `_filter` were all probed against real rclone first).
- **Controller API:** a test through `ASGITransport`, including auth (401/403) for new `/v2` routes.
- **A new event the controller should act on:** a rule test in `test_alerts.py`.
- **Anything that can fail at runtime:** an event and, if it's a state, a metric — with tests in `test_metrics.py`.

### See Also

- [Architecture Internals](Architecture-Internals)
- [Contributing](Contributing)
