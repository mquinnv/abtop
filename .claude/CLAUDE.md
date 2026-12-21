# abtop fork notes (mquinnv/abtop)

This repo is a fork of graykode/abtop. The root `CLAUDE.md` is upstream's
design doc. Keep it byte-identical to upstream so upstream merges stay clean,
and put fork notes here. Where the two files disagree, this file wins.
Upstream main has since replaced its root `CLAUDE.md` with a pointer to
`AGENTS.md`; this fork's main has not synced that yet.

## Stale claims in the root CLAUDE.md

- Architecture tree: the UI is not one file. `src/ui/` has `mod.rs` plus one
  file per panel (header, context, quota, tokens, projects, ports, sessions,
  footer) and `config.rs`. The tree also omits `src/config.rs`,
  `src/theme.rs` and `src/demo.rs`.
- Context window: there is no per-model table.
  `context_window_for_model` in `src/collector/claude.rs` returns 1,000,000
  if the model name contains `[1m]` or the session's peak context passed
  200k, else 200,000. Codex takes the window from `model_context_window` in
  the rollout JSONL.
- "Non-Goals (v0.1)": the crate is 0.3.2 (`Cargo.toml`).
- Key bindings: the table is incomplete. `src/main.rs` also handles `t`
  (theme), `T` (tree view), `1`-`5` (toggle panels), `c` (config page) and
  `/` (filter).
- Privacy "No network": `abtop --update` runs `curl` to download upstream's
  installer from graykode/abtop releases and runs it with `sh`. On this fork
  that installs upstream's binary, not ours.
- Treat the layout diagram, JSON schemas, polling intervals and status rules
  as background only. Read the code for the real behavior.

## Commands

```bash
cargo build
cargo test                     # 35 unit tests
cargo clippy                   # lint; warnings exist on main today
cargo run                      # TUI
cargo run -- --once            # print one snapshot and exit
cargo run -- --demo            # demo data, kill and jump disabled
cargo run -- --setup           # install the StatusLine rate-limit hook
cargo run -- --exit-on-jump    # quit after Enter jumps to a tmux pane
```

## Rules

- Never run `cargo publish` or `gh release create`. Upstream releases come
  from a pushed version tag such as `v0.3.2` (`release.yml`), and `publish.yml` runs
  `cargo publish` when a GitHub release is published. Do not push version
  tags or cut releases from this fork.
- Open PRs against `mquinnv/abtop` (`gh pr create --repo mquinnv/abtop`),
  never against graykode/abtop unless asked.
- Commit messages: `<type>: <description>`, type one of feat, fix, refactor,
  docs, chore.

## Privacy

abtop reads transcripts, prompts, tool inputs and memory files, which can
hold secrets. Never show file contents or prompt text in the session list or
in `--once` output: tool name plus first argument (file path) only. Summary
titles come from a local `claude --print -` child (10s timeout, at most 3
jobs, at most 2 retries, cached in `<cache_dir>/abtop/summaries.json`), so
transcript text can reach Claude's API through it.

## Gotchas

- Every data source (`~/.claude/sessions`, `~/.claude/projects/*.jsonl`,
  `~/.codex/sessions`) is an undocumented internal format. Parse defensively.
- Session files vanish when an agent exits: handle `NotFound` between scan
  and read.
- Path encoding (`/a/b` to `-a-b`) is lossy. Use the session JSON's `cwd`.
- Rate limits are account-level, not per session.
- User config lives at `<config_dir>/abtop/config.toml` (`src/config.rs`).

Memory: mem0 (`search_memories`).
