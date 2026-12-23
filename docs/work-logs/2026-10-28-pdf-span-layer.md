# 2026-10-28 Replace PDF Text Layer with TJ Run Spans (v0.2.3 Step 2, Option A)

## Request
- Replace pdf.js `TextLayer` with custom absolutely positioned spans drawn from `buildPageTextGeom` runs (Architecture Option A).
- Restore the hard assertion `within1px >= 0.90` (at 100/125/150/200%) in e2e `pdf-embedded-fonts` and remove the known-issue annotation.

## Plan
- Branch `feat/pdf-span-layer-v023`, starting from `main` `643b815`.
- Keep geom inside `apps/desktop`. Preserve the semantics of `PageRect` / `MarkAnchor` / marks / `SelectionOverlay`. Use `getTextContent` only for styles and `lang`.
- Do not apply `scaleX` to an entire line; set box top to `y - ascent` and retain `closeLineGaps`.

## Modified Files
- `apps/desktop/src/renderer/viewers/PdfView.tsx`: added `renderTextLayer` (`.pdf-line` line span + one leaf span per run, aligning the baseline with Chromium's line-box formula, scaling each run individually with `scaleX`, and filling gaps with `word-spacing` on spaces); updated marks and `closeLineGaps` accordingly.
- `apps/desktop/src/renderer/viewers/pdf-tj-geom.ts`: multiplied `walkRuns` by the `Tm·CTM` scale; added `TjLineRun` / `runsToLines`.
- `apps/desktop/test/main/pdf-tj-geom.test.ts`: added 2 unit tests.
- `apps/desktop/e2e/pdf-embedded-fonts.spec.ts`, `pdf-text-layer.spec.ts`, `region-selection.spec.ts`.
- `docs/assets/pr/2026-10-28-pdf-span-selection-{light,dark}.png`.

## Process
1. The first span version used raw TJ runs, which kerning fragmented into 683 pieces and produced the largest punctuation drift. After merging words in `runsToLines`, this dropped to 178 words, matching `pdftotext`.
2. When falling back to `sans-serif`, `within1px` was only 0.65 / 0.88 / 0.13 / 0.67 (the baseline formula depends on font metrics). Switching to prefer the embedded `FontFace` already registered by pdf.js brought all four zoom levels above 0.93.
3. Justified lines had gaps in the selection highlight between words; added `word-spacing` to trailing spaces to fill them.

## Post-Review Follow-up Changes (PR #78)
1. Replacing `TextLayer` dropped `.endOfContent` and `.selecting`, which `style.css` still referenced.
   - Restored them in `PdfView.tsx` following pdf.js 4.10: add `.selecting` on `pointerdown`; remove on `pointerup`, `blur`, and `keyup`; move `.endOfContent` after the active end of the selection on `selectionchange`.
   - Set `z-index: auto; pointer-events: none` on `.pdf-line` so `.endOfContent` and word spans share the layer's stacking context.
   - Added a new e2e test dragging into the whitespace to the right of a short paragraph-ending line and below the body text. With the guard disabled, the selection jumps to `"...improved accuracy."`.
2. Updated `pdf-text-layer.spec.ts` to measure ink edges per word (`.pdf-line > span`). Maximum deviation is 1.74px (at 125%).
3. Explicitly set `transform-origin: 0 0` on leaf spans.
4. Added a `Number.isFinite` guard on `sx` and clamped negative `word-spacing` to 0.
5. Added a note to the PR Record: multiplying `walkRuns` by `Tm·CTM` fixes #77; data shape is unchanged, while numeric values change.
6. Captured 200% cross-paragraph screenshots (light + dark), crossing the worst-case word `"confidence"` (dx -11px).
7. Documented the selection gap on superscripts `5th` / `2nd` as a known issue.

## CI Fixes (After First CI Run)
1. The selection tint assertion `> 500` failed on macOS (478) and Windows (479). This was due to midline sample counts varying with platform antialiasing, not a rendering bug (full-area tint ratio estimated from the Windows screenshot was 0.478 vs. 0.493 on Linux). Changed to an area-proportional metric: `(tinted pixels on clean paper inside interior line boxes) / (line box area) >= 0.35`; observed values (125% / 200%): Linux 0.479 / 0.625, macOS 0.467 / 0.601, Windows 0.46 / 0.613. When `::selection` is set to transparent, the ratio is 0 and the test fails.
2. Smoke test "Mark" detached on Windows: the test selected spans from the old layer before a zoom rebuild; once rebuilt, the selection collapsed and the toolbar closed. This was not a re-render caused by selection tracking. Updated `PdfView.tsx` cleanup to remove `--scale-factor` to mark stale layers, and updated the test to wait until `--scale-factor` equals `data-scale` before selecting.
3. Second CI run: the macOS e2e test dragging to the bottom of the page failed. The macOS window is ~680px tall, so at 100% the page is scrollable; Playwright synthetic drags do not extend selections in that case (even with the guard off, whereas real X input works), and the bottom-of-page target was outside the viewport. Updated the test to use 125%, scroll first, target in-viewport whitespace below the body text, and assert that the selection starts with `"techniques"`. Passes on both short and normal windows, and fails when the guard is disabled.
4. Review feedback: the confirmation flash drew per-word boxes, causing darker overlaps. The first version of `mergeLineRects` (treating vertical overlap >= half the shorter box as the same line) was replaced in a subsequent review; see next section.

## Review Rounds 2 & 3: One Rect per Line, Seamless Confirmation Flash
1. Merge rule (`mergeLineRects`, shared before storage, after loading, and before confirmation flash): first drop any rect contained within another rect (1px tolerance, as legacy marks stacked span element boxes and text boxes); then merge rects whose `top` differs by <= 1px, `height` differs by <= 1px, and horizontal gap is < 1 font size (approximated by the shorter rect's height). Superscripts and differing font sizes stay separate; two-column gaps wider than 1 font size are not merged. Rects are not clipped.
2. Cap: `capLineRects(mergeLineRects(...), 64)` merges first; if more than 64 lines remain, line 64 onward is folded into the last rect so no lines are dropped. Verified by unit test with an 80-line selection.
3. Legacy marks: no migration; merged on read so each line gets one persistent box. `Reader.tsx` switched to `textBoxes(range)` to obtain text boxes per text node.
4. Double-tinted seams: each box was individually semi-transparent, so adjacent line boxes overlapping by 1.4px (100%) / 2.8px (200%) were painted twice. Fixed purely in the rendering layer: boxes use opaque `--accent` while the container applies uniform opacity (confirmation flash 0.25, persistent highlight 0.12, underline on a separate layer).
5. Tint assertion: `tinted pixels / geometric area of selected words` (`PageTextGeom.words`), measured at Linux 0.638 / 0.773, Windows 0.619 / 0.760, macOS 0.626 / 0.748 (125% / 200%, CI run 40757035570). Threshold `0.51 = min 0.619 - 0.10`, rounded down. Counter-check CI run 40757997339: with tint disabled, macOS measured 0.008 and Windows 0.007, failing as expected.
6. Drag-selection guard: placed `.endOfContent` at the top level of the layer immediately after the active end's `.pdf-line` (and `<br>`), covering only down to the bottom of the last line of text (`textBottom`). When it covered the entire layer, dragging below the body text caused Chromium to map to an earlier span and collapse the selection. The e2e test moves along the text to the target word before entering whitespace, asserting the selection ends with the target word: inter-line whitespace stops at 32 words ending with `"survey."`, and below-body whitespace stops at 160 words ending with `"each sounding."`. With the guard disabled, the inter-line whitespace case jumps to `"...echo sounder calibration."` and fails.
7. `smoke:672` root cause: after "Reset 100%", scroll re-anchored to the middle of page 2, leaving the first line `"Viewer page two"` above the visible reader area and clamping the selection bar to the top of the window (39 of 40 runs had `y in [0, 36]`); when Playwright scrolled the button into view, the reader scrolled, `onScroll` closed the selection bar, and the button unmounted. Updated the test to scroll the line to the middle first, wait 300ms for scroll to settle before selecting, and assert the selection bar is inside the reader pane. Passed 680/680 across 40 local repeats (before the fix: 1 failure in 340 across 20 repeats).
8. E2E: 1 / 3 / 12 lines -> stored line bands `[1, 3, 12]`, rects `[1, 3, 13]` (the extra 1 is the superscript `"th"` protruding from the line box), unchanged after restart. Confirmation flash at 100% / 200% x light / dark: both intra-line and inter-line color differences are 0 (light `202,218,249`, dark `213,226,250`). Seam check waits for line boxes to settle before screenshotting and verifies after screenshotting that line boxes did not move (clicking a mark triggers a jump scroll, which previously caused a reading of 42 in 100% dark mode).
9. Third CI run: macOS 200% light-mode seam check failed (intra-line diff 191). On the baseline row, glyph-colored pixels outnumbered paper pixels, so taking the mode across the full row picked up the text color. Updated the test to take a second screenshot of the same region after the flash ends and sample the background only on pure-white paper pixels (scroll position must stay unchanged between the two screenshots). Local 5 repeats per combination: 15/15 passed with worst diff 0; negative test (each box individually at 25% opacity) gave inter-line diff 39 and failed.
10. Windows CI smoke x10 (temporary branch, run 40765435854): 170/170.
11. Screenshots: `docs/assets/pr/2026-10-28-pdf-span-text-confirm-lines-{100,200}-{light,dark}-x4.png`, plus updated `2026-10-28-pdf-span-text-confirm-{light,dark}.png`.

## Verification
- `within1px`: old 0.494 / 0.455 / 0.298 / 0.264 -> new **0.955 / 0.938 / 0.938 / 0.938** (178/178).
- `lint` and `typecheck` passed. Unit tests: core 211 passed; main 795 passed, 14 skipped.
- E2E (final code): 49/49 passed (`POINT_E2E_KEYRING=1`, with a local `safeStorage` stub, uncommitted). The earlier "40 passed, 6 skipped, 1 failed" was caused by the lack of a local keyring.
- Screenshots: `docs/assets/pr/2026-10-28-pdf-span-selection-{light,dark}.png`, and `docs/assets/pr/2026-10-28-pdf-span-selection-200-cross-{light,dark}.png`.

## Open Items
- Small selection gap at superscripts `5th` / `2nd` (superscript run height does not fill the entire line).
- Rotated and vertical text are still laid out horizontally.
- At 200%, `maxDx` is 11px (p95 is 3px).

## 2026-10-29
- `d930a89`: The root cause of the "Mark" click flake was clicking during the selection bar's pop-in animation; when Playwright retried, it scrolled the reader area and `onScroll` dismissed the selection bar. Added `clickOnBar` in `e2e/bar.ts` to wait for the animation to finish before clicking. Corrected the earlier "scroll re-anchoring" explanation—that was only one of the triggers.
- `bc13a35` / `0be1ea0`: Releasing a drag to the right of the last line on a page caused the selection endpoint to escape the body (into `.col-resizer` / AI Panel); clamped it back on `pointerup`. Also fixed an issue where the guard jumped to the start line in `selectionchange` when neither endpoint had moved.
- This round: with multiple pages, line lookup only searched the last selected page, failing to clamp releases on page 1; with two columns, DOM order picked lines from the left column. Changed to locate the line by pointer `(x, y)` across all selected pages and added direction handling (mirroring on upward drags so the selection does not invert). Added two-page and two-column fixtures and e2e tests, with all three counter-checks verified. See the PR Record section "Clamping Selection Endpoint When Dragging Out of Body" for the rules.

## 2026-11-05
- Resumed development. The local Node version had been switched to 24; `better-sqlite3` has no prebuilt binary for Node 24 and `make` was missing, so install failed. Switched to Node 20 (matching `.nvmrc`), removed `node_modules`, and reinstalled with `--frozen-lockfile`.
- Fixed four blockers: B1, B2, triple-click, and clicking whitespace; see PR Record for details.
