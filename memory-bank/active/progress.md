# Progress

Fix Dependabot so a vitest major updates `@vitest/coverage-v8` in the same pull request, and get #188 onto coverage-v8 `^5.1.2`.

**Complexity:** Level 1

## 2026-12-25 - COMPLEXITY-ANALYSIS - COMPLETE

* Work completed
    - Confirmed #192 is open and not resolved on main
    - Confirmed PR #188 still updates only `vitest` to 5.1.2 and leaves `@vitest/coverage-v8` at `^4.1.12`
    - Confirmed CI on #188 fails in coverage with mixed vitest 5.1.2 / coverage-v8 4.1.12
* Decisions made
    - Level 1: isolated Dependabot grouping bug
* Insights
    - The vitest group already exists from #187; grouping alone did not keep coverage-v8 in the major PR
    - Dependabot specificity scores exact `vitest` at 1000 and wildcard `@vitest/*` below the no-pattern `dev-deps-minor-patch` group (500), so coverage-v8 is stolen out of the vitest group
