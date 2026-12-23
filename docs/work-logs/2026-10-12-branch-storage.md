# Work Log: Branch Conversation Data Storage (⑤)

- **Date:** 2026-10-12
- **Branch:** `feat/branch-storage` (branched from `main` at `282b7ac`)
- **Executor:** Feature Implementer
- **Related Records:** [PR Record](../pull-requests/2026-10-12-branch-storage.md)

## 1. Request
> Needs a dedicated conversation panel. Users should be able to select a passage from the model's reply to ask a follow-up question, creating a branch conversation: the main conversation can have many branches, branches can spawn sub-branches, and conversation history is saved locally.

This item implements only storage and pure functions, without UI (UI is in ⑥). The schema follows `002` defined by the Architect in the group chat.

## 2. Plan
1. Write `002_branches`: add `parent_id` (nullable, indexed) and `parts_json` to `messages`; chain existing messages within the same conversation by `created_at` and `id`; create the `branch_origin` table.
2. Write pure functions in `core/conversations/tree.ts`: root-to-current path, main thread tip, breadcrumbs, branch tree, branch counts, plus span validation and relocation by `quote`.
3. Add `createBranch`, `threadOf`, `getTree`, and `getOrigins` in main-process `conversations.ts`. Update `historyFor` and `dropTrailingAssistant` to traverse only the current thread; existing callers that omit a leaf follow the main thread, preserving previous behavior.
4. Write unit tests and integration tests.

## 3. Modified Files
| File | Change | Corresponding Requirement |
|---|---|---|
| `packages/core/src/db/migrations/002_branches.ts` | New migration | Conversation trees must be stored locally, and old conversations must upgrade cleanly |
| `packages/core/src/db/migrate.ts` | Add `002` to `MIGRATIONS` | Same as above |
| `packages/core/src/conversations/tree.ts` | New pure functions | Context follows only the current branch; breadcrumbs and branch tree |
| `packages/core/src/index.ts` | Exports | |
| `apps/desktop/src/main/conversations.ts` | Added branch read/write APIs; `addMessage` supports `parentId` | Branches and sub-branches |
| `apps/desktop/src/shared/ipc.ts` | Added `parentId` to `StoredMessage` | Renderer will use this to render the tree later |
| `packages/core/test/tree.test.ts`, `apps/desktop/test/main/branches.test.ts` | New tests | Storage must include tests (PR Reviewer gate) |
| `apps/desktop/test/main/migrate*.test.ts` | Added `branch_origin` to expected table names; changed failing-migration test to use a new column name to avoid colliding with `002` | Migrations are now at v2 |

## 4. Verification
- `pnpm test`: 91 core tests and 50 main tests, all passed.
- `pnpm typecheck`, `pnpm lint`: passed.
- CI on both platforms: runs after opening the PR; results are recorded in the PR.
- Not tested in the live UI, as this PR has no UI.

## 5. Remaining Items
- IPC and UI are not wired yet; will be wired in ⑥.
- The `parts_json` column is created, but nothing writes to it yet; waiting for ③ screenshot capture to write to it.
- Regenerating a reply deletes the old reply and cascade-deletes any branches derived from it. When building the UI in ⑥, either prompt the user first or switch to keeping the old reply.

## Post-Review Fixes

- Updated migration `002` to order by `rowid` when timestamps are equal, matching v0.1.0's display order (`created_at, rowid`); sorting by random UUID `id` previously scrambled turns written within the same millisecond.
- Updated `spanMatches` to reject ranges whose start or end falls in the middle of a surrogate pair, preventing half an emoji from being stored as a quote reference.
- Changed the two corresponding `it.fails` cases in `branches-extra.test.ts` back to `it`; "regeneration deletes derived branches" remains `it.fails` and is deferred to ⑥.
