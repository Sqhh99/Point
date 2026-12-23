# 2026-10-21 PDF TJ Geometry (v0.2.3 Step 1, Geom Only)

- Branch `feat/pdf-tj-geom-v023`, starting from `main` `0e2e908`.
- **Scope**: land only `buildPageTextGeom` (+ pure functions / unit tests / diagnostics); do **not** replace the TextLayer UI, and do not modify `PageRect` / `MarkAnchor` / `SelectionOverlay` / marks.
- **Location**: `apps/desktop/src/renderer/viewers/pdf-tj-geom.ts` (next to `PdfView`, not in `packages/core`).
- **Pipeline**: `getOperatorList` → pinned pdf.js 4.10 `OPS` (`setFont` / `showText` / `showSpacedText` / `TJ` numeric gaps / `CTM+Tm`) → `TjGlyphRun[]` → viewport@`PDF_CSS_BASE` → `TjWordBox` (existing `PageRect`).
- **Ascent**: prefer `ascent × fontSize` from `commonObjs` font (`FontFaceObject`), otherwise `0.8 · fontSize`; do not rely on `textContent` styles as the sole source.
- **Diagnostics**: `test/main/pdf-tj-geom.test.ts` uses `@napi-rs/canvas` (a pdfjs `optionalDependency`) to `fillText` the geom runs onto an offscreen canvas and runs per-word xcorr against the `page.render` canvas. On `hydro-serif`, `within1px` across all four zoom levels = **1.0** (178/178); after intentionally shifting +5px, a soft assertion checks `within1px` &lt; 0.5 to guard against vacuous comparisons. This is a **walker↔canvas** check, not a DOM TextLayer e2e test; once Option A spans are wired up, the e2e hard threshold will be restored to ≥ 0.90.
- Evidence: `/workspace/evidence/pdf-tj-geom/pdf-tj-geom-drift.json`.
