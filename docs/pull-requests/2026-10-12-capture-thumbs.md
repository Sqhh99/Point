# ③ Follow-up: Capture Thumbnails (point-capture:// Protocol)

Based on #36 (`feat/capture`), merged into `feat/capture`. Version remains 0.1.1.

## What Was Done
- **Read-only protocol `point-capture://<sha>`** (`src/main/capture.ts`):
  - Calls `registerSchemesAsPrivileged` before `ready`, with privileges limited to `{ standard: true, secure: true }`, without enabling `supportFetchAPI`, `corsEnabled`, or `bypassCSP`.
  - Calls `bindCaptureProtocol(win.webContents)` whenever a window is created, registering `protocol.handle` on that window's own session.
  - Resolves the workspace via `workspaceForSession(session)`: because protocol requests do not expose `webContents`, lookup is done by session. If the session has at least one bound, non-destroyed window, it returns the current workspace; otherwise it treats no workspace as active. Multi-window partitioning is not implemented in this version—when added later, only this single function needs to change.
  - Handler `captureResponse(root, url)`:
    - Extracts the sha solely from `new URL(url).hostname` and passes it to `assertCaptureSha` for validation; paths are constructed only via `capturePath` and never built directly from the URL.
    - `pathname` must be `/`, and `search`, `hash`, port, and userinfo must all be empty; the raw URL must also be strictly `point-capture://<sha>/`. Standard schemes normalize the host to lowercase, so uppercase shas are rejected at this step as well.
    - Reads files directly via `readCapture` from #36: the realpath of the captures directory must stay within the workspace; files are first verified with `lstat` to be regular files, then opened with `O_NOFOLLOW` (`O_RDONLY` on Windows), and `dev`/`ino` from `fstat` must match `lstat`. Symlinks, directories, capture directories pointing outside the workspace, files swapped mid-read, missing workspaces, missing files, and non-GET requests all return 404.
    - On success, returns `Content-Type: image/png` and `Cache-Control: private, max-age=31536000, immutable` (captures are content-addressed and immutable).
- **CSP**: Added `img-src 'self' point-capture:` to the HTML meta tag. Neither `data:` nor `file:` was added. Nothing in `main` sets CSP via response headers, and tests lock down this behavior.
- **UI** (per the UI Designer's spec, using only existing CSS variables):
  - Replaced the previous text "Screenshot attached (W×H)" above the input box with a 48px-tall thumbnail with a 4px border radius and a `×` remove button in the top-right corner.
  - Replaced the previous "[Screenshot]" text inside chat bubbles (generated in `QuoteCard` in `AIPanel.tsx`) with an image, max width 240px. The sha was already stored in `meta.request.image`.
  - Clicking an image in a chat bubble opens a lightbox overlay (`--panel` background), which closes on Esc or clicking anywhere.
  - When a screenshot is unavailable (returns 404), a same-sized placeholder box is rendered in place: `--surface-2` background, 1px `--border` outline, centered 12px `--muted` text "Screenshot unavailable". Since `--surface` does not exist in the current variables, the closest match `--surface-2` was used. The placeholder above the input box stays 48px tall with `×` still functional; the placeholder inside a bubble has a max width of 240px, is not clickable, and does not open the lightbox.

## Testing
- Added `test/main/capture-protocol.test.ts`:
  - Valid sha returns 200; verifies `Content-Type`, `Cache-Control`, and image bytes, and confirms the canonical URL's `pathname` is `/`.
  - All 19 invalid URL variants return 404: uppercase, wrong length, `../`, encoded `../`, encoded `/`, extra path segments, `/..`, query string, empty query, hash, `/?`, `/#`, `//`, port, userinfo, `.png` suffix, empty host, etc.
  - Missing file, other schemes, no workspace, another workspace, symlinks, and directories all return 404.
  - Registered privileges are strictly `standard` + `secure`.
  - Unbound or destroyed `webContents` cannot resolve a workspace; POST requests return 404.
  - CSP: `img-src` is strictly `'self' point-capture:` with no `data:`, `file:`, `blob:`, or `*`; `main` does not set CSP headers.
- Merged #39 (protocol and CSP tests added by the Tester). The test case for "captures directory symlinked outside workspace" that was previously marked `it.fails` is now a normal passing test.
- Added an e2e case for "Screenshot unavailable": stubs Region Select and ask in `main` to return a sha that does not exist on disk. Both the input area and chat bubble show the placeholder box, and clicking the bubble does not open the lightbox.
- Extended e2e (in the existing Region Select test case, where the bubble image and the thumbnail above the input box are both visible when capturing): after Region Select, the thumbnail is visible at 48px height with `naturalWidth>0`; `×` removes it; after re-selecting and sending, the bubble image loads with width ≤ 240; clicking opens the lightbox, and both Esc and clicking close it; in the renderer, URLs with extra paths, query strings, or nonexistent shas all fail to load.
- `lint` and `typecheck` exited with code 0. core: 143 passed; main: 511 passed, 4 skipped; e2e: 12 passed, 1 skipped (the existing test for unavailable system encryption on Linux).

## Screenshots
![Screenshot in chat bubble and thumbnail above input box](https://raw.githubusercontent.com/Sqhh99/Point/41cf68d7590400377b819235e0e5b0fa5e4068d0/docs/assets/pr/2026-10-12-capture-thumbs.png)
![Lightbox view](https://raw.githubusercontent.com/Sqhh99/Point/41cf68d7590400377b819235e0e5b0fa5e4068d0/docs/assets/pr/2026-10-12-capture-lightbox.png)
