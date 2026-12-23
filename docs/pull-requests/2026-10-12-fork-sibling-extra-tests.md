# Tests: Additional Tests for Edit & Re-ask (siblingOf)

Date: 2026-10-12 | Branch: `test/fork-sibling-extra` → `main` | Base: `b1bb5a0` (#46)
Related records: `docs/work-logs/2026-10-12-fork-sibling-extra-tests.md`, `docs/pull-requests/2026-10-12-fork-sibling.md`

## Related
- #46: Switching "Branch from here" edit & re-ask to use the `siblingOf` field on `tasks:run`.

## What Changed
- Added `apps/desktop/test/main/fork-sibling-extra.test.ts` with 13 test cases, including 2 marked `it.fails`.
- **Validation**: every test compares message count, `branch_origin` row count, and conversation count to confirm rejected requests write zero rows.
  - Passing `siblingOf` alongside any of the following fields is rejected: `parentId` (including `null`), `branch`, `regenerate`.
  - Passing `siblingOf` pointing to an assistant reply, pointing to another conversation, using a nonexistent id, or using malformed values (number, empty string, object, array, boolean) is rejected.
- **Edit & re-ask**:
  - Edit & re-ask on the first question of a follow-up branch: the new question shares the same parent message as the original question, and `branch_origin` is copied verbatim (`source_msg_id`, `start`, `end`, `quote` all match). core's `siblingsOf` displays `2/2`, `3/3` in turn, and the breadcrumb stays inside the branch.
  - Using a trigger to force `branch_origin` insertion to fail: the new message is not inserted either, proving both happen in the same transaction.
  - Edit & re-ask on a main-thread question (including the very first question): does not write `branch_origin`.
  - Edit & re-ask inside a nested follow-up branch: copies the inner origin and preserves nested breadcrumbs.
  - Context isolation: after edit & re-ask, the payload sent to the model contains only the root → new question path, excluding the original question, its reply, and subsequent main-thread messages.
  - After reloading the workspace, sibling relationships and copied `branch_origin` rows persist.
- **⑂ Branch count** (per the Designer's definition: counts distinct source spans grouped by source reply id + start + end + quote, matching `siblingsOf`):
  - Two distinct text spans: counts as 2.
  - Same text with different `start`/`end`: counted separately and not treated as siblings.
  - Same offsets in different replies: counted separately.

## Issues Found (Marked with `it.fails`, All Verified to Fail When Changed Back to `it`)
1. **⑂ Branch count includes edit & re-ask siblings**: `AIPanel.tsx:582` renders `branchesFrom(...).length`, while `tree.ts:177` returns one entry per question.
   - Repro: one text span asked 3 times and another text span asked once. Expected 2, got 4 (`expected 4 to be 2`).
   - The test only asserts the visible number without depending on any yet-to-exist function name. Once fixed, simply change `it.fails` to `it`.
2. **Malformed `siblingOf` is silently ignored when no conversation id is provided**:
   - `tasks-ipc.ts:49` turns non-string values into `""`; `tasks-ipc.ts:72` only checks truthiness.
   - Result: `{ siblingOf: 123 }` without `conversationId` succeeds and creates a new conversation and message (`promise resolved instead of rejecting`).
   - When `conversationId` is provided, it is properly rejected.

## Type of Change
- [x] Tests, documentation, CI, or build only

## Version
- No version bump

## How It Was Tested
- [x] `pnpm lint`
- [x] `pnpm typecheck`
- [x] `pnpm test`: core 149 passed; main 659 passed, 14 skipped (local Linux; skipped tests are existing cases plus Windows-only junction tests).

## Checklist
- No product code, version number, or workflow changes.

## AI Disclosure
- Tests and this document were written by AI (Tester).
