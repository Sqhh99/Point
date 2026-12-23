# 2026-10-21 PDF Embedded Font Text Selection (fix/pdf-textlayer-embedded-fonts)

- Branched from `main` `cc868dd`. Regenerated the fixture using the Tester's generator from `/workspace/evidence/shared-fixtures/`; `pdftotext` output matches the Tester's version, differing only in metadata timestamps.
- **Selection styling**: per the System Architect's decision, scoped strictly to `.pdf-text`, following upstream pdf.js (transparent glyphs, 0.25 opacity on the whole layer, solid accent background) without `mix-blend-mode`. Placing opacity on the whole layer composites overlapping spans only once, eliminating dark bands.
- **Banding metric**: the first pass measured 5.6% "pixels darker than the selection color". Inspecting the screenshots showed these were all anti-aliased edges of canvas glyphs: they are light gray (> 235) when unselected, so tinting makes them darker than pure paper. Restricting the metric to pixels whose 1px neighborhood is pure paper (> 248) brought the count to 0.
- **Inter-line gaps**:
  - Spans have `line-height: 1`, leaving gaps between selected lines showing the page underneath. After rendering, set `line-height` based on the distance to the next line and offset with a negative `margin-top` so glyph positions do not move.
  - Only applied when the next line horizontally overlaps this span and the distance is `< 1.8×` glyph height (avoiding cross-column and cross-paragraph expansion).
  - Small-font spans such as superscripts inherit the line band of the nearest normal span on the same line, otherwise selections leave holes at superscripts.
  - Bucketed spans by line to avoid O(n²) traversal on text-heavy pages.
- **Paragraph gap detection**: e2e initially detected paragraph breaks via "gap between two lines > 0.9× line height", which misfired when falling back to system sans-serif made selection rects shorter. Changed to "line spacing > 1.3× median line spacing".
- **Glyph position drift (time-boxed investigation, did not meet target)**:
  - Approach 1: replaced `content.styles[name].fontFamily` with the `FontFace` registered by pdf.js for canvas (`g_d0_fN`), so the text layer uses the same glyphs as the canvas. Within-1px ratio: 0.534 / 0.404 / 0.376 / 0.011 (100/125/150/200%).
  - Approach 2: on top of Approach 1, used `word-spacing` instead of `scaleX` for justification. Results: 0.646 / 0.461 / 0.522 / 0.011.
  - Root cause: LibreOffice PDFs emit a single text item per line, with kerning and justification done via displacements inside `TJ` arrays; pdf.js `textContent` does not expose per-glyph positions. Additionally, converted embedded font widths differ from the original font by ~1.2% (306.64 vs 302.98). At 200%, the main error is a ~3px vertical offset because the text layer positions by PDF ascent while the actual font baseline differs.
  - Direction for v0.2.3: extract per-glyph `TJ` positions from `page.getOperatorList()` and split spans per word; or correct vertical position using the font's true ascent.
  - Neither approach was committed (neither reached 90%, and modifying the font loading path carries risk).
- After the `line-height` adjustment, the within-1px ratio at 100% dropped from 0.483 to 0.371. Transparent glyphs shift by sub-pixel amounts inside taller line boxes; this is invisible and only affects this measurement.
- **#72 macOS e2e failure (spec :132, only 92 words measured at 200%)**: the text layer is not lazily rendered—page 1 has all 178 words at every zoom level (matching `pdftotext`). The failure happened because measurement only counted words fully inside the viewport, and the macOS runner window height is screen-limited (1024×677), leaving most of the page outside the viewport at 200%. Updated to scroll through the page until every word has appeared in full at least once (also excluding the top area covered by the sticky toolbar). The denominator is all words in the page's text layer.
- Hard assertions:
  - Measured word count = total text-layer word count on the page;
  - Word count ≥ 30 (prevents an empty layer passing with 0/0);
  - Within-1px ratio across all four zoom levels must be ≥ 0.20 (regression guard, tagged as known-issue), with actual values logged in the `PDF-EMBEDDED-DRIFT` line; v0.2.3 will raise this floor back to 0.90.
- Conclusion: selection ghosting is fixed; glyph position drift on embedded fonts is a known issue (measured within-1px ratio 0.26–0.49), to be fixed in v0.2.3 using an operator-list `TJ`-positioned text layer.

| Zoom | Measured / Page Words | Within-1px Ratio |
|---|---|---|
| 100% | 178 / 178 | 0.494 |
| 125% | 178 / 178 | 0.455 |
| 150% | 178 / 178 | 0.298 |
| 200% | 178 / 178 | 0.264 |

- Additional requests from the Tester:
  - Add a known-issue annotation;
  - Floor at 0.20 (raised back to 0.90 in v0.2.3);
  - Verify at 125% and 200% that selection color is approx. `rgb(203,219,250)`, with no ghosting or dark banding, and no white gaps within a paragraph.
- At 200%, a 1px white gap appeared between adjacent lines within a paragraph: each line box matched the exact line spacing, leaving hairline gaps after rounding. Changed line boxes to be 1px taller than the line spacing so adjacent lines overlap by 1px. Because selection is solid within the layer, overlapping areas do not darken.
- Adding this 1px slightly shifted the ratios, so the table above reflects the updated values (before the change: 0.371 / 0.444 / 0.258 / 0.292).
- Locally verified 178/178 across three window sizes: 2200×1500, 2200×677 (simulating macOS runner), and 1024×677.
- Screenshots correspond to commit `ef7900e` (125% and 200%, light and dark themes).
