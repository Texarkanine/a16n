# Tasks: issue-192

Move `@vitest/coverage-v8` with the vitest Dependabot group.

## Build

- [x] Root cause: Dependabot already groups `vitest` and `@vitest/*`, but group specificity scores exact `vitest` at 1000 and wildcard `@vitest/*` below a no-pattern catch-all (500). `@vitest/coverage-v8` is assigned to `dev-deps-minor-patch`, majors are rejected there, and the vitest-group PR (#188) updates only `vitest`.
- [x] No product test: a Dependabot YAML assertion would be a change-detector. Coverage CI is already the lockstep check.
- [x] Fix `.github/dependabot.yaml`: name `@vitest/coverage-v8` exactly in the vitest group; give catch-all groups `patterns: ['*']` so wildcard members are not stolen.
- [x] Verify: `pnpm lint:check`, `pnpm build`, `pnpm test`, `pnpm typecheck`, `pnpm test:coverage` all passed.

## QA

- [x] Semantic review against plan: PASS (KISS, DRY, YAGNI, Completeness, Regression, Integrity, Documentation)

## Remaining

- [ ] After this config lands on main, recreate #188 so `@vitest/coverage-v8` moves to `^5.1.2`. Leave #188 open until that happens.
