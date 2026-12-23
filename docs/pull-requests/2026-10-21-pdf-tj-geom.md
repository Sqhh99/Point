# feat(pdf): v0.2.3 TJ text geometry buildPageTextGeom (TextLayer not replaced yet)

Step 1 of v0.2.3. Version number unchanged. Does not replace the UI text layer.

## What Was Done
- Added `apps/desktop/src/renderer/viewers/pdf-tj-geom.ts`: reconstructs `TjGlyphRun` / `TjWordBox` / `PageTextGeom` (architecture-locked data shapes) from pdf.js 4.10 `getOperatorList`.
- Unit tests + diagnostics: `apps/desktop/test/main/pdf-tj-geom.test.ts` (`pnpm --filter @point/desktop run test:main -- test/main/pdf-tj-geom.test.ts`).

## What Was Not Done
- Did not modify PdfView TextLayer, SelectionOverlay, marks, or `PageRect`.
- Did not restore e2e `within1px ≥ 0.90` (remains 0.20 + `known-issue`, left until Option A is wired up).

## Four Zoom Levels (hydro-serif, geom-fillText ↔ canvas xcorr)

| Zoom | Measured / Words | within1px | p95Dx | maxDx |
|---|---|---|---|---|
| 100% | 178 / 178 | 1.000 | 0 | 0 |
| 125% | 178 / 178 | 1.000 | 0 | 0 |
| 150% | 178 / 178 | 1.000 | 0 | 0 |
| 200% | 178 / 178 | 1.000 | 0 | 0 |

Note: this diagnostic verifies that **the TJ walker aligns with pdf.js canvas glyph positions**; DOM TextLayer e2e drift will be addressed in the next PR by positioning spans absolutely per run under Option A.

Evidence: `/workspace/evidence/pdf-tj-geom/pdf-tj-geom-drift.json` (log line `PDF-TJ-GEOM-DRIFT`).
