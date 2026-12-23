# fix(model): Use real model IDs in vision errors and status bar tooltip, do not prefill model in unconfigured settings, chat h3 margins

v0.2.2 batch, defects reported by the Tester during #70 acceptance testing, plus a v0.2.1 regression pointed out by the Architect. No version bump.

## Issues and Fixes
1. **Vision error uses old display names** (medium): error text read "e.g., DeepSeek Flash, GPT-4o, GLM-4V Flash", inconsistent with the IDs in the dropdown and status bar.
   - `src/shared/vision-text.ts`: changed to `deepseek-flash`, `gpt-4o`, `glm-4v-flash`, listed in `VISION_EXAMPLE_IDS` and joined into the message with enumeration commas (U+3001).
   - Did not pull directly from the preset table: the renderer can only import core subpaths, and adding a new alias for three IDs is not worth it. Instead, a unit test checks that each of these three IDs exists in `PROVIDER_CONFIGS` with `vision: true`, so future preset renames will fail the test.
2. **Status bar tooltip hardcodes provider name** (low): custom endpoints also displayed "DeepSeek · mock-math".
   - Main's `listModels()` and `view().active` set `providerName` to `""` for custom endpoints (when Base URL has been modified); preset endpoints keep the provider name as before.
   - Added `modelTooltip` (`src/shared/model-name.ts`): formats as "providerName · id" when a provider name is present, and just `id` otherwise. `StatusBar` renders through it.
   - Choosing a preset ID (such as `deepseek-flash`) on a custom endpoint also omits "DeepSeek", since requests are not sent to DeepSeek.
3. **Settings page prefills model when unconfigured** (v0.2.1 regression): when no key is set, the form prefilled `deepseek-flash` and "Vision: Supported", making it look like a model was already selected. Updated per the UI Designer's empty-state spec:
   - Model input starts empty, placeholder "Enter the provider's model ID", color `var(--text-disabled)` (`.model-id::placeholder`); no concrete model name appears anywhere in the form.
   - Vision toggle defaults to off, with gray helper text underneath "Enable only when the model supports image input" (reusing `.hint`). Once a model ID is entered, preset models still show read-only "Vision: Supported / Unsupported", and custom models still show the declaration checkbox.
   - When the model ID is empty, a persistent small hint "Please enter a model ID first" appears below the field (`.hint` + `.model-id-hint`, color `var(--text-disabled)`), and hides once an ID is entered. Both the model input and "Save" link to this hint via `aria-describedby`.
   - "Save" uses `aria-disabled="true"` instead of native `disabled`: styled identically to disabled (`button:disabled, button[aria-disabled="true"]` share one rule: opacity 0.45, cursor default), with no hover highlight, yet still focusable and clickable. Clicking does not save and only moves focus to the model field. The hover tooltip "Please enter a model ID first" is kept as a supplement.
   - Pressing Enter inside form inputs (excluding during IME composition) likewise only moves focus to the model field. The page has no `<form>`, so nothing submits.
   - Model field suggestion list (`datalist`): lists the current provider's IDs only on preset endpoints (DeepSeek: `deepseek-flash`, `deepseek-v4-pro`). Custom endpoints list no IDs and render no `datalist` (previously custom endpoints also listed DeepSeek IDs; fixed together here). No default selection, so focusing the field does not auto-fill; Up/Down / Enter / Esc are handled by the native list and neither save nor leave the settings page.
   - Applies only when the provider **has no Key** (`settingsFormModel`: shows saved model when a Key exists, empty when no Key exists). Clearing the model and saving when already configured still falls back to the default model as before.
   - Note: "Save" also saves the API Key, so initial setup requires entering a model ID first before the Key can be saved. The flow itself was not changed.
4. **Chat h3 margins**: added `margin: 12px 0 4px` to `.markdown h3`. When a response starts with h3, top margin is 0 (reusing `.markdown > :first-child`). h1 20/8 and h2 16/6 remain unchanged.

**Unchanged**: values persisted in settings, legacy name mappings (`deepseek-chat` / `deepseek-reasoner`), `defaultModel` fallback (all 8 tests in `preset-fallback.test.ts` continue to pass); `--read-font` and `--ui-font` unchanged; CSP unchanged; no hardcoded colors.

## Screenshots (commit `fa23e4e`)
Chat h3 (first h3 has top margin 0, middle h3 has top 12 bottom 4). Light / Dark:

![](https://raw.githubusercontent.com/Sqhh99/Point/fa23e4e908e66be2acaa19fc74c4b57f70aac149/docs/assets/pr/2026-10-21-chat-h3-light.png)

![](https://raw.githubusercontent.com/Sqhh99/Point/fa23e4e908e66be2acaa19fc74c4b57f70aac149/docs/assets/pr/2026-10-21-chat-h3-dark.png)

Unconfigured settings page (commit `0184af6`: empty model, placeholder text, persistent "Please enter a model ID first" below field, vision toggle off, Save styled as disabled). Light / Dark:

![](https://raw.githubusercontent.com/Sqhh99/Point/0184af6fdfe7eaf1bd88bc2dafb53f397b103f25/docs/assets/pr/2026-10-21-unconfigured-form-light.png)

![](https://raw.githubusercontent.com/Sqhh99/Point/0184af6fdfe7eaf1bd88bc2dafb53f397b103f25/docs/assets/pr/2026-10-21-unconfigured-form-dark.png)

Status bar tooltip hardcodes provider name** (low): custom endpoints also displayed "DeepSeek · mock-math".
   - Main's `listModels()` and `view().active` set `providerName` to `""` for custom endpoints (when Base URL has been modified); preset endpoints keep the provider name as before.
   - Added `modelTooltip` (`src/shared/model-name.ts`): formats as "providerName · id" when a provider name is present, and just `id` otherwise. `StatusBar` renders through it.
   - Choosing a preset ID (such as `deepseek-flash`) on a custom endpoint also omits "DeepSeek", since requests are not sent to DeepSeek.
3. **Settings page prefills model when unconfigured** (v0.2.1 regression): when no key is set, the form prefilled `deepseek-flash` and "Vision: Supported", making it look like a model was already selected. Updated per the UI Designer's empty-state spec:
   - Model input starts empty, placeholder "Enter the provider's model ID", color `var(--text-disabled)` (`.model-id::placeholder`); no concrete model name appears anywhere in the form.
   - Vision toggle defaults to off, with gray helper text underneath "Enable only when the model supports image input" (reusing `.hint`). Once a model ID is entered, preset models still show read-only "Vision: Supported / Unsupported", and custom models still show the declaration checkbox.
   - When the model ID is empty, a persistent small hint "Please enter a model ID first" appears below the field (`.hint` + `.model-id-hint`, color `var(--text-disabled)`), and hides once an ID is entered. Both the model input and "Save" link to this hint via `aria-describedby`.
   - "Save" uses `aria-disabled="true"` instead of native `disabled`: styled identically to disabled (`button:disabled, button[aria-disabled="true"]` share one rule: opacity 0.45, cursor default), with no hover highlight, yet still focusable and clickable. Clicking does not save and only moves focus to the model field. The hover tooltip "Please enter a model ID first" is kept as a supplement.
   - Pressing Enter inside form inputs (excluding during IME composition) likewise only moves focus to the model field. The page has no `<form>`, so nothing submits.
   - Model field suggestion list (`datalist`): lists the current provider's IDs only on preset endpoints (DeepSeek: `deepseek-flash`, `deepseek-v4-pro`). Custom endpoints list no IDs and render no `datalist` (previously custom endpoints also listed DeepSeek IDs; fixed together here). No default selection, so focusing the field does not auto-fill; Up/Down / Enter / Esc are handled by the native list and neither save nor leave the settings page.
   - Applies only when the provider **has no Key** (`settingsFormModel`: shows saved model when a Key exists, empty when no Key exists). Clearing the model and saving when already configured still falls back to the default model as before.
   - Note: "Save" also saves the API Key, so initial setup requires entering a model ID first before the Key can be saved. The flow itself was not changed.
4. **Chat h3 margins**: added `margin: 12px 0 4px` to `.markdown h3`. When a response starts with h3, top margin is 0 (reusing `.markdown > :first-child`). h1 20/8 and h2 16/6 remain unchanged.

**Unchanged**: values persisted in settings, legacy name mappings (`deepseek-chat` / `deepseek-reasoner`), `defaultModel` fallback (all 8 tests in `preset-fallback.test.ts` continue to pass); `--read-font` and `--ui-font` unchanged; CSP unchanged; no hardcoded colors.

## Screenshots (commit `fa23e4e`)
Chat h3 (first h3 has top margin 0, middle h3 has top 12 bottom 4). Light / Dark:

![](https://raw.githubusercontent.com/Sqhh99/Point/fa23e4e908e66be2acaa19fc74c4b57f70aac149/docs/assets/pr/2026-10-21-chat-h3-light.png)

![](https://raw.githubusercontent.com/Sqhh99/Point/fa23e4e908e66be2acaa19fc74c4b57f70aac149/docs/assets/pr/2026-10-21-chat-h3-dark.png)

Unconfigured settings page (empty model, placeholder text, vision toggle off, Save unclickable). Light / Dark:

![](https://raw.githubusercontent.com/Sqhh99/Point/fa23e4e908e66be2acaa19fc74c4b57f70aac149/docs/assets/pr/2026-10-21-unconfigured-form-light.png)

![](https://raw.githubusercontent.com/Sqhh99/Point/fa23e4e908e66be2acaa19fc74c4b57f70aac149/docs/assets/pr/2026-10-21-unconfigured-form-dark.png)

Status bar tooltip (custom endpoint `mock-math`; commit `37bd300`, taken from macOS e2e screenshot in CI run 39620532494). Native tooltips cannot be captured, so the test temporarily printed the `title` attribute value on the left of the status bar ("Hover tooltip (title): mock-math") and removed it after taking the screenshot. Light / Dark:

![](https://raw.githubusercontent.com/Sqhh99/Point/37bd30062587ee2c3a2c679e839c147c7b3f9e39/docs/assets/pr/2026-10-21-status-tooltip-custom-light.png)

![](https://raw.githubusercontent.com/Sqhh99/Point/37bd30062587ee2c3a2c679e839c147c7b3f9e39/docs/assets/pr/2026-10-21-status-tooltip-custom-dark.png)

## Test Plan
- [x] Added `test/main/model-id-text.test.ts` (9 tests; 6 of the initial 7 failed before the fix, and the 2 added later for "hint line / aria-disabled" and "suggestion list" failed before their respective changes): error copy uses IDs, example IDs are all vision-capable presets, `modelTooltip`, `StatusBar` renders via it, custom endpoint `providerName` is empty while preset endpoint is `DeepSeek`, and unconfigured form is empty with Save unclickable.
- [x] `chat-typography.test.ts`: added `margin: 12px 0 4px` to the h3 rule (failed before the fix).
- [x] e2e `docs-and-model.spec.ts`:
  - "chat h3": computed styles of the two h3 headings in the `H3-PROBE` response are 15px/600, top 0 bottom 4, and 15px/600, top 12 bottom 4 respectively;
  - "no key" test adds empty-state assertions: model is empty, placeholder text, vision toggle unchecked, helper text, no model name in the form, placeholder color rule is `var(--text-disabled)`;
    - Hint line is visible, color equals `--text-disabled`, and both the model field and "Save" point `aria-describedby` to it; entering an ID hides the hint, clearing it brings it back;
    - "Save" has `aria-disabled="true"`, native `disabled` is false, opacity 0.45, cursor default, computed style unchanged before/after hover;
    - With an API Key filled in and model empty, clicking "Save" and pressing Enter in the Key field both set `document.activeElement` to the model field, no "Saved" message appears, and `settings.get()` remains unconfigured with no Key;
    - Suggestion list: DeepSeek lists only `deepseek-flash` and `deepseek-v4-pro`, OpenAI lists only `gpt-*`; focusing does not fill a value; pressing ↑↓↑ Enter Esc in the field stays on the settings page without saving; changing Base URL to a custom endpoint removes the `list` attribute from the input, leaves no `datalist` or DeepSeek IDs on the page, and pressing ↓ does not fill a value; switching back to a preset endpoint restores the list;
  - "custom endpoint": saves Base URL `http://127.0.0.1:9/v1` (mock, never requested) and `mock-math`, status bar `title` is `mock-math`; switching back to the preset endpoint yields `DeepSeek · deepseek-flash`. Requires system encryption, skipped locally and run on CI.
- [x] Local (after merging `main` `d00488d`): 208 core tests passed; `test:main` 781 passed, 14 skipped; e2e 36 passed, 6 skipped (no system encryption locally, so tests that save Keys are skipped); lint and typecheck passed.
- [x] Local `pnpm install --frozen-lockfile` passed (pnpm 10.34.6).
- [x] No API Keys in added content; endpoints are mock only.
- [x] CI run 39620532494 (`a01a864`) all six checks green, 39 e2e tests passed on both macOS and Windows
- [ ] All six CI checks green (final head)
