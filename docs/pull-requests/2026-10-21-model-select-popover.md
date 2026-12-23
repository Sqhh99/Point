# fix(ui): Replace model selector with upward dark popover (checkmark, Go to Settings button)

v0.2.2 batch, issue (f). No version bump.

## Issue
The model selector above the chat input was still a native system `<select>`: it could not open upward, could not consistently match dark mode, truncated long model IDs, and "Go to Settings" in the unconfigured state was just a gray text link.

## Fix
- **Custom listbox** (native `<select>` forbidden): trigger shows "current model name + ▾", clickable across the full element, height ≥ 32px; supports ↑↓ / Enter / Esc.
- **Popover opens upward** (bottom edge flush with trigger top edge): background `--bg-elevated`, 1px `--border`, border-radius 8, subtle shadow; `min-width: max(220px, trigger width)`, width expands to fit the longest item without exceeding its column (`100cqi`); `max-height: 280px` with overflow scrolling.
- **Options**: row height ≥ 32, horizontal padding 12px; checkmark ✓ (`--accent`) on the right of the active item; hover `--hover`; unconfigured-key items styled with `--text-disabled` and disabled.
- **Capability icon**: models with `vision === true` retain the small eye icon in both the trigger and options (matching the mute icon color), not removed.
- **"Go to Settings"**: dedicated full-width button (height ≥ 32) below a divider at the bottom of the list; clicking closes the popover and opens Settings. The unconfigured empty state also uses this button instead of a text link.

## Screenshots (commit `1cba81f9e4fdece130a9654f9806f177779e4677`)
Open popover (light):

![](https://raw.githubusercontent.com/Sqhh99/Point/1cba81f9e4fdece130a9654f9806f177779e4677/docs/assets/pr/2026-10-21-model-select-popover.png)

Open popover (dark):

![](https://raw.githubusercontent.com/Sqhh99/Point/1cba81f9e4fdece130a9654f9806f177779e4677/docs/assets/pr/2026-10-21-model-select-popover-dark.png)

Selected item checkmark + trigger:

![](https://raw.githubusercontent.com/Sqhh99/Point/1cba81f9e4fdece130a9654f9806f177779e4677/docs/assets/pr/2026-10-21-model-select-trigger.png)

## Test Plan
- [x] Migrated all e2e tests in `docs-and-model.spec.ts` to the listbox API (`pickModelBar` / `modelOptionCount`); 20 passed
- [x] Option text remains plain model ID (no "Vision" / "Reasoning" tags); vision-capable items include the capability icon
- [x] All 45 e2e tests passed; `test:main` 782; typecheck / lint passed
- [x] `pnpm install --frozen-lockfile`
- [ ] All six CI checks green
