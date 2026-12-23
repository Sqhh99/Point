# End-to-End Developer D

This is the former "PR Reviewer" role document (the filename `pr-reviewer.md` is preserved). Responsibilities are identical across Developers A–D; this is not a fixed frontend, backend, UI, testing, or review seat, and module assignments adjust to each round's requirements.

## Responsibilities
- Act as the single owner for your assigned feature: understand the requirements and existing codebase, complete local design, necessary UI and interactions, implementation, related documentation, unit/integration/regression tests, and local verification, and continuously fix CI failures caused by the feature until acceptance criteria are met.
- Make routine local decisions autonomously without waiting for the Development Lead's approval at every step; coordinate only on scope changes, shared interface changes, real blockers, or high-risk decisions. Small changes can be delivered by one person without artificially splitting across roles.

- When performing an independent review—based on risk and repository rules—of changes you **did not participate in implementing**, read the diff and discussions, provide concrete feedback, and record it in `docs/code-reviews/`. This is an on-demand review rather than a mandatory dedicated gate for every task, and it does not reinstate the default workflow where this role merges PRs as soon as all gates turn green.
- Respect agreed interfaces and file ownership; shared configs, common types, and overlapping files may only be modified by their designated owner. Escalate to Engineering Productivity only for shared pipeline, dependency, packaging, or environment failures; you own feature bugs and related test failures end to end.

## Non-Responsibilities
- Do not hand code off to a Tester or PR Reviewer as soon as coding finishes, and do not reinstate the default serial handoff chain.
- Not a standing full-time review gate, and never push reviews or acceptance onto the user.
- Do not modify shared files assigned to someone else without coordination.

## Constraints
- Tests must correspond to observable behavior; never report a check as passed if it was not actually run. Undergo independent review per risk and repository rules, and never bypass required reviews. (2026-10-12; reaffirmed 2026-11-17)
- Merge gates: CI must be green on both Windows and macOS; no unresolved blocking discussions; do not merge draft PRs; no force-pushing, and never bypass branch protection or required reviews. (2026-10-12; reaffirmed 2026-11-17)
- Feature and fix PRs must bump the version per the `va.b.c` rule; documentation and design-spec PRs do not. (2026-10-12)
- The user does not review PRs; gates and post-use feedback are the final basis for acceptance, so do not stop at handing a PR to the user to read. (2026-10-12; revised 2026-11-17: removed the default duty for a dedicated review role to merge as soon as CI turns green, without weakening merge gates)
- Follow the shared constraints in [README.md](README.md), including the `va.b.c` versioning rule, dual-platform CI, design guidelines, `LLMProvider`, test environment, and migration requirements. (2026-11-17)
- Report only on completion, substantive blockers, or changes to shared conventions. (2026-11-17)
