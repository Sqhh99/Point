# Test: ⑥ Branch UI supplemental tests (context isolation, sibling responses, switching, branching from any message)

Date: 2026-10-12 | Branch: `test/branch-ui-extra` → `main` | Base: `f1b45b0` (#42)
Related records: `docs/work-logs/2026-10-12-branch-ui-extra-tests.md`, `docs/pull-requests/2026-10-12-branch-ui.md`

## Related
- #42: Branch UI (⑥).
- Checked the old "regenerate preserves branches" test first: #42 already converted that `it.fails` in `branches-extra.test.ts` to a regular `it`, so no change is needed here.

## What changed
- Added `apps/desktop/test/main/branch-ui-extra.test.ts` with 20 test cases.
  - Wrapped `FakeProvider.prototype.chat` with a spy to record the full message list sent to the model on every call.
- **Context isolation (priority)**:
  - Follow-up after switching to response 2/3: messages sent to the model include only the root → current path, excluding responses 1/3 and 3/3, follow-ups under 1/3, and follow-up branches forked from 3/3.
  - Continuing to ask inside a follow-up branch: sees the branch's origin path, and does not see main-line messages after the origin, other sibling responses, or other branches. Same behavior when selecting text inside a branch to fork a nested branch.
  - Regenerate: sends only the path up to that question, excluding the question's existing previous responses.
- **Regenerate**:
  - Consecutive regenerations produce 1/3 through 3/3 in creation order; follow-ups and follow-up branches under old responses are all preserved, and `branch_origin` is unchanged.
  - Regenerating inside a follow-up branch: the new response is a sibling response within the branch, and the breadcrumb is unchanged.
- **‹ n/m › switcher**:
  - Steps to adjacent items using the same approach as `AIPanel`'s `stepSibling`: pressing ‹ at 1/m or › at m/m does not switch.
  - Switching displays that item's own subtree (`latestLeaf`); defaults to the latest item.
  - Follow-up branches do not count as sibling items.
- **Current selection is not persisted**: after reloading the workspace, the tree and sibling relationships are completely identical, but the latest item is shown by default. This matches the design and is documented here.
- **Branch from any message**:
  - Branching from a main-line response: the new question's `parent_id` is that response, with no `branch_origin` written.
  - Branching from a main-line question: the new question is a sibling of the original question.
  - Branching from a response inside a follow-up branch: stays inside the branch, preserving the breadcrumb.
  - Nested follow-up branch: `branch_origin` points to the inner response and appears nested in the branch tree.
- **New IPCs added in #42**:
  - All of the following requests are rejected with nothing written: `parentId` from another conversation, `parentId` from another conversation on regenerate, `branch.sourceId` from another conversation, and `parentId` with a non-existent id.
  - `conversations:tree` returns only messages and branch origins for that conversation. All three tables remain completely unchanged before and after the call. Returns an empty result for invalid or unknown ids.
  - Consecutive writes within the same millisecond with a frozen clock: timestamps strictly increase, and sibling message ordering remains unchanged after reload.
- **Deletion and edge cases**:
  - Deleting a conversation cleans up both its messages and `branch_origin` rows, leaving no orphan rows behind.
  - Passing `parentId` or regenerating on a deleted conversation: rejected with nothing written.
  - Passing a `parentId` pointing to a response when regenerating: rejected.
  - Sending a non-"ask" task type, or regenerate, together with a follow-up branch: rejected.

## Issues found (product bug, marked with `it.fails`)
- Location: `apps/desktop/src/renderer/AIPanel.tsx:327` (`forkFrom`).
- When clicking "Branch from here" on a question, the renderer sends `parentId = <this question's parentId>`. If this question is the first question of a follow-up branch, its parent message is the source response.
- Result: the edited & re-asked new question is saved as a regular follow-up on the main line. It leaves the branch and does not appear as 2/2 alongside the original question, contradicting the #42 record stating "the new question is a sibling of the original question and both appear in the switcher".
- Confirmed: changing `it.fails` to `it` fails with `expected [ Array(1) ] to deeply equal [ …(2) ]`.
- Fixing this requires `main` to support "forking another branch with the same span" (e.g., reusing the original branch's `branch_origin`); changing only the renderer is not enough.

## Change type
- [x] Tests, docs, CI, or build only

## Version
- No version bump

## How tested
- [x] `pnpm lint`
- [x] `pnpm typecheck`
- [x] `pnpm test`: core 148 passed; main 636 passed, 14 skipped (local Linux; skipped tests are pre-existing cases plus Windows-only junction cases).
- [x] Ran the 3 context-isolation test cases locally on their own first; all passed.
- [ ] Renderer component tests: the repo has no renderer test environment. Switching logic is verified using the same set of pure `core` functions called by `AIPanel`.

## Checklist
- No product code, version number, or workflow changes.

## AI disclosure
- Tests and this document were written by AI (Tester).
