# Project Brief

## User Story

As a docs maintainer, I want versioned TypeDoc generation to resolve TypeScript modules without the deprecated `compilerOptions.baseUrl` option, so that historical API docs keep generating under TypeScript 6 without silencing TS5101 via `ignoreDeprecations`.

## Use-Case(s)

### Use-Case 1

A maintainer runs the versioned API generation path (`docs:gen:api:versioned` / `apidoc:versioned` / `docs:build:all`) for a retained engine tag. TypeDoc loads `packages/docs/typedoc.versioned.json` and succeeds without TS5101.

### Use-Case 2

A maintainer reads `memory-bank/techContext.md` and finds no remaining instruction that versioned TypeDoc must set `ignoreDeprecations: "6.0"` because of `baseUrl`.

## Requirements

1. Migrate `packages/docs/typedoc.versioned.json` off deprecated TypeScript `compilerOptions.baseUrl`.
2. Remove `ignoreDeprecations: "6.0"` rather than replacing it with a broader silence.
3. Keep versioned TypeDoc able to resolve the workspace path mappings that historical generation currently relies on.
4. Update `memory-bank/techContext.md` (and README notes if any) so they no longer document the silence-as-workaround.

## Constraints

1. Non-versioned / current TypeDoc config (`packages/docs/typedoc.json`) already works without `baseUrl` and is out of scope except as a comparison.
2. Do not replace `ignoreDeprecations: "6.0"` with a broader deprecation silence.
3. Intent is the approved description of [issue #140](https://github.com/Texarkanine/a16n/issues/140).

## Acceptance Criteria

1. `typedoc.versioned.json` no longer sets `compilerOptions.baseUrl`.
2. `ignoreDeprecations: "6.0"` is removed (not replaced with a broader silence).
3. Versioned TypeDoc smoke succeeds for at least one retained engine tag (same path as `docs:gen:api:*` / versioned build).
4. No new TS5101 (or equivalent) failures on the versioned generate path.
