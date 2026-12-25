# Tech Context

TypeScript ESM-only monorepo managed by pnpm workspaces, built with Turborepo, tested with Vitest, and documented with Docusaurus.

## Environment Setup

- Node version pinned in `.nvmrc`
- pnpm version pinned in root `package.json` `packageManager` field
- All packages use `"type": "module"` (ESM-only)
- Minimum Node version declared in root `package.json` `engines` field

## Build Tools

- **pnpm** — workspace dependency management (`pnpm-workspace.yaml` includes `packages/*`)
- **Turborepo** — build orchestration and caching (`turbo.json`); `test` depends on `build`
- **TypeScript** — strict mode, composite projects for monorepo references
- **Docusaurus** — documentation site in `packages/docs/` (`docusaurus.config.ts`); excluded from default `pnpm build` (use `pnpm build:full` to include). LLM indexes via `docusaurus-plugin-llms` (options from `scripts/llms-plugin-options.ts`); local `docs:dev:*` also runs `docs:llms:static` because the plugin is postBuild-only. Versioned API gen applies per-package major retention in `scripts/generate-versioned-api.ts`; versioned TypeDoc config sets `ignoreDeprecations: "6.0"` because it still uses deprecated `baseUrl` under TypeScript 6.

## Testing Process

- **Vitest** — unit and integration tests; `pnpm test` (via Turbo) is canonical and always runs Vitest inside each package directory using each package's own `vitest.config.ts`; the root `vitest.config.ts` is a fallback for ad-hoc `npx vitest` invocations. `vitest` and `@vitest/coverage-v8` are exact-version peers: bump both, the root manifest, and `pnpm-lock.yaml` together. Vitest 5 requires `vi.mock`, `vi.unmock`, and `vi.hoisted` at module top level.
- Integration tests use fixture directories (see `test/integration/fixtures/` in each package)
- Full validation: `pnpm install && pnpm build && pnpm test && pnpm typecheck && pnpm lint:check`. Root `pnpm lint` / `pnpm lint:fix` run `oxlint --fix` (`.oxlintrc.json`, correctness as error). `pnpm lint:check` is check-only: husky pre-commit and CI both run it and fail on leftover correctness errors. In a git worktree that shares a parent `.git`, use `HUSKY=0 pnpm install` so husky does not write shared `core.hooksPath`.
- TDD process and test-running practices are defined in `.cursor/rules/shared/always-tdd.mdc` and `.cursor/rules/shared/test-running-practices.mdc` — do not duplicate those here

## CI/CD

- **ci.yaml** — lint (`pnpm lint:check`), build, typecheck, test with coverage, docs build, Codecov upload (per-package flags) on PRs and pushes to main. CI install sets `HUSKY=0` so `prepare` does not install git hooks on the runner.
- **release.yaml** — Release-Please automation for semantic versioning; publishes via `pnpm --filter publish` (OIDC trusted publishing). Release-Please only cuts a release for a package when a commit touches that package's path — per-package `release-as` overrides the version *if* a release is cut but does not force inclusion. The canonical "add a new publishable package" runbook (traps, first-publish OIDC bootstrap, post-publish verification) lives in `CONTRIBUTING.md`
- **docs.yaml** — deploy Docusaurus to GitHub Pages
- **release-lockfile-sync.yaml** — sync pnpm lockfile after releases

## Design System

- **Docs site chrome:** Texarkanine paper/ember Infima tokens in `packages/docs/src/css/custom.css` (cream light / warm charcoal dark). Color mode follows OS preference via `themeConfig.colorMode.respectPrefersColorScheme` in `packages/docs/docusaurus.config.ts`.


## Notable Technical Decisions

- Cursor `.mdc` frontmatter is parsed with a hand-rolled parser, not YAML, because Cursor's format is not standards-compliant YAML
- Skill `SKILL.md` frontmatter (Claude and Cursor) and Claude rule frontmatter are parsed with `gray-matter`
- `@a16njs/glob-hook` is a standalone utility package for Claude Code hooks; it is **not** used by the conversion pipeline (FileRules are emitted as native `.claude/rules/*.md` with `paths:` frontmatter)
- Generated IR artifacts (when converting to/from the `a16n` format) are written under `.a16n/`
- The `--delete-source` flag is conservative: it only deletes sources that were fully consumed during conversion
- IR version is tracked via `CURRENT_IR_VERSION` in `@a16njs/models`; `areVersionsCompatible()` warns on mismatch but still processes items
