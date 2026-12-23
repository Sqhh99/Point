# 2026-10-15 encrypted PDF reject timeout

## Background
On main `d2ea08a` (0.2.0), the Windows `check` job was red: `viewer-extra.test.ts` → `encrypted PDF rejects` timed out within its 15s vitest budget. macOS check was green.

## Root Cause (Confirmed by Tester)
Not a deadlock. On Windows CI, pdf.js cold start followed by rejecting an encrypted PDF often takes ~15–20s, and this test was only given 15s. In the same CI run, `corrupt pdf (empty)` took ~19s (budget 20s). On macOS/Linux it is sub-second. The product already rejects with `No password given` / `PasswordException`, so no changes to encryption detection logic are needed.

## Changes
- `packages/core/test/viewer-extra.test.ts`: raised this test's timeout from 15s to 30s (matching `CORRUPT_TIMEOUT` + margin).
