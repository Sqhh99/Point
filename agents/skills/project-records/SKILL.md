---
name: project-records
description: Write required project records for Point — Work Logs after modifying files, Code Reviews after reviewing code, and PR Records before opening a PR. Must be used whenever completing any of these three tasks.
---

# Project Records

Point maintains three categories of permanent records under `docs/`. They are mandatory, not optional extras: decisions that only exist in conversation are lost as soon as the session ends. The user does not read PRs and only gives feedback after using the software, so these records are the project's only traceable process trail.

## Three Categories of Records

| Record | When to Write | Directory | Author |
|------|--------|------|------|
| Work Log | Any request that modifies repository files | `docs/work-logs/` | The contributor making the changes |
| Code Review | When reviewing a PR based on risk and repository rules | `docs/code-reviews/` | The person actually performing the independent review (must not have participated in implementation) |
| PR Record | Before opening a PR | `docs/pull-requests/` | The contributor opening the PR |

- Write records in English; quote requests in English (translating them into English if originally in another language).
- Use the uniform filename format `YYYY-MM-DD-<topic>.md`, where `<topic>` is short kebab-case; PR Records use the branch topic. Use absolute dates (`2026-10-12`), never "today" or "last week".
- Cross-link all three records for the same piece of work: the Work Log links to the Code Review and PR Record, the Code Review's status summary links back to the Work Log, and the PR Record links to the other two. Use repository-relative paths (`../work-logs/...`) so links work on GitHub.
- Commit each record in the same PR as the changes it describes. For Code Reviews, the independent reviewer either opens a separate small PR modifying only `docs/code-reviews/` or pushes directly to the reviewed PR's branch (with the author's agreement). Independent reviews are conducted according to risk and repository rules without bypassing required reviews.

## General Rules

- **Never check off a command you did not run.** Leave it unchecked and explain why next to it. This is the easiest rule to quietly violate, and breaking it undermines trust in all other records.
- **State verification status explicitly**, including "not built, not tested". For dual-platform CI results, specify the exact commit and jobs.
- **Document what was not done and what was not covered** just as carefully as what was done. Scope boundaries are the hardest thing for future readers to reconstruct.
- **Version number**: For feature or bug-fix PRs, state which segment of `va.b.c` was bumped and why (`a`: major upgrade or architectural change; `b`: substantial feature change or optimization; `c`: bug fix or minor optimization). For documentation or design mockup PRs, write "No version bump".
- **AI disclosure**: If AI tools were used, state which parts were AI-assisted and whether they were verified.

## 1. Work Log — `docs/work-logs/YYYY-MM-DD-<topic>.md`

Write one for each request that modifies files, covering the full "Request -> Plan -> Changes" flow. For direct follow-ups on the same request on the same day, append a section to that day's file.

```markdown
# Work Log: <One-line topic>

- **Date:** YYYY-MM-DD
- **Branch:** `<branch>` (branched from `main` at `<commit>`)
- **Author:** <name>
- **Related Records:** links to Code Review / PR Record

## 1. Request
> Original request (in English)
One or two sentences summarizing what this request actually asks for.

## 2. Plan
List the steps in actual execution order.

## 3. Changed Files
| File | Change | Requirement Addressed |
For each file, explain why it was changed, not just what changed.

## 4. Verification
What was run, what was not run, and why. If something was not run, say so plainly.

## 5. Follow-ups / Remaining Items
What was left unfinished, uncovered, or needs follow-up.
```

## 2. Code Review — `docs/code-reviews/YYYY-MM-DD-<short-title>.md`

Write one after every PR review, whether or not it resulted in changes.

```markdown
# <Title> Code Review

- **Date:** YYYY-MM-DD
- **PR:** #<n>, reviewed at commit `<sha>`
- **Scope:** What was read and how it was reviewed (reading source code, tracing call chains, running CI / local runs)
- **Not Covered:** Parts intentionally not examined

## Status Summary
A short paragraph stating whether issues have been addressed, followed by the issue table.

| # | Issue | Severity | Status |
|---|------|--------|------------|
| 1 | ... | Medium | ❌ Open / ✅ Resolved — YYYY-MM-DD |

## Merge Gates
Results for dual-platform CI, blocking discussions, version number, and security gates.

## <n>. <Issue Title>
**Location:** `file:line` · **Severity:** ... · **Status:** ...
What is wrong, what path triggers it, and how easy it is to hit in practice — write factually without exaggerating severity.
**Fix:** Add after resolution, describing the actual change rather than the intent.

## Confirmed Correct — Do Not "Fix" These
Places that look like bugs at first glance but are actually handled correctly, to prevent future regressions.
```

The "Status" column is the whole point of this document and must be kept up to date. When an issue is later fixed, update this file in place rather than creating a second file for the same review. Keep line numbers as they were at review time; the header records the commit.

## 3. PR Record — `docs/pull-requests/YYYY-MM-DD-<branch-topic>.md`

Write this **before** opening the PR, then use it directly as the PR body.

```markdown
# PR: <Title>

- **Date:** / **Branch:** `<branch>` → `main` / **Base commit:** `<sha>` / **Related Records:**

## Related
Linked issues or problem being solved (write "Related to #123").

## What Changed
Changes noticeable to users or developers — do not just paste a file list.

## Change Type
- [ ] Bug fix
- [ ] New feature
- [ ] Performance or refactor (no behavior change)
- [ ] Docs, CI, or build only

## Version Number
Which segment was bumped and why; or "No version bump".

## How to Test
- [ ] `pnpm lint` and `pnpm typecheck` passed
- [ ] `pnpm test` passed (core + main)
- [ ] `pnpm e2e` passed
- [ ] Windows and macOS CI all green (specify commit)
- [ ] Manually walked through affected flows in the app (specify which)
Leave any unrun items unchecked and state why, plus who will run them and in which environment before merging.

## Checklist
- [ ] UI changes include before/after screenshots under `docs/pull-requests/assets/<filename>/`
- [ ] Database schema changes include migration scripts and migration tests
- [ ] Packaging layout, dependency, or security-related (CSP, IPC, external content rendering) changes are called out separately above
- [ ] AI disclosure: if AI tools were used, which parts were AI-assisted and whether they were verified
```

The PR body must match this file's contents.

## Extending This Skill

Adding a new record category requires three things: a trigger condition, a directory under `docs/`, and a template here. Add a row to the table above, add a numbered section, and add the trigger condition under "Required Records" in the root `AGENTS.md` so contributors know to write it without reading this file. Keep the `YYYY-MM-DD-<topic>.md` naming convention so directories stay sortable and searchable by date.
