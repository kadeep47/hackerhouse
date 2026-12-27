# Track everything in git

- **Date:** 2026-12-23
- **Tool and model:** Claude Code, Opus 5.6 (lead) with a Sonnet subagent
- **Branch / PR:** `docs/2026-12-23_dev/track-everything-in-git`

## Prompts
[prompt kept private]

## Approach
Added the shared tracking templates, described the repo in `AGENTS.md`, and rebuilt history only from `git log` and files in the repo. No application code was changed.

## Outcome
Added the agent guide, logs and checks. See `CHANGELOG.md`.

## Handoff
- **Done:** tracking files added; the three repo-check scripts run locally before commit.
- **Not done:** No decisions were found to record in `docs/decisions.md`.
- **Not verified:** the CI workflow has not run on GitHub. History from before today covers only what commits and files state.
- **Next step:** review and merge the PR.

## Merge, 2026-12-27
> merge everything in the dev, make sure everything is aligned, everything is working, everything is fine, there is no issues and all.

Three files clashed with the older version on `dev`. Kept this branch, whose README is the same as `main`. The older README had a venue table and blank "what we built" fields; they are still in git history.
