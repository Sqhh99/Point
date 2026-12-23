# fix(reader): Keep dashed box after Region Select mouse-up; jump to mark and highlight with SelectionOverlay on click

v0.2.2 batch, Issue (e). Version number unchanged.

## Issues
1. After releasing the mouse during Region Select, the dashed box disappeared immediately, leaving only the floating bar with no visual indication of what was selected.
2. When clicking a region mark in the left sidebar, `onLocateMark` only passed `page` for text anchors, so region marks did not jump even when they had a page number; region anchors also lacked page coordinates and could not redraw the original box.

## Fixes
### Data (Option 2, System Architect)
Added optional `rects?: PageRect[]` to `RegionAnchor` (same semantics as text anchors: CSS px at 100% zoom with origin at the page top-left). `parseAnchor` reuses the existing `parseRects`. `width`/`height` remain PNG pixels. Top-level `Mark` is unchanged, no new `kind` is added, and old marks are not backfilled.

### SelectionOverlay (single component)
`mode: "pending" | "confirm"`, rendering one box per rect with `pointer-events: none`.

| mode | Purpose | Style |
|---|---|---|
| `pending` | While dragging / after release awaiting action | 1.5px dashed `var(--accent)`, 2px border radius; fill `color-mix(--accent 12%)` (fallback `rgba(47,111,235,0.12)`) |
| `confirm` | After clicking a mark | No dashed border; solid `--accent` at ~25%; 180ms fade-in → hold ~1.2s → 180ms fade-out; no animation under `prefers-reduced-motion: reduce` |

Session state (not persisted): PDF renders `{ mode, page, rects }` inside the page; non-PDF uses local rects in scroller content coordinates. The `pending` box remains visible while the popover is open and clears on Esc / clicking elsewhere / starting a new selection; for "Ask AI", it persists until the message is sent (or the thumbnail is removed).

### Clicking a Mark
- New region marks: record `page + rects` (at least one) on capture. Clicking jumps to that page and draws the selection in `confirm` mode; scrolls the target toward the middle of the viewport with at least 48px padding above and below.
- Old region marks (without `rects`): jump only by `page`/`blockId`, without drawing a precise box or flashing the whole page.
- Text marks: show `confirm` if `rects` exist; otherwise fall back to `quote`/`page` + `.located`. Jumping is no longer restricted to `kind === "text"`.

### Region Select Button
`aria-pressed`; light accent background when pressed; height ≥ 32px.

## Screenshots (commit `a8aef8b961e013bd0d61d5d5c7c52ea9e394c316`)
Dashed box persists after mouse-up (light / dark):

![](https://raw.githubusercontent.com/Sqhh99/Point/a8aef8b961e013bd0d61d5d5c7c52ea9e394c316/docs/assets/pr/2026-10-21-region-pending.png)

![](https://raw.githubusercontent.com/Sqhh99/Point/a8aef8b961e013bd0d61d5d5c7c52ea9e394c316/docs/assets/pr/2026-10-21-region-pending-dark.png)

Clicking a region mark lands on the original box (light / dark):

![](https://raw.githubusercontent.com/Sqhh99/Point/a8aef8b961e013bd0d61d5d5c7c52ea9e394c316/docs/assets/pr/2026-10-21-region-confirm.png)

![](https://raw.githubusercontent.com/Sqhh99/Point/a8aef8b961e013bd0d61d5d5c7c52ea9e394c316/docs/assets/pr/2026-10-21-region-confirm-dark.png)

Clicking a text mark highlights it (light / dark):

![](https://raw.githubusercontent.com/Sqhh99/Point/a8aef8b961e013bd0d61d5d5c7c52ea9e394c316/docs/assets/pr/2026-10-21-text-confirm.png)

![](https://raw.githubusercontent.com/Sqhh99/Point/a8aef8b961e013bd0d61d5d5c7c52ea9e394c316/docs/assets/pr/2026-10-21-text-confirm-dark.png)

## Test Plan
- [x] core: `RegionAnchor` round-trip with `rects`; legacy region anchors without `rects` still parse; invalid `rects` rejected
- [x] marks / marks-extra: region `rects` persistence and retrieval
- [x] e2e `region-selection.spec.ts`: `pending` dashed box, `confirm` after marking, text mark `confirm`, Region Select button height and `aria-pressed`
- [x] smoke: Region Select on Markdown also shows `selection-overlay`; after Ask AI it persists until the thumbnail is removed
- [x] All 45 e2e tests passed; 782 `test:main` tests passed; typecheck / lint passed
- [x] `pnpm install --frozen-lockfile` (pnpm 10.34.6)
- [ ] All 6 CI checks green
