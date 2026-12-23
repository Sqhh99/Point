# 2026-10-19 #59 Follow-up: Vision, Branch Selection, Error Messages, and Send Button Disabling

## Background
The Tester re-tested v0.2.0 and #59 with a real API key and found issues 1, 2, and 5; additionally, the send button was not disabled when unconfigured, "Go to Settings" looked like plain text, and the e2e system encryption check silently skipped. #59 was already merged (`85d7abc`), so these are handled on a new branch.

## Decisions
- Vision checks only `ModelSpec.vision`. Main uses the model resolved by `resolveAsk`, and the frontend uses the same field returned by `models:list`. The fake e2e model keeps the `POINT_FAKE_VISION=0` test switch, which can only disable vision capability and never enable it.
- Moved `assertVisionAllowed` to run after `resolveAsk` and before `captureImage` and the first database write.
- Branch selection: compute the offset in rendered text on `.markdown` using `Range`, then align back to the source text by matching non-whitespace characters as a subsequence one by one. If alignment fails or the span is abnormal, hide the Follow-up branch button.
- Error messages parse only OpenAI-compatible `error.message` (and `message`), never echoing the raw response body.
- System encryption check: must be available in CI or the test fails; allowed to skip locally. On local Linux, `keystore-preload` can be used with `gnome-keyring` to run the full save-key flow. Note: inside `dbus-run-session`, run `--replace --unlock` first and `eval` its output, otherwise a gcr unlock prompt pops up and hangs.

## Verification
See the PR record. Local e2e 30/30. On a real machine with a real key, asking a question returned "Received"; an invalid key showed only 401 plus the vendor message, and the key did not appear in any output.

## Round 2 (Tester Pre-Verification Failed on `5488286` + Review Hold)
- **D1/D2**: Removed greedy alignment and the length cap in favor of an mdast visible-character offset map (`core/rendered-map.ts`). The renderer walks DOM text nodes character by character to collect visible text before the selection and within the selection (skipping mermaid buttons and SVGs). Non-whitespace characters must match the table one by one, otherwise return `null`. Both display and sending use `selection.toString()`, with the source slice serving only as an anchor. Breadcrumbs and the branch menu show the branched question's `meta.request.selection`.
- **Vision source**: Added `askSpec`. Preset IDs look up the capability table; the currently saved custom ID uses the user's declaration; any other unknown ID returns `undefined` for the caller to fall back. `update()` and `load()` no longer reset unknown IDs back to the default model.
- **D4**: Split hint copy into "preset / custom" variants in `shared/vision-text.ts`, shared between frontend and backend.
- **D5**: `AIPanel` lifts ModelBar's selection (name and vision capability) to `App` via `onPick`, which both the status bar and the Region Select button read. ModelBar selects `models:list.defaultModel` (the model saved in Settings) by default, so existing status bar assertions require no changes; `"fake"` in `smoke` was updated to the actually selected `deepseek-flash`.
- **Colors**: `--accent` is unchanged; hover and focus are derived from accent with `color-mix`; the four new variables are also defined for dark mode.

## Round 3 (System Architect Ruling: Out-of-Table IDs on Preset Services)
- Locations flagged in review: `settings.ts:43`, `67-71`, `130-131`, `174-185`, and `tasks-ipc.ts:142-146`.
- Criterion: `customEndpoint` = normalized Base URL (trailing slash stripped, lowercased) differs from the preset URL. Out-of-table IDs count as custom models only on custom endpoints, and the user's vision declaration is read only there.
- Out-of-table IDs on preset endpoints:
  - `load` preserves the value on disk so `listModels` can emit a notice.
  - `modelOf` performs unified fallback; `view`, `resolveProvider`, and `defaultModel` all go through it.
  - `update` stores `defaultModel` directly.
  - `activeModelId` still returns the saved original value so `resolveAsk` falls back through `askSpec` and emits `model-notice`.
  - Notice copy remains unchanged from #56: `Previous model is unavailable; switched to ${defaultModel}` (briefly changed to a version without the model name, then reverted).
- The `vision` flag saved on the preset path is still persisted (not deleted, to avoid breaking existing `visionOverride` assertions), but is never read.
- UI: placed the toast notice below ModelBar with a "Got it" button; dismissed records are keyed by `conversation#settings generation`; removed the duplicate notice inside ModelBar; added `--bg-muted` (alias for `--surface-2`).
- Verification: `test:main` 746 passed, e2e 33 passed (local keyring, 0 skipped), typecheck and lint clean.
- Addendum: dark-theme `--accent-hover` now mixes with `white` (light theme still mixes with `black`).
