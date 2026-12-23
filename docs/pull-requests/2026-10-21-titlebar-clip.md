# fix(window): Prevent titlebar from being pushed out of the window

v0.2.2 batch (small per-issue PRs): Issue 1, top titlebar clipped. Version number unchanged.

## Root Cause
What got clipped in the screenshot was the top of the entire app shell, not a problem with the titlebar's own height or styling. The window uses `frame: false` on Windows / Linux and `hiddenInset` on macOS, without `titleBarOverlay`. The titlebar is fixed at 36px, and `.shell` uses `grid-template-rows: 36px 1fr 24px; height: 100%`; none of those had issues.

The problem was that **`<body>` was a scrollable document**:
- Any node appended to `body` increases the document height. Measured after opening a PDF, pdf.js's measurement canvas added about 18px of scroll height to `document.scrollingElement` (#63 will fix its styling).
- Once the document becomes scrollable, calling `scrollIntoView` inside the reader (jumping pages, locating marks) also scrolls the viewport, pushing the entire shell upward and clipping the top of the titlebar.
- On `main`, using e2e to increase `body` height and scroll the viewport resulted in a titlebar `top` of **-418px**.

## Fix
- `html, body { overflow: hidden }`.
- `#app { position: fixed; inset: 0 }`: pins the shell to the viewport so even if the viewport is scrolled programmatically, the fixed element does not move.
- This keeps the titlebar at `y = 0` regardless of what third-party libraries append to `body` or who calls `scrollIntoView`. The change is CSS-only and applies to both Windows and macOS.

## Screenshots (commit `020c14e`)
Light mode:

![](https://raw.githubusercontent.com/Sqhh99/Point/020c14e972e50e0ac36b10a6ee4708f97c4d4b34/docs/assets/pr/2026-10-21-titlebar-light.png)

Dark mode:

![](https://raw.githubusercontent.com/Sqhh99/Point/020c14e972e50e0ac36b10a6ee4708f97c4d4b34/docs/assets/pr/2026-10-21-titlebar-dark.png)

## Test Plan
- [x] Added e2e `titlebar.spec.ts`. After opening a 6-page PDF, checks three states in sequence:
  1. Immediately after opening;
  2. After appending a 400px node to `body` and scrolling the viewport to 500;
  3. After calling `scrollIntoView` on page 6 and page 1.

  At each step, asserts that titlebar `top = 0`, height is 36, and `.shell`'s top and bottom edges flush with the viewport. This test fails on `main` (`top = -418`) and passes after the fix.
- [x] Locally all 35 e2e tests passed (xvfb + keyring, none skipped); `test:main` 752 passed (14 skipped, same as `main`); typecheck and lint clean; `pnpm install --frozen-lockfile` passed.
- [ ] All 6 CI checks green
- Note: this environment is Linux, so it cannot reproduce on a real Windows window. The fix targets the platform-independent root cause (a scrollable document), and Windows and macOS e2e will run the same test in CI. No evidence was found for the hypothesis that frameless windows overflow bounds when maximized on Windows, so window parameters were left unchanged.
