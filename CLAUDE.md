# Asher CLI — CLAUDE.md

Terminal dashboard for Litter Robot (LR3/LR4/LR5) via the Whisker cloud API, plus a headless command
surface (`asher <command>`) and a background watcher with an optional tray icon. Dependencies and tasks
are in `pyproject.toml` (`uv run poe <task>`).

```
python -m asher        # TUI; `asher <command>` for headless; app.py is a compatibility shim
```

## Layout

- `asher/core/` — shared domain and infrastructure (credentials, config, theme, faults, export).
- `asher/robot/` — `RobotAdapter` per model; `make_adapter(robot)` picks one.
- `asher/tui/` — the Textual dashboard. `asher/headless.py` — the headless commands.
- `asher/desktop/` — watcher, daemon, tray, autostart, notifications. `asher/mcp/` — the `/mcp` bridge.

**Layering** (`tests/test_layering.py`): `core/` and `robot/` import only each other; `mcp/` imports
neither `tui/` nor `desktop/`; `desktop/` never imports `tui/`; only `__main__` imports `tui/`. Something
both the TUI and the watcher need belongs in `core/`.

No underscores in filenames, apart from `__init__.py` and `__main__.py`.

## Credentials

Startup order: OS keyring (cached token, then email/password) → `.env` only when
`ASHER_CLI_DEV_MODE=true` → the inline login flow in the command bar. In a real install the keyring is
the only source; without the dev-mode gate, a stray `LITTER_ROBOT_USER` in a shell profile would
silently outrank it and log in as the wrong account. So every environment read goes through
`credentials.from_env()`; never call `os.getenv("LITTER_ROBOT_*")` elsewhere. Call the helpers through
the module (`credentials.load()`) so tests have one patch target.

## Commands

`_registry` in `asher/tui/commands/registry.py` is the authoritative list; `/help` renders it. Bare
commands are robot actions and slash commands are app management, never the other way round.

- Slash commands that change settings persist them to `~/.asher-cli/config.json` through
  `core.config.update()`. That file holds non-secret preferences only and is the one channel to a running
  watcher, which re-reads it per alert.
- Headless commands are a parallel registry, `COMMANDS` in `asher/headless.py`. A robot command worth
  scripting belongs in both, with the shared logic in `RobotAdapter`. Build results with `_rows()` or
  `_outcome()` so text and JSON stay in step, and raise `CommandError` rather than printing. `watch` and
  `update` stay out of that registry because neither talks to a robot, so neither should have to
  authenticate.
- When adding a command, update the tables in `README.md`.

## Robot and cloud behaviour

- pylitterbot detects the model; per-model differences go in `RobotAdapter` subclasses. Status reads use
  `getattr(..., default)` so older models degrade. The `pylitterbot-ref` skill has the confirmed API.
- **Commands return when the cloud queues them, not when the robot applies them**, so a `refresh()` right
  after reads stale state. For toggles (lock, night light) update the status bar directly and let the
  WebSocket confirm; don't add sleep + refresh. Commands whose result can't be known from their argument
  (sleep/wake) use `asyncio.sleep(2)` + `refresh()` as a best effort.
- Commands run in `@work` workers to keep the UI responsive.

## Colour

Every colour comes from `asher/core/theme.py`, by semantic role (`theme.MUTED`, `theme.DANGER`), never a
raw swatch or a hex literal, so a re-flavour only repoints the roles. In `tui/style.tcss` use the
`$asher-*` variables. Wrap inline `CSS`/`DEFAULT_CSS` in `theme.apply(...)`, or a screen mounted on a host
app other than `AsherApp` (as the Pilot tests do) fails to parse.

## Code comments

Only for a WHY that isn't obvious: a hidden constraint, an invariant, a workaround. Before writing one,
check whether a domain-named method would say it instead.

## Code rules

- No `assert` in `asher/` (Bandit B101; `tests/` is exempt), because asserts vanish under `python -O`. For
  a `requires_robot` command, guard with `if app._robot is None: return`.

## Tray packaging

The `tray` extra is mirrored as a `tray` dependency group in `[tool.uv] default-groups`, because
`uv run` prunes everything outside the default groups, extras included, and the watcher would lose
`pystray` silently. Keep the two lists in step. CI opts out with
`uv sync --no-default-groups --group dev` because PyGObject won't build on the runners. Without PyGObject,
pystray falls back to an XEmbed icon that KDE and GNOME no longer show, with no error; check
`pystray.Icon.__module__`.

## Releasing

In order, as in [README § Releasing](README.md#releasing): `uv run poe changelog-release X.Y.Z` and
commit → `uv run bump-my-version bump <part>` (commits and tags) → `git push && git push --tags` → then
cut and push `release/X.Y.Z`. Use `changelog-release`, not `changelog`: the release job lifts the
`## [X.Y.Z]` section verbatim and fails on `## [Unreleased]`. Regenerating discards hand edits, so refine
the section last.

## Testing

The pre-push hook runs ruff and mypy but not the tests.

- Pilot tests use `app.run_test()` and `await pilot.pause()` before querying widgets.
- Wrapper apps for screens must not start with `Test`, or pytest collects them (`LoginTestApp`).
- `pylitterbot.Account` is imported locally inside `_connect_worker`; patch `pylitterbot.Account`.

## Temp files and large downloads

`/tmp` is tmpfs on this machine, and Claude Code's scratchpad lives under it, so anything written there
sits in RAM. Put venvs, downloads, extracted archives and build output under
`~/.cache/claude-scratch/<task>/`. An in-repo `.venv` is already on disk.
