# Task: issue-140-typedoc-baseurl

* Task ID: issue-140
* Complexity: Level 2
* Type: simple enhancement (docs toolchain migration)

Migrate `packages/docs/typedoc.versioned.json` off deprecated TypeScript `compilerOptions.baseUrl`, drop `ignoreDeprecations: "6.0"`, keep historical workspace `paths` resolving, prove versioned TypeDoc still generates for a retained engine tag, and remove the workaround note from `memory-bank/techContext.md`.

Issue: https://github.com/Texarkanine/a16n/issues/140

## Test Plan (TDD)

### Behaviors to Verify

- Versioned TypeDoc generate for `@a16njs/engine` using `typedoc.versioned.json` → process succeeds and output contains no `TS5101`
- Same generate after checking out retained tag `@a16njs/engine@0.8.1` (then restoring HEAD) → process succeeds and output contains no `TS5101`
- Current TypeDoc path (`typedoc.json`, no `baseUrl`) → remains unused by this change and is not required to be retested beyond existing docs scripts
- Edge: TypeDoc/TypeScript still resolves `@a16njs/models` from engine sources through the rewritten `paths` (generation failure or unresolved-module errors fail the smoke)

Do **not** add a test that only asserts JSON keys in `typedoc.versioned.json`; that is a change-detector. The observable contract is successful versioned generation without TS5101.

### Test Infrastructure

- Framework: Vitest (`packages/docs/vitest.config.ts`, `include: ['test/**/*.test.ts']`)
- Test location: `packages/docs/test/`
- Conventions: docs tests cover `scripts/**/*.ts` helpers; `generate-versioned-api.test.ts` currently skips live TypeDoc. Live TypeDoc is verified by smoke, matching the prior docs-llms archive.
- New test files: none required if the smokes below are run and recorded. Optional Vitest that shells the same TypeDoc command is allowed only if it asserts generation success / absence of TS5101, never JSON contents.

## Implementation Plan

### 1. Rewrite versioned TypeDoc compiler options — executable

- Files: `packages/docs/typedoc.versioned.json`

TypeScript 6 migration ([aka.ms/ts6](https://aka.ms/ts6)): `baseUrl` is no longer required for `paths`. Prepend the old `baseUrl` (`../..`) to each mapping, drop `baseUrl`, drop `ignoreDeprecations`. Keep `rootDir` and the existing alias keys.

Target `paths` values (relative, no `baseUrl`):

- `@a16njs/models` → `../../packages/models/src/index.ts`
- `@a16njs/engine` → `../../packages/engine/src/index.ts`
- `@a16njs/glob-hook` → `../../packages/glob-hook/src/index.ts`
- `@a16njs/plugin-cursor` → `../../packages/plugin-cursor/src/index.ts`
- `@a16njs/plugin-claude` → `../../packages/plugin-claude/src/index.ts`

1. Stub tests: no JSON-content tests. Record the current failing/passing baseline by running the HEAD TypeDoc command below and capturing whether TS5101 appears.
2. Stub interface: none (config-only).
3. Write tests and run red: run from `packages/docs`:
   `npx typedoc --options typedoc.versioned.json --tsconfig ../engine/tsconfig.json --plugin typedoc-plugin-markdown --out /tmp/a16n-typedoc-140-head ../engine/src/index.ts`
   After `ignoreDeprecations` is removed and before `paths` are rewritten, this command is expected to fail with TS5101 or unresolved mappings. Capture that red if the implementation is done as two edits; if both edits land together, the red is the pre-change baseline only when the silence is stripped in isolation during diagnosis.
4. Write code and run green: apply the target config, re-run the same command, require exit 0 and no `TS5101`.

### 2. Historical retained-engine smoke — executable

- Files: none (uses `packages/docs/scripts/generate-versioned-api.ts` checkout/restore behavior)

1. Stub tests: none beyond the smoke command.
2. Stub interface: none.
3. Write tests and run red: not applicable as a new unit; the smoke is the acceptance check from issue #140.
4. Write code and run green: check out `@a16njs/engine@0.8.1` sources the same way `generateForVersion` does (`git checkout <tag-commit> -- packages/*/src` via the existing script helpers, or a one-tag invocation), run the versioned TypeDoc command for engine, then restore HEAD with `git checkout HEAD -- packages`. Require success and no TS5101. Always restore even if TypeDoc fails. Do not leave the worktree on historical sources.

### 3. Drop the workaround note — prose/policy

- Files: `memory-bank/techContext.md`
- No tests: prose/policy artifact

1. Remove the sentence that versioned TypeDoc sets `ignoreDeprecations: "6.0"` because it still uses deprecated `baseUrl`.
2. Leave the rest of the Docusaurus / retention sentence intact.
3. README has no matching workaround note; no README edit.

## Technology Validation

No new technology - validation not required. TypeScript 6 already documents that `paths` work without `baseUrl` when mappings are relative. TypeDoc `compilerOptions` override the loaded tsconfig ([TypeDoc configuration](https://typedoc.org/options/configuration/#compileroptions)).

## Dependencies

- Installed `typedoc` in `packages/docs` and TypeScript `^6.0.3`
- Git tags for retained engine versions, including `@a16njs/engine@0.8.1`
- Full git history in this worktree

## Challenges & Mitigations

- Path resolution base may be `packages/docs` (typedoc config / cwd) or `packages/engine` (`--tsconfig`). Both directories are siblings under `packages/`, and the rewritten `../../packages/...` mappings resolve to the same files from either. If the first green run fails module resolution, retry with sibling-relative `../models/src/index.ts` mappings and record which base TypeDoc used.
- Historical smoke mutates package sources via `git checkout`. Always restore HEAD; verify `git status` is clean afterward except for intended docs/memory-bank edits.
- Dropping `ignoreDeprecations` without rewriting `paths` reintroduces TS5101. Land the config change as one unit, then smoke.
- `plugin-a16n` and `plugin-agentsmd` are absent from the current `paths` map. Do not expand that map unless the engine smoke fails for a missing alias.

## Pre-Mortem

- Plan assumed `paths` could simply drop `baseUrl` without rewriting targets: TypeScript 6 then treats `packages/models/...` as non-relative (TS5090) or resolves from the wrong directory. The rewrite step prepends the old `baseUrl`.
- Plan verified only HEAD engine sources: historical tags are the reason the versioned config exists. The 0.8.1 smoke covers that.
- Plan treated a JSON assertion as the test: that would stay green or red independently of generation. Smokes assert TypeDoc success and absence of TS5101.
- Restore skipped after a failed historical smoke: later work would run against old sources. Restore is mandatory in the smoke step.

## Status

- [x] Initialization complete
- [x] Test planning complete (TDD)
- [x] Implementation plan complete
- [x] Technology validation complete
- [x] Pre-Mortem complete
- [ ] Preflight
- [ ] Build
- [ ] QA
