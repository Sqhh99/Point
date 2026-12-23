# PR: feat(conversations): data storage for branched conversations (⑤)

- **Date:** 2026-10-12 / **Branch:** `feat/branch-storage` → `main` / **Base commit:** `282b7ac` / **Related records:** [Work Log](../work-logs/2026-10-12-branch-storage.md)

## Related
User feedback item 4 (branched conversations). This PR is part ⑤ of the current split, with the schema following migration `002` specified by the Architect.

## What changed
- Migration `002`: added `parent_id` and `parts_json` columns to `messages` and created the `branch_origin` table. Legacy v0.1.0 conversations are linked per conversation in `(created_at, id)` order into a single unbranched main line.
- `core/conversations/tree.ts` (pure TS): `pathTo`, `mainLeaf`, `breadcrumb`, `branchTree`, `branchCounts`, `spanMatches`, `locateOrigin`. Handles corrupted data with orphan nodes or cycles safely without erroring.
- Added `createBranch(sourceId, {start, end, quote}, content)` in the main process: can only branch from an AI response; `start` and `end` are half-open `[start, end)` UTF-16 indices into the stored raw Markdown, and are rejected if they do not match `quote`. The message and origin record are written in a single transaction.
- `historyFor` and `dropTrailingAssistant` accept an optional `leafId` to walk only the root-to-current-node path so sibling branches do not leak into context. When omitted, they follow the main line, leaving existing conversation flows unchanged.
- When adding a message to a conversation, the parent message must belong to the same conversation or an error is thrown.

## Change type
- [ ] Bug fix
- [x] New feature
- [ ] Performance or refactoring (no behavior change)
- [ ] Docs, CI, or build only

## Version
No bump. This round's version was already bumped to `0.1.1` in #16.

## How tested
- [x] `pnpm lint` and `pnpm typecheck` passed
- [x] `pnpm test` passed (core 91, main 50)
- [ ] CI on both platforms: waiting for this PR to finish

## Checklist
- [x] Storage includes unit and integration tests: context follows only the current branch, sub-branches, round-trip location consistency, Chinese and emoji indices, orphan nodes and cycles, invalid spans rejected, legacy DB migrated into a single chain
- [ ] Screenshots attached for UI changes (N/A, no UI)

## Known limitations
Regenerating a response cascade-deletes branches derived from it; this will be handled in ⑥ when implementing the UI.
