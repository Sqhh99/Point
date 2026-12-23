# 2026-10-15 Document Viewers Follow-up (fix/doc-viewers-followup)

Issues found by the Tester during verification of #53 on a real build.

| # | Issue | Cause | Fix |
|---|---|---|---|
| 1 | PDFs without embedded fonts render completely blank pages | `disableFontFace:true` uses the glyph-path mode, which races with the in-process worker (`Requesting object that isn't resolved yet Helvetica_path_*`), causing all glyphs to be dropped; standard fonts and CMaps also had no local source | Set `disableFontFace:false` (builds `FontFace` from bytes provided by pdf.js, no URL, CSP unchanged); bundled standard fonts (Foxit/Liberation) and CMaps as lazy-loaded chunks (`pdf-assets.ts`, `import.meta.glob ?inline`), read through pdf.js's `StandardFontDataFactory`/`CMapReaderFactory` hooks with `useWorkerFetch:false`, making zero network requests |
| 2 | Legacy marks (`b<n>`) no longer highlight or jump on docx/xlsx | New view block IDs are `d<i>` and `s<n>r<m>` | Added `relocate.ts` in core: `docxBlockTexts`, `relocateBlock`, `isViewBlockId`; text marks with non-new-format IDs relocate to blocks by quote text (by top-level block text for Word, by row text across sheets for Excel); both highlighting and click-to-jump (including switching to the target sheet) go through the same resolution. The renderer bundles only this single pure file via the `@point/core/relocate` alias |
| 3 | Switching documents does not reset scroll position | Scroll container retains the previous document's `scrollTop`; also the previous PDF's `goto` replays after the new PDF loads | Reset `scrollTop`/`scrollLeft` to 0 when loading a new document, and clear `goto`/`fit` |
| 4 | PDF default 100% is wider than the panel, clipping the right side | Fixed at 100% | Auto-fit to width once the PDF is ready (capped at 100%, no upscaling); measure the panel (`.reader-doc`) rather than the page column that expands with the page |
| 5 | Word text colors are lost | mammoth does not read run colors | Before conversion, rewrite `<w:color>` into a character style `ptc-RRGGBB` (written into `styles.xml`) and map the style sheet to `span.ptc-RRGGBB`; the sanitizer outputs `style="color:#RRGGBB"` only for that class name; the renderer DOMPurify hook allows only `style` attributes that exactly match `color:#RRGGBB`. Falls back to uncolored on failure |

Skipped: 6, 7 (as requested).

## Testing
- core: `relocate.test.ts` (ID checks, block text extraction, Word/Excel relocation), added color and sanitizer cases to `doc-view.test.ts`.
- e2e: added follow-up cases—canvas of a PDF without embedded fonts has non-white pixels; defaults to Fit Width (right edge of page fits inside reading area); scroll resets to zero on document switch; red text in Word (`rgb(255,0,0)`, style is exactly `color:#FF0000`); marks created in the legacy format (`b7`, `b9`) highlight and jump on Word/Excel (Excel jumps to sheet B).
- lint 0, typecheck 0, `pnpm test` 721 + core 171 passed, build 0, e2e 22 passed.

## CI Follow-up (Page 2 Text Layer Disappears After Zooming)
Root cause (Tester): zooming after Fit Width left `scrollTop` at pixel values from the old scale, so the current page left the IntersectionObserver viewport and its text layer was cleared. Product fix: re-anchor the current page by `{page, offsetRatio}` after scale changes; keep IO unloading so off-screen pages do not stay mounted. Assertions were not weakened.

## Gaps
- CJK PDFs without embedded fonts: CMaps are bundled (encoding can be decoded), but glyphs still require system fonts; no CJK standard fonts are available to bundle, so no pixel assertion was added.
- Only text color is preserved; Word highlight/background colors are not preserved.
- Legacy region marks only store `b<n>` with no quote text, so they cannot be relocated and are not highlighted.
