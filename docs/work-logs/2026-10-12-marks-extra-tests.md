# Work Log: Additional Tests for ④ Marks & Ask Together (#40)

- **Date:** 2026-10-12
- **Branch:** `test/marks-extra` (branched from `main` at `5b43d8c`; #40 already squash-merged)
- **Executor:** Tester
- **Related records:** [PR Record](../pull-requests/2026-10-12-marks-extra-tests.md)

## 1. Request
Add unit and integration tests for ④ covering:
- Migration 003 is idempotent and runs after 001 and 002;
- Foreign key checks (`foreign_keys`) are enabled on every database connection;
- Deleting a document cascades to delete its marks; deleting a mark does not delete its screenshot file;
- Validation of mark positions (`anchor`); `isCaptureSha` behaves consistently between core and main;
- Ask Together: arranges content in selection order, enforces a maximum of 20 marks, rejects marks from other documents, validates `sha` for region marks, and returns `no_vision` when the model does not support vision.

Known bug: `loadBatch` skips checking which document marks belong to when `docId` is empty; write as `it.fails`.

Per the `fix/marks-followup` plan (`RegionAnchor` only stores `sha`, `page`, and `rect`), region mark round-trip tests only assert `sha` and `page`, plus add one case verifying that `anchor_json` stored in the database does not contain `path` or `imagePath`.

## 2. Plan
1. Read `packages/core/src/marks/index.ts`, `003_marks.ts`, `marks-ipc.ts`, `tasks-ipc.ts`, and existing `marks.test.ts`.
2. Add `apps/desktop/test/main/marks-extra.test.ts`, using `realpathSync.native` consistently for temporary directories.
3. Temporarily change `it.fails` back to `it` to verify that it actually fails.

## 3. Modified Files
| File | Change | Requirement |
|------|--------|-------------|
| `apps/desktop/test/main/marks-extra.test.ts` | Added 74 test cases (2 `it.fails`, two inputs for the same bug) | See above |
| This work log and PR record | Added | project-records |

## 4. Verification
- Local Linux: `pnpm lint` and `pnpm typecheck` passed; `pnpm test` passed: core 143; main 617 total, 613 passed and 4 skipped (all platform-gated cases in existing `open-extra`). All 74 cases in this PR's file passed with none skipped.
- Temporarily changed `it.fails` back to `it` and ran: both `docId: ""` and omitted `docId` failed with `promise resolved … instead of rejecting`, confirming the bug.
- The current `RegionAnchor` already stores no path (only `kind`, `sha`, `width`, `height`, `blockId`, `page`), so "no `path`/`imagePath` in `anchor_json`" is a normal `it` and passes right now.
- Found while writing tests: `better-sqlite3` enables `foreign_keys` by default. Therefore, the "no cascade delete when foreign keys are off" test must explicitly run `foreign_keys = OFF` to prove the setting actually affects behavior.

## 5. Bugs Found (Unfixed)
1. **When `docId` is empty or omitted in Ask Together, mark document ownership is not checked:**
   - `apps/desktop/src/main/marks-ipc.ts:38` only checks `m.docId !== docId` when `docId` is truthy.
   - `validate` in `apps/desktop/src/main/tasks-ipc.ts:26` passes `docId` through verbatim, allowing `""`.
   - As a result, marks from different documents can be combined into the same question.
   - Suggestion: Require a valid `docId` whenever `marks` is passed; or regardless of `docId`, directly require all marks to belong to the same document.

## 6. Addendum: Final CI Run for #35
- Run 38281429267 after merging #35 (`test/viewer-extra`) at `9615c0f`: `check`, `e2e`, and `package` all passed on both Windows and macOS.
  - `check (windows-latest)`: core 138; main 266 passed, 3 skipped (POSIX-only cases).
  - `check (macos-latest)`: core 138; main 267 passed, 2 skipped (win32-only cases).
  - `e2e`: 12 passed on both platforms.
- This run had not finished when the #35 work log was written, so it is recorded here.
