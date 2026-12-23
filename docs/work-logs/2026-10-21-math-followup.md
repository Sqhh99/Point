# 2026-10-21 Math Formula and Heading Typography Follow-up (fix/math-followup)

- Branched from `main` `02fa3ad` (after #63 was merged).
- **Currency**: initially tried escaping `$` before parsing, but review requested not mutating the raw string, so switched to a post-parse `mdast` transform.
  - Invalid `inlineMath` nodes are converted to `text` nodes whose value is the original source slice, keeping `position` unchanged.
  - Only handles single `$`; `$$…$$` and spans rewritten from `\(…\)` are skipped. Detection rule: skip if the source slice starts with `$$`.
- **Fonts**: Vite inlines assets smaller than 4KB by default, turning `KaTeX_Size1–4` and similar fonts into `data:font/woff2`, which CSP blocks. `assetsInlineLimit` now returns `false` for fonts and `undefined` for other assets to fall back to defaults.
  - The build output contains 12 `KaTeX_Size` font files, and the CSS contains no `data:` fonts.
- **`\dfrac`**: macro passed only for inline math. `<annotation>` still preserves the original TeX, so branch selection and copied TeX remain unchanged. All branch tests from #62 pass.
- **E2E**: initially compared block formula height against "normal line × 1.8", which was flaky because block `\dfrac` is only about 36px tall. Changed to compare against the `katex-html` height of an inline fraction (× 1.3).
- **Color**: existing `--danger` values already meet ≥ 4.5:1 contrast in both themes; values were left unchanged and only tests were added.
- Screenshots correspond to commit `b776f6c`.
