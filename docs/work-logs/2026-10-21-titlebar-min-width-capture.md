# Work Log: E2E Capture of Title Bar Screenshots and Measurements at Minimum Width, 1024px, and Maximized (for #65 Design Review)

- **Date:** 2026-10-21
- **Branch:** `test/titlebar-min-width` (branched from `main` at `9857aa1`, i.e., `main` after #65 was merged)
- **Assignee:** Tester bot
- **Related Records:** PR Record [2026-10-21-titlebar-min-width-capture.md](../pull-requests/2026-10-21-titlebar-min-width-capture.md); #65 Work Log [2026-10-21-titlebar-clip.md](2026-10-21-titlebar-clip.md)

## 1. Request
> open a TEST-ONLY PR on Sqhh99/Point that adds an e2e test capturing the title bar at the narrowest window width, uploaded as CI artifacts on Windows and macOS, for UI designer review of #65

> add the WINDOW-MAXIMIZED state as well as the narrowest width, on both Windows and macOS: screenshot each, and record title bar height, whether the title or buttons are clipped or overflow, whether controls wrap, and the window-control buttons' bounding boxes relative to the screen edge. Hard assertions only for what passes on main.

Test-only addition: no changes to product code, no changes to `.github`, no version bump, no lockfile changes.

## 2. Plan
1. Branch from the latest `main` (`9857aa1`), run `pnpm install --frozen-lockfile` and `pnpm build`.
2. Add `titlebar-narrow.spec.ts` under `apps/desktop/e2e/` (filename chosen to avoid colliding with `titlebar.spec.ts` from #65):
   - Open a workspace and import a PDF with a very long filename so that both the workspace name and filename appear in the title bar, and the reader toolbar is on screen;
   - Resize sequentially to the minimum size (`getMinimumSize()`, currently 900x600), 1024x700, and maximized;
   - In each state, capture screenshots of the title bar and the full window with platform-tagged filenames; write measurements to JSON, attach them to the report via `testInfo.attach`, and print a `TITLEBAR-MEASURE {...}` line for reading from CI logs.
3. Include hard assertions only for what already holds on `main`: title bar is visible, top >= 0, bottom <= viewport height, height is 36px, and title bar buttons do not wrap and stay within the title bar and window.
4. For conditions that do not hold on `main` (reader toolbar overflowing at minimum width, "Fit Width" and "Region Select" wrapping onto two lines), only record them without asserting or skipping.
5. Check the CI artifact upload rules.

## 3. Modified Files
| File | Change | Requirement |
|------|--------|-------------|
| `apps/desktop/e2e/titlebar-narrow.spec.ts` | Added e2e test: screenshots and measurements across three window states, with hard assertions for conditions that pass on `main` | Cross-platform screenshots and measurements needed for design review |
| `docs/work-logs/2026-10-21-titlebar-min-width-capture.md` | This work log | project-records |
| `docs/pull-requests/2026-10-21-titlebar-min-width-capture.md` | PR Record (PR body) | project-records |

## 4. Verification
- `pnpm lint`, `pnpm typecheck`: passed (`9857aa1` plus changes on this branch).
- `pnpm test`: core 205 passed; `test:main` 752 passed, 14 skipped (same as `main`).
- Local Linux xvfb: new test passed standalone; full e2e suite (throwaway gnome-keyring, `POINT_E2E_KEYRING=1`) 37 passed, 0 skipped.
- Local measurements (Linux xvfb, DPR 1):
  - Minimum 900x600: title bar top 0, height 36; filename truncated with ellipsis (width 360px); window buttons 46x36, close button flush with right edge (0px); reader toolbar `scrollWidth` 368 > `clientWidth` 241 (overflow), "Fit Width" and "Region Select" each wrapped to 2 lines.
  - 1024x700: title bar height 36; reader toolbar 368 > 365 still overflowing, both buttons still 2 lines.
  - Maximized: xvfb has no window manager, so `maximize()` has no effect (`isMaximized` remains `false`); this state is only meaningful on Windows / macOS CI.
- See the PR Record for CI results (filled in after pushing).

## 5. Open Items
- CI e2e currently uploads `apps/desktop/test-results` only on failure (`if: failure()`), so screenshots are not uploaded as artifacts on green runs. This PR does not modify the workflow; Release Engineer needs to change `if: failure()` to `if: always()` on the "Upload e2e trace and screenshots on failure" step in `.github/workflows/ci.yml` (the path is already `apps/desktop/test-results`). Until then, measurements can only be read from the `TITLEBAR-MEASURE` lines in CI logs.
- Reader toolbar overflow and button wrapping at 900px and 1024px reflect the current behavior on `main` and are only recorded without assertions; they can be turned into hard assertions once fixed.

## 6. Addendum (2026-10-21): Merge main 2da2ede, Screenshot Directory, Design Rule Assertions

### Request
> merge main 2da2ede into the #68 branch (merge commit, no force-push), make sure all screenshots (narrowest width AND maximized, both OS) are written under apps/desktop/test-results/screenshots, push once.

> encode UI designer's narrow-titlebar rules as assertions at minimum width on both OS ... It is expected these fail on main until the product fix lands; do not skip.

Team decision: on the first CI run, `titlebar-narrow.spec.ts:172` failed on Windows and macOS ("Open ▾" wrapped at minimum width), which is a product defect. Keep that assertion as-is—do not relax, skip, or modify it.

### Changes
- Merged `main` `2da2ede` via a merge commit (#67: CI always uploads `apps/desktop/test-results/screenshots` as `e2e-screenshots-<os>`), without force-pushing.
- Changed screenshots and measurement JSON to be written under `apps/desktop/test-results/screenshots/`, covering minimum width, 1024px, and maximized states with platform-tagged filenames.
- Added the UI Designer's narrow-titlebar rules, checked only at minimum width on both Windows and macOS. Uses `expect.soft` so every rule reports its own measurements. Selectors use roles, accessible names, and computed styles without depending on class names:
  - (a) Title bar button text does not wrap: single line only, text height does not exceed `line-height + 1px`.
  - (b) Collapse order: other secondary buttons must collapse to icon-only before "Open" collapses to icon-only; when "Open" becomes icon-only, `▾` remains visible.
  - (c) Icon-only buttons have a click target >= 32x32 and an `aria-label`; "Open"'s `aria-label` equals "Open" after stripping `▾`. `title` is recorded only.
  - (d) Widest draggable region >= 48px (scanned along the title bar's horizontal midline using computed `-webkit-app-region`). Windows: no control other than window buttons overlaps the window-button region (using Window Controls Overlay geometry if present, otherwise the in-app window buttons' bounds). macOS: no control enters the left 72px traffic-light region.
- Kept the original hard assertion (around line 172) untouched, updating only the comment above it to note that it is expected to fail on Windows/macOS.

### Verification (Local Linux xvfb)
- `pnpm lint` and `apps/desktop` `tsc --noEmit`: passed.
- New test passed standalone (on Linux, "Open ▾" does not wrap, and rules (a)–(d) all pass). Full e2e suite (throwaway keyring): 37 passed, 0 skipped.
- Local Linux minimum-width measurements: widest drag region 494px; window button region 762–900px with no other controls overlapping; "Open ▾" is 1 line, 24px tall, not icon-only.
- Windows and macOS CI are expected to continue failing until the Feature Implementer's fix lands and turns them green.

## 7. Addendum (Round 3, 2026-10-21): Title Bar Spacing, Caption Button Tooltips, Reader Toolbar Layout

### Request
> Title bar, all states (min, 1024, maximized) both OS: 'Open' vertically centered ...; gap Open -> document title >= 12px; Windows caption buttons have a hover tooltip ... Reader toolbar, all states both OS: children inside the toolbar; no button text wraps; page nav and zoom % visible; collapse order Region Select -> Fit Width -> ... menu; icon-only buttons >= 32x32, aria-label = original text, hover tooltip; reader pane >= 360px and chat pane >= 320px (record actual widths).

### Changes (only `apps/desktop/e2e/titlebar-narrow.spec.ts`)
- Added `layoutRules` (read-only geometry), `hoverTooltip` (checks `title` or `aria-describedby` first, then hovers to look for `role=tooltip`), and `overflowItems` (opens the `⋯` menu, lists its items, and presses `Esc` to close). Hovering and opening menus happen after screenshots are taken so they do not appear in screenshots.
- Used `expect.soft` assertions across all three states and both platforms; caption button tooltips are checked only on non-macOS platforms. Nothing skipped.
- Selected the `<main>` element containing the reader toolbar for the reader pane. The app also has an outer `<main>` spanning the entire window that was mistakenly matched on the first pass; fixed.

### Verification (Local Linux xvfb)
- `lint` and `tsc` passed. Full e2e suite (throwaway keyring): 36 passed, 1 failed (this spec, expected failure), 0 skipped.
- Local Linux minimum-width measurements:
  - "Open" top/bottom margins 6/6; gap to document title 6.1px (< 12, failed);
  - Window buttons had no hover tooltips (failed);
  - Reader toolbar range 240–481, with the zoom group and "Region Select" overflowing the toolbar; "Fit Width" and "Region Select" each 2 lines; no `⋯` menu;
  - Icon-only buttons: `‹` `›` are 28x28, `−` `+` are 17.9x28, none have hover tooltips;
  - Reader pane 256px, chat pane 400px; total available space for both is 660px, which cannot fit 360 + 320.

## 8. Addendum (Round 4, 2026-10-21): Minimum Window Width

### Request
> Don't hardcode 900 as the 'min' state. Read the window's real minimum via getMinimumSize() and resize to exactly that width (record it) ... assert actual window min width >= sidebar + reader + chat + splitter widths as measured ... try setSize(minWidth-50) and assert the window refuses to go narrower.

### Changes
- The "min" state already used `getMinimumSize()` (not hardcoded to 900). This round writes the read value, actual window size, and assertion results to `test-results/screenshots/min-width-<platform>.json`, and logs a `TITLEBAR-MINWIDTH` line.
- Added soft assertions:
  - Window width equals the width returned by `getMinimumSize()`;
  - `minWidth >= sidebar + 360 + splitter + 320 + remaining space to the right of chat pane` (all measured);
  - Reader pane >= 360, chat pane >= 320;
  - No horizontal page overflow;
  - `setSize(minWidth - 50)` is rejected.

### Verification (Local Linux xvfb)
- `lint` and `tsc` passed; standalone run of this test failed as expected.
- Measurements: `minWidth` 900, sidebar 240, splitter 4, required 924 -> failed; reader pane 256 -> failed; chat pane 400; `scrollWidth` 900 (no overflow); width remained 900 after `setSize(850)` -> passed.

## 9. Addendum (Round 5, 2026-10-21): Splitter Drag Range, Re-Clamping on Resize, Persisted Width

### Request
> minWidth = sidebar 240 + reader 360 + splitter 4 + chat 320 = 924 from shared constants ... splitter drag range clamped by the same constants, re-clamped when the window resizes ... 2. drag at 1024 / maximized ... 3. re-clamp on resize, both directions ... 4. persisted split relaunch with a stored extreme value, else record a note.

### Changes (only `apps/desktop/e2e/titlebar-narrow.spec.ts`)
- Added several helper functions:
  - `panes`: reader pane is the previous sibling of the splitter; chat pane is "AI Panel";
  - `dragSplitter`: performs an actual drag using `page.mouse`;
  - `resizeTo`: maximizes, falling back to filling the work area if maximize fails;
  - `launch`: supports relaunching the app while reusing the same `userData` directory.
- Added soft assertions, screenshots, and `splitter-<platform>.json` for items 2, 3, and 4. Did not hardcode 924.
- Persistence: finds the key in `localStorage` whose value equals the current chat pane width (observed as `point.chatWidth`), writes `5000` and `0`, waits 3 seconds for it to flush to disk, and relaunches the app. After relaunch, checks whether the value persisted; if not, falls back to reloading the page and records a note. On the first try without the 3-second wait, the value was not saved, so the wait was added.

### Verification (Local Linux xvfb, `minWidth` 900)
- `lint` and `tsc` passed. Full e2e suite: 36 passed, 1 failed (this spec, expected failure), 0 skipped.
- Dragging:
  - 1024: after dragging left, reader pane 140, chat pane 640 -> failed; after dragging right, reader pane 460, chat pane 320 -> passed.
  - Work area (1279): after dragging left, reader pane 395, chat pane 640; after dragging right, reader pane 715, chat pane 320.
- Re-clamping on resize:
  - Chat pane dragged to widest first: after shrinking to 900, reader pane 16, chat pane 640 -> failed;
  - Chat pane dragged to narrowest first: after shrinking to 900, reader pane 336, chat pane 320 -> reader pane failed.
  - Neither case had horizontal overflow.
- Persistence (value persisted across relaunch):
  - `5000`: reader pane 16, chat pane 640 -> failed;
  - `0`: reader pane 336, chat pane 320 -> reader pane failed.

## 10. Addendum (Round 6, 2026-10-21): Fix Wrapping Check and PR Record

### Request
> Wrap check: drop the 'text height <= line-height + 1px' rule; judge wrapping by line count only ... Keep the strict 'line count <= 1' assertions red for Fit Width and Region Select ... PR record round 5: correct 'role=separator inside the toolbar'.

### Reason
In Round 5 CI (run 39615679484) on Windows and macOS, single-line controls `‹`, `›`, `−`, `+`, and "Reset 100%" failed the "text height vs line height" check. All of these buttons had a line count of 1; the issue was that the system font's glyph box was taller than the computed `line-height` (16 or 15.6). This was a false positive in the test rather than a product bug.

### Changes
- `titlebar-narrow.spec.ts`: removed both "text height <= line-height + 1px" assertions (title bar rule (a) and reader toolbar). Wrapping is now judged strictly by line count—the number of distinct `top` values across the text's client rects must be <= 1. The `singleLine` field also checks line count only. Text height is still recorded in JSON but no longer asserted. Line-count assertions and splitter assertions were left unchanged.
- PR Record: corrected the Round 5 description of the splitter's location (the splitter is between the reader pane and the chat pane, not inside the reader toolbar) and added notes for this round.

### Verification (Local Linux xvfb)
- `lint` and `tsc` passed. Full e2e suite (throwaway keyring): 36 passed, 1 failed (this spec, expected failure), 0 skipped.
- Wrapping-related failures are now limited to the line counts of "Fit Width" and "Region Select" across all three states; text-height errors are gone.
