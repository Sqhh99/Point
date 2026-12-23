# 2026-11-06 Flip Selection Toolbar Below

#81 Priority 1: Flip the selection toolbar below the last selected line when it would cover body text outside the selection. Branched `feat/toolbar-flip-below` from `main` `0f3c8c8` (v0.2.3). The line-start 0–8px dead zone is out of scope for this PR.

2026-11-09: Re-verification of #82 `4014f20` FAILED—after flipping 8px below, the toolbar still overlapped the next paragraph by about 13px. Changed clamping to find the nearest position within the viewport that does not obscure any obstacle.

Four architectural steps: 2D intersection; translate from the below-selection candidate toward the selection; if the gap is too small, pick the position with minimum intersection area while staying inside the reader pane. Region Select is unchanged.

`outsideBodyRects` slack 2 -> 8: adjacent `.pdf-line` line boxes overlap by ~2.5px (at 125%), so the old tolerance filtered out the next line, causing the flipped toolbar to still cover body text.
