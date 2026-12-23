# Work Log: Add `project-records` Skill and Bot Role Documentation

- **Date:** 2026-10-12
- **Branch:** `docs/project-records` (branched from `main` at `a6fd673`)
- **Executor:** System Architect
- **Related records:** [PR Record](../pull-requests/2026-10-12-project-records-and-bots.md)

## 1. Request
> Refer to that project and bring over its `agents/skill/project-records` skill so that PRs, reviews, and logs are documented. Have the System Architect handle this, and also add `agents/bots` to describe each bot's role division and constraints (I will gradually add more constraints as the project progresses).

## 2. Plan
1. Read `agents/skills/project-records/SKILL.md` from FLiNG-Downloader.
2. Adapt it for Point: Chinese language, `pnpm` commands, dual-platform CI, `va.b.c` versioning rules, and bot role division.
3. Create `agents/bots/` with one file per bot documenting responsibilities, out-of-scope items, and constraints (from rules already agreed upon in group chat).
4. Create `AGENTS.md` as the entry point, and set up the three record directories under `docs/`.

## 3. Modified Files
| File | Change | Requirement |
|------|--------|-------------|
| `agents/skills/project-records/SKILL.md` | Added | Port the `project-records` skill |
| `agents/bots/*.md` | Added 7 files | Bot responsibilities and constraints |
| `AGENTS.md` | Added | Ensure bots know required records even without reading the skill |
| `docs/work-logs/`, `docs/pull-requests/`, `docs/code-reviews/` | Added directories and this set of records | Storage locations for the three record types |

## 4. Verification
Only Markdown files were changed; no code or configuration was modified. Did not run `pnpm lint` or `pnpm test` locally; relying on dual-platform CI on the PR.

## 5. Follow-Up Items
- Did not modify `README` or packaging icon configuration; those belong to documentation upkeep and the Release Engineer respectively.
- Did not add `.github/pull_request_template.md`; if needed, it can be added later based on the PR record template in the skill.
- `docs/code-reviews/` currently only contains `.gitkeep`; the PR Reviewer will start writing reviews from the next PR onward.
