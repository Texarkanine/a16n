# @a16njs/engine

## [1.0.2](https://github.com/Texarkanine/a16n/compare/@a16njs/engine@1.0.1...@a16njs/engine@1.0.2) (2026-12-25)


### Bug Fixes

* **ci:** keep coverage-v8 lockstep with vitest ([#193](https://github.com/Texarkanine/a16n/issues/193)) ([cf3d2d0](https://github.com/Texarkanine/a16n/commit/cf3d2d0418ff73fc25ace02df7847eb2da217743))

## [1.0.1](https://github.com/Texarkanine/a16n/compare/@a16njs/engine@1.0.0...@a16njs/engine@1.0.1) (2026-08-20)


### Bug Fixes

* **models:** clear leftover oxlint unused-vars in models and engine [[#160](https://github.com/Texarkanine/a16n/issues/160)] ([#165](https://github.com/Texarkanine/a16n/issues/165)) ([cd34396](https://github.com/Texarkanine/a16n/commit/cd343962ac18f1f09927489612d902784b71827f))

## [1.0.0](https://github.com/Texarkanine/a16n/compare/@a16njs/engine@0.8.1...@a16njs/engine@1.0.0) (2026-06-13)


### Bug Fixes

* **release:** Wave B — promote engine + plugins to 1.0.0, re-pin agentsmd to models@1.0.0 ([#125](https://github.com/Texarkanine/a16n/issues/125)) ([d55fa92](https://github.com/Texarkanine/a16n/commit/d55fa9289bac5193187f5cd24f5ff8138d5c94cd))

## [0.8.1](https://github.com/Texarkanine/a16n/compare/@a16njs/engine@0.8.0...@a16njs/engine@0.8.1) (2026-06-13)


### Bug Fixes

* **deps:** resolve all open Dependabot security alerts ([#117](https://github.com/Texarkanine/a16n/issues/117)) ([50e754f](https://github.com/Texarkanine/a16n/commit/50e754fc5d122380e9cf6b43ec2a3096a6fcc14a))

## [0.8.0](https://github.com/Texarkanine/a16n/compare/@a16njs/engine@0.7.0...@a16njs/engine@0.8.0) (2026-04-21)


### Features

* **engine,models,plugin-cursor,plugin-claude,docs:** AgentSkillIO path-rewrites via WrittenFile.sourcePaths; bounded ride-along ref rewrite in scripts/ and references/; buildMapping collision warnings; empty sourcePaths hardening; docs for plugins and --rewrite-path-refs ([d7fbe10](https://github.com/Texarkanine/a16n/commit/d7fbe10f2c8c9184495c08158e5ac39469bc6eff))


### Bug Fixes

* AgentSkillIO path rewrites + rule filename case + CLI symlink detection ([#84](https://github.com/Texarkanine/a16n/issues/84)) ([d7fbe10](https://github.com/Texarkanine/a16n/commit/d7fbe10f2c8c9184495c08158e5ac39469bc6eff))
* **cli:** symlink-safe ESM main-module detection using statSync device+inode instead of realpathSync string compare ([d7fbe10](https://github.com/Texarkanine/a16n/commit/d7fbe10f2c8c9184495c08158e5ac39469bc6eff))
* **plugin-cursor,plugin-claude:** preserve source basename case for emitted rule files; plugin-local case-insensitive collision safety without changing @a16njs/models getUniqueFilename ([d7fbe10](https://github.com/Texarkanine/a16n/commit/d7fbe10f2c8c9184495c08158e5ac39469bc6eff))

## [0.7.0](https://github.com/Texarkanine/a16n/compare/@a16njs/engine@0.6.1...@a16njs/engine@0.7.0) (2026-03-06)


### Features

* various polish ([#79](https://github.com/Texarkanine/a16n/issues/79)) ([c42cc28](https://github.com/Texarkanine/a16n/commit/c42cc28731013ae34a767bc1a9a47bc526150e7e))

## [0.6.1](https://github.com/Texarkanine/a16n/compare/@a16njs/engine@0.6.0...@a16njs/engine@0.6.1) (2026-02-19)


### Bug Fixes

* trailing PR feedback from discovery fixes ([#62](https://github.com/Texarkanine/a16n/issues/62)) ([38348fa](https://github.com/Texarkanine/a16n/commit/38348fa0ad415bd62a720497896451b6dff14aef))

## [0.6.0](https://github.com/Texarkanine/a16n/compare/@a16njs/engine@0.5.0...@a16njs/engine@0.6.0) (2026-02-17)


### Features

* make the plugin infrastructure real and good ([#59](https://github.com/Texarkanine/a16n/issues/59)) ([e3d1190](https://github.com/Texarkanine/a16n/commit/e3d1190f3097c57f56cb889881f6fdc6efb2f1cb))

## [0.5.0](https://github.com/Texarkanine/a16n/compare/@a16njs/engine@0.4.0...@a16njs/engine@0.5.0) (2026-02-08)


### Features

* control over input/output destinations, and path re-writing accordingly ([#42](https://github.com/Texarkanine/a16n/issues/42)) ([943b9ce](https://github.com/Texarkanine/a16n/commit/943b9ce3220b4b8379919646199dfcfca05aaa64))

## [0.4.0](https://github.com/Texarkanine/a16n/compare/@a16njs/engine@0.3.0...@a16njs/engine@0.4.0) (2026-02-04)


### Features

* Add Codecov coverage tracking with per-package flags ([#31](https://github.com/Texarkanine/a16n/issues/31)) ([228b89f](https://github.com/Texarkanine/a16n/commit/228b89f1c9dfb7a1a7f43d5c9456300e23b30863))


### Bug Fixes

* **docs:** Update package.json homepages to docsite links ([4a5f242](https://github.com/Texarkanine/a16n/commit/4a5f242012ae8d95eb3fb9183b7a64dbd153a83f))

## [0.3.0](https://github.com/Texarkanine/a16n/compare/@a16njs/engine@0.2.0...@a16njs/engine@0.3.0) (2026-02-01)


### Features

* Phase 8 - handle full AgentSkills.io packages AND Claude Code "rules" ([#27](https://github.com/Texarkanine/a16n/issues/27)) ([ab4001e](https://github.com/Texarkanine/a16n/commit/ab4001e9b70045eb6d416a15966b25469bb8ebb3))

## [0.2.0](https://github.com/Texarkanine/a16n/compare/@a16njs/engine@0.1.0...@a16njs/engine@0.2.0) (2026-02-01)


### Features

* **docs:** Fill out docs and make them mostly right ([#25](https://github.com/Texarkanine/a16n/issues/25)) ([e37eba3](https://github.com/Texarkanine/a16n/commit/e37eba3f0b32a013d018b3ecd3f2bf6fa9d26cff))

## [0.1.0](https://github.com/Texarkanine/a16n/compare/@a16njs/engine@0.0.2...@a16njs/engine@0.1.0) (2026-01-28)


### Features

* add npm publishing infrastructure ([#5](https://github.com/Texarkanine/a16n/issues/5)) ([104c8a2](https://github.com/Texarkanine/a16n/commit/104c8a2aacf0837b457e98d8e43816800855b726))
* Phase 5 - gitignore management ([#11](https://github.com/Texarkanine/a16n/issues/11)) ([b39e658](https://github.com/Texarkanine/a16n/commit/b39e6588a5b813f44f0b14aa074fb60374f184d1))
* Phase 6 - --delete-source flag & conditional tense for dry-run actions ([#12](https://github.com/Texarkanine/a16n/issues/12)) ([5899e52](https://github.com/Texarkanine/a16n/commit/5899e52a64209fcfd26dc4c271a68863bb5f463d))
* Phase1 - GlobalPrompt MVP ([592d4c7](https://github.com/Texarkanine/a16n/commit/592d4c7acf44ecbfaf158bb47124d5630b8b1567))
* Task 1 - Monorepo setup with pnpm workspaces ([4016df2](https://github.com/Texarkanine/a16n/commit/4016df2c201c991af6304cda3d0aeb88af252d49))
* Task 7 - Engine with TDD ([c04430b](https://github.com/Texarkanine/a16n/commit/c04430b1c8ba6dd464070b52b53842eaa0b723e4))


### Bug Fixes

* **docs:** Remove erroneous claim of MIT license ([e44260a](https://github.com/Texarkanine/a16n/commit/e44260a941fa2276ff7fdb1c3a7ebdf4f40b122f))
* PR Feedback ([972f2b7](https://github.com/Texarkanine/a16n/commit/972f2b7e26088c4dc0ed255182e80212dda2c6f2))

## 0.0.2

### Patch Changes

- Updated dependencies [051a464]
  - @a16njs/models@0.1.0
