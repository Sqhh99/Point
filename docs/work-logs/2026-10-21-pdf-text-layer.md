# 2026-10-21 PDF Text Layer Alignment (Issue 6)

- Branch `fix/pdf-text-layer`, starting from `main` `cbb8a90`.
- Diagnosis: wrote a temporary e2e test comparing each span's bounding box against canvas ink bounds (DSF 1 / 1.25, zoom 100% / 125%). On Linux, spans and ink differed by at most 1–2px and `--scale-factor` was correct, so the issue in the screenshots came from font resolution on Windows.
  - Read pdf.js 4.10 source: `TextLayer.#layout` measures widths using `#getCtx(this.#lang)` on a canvas with `canvas.lang = lang`, whereas spans inherit `html[lang=zh-CN]`. On Windows, Chromium resolves generic font families per language, so the two sides used different fonts and `scaleX` became distorted.
  - The same diagnosis also found that `CANVAS.hiddenCanvasElement` was appended to `body` as an inline element, allowing `document.scrollingElement` to scroll an extra 18px—matching the screenshot for Issue 1.
- Fix: set `lang` on the container, added the missing official CSS rules (excluding the selection pseudo-element rule, as #44's test forbids it from appearing in CSS), and added `.hiddenCanvasElement`.
- Tests: added e2e tests (ink alignment, `lang`, text copy, non-scrollable window). The first `test:main` run was caught by #44's "no `::selection` in CSS" assertion; removed that rule (and even avoided the word in comments), keeping the assertion intact.
- Risk: selected text appeared white in the screenshot, likely Windows' default selected-text color. Once `lang` is fixed, those glyphs align directly on top of the canvas glyphs instead of overlapping with an offset. If it still looks harsh, product will need to decide whether to relax #44's rule.
