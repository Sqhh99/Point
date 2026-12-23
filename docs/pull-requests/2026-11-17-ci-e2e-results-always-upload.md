# PR: Always Attempt to Upload Full e2e Results Bundle in CI

- **Date:** 2026-11-17 / **Branch:** `ci/e2e-results-always-upload` → `main` / **Base commit:** `460d2bd674b9805c0898754ea75d150994fbfd37` / **Related record:** [Work Log](../work-logs/2026-11-17-ci-e2e-results-always-upload.md)

## Related
Related to #79. Closes the evidence gap where the full `e2e-results` artifact was skipped when a job turned green on retry. This PR does not fix the root cause of intermittent drag-selection failures on Windows and cannot alone be used as a condition to close #79.

## What Changed
- Changed the e2e job step that uploads `apps/desktop/test-results` from `if: failure()` to `if: always()` and removed "on failure" from the step name, so the job always attempts to upload the full results directory generated during the run regardless of whether it succeeds or fails.
- Kept the artifact name `e2e-results-${{ matrix.os }}`, path, 14-day retention period, and `if-no-files-found: ignore` unchanged.
- Did not change the screenshot upload step (still `if: always()`, path still `apps/desktop/test-results/screenshots`), runner / timeout / retries, dual-platform gating, product or e2e code, Playwright configuration, or release version.

Limitation: `always()` only uploads files already written to disk when the run finishes; it cannot recover traces that were never generated, were overwritten, or were lost because they were not uploaded previously. This repository does not enable Playwright `use.trace` across all e2e specs (defaults to `off` and does not cover Electron); only `smoke.spec.ts` manually saves `trace-retryN.zip` when a failure occurs within that file. If other specs do not generate traces, none will appear in the results bundle.

## Change Type
- [ ] Bug fix
- [ ] New feature
- [ ] Performance or refactor (no behavior change)
- [x] Docs, CI, or build only

## Version
No version bump. This change only adjusts a CI artifact upload condition; it does not modify product functionality or trigger a release.

## How to Test
- [ ] `pnpm lint` and `pnpm typecheck` pass
- [ ] `pnpm test` passes (core + main)
- [ ] `pnpm e2e` passes
- [ ] CI green on both Windows and macOS (specify commit)
- [ ] Exercised the affected flow in the app (specify which)

The checks above were not run at commit time: the diff is limited to two lines in the workflow and record docs. Please verify against the Windows / macOS `e2e` jobs on this PR commit, confirming that both platforms produce downloadable `e2e-results-windows-latest` and `e2e-results-macos-latest` artifacts (the directory simply needs to exist; an empty directory is handled by `if-no-files-found: ignore`). If this CI run does not hit a "first attempt fails, retry turns the job green" scenario, that scenario must still be treated as untested and we cannot claim it has been verified that the first failure's trace is guaranteed to be in the artifact after a passing retry. This change has no in-app product flow to exercise.

## Checklist
- [x] Before/after screenshots attached for UI changes in `docs/pull-requests/assets/<filename>/` — No UI changes, N/A.
- [x] Migration script and migration tests included for database schema changes — No schema changes, N/A.
- [x] Packaging layout, dependency, or security-related (CSP, IPC, external content rendering) changes noted separately above — No such changes.
- [x] AI disclosure: The two changes in `ci.yml`, the Work Log, and this PR Record were drafted and committed by Engineering Productivity (Grok Bot) based on `main` `460d2bd674b9805c0898754ea75d150994fbfd37`; local static diff and PyYAML structure checks were performed. At commit time, artifact upload had not yet been verified on Windows / macOS runners, and `pnpm` tests were not run.
