# Work Log: E2E Coverage for Chat Panel Width Preference (Write Only on Drag End; Resize and Relaunch Do Not Overwrite)

- **Date:** 2026-10-21
- **Branch:** `test/chat-width-pref` (branched from `main` at `0cf3807`)
- **Author:** Tester bot
- **Related Records:** PR Record [../pull-requests/2026-10-21-chat-width-pref.md](../pull-requests/2026-10-21-chat-width-pref.md); prior work [2026-10-21-titlebar-narrow.md](2026-10-21-titlebar-narrow.md), [2026-10-21-titlebar-min-width-capture.md](2026-10-21-titlebar-min-width-capture.md)

## 1. Request
> open a test-only PR from latest main for the chat-width preference check (your zz-local-recheck spec, cleaned up): drag to W → shrink to minWidth → enlarge restores W; relaunch restores W; stored too-wide value is display-clamped and not rewritten; resize/relaunch/click-without-drag never rewrite `point.chatWidth`. Find the key by behaviour like #68 did (no hardcoded name if avoidable), read minWidth from getMinimumSize(), no hardcoded 924/1280 assumptions beyond what the runner screen allows (mac runner is 1024×677: pick W and window sizes that fit both platforms).

The rule defined by the System Architect is: the chat panel width is a user preference written only when a splitter drag finishes; window resizing and relaunches only clamp the displayed width without overwriting the stored value. This PR adds only a single e2e test to verify this rule.

## 2. Plan
1. A temporary spec (`zz-local-recheck`) was written during local re-verification on `main` `0cf3807` and already passed on Linux xvfb. Clean it up into a formal test `apps/desktop/e2e/chat-width-pref.spec.ts` and remove hardcoded dimensions.
2. Window sizes: read the minimum size from `getMinimumSize()`; set the larger window width to `min(workAreaWidth, minWidth + 300)` and height to `minHeight`, so it also fits on the macOS runner (1024×677). Set `W` to the midpoint of the splitter's draggable range (from narrowest to widest chat panel) at the larger window size.
3. Do not hardcode the storage key: read `localStorage` before and after dragging to `W`, and identify the entry updated to match the displayed width.
4. Run `lint`, `typecheck`, `pnpm test`, and the full e2e suite (with a throwaway keyring) locally, then open the PR, wait for CI on both platforms, and download artifacts.

## 3. Modified Files
| File | Change | Requirement |
|------|--------|-------------|
| `apps/desktop/e2e/chat-width-pref.spec.ts` | Added e2e test: drag to `W` → shrink to minimum width → enlarge restores `W`; click without dragging; relaunch restores `W`; store an overly wide value (3× the widest chat panel width at the larger window size) then relaunch—display is clamped while stored value stays unchanged; resize, relaunch, and click never overwrite the stored value. Writes measurements to `test-results/screenshots/chat-width-pref-<platform>.json`, logs a `CHAT-WIDTH-PREF` line, and captures screenshots | All checks from the request |
| `docs/work-logs/2026-10-21-chat-width-pref.md` | This work log | project-records |
| `docs/pull-requests/2026-10-21-chat-width-pref.md` | PR Record (also used as the PR body) | project-records |

No changes to product code, workflows, version numbers, or lockfile. No tests skipped.

## 4. Verification (Local Linux xvfb, Pre-Commit)
- `pnpm lint`, `pnpm typecheck`: passed.
- `pnpm test`: 208 core tests passed; 772 main tests passed, 14 skipped (same as `main`).
- Running the new test standalone: passed. Measurements: minimum window 924×600, work area width 1280, larger window 1224×600.
  - Draggable range: chat panel 320 to 620, `W` = 470; storage key discovered by behavior is `point.chatWidth`.
  - Shrunk to 924: displayed reading pane 360, chat panel 320, stored value remains 470.
  - Enlarged back to 1224: chat panel 470, stored value 470.
  - Click without dragging: stored value 470.
  - Relaunch: stored value 470, chat panel 470.
  - After storing overly wide value 1860 and relaunching: stored value 1860, displayed chat panel 620, reading pane 360; shrunk to 924 shows 320, enlarged back shows 620; clicking once more leaves stored value at 1860.
- Full e2e suite (throwaway keyring): on the first run, gnome-keyring popped up a system prompt (`org.gnome.keyring.SystemPrompter` in logs), causing 5 existing keyring-dependent tests to time out. That was a local keyring environment issue unrelated to this change. Re-running gave 41 passed, 0 skipped (1 new test added on top of the 40 on `main`).
- See the PR Record for CI results on both platforms.

## 5. Remaining Items
- Partial overlap with an existing test: `"splitter: chat width 600 … storage stays 600"` in `titlebar.spec.ts` (added in #69) already covers "drag → shrink → enlarge restores, stored value unchanged". However, it hardcodes `point.chatWidth`, `main.center`, and `.ai-panel`. This test adds coverage for relaunch, click-without-drag, and overly wide stored values, without hardcoding the storage key or dimensions.
- Not covered: clamping when the sidebar is collapsed (40px narrow strip); multi-monitor and DPI scaling; page zoom (`Ctrl+=` currently has no effect).

## 6. CI Results (2026-10-21)
- Commit `ab4ca54`, run `39627089349`: 6/6 passed. E2E passed 41 tests on both `windows-latest` and `macos-latest`.
- The new test recorded identical measurements on both platforms (work area width 1024 on both): minimum window 924, larger window 1024, chat panel draggable range 320 to 420, `W` = 370, storage key `point.chatWidth`.
  - Shrunk to 924 displays 320; enlarged restores 370; click-only and relaunch do not overwrite the stored value.
  - After storing overly wide value 1260: displays 420; shrunk to 924 displays 320; enlarged back displays 420; stored value remains 1260 throughout.
- Artifacts downloaded to `/workspace/evidence/chatpref-pr/run-39627089349/` on the Tester machine. The CI Results section of the PR Record was added in a docs-only commit.
