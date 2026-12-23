# fix(ui): Flip selection toolbar below when it would cover unselected body text

#81 item 1. No version bump. Line-start dead zones and dragging past document end will be handled in separate PRs.

## Behavior
- Still defaults to 8px above the first line of the selection.
- If that position would overlap unselected body text (most common when triple-clicking an entire line), moves to 8px below the last line of the selection instead.
- If flipping below would still overlap body text or go outside the viewport, shifts from the below candidate toward the selection until it no longer intersects unselected body text in 2D while staying inside the reader pane (overlapping the highlight band if necessary). When neither side has enough clearance, settles at the position inside the reader pane with the smallest intersection area against unselected body text. When no body rects are passed, the original "flip below only when space above is insufficient" behavior is unchanged.

## Changes
- Added optional `obstacles` to `placeBar`; `Reader.measure` passes in boxes from `.pdf-line` / `.block` that lie above or below the selection. Because adjacent line boxes often overlap by ~2–3px, `outsideBodyRects` uses an 8px tolerance to avoid discarding the next line as part of the same line.
- Region-selection toolbar calls are unchanged (no `obstacles` passed).

## Verification
- Unit: existing `placeBar` cases preserved; added cases for flipping below when covering body text above, distant body text having no effect, body text below having no effect, clamping when flipping below would exceed the viewport, shifting toward the selection when flipping below still overlaps body text, and vertically overlapping but horizontally disjoint body text not triggering a flip; `outsideBodyRects` discards boxes in the same vertical range as the selection.
- E2E: in `pdf-embedded-fonts`, triple-clicking a mid-paragraph body line (`hydro-serif` "uncertainty of depth…") places the toolbar without covering either the next paragraph ("During the last decade…") or the line above the selection; triple-clicking line 1 keeps the toolbar above.
