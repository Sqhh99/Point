# 2026-10-21 Model Display Name (fix/model-display-name)

- Branched from `main` `9857aa1`, later merged `main` `2da2ede`.
- Audited every place that displays a model name:
  - ModelBar dropdown: displayed `label` plus "· Vision" / "· Thinking"—this was the only place that needed changing;
  - Status bar: displays `model.model`, which is already the id;
  - Fallback notice `modelFallbackNotice`: displays `defaultModel`'s id;
  - Model input on the settings page: `datalist` values are ids.
- Only changed the display; the `label` field is retained in the model table and not removed.
- Screenshots correspond to commit `b9cf2fd`.
