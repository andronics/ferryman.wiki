Bugs and feature requests go in [issues](https://github.com/andronics/ferryman/issues).

### How to Contribute

1. **Fork and branch:**
   ```bash
   git checkout -b feature/my-change
   ```
2. **Set up** with [uv](https://docs.astral.sh/uv/):
   ```bash
   uv sync
   ```
   New to the code? [Architecture Internals](Architecture-Internals) maps out which module does what.
3. **Make your change**, with [Conventional Commits](https://www.conventionalcommits.org/) messages (`feat:`, `fix:`, `docs:`, `test:`):
   ```bash
   git commit -m "fix: detach a stale endpoint before the first mount"
   ```
4. **Check everything:**
   ```bash
   uv run ruff check && uv run ruff format --check src tests && uv run mypy && uv run pytest
   ```
5. **Open a pull request** describing what changed and why.

### Code Style

- Python ≥ 3.13, asyncio throughout the agent and coordinator.
- `ruff` (line length 100) and `mypy --strict` on `src/ferryman` must pass.
- Comments explain *why* — the tuned rclone flags, the quota string, the sync rails all carry the reasoning next to the code. Keep that density.
- Never block the event loop on a filesystem that might be a FUSE mount: probe it in a subprocess with a timeout (`mountutil`).
- Every path comes from `Layout`; don't build paths by hand.
- No new runtime dependencies without a good reason — metrics and sd_notify are hand-rolled on purpose.

### Testing

See [Testing Guide](Testing-Guide). New behaviour needs a test; anything that depends on how rclone actually behaves should be checked against a real rclone (`test_integration.py`), not only the fake.

### Reporting Issues

For a **security problem**, don't open a public issue — see [Security](Security#reporting-a-vulnerability).

Otherwise include:

1. **Environment:** ferryman version, `rclone version`, OS, how it's run (systemd, container)
2. **Config:** the relevant parts — **never keys or tokens**
3. **Output:** the error, the agent log, the unit's rclone log (`<paths.logs>/<unit>.log`), `ferryman events`
4. **Steps to reproduce**
