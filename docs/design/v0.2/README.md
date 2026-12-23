# Point v0.2 Design Mockup

![mockup](mockup.png) · Source file `mockup.html` (open directly in a browser)

## Specification (Single Unified Set)
- Use only existing color variables in `renderer/style.css`; do not introduce new color values. The only accent color is `--accent`.
- Typography: UI `--ui-font` 13px; reading pane and AI responses `--read-font` (document body 16/1.85, conversation 14/1.75).
- Spacing 4/8/12/16/24; border radius 8px (small controls 6px, paper page 4px); dividers `--line` 1px, no drop shadows to separate columns.

## Layout
| Region | Dimensions | Content |
|---|---|---|
| Title bar | 36px, `--panel` | Left: workspace name + "Open ▾" (Workspace / Single file); center: current filename; right: Windows 46×36 window buttons. On macOS, leave 78px on the left for traffic lights and do not draw window buttons. Entire bar is draggable; buttons are `no-drag`. |
| Left sidebar | 240px, collapsible (`⌘\`) | Three groups: Files / AI Notes / Marks; group headers 11px uppercase with letter spacing. |
| Reading pane | Flexible | 40px toolbar (page number, zoom, ⬚ Region Select, ⋯ including Export); paper page max-width 720px, centered. |
| Chat panel | 400px, resizable 320–640 | 40px breadcrumb + branch tree button; message stream; input box. |
| Status bar | 24px | Current model, vision support status, save status. |

## Interactions
- **Text selection**: 120ms after mouse release, a floating bar appears 8px above the selection (flips below if there is not enough room at the top) with buttons "Ask AI · Mark · Explain". When selecting inside an AI response, the buttons change to "Follow-up branch · Mark".
- **Region Select**: `⌘⇧S` / `Ctrl+Shift+S` or toolbar button; crosshair cursor, 1.5px dashed `--accent` box, `Esc` to cancel; releasing opens the same floating bar. Disabled/grayed out when the model does not support vision, with tooltip "Current model does not support images".
- **Marks**: Each item in the left sidebar = checkbox + text or 36×24 thumbnail + page number; clicking jumps back to the source (`Viewer.locate`). Checking items enables the bottom "Ask Together (n)" button.
- **Branches**: Spans in a response that have spawned branches get a thin `--accent` underline (4px offset); a chip "⑂ n branches" at the end of the response opens them on click. Every level of the breadcrumb is clickable; "Branch Tree" opens a 320px popover showing an indented tree with the current node highlighted.
- **AI Notes**: Markdown opens in the reading pane with the same typography as imported documents; export is only in the ⋯ menu.
- Dark mode reuses existing dark variables with no separate design.

## Regenerate and Sibling Responses (Added 2026-10-12)
- The hover action "Regenerate" at the bottom of a response adds a new sibling response without overwriting the previous one.
- When multiple responses exist at the same position, a switcher `‹ 2/3 ›` appears at the bottom-left of the response: 12px `--muted`, 20×20 arrow buttons with 6px border radius and `--hover` on hover; arrows at either end are grayed out. Shortcuts: `⌥←/⌥→` (Windows `Alt+←/→`).
- Shows the latest response by default; switching replaces only that response and the content below it, syncing the breadcrumb, with a 150ms fade-in (no animation under `prefers-reduced-motion`).
- The "⑂ n branches" chip counts only branches belonging to the currently displayed response.

## Empty State (No Workspace or File Open)

- Centered in the reading pane, max-width 360px, vertically centered slightly upward (shifted up 8%).
- At the top, a 48px Point mark (`build/icon.png`) at 0.9 opacity.
- Heading "Open a workspace, or read a file directly", 16px, `--fg`; subtitle line below "Supports PDF, DOCX, XLSX, Markdown", 13px, `--muted`.
- Two buttons side by side, 12px gap, 32px height, 6px border radius:
  - "Open Workspace": primary button, `--accent` fill, white text, shortcut `⌘O` / `Ctrl+O`.
  - "Open File": secondary button, 1px `--border` outline, `--fg` text, shortcut `⌘⇧O` / `Ctrl+Shift+O`.
  - Shortcuts are displayed below the buttons in 12px `--muted`.
- When recent items exist, list up to 5 "Recent" entries 24px below the buttons; each row is 28px tall with a file-type icon on the left, `--muted` path on the right, and `--hover` background on hover.
- Supports dragging files or folders directly into the reading pane: while dragging over, the entire reading pane displays a 2px dashed `--accent` border and "Drop to open".
- In the empty state, the left sidebar shows only compact versions of the same two buttons (icon + text, 28px height) instead of an empty tree.
