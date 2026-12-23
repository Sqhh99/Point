# fix(model): Show only real model ID in model dropdown

v0.2.2 batch, issue 4. No version bump.

## Issue
The model dropdown above the chat input showed names and capability tags like "DeepSeek Flash · Vision · Reasoning", making it unclear which actual model ID was being called.

## Fix
- Dropdown option text now shows only the model ID (e.g., `deepseek-flash`). Added `modelDisplayName` in `src/shared/model-name.ts` to unify display formatting.
- Removed "· Vision" and "· Reasoning":
  - Vision capability is still shown in the status bar ("Vision supported / Vision unsupported");
  - Reasoning effort still has its own control.
- Models without a configured API key still include "(Key not configured)". Styling for these models belongs to issue 3 and will be handled in a separate PR.
- The status bar and fallback notice already display the ID, so no change was needed.
- **Unchanged**: values persisted in settings, legacy name mappings (`deepseek-chat` / `deepseek-reasoner` → `deepseek-flash`), and `defaultModel` fallback. All 8 tests in `preset-fallback.test.ts` continue to pass.

## Screenshots (commit `b9cf2fd`; native select popup cannot be captured, so the test temporarily set `size=N` on the select to expand it)
Light:

![](https://raw.githubusercontent.com/Sqhh99/Point/b9cf2fd33434bf33bfb6dc0585be26c97b03fa10/docs/assets/pr/2026-10-21-model-names.png)

Dark:

![](https://raw.githubusercontent.com/Sqhh99/Point/b9cf2fd33434bf33bfb6dc0585be26c97b03fa10/docs/assets/pr/2026-10-21-model-names-dark.png)

## Test Plan
- [x] Added `test/main/model-display-name.test.ts`:
  - Every preset model's display name equals its ID, with no "Vision", "Reasoning", or "·";
  - `ModelBar` renders via `modelDisplayName` and no longer concatenates tags.

  1 test failed before the fix.
- [x] `preset-fallback.test.ts` 8/8 passed; `test:main` 754 passed (14 skipped)
- [x] e2e: dropdown option labels are `["deepseek-flash", "deepseek-v4-pro"]` in order, and each option's text equals its value. All e2e tests passed (local xvfb + keyring).
- [x] Local `pnpm install --frozen-lockfile` passed (pnpm 10.34.6)
- [ ] All six CI checks green
