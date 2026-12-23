# Point Repository Conventions

Point is an Electron desktop application (Windows / macOS) for importing documents, selecting content for AI to explain, and organizing notes. It is a pnpm monorepo: `packages/core` is a pure TypeScript core with no Electron dependency, and `apps/desktop` contains main / preload / renderer.

## Required Records
Write records according to [`agents/skills/project-records`](agents/skills/project-records/SKILL.md):
- Modifying repository files → `docs/work-logs/` Work Log
- Reviewing a PR → `docs/code-reviews/` Code Review
- Before opening a PR → `docs/pull-requests/` PR Record (also used as the PR description)

## Common Commands
- `pnpm dev`: run locally
- `pnpm lint` / `pnpm typecheck` / `pnpm test` / `pnpm e2e`

## Versioning
`va.b.c`: a for major upgrades or architectural changes, b for significant feature changes or improvements, c for bug fixes or minor refinements. Feature and fix PRs bump the version; documentation and design-spec PRs do not.
