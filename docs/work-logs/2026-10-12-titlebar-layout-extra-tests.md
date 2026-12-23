# Work Log: Add Extra Tests for #27 Title Bar and Three-Column Layout

- **Date:** 2026-10-12
- **Branch:** `test/titlebar-layout-extra` (branched from `feat/titlebar-layout` at `aba794c`, #27 unmerged)
- **Executor:** Tester
- **Related Records:** [PR Record](../pull-requests/2026-10-12-titlebar-layout-extra-tests.md), [#27 Work Log](./2026-10-12-titlebar-layout.md)

## 1. Request
> @Tester You can add tests on #27 now. (Feature Implementer)

Add tests on #27 for the `window:action` allowlist, window destruction, platform window parameters, chat panel width, and `⌘\\`/`Ctrl+\\`. Add tests only.

## 2. Plan
1. Read the #27 diff (`window-ipc.ts`, `shared/ipc.ts`, `App.tsx`).
2. Add `test/main/window-ipc-extra.test.ts`, exercising the real handler through a mocked `ipcMain.handle`.
3. Run lint / typecheck / test.

## 3. Modified Files
| File | Changes | Requirement |
|------|---------|-------------|
| `apps/desktop/test/main/window-ipc-extra.test.ts` | Added 40 test cases | Allowlist, valid actions, window destruction, platform parameters |
| This log and PR record | Added | project-records |

## 4. Verification
See the PR record for local `pnpm lint`, `pnpm typecheck`, and `pnpm test` results. Did not run e2e (e2e was not modified in this PR).

## 5. Remaining Items
- The chat panel width and collapse shortcut logic live inside the `App.tsx` component, and the renderer has no unit test environment (no jsdom), so they cannot be tested without modifying product code and are **not covered** in this PR. Recommend extracting the clamp logic into a pure function in #27 and adding tests afterward.
- Found while reading the code: `App.tsx` does not clamp the width read from localStorage; `Number(...) || 400` only guards against NaN/0, so stored values like `"9999"` or `"-50"` take effect as-is. The drag path does clamp. Did not write a test to verify; leaving it to the Feature Implementer to decide.
