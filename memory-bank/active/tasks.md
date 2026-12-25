# Task: issue-140-typedoc-baseurl

* Task ID: issue-140
* Complexity: Level 2
* Type: simple enhancement (docs toolchain migration)

Migrate `packages/docs/typedoc.versioned.json` off deprecated TypeScript `compilerOptions.baseUrl`, drop `ignoreDeprecations: "6.0"`, keep historical workspace `paths` resolving, prove versioned TypeDoc still generates for a retained engine tag, and remove the workaround note from `memory-bank/techContext.md`.

Issue: https://github.com/Texarkanine/a16n/issues/140

## Test Plan (TDD)

### Behaviors to Verify

- Versioned TypeDoc generate for `@a16njs/engine` using `typedoc.versioned.json`, run with cwd `packages/docs` → process succeeds and output contains no `TS5101`
- Same generate after checking out retained tag `@a16njs/engine@0.8.1` sources for `packages/engine/src` and `packages/models/src` (then restoring those paths to HEAD) → process succeeds and output contains no `TS5101`
- Current TypeDoc path (`typedoc.json`, no `baseUrl`) → remains unused by this change
- Edge: TypeDoc/TypeScript still resolves `@a16njs/models` from engine sources through the rewritten `paths` (generation failure or unresolved-module errors fail the smoke)
- Docs Vitest suite and Oxlint remain green: `pnpm --filter docs test` and `pnpm lint:check`

Do **not** add a test that only asserts JSON keys in `typedoc.versioned.json`; that is a change-detector. The observable contract is successful versioned generation without TS5101.

### Test Infrastructure

- Framework: Vitest (`packages/docs/vitest.config.ts`, `include: ['test/**/*.test.ts']`)
- Test location: `packages/docs/test/`
- Conventions: docs tests cover `scripts/**/*.ts` helpers; `generate-versioned-api.test.ts` currently skips live TypeDoc. Live TypeDoc is verified by smoke, matching the prior docs-llms archive.
- New test files: none required if the smokes below are run and recorded. Optional Vitest that shells the same TypeDoc command is allowed only if it asserts generation success / absence of TS5101, never JSON contents.

HEAD TypeDoc smoke command (always cwd `packages/docs`; TypeDoc resolves `paths` from that cwd):

```bash
npx typedoc --options typedoc.versioned.json --tsconfig ../engine/tsconfig.json --plugin typedoc-plugin-markdown --out /tmp/a16n-typedoc-140-head ../engine/src/index.ts
```

Historical TypeDoc smoke command (same cwd, after the scoped checkout below):

```bash
npx typedoc --options typedoc.versioned.json --tsconfig ../engine/tsconfig.json --plugin typedoc-plugin-markdown --out /tmp/a16n-typedoc-140-engine-081 ../engine/src/index.ts
```

## Implementation Plan

### 1. Rewrite versioned TypeDoc compiler options — executable

- Files: `packages/docs/typedoc.versioned.json`

TypeScript 6 migration ([aka.ms/ts6](https://aka.ms/ts6)): `baseUrl` is no longer required for `paths`. Prepend the old `baseUrl` (`../..`) to each mapping, drop `baseUrl`, drop `ignoreDeprecations`. Keep `rootDir` and the existing alias keys. Do not adopt the advisory overlay/`extends` redesign; that is out of scope for #140.

Target `paths` values (relative, no `baseUrl`):

- `@a16njs/models` → `../../packages/models/src/index.ts`
- `@a16njs/engine` → `../../packages/engine/src/index.ts`
- `@a16njs/glob-hook` → `../../packages/glob-hook/src/index.ts`
- `@a16njs/plugin-cursor` → `../../packages/plugin-cursor/src/index.ts`
- `@a16njs/plugin-claude` → `../../packages/plugin-claude/src/index.ts`

1. Stub tests: no JSON-content tests. From cwd `packages/docs`, run the HEAD TypeDoc smoke command against the current config and record whether it currently succeeds under `ignoreDeprecations`.
2. Stub interface: none (config-only).
3. Write tests and run red: as an uncommitted diagnostic only, delete `compilerOptions.ignoreDeprecations` and leave `baseUrl` and the old `paths` in place. Re-run the HEAD TypeDoc smoke command from cwd `packages/docs`. Expect TS5101 (or equivalent deprecation failure). Do not commit this intermediate. Immediately continue to step 4.
4. Write code and run green: replace the diagnostic file with the full target config (`baseUrl` removed, `ignoreDeprecations` removed, `paths` rewritten). Re-run the HEAD TypeDoc smoke command from cwd `packages/docs`. Require exit 0 and no `TS5101`. Then run `pnpm --filter docs test` and `pnpm lint:check`. Remove `/tmp/a16n-typedoc-140-head` afterward.

The committed production edit is the full target config from step 4. Step 3 exists only to capture the TS5101 red.

### 2. Historical retained-engine smoke — executable

- Files: none (manual scoped git checkout; `generate-versioned-api.ts` helpers are private and `main()` has no single-tag mode)

`@a16njs/engine@0.8.1` is commit `b8ca6f2f6d40795c8c1fe0e0d3018bbecdb2ed2a`. Engine 0.8.1 imports `@a16njs/models`. File lists for `packages/engine/src` (7) and `packages/models/src` (8) match HEAD; only file contents differ, so checkout does not need stale-file deletion.

Git safety: run each `git checkout` as its own command. Do not chain checkout, TypeDoc, or restore with `&&`. Never restore with `git checkout HEAD -- packages` — that would revert `packages/docs/typedoc.versioned.json`.

1. Stub tests: none beyond the smoke commands.
2. Stub interface: none.
3. Write tests and run red: not applicable as a new unit; the smoke is the acceptance check from issue #140.
4. Write code and run green:
   1. `git --no-pager checkout b8ca6f2f6d40795c8c1fe0e0d3018bbecdb2ed2a -- packages/engine/src packages/models/src`
   2. From cwd `packages/docs`, run the historical TypeDoc smoke command. Require exit 0 and no `TS5101`.
   3. `git --no-pager checkout HEAD -- packages/engine/src packages/models/src` even if TypeDoc failed.
   4. `git --no-pager status --porcelain` must still show `packages/docs/typedoc.versioned.json` modified if that edit is uncommitted, and must not show leftover historical engine/models sources.
   5. Remove `/tmp/a16n-typedoc-140-engine-081`.

### 3. Drop the workaround note — prose/policy

- Files: `memory-bank/techContext.md`
- No tests: prose/policy artifact

1. Remove the sentence that versioned TypeDoc sets `ignoreDeprecations: "6.0"` because it still uses deprecated `baseUrl`.
2. Leave the rest of the Docusaurus / retention sentence intact.
3. README has no matching workaround note; no README edit.

## Technology Validation

No new technology - validation not required. TypeScript 6 already documents that `paths` work without `baseUrl` when mappings are relative. TypeDoc `compilerOptions` override the loaded tsconfig ([TypeDoc configuration](https://typedoc.org/options/configuration/#compileroptions)). TypeDoc copies those overrides without `pathsBasePath`, so TypeScript 6 resolves `paths` from `host.getCurrentDirectory()`. All smokes therefore run with cwd `packages/docs`, matching `runTypedoc` in `generate-versioned-api.ts`.

## Dependencies

- Installed `typedoc` in `packages/docs` and TypeScript `^6.0.3`
- Git tag `@a16njs/engine@0.8.1` (`b8ca6f2f6d40795c8c1fe0e0d3018bbecdb2ed2a`)
- Full git history in this worktree

## Challenges & Mitigations

- TypeDoc resolves rewritten `paths` from cwd `packages/docs`. Always invoke the smoke commands from that directory, matching `runTypedoc`.
- Historical smoke mutates `packages/engine/src` and `packages/models/src`. Restore only those paths, as a separate git command, even after TypeDoc failure. Confirm `typedoc.versioned.json` was not reverted.
- Dropping `ignoreDeprecations` without rewriting `paths` reintroduces TS5101. Capture that red as the uncommitted diagnostic in Unit 1 Step 3, then immediately write the full target config in Step 4. Commit only the completed target config.
- `plugin-a16n` and `plugin-agentsmd` are absent from the current `paths` map. Do not expand that map unless the engine smoke fails for a missing alias.

## Pre-Mortem

- Plan assumed `paths` could simply drop `baseUrl` without rewriting targets: TypeScript 6 then treats `packages/models/...` as non-relative (TS5090) or resolves from the wrong directory. The rewrite step prepends the old `baseUrl`.
- Plan verified only HEAD engine sources: historical tags are the reason the versioned config exists. The 0.8.1 smoke covers that.
- Plan treated a JSON assertion as the test: that would stay green or red independently of generation. Smokes assert TypeDoc success and absence of TS5101.
- Restore used `git checkout HEAD -- packages`: that would wipe the versioned config edit. Restore is scoped to engine/models sources only.
- Plan referenced private generator helpers or a one-tag CLI that does not exist: Unit 2 now lists the exact git and TypeDoc commands.

## Status

- [x] Initialization complete
- [x] Test planning complete (TDD)
- [x] Implementation plan complete
- [x] Technology validation complete
- [x] Pre-Mortem complete
- [x] Preflight
- [x] Build
- [x] QA

## QA Results

**Result: PASS** (status: `memory-bank/active/.qa-validation-status`)

- All 4 acceptance criteria verified first-hand: `baseUrl` and `ignoreDeprecations` gone from `typedoc.versioned.json` with no broader silence anywhere; HEAD and `@a16njs/engine@0.8.1` smokes independently re-run during QA, both exit 0 with no TS5101; sources restored and tree clean.
- Semantic review clean: minimal config-only diff (KISS/DRY/YAGNI), all 3 units complete with no stubs or debris, diagnostic red correctly uncommitted, `techContext.md` note trimmed precisely, READMEs confirmed free of the workaround note.
- Advisory (non-blocking, carried from Preflight): `typedoc.versioned.json` is unexercised on PRs (`ci.yaml` runs only `docs:build:current`); a ~3s Vitest smoke would guard it. Out of scope for #140; follow-up issue candidate at Reflect/Archive.
