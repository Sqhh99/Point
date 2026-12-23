# 2026-10-15 multi-model followup

## Background
After #55 (multi-model) was merged, verification on a real build failed (main `f5110fb`). The Architect specified three contracts, which this branch implements one by one.

## Changes

### 1. `settings:changed` Broadcast
- main: after `settings:update` / `settings:setKey` succeeds, broadcast `settings:changed` via `BrowserWindow.getAllWindows()`.
- preload: `settings.onChanged(cb)`.
- ModelBar: subscribe on mount instead of refreshing `models:list` only on `conversationId` changes.
- App status bar: subscribe to the same event and call `refreshModel()` (keeping Settings `onSaved` as a same-window fallback).

### 2. Carry model/effort in `tasks:run`
- `AIPanel.run()` (previously ~300–315) writes `pickModel` / `pickEffort` into `TaskRequest`; the same applies to follow-up branches and regenerate.
- Existing conversation: ModelBar `pick` immediately calls `conversations.setModel`.
- First question: right after `createConversation`, call `setConversationModel(ask.model, ask.effort)` to match the resolved values of this run.

### 3. resolveAsk notice → `model-notice`
- Added `{ type: "model-notice"; message }` to `TaskEvent`.
- Stream emits it once before deltas; AIPanel displays `task-model-notice` and clears it on the next ask; can be dismissed manually.
- The fake LLM path still resolves model/reasoning effort and notice for e2e testing.

## Testing
- Unit tests: broadcast, persisting first-question selection, `model-notice` event.
- e2e: status bar / ModelBar refresh after saving settings; first-question memory; renderer receives `model-notice`.
