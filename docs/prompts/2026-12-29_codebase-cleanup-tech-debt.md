# Codebase cleanup, tech-debt removal, and optimisation pass

- **Date:** 2026-12-29
- **Tool and model:** Antigravity, Gemini Helium (Medium)
- **Branch / PR:** `chore/2026-12-28_main/codebase-cleanup-tech-debt` (PR #3, targeting `main`)

## Prompts
1. > [redacted: internal orchestration prompt requesting the staged codebase cleanup, tech-debt removal, and optimisation pass on PR #3 per `TODO.md`, updating `TODO.md`, `CHANGELOG.md`, `docs/decisions.md`, and `docs/prompts/`, keeping changes scoped to `origin/main`, verifying locally, and pushing the branch without merging]

## Approach
1. Read `AGENTS.md`, `README.md`, and `TODO.md` on `chore/2026-12-28_main/codebase-cleanup-tech-debt` (branched from `origin/main` at `2b96597`, with task commit `bcf6285`).
2. Checked git branch topology (`git log --all --oneline --graph --decorate`) and noted that `origin/dev` carries unmerged PR #1 and PR #2 (tracking scaffolding, `CLAUDE.md`, `GEMINI.md`, `scripts/check-*.sh`). `README.md` is identical between `origin/main` and `origin/dev`.
3. Audited all three existing tracked files (70 lines, ~3.1 KB total) for dead code, unused files/dependencies, duplication, broken links, secrets, and files > 5 MB.
4. Found no code, build system, package manifest, tests, linter, `.env`, secrets, or large files. Left `README.md` factual content unchanged.
5. Updated `AGENTS.md` (added concise `## Project memory` section), completed and moved the task in `TODO.md`, and added `CHANGELOG.md`, `docs/decisions.md`, and this prompt log.

## Outcome
- `AGENTS.md` now references `CHANGELOG.md`, `docs/decisions.md`, and `docs/prompts/`.
- `TODO.md` cleanup entry is ticked `[x]` and moved to `## Completed` with date `2026-12-29`.
- `CHANGELOG.md`, `docs/decisions.md`, and `docs/prompts/2026-12-29_codebase-cleanup-tech-debt.md` added.
- No code refactoring was needed because this is a documentation-only repo.

## Verification
- File count & size check: 3 pre-existing files (70 lines, ~3.1 KB); 0 files > 5 MB.
- Secret-pattern scan: 0 matches (`AKIA`, `sk-...`, `ghp_...`, `xox...`, `PRIVATE KEY`).
- `scripts/check-all.sh`, `scripts/check-tracking.sh`, `scripts/push.sh`, and build/lint/test commands do not exist on `origin/main` / this branch.
- `CHANGELOG.md` and `docs/prompts/2026-12-29_codebase-cleanup-tech-debt.md` are both present and modified relative to `origin/main`.

## Handoff
- **Done:** Cleanup audit, documentation alignment, tracking files updated and committed on `chore/2026-12-28_main/codebase-cleanup-tech-debt`, pushed to `origin`.
- **Not done:** PR #3 is **not** merged (awaiting manual review).
- **Not verified:** Automated test/lint/build/tracking scripts do not exist on `origin/main`; `CLAUDE.md`, `GEMINI.md`, `docs/prompts/README.md`, and `scripts/` live on `origin/dev` (PR #2).
- **Manual review / next step:**
  1. Confirm whether the existing INR payout amounts in `README.md` should stay public (already on `origin/main` prior to this PR).
  2. When reconciling `dev` and `main`, merge `CHANGELOG.md` and `docs/decisions.md` carefully so entries from both branches are kept.
