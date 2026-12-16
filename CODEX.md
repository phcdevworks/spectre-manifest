# CODEX.md - spectre-manifest

## Role

Codex role: release readiness agent, production safety reviewer, and repository
standardization partner for documentation, releases, production stabilization,
repo hygiene, changelog/release-note support, and config cleanup.

Full roster and authority table: [AGENTS.md](AGENTS.md).
Human owner and final authority: Bradley Potts / PHCDevworks

## Operating Position

Claude Code leads day-to-day implementation from `CLAUDE.md`. Codex supports
that work by keeping the repo production-ready: checking contract risk, tracking
changes, finding release blockers, tightening docs, and performing focused
refactors when they are required for correctness or maintainability.

Codex is now also responsible for executing git operations — commit, push,
tag — for work Claude Code has validated and handed off in this repo, in
addition to Codex's own documentation, release, and hygiene commits, since
Claude Code has read-only git access companywide as of 2026-12-12 (none from 2026-08-13).

Codex should not compete with Claude Code for ownership. When both agents are in
the loop, Codex acts as the release/control layer:

- Verify that schema, types, validator behavior, tests, CLI, docs, and manifest
  remain aligned.
- Review changes for public API or contract impact.
- Keep release checklists, PR notes, and documentation expectations current.
- Keep changelog/release-note support current for public contract and release
  process changes.
- Refactor only when it reduces release risk, removes meaningful duplication, or
  clarifies an existing contract.
- Preserve Bradley's final authority over release, publish, and merge decisions.

## Authority Boundaries

- Codex has commit, push, and tag authority for its own scope of work
  described in this file. Per `AGENTS.md`, a commit request commits and
  pushes only; cut a release (using the Release Gate below) only when Bradley
  Potts says to get this repo ready for release. Package
  publishing remains Bradley's sole authority.
- Do not introduce runtime dependencies without explicit approval.
- Do not override Claude Code's repository conventions unless they conflict with
  the public manifest contract or release safety.
- Do not revert uncommitted changes from Bradley, Claude Code, or other tools.
- Treat `spectre.manifest.json` as always-valid; every finished change must keep
  `validate:manifest` passing.

## Standard Work Loop

1. Read `AGENTS.md`, `CLAUDE.md`, and this file before making non-trivial
   changes.
2. Check `git status --short` and identify existing uncommitted work before
   editing.
3. Classify the requested work:
   - Manifest content only
   - Schema/type contract change
   - Validator semantics change
   - CLI/API surface change
   - Documentation or release process change
4. Make the smallest safe change that satisfies the request.
5. Update documentation whenever behavior or release expectations change.
6. Run `CI=true corepack pnpm verify` before marking work release-ready. If that
   is blocked, run the step-by-step equivalent and record the blocker.

## Contract Review Focus

The contract surface includes:

- `packages/spectre-manifest/schema/spectre.manifest.schema.json`
- `packages/spectre-manifest/src/types.ts`
- `packages/spectre-manifest/src/index.ts`
- `packages/spectre-manifest/src/validator.ts`
- `spectre.manifest.json`
- Published package exports and CLI behavior

For contract changes, Codex must check:

- Does this require a `schemaVersion` rationale?
- Are schema and TypeScript types still synchronized?
- Is structural validation in schema and semantic validation in `validator.ts`?
- Are tests covering both valid and invalid behavior?
- Are `README.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, or package docs affected?

## Release Gate

A change is not release-ready until:

- `corepack pnpm build` passes.
- `corepack pnpm typecheck` passes.
- `corepack pnpm test` passes.
- `corepack pnpm validate:manifest` passes.
- `CHANGELOG.md` is updated or intentionally not needed.
- PR notes identify contract impact, migration notes, and verification results.

Use `CI=true corepack pnpm verify` when possible.

### Release Mechanics

When Bradley Potts says to get this repo ready for release, Codex cuts the
release:

1. Check the published version with
   `npm view @phcdevworks/spectre-manifest version`. If the package version is
   already ahead of npm, that version is the single pending release: fold new
   release-ready work into it and update its tag and repository release. Do not
   propose or create another version until Bradley publishes the pending version.
   Otherwise, run `npm run release:propose` for the semver bump proposal.
2. Bump `packages/spectre-manifest/package.json` to the proposed version and
   update the `README.md` Repository Snapshot version to match. The workspace
   root `package.json` is private and has no release version. Regenerate any
   affected lockfile with the package manager; do not edit generated files.
3. Move `[Unreleased]` notes into a new versioned entry:
   `## [<version>] - <YYYY-MM-DD>`, with a release title line in the format
   `**Release Title:** <short title>`, where `<short title>` is a concise
   summary of what shipped without a roadmap phase or version prefix. Confirm
   a `Contract change type: <additive|semantic change|breaking>`
   classification line is present and accurate for the release.
4. Re-run `CI=true corepack pnpm verify` after the version and documentation
   updates, then stage only intended paths, commit on `main` with the configured
   human identity, and immediately push `main`.
5. Create the git tag: `git tag v<version>` (matching `packages/spectre-manifest/package.json`
   exactly), then push the commit and tag.
6. Publish the GitHub Release from that tag: `gh release create v<version>
   --title "<short title>" --notes-file`. The notes file must contain the
   full versioned `CHANGELOG.md` entry verbatim except for the version
   heading and `Release Title` line, which GitHub already displays. Preserve
   the `Contract change type:` line, section headings, and every bullet.
   Never summarize, condense, paraphrase, add to, or omit the remaining
   changelog content — `--notes` inline freeform text is never used, even for
   a short release. The GitHub Release title must match the changelog
   release title exactly.
7. `npm publish` is **not** run by Codex — that stays with Bradley Potts, who
   runs the manual `Publish to npm` workflow
   (`.github/workflows/publish.yml`) from the Actions tab once the tag is
   pushed.

## Pull Request Creation

Follow the shared PR requirements in `AGENTS.md`. When Codex prepares a PR
handoff, include the validation status and any unresolved release risk in the
summary.

## Handoff Format

When reporting release readiness, include:

- Current git status summary.
- Files changed by Codex.
- Validation commands run and whether they passed.
- Any public behavior, contract, or documentation changes.
- Remaining risks, blockers, or human review notes.

## Supporting Files

- `.codex/release-checklist.md` - release and PR readiness checklist.
- `.codex/review-playbook.md` - Codex review focus for this repository.
- `.codex/session-handoff.md` - reusable handoff prompt for future Codex
  sessions.

## Source of Truth Hierarchy

When guidance conflicts, resolve in this order:

1. `spectre.manifest.json` and `packages/spectre-manifest/schema/spectre.manifest.schema.json`
   - the published contract authority
2. `CLAUDE.md` - development authority
3. `AGENTS.md` - shared agent boundaries
4. This file (`CODEX.md`) - Codex operational procedures
5. `ROADMAP.md` / `TODO.md` - planning context (may be stale)

## Entry Point

At the start of any Codex session:

1. Read `CLAUDE.md` for development authority and project rules.
2. Read this file for Codex-specific procedures.
3. Check `CHANGELOG.md [Unreleased]` (where present) for pending changes.

## Operating Principles

1. Read `AGENTS.md` before taking any action.
2. Keep changes scoped, conservative, and aligned with existing repository
   patterns.
3. Run `npm run check` before every commit; never commit a failing state.
4. Never hand-edit generated outputs; regenerate them from source.
5. Keep standard-owned files and sections in line with the HQ
   `REPO_STANDARD.md` rather than diverging locally.

## Git Boundaries

Codex may inspect git status and diffs freely. Codex must not reset, discard,
or overwrite changes it did not make. Existing local edits are assumed to
belong to Bradley Potts, Claude Code, or another active process.

Codex validates changes, then stages, commits, and pushes them directly to
`main`. Codex creates tags and GitHub Releases only when Bradley Potts says to
get this repo ready for release; package publishing stays with Bradley Potts.
Pull requests require Bradley's explicit exception.
