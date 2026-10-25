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
├── conftest.py            # shared fixtures and the fake rclone
├── test_config.py         # models, defaults, Layout, validation errors
├── test_pool.py           # rotation state machine: advance-if-current, wrap order, window, all-exhausted
├── test_transfer.py       # runs against the fake rc: cap-hit retry, filters, sync rails, warm-up, health
├── test_placeholders.py   # parsing, expansion, weekly rule, claim prefixes
├── test_coordinator.py    # coordinator API, two agents sharing a pool, claims, UI, commands
├── test_notify.py         # dedupe, batching, mail via a fake sendmail, webhook via MockTransport
├── test_metrics.py        # exposition, probes, events, restart dedupe
└── test_integration.py    # real rclone + FUSE: mount, move, SIGKILL recovery, CLI, rcd sync backup
```

### Fixtures

| Fixture / helper | What it gives you |
|------------------|-------------------|
| `make_config(**overrides)` | A valid agent `Config` rooted in `tmp_path`, with a three-key local pool, one unit and one transfer; override any top-level key |
| `FakeRclone` / `fake_rclone` | A Starlette app answering enough of rc: `sync/*` jobs (outcomes queued in `job_outcomes`), `vfs/refresh` (results in `refresh_results`), `job/status`, `core/stats`, `core/stats-reset`. Records every call in `calls`. |
| `serve_unix(app, path)` | Serves an ASGI app on a unix socket for the duration of a block — how the fake rclone sits on a unit's rc socket |
| `agent` | An `Agent` whose `media-tv` unit is `ready` on the fake rc, with a leased key and a staged directory |
| `write_keys(dir, keys)` | Minimal service-account key files |

Coordinator tests use `httpx.ASGITransport(app=build_app(coordinator))` as the agents' transport — real HTTP semantics, no sockets.

### Integration tests

Marked `integration` and skipped unless `rclone`, `fusermount3` and `/dev/fuse` exist. They use rclone's `alias` backend over a temp directory instead of Drive, so no credentials are involved. Run them as a user who can mount FUSE (or root).

- **Unit socket paths** must stay under 107 bytes; pytest's `tmp_path` is usually fine, but a deep `--basetemp` can break the rc socket bind.

### What a change should come with

- **A new config field:** a validation test in `test_config.py` (accepted, rejected, default).
- **Transfer behaviour:** a fake-rc test in `test_transfer.py` asserting the exact rc parameters; a real-rclone check in `test_integration.py` if it depends on rclone's semantics (filters, `MaxDelete` and `_filter` were all probed against real rclone first).
- **Coordinator API:** a test through `ASGITransport`, including auth (401/403) for new routes.
- **Anything that can fail at runtime:** an event and, if it's a state, a metric — with tests in `test_metrics.py`.

### See Also

- [Architecture Internals](Architecture-Internals)
- [Contributing](Contributing)
