# Never steal focus

- Run tests and agent-launched apps with `ORCA_BACKGROUND_LAUNCH=1`. Never show, focus or activate windows on the user's desktop; use CDP screenshots of hidden renderers.

# Checks

- Gate: `pnpm check:changed` runs format, lint, typecheck and the tests your change affects. Run it once when done. Never `--no-verify`.
- **While iterating**: run only what you touched: `pnpm test <file.test.ts> --maxWorkers=2`, `pnpm tc:node|tc:web|tc:cli`, `pnpm exec oxlint <files>`, `pnpm exec oxfmt --write <files>`. Transitive tests and the full suite are CI's job ([details](.github/CONTRIBUTING.md#targeting-local-tests)).

# Repo Rules

- **Tests are the exception.** Prove a change by running it (app via CDP screenshot, CLI, script), not by committing a test. Commit one only for logic where a silent regression is costly: parsers/codecs/round-trips, security boundaries (escaping, path traversal, auth, crypto), persistence/migrations/data loss, concurrency or state-machine invariants, cross-platform paths. It must call real code with minimal mocks, hardcode its expectations, and fail if the fix is reverted; prefer one invariant over many examples. Never test UI behavior ("button does X"), wiring/IPC glue, mock calls, copy, constants, or timing. Critical user flows belong in the golden E2E journeys (`tests/e2e/golden-journeys`), not unit tests. Delete low-value tests you touch instead of updating them. Perf contracts: `*.performance.test.*` only ([rules](./docs/agents-md-refs/test-antipatterns.md#perf-contracts)); more in [anti-patterns](./docs/agents-md-refs/test-antipatterns.md).

# Design System

All UI work — layout, color, typography, spacing, component selection, UX behavior — must follow [`docs/STYLEGUIDE.md`](./docs/STYLEGUIDE.md). Use the tokens defined in `src/renderer/src/assets/main.css` (the canonical source) and the shadcn primitives in `src/renderer/src/components/ui/`. Don't invent new color values, font sizes, or shadow tiers when a documented one already covers the role.

# Electron UI Validation

- Always run tests and agent-launched apps in the background with `ORCA_BACKGROUND_LAUNCH=1`.
- Never steal monitor focus or reveal test windows: no `show()`, `showInactive()`, `bringToFront()`, `app.focus()`, or OS activation. Use CDP screenshots of hidden renderers.
- Keep native-focus and visible-window tests paused on the user's desktop; run them on an isolated display or CI.
- Rebuild modified launch-policy code before running an app (stale build wrappers are not safe).
- Use the `$electron` skill and Playwright CDP for rendered Orca UI checks. Do not use computer-use for Orca UI validation.
- Rendered UI E2E checks need an explicit, reproducible viewport and state.
- Screenshot presentational components without Electron: `pnpm fixtures:shot <id>` ([fixtures](docs/agents-md-refs/component-fixtures.md)).
- Screenshots/GIFs: dev build with seeded data, fixtures or mockups only; never real data.

# Code Style

## Avoid Comments

- Only use when code does not describe
- BE CONCISE. 1 LINE if possible (why not how)

# First Class Citizens

Every change must consider these areas:

1. Cross-Platform Support (mac/linux/windows)
   - Guard platform-specific behavior at runtime; use platform-aware shortcuts, paths, and existing process wrappers. Before changing platform-specific code, processes, shells, shortcuts, paths, or native modules, read [`docs/agents-md-refs/cross-platform-support.md`](./docs/agents-md-refs/cross-platform-support.md).
2. Remote hosts
   - Features should work locally and on remote hosts
3. Mobile
4. Folder Workspaces
   - Don't assume every workspace is a git worktree.

# Footguns

## Git / GitHub

If changing code around `git`, `gh`, source-control, or review behavior read [`docs/agents-md-refs/git-workflow.md`](./docs/agents-md-refs/git-workflow.md).


<!-- wally-init:entry:start -->
## Classify the request first

- **Requires SOP**: feature implementation, bug fixes, refactoring, performance optimization, or changes that alter program behavior (APIs, config, scripts, agent rules/skills, and their accompanying plans/docs).
- **Handle directly (no SOP task)**: Q&A, explanations, read-only analysis/review, status checks, light prose-only doc edits, and staging/committing existing changes (existing task gates and authorizations still apply).
- Classification depends on the nature of the work, not phrasing or diff size; enter SOP if consultation turns into development edits.

## Development Task Startup Check

For development requests, before designing or editing business files:
1. Read `.wally/core/entry.md` and run `python3 .wally/scripts/sop_context.py` to route by active branch (if unbound, auto-cut a new branch when on `main`/`master`/`HEAD` or reuse the current non-default branch, run `create_task.py`, and enter `01 Clarify`).
2. Report actual branch, task directory, current stage, and next step in the first work update.
3. **Self-contained stage loading**: read `.wally/core/` once on startup/recovery; inside stage N, load only `.wally/stages/0N-<stage>/` (`README.md`, non-empty `standard.md`, custom `*.md`, and `skills/`). Re-route after compaction, branch switches, or subagent delegation.

## Six-stage cycle

- 01 Clarify: clarify requirements and record the current stage and the next step.
- 02 Plan: write the design and implementation plan, including the rationale.
- 03 Implement: implement the change, then update knowledge after verification.
- 04 Build: build the artifacts and prepare deployment.
- 05 IT: run integration tests and verification before review.
- 06 Commit: review the evidence, then commit and report the current stage and next step.
- Knowledge writeback: update knowledge pages affected by this change in `.wally/docs/INDEX.md`.
- Stage tailoring: skip Build or IT only when both command and guide are empty and readiness is not pending, because a skip is not a pass; never treat it as verified, and record the reason in Review.
- Context recovery: after compaction, a branch switch, or handoff, resume from the current stage by reading `.wally/core/entry.md` again.

### Stage Dependency Quick Reference

> Read `.wally/core/` once on startup/recovery; upon entering any stage, load only its self-contained directory (`.wally/stages/0N-xxx/` non-empty rules and dedicated `skills/`) and run its checkpoint.

| Stage | Stage Directory (Default Rules + Project Standard + Dedicated Skills) | Tools / Checkpoints |
|---|---|---|
| 01 Clarify | `.wally/stages/01-clarify/` | `sop_context.py`, `create_task.py`, `date` |
| 02 Plan | `.wally/stages/02-plan/` | `.wally/docs/INDEX.md`, `date` |
| 03 Implement | `.wally/stages/03-implement/` | `sop_context.py --checkpoint implement`, UT/coverage |
| 04 Build | `.wally/stages/04-build/` | `sop_context.py --checkpoint build`, `config.json` (optional `wally-open-cli`) |
| 05 IT | `.wally/stages/05-it/` | `sop_context.py --checkpoint it`, `config.json` (optional `wally-open-cli`) |
| 06 Commit | `.wally/stages/06-commit/` | `token_report.py`, `git`, `date` |

- Before Implement / Build / IT, run the corresponding `--checkpoint` when `.wally/scripts/sop_context.py` exists in the repository. Only when it actually exits with code `3` should you await user confirmation: display the reason and the exact 12-hex token `CONFIRM SOP <12-hex>` printed by the script and wait for the user to send it (never self-confirm, edit `.wally/local/sop-confirmations.json`, or fabricate a token such as `CONFIRM SOP 3` when no script ran or exit code was not `3`).
- Build / IT auto-skip (`SKIPPED`) only when both `command` and `guide` are empty in `.wally/config.json` and `readiness != "pending"`. When the user explicitly allows skipping a configured but blocked Build / IT phase, record `[SKIPPED: user authorized; not verified]` instead of leaving it `BLOCKED` or relabeling it unconfigured. Skipped is not passed; disclose in Review.

## Client Directory Symlinks

Managed client configs live in `.wally/.{codex,cursor,codebuddy,claude,windsurf,github,agent}`. If the current client root dir is absent, create a relative symlink to `.wally/.<client>` (for Copilot, link only missing files) without overwriting existing user files. Hooks only guard recognized business edits; shell/git commands are not allowlisted, and existing client permissions and user authorizations remain in effect.
<!-- wally-init:entry:end -->
