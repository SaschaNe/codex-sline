---
title: codex-sline
updated: 2026-12-29
tags: [wiki, index]
---

# codex-sline

Status companion for the OpenAI Codex CLI. Hooks collect session state, a renderer prints it as one line for Codex, tmux or the shell.

**State (2026-12-29):** version 0.1.1 is published on npm. The last code change was on 2026-04-30.

Usage and commands: [../README.md](../README.md). Agent and wiki rules: [../AGENTS.md](../AGENTS.md). Changes: [log.md](log.md).

## How it works

1. The installer copies the runtime to `~/.codex/codex-sline`, enables hooks in `config.toml` and adds four hooks to `hooks.json`: `SessionStart`, `UserPromptSubmit`, `PostToolUse`, `Stop`.
2. Each hook reads JSON from stdin and updates `state.json` in the install directory.
3. `renderLine()` in `src/render.cjs` builds the line. `SessionStart` also returns it as a message shown in Codex.

Fields without data are left out, except git, which shows `no-git`.

## Decisions

| Decision | Reason |
| --- | --- |
| Hooks plus renderer instead of a custom status line | Codex takes a list of built-in items in `tui.status_line`, not a command as Claude Code does (April 2026) |
| No runtime dependencies | Hooks must start fast |
| Merge into existing hooks, tag our own with `_codex_sline` | Other tools use the same file. Uninstall removes only tagged entries |
| Back up config files before writing, swap the runtime directory in one step | A failed install must not break Codex |
| Hook timeout of 10 seconds | 5 seconds was too tight on slow systems |
| Insert `tui.status_line` before the first section | Inside a section, TOML would read the key as part of it |
| Tests use a temporary `CODEX_HOME` | They must never touch the real configuration |

## Known issues

Found by reading the code on 2026-12-29:

- `upgrade` prints "Downloading... done" but downloads nothing. It copies the package it runs from, so it only upgrades when started with `npx codex-sline@latest`.
- `src/usage.cjs` always reads the login from `~/.codex` and ignores `CODEX_HOME`.
- The 5h and weekly limits come from an endpoint that is not a documented API. If it changes, both fields disappear without an error.
- The README shows different `upgrade` output than the code prints.

## Ideas

- `uninstall --dry-run`
- `doctor --fix`
- `render --watch`
- Fewer git calls per hook
