# 2026-10-21 Title Bar Clipped (Issue 1)

- Branch `fix/titlebar-clip`, created from `main`; merged `main` (`94e4906`) after #62 was merged, without rebasing.
- Investigation:
  - Window options (`frame:false` / `hiddenInset`), `.titlebar` height, and `.shell` grid layout were all normal.
  - Diagnostics in #63 found an inline `CANVAS.hiddenCanvasElement` at the end of `body` after opening a PDF, allowing the document to scroll an extra 18px. In the screenshot, only the lower half of the title bar was visible, matching this magnitude.
  - The root cause was that the shell relied on `body` not overflowing, while `body` itself was scrollable.
- Fix: `html, body { overflow:hidden }`, `#app { position:fixed; inset:0 }`. `overflow:hidden` alone is not enough because `scrollIntoView` and directly setting `scrollTop` can still scroll an `overflow:hidden` viewport, so `fixed` is needed to pin the shell.
- Verification: Added an e2e test. Ran it first without the CSS fix and it failed (top -418); after adding the fix it passed; full e2e suite passed (35/35).
