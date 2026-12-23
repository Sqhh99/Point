# feat(pdf): Replace v0.2.3 text layer with TJ-run absolutely positioned spans (Option A), restoring e2e within1px ≥ 0.90

Step 2 of v0.2.3. No version bump, no tag.

## Links
- Architecture plan: **Option A**, rendering custom absolutely positioned spans from `buildPageTextGeom` runs to replace pdf.js `TextLayer`.
- Prerequisite PR: #77 (`docs/pull-requests/2026-10-21-pdf-tj-geom.md`, landing geom only).
- Work Log: `docs/work-logs/2026-10-28-pdf-span-layer.md`.

## Changes
- `PdfView.tsx`: Removed `new TextLayer().render()`. Replaced with `buildPageTextGeom(page)` → `runsToLines` → `renderTextLayer`.
  - One `span.pdf-line` per line, one leaf span per run within the line.
  - Box top = `y − ascent`.
  - Each run applies `scaleX(advance / measuredWidth)` individually rather than scaling the entire line.
  - Line height is computed using Chromium's line-box baseline formula to align the layer font's baseline with the PDF baseline. Font metrics use a hidden canvas's `fontBoundingBoxAscent/Descent`, cached per font family.
  - Font family prefers embedded `FontFace`s already registered by pdf.js (`loadedName`), falling back to `textContent` styles' `fontFamily` when unavailable.
  - On justified lines, inter-word spaces use `word-spacing` to fill up to the left edge of the next word, leaving no gaps in the selection.
- Selection guard (added after review, matching pdf.js 4.10 TextLayer's approach):
  - Appends an `.endOfContent` div at the end of each `.pdf-text`.
  - Adds `.selecting` on `pointerdown` in the layer; removes it on `document` `pointerup`, window `blur`, and `keyup`. On `selectionchange`, adds `.selecting` to layers involved in the selection.
  - On `selectionchange`, moves `.endOfContent` immediately after the `.pdf-line` (and its `<br>`) containing the active end of the selection, at the top level of the layer (not inside `.pdf-line`).
  - While `.selecting`, it covers from the top of the layer down to the bottom of the last line of text (`textBottom`), not the blank paper below the last line. Below the last line, Chromium hits the layer itself and stops the selection at the layer's last text segment, which is the desired endpoint; previously, covering the entire layer caused Chromium to map points there to an arbitrary earlier span and collapse the selection.
  - When the pointer lands on the layer itself, the selection endpoint is a child-node index: take the node before that index, skipping `.endOfContent` itself.
  - `style.css`: `.pdf-line` creates no stacking context and ignores pointer events (`z-index: auto; pointer-events: none`). Word spans use `z-index: 1; pointer-events: auto`, and `.endOfContent` uses `pointer-events: auto`. This places word spans and `.endOfContent` in the same stacking context, matching pdf.js.
  - Result: dragging into inter-line whitespace stops the selection on that line instead of jumping to later paragraphs; dragging below the body text stops the selection at the last word on the page.
- Robustness:
  - When `advance` is missing or measured width is 0, `sx = 1`, preventing `NaN` / `Infinity`.
  - Negative `word-spacing` is clamped to 0.
  - Leaf spans explicitly set `transform-origin: 0 0` (also `0% 0%` in `style.css`) so `scaleX` scales from the left edge.
- `getTextContent` is used only for `styles` (fallback fonts) and `lang`.
- Retained `closeLineGaps`, updating its selector to `.pdf-line > span`.
- Marks still match per line and toggle `.marked` on that line's leaf spans. Semantics of `PageRect` / `MarkAnchor` / marks / `SelectionOverlay` are unchanged.
- `pdf-tj-geom.ts`:
  - `walkRuns` now multiplies font size, ascent, and advance by the Tm·CTM scale (previously `1 Tf` + `12 0 0 12 Tm` yielded 1pt).
  - Added `runsToLines`: groups runs into lines by baseline, merges same-font fragments split by TJ kerning into a single word run, and marks trailing word spaces.
  - Geom remains in `apps/desktop` and has not moved into `packages/core`.

`walkRuns` now multiplies by the Tm·CTM scale (fixing a geometry bug from #77); the data shape is unchanged, while numeric values for `fontSize` / `ascent` / `advance` change.

- E2E:
  - `pdf-embedded-fonts.spec.ts`: Removed the known-issue annotation and restored the hard assertion `within1px >= 0.90` (100/125/150/200%). The denominator remains all words on page 1, still requiring `measured === total` and `total >= 30`, with `PDF-EMBEDDED-DRIFT` logging preserved.
  - Added two test cases to `pdf-embedded-fonts.spec.ts`:
    - Selection guard: at 125%, scrolls "techniques" to the top of the viewport and drags from it. Each drag first moves along the text to the last word of the target line (so the selection genuinely reaches there), then leaves the text into whitespace: whitespace to the right of a short paragraph-ending line (target word "survey."), and blank paper below the body text (target word, the page's last word "sounding.").
    - Assertions: selection starts with "techniques" and ends with the target word (`/in the survey\.$/`, `/…each sounding\.$/`); selection bottom does not exceed the target line by more than 2px; during drag, the layer has `.selecting` and `.endOfContent` immediately follows the `.pdf-line` (and its `<br>`) ending with the target word; after `pointerup`, `.selecting` is removed and `.endOfContent` returns to the end of the layer.
    - Locally: inter-line whitespace selected 32 words with bottom 275 ≤ 276; below body selected 160 words ending with "each sounding.", bottom 530 ≤ 532.
    - Re-ran with the guard disabled (skipping `trackSelection`): the inter-line whitespace drag jumped to "…echo sounder calibration." (120 words, bottom 452 > 276) and failed.
    - 200% cross-paragraph selection screenshots.
  - `pdf-text-layer.spec.ts`:
    - Switched to per-word measurement across `.pdf-line > span`. Each word uses a `Range` to obtain its non-whitespace text rect and compares left/right edges against ink words segmented on the canvas using a 0.2em gap, preventing line-level boxes from hiding per-word drift.
    - Line text assertions still use `.pdf-line`.
    - Local max error: at 100%, left 1.30px / right 1.11px; at 125%, left 1.38px / right 1.74px, against a tolerance of `3px × scale`.
  - `region-selection.spec.ts`: Updated selector to `.pdf-line > span` to match the nested structure.
- Unit tests: Added two test cases to `test/main/pdf-tj-geom.test.ts` covering Tm scaling and `runsToLines` line grouping / word merging.

## UI Contract
- Glyphs are painted by the canvas; the text layer handles hit testing and selection only.
- `.pdf-text` opacity remains 0.25, and `::selection` still uses `--accent`. No ghosting and no hardcoded colors.

| Light (125%) | Dark (125%) |
|---|---|
| ![light](https://raw.githubusercontent.com/Sqhh99/Point/1a6ffdf1089dabcb9e7ea9307670876751481f2f/docs/assets/pr/2026-10-28-pdf-span-selection-light.png) | ![dark](https://raw.githubusercontent.com/Sqhh99/Point/1a6ffdf1089dabcb9e7ea9307670876751481f2f/docs/assets/pr/2026-10-28-pdf-span-selection-dark.png) |

200% selection spanning two paragraphs, from paragraph 1 line 2 (containing superscript `5th`) to paragraph 2 line 2:
- Passes through "confidence", the word with the largest drift at 200% (`dx −11px`, from `worst` in the drift JSON).
- The line containing superscript `2nd` is also visible in the screenshot.
- Paper remains white in both themes; the selection toolbar is dark in the dark-theme screenshot.

| Light (200% cross-paragraph) | Dark (200% cross-paragraph) |
|---|---|
| ![light 200](https://raw.githubusercontent.com/Sqhh99/Point/3897d473081367f499f0c5d3f5efa585f3c6397d/docs/assets/pr/2026-10-28-pdf-span-selection-200-cross-light.png) | ![dark 200](https://raw.githubusercontent.com/Sqhh99/Point/3897d473081367f499f0c5d3f5efa585f3c6397d/docs/assets/pr/2026-10-28-pdf-span-selection-200-cross-dark.png) |

## Four Zoom Levels (hydro-serif embedded font, e2e `PDF-EMBEDDED-DRIFT`)

| Zoom | Measured / Words | Old TextLayer within1px | New within1px | p95Dx | maxDx |
|---|---|---|---|---|---|
| 100% | 178 / 178 | 0.494 | **0.955** | 1 | 3 |
| 125% | 178 / 178 | 0.455 | **0.938** | 2 | 3 |
| 150% | 178 / 178 | 0.298 | **0.938** | 2 | 4 |
| 200% | 178 / 178 | 0.264 | **0.938** | 3 | 11 |

## Change Type
- [x] Feature / behavior improvement
- [ ] Bug fix
- [ ] Refactor
- [x] Tests
- [x] Documentation

## CI Fixes (After First CI Run)
- Selection tint assertion in `pdf-embedded-fonts.spec.ts`:
  - The original assertion checked that tinted pixels along the midline sample were `> 500`. macOS got 478, Windows got 479, and Linux got 541.
  - Cause: sample-size variance, not a rendering bug. The midline row spans only ~14% of line height, so the count of "clean paper" pixels depends on per-platform glyph antialiasing. Estimated on the Windows CI screenshot under identical geometry, the full-area tint ratio is 0.478 vs. Linux's 0.493 — only ~3% lower.
  - New assertion scales proportionally with selected text: device pixels inside the selected line boxes (including first and last lines) that are "clean paper and tinted", divided by the geometric area of the selected words. Word areas come from `PageTextGeom.words` (`PageRect`, 100%) computed in Node by the same pdf.js, multiplied by `k²·dpr²` (`k = zoom / 100`). This ratio is independent of platform antialiasing and window size, and equals 0 when untinted.
  - Measured (`tinted / wordArea`; 91 words at 125%, 47 words at 200%; CI run 40757035570):

    | Platform | 125% | 200% |
    |---|---|---|
    | Linux (xvfb) | 0.638 | 0.773 |
    | Windows CI | 0.619 | 0.760 |
    | macOS CI | 0.626 | 0.748 |

  - Threshold `TINT_MIN = 0.51`: minimum across the three platforms 0.619 − margin 0.10 = 0.519, rounded down to 0.51. The same comment is in the code.
  - Negative control (CI run 40757997339, with `::selection` tint disabled): macOS (job 123061980493) got 0.008 and Windows (job 123061980914) got 0.007, both `< 0.51`, failing the test. The old `> 500` check would actually have passed in this case (it only counted clean paper without checking whether it was tinted).
  - Midline color, `darker`, and inter-line gap checks remain unchanged; `within1px >= 0.90` remains unchanged.
- `smoke.spec.ts:672` failed with "element was detached" when clicking "Mark" on Windows:
  - Not caused by selection tracking re-rendering the toolbar: `trackSelection` neither collapses the selection nor remounts the toolbar.
  - Cause was a test race: ~45ms after clicking "Reset 100%", `selectIn` selected stale spans from page 2's previous zoom level. Once rebuild completed, `replaceChildren` replaced them, collapsing the selection, closing the toolbar, and unmounting the button. The same pattern existed on `main`, and this PR widened the race window by adding an operator-list `await`. Putting the click and selection in the same `evaluate` reproduced it deterministically locally.
  - Fix: In `PdfView.tsx`, remove `--scale-factor` in the page effect cleanup to mark the old layer stale (it serves only as a readiness marker). The test waits for page 2 `.pdf-text`'s `--scale-factor` to equal `data-scale` before selecting. Local smoke passed 16/16.
  - That step alone was insufficient: Windows CI `--repeat-each=10` still went 9/10, and 20 local repeats still had 1 failure (1 out of 340 cases). See "Root Cause of smoke:672" below for the real cause.
- Second CI run: macOS e2e `pdf-embedded-fonts.spec.ts:360` (drag to page bottom) failed with `.selecting` being `false`. It had never run on macOS before (previously skipped serially after 147 failed).
  - Not a product bug. The macOS runner window is only ~680px tall, shorter than a 100% page, making `main.center` vertically scrollable.
  - Cause 1: Under these conditions, synthetic mouse drags via Playwright (CDP) at 100% do not extend the selection in Chromium; the caret follows the pointer and the selection stays empty. Disabling the selection guard produced the same result, while real X input via `xdotool` selected normally. Thus the "inter-line whitespace" step on macOS also had an empty selection, just uncaught by assertions.
  - Cause 2: The page-bottom target `y≈1184` was outside the viewport. Real input dragged there went outside the window and triggered auto-scroll, selecting the entire UI.
  - Fix (test-only):
    - Run the test at 125%, matching the drag zoom level in 147, where dragging works across all platforms.
    - Scroll "techniques" to the top of the viewport first; change "page bottom" to "below body", using `min(pageBottom − 30, viewportBottom − 20)` and asserting it is at least 20px below the last line.
    - Add an assertion that the selection must start with "techniques", so an empty selection can no longer pass silently.
  - Local verification: passes in both normal windows and a short 1800×680 window, with both targets selecting from "techniques". Removing `.endOfContent` tracking (disabling the guard) fails in both windows, with the selection jumping to the whole paragraph "…in the survey.".
- Review (after `45932c4`): clicking a text mark flashed one box per word (e.g., 12 boxes), with darker shading where adjacent word boxes overlapped.
  - Cause: the span layer uses one leaf span per word, so `Range.getClientRects()` returned per-word rects, and marks saved per-word rects. The `PageRect` contract is "one per line". The initial `mergeLineRects` (merging when vertical overlap ≥ half the shorter box) was replaced during review; see the next section for the updated rules.

## One Rect per Line & Seamless Confirmation Flash (Review Rounds 2 & 3)

### Merge Rules (`mergeLineRects` in `pdf-tj-geom.ts`)
Used uniformly before saving new marks (`Reader.pdfAnchor`), before drawing stored marks, and before drawing `SelectionOverlay`:
1. Drop any rect contained within another rect (1px tolerance). Legacy marks stored `Range.getClientRects()`, which produced both element boxes and text boxes for fully selected spans, stacking into darker bands.
2. Merge two rects into their union when **their `top` values differ by ≤ 1px, their `height` values differ by ≤ 1px, and their horizontal gap is < 1 font size**. Since `PageRect` does not carry font size, the shorter rect's height is used instead (text-box height = ascent + descent ≈ 1.1–1.2em, so the threshold is slightly over 1em).
   - Superscripts and differently sized runs are not merged; those lying inside the line box are removed in step 1, while those protruding past the line box are preserved.
   - Inter-column gaps exceed 1 font size and are not merged.
3. Rects keep their true geometry without clipping. Adjacent line boxes overlap by a few pixels (line spacing < box height), and the rendering layer prevents double tinting in the overlap (see below).

`Reader.tsx` now collects selection rects using `textBoxes(range)`: measuring text boxes per text node rather than element boxes of fully selected spans (which differ in `top` and `height`).

### Cap of 64: Merge First, Then Fold Line 64 Onward into the Last Rect
`capLineRects(mergeLineRects(...), 64)`: beyond 64 lines, line 64 and all subsequent lines are unioned into the final rect so no lines are dropped and the mark still covers through the last line of the selection.

### Legacy Marks: Merge on Read
Stored per-word rects are neither migrated nor rewritten; `PdfView.tsx` calls `mergeLineRects(rects)` before rendering, producing one persistent highlight box per line.

### Seam Fixed in the Rendering Layer
- Cause of the two-tone seam (a darker strip between lines): each rect had its own semi-transparent background, and adjacent line rects overlapped by 1.4px (100%) / 2.8px (200%), double-tinting the overlap.
- Rendering-layer-only fix:
  - All `SelectionOverlay` rects share a single container. Confirmation boxes use opaque `--accent`, while the container applies a uniform 0.25 opacity (including animations; straight 0.25 under `prefers-reduced-motion`).
  - Same for persistent highlights: `.mark-rect` uses opaque `--accent` inside a `.mark-rects` container with 0.12 opacity; 2px `--accent` underlines per line sit in a separate `.mark-lines` layer above.
  - No hardcoded colors; rects themselves are not clipped.

### Unit Tests (`test/main/pdf-tj-geom.test.ts`)
- Words on the same line with gap < 1 font size merge into one box per line.
- Superscripts remain separate unless contained within the line box.
- Two columns separated by more than 1 font size do not merge.
- Two boxes whose `top` differs by 3px stay separate instead of merging into a taller union.
- Text boxes nested inside span element boxes in legacy marks are dropped.
- `capLineRects`: unchanged when within the cap; for an **80-line** selection, lines 64–80 fold into the last rect instead of being dropped.

### E2E (`region-selection.spec.ts`)
- Selecting 1 / 3 / 12 lines: stored line bands === `[1, 3, 12]`, stored rect counts === `[1, 3, 13]`. The extra rect in the 12-line mark is the superscript "th" at the end of line 6, which protrudes beyond the line box and is preserved per the rules. The page renders 13 persistent highlight boxes (one per line across 12 lines + the superscript).
- After restarting the app: line bands remain `[1, 3, 12]`, rect counts are unchanged, and one persistent box renders per line.
- Seam check on the 12-line confirmation flash at 100% / 200% × light / dark: for the first three touching line boxes, takes the modal background color per pixel row; color differences within lines and across line boundaries are all ≤ 3 per channel.
  - Background is sampled only on "clean paper" pixels: takes a second screenshot of the same region after the flash disappears and uses only pixels that are pure white `(255,255,255)` there. On macOS at 200%, the baseline row had more ink than paper, so taking the mode across the whole row picked up glyph color (diff 191), which was not a seam.
  - Before measuring, waits until line rects stop moving between two frames, then measures again after screenshotting and verifies identical rects; scroll position must not change between the two screenshots (clicking a mark scrolls the reader pane, which previously caused a local 100% dark reading of 42).
  - Negative control: reverting the rendering layer so each box has 25% opacity individually (opaque container) turned the 100% light boundary into `163,192,247`, a difference of 39 from the interior, failing the test.

| Zoom / Theme | Interior RGB | Boundary RGB | Overlap (px) | Max Diff |
|---|---|---|---|---|
| 100% Light | 202,218,249 | 202,218,249 | 1.39 / 1.41 | 0 / 0 |
| 100% Dark | 213,226,250 | 213,226,250 | 1.39 / 1.41 | 0 / 0 |
| 200% Light | 202,218,249 | 202,218,249 | 2.8 / 2.8 | 0 / 0 |
| 200% Dark | 213,226,250 | 213,226,250 | 2.8 / 2.8 | 0 / 0 |

(Linux, dpr 1, log `TEXT-CONFIRM-SEAM`. Windows CI values were identical; macOS CI measured `203,219,250` / `214,226,251`, all diffs 0. Paper is white in both themes; `--accent` differs in dark mode, so the tint differs accordingly.)

Screenshots (×4 nearest-neighbor zoom, pinned at commit `463494f`):

| | Light | Dark |
|---|---|---|
| 100% | ![100 light](https://raw.githubusercontent.com/Sqhh99/Point/463494fed79b732723a061b6ece802d2e38d6a32/docs/assets/pr/2026-10-28-pdf-span-text-confirm-lines-100-light-x4.png) | ![100 dark](https://raw.githubusercontent.com/Sqhh99/Point/463494fed79b732723a061b6ece802d2e38d6a32/docs/assets/pr/2026-10-28-pdf-span-text-confirm-lines-100-dark-x4.png) |
| 200% | ![200 light](https://raw.githubusercontent.com/Sqhh99/Point/463494fed79b732723a061b6ece802d2e38d6a32/docs/assets/pr/2026-10-28-pdf-span-text-confirm-lines-200-light-x4.png) | ![200 dark](https://raw.githubusercontent.com/Sqhh99/Point/463494fed79b732723a061b6ece802d2e38d6a32/docs/assets/pr/2026-10-28-pdf-span-text-confirm-lines-200-dark-x4.png) |

| Confirmation Flash (Light) | Confirmation Flash (Dark) |
|---|---|
| ![confirm light](https://raw.githubusercontent.com/Sqhh99/Point/463494fed79b732723a061b6ece802d2e38d6a32/docs/assets/pr/2026-10-28-pdf-span-text-confirm-light.png) | ![confirm dark](https://raw.githubusercontent.com/Sqhh99/Point/463494fed79b732723a061b6ece802d2e38d6a32/docs/assets/pr/2026-10-28-pdf-span-text-confirm-dark.png) |

## Root Cause of smoke:672
- After clicking "Reset 100%", `PdfView` re-anchors the scroll position so the middle of page 2 (the current page) aligns with the middle of the viewport (`scrollTop` 1213 here). As a result, page 2's first line "Viewer page two" sits above the visible reader pane (scroll area top `y=36`).
- Positioned above the selection, the selection toolbar gets clamped to the top of the window: instrumentation logged `y ∈ [0, 36]` in 39 of 40 runs and `y ∈ [−1, 35]` in 1 run.
- Before clicking "Mark", Playwright scrolls the button into view, scrolling the reader pane; `Reader`'s `onScroll` closes the selection toolbar and unmounts the button: "element was detached".
- Fix (test-only, as users only select visible text): wait for page 2's `--scale-factor` to equal `data-scale`; scroll the span containing "Viewer page two" to the center of the viewport; wait 300ms with neither scroll nor DOM mutations on page 2; then select. Added an assertion that the selection toolbar lies within the visible reader pane.
- Verification: before the fix, 20 local repeats failed 1 of 340 cases; adding only the quiet wait failed 2 of 40 repeats; with the final fix, 40 local repeats passed 680/680.
- Windows CI `smoke.spec.ts --repeat-each=10` (temporary branch `tmp/pr78-smoke-repeat`, without altering main CI config, run 40765435854, job 123088196461): 170/170 passed (previously 9/10 in run 40757035570).

## Version
No version bump. This is one step of v0.2.3; version bump and tagging will be handled separately.

## How to Test
- [x] `pnpm lint`
- [x] `pnpm typecheck`
- [x] `pnpm test`: core 211 passed; main 795 passed, 14 skipped
- [x] E2E (Linux + xvfb, `apps/desktop`: `pnpm build && POINT_E2E_KEYRING=1 xvfb-run -a -s "-screen 0 2400x1700x24" pnpm exec playwright test`): 49/49 passed (`region-selection.spec.ts` alone with `--repeat-each=10`: 30/30)
  - `POINT_E2E_KEYRING=1` pairs with a local temporary `safeStorage` stub (uncommitted). Without it, `region-selection.spec.ts` fails because the local machine lacks a system keyring ("System encryption unavailable") and related cases are skipped; the earlier record of "40 passed, 6 skipped, 1 failed" came from that and is unrelated to this change.
- [ ] CI (Windows / macOS)
- Temporary-branch CI (final code, run 40765435854): Windows tint / region / drag-select 6/6, smoke ×10 170/170; macOS tint 0.626 / 0.748, both drag-select targets passed, region seam 200% light failed because glyph color was treated as background — fixed in tests as described above, rerun in run 40767480319.

## Checklist
- [x] Minimal changes, lockfile unchanged (`--frozen-lockfile`)
- [x] No hardcoded colors, no hardcoded `/workspace` paths in tests
- [x] No lowered assertion thresholds
- [x] AI disclosure: This PR was implemented by an AI assistant (Grok Bot) following the architecture plan, with all checks above run locally

## Follow-ups
- Selection gaps around superscripts: superscript runs at `5th` / `2nd` do not span the full line height, leaving a small selection gap around them (noted only; not fixed in this PR).
- Rotated and vertical text are still laid out horizontally for now.
- A few individual words have `maxDx` of 11px at 200% (`p95` is 3px), due to font-hinting differences on a handful of glyphs.

## True Root Cause of the "Mark" Click Flake (Correcting "Root Cause of smoke:672" Above)
- The section above attributed the flake to scroll re-anchoring after "Reset 100%" clamping the selection toolbar to the top of the window. That was only one trigger: after applying that fix, Windows `smoke ×10` and macOS `region ×10` still hit "element was detached" sporadically.
- True root cause: the selection toolbar has a 0.12s pop-in animation (`transform`). Clicking during the animation caused Playwright to consider the button "not stable" and retry by forcing the button to scroll into view (`block end / center / start`). That scroll also scrolled the reader pane, causing `Reader`'s `onScroll` to close the toolbar and unmount the button. Under CPU load, the scroll event arrived before the retried click. Locally under load, 8 of 20 runs failed.
- Fix (test-only, `d930a89`): added `clickOnBar` in `e2e/bar.ts`, which waits for the selection toolbar to be visible and all animations to finish before clicking; both `smoke` and `region` were updated to use it. When a user clicks, the toolbar has already settled.

## Pulling Back Selection Endpoints Released Past the Article (bc13a35, 0be1ea0, and This Round)
- Symptom: when dragging to the right of the last line of a page and releasing, `.endOfContent` sits after that line and no text remains in the layer. Chromium places the selection endpoint on the next text in the document (`.col-resizer`, AI Panel), expanding the selection outside the body and preventing the selection toolbar from appearing. In multi-page documents, dragging from page 1 and releasing to the right of the body extended the selection all the way into the AI Panel (Tester measured 2941–2983 characters).
- Fix (`keepEndInLayer` in `PdfView.tsx`, running on `pointerup` before the selection toolbar and `pdfAnchor` read the selection). Does nothing if the endpoint is already inside `.pdf-text`; otherwise pulls it back using these rules:
  1. Choose page: search only within pages covered by the selection.
  2. Choose line: among lines covering pointer `y`, pick the rightmost line whose left edge ≤ pointer `x` (landing in the right column in two-column layouts). If no line covers pointer `y`, first select the column using the same condition (left edge ≤ pointer `x` and right edge extending past the left edge of the rightmost line), then pick the nearest line above — or the nearest line below when dragging upward. When the pointer falls between two pages, this picks the last line of the upper page.
  3. Choose offset: pull back to the end of the last text segment on that line whose start is to the left of the pointer, or the start of the line if none exists. Mirror for upward drags: pull back to the start of the first text segment whose end is to the right of the pointer, or the end of the line if none exists.
  4. Never invert direction: direction is determined by whether the pre-release selection endpoint precedes or follows the anchor. If the pulled-back endpoint would cross the anchor, stop at the end of the anchor's line when dragging downward, or the start of that line when dragging upward.
  - Because the `selectionchange` triggered by `extend` arrives after this `pointerup` and re-arms the guard, a one-shot `selectionchange` listener resets it once more.
  - Also fixed the "neither end moved" case in `selectionchange`: previously treated as the anchor moving, jumping the guard to the anchor's line so the next hit mapped there and collapsed the selection to "S-44 5" at `+30px`. It now returns immediately when neither end moved.
- New fixtures: `e2e/fixtures/pdf/hydro-times-std-2p.pdf` (generated by `std.cjs`, two copies of the same page), `hydro-2col.pdf` (the two-column version in `gen.py` updated to four paragraphs ×3, exported via LibreOffice so both columns are full).
- E2E:
  - `pdf-embedded-fonts.spec.ts` drag-select cases: inter-line whitespace, middle line right `+30px`, last line right `+3px` / `+30px`, below body — every target asserts the endpoint is inside `.pdf-text` and the selection toolbar is visible. Also a direct check: placing the endpoint in `.col-resizer` and firing `pointerup` to the right of a middle line stops the selection on that line.
  - New case "an end released past the article is pulled back on the page and column under the pointer":
    - Two-page document, endpoint in `.col-resizer`, `pointerup` to the right of a middle line on page 1: stops at "in the survey.".
    - Upward drag (endpoint in the document list), `pointerup` to the right of an upper line: remains a backward selection, from "S-44" at the start of the next line to "survey.".
    - Downward drag with pointer above the anchor: does not invert direction; stops at the end of the anchor's line.
    - Real drag on a two-page document: dragging from "techniques" on page 1 past "survey." and releasing `+30px` to its right stops at "survey.", with the endpoint inside `.pdf-text` and the selection toolbar visible.
    - Two-column document: `pointerup` at `+30px` to the right of the last line in the right column stops at "each sounding." in the right column, without falling into the left column.
  - Negative controls: the two-page case failed on `0be1ea0` (which only searched lines in the last selected page); the two-column case failed on a version taking the first line in DOM order (landing on "…depth measurements" in the left column); the non-inversion case failed on a version without direction detection (flipping the selection backward).
- Selection toolbar not appearing when releasing over the AI Panel or splitter, toolbar anchoring at the release end, and toolbar disappearing after scrolling long selections: already present on `main`, scheduled for 0.3.0 in separate issues, out of scope for this PR.
- Dragging starting within 0–8px of line start failing to select: when the press point lands right on a character-offset boundary, Chromium's drag moves only the caret without creating a selection. `main` has the same issue at different positions (Tester baseline: 6 spots on `main`, 3 spots on this PR). Acceptance criterion for this PR is no more dead spots than `main`; the fix (initializing selection at the press point) will be opened as a separate 0.3.0 PR, with a draft patch staged locally.

## Four Blockers After 3de33fd (This Round)
- **B1 Upward drag misclassified as downward drag:** When releasing over `.col-resizer` or the AI Panel, Chromium always reports the endpoint after the body text, so determining direction by DOM order classified upward drags as downward. Direction is now determined geometrically: if the pointer is above the anchor's line, or on the same line to the left of the anchor, it is an upward drag. Candidate pages start from the anchor's page and walk toward the pointer, so dragging upward from p2 to p1 can pull back even when p1 is not in the already-selected pages. In two-column layouts, if the pointer's line is geometrically above the anchor but follows the anchor in reading order, it is still treated as a downward drag. Pull-back uses `setBaseAndExtent` to ensure the selection remains backward.
- **B2 Page 2 text layer not generated (product bug):** The page `IntersectionObserver` did not specify a `root`, defaulting to the viewport, so the 800px preload margin was clipped by the reader scroll container's bounds and only pages already on screen generated text layers. The macOS runner screen could not fit the test's 2200×1500 window, leaving page 2 permanently out of view and causing `:561` to time out every time. Fix: set `root` to the nearest scroll container so the next page starts generating within 800px off-screen. Updated the test to use a 1280×800 window and assert page 2 has already generated while below the viewport.
- **Triple-click only selected one word:** Because each run is absolutely positioned, Chromium's native triple-click stopped at the current run. Now `mousedown` (`detail === 3`) selects the entire line.
- **Clicking page margin after double-click did not clear selection:** Previously the guard layer also activated on double-click (`.selecting`), so the margin click hit `.endOfContent`, which has `user-select: none` and prevented Chromium from clearing the selection. The guard layer now activates only during press-and-drag.
- E2E (`pdf-embedded-fonts.spec.ts`):
  - Upward drag released over `.col-resizer`: three cases — single-column, cross-page p2→p1, and two-column right column; plus a negative control confirming release on the same line to the right of the anchor is still treated as a downward drag.
  - Added four checks: single-click, double-click, triple-click, and clicking page margin after double-click.
  - Negative controls: reverting to `3de33fd`'s `PdfView.tsx` fails both the upward-drag and click test groups; removing the `IntersectionObserver` `root` fails `:562`.
