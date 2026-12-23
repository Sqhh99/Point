# Test: tasks:run Argument Type Validation (parentId / siblingOf) and groupBySpan

Date: 2026-10-12 | Branch: `test/run-args-validation` → `main` | Base: `a52febb` (includes #48 `413e936`)
Related records: `docs/work-logs/2026-10-12-run-args-validation-tests.md`, #47

## Context
- #48: Validate argument types up front in `tasks:run`; added shared `groupBySpan`.
- The two `it.fails` cases from #47 were converted to regular `it` tests in #48 and now both pass:
  - `fork-sibling-extra.test.ts:93` (malformed `siblingOf` is rejected when there is no conversation).
  - `fork-sibling-extra.test.ts:245` ("⑂ 2 branches").

## What Changed
- Added `apps/desktop/test/main/run-args-validation.test.ts` with 42 test cases.
  - Every rejection case compares row counts across `messages`, `branch_origin`, and `conversations` to confirm zero rows were written.
- **parentId**:
  - The following values report "Invalid parentId" regardless of whether `conversationId` is provided: number, `0`, empty string, `false`, `true`, object, array, 65-character string.
  - `null` creates a new root question. A valid ID attaches under the target message. Omitting it or passing `undefined` behaves identically to not having the field.
- **siblingOf**:
  - `null` and all the malformed values above report "Invalid siblingOf" regardless of whether `conversationId` is provided.
  - A well-formed value with no conversation reports "Conversation does not exist" and writes nothing.
  - A valid `siblingOf` is accepted.
- **groupBySpan** (verified through the public `branchCounts`, `branchesFrom`, and `siblingsOf` functions):
  - Multiple edit & re-ask calls on the same text span merge into one group, and all three functions return consistent results.
  - Differing in any of `source`, `start`, `end`, or `quote` splits entries into separate groups.
  - Delimiters or quotes inside `id` or `quote`, or numbers whose concatenation looks identical, never collide on group keys.
  - Empty input or unknown source returns 0.

## Issues Found
- None.

## Change Type
- [x] Tests, docs, CI, or build only

## Version
- No version bump

## How Tested
- [x] `pnpm lint`
- [x] `pnpm typecheck`
- [x] `pnpm test`: core 151 passed; main 711 passed, 14 skipped (local Linux; skipped cases are pre-existing tests plus Windows-only junction tests).

## Checklist
- Did not modify product code, version number, or workflows.

## AI Disclosure
- Tests and this document were written by AI (Tester).
