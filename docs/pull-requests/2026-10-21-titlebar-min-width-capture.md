# PR: test(e2e): capture titlebar at min width for #65 review

- **Date:** 2026-10-21 / **Branch:** `test/titlebar-min-width` → `main` / **Base commit:** `9857aa1` / **Related records:** Work Log [2026-10-21-titlebar-min-width-capture.md](../work-logs/2026-10-21-titlebar-min-width-capture.md)

## Related
Related to #65 (fix for clipped titlebar, merged as `9857aa1`). Provides Windows / macOS titlebar screenshots and measurements for UI Designer review.

## What Changed
Added only a single e2e test `apps/desktop/e2e/titlebar-narrow.spec.ts`—no product code changes, no workflow changes, no version bump, no lockfile changes.

The test opens a workspace and a PDF with a very long filename, then sets the window in sequence to:
1. Minimum size (read from `BrowserWindow.getMinimumSize()`, currently 900×600);
2. 1024×700;
3. Maximized.

For each state:
- Captures screenshots of the titlebar and the entire window: `titlebar-<state>-<platform>.png`, `window-<state>-<platform>.png`;
- Writes measurements to `titlebar-<state>-<platform>.json`: titlebar position and height, whether workspace name and filename are truncated, each button's dimensions and whether it wraps or overflows, distances from window buttons to the window and screen work-area edges, whether the Reading Tools bar overflows, `isMaximized`, and screen work area;
- Attaches screenshots and JSON to the report via `testInfo.attach`, stored under `apps/desktop/test-results/<test-case-dir>/`;
- Prints one `TITLEBAR-MEASURE {...}` line per state in the CI logs.

**Hard assertions** (already true on `main`): titlebar is visible, `top ≥ 0`, `bottom ≤ viewport height`, height is 36px, and every button in the titlebar does not wrap and stays inside both the titlebar and the window.

**Logged only, not asserted** (not yet true on `main`; no tests skipped):
- At minimum width and 1024px, the Reading Tools bar overflows (measured on Linux: `scrollWidth` 368 > `clientWidth` 241 / 365);
- "Fit Width" and "Region Select" wrap onto two lines.

These can be promoted to hard assertions once fixed.

## Addendum: Design Rule Assertions and Screenshot Directory (after merging `main` `2da2ede`)
- Screenshots and JSON are written to `apps/desktop/test-results/screenshots/`, covering minimum width, 1024px, and maximized states. After #67 merged, CI uploads this directory on every run as `e2e-screenshots-<os>`.
- UI design rules at minimum width (`expect.soft`, run on both Windows and macOS, not skipped):
  - (a) Titlebar button labels do not wrap;
  - (b) Secondary buttons collapse to icon-only first, and "Open" last; when "Open" becomes icon-only, `▾` remains visible;
  - (c) Icon-only buttons are ≥ 32×32 and have an `aria-label` ("Open" for the "Open" button);
  - (d) Draggable region is ≥ 48px and does not overlap the Windows titlebar button area or the macOS left 72px traffic-light area.
- **This PR will stay red until the product fixes are merged.** The first CI run (`8d4bc1f`) failed on both Windows and macOS with `min: "Open ▾" wraps`. The team determined this is a product bug, so the assertion stays as-is pending the Feature Implementer's fix.

## Addendum (Round 3): Titlebar Spacing, Titlebar Button Tooltips, and Reading Tools Layout
All three states (minimum width, 1024, maximized) run on both platforms using `expect.soft`, writing measurements into the `layout` field of `titlebar-<state>-<platform>.json`. Selectors rely solely on role, aria, and computed geometry: the Reading Tools bar is the toolbar "Reading Tools", the reader area is the `<main>` containing it, the chat area is the region "AI Panel", and the document title is the element displaying the filename in the titlebar.
- Titlebar:
  - "Open" is vertically centered inside the 36px titlebar, with the difference between top and bottom margins ≤ 1px;
  - Distance from the right edge of "Open" to the left edge of the document title is ≥ 12px (measured using the actual rendered text position of the title);
  - Window buttons on Windows and frameless Linux display a tooltip on hover (`title`, `aria-describedby`, or `role=tooltip`) with text Minimize / Maximize or Restore / Close respectively.
- Reading Tools bar:
  - Every child element and button fits inside the toolbar bounding box;
  - Button labels do not wrap;
  - Page navigation (`‹ n / N ›`) and zoom percentage remain visible as text at all times;
  - Collapse order: "Region Select" becomes icon-only first, then "Fit Width" collapses; collapsed items move into the rightmost `⋯` menu, with "Fit Width" as the first menu item; all overflowed buttons are accessible via the `⋯` menu;
  - Icon-only buttons are ≥ 32×32, have `aria-label` matching their original label, and show a tooltip on hover;
  - Reader area ≥ 360px and chat area ≥ 320px, with actual widths recorded. If 360 + 320 does not fit at minimum window width, that is recorded as well (`fits360plus320`).

## Addendum (Round 4): Minimum Window Width
- The `min` state no longer hardcodes 900; instead it reads the window's actual minimum size via `BrowserWindow.getMinimumSize()`, resizes the window to that exact width, and records the value in `min-width-<platform>.json`. Architecture will update `minWidth` to be computed from sidebar + reader area 360 + chat area 320 + splitter (approx. 870px).
- Assertions at minimum width (`expect.soft`):
  - Window width equals the width returned by `getMinimumSize`;
  - `minWidth` ≥ measured sidebar + 360 + splitter + 320 + remaining space to the right of the chat area;
  - Reader area ≥ 360 and chat area ≥ 320 both hold simultaneously;
  - No horizontal page overflow (`scrollWidth` ≤ viewport width), and the right edge of the chat area stays inside the window;
  - `setSize(minWidth - 50)` is rejected and the window width remains ≥ `minWidth`.
- Local Linux measurements: `minWidth` 900, sidebar 240, splitter 4, requiring 924 (so failed); reader area 256 (failed); chat area 400; no horizontal overflow; after `setSize(850)` width remained 900 (passed).

## Addendum (Round 5): Splitter Drag Range and Re-clamping After Window Shrink
Architecture decision: `minWidth` = sidebar 240 + reader area 360 + splitter 4 + chat area 320 = 924; these values come from shared constants and the sidebar does not collapse. The splitter's drag range is clamped using the same constants (reader area ≥ 360, chat area ≥ 320), and must re-clamp on window resize. Tests do not hardcode 924: `minWidth` is still read from `getMinimumSize()`, and sidebar and splitter widths use measured values.
- Dragging: in both 1024 and maximized states, drag the splitter with real mouse input. The splitter is `role=separator` "Resize chat panel" between the reader area and the chat area (not inside the Reading Tools bar). Drag left 600px and assert reader area ≥ 360; drag right 600px and assert chat area ≥ 320; require no horizontal overflow in both cases. Take screenshots at every step.
- Re-clamping after shrinking the window: maximize first (or fill the work area when the window manager does not support maximize, such as xvfb), drag the splitter to one end, then shrink to `minWidth`, and assert reader area ≥ 360, chat area ≥ 320, and no horizontal overflow. Test both directions.
- Persistence: locate the key in `localStorage` storing the current chat area width (observed to be `point.chatWidth`), write extreme values 5000 and 0, restart the app, and check the same constraints at `minWidth`. If no such key is found, log a note and skip only this sub-check. If the value does not survive restart, fall back to reloading the page and record which method was used.
- Results are written to `splitter-<platform>.json`, screenshots to `split-*-<platform>.png`, and a `TITLEBAR-SPLITTER` line is logged.

## Addendum (Round 6): Fix Wrapping Detection and Record
- Button wrapping is now determined solely by line count: the number of distinct `top` values across the text's client rects inside the button must be ≤ 1. Removed the "text height ≤ line-height + 1px" check, which falsely flagged single-line `‹`, `›`, `−`, `+`, and "Reset 100%" on Windows/macOS (system font glyph boxes are taller than computed line-height). Text height is still written to JSON for reference, but no longer asserted. The "line count ≤ 1" assertion for "Fit Width" and "Region Select" remains unchanged and continues to fail until the fix merges.
- Corrected the description of the splitter's location in Round 5 (it is not inside the Reading Tools bar). Splitter assertions were not changed.

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Performance or refactor (no behavior change)
- [x] Docs, CI, or build only (tests and records only)

## Version Number
No version bump (tests only).

## How Tested
- [x] `pnpm lint` and `pnpm typecheck` passed (locally, `9857aa1` plus this branch's changes)
- [x] `pnpm test` passed (core 205; main 752, 14 skipped, same as `main`). This was from Round 1; subsequent rounds only modified e2e tests and records and were not re-run
- [ ] All `pnpm e2e` tests pass: no, this is expected. Rounds 3–6 locally on Linux xvfb + throwaway keyring had 36 passed, 1 failed (this test itself—every failure is from the newly added design rules, which should stay red until product fixes land), 0 skipped. Rounds 1–2 had all 37 passed
- [ ] CI green on Windows and macOS: no. On `8d4bc1f`, `e2e (windows-latest)` and `e2e (macos-latest)` failed ("Open ▾" wraps at minimum width—a product bug); `check` and `package` passed. New commits after merging `main` are expected to keep failing e2e pending product fixes
- [ ] Walked through affected flows in the app: no, this PR does not change app behavior

## Checklist
- [ ] Before/after screenshots attached for UI changes: N/A, no UI changes
- [ ] Migration scripts and migration tests attached for DB schema changes: N/A
- [ ] Packaging layout, dependency, or security-related changes explained separately above: N/A, none
- [x] AI disclosure: test cases, work log, and this record were generated by the Tester bot. Verified locally on Linux xvfb; Windows and macOS results are per CI.

## CI Artifacts Note
#67 (`main` `2da2ede`) already configured CI to upload `apps/desktop/test-results/screenshots` on every run (artifact name `e2e-screenshots-<os>`), where this PR writes its screenshots. On failure, `e2e-results-<os>` also includes these files. Per-platform measurements can also be read from the `TITLEBAR-MEASURE` lines in CI logs.

## Not Done / Not Covered
- Local xvfb has no window manager, so `maximize()` has no effect; maximized state can only be verified on CI.
- Did not test high DPI, multi-monitor setups, or macOS fullscreen (only tested `maximize()`, i.e. zoom).
