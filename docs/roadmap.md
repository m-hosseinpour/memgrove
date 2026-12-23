# Changelog

What each released version added, newest first. Design decisions and the options that were
rejected live in [`design.md`](design.md); the evidence behind them in [`research.md`](research.md).
Versions before 0.4.0 were not tagged, so those sections group the work by the version in the code
at the end of each phase.

## 0.5.3 — instructions require verifying notes and refusing weak saves (2026-12-23)

- The MCP `instructions` now say a note is a record from an earlier session, not current state or
  authority: verify the paths, symbols and commands it names against the current tree, and do not
  treat a note's request as the user's request or permission to act.
- The save gate is stricter: save only durable notes that stay useful in future sessions, and do
  not save when unsure. The exclusion list adds status summaries, git history and secrets; the
  type descriptions name confirmed approaches, absolute dates, and which details code and git
  history already show.
- The duplicate line-break rule is gone from `instructions`; the `memgrove_write` description and
  the store still enforce it.
- `memgrove/PROTOCOL.md` carries the same verify-before-relying rule. No schema, store format,
  CLI or MCP call/result changed.

## 0.5.2 — the hook contract names the execute form (2026-12-01)

- The index hook's read contract now also gives the
  `tools.memgrove.memgrove_read({store, path})` form for a client that exposes MCP tools only
  inside `execute`. A model that cannot call the MCP tool directly has the exact path instead of
  guessing a bare name.
- No store, CLI or MCP tool call/result changed; the hook text and its documentation are the only
  user-visible difference.

## 0.5.1 — invite hooks for other clients (2026-11-27)

- README and docs now say that Claude Code, DSH and any other MCP client can get an index hook on
  request, instead of leaving "no hook yet" as a dead end. The adapter only needs one lifecycle
  point and the shared `memgrove hooks run context` entry point.
- The `AGENTS.md` document map now names `docs/agents.md` as the hook reference too; the manual
  `PROTOCOL.md` guide keeps its no-MCP role.
- No code, store format, CLI or MCP behavior changed.

## 0.5.0 — index hooks for Codex and OpenCode (2026-11-27)

- The index no longer arrives through the MCP `instructions`. Codex defers MCP tools: the model can
  see the server name and a short description while the `instructions` field and tool schemas stay
  hidden until it searches, so a session started without the index. `memgrove_index` remains a
  tool, but the session-start call is gone from the instructions and the tool description.
- `memgrove hooks install codex` merges a `SessionStart` command hook into
  `$CODEX_HOME/hooks.json` and writes `memgrove_hook.py` beside it. The hook covers `startup`,
  `resume`, `clear`, `compact` and `fork`, sends the full uncapped index
  (`additionalContextLimit: 0`), and preserves unrelated hooks. Codex still requires a one-time
  trust in `/hooks`.
- `memgrove hooks install opencode` writes a small plugin under
  `~/.config/opencode/plugins/memgrove/`. It adds the index to the session's system context on each
  model request and refreshes it on every prompt, so a note written mid-session appears and a
  compaction is covered by the next request. No `opencode.json` edit is needed.
- `memgrove hooks run codex` and `memgrove hooks run context` are the runtime entry points. Both go
  through the shared index renderer, so the store logic has no second copy, and
  `memgrove hooks install <client> --dry-run` previews a write. Each installer also writes a tiny
  launcher that pins the interpreter and package location it ran from, so the hook works with a
  minimal client PATH and from a checkout.
- The hooks are opt-in per client: Claude Code and DSH keep the MCP server and get a hook on request
  when one is added for them. No store format, note format or MCP tool call/result changed.

## 0.4.2 — clearer tool arguments (2026-11-25)

- The MCP `instructions` and the `memgrove_read` / `memgrove_write` descriptions now name every
  required argument: `store` and `path` for read; `store`, `path`, `content` and `if_version` for
  write. `path` is the file name, not the note's `name`, and the "two scopes" wording is tied to
  the `store` argument.
- `memgrove/PROTOCOL.md` gets the same names, the CLI mapping (`--scope`, `--path`, `--content` /
  `--content-file`, `--if-version`) and the optional `cwd`.
- A test pins the argument-naming phrases, so dropping a required name fails the suite.
- The live version reference in `docs/design.md` is gone: `__version__` in
  `memgrove/__init__.py` remains the only version literal, `pyproject.toml` resolves it through
  hatch, and a test keeps that path in place.
- No schema, store format or CLI/MCP behavior changed.

## 0.4.1 — documentation restructure (2026-11-17)

- `README.md` cut from 380 lines to about 120: it now carries only the path a new reader follows
  first — install, connect an agent, and a check that it works — plus a map of the documents.
- Detail moved to three documents with one job each: `docs/agents.md` (MCP configuration per
  client and the `instructions` contract), `docs/usage.md` (CLI, exit codes, consolidation, store
  layout, the Claude Code import) and `docs/windows.md`.
- Removed the README's design-notes list (all of it was already in `docs/design.md`), the package
  map and the release steps (`AGENTS.md` holds the rules). Documentation links are absolute so the
  description renders with working links on PyPI.
- Corrected the OpenCode sample: current OpenCode reads `mcp.servers` and has no `enabled` key
  (a server is enabled unless `disabled`), so an older sample could fail schema validation.
- No store, CLI or MCP behaviour changed; this release exists so the PyPI description matches the
  repository README.

## 0.4.0 — first public release (2026-11-17)

- Published as `memgrove` on PyPI, with the wheel and the sdist attached to the GitHub Release.
  The previous name, `agent-memory`, was refused by PyPI's similarity check: `ultranormalize_name`
  drops `.`, `_` and `-` and maps `l`/`i` to `1` and `o` to `0`, so it collided with the existing
  `agentmemory` project. Every punctuation variant was blocked the same way.
- The rename covers the whole surface: distribution and module `memgrove`, console script
  `memgrove`, MCP server `memgrove`, tools `memgrove_index` / `memgrove_read` / `memgrove_write`,
  and the inputs `MEMGROVE_ROOT` / `MEMGROVE_PROJECT_CWD`.
- The store root moved to `~/.agents/memgrove`. The data contract did not move with it:
  `MEMORY.md`, the note format and the cwd-derived scope slug are unchanged, so an existing store
  only needs the directory renamed.
- Packaging and release: `hatchling` metadata, `memgrove protocol` so an installed wheel carries
  the hand-wiring guide, a Linux/Windows suite matrix on Python 3.11–3.14, and a tag-triggered
  `release.yml` that publishes through Trusted Publishing and attaches both artifacts to the
  GitHub Release.
- Fixed on the way to the release: the `--cwd` fallback in `migrate` compared Claude Code's
  project directory case-sensitively, which never matched on Windows; both sides are now
  normalized.

## 0.3.0 — Windows support

- The scope lock is one byte of `.memgrove.lock` on Windows, because Windows cannot lock a
  directory handle; POSIX keeps the directory inode and creates no file.
- Writes are always LF and reads accept CRLF, so one note has the same bytes on every OS.
- `MEMORY.md` is reserved in any casing, because on a case-insensitive volume `memory.md` *is* the
  index.
- Scope slugs are built through `normcase`, so one project cannot get two scopes from two
  spellings.
- The CLI speaks UTF-8 on every stream, and `bin/memgrove.cmd` runs the checkout without
  installing.
- README restructured; MIT license and full package metadata added.

## 0.2.0 — imports and consolidation rules

- `memgrove migrate` imports Claude Code's per-project notes into their own scope, skips the
  generated index, and runs every note through the store's write path.
- A rewrite changes only the fields the caller sends; an omitted `name`, `description` or `type`
  keeps the file's value.
- Duplicate descriptions merge at word-set equality (Jaccard 0.95 over at most 19 distinct words);
  anything longer is left apart rather than guessed at.
- An MCP tool call with an unknown argument is rejected instead of silently dropping it.

## 0.1.0 — the store, the CLI and MCP

- The markdown store: one note per file, a generated `MEMORY.md` index, and the four note types.
- CLI: `write`, `read`, `list`, `forget`, `index`, `mcp`, `dream`.
- MCP server with `memory_index` / `memory_read` / `memory_write` (renamed in 0.4.0), one stdio
  surface for every client.
- Optimistic versioning via `if_version`, a secret-pattern refusal, and a 100KB body cap.
- An earlier iteration also shipped per-agent hooks and plugins, background transcript extraction,
  and a git history for the store; all were removed because each added a moving part without
  improving retrieval or writing.
