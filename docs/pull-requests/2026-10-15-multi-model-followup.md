# fix(multi-model): settings:changed, model in tasks:run, and model-notice

## Summary
Fixes three contracts that failed during real-device testing of #55: broadcast settings updates after saving to refresh ModelBar/status bar; include the active model and reasoning effort in the ask IPC call; deliver fallback notices for unavailable models via `model-notice` and show each only once.

## Motivation
Post-merge testing on a real build revealed that ModelBar only fetched the model list when `conversationId` changed, leaving the status bar/dropdown out of sync after changing models in Settings; `AIPanel.run()` dropped model/effort; and notices from `resolveAsk` were not forwarded to the UI.

## Key Changes
- IPC: `settings:changed` + `TaskEvent["model-notice"]`
- main: broadcast after saving; emit notice on stream; write conversation model/effort on the first question
- renderer: ModelBar/App subscribe; `run()` forwards the selected model/effort; display notice once

## Test Plan
- [x] Unit tests for multi-model followup
- [x] e2e docs-and-model (ModelBar / first question / notice)
- [ ] All six CI checks green
