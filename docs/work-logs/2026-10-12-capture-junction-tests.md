# Work Log: Capture Junction Tests

Date: 2026-10-12 | Branch: `test/capture-junction` → `main` | Baseline: `f2204b0`
Related Records: `docs/work-logs/2026-10-12-capture-junction-tests.md`

## Related
- Symlink tests in `capture.test.ts` are skipped on Windows (creating symlinks requires administrator privileges). This change uses directory junctions to fill coverage on Windows, as creating junctions does not require administrator privileges.

## What Changed
- Added `apps/desktop/test/main/capture-junction.test.ts` with 10 test cases.
  - Platform-gated with `describe.runIf(win32)`: must run on Windows, skipped on other platforms.
  - Locally, setting `POINT_JUNCTION_AS_SYMLINK=1` simulates junctions with directory symlinks so it can run on Linux too; CI does not set this variable.
- Covered scenarios:
  - Precondition check: junctions can be created, and `realpath.native` resolves them to the target directory.
  - `.point/captures` is a junction pointing to an external directory:
    - Both `readCapture` and `captureImage` report "Screenshot does not exist or has been deleted".
    - `writeCapture` is rejected and the external directory remains unchanged; even if the bytes to be written already exist externally, it is still rejected.
    - The protocol handler returns 404 and does not return `image/png`.
  - `.point` is a junction pointing to an external directory: reading reports not found, protocol returns 404, writing is rejected, and no new files are created externally.
  - The entire workspace is accessed via a junction: writing, reading, and protocol returning 200 all work normally.
- Can only test at directory level: Windows does not support junctions for individual files.

## Issue Found (Product Bug, Marked with `it.fails`)
- `capturesDir` in `capture.ts` runs `mkdirSync(.point/captures, { recursive: true })` before checking whether the resolved real path is inside the workspace.
- Result: when `.point` is a junction pointing to an empty external directory, even though the write is rejected, an empty `captures/` directory gets created outside.
- Verified locally: switching `it.fails` back to `it` fails with `expected [ 'captures/' ] to deeply equal []`.
- Suggested fix: check the real path of the existing parent directory before creating the directory.

## Change Type
- [x] Tests, documentation, CI, or build only

## Version Number
- No version bump

## How to Test
- [x] `pnpm lint`
- [x] `pnpm typecheck`
- [x] `pnpm test`: 143 core tests passed; 613 main tests passed, 14 skipped (local Linux; the 10 new tests are skipped because the host is not Windows).
- [x] Simulated locally with `POINT_JUNCTION_AS_SYMLINK=1`: all 10 tests passed (including 1 `it.fails`).
- [ ] Real junction results on Windows: no local Windows environment; relying on the windows-latest check job in CI.

## Checklist
- No changes to product code, version number, or workflows.

## AI Declaration
- Tests and this document were written by AI (Tester).
