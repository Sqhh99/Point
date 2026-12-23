# Test: E2E for docx / xlsx Reading and Model Settings

Date: 2026-10-15 | Branch: `test/e2e-docs-model-switch` → `main` | Baseline: `5900d7f`
Related record: `docs/work-logs/2026-10-15-e2e-docs-model-switch.md`

## Context
- A prior audit showed existing e2e tests only covered Markdown, PDF, and CSV, with no real `.docx` or `.xlsx` files and no test cases for switching providers or models.

## What Changed
- Added `apps/desktop/e2e/docs-and-model.spec.ts` with 6 test cases, including 1 `test.fail()`. Only tests were changed; no product code was modified.
- **A. Real documents** (using `POINT_FAKE_LLM=1`):
  - Import a real `.docx` (generated with `makeDocx` from core): the heading and two body paragraphs appear in the center pane, and the document appears in the document list.
  - Import a real two-sheet `.xlsx` (generated with SheetJS): cell contents from both worksheets are visible in the center pane.
  - Assertions locate elements only by text and ARIA role (`getByText`, `getByRole`), without relying on tags, DOM structure, or classes.
  - Switching worksheets: the current reader lays out all worksheets sequentially without a switcher control. If a tab or button named "Cities" appears, the test clicks it; otherwise it records an annotation stating "no switcher control". In either case, values from the other worksheet must be visible.
  - **Compatibility after switching to pdfjs canvas or a table grid**: text assertions still hold in a table grid; if switched to a canvas where text is not in the DOM, text assertions for `.docx` and PDF will need a different approach.
- **B. Model settings** (without `POINT_FAKE_LLM`, since it pins the status bar to `fake`; the test only saves and displays settings without calling any model):
  - Sequentially switch to OpenAI GPT / gpt-4o, Zhipu GLM / glm-4-plus, and DeepSeek / deepseek-reasoner; after saving each and returning to the reader, the status bar displays the new model, the hover tooltip reads "Provider · Model", and the Vision badge updates with the model.
  - After restarting the app, the selection persists, the settings form shows the matching provider and model, and other providers retain their respective last-used models.
  - API Key: when system encryption is available, saving succeeds, the input clears with a "saved" hint, "Test Connection" becomes enabled, and no plaintext key appears in the settings file. When system encryption is unavailable (Linux container), the key is not saved; instead, the test asserts a visible refusal message on the page and that "Test Connection" is disabled. The test annotates which branch ran.
- **Screenshots**: existing e2e tests already write screenshots to `test-results/`. The new tests follow the same convention, writing `docs-docx.png`, `docs-xlsx.png`, and `settings-openai.png`. CI only uploads `test-results/` on failure, so these screenshots are not saved as artifacts on passing runs.
- Since the `xlsx` package is not a dependency of the desktop app, the test loads it from `packages/core` via `createRequire` without modifying any `package.json`.

## Issue Found (Product Bug, Marked with `test.fail()`)
- After saving a model, the status bar does not update immediately and only changes after leaving the Settings page.
- Location: `apps/desktop/src/renderer/App.tsx:97` (only re-fetches the active model upon leaving Settings). While Settings displays "Saved", the status bar still shows the old model.
- Verified: removing `test.fail()` causes the test to fail with `Expected: "gpt-4.1"`, `Received: "deepseek-chat"`.

## Change Type
- [x] Tests, documentation, CI, or build only

## Version
- No version bump

## How to Test
- [x] `pnpm lint`
- [x] `pnpm typecheck`
- [x] Local (Linux, xvfb) run of `pnpm exec playwright test e2e/docs-and-model.spec.ts`: 6 cases, 5 passed, 1 expected failure; the API Key test took the "system encryption unavailable" branch.
- [ ] Full `pnpm test` and `pnpm e2e`: defer to CI, results below.

## Checklist
- No changes to product code, version number, or workflows.

## AI Disclosure
- Tests and this document were written by AI (Tester).
