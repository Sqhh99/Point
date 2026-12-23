# fix(window): Prevent title bar and reading toolbar wrapping/overflow in narrow windows; derive minimum layout width from constants

Follow-up to Issue 1 in the v0.2.2 batch. #68 (Tester's `titlebar-narrow.spec.ts`) failed on both Windows and macOS; this PR fixes those issues without bumping the version.

- **Title bar**:
  - "Open ▾" wrapped onto multiple lines: 2 lines on Windows; on macOS, 3 lines at 900px width and 2 lines at 1024px width.
  - "Open" was not vertically centered on macOS.
  - The gap between "Open" and the document title was 0.
  - Window buttons on Windows had no tooltips.
- **Reading toolbar**:
  - "Fit Width" and "Region Select" wrapped and overflowed in narrow windows;
  - Hit targets for ‹ › − + were smaller than 32×32.
- **Minimum width**: The window minimum width was 900, while sidebar 240 + reader pane 360 + splitter 4 + chat pane 320 = 924, and splitter dragging was unconstrained (observed reader pane 256 / chat pane 400 in testing).

Merged #68's branch (currently `531327f`), so CI runs the Tester's assertions; none of its assertions were modified.

## Fixes
### Layout Constants (`src/shared/layout-sizes.ts`, shared by main and renderer)
- Constants: `LIBRARY_WIDTH 240`, `READER_MIN 360`, `SPLITTER_WIDTH 4`, `CHAT_MIN 320`. Sidebar width is fixed and cannot be dragged; existing collapse functionality is preserved, with no new collapse mechanism added.
- `WINDOW_MIN_WIDTH` is computed as the sum of the four values above (= 924), and `BrowserWindow`'s `minWidth` uses it directly with no hardcoded numbers in code.
- Desktop grid column widths read the same set of constants (via CSS variables). The chat column is `clamp(320px, user width, 100% − sidebar − splitter − 360px)`, so the chat pane yields space first as the window narrows.
- **Splitter**: Uses a single clamping function `clampChatWidth(v, { width, libraryOpen })`, producing `chat pane = clamp(v, 320, window width − sidebar − splitter − 360)`, with no fixed 640 upper cap.
  - Dragging, window resizing, sidebar toggling, and reading `point.chatWidth` at startup all use it to compute the displayed width.
- **Width preference**:
  - `point.chatWidth` stores the user's dragged preference and is only written when dragging ends.
  - Startup and resizing only clamp the displayed width without writing back. Shrinking and then widening the window restores the original width.
  - A stored value of 5000 displays as "reader pane 360 + remainder for chat pane"; 0 displays as 320.

### Title Bar
- All buttons use `white-space: nowrap`, and icons use `flex-shrink: 0`. "Open" and window control buttons do not shrink; the workspace name yields space with ellipsis (keeping at least 2em).
- "Open ▾":
  - Normally displays the folder icon plus "Open ▾", with "Open ▾" as a single text node so `▾` does not drop onto another line due to font fallback;
  - When the left slot is too narrow (container query), displays only the icon and `▾`, with a hit target ≥ 32×32;
  - Both `title` and `aria-label` are "Open";
  - `align-self: center`, vertically centered within the 36px-tall title bar (including on macOS).
- The left slot keeps 12px of right spacing, ensuring at least 12px between "Open ▾" and the document title.
- The center title slot is at least 48px wide to serve as a drag region. The right slot is at least as wide as the window buttons so the title never squeezes them. macOS reserves 78px on the left for the traffic lights.
- Window button tooltips: "Minimize", "Maximize / Restore", "Close".
- Changed `.shell` columns to `minmax(0, 1fr)` so the title bar width is no longer expanded by the minimum content size of the three panes below.

### Reading Toolbar
- Page navigation (‹ 1/2 ›) and zoom percentage are always shown and never collapse.
- When space runs out, items collapse in order:
  1. "Region Select" shows icon only;
  2. "Fit Width" shows icon only;
  3. "Fit Width" moves into the rightmost "⋯" menu;
  4. "Region Select" also moves into the "⋯" menu.

  Implementation: `ResizeObserver` plus a layout effect checks overflow step by step before paint, preventing flicker. The "⋯" menu reuses the styling of the title bar's "Open" menu, with "Fit Width" listed first.
- Collapsed buttons stay ≥ 32×32, with `title` keeping the original tooltip and `aria-label` keeping the original label. When "Region Select" is unavailable, its tooltip remains "Current model does not support images".
- Hit targets for ‹ › − + increased to 32×32 without changing icon font size. Tooltips are "Previous page", "Next page", "Zoom out", and "Zoom in".
- Toolbar spacing tightened (8px padding, 4px group gap, 44px minimum page indicator width). At minimum width (924), it is at stage 2: "Fit Width" and "Region Select" show icons only and remain on the toolbar rather than moving into the menu.
  - The "⋯" menu is only needed when content is wider (very long sheet names, larger system fonts). E2E tests squeeze the toolbar to 300px to cover this case.
- The document name yields space with ellipsis and is completely hidden from stage 2 onward, as the full filename is already in the title bar.

## Screenshots (commit `5f4271e`, Linux xvfb)
CI screenshots for Windows / macOS are in artifacts `e2e-screenshots-windows-latest` and `e2e-screenshots-macos-latest`:
- Generated by this PR: `tbfix-{min,narrowest,maximized}-<os>(-dark).png`, `toolbar-menu-min-<os>.png`;
- Generated by #68: `titlebar-*`, `window-*`, `min-width-*.json`.

Full window at minimum width 924px (reader pane 360 / chat pane 320):

![](https://raw.githubusercontent.com/Sqhh99/Point/5f4271e693be2c786f7e810d0fa07b2afd179cdc/docs/assets/pr/2026-10-21-window-min.png)

"⋯" menu at minimum width:

![](https://raw.githubusercontent.com/Sqhh99/Point/5f4271e693be2c786f7e810d0fa07b2afd179cdc/docs/assets/pr/2026-10-21-toolbar-menu-min.png)

Title bar at minimum width (light / dark):

![](https://raw.githubusercontent.com/Sqhh99/Point/5f4271e693be2c786f7e810d0fa07b2afd179cdc/docs/assets/pr/2026-10-21-titlebar-narrow-min.png)
![](https://raw.githubusercontent.com/Sqhh99/Point/5f4271e693be2c786f7e810d0fa07b2afd179cdc/docs/assets/pr/2026-10-21-titlebar-narrow-min-dark.png)

Narrower than the app minimum width (440px, to trigger collapsing "Open"):

![](https://raw.githubusercontent.com/Sqhh99/Point/5f4271e693be2c786f7e810d0fa07b2afd179cdc/docs/assets/pr/2026-10-21-titlebar-narrow-narrowest.png)
![](https://raw.githubusercontent.com/Sqhh99/Point/5f4271e693be2c786f7e810d0fa07b2afd179cdc/docs/assets/pr/2026-10-21-titlebar-narrow-narrowest-dark.png)

Maximized:

![](https://raw.githubusercontent.com/Sqhh99/Point/5f4271e693be2c786f7e810d0fa07b2afd179cdc/docs/assets/pr/2026-10-21-titlebar-narrow-maximized.png)
![](https://raw.githubusercontent.com/Sqhh99/Point/5f4271e693be2c786f7e810d0fa07b2afd179cdc/docs/assets/pr/2026-10-21-titlebar-narrow-maximized-dark.png)

## Test Plan
- [x] Added unit tests `test/main/layout-sizes.test.ts`:
  - `minWidth` equals the sum of the four constants, with no hardcoded numbers in main;
  - CSS reads the same set of constants;
  - Splitter clamping: dragged to both extremes, window shrunk to minimum, sidebar collapsed;
  - Toolbar collapse order.
- [x] E2E `titlebar.spec.ts` ("title bar at narrow widths"), checking at minimum width, 440px, and maximized sizes:
  - "Open ▾" occupies a single line, is ≥ 12px from the document title, and is ≥ 32×32 when collapsed;
  - Drag region ≥ 48px;
  - Window button tooltips match `aria-label`;
  - Toolbar does not overflow or wrap, icon buttons are ≥ 32×32 with tooltips, and page navigation and zoom remain visible;
  - At minimum width, reader pane ≥ 360 and chat pane ≥ 320;
  - When toolbar is squeezed to 300px, enters the "⋯" menu stage without overflow, with "Fit Width" as the first menu item;
  - When maximized, toolbar displays in full (on screens ≥ 1280 wide; on CI's 1024-wide screen, only requires not collapsing more than at minimum width);
  - "Open" menu floats above the reading toolbar (hit-testing the center of a menu item resolves inside the menu).
- [x] Added E2E "splitter":
  - After maximizing, drags the splitter with real mouse events to set the chat pane to 600 (on CI's 1024-wide screen where 600 does not fit, uses the maximum width that fits, e.g. 399, keeping the same flow and assertions);
  - Shrinks to minimum width: reader pane ≥ 360, chat pane ≥ 320, no horizontal overflow, stored value remains 600;
  - Attempts to shrink smaller via `setSize(min − 50)`: window size does not change;
  - Maximizes again: chat pane returns to 600, stored value remains 600.
- [x] Additional unit tests: clamping results for stored values 5000 / 0 / non-numeric; preference separated from displayed width (shrinking then widening returns to 600).
- [x] Merged #68 `531327f`; passes locally (Linux) without modifying its assertions.
- [x] Fixed "Open" menu being covered by the reading toolbar: `.titlebar-left` is a container-query container and creates a stacking context, so the menu's `z-index` only applied inside the title bar; added `position: relative; z-index: 25` to `.titlebar` (below region-select overlay 30 and lightbox 40).
- [x] All 40 E2E tests pass (local xvfb + keyring, run on both 1024×768 and 2400×1600 screens); `test:main` 770 passed (14 skipped); `typecheck` / `lint` pass.
- [x] Local `pnpm install --frozen-lockfile` passes (pnpm 10.34.6).
- [ ] All six CI checks green (must include #68's latest assertions).
