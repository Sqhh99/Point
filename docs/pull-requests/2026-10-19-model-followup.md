# fix(models): Determine Vision by Actual Per-Request Model, Follow-up Branches by On-Screen Text, Show Provider Error Message Only, Disable Send When Unconfigured, Sync Status Bar with ModelBar

Follow-up PR to #59 (v0.2.1). Does not change version number, tag, or release.

## Fixes
### 1. Vision Capability Source (High)
- Rule: only check the modelId resolved for the current `tasks:run` call. Preset modelIds look up the capability table (`ModelSpec.vision`); user-saved custom modelIds use the user's declaration. Frontend and main read from the same source: frontend reads `vision` per model from `models:list`, and main uses the spec resolved by `resolveAsk`. Neither `providerFor().vision` nor the default model in Settings is used anymore.
- main checks before the first write. Sending an image to v4-pro—even bypassing the UI directly via IPC—is rejected with 0 conversations and 0 messages written.
- Settings page:
  - For preset models, hide the checkbox row and replace it with a read-only line "Vision: Supported / Not supported" sourced from `ModelSpec.vision`.
  - For custom models, show the checkbox "Declare this model supports Vision" with helper text "Declared by you; the app will follow this setting." When checked, both frontend and backend honor it.
- Handling out-of-list model IDs (Architect decision):
  - **Custom OpenAI-compatible endpoints** (Base URL changed to a non-preset address): keep out-of-list or free-form IDs, and determine capabilities from the user's declaration.
  - **Preset providers** (DeepSeek / OpenAI / Zhipu, with a preset Base URL; trailing slashes and letter casing do not count as different): out-of-list IDs are never treated as custom models. Known legacy names map as before (deepseek-chat / deepseek-reasoner → deepseek-flash). Other IDs fall back to the provider's `defaultModel` and show the same notice as #56: "Previous model is unavailable; switched to {defaultModel}". The preset path never reads the user's Vision declaration.
  - Covered areas:
    - Loading settings: `load` does not rewrite disk; `modelOf` applies fallback on read.
    - Saving settings: `update` persists `defaultModel` when given an out-of-list ID.
    - `models:list`: restores the notice and omits the out-of-list ID.
    - `resolveAsk`: both request-body IDs and conversation-stored IDs fall back and emit `model-notice`; outbound provider requests always carry `defaultModel`.
    - `specOf` / `askSpec`: only custom endpoints construct a custom spec.
  - Settings page: when an out-of-list ID is entered on a preset provider, hide the checkbox and display a read-only line "Preset providers only support models in the list; saving will switch to {defaultModel}", with the Vision line reflecting `defaultModel`.
- "Images not supported" prompt:
  - Preset models suggest switching to a model that supports Vision.
  - Only custom models mention "Declare this model supports Vision".
### Fallback Notice Display (UI Designer)
- Shown as a subtle notice below ModelBar, reusing the existing `.model-notice` (neither a modal nor a toast). Background uses `--bg-muted` (newly added as an alias for `--surface-2` in both themes, introducing no new color values), text uses `--text-secondary`, and the "Got it" link on the right uses `--accent` (hover and focus styles match "Go to Settings").
- Two sources: the notice from `models:list` and `model-notice` from the current question. The old span inside ModelBar was removed to prevent showing the notice twice.
- Shown once per conversation: clicking "Got it" suppresses it for the rest of that conversation, and a new conversation created by the first question inherits that dismissal. Switching to a new conversation or reconfiguring (`settings:changed`) allows it to appear again.
- Notice wording stays identical to #56; copy changes will wait for the v0.3.0 zh-CN string table.
### 2. Follow-up Branches (Medium-High)
- The text displayed on screen for a selection is used as both the displayed text and the sent text: drafts, quote cards, breadcrumbs, branch menus, and the `selection` sent to the model all use this text.
- Source text spans (`start`, `end`, source slice) are retained strictly as positioning anchors for `spanMatches` and same-span grouping.
- Positioning mechanism: `@point/core/rendered-map` builds a "visible character → source offset" table from mdast. It maps only values of `text`, `inlineCode`, and `code` nodes; for links, only link text is mapped—URLs and syntax markers never enter the table. Non-whitespace characters in the selection are matched position by position; if any character fails to match, it returns `null` (does not open a branch) and never returns a misaligned slice. The old greedy matcher and length cap have been removed.
### 5. Key Error Messages (Low)
Display only the HTTP status code plus the provider's `error.message`, no longer raw JSON.
### Status Bar Follows ModelBar (D5)
- The status bar displays the model currently selected in ModelBar along with its Vision capability. Data shares the same source as Vision checks: AIPanel lifts the selected model to App, and both the status bar and the Region Select button read from it.
- Still displays "Not configured" when unconfigured.
- ModelBar's default selection is the model saved in Settings.
### Disable Send When Unconfigured
The send button is disabled using `--text-disabled` with no popup alert. Main's pre-write rejection remains as a safeguard.
### Design Tokens
- `--accent` remains blue `#2f6feb`, unchanged.
- `--accent-hover`: light `color-mix(in srgb, var(--accent) 85%, black)`, dark `color-mix(in srgb, var(--accent) 85%, white)` (lightens on hover in dark mode).
- `--focus-ring`: `color-mix(in srgb, var(--accent) 40%, transparent)`.
- `--text-secondary`: light `#6B6860`; dark mixed from dark theme's `--muted` and `--text`.
- `--text-disabled`: light `#A8A49A`, dark `rgb(255 255 255 / 0.35)`.
- All four variables above are defined for both light and dark themes. Electron 32 (Chromium 128) supports `color-mix`, verified via computed styles.
### E2E System Encryption Checks
All 5 locations updated to assert `encryptionAvailable === true` when `process.env.CI` is truthy, failing CI if unmet; skipping is allowed only in local runs. Local Linux runs can set `POINT_E2E_KEYRING=1` to use gnome-keyring via `e2e/keystore-preload.cjs`.

## Screenshots (commit `845841d`)
Unconfigured, light (send button disabled, status bar displays "Not configured"):

![](https://raw.githubusercontent.com/Sqhh99/Point/845841dcc56e1405130319c5ce2a390961bf7441/docs/assets/pr/2026-10-19-followup-unconfigured-modelbar-status.png)

Unconfigured, "Go to Settings" focused (light):

![](https://raw.githubusercontent.com/Sqhh99/Point/845841dcc56e1405130319c5ce2a390961bf7441/docs/assets/pr/2026-10-19-followup-unconfigured-link-focus.png)

Unconfigured, dark:

![](https://raw.githubusercontent.com/Sqhh99/Point/845841dcc56e1405130319c5ce2a390961bf7441/docs/assets/pr/2026-10-19-followup-unconfigured-dark.png)

Unconfigured, dark, "Go to Settings" focused:

![](https://raw.githubusercontent.com/Sqhh99/Point/845841dcc56e1405130319c5ce2a390961bf7441/docs/assets/pr/2026-10-19-followup-unconfigured-dark-focus.png)

Configured, ModelBar selects flash:

![](https://raw.githubusercontent.com/Sqhh99/Point/845841dcc56e1405130319c5ce2a390961bf7441/docs/assets/pr/2026-10-19-followup-configured-modelbar-status.png)

Configured, ModelBar selects v4-pro (status bar follows, showing "Vision not supported"):

![](https://raw.githubusercontent.com/Sqhh99/Point/845841dcc56e1405130319c5ce2a390961bf7441/docs/assets/pr/2026-10-19-followup-configured-v4pro-status.png)

Settings page, preset model (read-only "Vision: Not supported"):

![](https://raw.githubusercontent.com/Sqhh99/Point/845841dcc56e1405130319c5ce2a390961bf7441/docs/assets/pr/2026-10-19-followup-settings-vision-preset.png)

Settings page, custom model on custom endpoint (checkbox "Declare this model supports Vision" and helper text):

![](https://raw.githubusercontent.com/Sqhh99/Point/845841dcc56e1405130319c5ce2a390961bf7441/docs/assets/pr/2026-10-19-followup-settings-vision-custom.png)

Settings page, out-of-list ID entered on preset provider (checkbox hidden, informs user that saving will switch to the default model):

![](https://raw.githubusercontent.com/Sqhh99/Point/845841dcc56e1405130319c5ce2a390961bf7441/docs/assets/pr/2026-10-19-followup-settings-vision-preset-unknown.png)

Preset fallback notice, light and dark:

![](https://raw.githubusercontent.com/Sqhh99/Point/845841dcc56e1405130319c5ce2a390961bf7441/docs/assets/pr/2026-10-19-followup-model-fallback-notice.png)

![](https://raw.githubusercontent.com/Sqhh99/Point/845841dcc56e1405130319c5ce2a390961bf7441/docs/assets/pr/2026-10-19-followup-model-fallback-notice-dark.png)

Key error (screenshot uses a deliberately invalid fake key):

![](https://raw.githubusercontent.com/Sqhh99/Point/845841dcc56e1405130319c5ce2a390961bf7441/docs/assets/pr/2026-10-19-followup-wrong-key-error.png)

## Test Plan
- [x] core vitest 197 tests
  - `rendered-map.test.ts`: three link cases ("b and c", "A b", spanning an extra-long link), bold, inline code, full formatted list item, picking the selected occurrence when the same text appears multiple times, returning `null` on mismatch, escapes and entities
  - 401 JSON error message contains no `{`
- [x] desktop test:main 746 tests (14 skipped, same as main)
  - `preset-fallback.test.ts` (new):
    - Preset deepseek endpoint saved with an out-of-list ID: `listModels` returns "Previous model is unavailable; switched to deepseek-flash"; `ask.model` is `deepseek-flash` when asking; stubbed fetch confirms the outbound request uses `model: deepseek-flash` and does not contain the out-of-list ID.
    - Out-of-list ID in request body, or conversation remembering a deleted model: falls back and notifies identically.
    - Out-of-list glm ID with `vision: true`: declaration is ignored.
    - Saving an out-of-list ID persists `defaultModel`; Base URLs differing only in trailing slash or casing still count as preset endpoints.
    - Legacy name mapping: no notice emitted.
    - Out-of-list ID on a custom endpoint: preserved, declaration honored, and sent as-is to the provider.
  - Preset models ignore user checkbox: flash still allows sending images even if unchecked; v4-pro still rejects even if checked, and the message does not mention "check".
  - Custom endpoint + custom model with Vision declared: image question succeeds and runs on `my-vl-1`.
  - Custom model undeclared or unchecked: rejected with 0 writes.
  - Bypassing UI in a fresh workspace to send v4-pro + image over IPC: rejected with 0 conversations and 0 messages.
- [x] e2e 33 tests all passed (local xvfb, `POINT_E2E_KEYRING=1`, none skipped)
  - Triple-clicking an entire formatted list item and partial selections across links: branch `selection` equals the text shown on screen (`innerText`), and anchor equals the source slice
  - Bold text selection
  - Vision row in Settings: preset model; out-of-list ID on preset provider (no checkbox, shows fallback hint); custom model on custom endpoint
  - Preset fallback notice: rendered below ModelBar with variable-driven colors, out-of-list ID omitted from ModelBar; clicking "Got it" hides it and suppresses it for further asks in the same conversation; reappears in a new conversation or after `settings:changed`; conversation remembers `deepseek-flash`
  - Settings set to flash while ModelBar selects v4-pro: status bar shows v4-pro and "Vision not supported", Region Select button disabled; sending after screenshot is rejected with 0 writes
- [x] Real device (real DeepSeek key passed only via env var)
  - Asked flash, received "Received"
  - Selected v4-pro; status bar shows v4-pro and "Vision not supported"
  - Invalid key shows only 401 plus provider message
  - Settings received by the renderer contain no key
- [ ] All six CI checks green
