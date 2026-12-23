# 2026-10-21 Model Selector Popover (fix/model-select-popover)

- Branched from `main` `ab41e6b` (#74).
- Replaced native `<select>` with an upward-opening listbox per the UI Designer's spec; changed the unconfigured "Go to Settings" action to a 32px button.
- Capability icon: when `vision` is `true` in the list, renders an eye SVG colored with `--muted`, aligned horizontally with the option/trigger text.
- Width: set `container-type: inline-size` on `.model-bar` and `max-width: 100cqi` on the popover so it does not overflow the chat panel.
- E2E uses `data-value` / `role=option` instead of `selectOption` and `option` queries; `modelOptionCount` presses Esc at the end to close the popover so "Go to Settings" does not collide with "Settings" in the library footer.
