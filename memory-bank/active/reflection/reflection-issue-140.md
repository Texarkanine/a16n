---
task_id: issue-140
date: 2026-12-25
complexity_level: 2
---

# Reflection: issue-140-typedoc-baseurl

## Summary

Versioned TypeDoc now resolves workspace packages through relative `paths` with no `baseUrl` and no `ignoreDeprecations`. HEAD and retained `@a16njs/engine@0.8.1` smokes succeeded without TS5101, and QA passed.

## Requirements vs Outcome

All four acceptance criteria were met. `typedoc.versioned.json` no longer sets `baseUrl` or `ignoreDeprecations`. Historical generation still maps `@a16njs/*` to checked-out sources. `techContext.md` no longer documents the silence workaround. README had no matching note. The advisory overlay/`extends` redesign and a permanent Vitest live smoke were left out of scope.

## Plan Accuracy

The first plan failed preflight on three operational defects: restoring `packages/` would have reverted the config edit, generator helpers are private, and the TDD red step contradicted “land as one unit.” The revised plan matched the build. TypeDoc resolving `paths` from cwd `packages/docs` was the load-bearing detail.

## Build & QA Observations

Build followed the revised plan. Stripping `ignoreDeprecations` alone reproduced TS5101; the rewritten config generated cleanly for HEAD and engine 0.8.1. QA independently re-ran both smokes and passed. No implementation rework was required.

## Insights

### Technical
- TypeDoc copies `compilerOptions` overrides without `pathsBasePath`, so TypeScript 6 resolves versioned `paths` from the process cwd. Smokes and `runTypedoc` must run from `packages/docs`.
- Historical TypeDoc smokes must restore only the checked-out source trees. `git checkout HEAD -- packages` would also revert `packages/docs/typedoc.versioned.json`.

### Process
- Preflight’s live TypeDoc check caught plan defects that a JSON-only review would have missed. Keep versioned-config work gated on an actual generate smoke.

### Million-Dollar Question

If versioned TypeDoc had been designed after TypeScript 6, `typedoc.versioned.json` would still be a thin overlay of relative `paths` onto historical sources, because current TypeDoc already uses per-package tsconfigs and does not need those mappings. A wildcard `@a16njs/*` overlay would reduce alias drift, but that is a separate cleanup from removing `baseUrl`.
