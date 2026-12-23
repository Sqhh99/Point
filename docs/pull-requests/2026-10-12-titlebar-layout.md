# PR: feat(ui): Custom Titlebar and Three-Column Layout (①)

- **Date:** 2026-10-12 / **Branch:** `feat/titlebar-layout` → `main` / **Base commit:** `c1eccea` / **Related record:** [Work Log](../work-logs/2026-10-12-titlebar-layout.md)

## Context
Addresses the user feedback items for "custom titlebar, refined layout, unified style". This PR is part ① of this milestone's split, implemented according to `docs/design/v0.2/`.

## What Changed
- Window: macOS uses `hiddenInset`, preserving native traffic light buttons with a 78px left inset; Windows uses `frame:false` with custom-drawn 46×36 minimize, maximize/restore, and close buttons. Maximized state is pushed from main to the UI.
- 36px titlebar: workspace name and "Open ▾" (Workspace / Import File) on the left, current filename centered. The full bar is draggable, with button regions marked `no-drag`; double-clicking the titlebar on Windows toggles maximize/restore.
- The `window:action` IPC accepts only the allowlisted `minimize`, `toggleMaximize`, and `close` actions; any other value throws immediately in main without executing.
- Three-column layout: chat panel defaults to 400px, resizable between 320px and 640px with width persisted in `localStorage`; `⌘\` or `Ctrl+\` collapses and expands the left sidebar.
- Colors use only existing variables in `style.css`; close button hover uses `--danger`.

## Change Type
- [ ] Bug fix
- [x] New feature
- [ ] Performance or refactoring (no behavior change)
- [ ] Docs, CI, or build only

## Version
No bump. The version for this round was already bumped to `0.1.1` in #16.

## How Tested
- [x] `pnpm lint` and `pnpm typecheck` pass
- [x] `pnpm test` passes (core 91, main 77; added `window-ipc.test.ts`: allowlisted actions, maximize toggle, rejection of invalid values such as `setBounds`, `__proto__`, empty values, and objects)
- [x] e2e passes (Linux xvfb, 10 passed, 1 skipped); added titlebar test case verifying 36px height, presence of Windows buttons, and rejection of invalid actions
- [ ] CI on both platforms: pending this PR's CI run

## Checklist
- [x] Screenshot attached for UI changes

![Titlebar (Windows/Linux style)](../assets/pr/titlebar-win.png)

## Known Limitations
The 24px status bar from the design (current model, vision support, save status) is deferred to ③ because vision support depends on ③'s `capabilities.vision`. The left sidebar's three groups (Files / AI Notes / Marks) are deferred to ② and ④.
