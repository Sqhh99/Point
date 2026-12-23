# fix: "⑂ n branches" counts only distinct text spans without double-counting edit & re-ask (0.1.2 patch)

Version: no version bump, no tag. Based on `main` (`b1bb5a0`, already includes #46), then merged `main` `7bae92a` (includes #47 `fork-sibling-extra.test.ts`). No schema changes and no new IPCs.

## Problem
After #46, when editing & re-asking from the same text span, the new question copies the original question's branch origin. The "⑂ n branches" chip at the end of a response previously counted the number of branch origin rows, so each edit & re-ask on the same text span added another branch to the count and produced duplicate entries in the dropdown menu.

## Fix (per the Architect's design)
- **Added a single grouping function `groupBySpan(origins)` in `core`**: There is now only one criterion for "same text span": source response, `start`, `end`, and `quote` all match. Results are returned in the order of each group's first occurrence.
- **Both call sites use it**:
  - `siblingsOf`: determines whether questions inside a follow-up branch are siblings. Removed the old four-field comparison and replaced it with `groupBySpan`.
  - `branchesFrom`: used by the chip; now returns results grouped by text span. `length` is the number displayed on the chip, so multiple edit & re-asks on the same text span count only once.
  - Additionally, updated `branchCounts` to count by distinct text spans to stay consistent with the chip.
- **Renderer**: Both the chip count and dropdown menu directly use the results of `branchesFrom`. Each text span appears once; clicking it navigates to the latest question under that text span, while the other edit & re-asks are switched via "‹ n/m ›". The renderer contains no comparison logic of its own.

## Other changes in this PR
- **Type validation at the `tasks:run` entry point** (bugs at `tasks-ipc.ts:49` and `:72`): previously, a non-string `siblingOf` was coerced to an empty string, and when there was no conversation it only checked truthiness, so a malformed `siblingOf` was silently ignored and a new conversation and message were created anyway. Incoming requests are now type-checked first:
  - Whenever the `siblingOf` key is present in the request, it must be a non-empty string (at most 64 characters); `null` is also rejected.
  - `parentId` follows the same rules, except `null` is allowed (indicating a new first question). Numbers, empty strings, `false`, and arrays are all rejected.
  - No longer coerces to an empty string before checking truthiness. Validation is identical with or without `conversationId`. Nothing is written when rejected.
- **UI** (UI Designer):
  - The "Ask Together (n)" button in the left pane was previously clipped by the bottom of the panel; it now has a 12px bottom margin, the button area is no longer compressed, and the label is vertically centered.
  - The `⑂` character in "⑂ n branches" previously relied on system fonts and rendered as a box on Linux where the default font lacks this glyph. Replaced it with an inline SVG icon (`IconBranch`); this was the only place in the project using `⑂`.

## Screenshot
![Chip with SVG branch icon and "Ask Together" button with bottom margin](https://raw.githubusercontent.com/Sqhh99/Point/7d4dd86be3f599884875a2bcc2a4c92bf3708326/docs/assets/pr/2026-10-12-branch-count.png)

## Testing
- Converted two `it.fails` cases in #47 `fork-sibling-extra.test.ts` to regular `it`: when the same text span is asked 3 times alongside another text span, the chip shows 2 branches; a malformed `siblingOf` is also rejected when there is no conversation, writing nothing.
- Added tests for `tasks:run` entry validation: when `siblingOf` is a number, empty string, `null`, object, or overly long, or `parentId` is `0`, empty string, `false`, or an array, it is rejected both with and without `conversationId`, writing nothing; `parentId: null` continues to work.
- e2e: chip displays "1 branch" with an SVG icon; the "Ask Together" button has at least 12px clearance from the bottom of the Marks area, a height of at least 28px, and no overflowing content.
- Added in `core` `tree.test.ts`:
  - Asking 3 times on the same text span counts as 1; differing in any of `start`, `quote`, or source response counts as a distinct text span.
  - Entries within each group preserve input order.
  - `branchCounts` and `branchesFrom` produce matching counts.
  - Checked for every question in every group: `siblingsOf` returns the exact same grouping as `groupBySpan`.
- Both `lint` and `typecheck` exited with code 0. `core`: 151 passed; `main`: 669 passed, 14 skipped (10 of which are Windows-only junction cases); build passed; e2e: 14 passed, 1 skipped.
