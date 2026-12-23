# 2026-10-15 Multi-Model + Reasoning Effort (feat/multi-model)

## Scope
- `ModelSpec` / `ProviderConfig` / data-driven `EffortLevel.writes` (Cherry Studio style, no vendor `if/else` in adapters)
- Migration 004: nullable `conversations.model` / `effort` columns (idempotent)
- Migrated DeepSeek / OpenAI / GLM presets in settings to `ModelSpec`; `safeStorage` keys untouched
- Above the chat: model dropdown for the current provider only + reasoning-effort segments declared by that model; provider switching remains in Settings
- `tasks:run` hard-rejects unsupported effort with zero writes; omits `temperature` when reasoning is enabled
- Base URL requires `https` only (`http` allowed for `localhost`); requests use `redirect: manual` and reject cross-host redirects
- Status bar: refreshes immediately after Settings shows "Saved" (`onSaved` → `refreshModel`); converted #52's `test.fail` to a regular assertion

## Reasoning Effort Verified Against Official Docs (Unverified Models Use `efforts=[]`)
| Model | efforts |
|---|---|
| `deepseek-flash` / `deepseek-v4-pro` | Off / Low / High / Max (can be turned off; `thinking.type` + `reasoning_effort`) |
| `glm-5.3` / `5.3-flash` | Low / High / Max (cannot be turned off) |
| `glm-5.2` | Off / High / Max |
| `glm-5.1`/`5`/`5-turbo`/`4.6`/`4.5` | Off / On |
| `gpt-6-astra` / `gpt-6.1-sol` | Low / Medium / High / Very High / Max (no `none`) |
| Other legacy OpenAI/GLM presets | `[]` |

Legacy name mapping: `deepseek-chat` → flash + Off; `deepseek-reasoner` → flash + High; unknown name → default model + notice.

## Testing
lint/typecheck 0; core 186 + main 725; e2e 23 (including immediate status bar refresh, model-bar scoped to current provider, and effort switching).
