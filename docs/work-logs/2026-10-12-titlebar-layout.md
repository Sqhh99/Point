# Work Log: ① Custom Title Bar and Three-Column Layout

- **Date:** 2026-10-12 / **Author:** Feature Implementer / **PR:** [Record](../pull-requests/2026-10-12-titlebar-layout.md)

## What Was Done
- Added `main/window-ipc.ts`: `titleBarOptions(platform)` supplies platform-specific window parameters, `applyWindowAction` executes allowlisted actions only, and `watchMaximized` pushes maximized state updates.
- Added `WINDOW_ACTIONS` and `isWindowAction` in `shared/ipc.ts`; preload exposes `window.action` and `window.onMaximized`.
- Added `renderer/TitleBar.tsx`, updated the outer layout of `App.tsx` to a title bar plus three columns, made the chat panel resizable by dragging, and added `⌘\` to collapse the left column.

## Decisions
- Allowlist validation lives in main, never trusting whatever the renderer sends; the action map uses `Record<WindowAction, …>` so adding a new action enforces implementing it at the type level.
- Deferred the status bar to ③, because the "whether vision is supported" indicator it needs to display will only be introduced in ③.

## Verification
lint and typecheck passed; core 91 and main 77 tests passed; on Linux, e2e had 10 passed and 1 skipped; screenshots are in the PR record.

## Post-Review Fixes
- Clamp the chat panel width read at startup to 320–640px, falling back to 400 for non-numeric values.
- Extracted width clamping and the collapse-left-column shortcut into pure functions `clampChatWidth` and `isToggleLibraryKey` in `renderer/layout.ts`, and added `layout.test.ts`.
- Per the UI Designer's rule: `isToggleLibraryKey(e, platform)` only matches `⌘\` on macOS and `Ctrl+\` on other platforms, and ignores held-down key repeats (`e.repeat`).
- `clampChatWidth` accepts decimal numbers only; hexadecimal, binary, or octal forms such as `"0x200"` are treated as invalid and fall back to 400px.
