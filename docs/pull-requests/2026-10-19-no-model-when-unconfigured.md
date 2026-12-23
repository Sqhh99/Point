# fix(models): Do Not Show Default DeepSeek Model When API Key Is Unconfigured

## Summary
When no API Key had been saved, the model bar above the input box and the status bar still displayed the default DeepSeek model even though it was unusable. This PR changes the behavior: when unconfigured, no models are listed; the model bar shows read-only "No model configured" and "Go to Settings"; the status bar shows "Not configured"; and asking is rejected before sending any request with a clear reason. Once a key is saved (reusing #56's `settings:changed` broadcast), models for that API appear immediately.

## Root Cause
`listModels()` in `settings.ts` returned all presets for the current provider regardless of whether a key existed, merely marking each item's `configured` as false; because the default provider is deepseek, ModelBar fell back to `models[0]` when no configured model existed, and the status bar directly rendered `view().active.model`. As a result, "DeepSeek Flash" appeared even without a key.

## Key Changes
- main `settings.ts`: added `configuredOf` (current provider has `encKey` or e2e fake model); `models:list` returns `{ configured: false, models: [] }` when unconfigured; added `configured` to `SettingsView`. The key itself never appears in any return value.
- main `tasks-ipc.ts`: checks before the first DB write; when unconfigured, throws "No model configured: please enter an API Key in Settings first" without creating a conversation, writing a message, or sending a request. Legacy model names in existing conversations still go through the existing `resolveAsk` fallback logic.
- renderer: when unconfigured, ModelBar shows only the text "No model configured" and the text link "Go to Settings" (no dropdown arrow, no DeepSeek name); the status bar shows "Not configured"; AIPanel renders this rejection as "No model configured" plus "Go to Settings", and the notice disappears automatically after saving a key.
- style: `.model-empty` uses `--muted`; selected dropdown item uses existing `--surface-2`. Uses design tokens only, with no broader color scheme changes.

## Screenshots (commit `6459107`)
Unconfigured, model bar:

![Unconfigured model bar](https://raw.githubusercontent.com/Sqhh99/Point/64591079a33a215b24ece2951944008b06ed1601/docs/assets/pr/2026-10-19-unconfigured-modelbar.png)

Unconfigured, Settings page (status bar shows "Not configured", question rejected):

![Unconfigured Settings page](https://raw.githubusercontent.com/Sqhh99/Point/64591079a33a215b24ece2951944008b06ed1601/docs/assets/pr/2026-10-19-unconfigured-settings.png)

After saving key, Settings page (status bar immediately shows deepseek-flash):

![Configured Settings page](https://raw.githubusercontent.com/Sqhh99/Point/64591079a33a215b24ece2951944008b06ed1601/docs/assets/pr/2026-10-19-configured-settings.png)

After saving key, model bar lists only models for the current API:

![Configured model bar](https://raw.githubusercontent.com/Sqhh99/Point/64591079a33a215b24ece2951944008b06ed1601/docs/assets/pr/2026-10-19-configured-modelbar.png)

## Test Plan
- [x] Unit tests `multi-model.test.ts`: when unconfigured, `models:list` is empty and `configured=false`; with a key, models are listed and `view()` contains no key; when unconfigured, `tasks:run` is rejected with 0 conversations and 0 messages
- [x] e2e `docs-and-model.spec.ts`: without a key, no selectable models and no DeepSeek name appear, status bar shows "Not configured", asking is rejected with nothing written; after saving a key, models for that API appear immediately
- [x] No existing assertions were relaxed. Each provider save in the "Model Settings" suite now includes a dummy key because having no key now means unconfigured; cases that depend on saving a key skip when system encryption is unavailable (available on both macOS and Windows in CI)
- [x] Local real build: ran built app under xvfb + gnome-keyring with a real DeepSeek key from an env var, asked a question and received "Received"; neither the renderer nor userData JSON contains any plaintext key
- [ ] All six CI checks green

Does not change version number, tag, or release.
