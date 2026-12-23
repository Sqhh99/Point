# fix(pdf): pressing within 0–8px of a line start and dragging should start selection

#81 Priority 2. No version bump. Toolbar positioning and dragging past the end of the document are out of scope for this PR.

## Behavior
- Pressing within 0–8px of the left edge of a body text line and dragging right should start selecting from that line (single-column, two-column left/right columns; 100% and 125%).
- Clicking in the page margin still clears the selection and toolbar. Do not expand the line hit area into the margin: only intervene in Chromium's selection start when the pointer lands within 0–8px of the left edge of the line box.

## Changes
- `PdfView.tsx`: Record plain left-button pointerdown points that fall within 8px of the start of a line; if the selection still has no text after several subsequent `pointermove` events (stuck at a caret boundary), use `setBaseAndExtent` to select from the pointerdown point to the current pointer position, then let Chromium continue extending it.
- Do not change `placeBar` or `keepEndInLayer`.

## Verification
- e2e: `pdf-embedded-fonts` has no dead spots across the #81 matrix (hydro-times-std L2/L6, hydro-2col L2/L7/R2/R7, dx 0/2/4/5/6/8, 100% and 125%); clicking 12px to the left of a line start still clears the selection and hides the toolbar.
- Real device: before/after screenshots for light and dark themes showing 0–8px line-start drag selection working; margin clicks still clear the selection.
