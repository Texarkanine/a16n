# Project Brief: Move @vitest/coverage-v8 with the vitest group

**Task ID:** issue-192
**Source:** https://github.com/Texarkanine/a16n/issues/192
**Intent:** Approved as described in the issue.

## User Story

As a maintainer, I want Dependabot's vitest group to bump `@vitest/coverage-v8` to the same major as `vitest`, so a grouped vitest update produces a set that `pnpm test:coverage` can pass.

## Requirements

1. Change the Dependabot setup so a vitest major updates `@vitest/coverage-v8` to the same major in that pull request.
2. Update #188 so the `@vitest/coverage-v8` range is `^5.1.2`.
3. Leave #188 open while coverage-v8 stays on 4.

## Constraints

- The coverage job is already the right check; do not add a new check for this.
- #189 is a separate docs LLM failure and is out of scope.

## Acceptance Criteria

- Dependabot configuration causes a vitest major grouped update to include `@vitest/coverage-v8` at the same major.
- #188's root `@vitest/coverage-v8` range is `^5.1.2` (or #188 is superseded by an equivalent lockstep bump).
- #188 stays open until coverage-v8 is on the same major as vitest.

## Rework

**Initiated:** 2026-12-25
**Reason:** Surviving finding from review of the first cycle.

The first cycle changed Dependabot grouping and left #188 for a later recreate after #193 lands. That does not satisfy the issue. Rework must update #188 so the root `@vitest/coverage-v8` range is `^5.1.2`, or supersede #188 with an equivalent lockstep bump of `vitest` and `@vitest/coverage-v8`. Leave #188 open while coverage-v8 stays on 4.
