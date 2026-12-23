# Work Log: Extra Tests for #36 (③ Region Screenshot, Multimodal, Status Bar)

- **Date:** 2026-10-12
- **Branch:** `test/capture-extra` (branched from `feat/capture` at `468d0c7`; #36 not yet merged)
- **Executor:** Tester
- **Related Records:** [PR Record](../pull-requests/2026-10-12-capture-extra-tests.md), [#36 Work Log](./2026-10-12-capture.md)

## 1. Request
Add tests for #36: screenshot SHA validation, ensuring screenshot paths cannot escape the workspace, whether writes are atomic, Region Select boundary cases, `chat:start` forwarding only role and content, `capabilities.vision` gating, and keeping the `window:*` allowlist unchanged. Tests only.

## 2. Plan
1. Read `capture.ts`, `vision.ts`, `ipc.ts` (chat:start), `tasks-ipc.ts`, and the existing `capture.test.ts`.
2. Add `apps/desktop/test/main/capture-extra.test.ts`.
3. Mark real bugs with `it.fails`, then temporarily switch back to `it` to verify each fails specifically due to that bug.

## 3. Modified Files
| File | Change | Corresponding Requirement |
|------|--------|---------------------------|
| `apps/desktop/test/main/capture-extra.test.ts` | Added 98 test cases (2 `it.fails`) | See above |
| This work log and PR Record | Added | project-records |

## 4. Verification
- Local Linux: `pnpm lint` and `pnpm typecheck` passed; `pnpm test` passed: 143 core; 418 main, with 414 passed and 4 skipped. All 4 skipped cases are existing platform-conditional cases in `open-extra`; nothing in this PR's file was skipped.
- Temporarily switched the 2 `it.fails` cases back to `it` and ran them; both failed as expected:
  - Symlink read: `expected [Function] to throw an error`
  - Symlink write: `expected false to be true`
- The 2 symlink cases use `it.runIf(canSymlink)` so they are only skipped in environments that cannot create symlinks. Windows CI has previously run symlink tests and can create them.
- Atomic writes: `node:fs` calls cannot be intercepted under ESM, so we could not directly assert "write .tmp first then rename". Instead, we verified the outcomes: only `<sha>.png` remains after writing with no `.tmp` leftovers; leftover `.tmp` files from a prior crash do not break the next write; writing identical content twice does not create a second file.

## 5. Bugs Found (Unfixed)
1. **Reading a screenshot follows symlinks** (`apps/desktop/src/main/capture.ts:59-60`, `existsSync(file)` / `readFileSync(file)` in `readCapture`): if `.point/captures/<sha>.png` is a symlink pointing outside the workspace, arbitrary files are read and sent to the model as base64 screenshot data. A workspace is the user's own folder and may come from a synced drive or git repo. Recommend using `lstat` to reject non-regular files, or verifying `realpath` stays inside `<root>/.point/captures`.
2. **Writing a screenshot writes to a symlink target** (`capture.ts:48-52`, `mkdirSync` / `writeFileSync` / `renameSync` in `writeCapture`): if `.point/captures` is a symlink pointing elsewhere, PNG files are written outside the workspace. Same recommended fix as above.
3. Minor issue: if a directory named `<sha>.png` exists, `writeCapture` sees `existsSync` return true and directly returns that SHA, and `readCapture` then throws a raw `EISDIR` error rather than a user-friendly localized message. It does not escape the workspace, so it is not marked `it.fails`; current behavior is simply documented in tests.

## 6. Not Covered
- Region Select interaction in the renderer (`Capture.tsx`) and status bar UI: no renderer unit test environment. `dragRect` already has tests included in #36.
- Actual pixels captured by `capturePage`: needs e2e verification; this PR does not modify e2e.
