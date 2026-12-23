# Work Log: Extra Tests for #38 (Screenshot Thumbnails and point-capture:// Protocol)

- **Date:** 2026-10-12
- **Branch:** `test/capture-thumbs-extra` (branched from `feat/capture-thumbs` at `baa683d`; #38 not yet merged)
- **Executor:** Tester
- **Related Records:** [PR Record](../pull-requests/2026-10-12-capture-thumbs-extra-tests.md), [#38 Work Log](./2026-10-12-capture-thumbs.md)

## 1. Request
Add tests for the `point-capture://` handler in #38: valid SHA returns 200 and proper response headers; invalid URLs, non-GET requests, symlinks, directories, missing files, and missing workspace all return 404; workspace is resolved per webContents; CSP img-src includes point-capture: and excludes data: and file:.

## 2. Plan
1. Read the new protocol code in `capture.ts`, the CSP in `index.html`, and the existing `capture-protocol.test.ts`.
2. Add `apps/desktop/test/main/capture-protocol-extra.test.ts`.
3. Uppercase SHA: Chromium lowercases the host of standard schemes, so we construct a `Request` directly in unit tests and invoke the handler to assert 404. No e2e test was written for this.

## 3. Modified Files
| File | Change | Corresponding Requirement |
|------|--------|---------------------------|
| `apps/desktop/test/main/capture-protocol-extra.test.ts` | Added 58 test cases (1 `it.fails`) | See above |
| This work log and PR Record | Added | project-records |

## 4. Verification
- Local Linux: `pnpm lint` and `pnpm typecheck` passed; `pnpm test` passed: 143 core; 406 main passed, 4 skipped (all existing platform-conditional cases in `open-extra`). All 58 cases in this PR's file passed (including 1 `it.fails`) with none skipped.
- Temporarily switched `it.fails` back to `it` and ran it; failed as expected: `expected 200 to be 404`.
- Symlink-related cases use `it.runIf(canSymlink)` so they are only skipped when symlinks cannot be created. The tests bundled in #38 skipped symlink cases on Windows via `skipIf`; this PR checks actual capability instead.

## 5. Bug Found (Unfixed)
1. **Still serves files when the captures directory is a symlink** (`captureResponse` in `apps/desktop/src/main/capture.ts` only runs `lstatSync(file)` on the final file): if `.point/captures` (or `.point`) is a symlink pointing elsewhere, regular files there are returned with 200. Recommend verifying `realpath(file)` stays inside `realpath(<root>)/.point/captures`. This is the same class of issue as `readCapture` / `writeCapture` following symlinks reported in #37.

## 6. Design Limitation (Not a Bug, Not Marked `it.fails`)
- Protocol requests do not include the originating webContents, so the handler picks the first surviving bound window on the same session. Today there is only one workspace globally, so it will not read from the wrong one; if windows ever get independent workspaces in the future, windows A and B on the same session cannot be distinguished. Tested: an unbound window on a different session cannot access the handler; after window A on the same session is destroyed, B still works; after both are destroyed, it returns 404.
