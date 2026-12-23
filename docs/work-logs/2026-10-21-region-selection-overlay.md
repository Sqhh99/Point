# 2026-10-21 Region Selection Dashed Box and Mark Jump (fix/region-selection-overlay)

- Branched from `main` `00e319d`, later merged `main` including #73 (`cd877bf`).
- **Anchor**: per System Architect Option 2, added optional `rects` to `RegionAnchor`, without changing `width`/`height` semantics or backfilling legacy data.
- **SelectionOverlay**: single component with two modes (`pending` / `confirm`), rendering one box per rect when multiple rects exist. `confirm` uses CSS animation `180+1200+180ms`, and `reduced-motion` keeps only `1.2s`.
- **Non-PDF**: when there is no `.pdf-page`, uses local rects in scroller content coordinates and still goes through the same component (`scale = PDF_CSS_BASE`).
- **Navigation**: `App.onLocateMark` passes `page`/`rects` for both text and region marks; when `rects` are present, shows the `confirm` highlight and scrolls into the middle of the viewport (≥ 48px top/bottom margin).
- **Ask AI**: calls `close({ keepSelection: true })`; `onCaptureClear` clears the session overlay when `AIPanel` sends or removes the thumbnail.
- Region Select button: `aria-pressed` + light accent background; height 32px.
- See the PR Record for screenshot commits.
