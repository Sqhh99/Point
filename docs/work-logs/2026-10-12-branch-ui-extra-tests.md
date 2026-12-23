# Work Log: ⑥ Extra Tests for Branch UI

Date: 2026-10-12 | Branch: `test/branch-ui-extra` → `main` | Baseline: `f1b45b0` (#42)
Related Records: `docs/work-logs/2026-10-12-branch-ui-extra-tests.md`, `docs/pull-requests/2026-10-12-branch-ui.md`

## Related
- #42: Branch UI (⑥).
- Checked the old "regeneration preserves branches" case first: #42 had already converted that `it.fails` in `branches-extra.test.ts` to a regular `it`. No further change needed here.

## What Changed
- Added `apps/desktop/test/main/branch-ui-extra.test.ts` with 20 test cases.
  - Wrapped `FakeProvider.prototype.chat` with a spy to record the full message list sent to the model on every call.
- **Context isolation (priority):**
  - Asking a follow-up after switching to reply 2/3: the payload sent to the model contains only the root → current path. It excludes replies 1/3 and 3/3, follow-ups under 1/3, and follow-up branches spawned from 3/3.
  - Continuing to ask inside a follow-up branch: sees the branch's origin path, and does not see main-thread content after the origin, sibling replies, or other branches. The same holds for nested branches created by selecting text inside a branch.
  - Regeneration: sends only the path up to this question, excluding existing old replies to it.
- **Regeneration:**
  - Repeated regenerations produce 1/3 through 3/3 in creation order; follow-ups and follow-up branches under old replies are preserved, and `branch_origin` remains unchanged.
  - Regenerating inside a follow-up branch: the new reply is a sibling reply within the branch, and breadcrumbs remain unchanged.
- **‹ n/m › switcher:**
  - Uses the same adjacent-item lookup as `AIPanel`'s `stepSibling`: pressing ‹ at 1/m or › at m/m does not switch.
  - After switching, the content displayed is that item's own subtree (`latestLeaf`); the latest item is displayed by default.
  - Follow-up branches do not count as sibling items.
- **Currently selected item is not persisted:** After reloading the workspace, the tree and sibling relationships are identical, but the latest item is shown by default. This matches the design and is documented here.
- **Branching from any message:**
  - Branching from a main-thread reply: the new question's `parent_id` is that reply, with no `branch_origin` written.
  - Branching from a main-thread question: the new question is a sibling of the original question.
  - Branching from a reply inside a follow-up branch: stays inside the branch and preserves breadcrumbs.
  - Nested follow-up branch: `branch_origin` points to the inner reply and displays as nested in the branch tree.
- **New IPCs added in #42:**
  - All of the following requests are rejected with nothing written: `parentId` from another conversation, `parentId` from another conversation during regeneration, `branch.sourceId` from another conversation, and a non-existent `parentId`.
  - `conversations:tree` returns only messages and branch origins for that conversation. All three tables remain completely unchanged before and after the call. Invalid or unknown IDs return an empty result.
  - Consecutive writes within the same millisecond with a frozen clock: timestamps strictly increase, and sibling ordering remains unchanged after reload.
- **Deletion and edge cases:**
  - Deleting a conversation removes all of its messages and `branch_origin` rows, leaving no orphan rows.
  - Passing `parentId` or regenerating on a deleted conversation: rejected, nothing written.
  - Regenerating with `parentId` pointing to an assistant reply: rejected.
  - Sending a non-"ask" task type or regeneration together with a follow-up branch: rejected.

## Issue Found (Product Bug, Marked with `it.fails`)
- Location: `apps/desktop/src/renderer/AIPanel.tsx:327` (`forkFrom`).
- When clicking "Branch from here" on a question, the renderer sends `parentId = this question's parentId`. If this question is the first question of a follow-up branch, its parent message is the source assistant reply.
- Result: the edited & re-asked question is stored as an ordinary follow-up on the main thread. It leaves the branch and does not appear as 2/2 alongside the original question, conflicting with #42's record stating that "the new question is a sibling of the original question and both appear in the switcher".
- Verified: changing `it.fails` to `it` fails with `expected [ Array(1) ] to deeply equal [ …(2) ]`.
- Fixing this requires main-process support for "spawning another branch with the same span" (e.g., reusing the original branch's `branch_origin`); changing only the renderer is insufficient.

## Change Type
- [x] Tests, documentation, CI, or build only

## Version Number
- No version bump

## How to Test
- [x] `pnpm lint`
- [x] `pnpm typecheck`
- [x] `pnpm test`: 148 core tests passed; 636 main tests passed, 14 skipped (local Linux; skipped tests are existing cases plus Windows-only junction tests).
- [x] The 3 context isolation test cases were run individually locally first and all passed.
- [ ] Renderer component tests: the repo has no renderer test environment. Switching logic was verified using the same core pure functions called by `AIPanel`.

## Checklist
- No changes to product code, version number, or workflows.

## AI Declaration
- Tests and this document were written by AI (Tester).
