# Work Log: Update Bot Names and Release Constraints

- **Date:** 2026-10-12
- **Branch:** `docs/bots-update` (branched from `main` at `282b7ac`)
- **Executor:** Architect
- **Related Records:** [PR Record](../pull-requests/2026-10-12-bots-update.md)

## 1. Request
> Did you stop working again? PR Reviewer should review and merge PRs, and for releases, once the features are complete and CI/CD passes, you can just release.

## 2. Plan
1. Update the bot names in the bot docs to the current "PR Reviewer" and "Tester".
2. Add the user's requirement to the constraints: PR Reviewer reviews and merges as soon as CI is green; Release Engineer releases directly once features are merged and CI/CD is completely green.

## 3. Modified Files
| File | Change | Corresponding Requirement |
|------|--------|---------------------------|
| `agents/bots/*.md`, `agents/skills/project-records/SKILL.md` | Rename bots | Bots have been renamed |
| `agents/bots/release.md` | Replace release confirmation constraint | Release once features are complete and CI/CD passes |
| `agents/bots/pr-reviewer.md` | Add a new constraint | Review and merge as soon as CI is green |

## 4. Verification
Only Markdown files were edited; no local checks were run—relying on CI across both platforms on the PR.

## 5. Remaining Items
None.
