# Changelog

All notable changes to this project will be documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versioning reflects schema and contract releases.

## [Unreleased]

## [2.1.0] - 2026-12-21

**Release Title:** Registry Sync and Trusted Publishing

Contract change type: additive

### Added

- Registered 18 subpath exports already published on npm but missing from the
  central `spectre.manifest.json`: 3 in `spectre-ui` (`./icons`, `./icons/*`,
  `./patterns`), 7 in `spectre-components` (`./divider`, `./icon`, `./link`,
  `./pattern`, `./shimmer-text`, `./surface`, `./theme-switch`), and 8 in
  `spectre-ui-astro` (`SpDivider`, `SpIcon`, `SpLink`, `SpPattern`,
  `SpShimmerText`, `SpSurface`, `SpThemeScript`, `SpThemeSwitch`).
  `system.version` is now `1.3.0`; `schemaVersion` remains `0.1`.
- A manual `Publish to npm` GitHub Actions workflow publishes a tagged release
  through npm Trusted Publishing (OIDC), so no npm token is stored. It refuses
  to publish a version without a `v<version>` tag or one already on npm.
  Trusted Publishing must be configured for this package on npmjs.com before
  the first run.

### Changed

- Brought the repo to the companywide repo standard (`REPO_STANDARD.md` in both
  HQ roots, 2026-12-15): standard `.editorconfig`, `.gitattributes`, and
  `.claude/settings.json`, Dependabot config, and issue templates; every agent
  guide carries the required sections; guides name Claude Code without a model
  ID. Added `.codex/README.md`. Retired issue templates `docs_request.md`; their
  standard replacements cover them.
- Google Antigravity replaces Google Jules as the bounded automated-maintenance
  agent (Bradley Potts, 2026-12-15), with the same scope and commit authority:
  `JULES.md` is now `ANTIGRAVITY.md`, and every agent guide names Antigravity.
- Claude Code now has read-only git access here, as companywide (Bradley
  Potts, 2026-12-12): it may read status, diffs, and history, and every
  mutating git command stays denied in the agent guides and
  `.claude/settings.json`. Codex still executes all commits and pushes.
- CI now verifies on current Node 22 and Node 24 only; the Node 22.13.0 and
  Node 26 jobs were dropped. Supported runtimes (`^22.13.0 || >=24.0.0`) are
  unchanged.
- Tooling: pnpm 12.30.1, TypeScript 7.1.2, `@types/node` ^26.6.12, and
  `fast-uri` 3.1.9 in the lockfile. No runtime dependency ranges changed.
- Checker tests read the `spectre-ui` export list from the registry instead of a
  hardcoded copy.

### Removed

- The unused `@types/node@26.5.0` release-age exception in
  `pnpm-workspace.yaml`.

## [2.0.0] - 2026-10-12

**Release Title:** Manifest Registry and Workflow Alignment

### Changed

- Standardized the published package summary against the approved PHCDevworks
  product description.
- Re-synced the central `spectre.manifest.json` registry with the published
  packages: removed the retired `./tailwind` export from `spectre-ui` (5.5.0),
  added 31 new subpath exports to `spectre-components` (1.23.0) and 51 new
  component exports to `spectre-ui-astro` (4.12.0), added this package's
  `./manifest` export to its own entry, and set `system.version` to `1.2.0`.
  `npm run reconcile` now reports all packages in sync.
- Documented the central/satellite manifest workflow and `npm run reconcile`
  in the README, plus how apps install the manifest and point AI agents at it.
- Aligned `@types/node` to `^26.6.5` across the workspace and regenerated
  `pnpm-lock.yaml` so frozen-lockfile installs succeed under pnpm 12.11.2.
- Updated checker test fixtures for the registered `./manifest` export and the
  retired `spectre-ui` `./tailwind` export.

Contract change type: breaking. Manifest consumers must stop treating
`@phcdevworks/spectre-ui/tailwind` as an available export. `schemaVersion`
remains `0.1` because the schema, types, and validation behavior are unchanged;
this release corrects registry data to match the already-published packages.

## [1.2.0] - 2026-09-06

**Release Title:** Contract Tooling and Validation Corrections

Contract change type: semantic change

### Fixed

- Package export checks recognize string, array, and conditional root exports, report missing declared subpaths, and reject null targets as unavailable.
- Package checks return structured diagnostics for malformed package metadata instead of throwing, and require an own manifest entry for registration.
- Manifest diffs classify introducing `allowedTargets` restrictions as breaking and removing all restrictions as additive, matching the validator's treatment of absent and empty lists.
- Manifest diffs use own-property registry lookups so valid package and layer names such as `constructor` are detected on addition and removal without crashes.
- Export availability checks honor blocking default conditions, nested unmatched conditions, and array fallbacks; a later target no longer bypasses an earlier blocking default.
- Manifest diffs report previously omitted metadata as semantic changes: `$schema`, `$id`, system package-manager/repository fields, notes throughout the manifest, and forbidden-import/boundary-constraint reasons. Matching preserves duplicate entries and ignores registry reordering.
- Manifest diffs distinguish an absent consumer list from an empty list. Introducing a consumer restriction or removing a listed consumer is breaking; removing the restriction or expanding an existing list is additive.
- Corrected release guidance to version the published package, synchronize the README, verify before pushing, and avoid stacking repository releases ahead of npm publication.

### Changed

- Upgraded the pinned package manager to pnpm 12.3.4 and regenerated its lockfile.
- Pinned CI actions to reviewed release commits for checkout v7.0.1, setup-node v7.0.0, and pnpm/action-setup v6.1.0.
- Upgraded Node type definitions to 26 across the workspace and synchronized the lockfile, with a release-age exception scoped to the exact types version.
- Updated the workspace's transitive `fast-uri` resolution from 3.1.2 to 3.1.7 within the existing dependency range, clearing six high-severity dependency advisories from the workspace audit.
- Expanded the full CI verification matrix to Node 26 alongside Node 22.13.0, current Node 22, and Node 24. Added a dependency audit on Node 24 that fails on high or critical advisories.

### Added

- Added a packed-install validation gate that checks public imports, TypeScript declarations, bundled schema and manifest data, and all three installed CLI commands from a temporary consumer.
- Included root TypeScript tooling scripts in typechecking and documented the expanded verification gate.

### Validation and compatibility

- Added regression tests for export forms, malformed metadata, target and consumer restriction transitions, registry-name collisions, metadata edits, conditional exports, and CLI JSON output and exit codes.
- `schemaVersion` remains `0.1`: schema, exported types, direct dependency ranges, supported runtimes, and manifest validation semantics are unchanged. Checker and diff corrections may reject blocked exports, report metadata changes that previously appeared identical, or classify previously missed restrictions as breaking. The packed-install and audit gates require registry access.

## [1.1.0] - 2026-07-08

Release Title: Phase 2 - Manifest Distribution Export

Contract change type: additive

### Added

- **Manifest Export**: Added `./manifest` subpath export shipping `spectre.manifest.json` from the published package (mirrors the existing `./schema` export), per `DECISION-manifest-distribution.md`. The manifest is copied into the package directory as part of `pnpm build` and included in the npm tarball via `files`.

## [1.0.0] - 2026-06-04

Release Title: Phase 0 - Initial Contract Authority Release

### Added

- **Schema**: Published JSON Schema (draft 2020-12) for `spectre.manifest.json` — defines package roles, layer membership, and dependency rules across the Spectre ecosystem.
- **Schema Versioning**: Added `schemaVersion` field (`"0.1"`) to manifest and schema, with validation rejecting missing or unrecognized versions.
- **TypeScript Types**: Added `SpectreManifest` and related types in `src/types.ts` as the public TypeScript contract surface.
- **Validator**: Added schema and semantic validation in `src/validator.ts` — structural validation via ajv, cross-reference checks (unknown layers, cycles) via `collectSemanticIssues`.
- **CLI**: Added `spectre-manifest-validate` binary for validating `spectre.manifest.json` in consuming repositories.
- **Tests**: Added 16 Node test suite tests covering schema validation, semantic checks, and CLI integration.
- **CI**: Added `.github/workflows/ci.yml` — runs `pnpm verify` on Node 22 and 24 across push and PR events.
- **Manifest Coverage**: Added manifest entries for all current Spectre packages across layers 1–7.

[unreleased]: https://github.com/phcdevworks/spectre-manifest/compare/v2.1.0...HEAD
[2.1.0]: https://github.com/phcdevworks/spectre-manifest/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/phcdevworks/spectre-manifest/compare/v1.2.0...v2.0.0
[1.2.0]: https://github.com/phcdevworks/spectre-manifest/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/phcdevworks/spectre-manifest/compare/1.0.0...1.1.0
[1.0.0]: https://github.com/phcdevworks/spectre-manifest/tree/1.0.0
