# 2026-11-10 Line-Start 0–8px Dead Zone

#81 Priority 2: Pressing and dragging within 0–8px of the start of a line should start a text selection. Branched `feat/line-start-dead-zone` from `main` `a73c479` (with #82 merged). Does not mix in toolbar changes or dragging past end-of-text.

Root cause: when pressing on a subpixel caret boundary at a character edge (e.g., ~5px into a line), Chromium drag-selection may only move the caret without creating a selection. #78 only required no more dead spots than `main` at the time, so the matrix still had failures at `dx=2/5`.

Approach: record the caret only when the press lands within 0–8px of the left edge of a line's glyph box; on `pointermove`, if the selection still has no text and the pointer has moved away from the press caret, call `setBaseAndExtent` to select from the press point to the pointer. Presses in the page margin are not recorded to avoid expanding the hit zone into the margin.

Local verification (Linux/Xvfb): `typecheck` passed; vitest 211 passed, desktop `test:main` 804 passed; `pdf-embedded-fonts` e2e 7/7 passed (including the new matrix and margin click-to-clear selection).
