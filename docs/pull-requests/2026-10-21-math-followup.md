# fix(chat): Formula and heading typography follow-up

v0.2.2 batch, follow-up to #62 (formula rendering). No version bump.

## Issues and Fixes
1. **Prices treated as formulas**: `Price $5 and $10 are both fine.` (in the Chinese test string) was rendered as a formula.
   - Added a post-parse mdast transform following Pandoc rules: for single-`$` inline math, if the opening `$` is followed by whitespace, or the closing `$` is preceded by whitespace or immediately followed by a digit, it is not treated as a formula.
   - Non-formula nodes are converted to text nodes whose value is the original source slice, keeping `position` unchanged.
   - No string rewriting or escaping before parsing.
   - `rendered-map` and the renderer share this exact check, so follow-up anchors on price text match the source text exactly.
2. **Formula font size**: `.katex` in chat is 1.05em of body text (KaTeX default is 1.21em). Formulas inside headings are 1em.
3. **Heading font sizes**:
   - h1 18px/600, margin 20px 0 8px;
   - h2 16px/600, margin 16px 0 6px;
   - h3 15px/600;
   - The first heading has no top margin (reusing `.markdown > :first-child`).
4. **No font inlining**: the renderer's `build.assetsInlineLimit` never inlines .woff/.woff2/.ttf/.otf/.eot files (`apps/desktop/vite-assets.ts`).
   - Reason: small fonts (such as `KaTeX_Size*`) were previously inlined as `data:` URIs and blocked by CSP (`default-src 'self'`), causing `\bigg` to render incorrectly.
   - CSP remains unchanged.
5. **Inline `\dfrac`**: applies the KaTeX macro `{"\\dfrac": "\\frac"}` only when `displayMode: false` (inline formulas and formulas in headings), so inline fractions no longer inflate line height.
   - `\dfrac` in block formulas is unchanged.
   - Saved message text, LaTeX source in `rendered-map`, and TeX annotations remain `\dfrac`.
6. **Block formula container**:
   - `margin: 12px 0`, no left/right margin, full body width;
   - `padding-block: 4px`;
   - Horizontal scrollbar height 6px with transparent track;
   - Thumb `color-mix(in srgb, currentColor 20%, transparent)`, 35% on hover, border-radius 3px.
   - No hardcoded colors; works in both light and dark themes.
7. **Error formula color**: uses `var(--danger)`; no value changes needed. Contrast ratios:

   | Theme | --danger | --bg | --panel | --bg-elevated |
   | --- | --- | --- | --- | --- |
   | Light | #cf222e | 5.13:1 | 4.74:1 | 5.36:1 |
   | Dark | #ff6b6b | 6.20:1 | 5.72:1 | 5.16:1 |

   All ≥ 4.5:1, locked in by unit tests.

## Screenshots (commit `b776f6c`)
Light:

![](https://raw.githubusercontent.com/Sqhh99/Point/b776f6c6aa20996b2a92c239344d244e39d56bc6/docs/assets/pr/2026-10-21-math-followup.png)

Dark:

![](https://raw.githubusercontent.com/Sqhh99/Point/b776f6c6aa20996b2a92c239344d244e39d56bc6/docs/assets/pr/2026-10-21-math-followup-dark.png)

## Test Plan
- [x] 208 core vitest tests. Added "Pandoc dollar rule" to `rendered-map.test.ts`:
  - Price line contains no formula; visible text equals source text;
  - Selecting "$5 and $10" (in the Chinese test string) yields anchor `{start:3,end:11}`, with `quote` matching the source slice;
  - Various whitespace and trailing-digit cases;
  - `$$x$$`, `\(y\)`, and block `$$` still render as formulas;
  - Content inside code is unaffected.

  3 of these failed before the fix.
- [x] desktop `test:main`.
  - Added 3 tests in `math-render.test.ts`: inline `\dfrac` produces the same output as `\frac` (except annotation, which stays `\dfrac`); block formulas are unaffected; prices are not rendered as math. 2 failed before the fix.
  - Added `chat-typography.test.ts`: KaTeX font size, headings, block container and scrollbar, `--danger` contrast ≥ 4.5:1 (both themes, three backgrounds), and `assetsInlineLimit`.
  - `fork-sibling-extra` timed out once under full load; rerun individually passed 23/23, unrelated to this PR.
- [x] All 36 e2e tests passed (local xvfb + keyring). Added `TYPO-PROBE` test case:
  - Price line is plain text with no `.katex`;
  - Inline formula font size ratio 1.05±0.01, inside headings 1±0.01;
  - Computed font size, weight, and margins for h1/h2;
  - Line height difference between a line containing an inline fraction and a normal line ≤ 4px; block `\dfrac` height > 1.3× inline fraction height;
  - Block container margin, padding, and width equal to body width; long formulas are scrollable with a 6px scrollbar;
  - Error text color equals `--danger`;
  - No `data:` fonts, `KaTeX_Size` fonts are loaded, and no CSP errors in console.
- [x] Local `pnpm install --frozen-lockfile` passed (pnpm 10.34.6), lockfile unchanged
- [ ] All six CI checks green
