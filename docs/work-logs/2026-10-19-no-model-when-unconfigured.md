# 2026-10-19 Hide Model When Unconfigured

## Problem
When no API Key was configured, both the ModelBar and the status bar still displayed DeepSeek Flash. Asking a question would only fail afterward with an auth error, making the cause unclear.

## Diagnosis
- `listModels()` returned preset models regardless of whether an API Key existed; `configured` was only a flag.
- ModelBar and AIPanel defaulted to `models.find(configured) ?? models[0]`, falling back to DeepSeek.
- The status bar read `view().active.model`, which always had a value (the default provider is `deepseek`).

## Decisions
- Fix at the source: `models:list` returns an empty list when unconfigured and adds a `configured` field; the UI only renders what it receives.
- Keep `SettingsView.active` unchanged (both the settings form and existing unit tests depend on it), and add a separate `configured` boolean for the status bar to minimize changes.
- Place the rejection in `tasks:run` after all input validation and before the first database write, preserving existing validation error messages.
- Change the fallback target in `resolveAsk` from `view().active.model` to main's internal `activeModelId()`; the behavior is the same, just no longer read from the view.
- The e2e "Model Settings" suite previously asserted that the status bar showed a model name without an API Key—which was actually this bug. The first test case now asserts the unconfigured state; subsequent cases save with a dummy key (without sending requests), so existing assertions remain intact.

## Verification
- `pnpm typecheck`, `pnpm lint`, 186 core vitest tests, and 731 desktop `test:main` tests all passed.
- Local xvfb e2e: 23 passed, 5 skipped. Electron launched by Playwright on this machine only gets the `basic_text` backend, where OS encryption is unavailable, so tests requiring saving a key are skipped. CI on macOS and Windows has OS encryption and will run them.
- Live test: connected via CDP to the built artifact (xvfb + gnome-keyring, OS encryption available), with a real API key passed only via environment variable. When unconfigured, `models:list` had 0 items, the status bar showed "Unconfigured", and asking a question was rejected; after saving the key, the status bar immediately switched to `deepseek-flash`, the dropdown showed only DeepSeek Flash and V4 Pro, and a real query returned "Received". Neither the settings received by the renderer nor the JSON under `userData` contained the key.
