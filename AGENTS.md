# Hacker House: guide for AI agents

Shared rules: [kadeep47/agents-workflow](https://github.com/kadeep47/agents-workflow) `AGENTS.md` (a private rule book; if you can't open it, the rules below are enough to work here). This file adds what is specific to this repo and wins on conflicts.

## What this is
A short public record of the team's participation in the Solana Bengaluru Hacker House (September 2023) and the bounty won there. Documentation only; there is no code.

## Layout
- `README.md`: the event record.
- `docs/`: `decisions.md`, `prompts/`.
- `scripts/`, `.github/`: repository checks.

## Commands
No install, test or run. Repository checks:
- `bash scripts/check-tracking.sh origin/dev`
- `bash scripts/check-large-files.sh`
- `bash scripts/check-branch-name.sh`

## Default stack
Not a product; default stack doesn't apply.

## Repo rules
1. Public repo: anyone can read it. Never commit secrets, `.env` files, contact details, ID or account numbers, or employer code.
2. Don't add new facts about named people; change existing ones only on the owner's instruction.
3. Track everything in git (shared `guides/project-memory.md`): prompts in `docs/prompts/`, decisions and rejections in `docs/decisions.md`, every change and fix in `CHANGELOG.md`. Start from the last handoff; run `bash scripts/check-tracking.sh origin/dev` before finishing.
4. State only facts the owner has confirmed; never guess names, amounts or dates.
5. Branch per change named `<type>/<YYYY-MM-DD>_<base>/<short-description>`, cut from `dev`; PR into `dev` (reviewed, merge commit); after 2–3 days on `dev` or once tested, PR `dev` into `main`. Hotfixes may branch from `main`.
