# Work Log: Remaining Three Items of #81 (Toolbar Popup, End-of-Document Clamping, Release-End Anchoring)

- **Date:** 2026-11-17 to 2026-11-18
- **Branch:** `feat/selection-release-end` (branched off `main` at `460d2bd`, later merged `origin/main` `2a90488` / #85 via standard merge)
- **Author:** End-to-End Developer A
- **Related Records:** [PR Record](../pull-requests/2026-11-18-selection-release-end.md)

## 1. Request
Continue fixing the remaining three items of [#81](https://github.com/Sqhh99/Point/issues/81): showing the toolbar on mouse release over the AI Panel / `.col-resizer`; selection truncation or collapse when dragging past the end of the document; anchoring the toolbar at the Selection focus (release end / keyboard movement end). Bump `c` once for this fix round. Do not close #81 on partial completion, and do not close #79 as sharing the same root cause. Hold off on pushing to remote / opening a PR in this round.

## 2. Plan
1. Toolbar popup: document-level `mouseup` (armed only when pointerdown occurs inside the article).
2. End-of-document clamping: broaden `keepEndInLayer` so when the pointer is outside line boxes, it still clamps to the last / first reachable line even if focus remains inside `.pdf-text`.
3. Release-end anchoring: position by the focus line; first diagnose whether the keyboard test's "equidistant" failure is criterion collapse or a positioning bug, without relaxing assertions.
4. Merge latest main (#85), write records, and bump version to 0.2.4.

## 3. Changed Files
| File | Changes | Requirement Covered |
|------|---------|---------------------|
| `apps/desktop/src/renderer/Reader.tsx` | Toolbar popup: arm on pointerdown inside article, then measure on document mouseup. Anchoring: use the union of spans on the focus line as the vertical anchor and the full selection union for horizontal centering; set `preferBelow` when focus is in the lower half of the selection. Obstacles include body text outside the selection plus real lines on the inner side of focus. Keyboard: only document `keyup` triggers measure for an existing selection. See Sections 6–7. | Show toolbar on panel/resizer release; release-end / keyboard-end anchoring |
| `apps/desktop/src/renderer/viewers/PdfView.tsx` | `keepEndInLayer`: when the pointer is not over a line, no longer return early just because focus is still inside the layer; clamp to the line end of the last / first reachable line in that direction. | Dragging past the end of the document |
| `apps/desktop/src/renderer/layout.ts` | `rectAtCaret`: merge only fragments on the same mid-Y line. Add `preferBelow` to `placeBar` (prefer the slot below). | Anchoring fallback path |
| `apps/desktop/e2e/fixtures/pdf/long-90-lines.pdf`, etc. | Generated and checked in the 90-line PDF fixture. | End-of-document regression |
| `apps/desktop/e2e/pdf-embedded-fonts.spec.ts` | Regressions for toolbar popup, end-of-document clamping, and release-end anchoring. Keyboard section changed to native Shift+Right probe + programmatic reversed selection with keyup (component positioning only, not claiming cross-line keyboard navigation); oracle uses an independent span union, with distance assertions unrelaxed. | Behavioral tests |
| `apps/desktop/test/main/marks-followup.test.ts` | Unit tests for `rectAtCaret` and `placeBar`/`preferBelow`. | Unit tests |
| Root / `packages/core` / `apps/desktop` `package.json` | `0.2.3` → `0.2.4` | Bump `c` for this fix round |
| This work log and PR record | project-records | Records |

Left uncommitted and untouched: 6 unrelated deletions under `apps/desktop/build/*` in the workspace.

## 4. Verification
- Run (Linux / Xvfb `DISPLAY=:5`, locally built Electron 32.3.3, `POINT_FAKE_LLM=1`):
  - `pnpm --filter @point/desktop run typecheck` passed.
  - `pnpm --filter @point/desktop run test:main`: 809 passed, 14 skipped (including new `rectAtCaret` cases).
  - `pnpm --filter @point/desktop run build` passed.
  - 7/7 self-contained e2e cases passed: escaping article clamping, margin single-click clearing selection, triple-click avoidance, 0–8px matrix, AI Panel/resizer release popup, long-90 dragging past end of document to Line 90, upward/downward drag + keyboard focus-end anchoring. Keyboard distance assertions were not relaxed.
- Not run: among the earlier cases in the full serial `pdf-embedded-fonts` file, "selection tint striping" hit 0.011 > 0.005 for the first time locally (this round did not change selection painting; assertion was not relaxed, nor treated as acceptance for this fix). Windows / macOS CI and physical machines were not run in this round and cannot be reported as passing.

Keyboard "equidistant" conclusion: the old oracle/`rectAtCaret` merged a tall client rect spanning the whole block into the focus line, making focus and other collapse into the same box (`keyDist === keyToOther === 66.95`), so `toBeLessThan` was impossible to satisfy by construction; meanwhile the `.pdf-line` element box is not the glyph line, which had caused the triple-click first-line gap to shrink to ~2px. In addition, `Selection.modify("line")` cannot cross visual `.pdf-line` boundaries. After the fix, both ends are distinguishable and the toolbar sits next to the focus line. Evidence: `/workspace/evidence/pr81-selection-release-end/`.

## 5. Remaining Items
- Not yet pushed, no PR opened, not merged, not released.
- #81 must remain open until all three items are accepted; #79 (intermittent drag selection on Windows) stays separate and its root cause was not fixed in this round.
- Required Windows / macOS CI must run after opening the PR; neither platform is available locally.
- Whether the sticky reading toolbar and `placeBar` container should be mutually exclusive is still worth checking during review; unchanged in this round.

## 6. Subsequent Narrowing (Removing Global Keyboard Rewrite)
`8e8ab03` added a global `Shift+Arrow` `keydown` rewrite in `Reader.tsx` (`extendPdfLine` stepping to the adjacent full line, left/right calling `modify("character")` while ignoring Ctrl/Meta). This exceeded the scope of #81 release-end positioning, so a new commit in this round removed that rewrite, keeping only document `keyup` invoking `onSelectEnd` on an existing non-collapsed selection and still anchoring by Selection focus geometry.

Keyboard acceptance was updated to:
- Probe native `Shift+Right` (available within-line semantics). If the selection stays collapsed, record it as a pre-existing PDF text-layer keyboard limitation rather than inventing cross-line navigation in this PR.
- Set reversed/forward programmatic Selections across different real lines and dispatch document `keyup` as component positioning verification (without claiming real cross-line keyboard navigation passes). The oracle uses the span union of the `.pdf-line` containing focus/anchor, requiring the two lines' mid-Y to be distinguishable; distance assertions remain unrelaxed (closer, and ≤ 8+36+1).

Striping A/B (same Linux/Xvfb `DISPLAY=:5`, `--retries=0`, running that case once; no baseline changes, no committing asset deletions):
- Clean main standalone worktree `/workspace/Point-main-stripe-ab` @ `2a90488`: passed. Log: `/workspace/evidence/pr81-selection-release-end/ab-stripe/main-stripe.log`.
- Single full-file run on this branch: see the supplementary verification below.

## 7. Supplementary Verification for This Round
- `pnpm --filter @point/desktop run typecheck` passed.
- Core `vitest run`: 14 files, 211 passed.
- `test:main`: when this shell inherited `POINT_FAKE_LLM=1`, 13 model-preset cases failed (expected `deepseek-flash` but got `fake`), unrelated to selection changes. After `env -u POINT_FAKE_LLM`: 809 passed / 14 skipped before the placement fix; 811 passed / 14 skipped after this commit.
- Striping A/B (same Linux/Xvfb `DISPLAY=:5`, `--retries=0`, no baseline changes, no committing asset deletions); evidence and notes at `/workspace/evidence/pr81-selection-release-end/ab-stripe/AB-RESULT.md`:
  - Clean main worktree `/workspace/Point-main-stripe-ab` @ `2a90488` passed on first run. 125% tintedOfWordArea 0.631, 200% 0.773. Screenshot: toolbar positioned below the full selection.
  - After narrowing the keyboard rewrite and before the placement fix, a single full-file run on this branch failed: 125% `darker` 0.044 > 0.005 (0.59). Screenshot confirmed the toolbar overlapped selected body text above the focus last line. Root cause: release-end anchoring shrank `sel` to the focus line while still preferring the top slot, and obstacles only included body text outside the selection. This was a regression from this round, not baseline striping; 0.005 was not relaxed.
  - Fix: `preferBelow` (try below first when focus is in the lower half of the selection), horizontal centering using the full selection union, and adding real lines on the inner side of focus as obstacles. Re-ran the full file once: 10/10 passed. Striping at 125%/200% matched main (0.631 / 0.773). Screenshot `feature-prefer-below-125-linux.png` matched main, with the toolbar in the gap below the selection and not overlapping middle lines.
- That full-file run covered: striping, line-gap drag selection, 200% cross-paragraph screenshot, two-page two-column out-of-bounds clamping (cross-page), single-click/triple-click, 0–8px, AI Panel/resizer release, long-90 end-of-document, upward/downward drag at 100/125/150%, and programmatic focus-end (including reversed selection). Distance assertions were not relaxed.
- Not run: Windows / macOS CI and physical machines. Zoom was covered at 100/125/150% in the release-end case; no separate cross-page zoom matrix was run yet. #79 remains unfixed.

## 8. Fixes After Independent Review of PR #86 (run 44475431855)

Cross-checked B's report `/workspace/evidence/pr86-b-review/REVIEW.md` and the raw artifact bundle from CI run `44475431855` (Windows 200% cross-paragraph, macOS long-90), inspecting the failure evidence and current code before editing. Did not relax existing startsWith/endsWith / Line 03 start assertions, did not bump version again (still 0.2.4), and did not touch CI / lockfiles / dependencies.

### CI Findings

- Windows 200% cross-paragraph (`:479`, real mouse): first run failed `:502` with `startsWith("According")` false; retry failed `:504` with `endsWith("moving")` false. Logs did not print the actual selection text. The test failed before the screenshot at `:515`, and screenshots from other tests cannot substitute for it. Subsequent new-feature cases were skipped due to serial execution.
- macOS long-90 (`:903`): the **first** target "below the last line" passed (starting at Line 03, ending at Line 90); the **second** target "below the page" failed, with the selection starting at Line 54 and still ending at Line 90. First run and retry matched. macOS workArea is 1024×677, so `2200×1500` gets clamped down.
- Reproduced locally on current HEAD at the same 1024×677: after the first drag, `scrollTop=557` and the first visible line was around Line 51; when the second drag reused the pre-drag Line 03 box (Y still ~139, while the live box was at -423, outside the viewport), mousedown landed in the middle of the current viewport and the selection started at Line 55. Same mechanism as Line 54 on CI. Evidence: `/workspace/evidence/pr86-ci-44475431855/diag/long90-small-viewport.json`.

Windows 200% passed overall in e2e on clean main `#85` (`2a90488`), so this failure cannot be brushed off with retries or relaxed assertions; updated the test to verify both According and moving are inside the reader viewport before dragging, and changed assertions to `toMatch(/^According\b/)` / `/moving$/` (same contract, prints actual text on failure).

### P2 Issues and Minimal Fixes

1. **B1** `keepEndInLayer`: skip clamping on document `pointerup` if the corresponding `pointerdown` landed on `.selection-toolbar`. Toolbar buttons call `mousedown.preventDefault()` to preserve Selection, so clicking "More" must not rewrite focus. Still clamps body drags and synthetic `pointerup` in tests. Briefly used an overly strict "must be an active PDF drag gesture" check that broke synthetic clamping tests; reverted that over-tight guard (see first failure log `local-linux/pdf-embedded-fonts-first-run.log`).
2. **B2** `Reader`: record the current Selection signature on Esc / scroll `close()`; subsequent `keyup` will not call `measure` to resurrect the toolbar if neither endpoint changed (e.g., merely releasing Shift). If the selection is genuinely modified via keyboard, the toolbar still appears. Must not restore the global Shift+Arrow rewrite.
3. **B3** Keyboard test oracle: product `measure` hides the toolbar when trimmed `text.length < 2`. The test no longer requires the toolbar to show for `len >= 1`; it asserts the toolbar stays hidden when `len === 1` and requires visibility only when `len >= 2`. This aligns the oracle with the contract rather than relaxing it.

### Tests and Cross-Page Coverage

- long-90: scroll Line 03 back into the reader viewport and **re-measure** its box before each release target; added a 1024×677 Linux regression (simulating macOS CI workArea, not counted as mac / physical-machine PASS). Assertions still require starting at Line 03 and ending at Line 90.
- Added real-mouse cross-page drag selection: `hydro-times-std-2p.pdf`, holding mouse down from page 1 `calibration` while scrolling to page 2 `techniques`, covering 100/150/200%. Labeled Linux/Xvfb, not Win/mac CI or physical-machine PASS. Kept the existing `setBaseAndExtent` + synthetic-event cross-page segment in the original two-page test, no longer treating it as the real cross-page matrix.

### Local Verification (Linux / Xvfb `DISPLAY=:5`, `--retries=0`)

- typecheck passed.
- `env -u POINT_FAKE_LLM` `test:main`: 811 passed / 14 skipped.
- First full-file run under the overly strict guard failed (synthetic pointerup was not clamped); preserved and not counted as a pass.
- After fixing the guard, full file passed 13/13 on first run (~59s). Log: `/workspace/evidence/pr86-ci-44475431855/local-linux/pdf-embedded-fonts-first-run-after-toolbar-guard.log`. Covers 200% cross-paragraph, long-90 at both window sizes, More/Esc+Shift, and real-mouse cross-page at 100/150/200%. Striping ratios remained 125% 0.631 and 200% 0.773.
- Not run: Windows / macOS CI, physical machines. #79 remains separate.

## 9. Post-Review Structural Fixes (Gesture Clamping and Endpoint Snapshot)

`e400daa`'s `clamp = e.button === 0 && !pressOnToolbar` still clamped on any left-button pointerup (such as clicking on the page or panel while Selection remained intact); keeping that behavior in comments solely for synthetic tests is unacceptable.

- `PdfView`: invoke `keepEndInLayer` only when it is a left-button interaction, `pressLayer` is set, and `dragging` has been entered. Without a valid PDF drag gesture, pointerup does not clamp. Removed `pressOnToolbar`.
- Legacy synthetic cross-page / out-of-bounds clamping: dispatch `pointerdown` + `pointermove(buttons=1)` on the starting span before `setBaseAndExtent` and `pointerup`. Added a gestureless pointerup assertion: an escaped endpoint must not be clamped back into the layer.
- `Reader`: record `{anchorNode, anchorOffset, focusNode, focusOffset}` on close and compare by node reference on keyup; identical text in a different node counts as changed and can show the toolbar again. Dropped the page-number + text fingerprint.
- Unit tests: `sameSelectionEnds` (equal for same references, unequal for identical text in different nodes). E2E: releasing only Shift after Esc / scroll does not show the toolbar; a real drag outside the dismissed selection after Esc shows the toolbar; keyup after moving to identical text on a page-2 node shows the toolbar; clicking "More" or non-drag clicks on the panel do not alter focus.

Verification (Linux / Xvfb `DISPLAY=:5`, `--retries=0`, version still 0.2.4):
- typecheck passed.
- `env -u POINT_FAKE_LLM` `test:main`: 815 passed / 14 skipped (including 4 endpoint-comparison cases).
- The first full-file run failed because dragging from inside the previously selected text after Esc did not show the toolbar (the browser treated the existing selection as drag-and-drop); log: `local-linux/pdf-embedded-fonts-first-run-gesture-ends.log`. Switched the drag start to During→decade outside the dismissed selection; after that same-round fix, the full file passed 14/14 on first run (~1.0m): `local-linux/pdf-embedded-fonts-first-run-gesture-ends-2.log`. Did not relax 200% / Line 03 contracts. Win/mac CI and physical machines not run. #79 remains open.


## 10. Test Input Paths and Endpoint Contracts (After B5 / run 44480116908, This Commit)

This commit makes no product code changes, no version bump (still 0.2.4), no assertion relaxations, no timeout/retry additions, and no CI config edits. It modifies only e2e input paths, contracts, and failure diagnostics.

### Premise Comparison (Linux/Xvfb Only; Cannot Be Stated as mac Conclusions)

Time-series evidence is in `/workspace/evidence/pr86-b5-crosspage/DIAG.md`. Key points:

- B5's old 100/150% runs overshooting `techniques` to `publication` while still PASSing occurred because the release hit point missed the target word and `keepEndInLayer` clamped to the line end on the pointerup frame—not because the browser rewrote the selection after pointerup.
- Calling `evaluate(scrollTop)` while holding the mouse button drops the cross-page native anchor (collapsing the selection to `"on."`). `mouse.wheel` scrolls locally while preserving the anchor and is a supported interaction, so the six cross-page cells exclusively use it to scroll while held.
- On the short window (1024×677) at 100%, a collapsed selection occurred on the wrong input path; this is a Linux measurement and cannot directly conclude why the mac toolbar did not appear. Comparison showed: with live coordinates, pre-declared carets, and endpoints inside the window, all upward/downward drags at 100/125/150% form valid ranges on the short window. Large-window passes cannot substitute for actual short-window interaction; all six short-window cells were run in this round with none skipped.
- Windows two-page two-column / line-gap failures did not reproduce locally. Wrapped the line-gap and two-page clamping cases with lightweight `withGestureTrace`: pointerdown/move/up, selectionchange, plus coords/scrollTop/anchor-focus offset/target hit ~120ms after measure. Only attaches JSON via `test.info.attach` and logs via `console.log` on failure, not a shared logging framework. The next CI run should diagnose from this capture rather than guessing #79.

### Inputs and Contracts

- Start and end carets are declared beforehand via `caretRangeFromPoint` (word + exact node offset). Downward: press at the start of the earlier word and release at the end of the later word; upward reverses this, ensuring both words appear in document-order text. Neither `contains(techniques)` nor accepting `techniqu` at offset 8 as a full word is allowed. A Selection.anchor on an Element node is resolved to text before word comparison.
- Focus proximity (closer and ≤ 8+36+1), inside the reader viewport, and not covering unselected `.pdf-line` elements are all asserted; unselected lines are filtered via `range.intersectsNode`.
- Same-page focus-end: large window uses `During` → the unique `sounding.` at the end of the page. At 1024×677, the narrow column clips `sounding.` off the right edge of the reader area, so releasing in the clipped area misses; at **current scrollLeft=0**, the test switches to a visible word on that last line within 24px of the edge (declared locally on the short window as `each` / `of` / `propagated` with their corresponding offsets), rather than using a temporary `scrollLeft` that gets reset by starting scroll. After the short-window matrix finishes, the window is restored to 1280×800 before running the keyboard/programmatic section (which was written for the standard window and must not be represented by narrow-column results).
- Six cross-page cells: `calibration.` ↔ page 2 `techniques`, up/down × 100/150/200%. First scroll page 2 into view via evaluate to preload its text layer (at 200%, staying on page 1 never virtualizes page 2), then scroll back to the start; once held, only `mouse.wheel` is used. After pressing down, drag across the same word first to establish a range before scrolling to the target end. Any failing cell captures its cell/anchor timeline and is never marked PASS.

### Local Verification (Linux / Xvfb `DISPLAY=:5`, `--retries=0`)

- typecheck passed.
- `env -u POINT_FAKE_LLM` `test:main`: 815 passed / 14 skipped.
- Targeted check: focus-end and the six cross-page cells in `pdf-embedded-fonts` passed standalone first; then the full file passed 14/14 on first run (~1.3m). Logs: `/workspace/evidence/pr86-b5-crosspage/local-linux/target-first-run-14.log`, `full-first-run.log`. Striping ratios remained 125% 0.631 and 200% 0.773.
- Actual cross-page six-cell endpoints (local): every cell had anchor/focus at page 1 `calibration.` offset 0 and page 2 `techniques` offset 10, with document-order text starting with `calibration.`, ending with `techniques`, length 150.
- Not run: Windows / macOS CI, physical machines, independent review. Author Linux evidence is kept separate from independent / cross-platform evidence. #79 remains separate and is not claimed fixed based on local green runs or CI retry greens.

### Unmet Items

- Not yet pushed, PR not updated, dual-platform CI not triggered—so there is still no Windows two-page two-column / line-gap failure JSON, nor mac short-window toolbar capture.
- The comparison showing short-window 100% collapsing on the wrong path applies only to Linux/Xvfb; it cannot be written off as a "mac test issue".
- Independent review has not yet run this round's test changes.


## 11. run 44486518704: Separating Precondition Inputs from Product Failures

- Windows: after releasing on the AI panel, text was only `techniq`; the line-gap test failed the `.endOfContent` adjacent-line assertion on the first run and passed on retry, which cannot be treated as fixed. No gesture JSON was found in this run's downloaded artifact bundle, so there is no capture to determine when truncation occurred; no product root cause is inferred.
- macOS: in the same-text different-node regression, page 1 used real mouse at `end.r - 2` and only selected `equipmen`, whereas page 2 programmatically selected full `equipment`; the two precondition selections were already unequal before testing node identity. Updated this regression to construct exact `techniques and equipment` on both pages and trigger the toolbar via keyup, keeping the same-text, different-node, and post-Esc re-popup assertions. The six real-mouse cross-page cells were neither removed nor modified.
- macOS first run also hit "Take Note" not appearing after clicking "More" (passed on retry); this is not claimed fixed, and failure capture was added.
- The panel/resizer release test now declares real-mouse carets beforehand and asserts full `techniques and equipment` plus start/end offsets before leaving the reader, while keeping all original post-release assertions for reader text, toolbar popup, viewport, etc. This allows the next run to distinguish whether valid selection is lost before or after leaving the reader.
- Failure diagnostics now explicitly write to `test.info().outputPath` before attaching; capture errors report `PDF-GESTURE-TRACE-ERROR` instead of being silently swallowed. Added event target and guard-adjacent text. Did not modify shared CI, retries, or timeouts.
- Local diagnostic self-check: temporarily threw `intentional-diagnostic-probe` before leaving the reader, failed as expected, and generated the JSON attachment with pointer/selection timeline; then reverted the temporary throw. Log: `evidence/pr86-ci-44486518704/diagnostic-probe.log` (under local absolute root `/workspace/`). This is not a product test PASS.
- Product files, version (0.2.4), and lockfiles were untouched; the six build asset deletions remain excluded from commits.
- Local verification (Linux/Xvfb `DISPLAY=:5`): tsc/typecheck, ESLint on changed test files, and diff check passed; targeted two cases 2/2, followed by full file `--retries=0` 14/14 on first run (including unchanged cross-page six-cell and short-window matrices). Logs: `/workspace/evidence/pr86-ci-44486518704/local-target.log`, `local-full.log`. Did not re-run main unit tests this round (no product changes); the previous round's 815 / 14 skipped is not a fresh result from this run. New Win/mac results are still pending; not reporting dual-platform pass, not merging, and not closing #81/#79.
