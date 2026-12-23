## What Was Done
PDF, Word, and Excel documents are now displayed in their **original appearance** in the center pane (previously only extracted text HTML was shown). All three formats share a single top bar: file name, page/sheet switcher, zoom (PDF also has Fit Width), and Region Select.

| PDF | Word |
|---|---|
| ![PDF](https://raw.githubusercontent.com/Sqhh99/Point/4cb1ec24899d0b6851f2be04d11ebe0f39bfada1/docs/assets/pr/2026-10-15-viewer-pdf.png) | ![Word](https://raw.githubusercontent.com/Sqhh99/Point/4cb1ec24899d0b6851f2be04d11ebe0f39bfada1/docs/assets/pr/2026-10-15-viewer-docx.png) |

| Excel (bottom sheet tabs) | Empty state on parse failure |
|---|---|
| ![Excel](https://raw.githubusercontent.com/Sqhh99/Point/4cb1ec24899d0b6851f2be04d11ebe0f39bfada1/docs/assets/pr/2026-10-15-viewer-xlsx.png) | ![Empty state](https://raw.githubusercontent.com/Sqhh99/Point/4cb1ec24899d0b6851f2be04d11ebe0f39bfada1/docs/assets/pr/2026-10-15-viewer-empty.png) |

- PDF: pdf.js per-page canvas + text layer supporting text selection, Region Select, and Marks; Word: sanitized HTML with inline images; Excel: true grid with column letters, row numbers, merged cells, and column widths.
- Text-selection questions, region-selection questions, and Marks behave consistently across all three formats with the same highlight color.
- Corrupted files display the failure reason and "Open with system app" (main only uses its own stored document path).

## Security
- No document content execution: PDF disables scripts/eval/XFA/remote fonts; docx is whitelist-sanitized twice with link hrefs stripped; xlsx does not read formulas or VBA.
- The renderer only passes the document ID; file reads and `shell.openPath` happen inside main with path validation by main.
- CSP is unchanged (e2e asserts no http(s)/data:/unsafe-eval); docx images are drawn to canvas via `createImageBitmap`.
- Dependencies: pdfjs-dist 4.10.38 (Apache-2.0, includes CVE-2024-4367 fix), mammoth 1.13 (BSD-2), xlsx 0.20.3 (official CDN release). `pnpm audit` reports only one moderate advisory in sprintf-js (via mammoth, no patch available, unreachable).

## Anchors
Continues using text/region anchors; PDF text anchors add optional `prefix`/`suffix`/`rects[]` while remaining compatible with old Marks; positioning relies on page number + quote, and rects serve only as drawing hints.

## Testing
lint / typecheck exited 0; `pnpm test` 721 passed; build exited 0; e2e 21 passed (plus expected `test.fail` for #52). Added core / main unit tests and e2e tests for all three formats (paging, zoom, sheet switching, consistent Mark color, empty state).

## Gaps
PDFs without embedded fonts depend on system fonts; region-screenshot Marks do not store PDF coordinates; Word headers/footers and Excel cell styles are not preserved.
