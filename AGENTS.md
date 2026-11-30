# codex-sline (codex-statusline)

> Shared rules: read `~/.agents/rules/modules/tools.md` when searching or analyzing code. Global rules in `~/.agents/rules/core.md` apply.

Status companion for the OpenAI Codex CLI (npm package `codex-sline`): hooks, renderer, installer and project-aware session state (model, context estimate, git branch, 5h/weekly usage limits).

## Facts

- Node.js >= 18, CommonJS. Entry `bin/codex-sline.cjs` (`install`, `doctor`, `render`, `tmux-config`), runtime in `src/`, hooks in `hooks/`.
- Tests: `npm test` (`node --test`). `npm run doctor` verifies a local install, `npm run install:local` installs from the working tree into `~/.codex`.
- The installer edits `~/.codex/hooks.json` and `~/.codex/config.toml` (`tui.status_line` must be inserted before any `[tui.*]` section). Test against a temp HOME, never against the live `~/.codex`.
- Docs: `docs/ARCHITECTURE.md`, `CODEX_COMPATIBILITY.md`, `TESTING.md`, `PUBLISHING.md`. Publishing to npm needs explicit approval.
- `.planning/` stays untracked.
