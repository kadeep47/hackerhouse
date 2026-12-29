# Decisions

Append-only, newest first. Features added, changed, rejected or removed, pivots and design choices. Read this before proposing a feature. To reverse a decision, add a new entry; don't edit the old one.

## 2026-12-29: Keep cleanup PR scoped to `origin/main` without merging `origin/dev`
- **Status:** added
- **Context:** Cleanup pass on `chore/2026-12-28_main/codebase-cleanup-tech-debt` (PR #3), branched from `origin/main`. Inspection showed `origin/dev` contains unmerged PR #1 and PR #2 (adding `CLAUDE.md`, `GEMINI.md`, `CHANGELOG.md`, `docs/decisions.md`, `docs/prompts/README.md`, `.github/pull_request_template.md`, and `scripts/check-*.sh`).
- **Options considered:** (1) Merge `origin/dev` into this branch; (2) Duplicate `CLAUDE.md`, `GEMINI.md`, and `scripts/` onto this branch; (3) Keep this PR minimal and scoped strictly to `origin/main` with only the required tracking files (`TODO.md`, `CHANGELOG.md`, `docs/decisions.md`, `docs/prompts/2026-12-29_codebase-cleanup-tech-debt.md`) and a brief `AGENTS.md` update.
- **Decision:** Option 3.
- **Why:** Avoids pulling unmerged `dev` history into a `main`-based PR and minimizes merge conflicts when `dev` is later merged into `main`.
- **Revisit when:** Merging `dev` into `main` — reconcile `CHANGELOG.md` and `docs/decisions.md` so entries from both branches are preserved.

## 2026-12-29: No code refactoring or new tooling on a docs-only repository
- **Status:** added
- **Context:** The cleanup task in `TODO.md` asks to remove dead code, duplication, and technical debt, verify build/tests/lint, and optimize where safe (`docs/prompts/2026-12-29_codebase-cleanup-tech-debt.md`).
- **Options considered:** (1) Introduce artificial scripts/tests/linting just to have checks; (2) Audit existing files honestly and record that the repo contains only documentation (`AGENTS.md`, `README.md`, `TODO.md`).
- **Decision:** Option 2.
- **Why:** Follows the simplicity rule — no unnecessary tooling for a 3-file event-archive repository, and keeps PR #3 honest and focused.
- **Revisit when:** Source code or generated content is added to this repository.
