---
task_id: issue-140
complexity_level: 2
date: 2026-12-25
status: completed
---

# TASK ARCHIVE: Migrate versioned TypeDoc off deprecated `baseUrl`

## SUMMARY

Versioned TypeDoc generation now resolves workspace packages through relative `paths` with no `compilerOptions.baseUrl` and no `ignoreDeprecations`. `packages/docs/typedoc.versioned.json` prepends the old `../..` base to each `@a16njs/*` mapping. HEAD and retained `@a16njs/engine@0.8.1` smokes succeeded without TS5101. `memory-bank/techContext.md` no longer documents the silence workaround. Tracked as [#140](https://github.com/Texarkanine/a16n/issues/140). Pull request: https://github.com/Texarkanine/a16n/pull/194 (`fix(docs): migrate versioned TypeDoc off deprecated baseUrl`), open on `fix/issue-140-typedoc-baseurl` at archive time.

## REQUIREMENTS

1. Migrate `packages/docs/typedoc.versioned.json` off deprecated TypeScript `compilerOptions.baseUrl`.
2. Remove `ignoreDeprecations: "6.0"` rather than replacing it with a broader silence.
3. Keep versioned TypeDoc able to resolve the workspace path mappings that historical generation currently relies on.
4. Update `memory-bank/techContext.md` (and README notes if any) so they no longer document the silence-as-workaround.

Acceptance: `typedoc.versioned.json` no longer sets `baseUrl`; `ignoreDeprecations: "6.0"` is gone; versioned TypeDoc smoke succeeds for at least one retained engine tag; no new TS5101 (or equivalent) on the versioned generate path.

Out of scope: current TypeDoc (`typedoc.json`, already without `baseUrl`); overlay/`extends` redesign; a permanent Vitest live smoke.

## IMPLEMENTATION

Config-only change in `packages/docs/typedoc.versioned.json`: dropped `ignoreDeprecations` and `baseUrl`; kept `rootDir`; rewrote the five existing alias targets from `packages/<pkg>/src/index.ts` to `../../packages/<pkg>/src/index.ts`. Did not add `plugin-a16n` or `plugin-agentsmd` to the map. Did not adopt the advisory `"extends": ["./typedoc.json"]` overlay.

`memory-bank/techContext.md` Docusaurus bullet: removed the sentence that versioned TypeDoc sets `ignoreDeprecations: "6.0"` because it still uses deprecated `baseUrl`. Left the per-package major retention sentence intact. Root and docs READMEs had no matching note.

The uncommitted TDD diagnostic (strip `ignoreDeprecations` only, leave old `baseUrl`/`paths`) reproduced TS5101 and was not committed.

## TESTING

No JSON-key change-detector tests. Observable contract: TypeDoc generate from cwd `packages/docs` using `typedoc.versioned.json`.

- HEAD smoke: `npx typedoc --options typedoc.versioned.json --tsconfig ../engine/tsconfig.json --plugin typedoc-plugin-markdown --out /tmp/a16n-typedoc-140-head ../engine/src/index.ts` — exit 0, no TS5101.
- Historical smoke: scoped checkout of `packages/engine/src` and `packages/models/src` at `@a16njs/engine@0.8.1` (`b8ca6f2f6d40795c8c1fe0e0d3018bbecdb2ed2a`), same TypeDoc command to `/tmp/a16n-typedoc-140-engine-081`, then restore only those source paths — exit 0, no TS5101.
- Build also ran full `pnpm test`, `pnpm build`, `pnpm typecheck`, and `pnpm lint:check`.
- `/niko-preflight` first FAIL (fixable) on restore-scope, private generator helpers, and TDD-red vs one-unit landing; re-plan then PASS WITH ADVISORY.
- `/niko-qa` PASS: independently re-ran both smokes; sources restored; tree clean. Two remaining TypeDoc warnings (types referenced but not included in docs) are pre-existing documentation-coverage warnings.

## LESSONS LEARNED

- TypeDoc copies `compilerOptions` overrides without `pathsBasePath`, so TypeScript 6 resolves versioned `paths` from the process cwd. Smokes and `runTypedoc` in `generate-versioned-api.ts` must run from `packages/docs`.
- Historical TypeDoc smokes must restore only the checked-out source trees. `git checkout HEAD -- packages` would also revert `packages/docs/typedoc.versioned.json`.
- Dropping `baseUrl` without rewriting `paths` targets is not enough: TypeScript 6 treats un-prefixed `packages/models/...` as non-relative (TS5090) or resolves from the wrong directory. Prepend the old `baseUrl`.
- Preflight’s live TypeDoc check caught plan defects that a JSON-only review would have missed. Keep versioned-config work gated on an actual generate smoke.

## PROCESS IMPROVEMENTS

When a plan restores git paths after a historical smoke, name the exact source trees and forbid `git checkout HEAD -- packages`. When generator helpers are private and `main()` has no single-tag mode, list the git and TypeDoc commands instead of inventing a CLI.

## TECHNICAL IMPROVEMENTS

`typedoc.versioned.json` remains unexercised on PRs: `ci.yaml` runs only `docs:build:current` (`typedoc.json`). A ~3s HEAD-only Vitest live smoke would close that hole. A wildcard `@a16njs/*` overlay would reduce alias drift. Both were left out of scope for #140.

## NEXT STEPS

Follow-up candidates, not part of this task: a permanent Vitest live smoke for `typedoc.versioned.json`; optional overlay/`extends` redesign. Merge PR #194 when ready.
