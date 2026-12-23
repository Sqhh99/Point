# fix(pdf): Fix PDF selection ghosting, dark stripes, and inter-line white gaps (embedded-font drift is a known issue, v0.2.3)

v0.2.2 batch, follow-up to Issue 5 (the Tester retested #63 on a PDF with embedded fonts and it failed). Version number unchanged.

This PR fixes three items: **selection ghosting, dark stripes, and inter-line white gaps**. Word position drift with embedded fonts is **not fixed**; it is a known issue deferred to v0.2.3. Issue 5 remains open.

Release note wording: "Selection ghosting is fixed; word position drift with embedded fonts is a known issue, to be fixed in v0.2.3."

## Issues (Tester retest, PDF with embedded fonts + justified alignment)
1. Ghosting: after selecting text, the text layer's glyphs appear in the system highlight color, offset from the canvas glyphs, looking like two layers of text.
2. Dark stripes: where adjacent spans overlap, the highlight composites twice, creating dark vertical bars.
3. Inter-line white gaps: in multi-line selections, a white strip of page shows between each line.
4. Word position drift: words in the text layer are horizontally offset from words on the canvas by several pixels (known issue, see below).

## Fixes (scoped only to `.pdf-text`; the rest of the app keeps the system default highlight per #44)
- **Ghosting and dark stripes**: follow the upstream pdf.js viewer approach:
  - Text layer glyphs remain transparent at all times, including when selected;
  - The entire text layer has `opacity: 0.25`, and `::selection` uses solid `var(--accent)`;
  - Opacity is applied on the whole layer rather than per span, so overlapping spans composite only once with no stripes;
  - Does not use `mix-blend-mode`.
  - Mark background opacity inside the text layer is adjusted to 48% accordingly, so multiplying by 25% matches the 12% used in other formats.
- **Inter-line white gaps**: after the text layer finishes rendering, set each span's line height to the distance to the next line plus 1px (only within the same column and paragraph):
  - Adjacent lines overlap by 1px, preventing thin gaps from rounding;
  - Glyph positions remain unchanged;
  - Small-font spans such as superscripts use the same line height so they do not leave holes in the selection.
- **#44 test adjustment**: `marks-followup.test.ts` previously asserted that no `::selection` rules existed anywhere in CSS. Per the System Architect's ruling, this was changed to "all `::selection` selectors must start with `.pdf-text`", keeping custom selection styles disallowed everywhere else in the app.

## Known Issue: Word position drift with embedded fonts (v0.2.3)
Selection ghosting is fixed; word position drift with embedded fonts is a known issue (measured within-1px ratio: 0.26–0.49), to be fixed in v0.2.3 using an operator-list TJ-positioned text layer.

All words in the page 1 text layer (local Linux):

| Zoom | Measured / Page words | Ratio within 1px | 95th percentile drift | Max drift |
|---|---|---|---|---|
| 100% | 178 / 178 | 0.494 | 5px | 6px |
| 125% | 178 / 178 | 0.455 | 7px | 8px |
| 150% | 178 / 178 | 0.298 | 8px | 9px |
| 200% | 178 / 178 | 0.264 | 11px | 12px |

For per-platform CI data, see the `PDF-EMBEDDED-DRIFT` log line and `pdf-embedded-drift-<platform>.json`.

- The ratio within 1px across all four zoom levels must be ≥ 0.20: this is a hard anti-regression assertion, tagged as `known-issue`, with actual numbers written to the `PDF-EMBEDDED-DRIFT` line. v0.2.3 will raise this floor back to 0.90.
- This test is annotated with `known-issue: embedded-font drift, v0.2.3` in the e2e report.
- Two time-boxed approaches were explored; neither reached 90%, so neither was committed:
  - Switching the text layer to the embedded font: 0.534 / 0.404 / 0.376 / 0.011;
  - Also using word-spacing instead of `scaleX`: 0.646 / 0.461 / 0.522 / 0.011.
- Cause: LibreOffice uses TJ adjustments for kerning/spacing, and pdf.js's `textContent` emits only a single item per line, so per-character positions are unavailable. See the work log for details.

## Screenshots (commit `ef7900e`)
125%, first two paragraphs selected, light mode:

![](https://raw.githubusercontent.com/Sqhh99/Point/ef7900ed0cdcb15f8a5c985793c3ede0071d850c/docs/assets/pr/2026-10-21-pdf-embedded-selection-125.png)

125%, dark mode:

![](https://raw.githubusercontent.com/Sqhh99/Point/ef7900ed0cdcb15f8a5c985793c3ede0071d850c/docs/assets/pr/2026-10-21-pdf-embedded-selection-125-dark.png)

200%, first paragraph selected, light mode:

![](https://raw.githubusercontent.com/Sqhh99/Point/ef7900ed0cdcb15f8a5c985793c3ede0071d850c/docs/assets/pr/2026-10-21-pdf-embedded-selection-200.png)

200%, dark mode:

![](https://raw.githubusercontent.com/Sqhh99/Point/ef7900ed0cdcb15f8a5c985793c3ede0071d850c/docs/assets/pr/2026-10-21-pdf-embedded-selection-200-dark.png)

Known minor flaw: the space immediately after a superscript (5th, 2nd) does not belong to any span, leaving a vertical gap roughly one space wide in the selection there.

## Test Plan
- [x] Test fixtures `e2e/fixtures/pdf/`:
  - `hydro-serif.pdf`: embedded Nimbus Roman subset, justified alignment, with superscripts;
  - `hydro-times-std.pdf`: identical text using non-embedded Times-Roman.

  Regenerated using the Tester's generators `gen.py` and `std.cjs`; generators are committed alongside, see README for details (original text; font licensed under AGPL-3.0 with font exception).
- [x] Added e2e `pdf-embedded-fonts.spec.ts` (with `known-issue` annotation):
  - Selection styling: layer opacity 0.25, span opacity 1, both glyphs and selected glyphs transparent, selection background equals `--accent`.
  - Pixel checks at 125% and 200% (light theme):
    - Selection color is approximately `rgb(203, 219, 250)` (per-channel tolerance ≤ 4);
    - No ghosting and no dark stripes: among paper pixels with no glyphs within 1px, no more than 0.5% are darker than the uniform selection color;
    - No uncolored row of paper pixels between adjacent lines of the same paragraph (no white gaps).
  - At 100 / 125 / 150 / 200%, compare every word between the text layer and the canvas:
    - Denominator is all words in the page 1 text layer (178 in the fixture, matching `pdftotext`), not just those visible in the viewport;
    - When the viewport is smaller than the page (the macOS runner is only 1024×677), scroll and capture until every word has appeared in full at least once;
    - Hard assertions: measured word count equals page text layer word count, word count ≥ 30 (to prevent a 0/0 pass if the text layer is missing), and ratio within 1px ≥ 0.20 across all four zoom levels;
    - The CI `PDF-EMBEDDED-DRIFT` log line records the word count and ratio at each zoom level.
  - Light and dark screenshots.
  - Passed locally at three window sizes: 2200×1500, 2200×677 (simulating macOS runner), and 1024×677.

  Before the fix, the style assertion failed (opacity was 1).
- [x] Existing `pdf-text-layer.spec.ts` passed; all 41 e2e tests passed (local xvfb + keyring); 772 `test:main` tests passed (14 skipped); typecheck / lint passed
- [x] Local `pnpm install --frozen-lockfile` passed (pnpm 10.34.6)
- [ ] All 6 CI checks green
