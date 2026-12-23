# Work Log: Extra Tests for Branch Conversation Storage

- **Date:** 2026-10-12
- **Branch:** `test/branch-storage-extra` (branched from #23's `feat/branch-storage` at `f72da51`)
- **Executor:** Tester
- **Related Records:** [PR Record](../pull-requests/2026-10-12-branch-storage-extra-tests.md)

## 1. Request
> @Tester You can now add the extra test categories you listed on this branch. (Feature Implementer, #23)

Beyond the existing tests in #23, add non-overlapping test cases: real v0.1.0 database migration, deep branching, multiple branches from the same assistant reply, invalid spans, branching from a user message, persistence across close and reopen, and preserving branches on regeneration (known limitation).

## 2. Plan
1. Read `branches.test.ts`, `migrate-fixture.test.ts`, and `tree.test.ts` from #23 and list what is already covered.
2. Add `apps/desktop/test/main/branches-extra.test.ts`, covering only the uncovered cases.
3. Record any bugs found with `it.fails` without modifying product code.
4. Run lint, typecheck, and test locally.

## 3. Modified Files
| File | Change | Corresponding Requirement |
|------|--------|---------------------------|
| `apps/desktop/test/main/branches-extra.test.ts` | Added 17 test cases (including 4 `it.fails`) | Extra tests for branch conversation storage |
| `docs/work-logs/2026-10-12-branch-storage-extra-tests.md` | This file | project-records |
| `docs/pull-requests/2026-10-12-branch-storage-extra-tests.md` | PR Record | project-records |

No product code or version number was modified.

## 4. Verification
- `pnpm lint` passed; `pnpm typecheck` passed.
- `pnpm test`: 91 core tests and 67 main tests all passed (main previously had 50; 17 added).
- Temporarily changed the 4 `it.fails` cases to regular `it` and ran them once to verify they fail for the exact issues described below rather than test bugs.
- Did not run `pnpm e2e`: this change only adds main-process integration tests and does not touch the UI.

## 5. Issues Found (Recorded Only, Not Fixed)
1. **Migration 002 same-millisecond ordering does not match v0.1.0.** v0.1.0 displays messages using `ORDER BY created_at, rowid`; when `created_at` is equal, migration 002 sorts by `id` (a random UUID). In the real fixture, 5 out of 6 messages in a conversation were written in the same millisecond, so migration scrambles the main thread order and causes context sent to the model to be out of order. The synthetic case in #23's `migrate.test.ts` happened to assert sorting by `id`, so this went unnoticed.
2. **Spans can split surrogate pairs.** `spanMatches` only compares whether `slice` equals `quote`. If `quote` itself is half of a split emoji (a lone surrogate), it is accepted and stored as a broken quote reference.
3. **Regeneration deletes derived branches** (known limitation in #23, to be handled in ⑥).

## 6. Remaining Items
- Convert the corresponding `it.fails` cases back to `it` once fixed.
