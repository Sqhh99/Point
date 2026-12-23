# Work Log: Always Attempt to Upload Full E2E Results Bundle in CI

- **Date:** 2026-11-17
- **Branch:** `ci/e2e-results-always-upload` (branched from `main` at `460d2bd674b9805c0898754ea75d150994fbfd37`)
- **Assignee:** Engineering Productivity
- **Related Records:** [PR Record](../pull-requests/2026-11-17-ci-e2e-results-always-upload.md)

## 1. Request
> You are permitted to use the logged-in GitHub CLI in an isolated workspace to submit this small CI PR and check the Windows/macOS run results; do not merge or release.

Only change the upload condition and step name for the full `e2e-results` artifact in `.github/workflows/ci.yml`, and include standalone records per repository conventions. Do not touch product code, e2e tests, Playwright config, version, runners, timeouts, or retries; do not merge, release, or close issues.

## 2. Plan
1. Perform a read-only check to confirm there is no similar open PR or branch with the same name on the remote, then create an isolated clone of the latest `main`.
2. On a dedicated branch, change only the two fields in `ci.yml`, and write the Work Log and PR Record per `project-records`.
3. After local static validation, commit, push once, and open a small PR (`Related to #79`, without `closes`).
4. Wait for Windows/macOS CI and inspect the `e2e-results` artifacts; do not merge or release.

## 3. Modified Files
| File | Change | Requirement |
|------|--------|-------------|
| `.github/workflows/ci.yml` | Renamed "Upload e2e trace and screenshots on failure" to "Upload e2e trace and screenshots" and changed `if: failure()` to `if: always()`. The path `apps/desktop/test-results`, 14-day retention, `if-no-files-found: ignore`, screenshot upload step, runners, timeouts/retries, and dual-platform gates were left unchanged. | Still attempt to upload the full results directory generated during the run when a job fails initially and turns green on retry |
| `docs/work-logs/2026-11-17-ci-e2e-results-always-upload.md` | Added this work log | project-records |
| `docs/pull-requests/2026-11-17-ci-e2e-results-always-upload.md` | Added PR Record, also used as the PR body | project-records |

## 4. Verification
- Ran: unified diff against baseline `ci.yml`; PyYAML `safe_load` on both original and modified files; structural comparison showed only `name` and `if` on `jobs.e2e.steps[7]` changed.
- Did not run `pnpm lint` / `typecheck` / `test` / `e2e` before committing (this change does not touch product or test code), and have not yet verified artifact upload on Windows / macOS runners.
- Playwright configuration was not modified. `use.trace` is unset (defaults to `off`), and that option does not cover Electron anyway. Only `smoke.spec.ts` records traces manually and writes `trace-retry${retry}.zip` when a failure occurs within the file. `always()` can only upload files present on disk at the end of the job; it cannot recover traces that were never generated, were overwritten, or were previously lost due to `if: failure()`.

## 5. Open Items
- After opening the PR, inspect the `e2e-results-*` artifacts on Windows and macOS. If no "initial failure followed by green retry" occurs in this run, treat that scenario as unverified and do not claim first-failure traces are guaranteed to be retained.
- Related to #79: this change does not fix the root cause of intermittent Windows drag-selection failures and cannot close that issue on its own.
- Do not merge, release, or tag.
