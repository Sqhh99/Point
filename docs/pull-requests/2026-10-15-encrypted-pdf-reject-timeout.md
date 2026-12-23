# fix(test): Relax encrypted PDF rejection test timeout to 30s on Windows

## Summary
On Windows CI, `encrypted PDF rejects` failed by hitting its 15s budget due to slow pdf.js cold-start rejection (about 15–20s). Increased the timeout to 30s without changing the product parsing path.

## Motivation
The Tester confirmed this is not a deadlock: in the same run, corrupt empty PDF rejection took ~19s (passing under its 20s budget), so 15s was insufficient for the encrypted case. On macOS/Linux, rejection finishes in under a second.

## Key Changes
- `viewer-extra.test.ts`: encrypted PDF test timeout `15_000` → `30_000`

## Test Plan
- [x] Run this test locally
- [ ] All six CI checks (check/e2e/package × macos/windows) green
