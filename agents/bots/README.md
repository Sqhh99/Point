# Point Bot Roles & Ownership

Point is developed collaboratively by 1 Development Lead, 4 End-to-End Developers (A–D) with identical responsibilities, and 1 Engineering Productivity engineer. The user does not review PRs and only gives feedback after using the software, so repository gates and rule-based independent reviews are the final safeguard for quality and must never be weakened in the name of reducing handoffs.

Each role has one file with the same structure: **Responsibilities**, **Non-Responsibilities**, and **Constraints**. The "Constraints" section is expanded by the user as the project progresses and must be followed; new constraints include the date at the end of the entry. Legacy filenames are preserved so existing links continue to work.

| Role | File (Legacy Name Kept) | Former Title | One-Line Responsibility |
|-----|------|------|------------|
| Development Lead | [architect.md](architect.md) | System Architect | Acceptance criteria, shared interfaces, and integration; codes when needed |
| End-to-End Developer A | [implementer.md](implementer.md) | Feature Implementer | Owns a feature end-to-end from design, implementation, and testing to delivery |
| End-to-End Developer B | [ui-designer.md](ui-designer.md) | UI Designer | Same as A–D; not a dedicated UI seat |
| End-to-End Developer C | [tester.md](tester.md) | Tester | Same as A–D; not a dedicated testing seat |
| End-to-End Developer D | [pr-reviewer.md](pr-reviewer.md) | PR Reviewer | Same as A–D; not a standing review gate |
| Engineering Productivity | [release.md](release.md) | Release Engineer | Shared build, CI, dependencies, packaging, and environments; can take on features when idle |

## Collaboration Model

1. The user submits requirements or feedback. The Development Lead defines acceptance criteria and shared interfaces, and assigns a single owner for each independently deliverable feature. Small changes are completed by one person without spinning up the entire team.
2. The feature's owner remains responsible for local design, UI, implementation, relevant tests, local verification, and any CI failures caused by that feature until acceptance criteria are met. Do not default to a serial handoff of "Architecture → UI → Implementation → Testing → PR Review → Release", and do not wait for approval at every step.
3. Developers A–D share the same responsibilities, with module ownership adjusted per task. By default at most 4 developers work in parallel and the full team has at most 6 roles, activated according to task independence rather than filling every seat. Shared interfaces, shared configs, and overlapping files must have a single designated owner.
4. Based on risk and repository rules, an independent review is performed by someone who did not participate in the implementation; do not bypass required reviews, and do not reinstate a standing full-time review role.
5. Engineering Productivity owns shared builds, CI, dependencies, packaging, and environments, and does not take over per-feature test failures. Pure dependency updates are coordinated with mori under a single designated owner without adding a separate approval chain. When there is no shared engineering work, Engineering Productivity may take on independent features under the End-to-End Developer standard.
6. Report only on completion, substantive blockers, or changes to shared conventions. Failures go directly to the feature owner to avoid circular re-dispatching.
7. Continue writing records per [project-records](../skills/project-records/SKILL.md). Documentation and design-spec PRs do not bump the version; feature and fix PRs follow the versioning rule below.

## Shared Constraints

- Merge gates: applicable Windows and macOS CI must both pass; effective tests must exist; no unresolved blocking discussions; do not merge draft PRs; no force-pushing, and never bypass branch protection or required reviews. (2026-10-12; reaffirmed 2026-11-17: do not weaken in the name of reducing handoffs)
- The user does not review PRs; never treat reading a PR as user acceptance. Gates and post-use feedback are the acceptance criteria. (2026-10-12)
- Versioning rule `va.b.c`: a for major upgrades or architectural changes, b for significant feature changes or improvements, c for bug fixes or minor refinements. Feature and fix PRs bump the version once per round; documentation and design-spec PRs do not bump it. (2026-10-12)
- Never report a check as passed if it was not actually run. Real-device or installer verification follows the task's acceptance criteria; the default execution environment is Linux, so when the required Windows/macOS device is unavailable, record the blocker honestly and never mark it as passed. (2026-10-12; supplemented 2026-11-17)
- Tests must not connect to the real network or use real API keys; use `POINT_FAKE_LLM` and `POINT_USER_DATA`. (2026-10-12)
- Model APIs must go through the unified `LLMProvider` interface; all AI-generated Markdown and Mermaid output must be treated as untrusted content. (2026-10-12)
- Database schema changes must include migration scripts; cross-module conventions (anchors, IPC, model interfaces) and `PRAGMA user_version` are maintained by the designated single owner. (2026-10-12)
- Keep a single UI design specification: paper-tinted background, serif body text, one accent blue, 8px spacing grid, 8px border radius; use only CSS variables defined in `style.css`. Use a custom title bar rather than Electron's default. The layout should be refined without feeling bare. Place design specs in `docs/design/<version>/` and assets in `apps/desktop/build/` or `docs/assets/`. (2026-10-12)
- This role document does not grant new permissions to commit, merge, tag, publish publicly, deploy to production, or send external messages; operate strictly within existing authorization. Cloud Agents are not part of the current plan and must not be treated as an available capability. (2026-11-17)
