# Work Log: E2E Tests for docx, xlsx Reading and Model Settings

Date: 2026-10-15 | Branch: `test/e2e-docs-model-switch` → `main` | Baseline: `5900d7f`
Related Record: `docs/work-logs/2026-10-15-e2e-docs-model-switch.md`

## Context
- Prior investigation showed that existing e2e tests only covered Markdown, PDF, and CSV, with no real `.docx` or `.xlsx` files and no cases for switching providers or models.

## What Changed
- Added `apps/desktop/e2e/docs-and-model.spec.ts` with 6 test cases, including 1 `test.fail()`. Only tests were modified; no product code was touched.
- **A. Real Documents** (using `POINT_FAKE_LLM=1`):
  - Import a real `.docx` (generated with core's `makeDocx`): the heading and two body paragraphs appear in the center column, and the document appears in the document list.
  - Import a real two-sheet `.xlsx` (generated with SheetJS): cell contents from both worksheets are visible in the center column.
  - Assertions use text and role locators only (`getByText`, `getByRole`), independent of tags, structure, or CSS classes.
  - Worksheet switching: the reader currently renders all worksheets sequentially with no switch control. If a tab or button named "City" is present, the test clicks it; otherwise it records "no switch control" in an annotation. Either way, values from the second worksheet must be visible.
  - **Compatibility after switching to pdfjs canvas or a table grid**: text assertions will continue to work in a table grid; if switched to a canvas, text will no longer be in the DOM and `.docx` / PDF text assertions will need an alternative approach.
- **B. Model Settings** (without `POINT_FAKE_LLM`, which pins the status bar to `fake`; tests only save and display settings without calling any model):
  - Switch sequentially across OpenAI GPT / `gpt-4o`, Zhipu GLM / `glm-4-plus`, and DeepSeek / `deepseek-reasoner`; after saving each and returning to reading, the status bar shows the new model, the hover tooltip reads "Provider · Model", and the vision indicator updates with the model.
  - After restarting the app, the selection persists, the settings form shows the matching provider and model, and other providers retain their respective last-selected models.
  - API Key: when system encryption is available, saving succeeds, the input clears with a saved indicator, "Test Connection" is enabled, and no plaintext key appears in the settings file. When system encryption is unavailable (Linux container), the key is not saved; instead the test asserts a visible rejection notice on the page and that "Test Connection" is disabled. The test records which path ran in an annotation.
- **Screenshots**: existing e2e tests already write screenshots to `test-results/`. The new tests follow the same convention, writing `docs-docx.png`, `docs-xlsx.png`, and `settings-openai.png`. CI only uploads `test-results/` on failure, so these screenshots are not archived as artifacts when passing.
- Because the xlsx library is not a dependency of the desktop app, the test loads it from `packages/core` via `createRequire` without modifying any `package.json`.

## Issue Found (Product Bug, Marked with `test.fail()`)
- After saving a model, the status bar does not update immediately and only changes after leaving the settings page.
- Location: `apps/desktop/src/renderer/App.tsx:97` (re-reads the current model only after leaving the settings page). While the settings page displays "Saved", the status bar still shows the old model.
- Confirmed: removing `test.fail()` causes the test to fail with `Expected: "gpt-4.1"`, `Received: "deepseek-chat"`.

## Change Type
- [x] Tests, documentation, CI, or build only

## Version Number
- No version bump

## How to Test
- [x] `pnpm lint`
- [x] `pnpm typecheck`
- [x] Locally (Linux, xvfb) ran `pnpm exec playwright test e2e/docs-and-model.spec.ts`: 6 tests, 5 passed, 1 expected failure; the API Key test took the "system encryption unavailable" path.
- [ ] Full `pnpm test` and `pnpm e2e`: defer to CI, results below.

## Checklist
- No changes to product code, version number, or workflows.

## AI Declaration
- The tests and this document were written by AI (Tester).
