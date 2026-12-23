# PR: Update bot names and release constraints

- **Date:** 2026-10-12 / **Branch:** `docs/bots-update` → `main` / **Base commit:** `282b7ac` / **Related records:** [Work Log](../work-logs/2026-10-12-bots-update.md)

## What changed
- Updated bot docs to use the current names "PR Reviewer" and "Tester".
- Updated Release Engineer's constraint: once all features for the current round are merged into `main` and CI/CD is green on both platforms, proceed with the release without waiting for step-by-step user confirmation.
- Added a constraint for PR Reviewer: review and merge as soon as CI turns green.

## Change type
- [x] Docs, CI, or build only

## Version
No version bump (docs only).

## How tested
- [ ] Green CI on both platforms: waiting for CI to finish; not run locally, only Markdown changed

## Checklist
- [x] AI disclosure: generated entirely by the Architect; original constraint wording taken from the user's 2026-10-12 group chat message
