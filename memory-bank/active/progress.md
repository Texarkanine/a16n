# Progress

Migrate versioned TypeDoc TypeScript options off deprecated `baseUrl`, drop `ignoreDeprecations: "6.0"`, keep historical API generation working, and remove the workaround note from `memory-bank/techContext.md`.

**Complexity:** Level 2

## 2026-12-25 - COMPLEXITY-ANALYSIS - COMPLETE

* Work completed
    - Confirmed issue #140 remains valid and unresolved on `main`
    - Captured approved intent from the issue into `projectbrief.md`
    - Classified the task as Level 2
* Decisions made
    - Level 2 because this is a self-contained docs-config migration, not a currently crashing product bug, and it needs a short plan for TypeScript 6 `paths` resolution plus a versioned TypeDoc smoke
* Insights
    - Current TypeDoc (`typedoc.json`) already omits `baseUrl`; the debt is isolated to `typedoc.versioned.json`
    - `techContext.md` still documents the `ignoreDeprecations` workaround

## 2026-12-25 - PLAN - COMPLETE

* Work completed
    - Wrote the Level 2 plan in `tasks.md`
    - Identified the TypeScript 6 migration: prepend `../..` to versioned `paths`, drop `baseUrl` and `ignoreDeprecations`
* Decisions made
    - Verify with TypeDoc generation smokes (HEAD engine + retained `@a16njs/engine@0.8.1`), not JSON-key assertions
    - Keep the existing alias set; do not add `plugin-a16n` / `plugin-agentsmd` unless the smoke requires it
* Insights
    - `packages/docs` and `packages/engine` are sibling directories, so rewritten `../../packages/...` mappings resolve from either TypeDoc config base or `--tsconfig` base

