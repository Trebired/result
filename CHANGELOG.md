# Changelog

## 1.4.2

- Raised the dependency ranges to the current releases: `@trebired/logger-adapter` to `^0.8.2`, `@trebired/utils` to `^0.9.7`.
- Moved the repository's own Code Discipline config to `@trebired/code-discipline` 8 and the named preset `@trebired/configs/code-discipline/preset_01` from `@trebired/configs` 0.6.0.

## 1.4.1

- Moved to `@trebired/logger-adapter` 0.6.0, which depends on `@trebired/logger` 3.0.0.
- Updated the shipped `.trebired/logger/config.ts` `forVersion` to `3.0.0`. The logger checks `forVersion` by major and minor version, so under `@trebired/logger` 3.0 the old `2.7.0` value failed the check and this package's log prefix was dropped.

## 1.4.0

- Added the `translate({ bundle, key, language, variables })` responder hook and the `ResultTranslateInput` type. It runs before the built-in lookup, so an application can hand result messages to a full formatter such as `@trebired/i18n`. The built-in lookup only reads string templates, so a plural message (`{ one, few, many, other }`) or a grammar pipe in a result bundle printed the key instead of the text. Returning `null`, `undefined` or an empty string falls back to the built-in lookup, so responders without the hook behave as before.

## 1.3.2

- Changed the verification scripts and examples to print through `@trebired/logger-adapter` instead of `console` and `process.stdout`.

## 1.3.1

- Updated the shipped `.trebired/logger/config.ts` `forVersion` to `2.7.0` and the `@trebired/code-discipline` / `@trebired/configs` ranges to `^7.2.0` / `^0.4.0`. The logger config named an older release, so under `@trebired/logger` 2.7 the version check threw and this package's log prefix was dropped.

## 1.3.0

- Changed the `forVersion` check to pass the config object to `resolveForVersion()`, which `@trebired/utils` 0.9.0 requires. A config that does not declare `forVersion` as its first key now fails instead of loading.
- Updated the `@trebired/utils` dependency range to `^0.9.0`.

## 1.2.8

### Changed

- Moved the `@trebired/utils` dependency range from `^0.6.0` to `^0.8.0`, matching the rest of
  the `@trebired` packages. For 0.x versions those two ranges are disjoint (`>=0.6.0 <0.7.0` vs
  `>=0.8.0 <0.9.0`), so any project combining this package with one already on `^0.8.0`
  (`@trebired/frontend`, `@trebired/uploads`, `@trebired/env`, `@trebired/security`) resolved two
  copies of `@trebired/utils` — a hoisted 0.6.x alongside a nested 0.8.x — duplicating code and
  letting app-level imports of `@trebired/utils` silently resolve to a different copy than this
  package used internally. Nothing this package uses changed across those releases; the only
  breaking change in 0.8.0 was the env module moving to `@trebired/env`, which this package does
  not import.

## 1.2.7

- Updated the logger-adapter dependency so result logging uses the current shared adapter release.

## 1.2.6

- Removed dead `config.creator` from `package.json`.
- Updated shared utilities to `@trebired/utils@^0.6.0` and replaced the removed `readPackageIdentity()` with `readPackageJsonUrl()` + `readOrganizationIdentity()` + `packageSlug()`/`joinLogGroup()`. No change to exported metadata values.

## 1.2.3

- Updated shared utilities to `@trebired/utils@^0.4.4`.

All notable changes to `@trebired/result` will be documented here.

This project follows semantic versioning once published.

## 1.2.2

- Updated shared utilities to `@trebired/utils@^0.4.3`.
- Replaced local config normalization and package metadata helpers with shared utilities.

## 1.2.0

- Updated the shared Trebired config dependency to `@trebired/configs@^0.1.2`.
- Added public `.trebired/result/config.ts` support through `@trebired/result/config`.
- Result responders and tracing now merge package config defaults before caller options.

## 1.1.11

- Adopted the external `@trebired/configs` preset and updated Code Discipline tooling to `@trebired/code-discipline@^6.0.9`.

## 1.1.10

- Updated the Code Discipline devDependency and lockfile to public `@trebired/code-discipline@^5.5.2`.
## 1.1.9

- Adopted the shared Trebired Code Discipline preset so package configs only keep repo-specific policy.
- Updated the Code Discipline devDependency and lockfile to public `@trebired/code-discipline@^5.5.1`.

## 1.1.8

- Updated the package Code Discipline config to the platform-aligned rule set, including formatting, redundant path segment cleanup, removable comment checks, structural blank lines, and dry checks.
- Updated the Code Discipline devDependency and lockfile to the current public `@trebired/code-discipline@^5.3.0`.

## 1.1.7

- Refreshed package dependency ranges and lockfile state with `bun update` after adopting the `.trebired/code-discipline` structure.

## 1.1.6

- Moved Code Discipline config, alias-map state, generated tsconfig paths, and reports to `.trebired/code-discipline/`.
- Updated the `@trebired/code-discipline` devDependency to `^4.10.0`.

## 1.1.5

- Updated Code Discipline configuration to the `imports` rule with dead import removal enabled.
- Updated result log group metadata fallback so package-owned logs stay under the organization root when package metadata is unavailable.
- Updated internal package dependency ranges to the current published sibling releases.

## 1.1.4

- Fixed a broken published-package build: a fresh checkout has no committed `.code-discipline/generated/` output, and nothing regenerated it before `typecheck`/`build`, so every internal `#hash` import failed to resolve. `typecheck` and `build` now run `prepare:generated` first.
- Standardized package metadata (author field, config-driven organization name, dropped the Node engine constraint) and migrated `.code-discipline/config.ts` to `defineCodeDisciplineConfig`.
- Normalized README structure and removed the license footer.
- Updated the `@trebired/code-discipline` devDependency to 4.8.0.

## 1.1.2

- Added package-owned organization metadata and derived result responder and trace log groups from `package.json`.
- Updated internal package dependency ranges to the current sibling package releases.

## 1.1.1

- Changed the generic error builder to `result.error(status_code, status, payload)` so custom HTTP statuses read consistently.
- Added status helper builders for unprocessable entity, rate limiting, upstream failures, unavailable services, and gateway timeouts.

## 1.1.0

- Replaced the old raw result code field with mandatory `status_code` values across builders, responder payloads, and tracing records.
- Changed builders so the first argument is always the app/result/i18n status code and the second argument splits reserved `message`, `data`, `details`, and `redirect` fields from metadata.
- Updated responders to localize by `status_code`, return localized `message: string | null`, and use sane text/render fallbacks when messages are disabled.

## 1.0.3

- Removed dead test scripts and stale test commands from publish workflows and maintainer docs.
- Standardized package metadata ordering and contributing guidance around the Trebired writing style.

## 1.0.2

- Removed package test suites and banned committed `*.spec.ts`/`*.spec.tsx` files through Code Discipline.
- Added Code Discipline enforcement for hardcoded `trebired` strings outside package metadata.
- Migrated Code Discipline to `.code-discipline/config.ts` with alias-map sync output.
- Updated package-generated artifact ignores and internal package dependency ranges.

## 1.0.1

- Removed the redundant explicit `.tmp` discipline ignore entry and kept generated/temp/report ignores in `.gitignore` through shared `use_gitignore` handling.

## 1.0.0

- Added first-class generic responder support with caller-provided JSON, text, render, and language callbacks.
- Made result builders key-first, with metadata objects used for interpolation variables and payload metadata.
- Added explicit local i18n bundle lookup with nested dot keys, Czech/selected-language resolution, English fallback from the provided bundle, and missing-key fallback to the key string.
- Kept localized payload messages separate from stable normalized result status codes.
- Migrated the package to Code Discipline 4.7 alias-map mode without package.json imports.

## 0.2.1

- Moved package-owned result tracing and responder diagnostics under the `trebired.result` group root while leaving caller-supplied trace labels intact.

## 0.2.0

- Expanded `@trebired/result` into a fuller failure-handling toolkit with opt-in tracing, sync and async wrappers, promise tracing, export/object instrumentation, process hooks, module hooks, shared trace utilities, and AsyncLocalStorage-backed trace-stack propagation.
- Kept the responder and preset system reusable while adding explicit tracing APIs, stronger types, pack verification coverage for the new surface, and updated publishing-ready docs.

## 0.1.0

- Added the initial `@trebired/result` release with typed result builders, a transport-agnostic responder factory, preset resolution with parent type fallback, and pack verification coverage.
