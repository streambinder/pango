# Implementation Plan: Spec Kit Project Root Inside .github

**Feature Branch**: `feat/007-spec-kit-github-root`

**Created**: 2026-12-14

**Status**: Draft

## Summary

Move the Spec Kit project root inside `.github/`: `.specify/`
becomes `.github/.specify/` and `specs/` becomes
`.github/specs/`, with `git mv` and no content change to any
managed file. The constitution is amended to 1.1.0 and records
the project root, the bootstrap rule, the root distinction,
and the refresh prohibition. The push workflow comment names
the moved paths. The unciae §25 amendment is already merged
(unciae master 59283c0, PR #235), so FR-12 is satisfied
before the implementation starts. The specification is
ratified and merged (pango#289); ADR 0002 is Accepted.

## Technical Context

**Language/Version**: Go 1.22 (go.mod)

**Primary Dependencies**: none added or changed by this cycle

**Storage**: N/A

**Testing**: `go test -race`, coverage gate 90% per package

**Target Platform**: linux/amd64 and linux/arm64 (release binaries)

**Project Type**: CLI

**Constraints**: no application code, test, or seed data changes;
the CLI stays at 1.2.2, pinned by ADR 0001; no new ignore
rule at the repository root

**Scale/Scope**: two directory moves, one constitution
amendment, one workflow comment

## Constitution Check

- Principle I (one repository, one deployable unit): the
  move removes the `specs/` and `.specify/` exception at the
  repository root. The amendment records the Spec Kit
  project root as `.github/`. Pass, by amendment.
- Principle II (CI is the source of truth): the
  implementation pull request merges only on a fully green
  pipeline. Pass.
- Principle VI (commits and pull requests): one commit per
  plan phase, signed, Conventional Commits, no verification
  subject named. Pass.
- The Specification Cycle constraint names the artifact and
  register paths. The amendment moves both under `.github/`.
  Pass, by amendment.

## Project Structure

### Documentation (this feature)

```text
specs/007-spec-kit-github-root/
├── spec.md              # Ratified specification (merged as pango#289)
├── plan.md              # This file
└── tasks.md             # Task list
```

After the move the directory relocates with the rest of the
tree to `.github/specs/007-spec-kit-github-root/`.

### Source Code (repository root)

No source code changes. The repository root loses exactly
two tracked entries, `.specify` and `specs`.

**Structure Decision**: the two directories move together,
in one commit, with `git mv` and no content change to any
managed file (spec D-2). The constitution amendment and the
workflow comment follow in the next commit, at the new
paths, so the content change of each file lives in exactly
one commit of the pull request.

## Phase 1: The move

- One commit, `git mv` only, no content change:
  - `git mv .specify .github/.specify`
  - `git mv specs .github/specs`
- The move includes this specification, 007, which
  relocates with the rest of the tree. The repository root
  loses exactly two tracked entries, `.specify` and `specs`.
- No application code, test, or seed data changes. The CLI
  stays at 1.2.2, pinned by ADR 0001. No new ignore rule is
  added at the repository root.
- The constitution file rides the rename with its content
  unchanged; its content change lives in Phase 2 only.

## Phase 2: Constitution amendment and workflow comment

- Amend the constitution
  (`.github/.specify/memory/constitution.md`) to version
  1.1.0 through `/speckit.constitution`, at the new path:
  - The Spec Kit project root is `.github/`. The decision
    register is `.github/.specify/memory/decisions/`.
    The artifact path is
    `.github/specs/NNN-<short-name>/`. The register path
    in the Specification Cycle constraint moves from
    `.specify/memory/decisions/` to the new path.
  - Principle I drops the exception for `specs/` and
    `.specify/` at the repository root: no method artifact
    sits at the repository root.
  - Bootstrap: CLI commands run from inside `.github` or
    with `SPECIFY_INIT_DIR=.github`; scripts run as
    `.github/.specify/scripts/bash/...` from the repository
    root; `SPECIFY_FEATURE_DIRECTORY` takes a
    project-root-relative value such as `specs/007-x`, or
    an absolute path, never a repository-root-relative value.
  - Root distinction: the scripts return `.github` as
    `REPO_ROOT`; the code, the tests, and the Git
    operations use the repository root. No `go test`,
    `gofumpt`, `golangci-lint`, or Git command runs with
    `.github` as its working directory on the strength of
    `REPO_ROOT` alone.
  - Refresh prohibition: `specify init --here` runs only
    from inside `.github`, never from the repository root.
  - The managed-files agreement names the managed tree as
    `.github/.specify/` instead of `.specify/`.
  - The version line moves from 1.0.0 to 1.1.0, with the
    amendment date 2026-12-14.
- Update the comment in `.github/workflows/push.yml` to name
  the moved paths (`.github/.specify/...` and
  `.github/specs/...`). The exclusion regular expression
  stays unchanged: it already matches the moved paths as
  substrings.
- No other authored file changes. The command files, the
  scripts, the templates, `integration.json`,
  `init-options.json`, and the moved `.gitignore` keep their
  content: their paths are relative to the project root.

## Phase 3: Verification

- Re-run the script and CLI checks on the real branch, in
  the moved layout, as the investigation did on the
  temporary copy (spec Clarifications, T1–T23):
  - `check-prerequisites.sh --json --paths-only` from the
    repository root and from inside `.github` resolves
    `REPO_ROOT` to `.github`.
  - `create-new-feature.sh --json --dry-run` reports the
    next number after the highest number in
    `.github/specs/`; a real probe creation lands in
    `.github/specs/` and is deleted before the merge.
  - `setup-plan.sh`, `setup-tasks.sh`,
    `resolve-template.sh`, and `check-prerequisites.sh
--json --require-spec --require-tasks --include-tasks`
    pass on the probe feature.
  - `specify integration list` succeeds from inside
    `.github` without any environment variable, and from
    the repository root with `SPECIFY_INIT_DIR=.github`.
  - A refresh run from inside `.github` on a disposable
    copy preserves the ratified constitution text and
    creates no root `.specify/`.
- Confirm `git ls-files` lists no tracked path under
  `.specify/` or `specs/` at the repository root, and
  `git log --follow` on a moved spec shows the move as a
  rename.
- Run the continuity test (FR-13): a fresh session resumes
  from the repository files alone and completes a scoped
  change with verifications.
- Run the local gate before the push: `gofumpt -l`,
  `golangci-lint`, `go test -race ./...` with the coverage
  gate, and prettier on the changed Markdown files. Then
  watch the pull request CI green (super-linter, gofumpt,
  golangci-lint, test, build).

## Commit plan

- One commit for the plan, one for the tasks, one commit
  per plan phase: the move (Phase 1), then the constitution
  amendment and the workflow comment (Phase 2). Phase 3
  writes no commit.
- The constitution file appears in the Phase 1 commit only
  as a pure rename with unchanged content; its content
  change lives in exactly one commit, Phase 2. The workflow
  file appears in Phase 2 only.
- The implementation pull request merges only on a fully
  green CI, with `gh pr merge --rebase`, on the explicit
  authorization of the owner (2026-12-14). The converge
  step runs after the merge, as a separate pull request.
