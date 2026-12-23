# Work Log: Additional Boundary Tests for `layout.ts` in #27

- **Date:** 2026-10-12
- **Branch:** `test/layout-extra` (branched from `feat/titlebar-layout` at `4160f2e`; #27 not yet merged)
- **Executor:** Tester
- **Related records:** [PR Record](../pull-requests/2026-10-12-layout-extra-tests.md), [#27 Work Log](./2026-10-12-titlebar-layout.md), [Previous Test Work Log](./2026-10-12-titlebar-layout-extra-tests.md)

## 1. Request
The Feature Implementer extracted `renderer/layout.ts` (`clampChatWidth`, `isToggleLibraryKey`) and `layout.test.ts` in `4160f2e`. Review test coverage gaps and add tests only if meaningful gaps exist, without blocking #27.

## 2. Plan
1. Read `layout.ts`, `layout.test.ts`, and call sites in `App.tsx`.
2. List gaps: `319`/`641`, boundary decimals, `-Infinity`, whitespace strings, `1e3`/`0x200`, modifier key combinations, non-`\\` keys, and auto-repeat events.
3. Add `test/main/layout-extra.test.ts`, mark genuine bugs with `it.fails`, and temporarily switch back to `it` to confirm failure is caused by the bug.

## 3. Modified Files
| File | Change | Requirement |
|------|--------|-------------|
| `apps/desktop/test/main/layout-extra.test.ts` | Added 54 test cases (1 `it.fails`) | Cover width and shortcut edge cases |
| This work log and PR record | Added | project-records |

## 4. Verification
- Temporarily changed `it.fails` back to `it` and ran tests: `AssertionError: expected true to be false`, 1 failed and 53 passed, failing specifically on the bug below. Reverted to `it.fails`.
- Local `pnpm lint`, `pnpm typecheck`, and `pnpm test` results are recorded in the PR record. Did not run E2E.

## 5. Follow-Up Items
- **Bug (unfixed):** `isToggleLibraryKey` ignores `KeyboardEvent.repeat`, and `App.tsx` toggles the left sidebar on every `keydown`. Holding down ⌘\\ / Ctrl+\\ causes OS auto-repeat to repeatedly open and close the left sidebar. Fix: return `false` when `e.repeat` is true, then change `it.fails` back to `it`.
- Current behavior notes (not bugs): Ctrl+\\ on macOS and Win+\\ (`metaKey`) on Windows also trigger it; `"0x200"` is parsed as `512`. Tests lock in current behavior; any changes are up to the Feature Implementer and UI Designer.
