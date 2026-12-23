# Work Log: Fix E2E Flake (All-Numeric Note IDs Quoted by YAML)

- **Date:** 2026-10-12
- **Branch:** `test/e2e-macos-flake` (branched from `main` at `41c3898`)
- **Executor:** Tester
- **Related records:** [PR Record](../pull-requests/2026-10-12-e2e-macos-flake.md)

## 1. Request
macOS E2E tests are flaky: #31 timed out waiting for the note list button at line 261 of `smoke.spec.ts`, and #28 timed out on three test cases (selection task, untrusted output, and model error). Find the root cause; if it is a test issue, only modify the tests.

## 2. Plan
1. Pull the three failed macOS E2E logs (job 114863794367 #28, 114872005024 main, 114889413762 #31) and compare them with passing runs. CI does not upload traces or screenshots.
2. Read `smoke.spec.ts`, `packages/core/src/notes/index.ts`, and `playwright.config.ts`.
3. Only modify the tests and add a unit test that deterministically triggers the case.

## 3. Root Cause
- **The first failure happened at the exact same assertion every time:** The regex checking note frontmatter in the selection task test in `smoke.spec.ts` was `id: [\\w-]+`. Across the three failures, the actual values were `id: "62499056"`, `id: "21387138"`, and `id: "37259515"`.
- **Why quotes were added:** Note IDs are generated via `randomUUID().slice(0, 8)` (`packages/core/src/notes/index.ts:67`), which is 8 hex digits. The probability of all 8 characters being digits is (10/16)^8 ≈ 2.3%, plus scientific-notation-like strings such as `1234e567`. `yaml`'s `stringify` quotes strings that look like numbers so they parse back as strings, which is the right behavior. `parseNote` also reads them back as strings, so product behavior is correct.
- **Why cascading failures occurred:** All test cases share a single Electron app instance, and later tests depend on state left by earlier tests (workspace, document, inserted notes). When Playwright retries, it relaunches the app with a fresh `userData` directory and reruns only the single failed test; without a workspace, it either times out waiting for the document in `doc-list` or cannot find an editable `.composer textarea`. Subsequent export tests that depend on notes (line 261 in #31) then time out as well.
- **Not macOS-specific:** Every run has about a 3% chance of failing. Windows just happened not to hit it in these recent runs. `main` before #27 (run 38266937688) also failed the same way, unrelated to the three-column layout.

## 4. Modified Files
| File | Change | Requirement |
|------|--------|-------------|
| `apps/desktop/e2e/smoke.spec.ts` | Updated regex to accept both `id: abc` and `id: "123"`; added `test.describe.configure({ mode: "serial" })` for the whole file | Eliminate flake and prevent cascading timeouts; rerun the whole file on retry |
| `packages/core/test/notes.test.ts` | Added 4 test cases with fixed numeric-looking IDs verifying quoted serialization, string round-trip parsing, and normal `list` behavior | Turn the 2.3% random case into a test that runs every time |
| This work log and PR record | Added | project-records |

## 5. Verification
- Verified with `node`: the new regex matches both `id: "37259515"` and `id: 3a7f9c21`, whereas the old regex fails on `"37259515"`, reproducing the failure.
- Local: `pnpm lint`, `pnpm typecheck`, and `pnpm test` passed (core 95, main 189); on Linux, after `pnpm build`, `xvfb-run pnpm e2e` ran 3 times consecutively, with 10 passed and 1 skipped each time (`safeStorage` unavailable, which is already skipped).
- No local macOS machine available; macOS results depend on CI.

## 6. Follow-Up Items
- Recommend that the Release Engineer enable `trace: "retain-on-failure"` in CI and upload `apps/desktop/test-results` on failure. This PR does not modify workflows.
- On the product side, we could consider preventing all-numeric IDs (e.g., adding a letter prefix), but this is not a bug and is out of scope for this PR.
