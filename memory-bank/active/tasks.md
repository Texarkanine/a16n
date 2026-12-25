# Tasks: issue-192

Move `@vitest/coverage-v8` with the vitest Dependabot group, and supersede #188 with a lockstep bump of `vitest` and `@vitest/coverage-v8` to `^5.1.2`.

## Build

- [x] Root cause: Dependabot grouping already fixed on this branch. #188 cannot be edited (`maintainerCanModify: false`) and still has coverage-v8 `^4.1.12`. Recreating #188 only after #193 lands does not satisfy #192.
- [x] Reproduce: bumping workspace `vitest` to `^5.1.2` while leaving coverage-v8 at `^4.1.12` makes `pnpm test:coverage` fail with `Expected string coverage payload, received object`.
- [x] Fix: bump root `@vitest/coverage-v8` and every workspace `vitest` range to `^5.1.2`; refresh `pnpm-lock.yaml`. Keep the Dependabot grouping change.
- [x] Vitest 5 adaptation: hoist `vi.mock('../../src/git-ignore.js')` in `packages/cli/test/commands/convert.test.ts` to module top level. Nested `vi.mock` now throws.
- [x] Verify: `pnpm lint:check`, `pnpm build`, `pnpm test`, `pnpm typecheck`, `pnpm test:coverage` all passed.

## QA

- [x] Semantic review of the rework against the project brief: PASS (KISS, DRY, YAGNI, Completeness, Regression, Integrity, Documentation)
- Advisory: push this branch and rewrite PR #193's body before merge. It still says it does not bump versions and that #188 needs a recreate.
- Advisory: the `.github/dependabot.yaml` comment cites a no-pattern catch-all that no longer exists and does not explain `patterns: ['*']`.
- Advisory: the `packages/cli` SumMem note duplicates part of the root Vitest 5 note.

## Remaining

- [ ] Leave #188 open while its coverage-v8 range stays on 4. This branch supersedes #188 with the lockstep bump.
