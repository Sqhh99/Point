# Test: Capture hardening under Windows directory junctions

Date: 2026-10-12 | Branch: `test/capture-junction` → `main` | Base: `f2204b0`
Related records: `docs/work-logs/2026-10-12-capture-junction-tests.md`

## Related
- Symlink test cases in `capture.test.ts` are skipped on Windows (creating symlinks requires administrator privileges). This adds Windows coverage using directory junctions, which do not require administrator privileges.

## What changed
- Added `apps/desktop/test/main/capture-junction.test.ts` with 10 test cases.
  - Platform-gated with `describe.runIf(win32)`: must run on Windows and is skipped on other platforms.
  - Locally, `POINT_JUNCTION_AS_SYMLINK=1` can be set to simulate junctions with directory symlinks on Linux; CI does not set this variable.
- Scenarios covered:
  - Precondition check: junction can be created and `realpath.native` resolves it to the target directory.
  - `.point/captures` is a junction pointing to an external directory:
    - Both `readCapture` and `captureImage` report "Capture does not exist or has been deleted".
    - `writeCapture` is rejected and the external directory remains unchanged; even if the bytes to be written already exist externally, it is still rejected.
    - The protocol handler returns 404 and not `image/png`.
  - `.point` is a junction pointing to an external directory: reads report missing, the protocol returns 404, writes are rejected, and no new files appear externally.
  - Entire workspace accessed through a junction: writes, reads, and protocol 200 responses all succeed.
- Directory-level only: Windows does not support junctions targeting individual files.

## Issues found (product bug, marked with `it.fails`)
- `capturesDir` in `capture.ts` runs `mkdirSync(.point/captures, { recursive: true })` before checking whether the real path is inside the workspace.
- Result: when `.point` is a junction pointing to an empty external directory, although the write is rejected, an empty `captures/` directory is created outside the workspace.
- Confirmed locally: converting `it.fails` back to `it` fails with `expected [ 'captures/' ] to deeply equal []`.
- Suggested fix: check the real path of the existing parent directory before creating the directory.

## Change type
- [x] Tests, docs, CI, or build only

## Version
- No version bump

## How tested
- [x] `pnpm lint`
- [x] `pnpm typecheck`
- [x] `pnpm test`: core 143 passed; main 613 passed, 14 skipped (local Linux; the 10 new cases are skipped because it is not Windows).
- [x] Simulated locally with `POINT_JUNCTION_AS_SYMLINK=1`: all 10 cases passed (including 1 `it.fails`).
- [ ] Real junction results on Windows: no local Windows environment; refer to CI's `windows-latest` check job.

## Checklist
- No product code, version number, or workflow changes.

## AI disclosure
- Tests and this document were written by AI (Tester).
