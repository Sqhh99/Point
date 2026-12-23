# 2026-10-15 Document Viewers (feat/doc-viewers)

## Scope
Open PDF / Word / Excel in the center column with native fidelity, with all three formats sharing a single reader top bar (filename, page/sheet switcher, zoom, Region Select).

## Approach
- **PDF**: `pdfjs-dist@4.10.38` (Apache-2.0) with the worker bundled in; per-page canvas + text layer with IntersectionObserver lazy rendering; disabled eval/XFA/range/stream/remote fonts, no script execution, no annotation forms loaded.
- **Word**: main converts to HTML via `mammoth@1.13` (BSD-2), then runs an allowlist sanitizer (keeps tags only and almost no attributes; strips `href` from links, converts images to placeholders); renderer runs a second sanitization pass with DOMPurify; image bytes are drawn onto canvas via `createImageBitmap` without relaxing CSP. Text is real DOM text.
- **Excel**: SheetJS `xlsx@0.20.3` (official CDN build, Apache-2.0; does not read formulas or VBA), rendered as a real grid: column letters, row numbers, merged cells, column widths, right-aligned numbers; bottom `role=tab` worksheet tabs; row/column caps with a notice.
- **Empty State**: shows the failure reason and an "Open with System App" button on parse failure; renderer passes only the document ID, and main calls `shell.openPath` using its own stored `docs/<id>.<ext>`.
- **Anchors**: reuses text/region anchors; PDF text anchors add optional `prefix`/`suffix` (up to 32 chars of context each) and `rects[]` (page coordinates, one per line, ≤64). Legacy marks are unaffected (fields are optional, strictly validated by `parseAnchor`). Positioning is based on page number + quote; `rects` is only a drawing hint.
- **Highlighting**: unified color across all three formats (`--accent` 12% background + 2px underline).

## Testing
- core: `doc-view.test.ts` (views for all three formats, sanitizer, old/new anchor compatibility, and malformed inputs).
- main: `doc-viewers.test.ts` (`docs:view`, `openExternal` accepts only stored document IDs, system open failures).
- e2e: added cases for all three formats in `smoke.spec.ts` (pagination / zoom / sheet switching / unified mark color / corrupted file empty state / CSP).
- lint 0, typecheck 0, `pnpm test` 721 passed, build 0, e2e 21 passed (including 1 expected `test.fail` from #52).

## Known Gaps
- Standard fonts in PDFs without embedded fonts rely on system fonts (`useSystemFonts`), so text may be invisible on machines lacking those fonts (text layer / selection / marks still work). The test PDF is of this kind.
- PDF region screenshot marks reuse the existing region anchor and do not store PDF coordinates; `rects` is used for text marks only.
- `pnpm audit`: one moderate advisory via `mammoth → argparse → sprintf-js` with no patched version; used internally only for parsing Word files and does not process user format strings.
- Not implemented: Word headers/footers/pagination fidelity, Excel cell styling (colors/fonts).
