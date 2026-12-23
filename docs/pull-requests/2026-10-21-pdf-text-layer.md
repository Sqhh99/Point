# fix(pdf): Align text layer selection with rendered glyphs

v0.2.2 batch (small per-issue PRs): Issue 6, PDF text selection misaligned with glyphs. Version number unchanged.

## Root Cause
1. **Font resolution used a different `lang`** (primary cause). pdf.js sizes each span by first measuring the text width on a hidden canvas, then stretching the span proportionally via `scaleX`. That canvas uses the PDF's `/Lang` (empty when unset), whereas the text layer `div` inherited the app's `<html lang="zh-CN">`. On Windows, Chromium resolves `serif` / `sans-serif` based on language into Chinese fonts like SimSun / Microsoft YaHei, whose Latin glyph widths differ from the Times / Arial used during measurement. As a result, spans became wider than the glyphs, overlapping and getting clipped—exactly what appeared at 125% in the screenshot.
   - `--scale-factor` itself was correct (equal to `viewport.scale`); I verified it at both 100% and 125%.
2. **Only part of pdf.js's official text layer CSS was copied**. Rules such as `text-align: initial`, `text-size-adjust: none`, `forced-color-adjust: none`, `overflow: clip`, `markedContent`, and `endOfContent` were missing, as was `.hiddenCanvasElement`.
   - Without `.hiddenCanvasElement`, the measurement canvas appended by pdf.js to `<body>` took up inline layout space, making the entire window vertically scrollable by about 18px. This is also likely the cause of Issue 1 (top titlebar clipped), which will get a separate PR for dedicated protection.

## Fix
- **Consistent `lang`**: fetch `page.getTextContent()` first and set the text layer container's `lang` to `content.lang ?? ""`, matching pdf.js's measurement canvas exactly, before handing it to `TextLayer` to render.
- **Complete official styles**: fill out the `.textLayer` rules from pdf.js 4.10's `pdf_viewer.css`, and add `.hiddenCanvasElement { display: none }`. Also explicitly reset inherited properties that affect text width (font weight, letter spacing, word spacing, text indent). All colors use design tokens.
- **Omitted rules**: did not include the selection pseudo-element rules from the official stylesheet. #44 established that selections must keep the system default highlight, and the related tests remain unchanged.

## Screenshots (commit `98a2439`, all three lines selected)
100%:

![](https://raw.githubusercontent.com/Sqhh99/Point/98a2439c6b775bf1dd6f7f8f16f626129e7f1242/docs/assets/pr/2026-10-21-pdf-selection-100.png)

125%:

![](https://raw.githubusercontent.com/Sqhh99/Point/98a2439c6b775bf1dd6f7f8f16f626129e7f1242/docs/assets/pr/2026-10-21-pdf-selection-125.png)

Dark 100%:

![](https://raw.githubusercontent.com/Sqhh99/Point/98a2439c6b775bf1dd6f7f8f16f626129e7f1242/docs/assets/pr/2026-10-21-pdf-selection-100-dark.png)

Dark 125%:

![](https://raw.githubusercontent.com/Sqhh99/Point/98a2439c6b775bf1dd6f7f8f16f626129e7f1242/docs/assets/pr/2026-10-21-pdf-selection-125-dark.png)

## Test Plan
- [x] Added e2e `pdf-text-layer.spec.ts` using three long lines in Times-Roman, verifying at both 100% and 125%:
  - The text layer's `lang` is empty and does not inherit `zh-CN`;
  - Left and right edges of every span are within 3px × scale of the canvas ink;
  - Selecting all in the text layer copies the exact three original lines;
  - The window itself is not scrollable (`scrollHeight - clientHeight ≤ 0`).
- [x] Added an optional font parameter to the `makePdf` fixture, defaulting to Helvetica so existing callers are unaffected.
- [x] Locally under xvfb: all 34 e2e tests passed; `test:main` 746 passed (14 skipped, same as `main`); `core` 197 passed; typecheck and lint clean; `pnpm install --frozen-lockfile` passed (lockfile untouched).
- [ ] All 6 CI checks green (Windows e2e will actually exercise the SimSun / Microsoft YaHei code path)
- Note: this environment is Linux, where fontconfig does not switch fonts by `lang`, so the overlap in the screenshot cannot be reproduced locally and is guarded by the invariants above. Behavior on Windows relies on CI Windows e2e and verification on a real machine.
