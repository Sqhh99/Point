# fix: keep 2/2 sibling alignment when using "Branch from here" to edit & re-ask a follow-up branch question (0.1.2 patch)

Version: unchanged (versioning is handled by the Release Engineer). Based on `main` (b7ff2a4, already includes #44 fa09f9c and #45). No schema changes.

## Problem
The Tester documented this bug with `it.fails` in #45: clicking "Branch from here" to edit & re-ask the first question of a follow-up branch caused the new question to appear on the main thread instead of alongside the original question as 2/2. The cause was that `forkFrom` at `AIPanel.tsx:327` computed the parent message in the renderer and sent the original question's parent as `parentId`. Because a branch question's parent is the assistant reply it branched from, the new question was saved as an ordinary main-thread follow-up with no branch origin record.

## Fix (Per the System Architect's Design)
- **New request field `siblingOf: <message id>`**: added to the `tasks:run` request used for sending. The project has no separate `conversations:send` endpoint; all chat messages go through `tasks:run`.
  - This field cannot be combined with `parentId`, `branch`, or `regenerate`; passing any of them alongside it is rejected immediately. `parentId: null` also counts as combining them.
  - `main` validates that the referenced message belongs to the current conversation and has `role === 'user'`. Pointing to an AI reply, a nonexistent message, a message from another conversation, or having no conversation at all is rejected. Regenerating replies continues to use the existing `regenerate` path.
  - All validation runs before writing to the database; rejected requests write no messages, branch origins, or conversations.
  - The new question inherits the original question's `parent_id`. If the original question has a `branch_origin` row, its `source_msg_id`, `start`, `end`, and `quote` are copied verbatim to the new question inside the same transaction as inserting the new question. If the original question is on the main thread with no `branch_origin`, none is created.
- **core `siblingOf` query**: for questions inside a follow-up branch, siblings are defined as other questions derived from the exact same text span (same source reply, same `start`, `end`, and `quote`), so edit & re-ask shows as 2/2. Branches derived from different text spans remain independent.
- **Renderer**: "Branch from here" on a user question now always passes only `siblingOf` instead of computing the parent message locally. "Branch from here" on an assistant reply is unchanged and still passes `parentId` to continue after that reply.

## Testing
- `branch-ui-extra.test.ts`:
  - Converted the Tester's `it.fails` case into a regular `it`. Updated the request from `parentId` to `siblingOf` since this fix introduces that interface. Also asserts that the new question's parent is the source reply and that `branch_origin` is copied verbatim.
  - Edit & re-ask on a main-thread question: same parent message, no new `branch_origin` row, displayed as 2/2.
  - Edit & re-ask on the first question of a conversation: the new question is also a root message.
  - Nothing written on rejection: `siblingOf` combined with `parentId` (including `null`), `branch`, or `regenerate`; pointing to another conversation, nonexistent message, or AI reply; missing conversation. Every case asserts message, `branch_origin`, and conversation counts remain unchanged.
- core `tree.test.ts`: branch questions derived from the same text span are siblings; those from different text spans are not.
- `lint` and `typecheck` exited with code 0. core: 149 passed; main: 646 passed, 14 skipped (10 of which are Windows-only junction tests); build passed; e2e: 14 passed, 1 skipped.
