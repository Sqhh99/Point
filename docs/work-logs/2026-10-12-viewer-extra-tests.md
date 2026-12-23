# Work Log: Add Extra Tests for #34 (② Viewers, Open File, Excel)

- **Date:** 2026-10-12
- **Branch:** `test/viewer-extra` (branched from `feat/viewers` at `24ec7f2`, #34 unmerged)
- **Executor:** Tester
- **Related Records:** [PR Record](../pull-requests/2026-10-12-viewer-extra-tests.md), [#34 Work Log](./2026-10-12-viewers.md)

## 1. Request
Add tests for #34: various paths for `resolveOpenTarget`, opening recent records by index, `will-navigate` on drag-and-drop, Excel/CSV, and malformed PDF/Word files. Do not block #34.

## 2. Plan
1. Read `open-ipc.ts`, `recent.ts`, `xlsx.ts`, and the existing `open.test.ts` and `xlsx.test.ts`.
2. Add `packages/core/test/viewer-extra.test.ts` and `apps/desktop/test/main/open-extra.test.ts`.
3. Mark real bugs with `it.fails`, then temporarily switch them back to `it` to confirm they actually fail due to the bug.

## 3. Modified Files
| File | Changes | Requirement |
|------|---------|-------------|
| `packages/core/test/viewer-extra.test.ts` | 36 test cases (2 `it.fails`) | Excel/CSV/PDF/Word |
| `apps/desktop/test/main/open-extra.test.ts` | 60 test cases (2 `it.fails`, of which the macOS one only runs on case-insensitive volumes) | Open paths, recent records, drag-and-drop |
| This log and PR record | Added | project-records |

## 4. Verification
- `pnpm lint` passed. `pnpm test` passed: core 137; main 266, with 262 passed and 4 skipped.
- All 4 skipped cases are gated by platform conditions and will run in CI: 2 run only on win32 (drive-relative paths with mixed separators, trailing dots and spaces), and 2 run only on case-insensitive volumes (macOS, Windows). They do not run locally on Linux. The symlink suite skips as a whole in environments that cannot create symlinks, but both macOS and Windows CI runners can create them.
- Confirmed failures (by temporarily changing `it.fails` back to `it`): UTF-16 CSV produces `\uFFFD` garbled text; GBK CSV produces `\uFFFD` garbled text; stale index opens `r0.md` instead of the expected `r1.md`. The macOS scratch case-sensitivity test cannot be verified locally; will check CI.
- **`pnpm typecheck` fails, not caused by this PR:** #34's own `test/main/open.test.ts` has TS18046 errors on lines 33, 34, 52, 53, and 99 (`'r'/'recent' is of type 'unknown'`). Removing this PR's files still fails identically at `24ec7f2`, and #34's CI check is also red. The files added in this PR have no type errors. Did not modify #34's files.

## 5. Bugs Discovered (Unfixed)
1. CSV is decoded as UTF-8 only (`TextDecoder("utf-8")` in `packages/core/src/docs/xlsx.ts`): both UTF-16 CSV (Excel's "Unicode Text") and GBK CSV (Excel's default CSV on Chinese Windows) turn into garbled text.
2. When opening a recent record by index, the index refers to the list after filtering out non-existent files (`openRecentAt` in `apps/desktop/src/main/open-ipc.ts`), which re-filters on every call. If an earlier entry is deleted while the menu is open, clicking item `i` opens a different file.
3. (macOS, pending CI confirmation) `resolveOpenTarget` uses `realpathSync` (the JS implementation), which preserves the casing passed by the caller; on darwin `path.relative` is case-sensitive, so `…/SCRATCH` is not recognized as the scratch directory. This can be fixed by switching to `realpathSync.native`.

## 6. Addendum: Merged #34's typecheck Fix (2026-10-12)
- Merged `origin/feat/viewers` (containing `6187aab`) via a normal merge commit—no rebase and no force-push.
- Local Linux: lint and typecheck passed; core 137; main 262 passed, 4 skipped.
- **CI run 38279933704:**
  - check (windows-latest) passed: core 137; main 263 passed, 3 skipped (3 cases that run only on POSIX).
  - check (macos-latest) failed: main 263 passed, 1 failed, 2 skipped (2 cases that run only on win32). The failing case is `"a dropped folder becomes the workspace…"` in #34's `open.test.ts`: expected `/var/...`, received `/private/var/...`.
  - e2e and package did not run on either platform (check failed).
  - The macOS scratch case-sensitivity `it.fails` passed, confirming that the test indeed fails on macOS and bug 3 is real on macOS; on Windows the same test passed as a regular `it`.

## 7. Addendum: Reverted it.fails Back to it After #34 Fixes (2026-10-12)
- Merged `origin/feat/viewers` via a normal merge commit (`614264c`: GBK/UTF-16 CSV, stale recent-record index, error prompt wording on open failure; `ee902a6`: `realpathSync.native`, `/private/var` on macOS in tests).
- All 4 `it.fails` cases were converted back to regular `it`, with none remaining failing:
  - CSV UTF-16LE and GBK: now decode correctly.
  - Stale index: `openRecentAt(i, expected)` now requires passing the expected path; if the index does not match, it reports "Invalid recent record" instead of opening another file.
  - Different-case scratch path on macOS: now rejected (verified in CI).
- Assertions adjusted for the new behavior:
  - All `openAt` calls now pass the expected path.
  - The original "moving away and moving back allows reopening" case was changed to: clicking a moved item prompts "File not found; it may have been moved or deleted." and removes it from the recent list.
  - Added: rejected when the index matches but the expected path is wrong or omitted.
- Local Linux: `pnpm lint` and `pnpm typecheck` passed; `pnpm test` passed: core 138; main 269, with 265 passed and 4 skipped by platform conditions. This PR's two files: `viewer-extra` 36, `open-extra` 61.
- **CI run 38280550300:**
  - check (macos-latest) passed: core 138; main 267 passed, 2 skipped (2 cases that run only on win32). The scratch case-sensitivity test passed on macOS after being changed to a regular `it`.
  - check (windows-latest) failed: main 20 failed, 246 passed, 3 skipped. Of the 20 failures, 16 were in this PR's `open-extra` and 4 were in #34's `open.test.ts`. Same cause: on the Windows runner `tmpdir()` returns an 8.3 short path (`RUNNER~1`), the tests used JS `realpathSync` which preserved the short path, while the product code used `.native` which returned the long path (`runneradmin`), causing path comparisons and expected recent-record paths to mismatch. This is a test issue, not a product bug.
  - e2e and package did not run on either platform (check failed).

## 8. Addendum: Switched Test Temp Directory to realpathSync.native (2026-10-12)
- Updated `tmp` in `open-extra.test.ts` to `realpathSync.native(mkdtempSync(...))`. `viewer-extra.test.ts` does not create a temp directory, so no change needed.
- Before pushing, `feat/viewers` had no new commits (still `ee902a6`), so #34's `open.test.ts` is expected to still have 4 short-path failures on Windows, which the Feature Implementer needs to fix.
- Local Linux: `pnpm lint` and `pnpm typecheck` passed; `pnpm test` passed: core 138; main 265 passed, 4 skipped.
- **CI run 38280997549 (`4d10d75`):**
  - check (macos-latest) passed: core 138; main 267 passed, 2 skipped (cases that run only on win32).
  - check (windows-latest) failed: all of this PR's `viewer-extra` (36) and `open-extra` (61, with 3 skipped as POSIX-only) passed; only #34's `open.test.ts` had 4 failures (8.3 short path).
  - e2e and package did not run.

## 9. Addendum: Merged 9615c0f (2026-10-12)
- Merged `origin/feat/viewers` via a normal merge commit (`9615c0f`: #34's `open.test.ts` temp directory also switched to `realpathSync.native`).
- Local Linux: `pnpm lint` and `pnpm typecheck` passed; `pnpm test` passed: core 138; main 265 passed, 4 skipped (2 win32-only, 2 case-insensitive-volume-only).
- This push will trigger a new CI run; awaiting Windows and macOS check, e2e, and package results. This entry was written before pushing; refer to the PR page checks for final results.
