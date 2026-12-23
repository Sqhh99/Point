## What Was Done
Added a model dropdown and reasoning effort segmented control for the **current provider** above the chat input box; migrated DeepSeek / OpenAI / GLM in Settings to data-driven `ModelSpec` definitions (API keys remain in safeStorage).

![Model bar and reasoning effort](https://raw.githubusercontent.com/Sqhh99/Point/fef9cc244622d2369f9061e5699e37872009df9c/docs/assets/pr/2026-10-15-multi-model.png)

- Migration 004: conversations can remember `model` / `effort` (nullable = use default)
- DeepSeek legacy name mapping: `deepseek-chat`→flash + reasoning off, `deepseek-reasoner`→flash + high; unknown names fall back to default with a notice
- Effort options follow official provider docs (controls are hidden for unverified models); request bodies omit `temperature` when reasoning is enabled
- `tasks:run` hard-rejects unsupported effort values with zero writes
- Base URL allows https only (http allowed for localhost) and does not follow cross-host redirects
- **Status bar refreshes immediately on "Saved"** (no longer waits until leaving Settings); converted #52's `test.fail` into a normal assertion

## Testing
lint / typecheck exited 0; unit 725+186; build exited 0; e2e 23 passed.

## Gaps
UI configuration entry for custom OpenAI-compatible endpoints is not built yet (interfaces are already reserved as "a second CONFIG using the same adapter"); Point does not use tool calls, and DeepSeek's returned `reasoning_content` is not wired up yet.
