# Work Log: Additional Tests for Edit & Re-Ask (`siblingOf`)

Date: 2026-10-12 | Branch: `test/fork-sibling-extra` → `main` | Base: `b1bb5a0` (#46)
Related records: `docs/work-logs/2026-10-12-fork-sibling-extra-tests.md`, `docs/pull-requests/2026-10-12-fork-sibling.md`

## Related
- #46: Switched "Branch from here" edit & re-ask to use the `siblingOf` field on `tasks:run`.

## What Changed
- Added `apps/desktop/test/main/fork-sibling-extra.test.ts` with 13 test cases, including 2 `it.fails`.
- **Validation**: Every test case compares message count, `branch_origin` row count, and conversation count to verify rejected requests write zero rows.
  - Passing `siblingOf` together with any of `parentId` (including `null`), `branch`, or `regenerate` is rejected.
  - `siblingOf` pointing to an assistant reply, pointing to another conversation, referencing a nonexistent ID, or containing malformed values (number, empty string, object, array, boolean) is rejected.
- **Edit & re-ask**:
  - Editing & re-asking the first question of a follow-up branch: the new question shares the same parent message as the original question, and `branch_origin` is copied verbatim (`source_msg_id`, `start`, `end`, `quote` all identical). Core's `siblingsOf` reports 2/2, 3/3 in sequence, and breadcrumbs remain inside the branch.
  - Using a trigger to make writing `branch_origin` fail: the new message is not written either, confirming both happen in the same transaction.
  - Editing & re-asking a mainline question (including the first question): does not write `branch_origin`.
  - Editing & re-asking a nested follow-up branch: copies the inner branch origin, and breadcrumbs stay nested.
  - Context isolation: after edit & re-ask, the payload sent to the model contains only the root → new question path, excluding the original question, the original answer, and subsequent mainline content.
  - After reloading the workspace, both sibling relationships and copied `branch_origin` rows persist.
- **⑂ Branch count** (per the designer's definition: count distinct source spans, grouped by source reply ID + `start` + `end` + `quote`, consistent with `siblingsOf`):
  - Two different text spans: counted as 2.
  - Same text with different `start`/`end`: counted separately and not treated as siblings.
  - Same offsets in different replies: counted separately.

## Issues Found (marked with `it.fails`; verified to fail when changed back to `it`)
1. **⑂ Branch count includes edit & re-ask questions**: `AIPanel.tsx:582` displays `branchesFrom(...).length`, while `tree.ts:177` returns one entry per question.
   - Repro: One text span is asked 3 times and another text span is asked 1 time. Expected 2, actual 4 (`expected 4 to be 2`).
   - The test asserts only the visible UI count without depending on a function name that does not exist yet. Once fixed, change `it.fails` to `it`.
2. **Malformed `siblingOf` is silently ignored when `conversationId` is omitted**:
   - `tasks-ipc.ts:49` turns non-string values into `""`; `tasks-ipc.ts:72` only checks truthiness.
   - Result: `{ siblingOf: 123 }` without `conversationId` succeeds and creates a new conversation and message (`promise resolved instead of rejecting`).
   - When `conversationId` is provided, it is properly rejected.

## Change Type
- [x] Tests, documentation, CI, or build only

## Version
- No version bump

## How Tested
- [x] `pnpm lint`
- [x] `pnpm typecheck`
- [x] `pnpm test`: core 149 passed; main 659 passed, 14 skipped (local Linux; skipped cases are existing tests and Windows-only junction tests).

## Checklist
- Did not modify product code, version number, or workflows.

## AI Disclosure
- Tests and this document were written by AI (Tester).
