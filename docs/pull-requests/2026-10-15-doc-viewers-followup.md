## What Was Done
Fixed issues discovered by the Tester on a real build after #53 was merged.

![Follow-up case: legacy Excel mark locates sheet B](https://raw.githubusercontent.com/Sqhh99/Point/49d00f8f2764fc442309529de1190cec453f78a5/docs/assets/pr/2026-10-15-viewer-followup.png)

1. **(High) Blank PDFs without embedded fonts**: Root cause was a race condition between `disableFontFace:true` and the in-process worker, causing all glyphs to be dropped. Switched to creating `FontFace` instances from raw bytes (no URLs, CSP unchanged), and bundled pdf.js standard fonts and CMaps as lazy-loaded chunks read through factory hooks with zero network requests. Added a non-white pixel assertion on the canvas in e2e tests.
2. **(High) Legacy docx/xlsx marks broken**: Legacy `b<n>` marks are re-anchored to `d<i>` / `s<n>r<m>` by matching their quote text, restoring both highlighting and click-to-locate (including worksheet switching); added pure core functions and unit tests.
3. **(Medium) Scroll position not reset when switching documents**: Reset scroll position to 0 when loading a new document and cleared the previous PDF's jump-to-page state.
4. **(Medium) PDF right edge clipped by default**: Automatically Fit Width once ready (without upscaling).
5. **(Low) Word text color**: Preserves only `color:#RRGGBB` (converted into a character style first, then emitted by the sanitizer; enforced a second time via a renderer hook).

Skipped items 6 and 7.

**CI fix:** When zooming after Fit Width, re-anchor the current page by `{page, offsetRatio}` (otherwise `scrollTop` stays at the old scale's pixel offset, causing the page to leave IntersectionObserver and its text layer to be cleared); preserved IO unloading.

## Security
CSP unchanged; fonts/CMaps are bundled with the app with no network or `file://` requests; Word `style` attributes allow only `color:#RRGGBB` with two-layer validation.

## Testing
`lint` / `typecheck` exited with code 0; `pnpm test` main 721 + core 171 passed; `build` 0; `e2e` 22 passed.

## Gaps
CJK PDFs without embedded fonts still rely on system fonts (CMaps are bundled); Word background colors are not preserved; legacy region marks have no quote text and cannot be re-anchored.
