# Tasks: Spec Kit Project Root Inside .github

**Feature Branch**: `feat/007-spec-kit-github-root`

**Created**: 2026-12-14

**Status**: Draft

## Phase 1: The move

- [ ] T001 `git mv .specify .github/.specify`, no content
      change to any managed file
- [ ] T002 `git mv specs .github/specs`, no content change
      to any spec file, 007 included
- [ ] T003 Confirm the repository root loses exactly two
      tracked entries, `.specify` and `specs`
- [ ] T004 One commit for Phase 1: the move only

## Phase 2: Constitution amendment and workflow comment

- [ ] T005 Amend the constitution to version 1.1.0: project
      root `.github/`, decision register
      `.github/.specify/memory/decisions/`, artifact path
      `.github/specs/NNN-<short-name>/`
- [ ] T006 Drop the Principle I exception for `specs/` and
      `.specify/` at the repository root
- [ ] T007 Record the bootstrap rule in the constitution:
      CLI from inside `.github` or with
      `SPECIFY_INIT_DIR=.github`, scripts as
      `.github/.specify/scripts/bash/...`, project-root-relative
      or absolute `SPECIFY_FEATURE_DIRECTORY`
- [ ] T008 Record the root distinction in the constitution:
      scripts return `.github` as `REPO_ROOT`, code, tests,
      and Git operations use the repository root
- [ ] T009 Record the refresh prohibition in the
      constitution: `specify init --here` only from inside
      `.github`, never from the repository root
- [ ] T010 Update the comment in `.github/workflows/push.yml`
      to name the moved paths, regular expression unchanged
- [ ] T011 One commit for Phase 2: the constitution
      amendment and the workflow comment, at the new paths

## Phase 3: Verification

- [ ] T012 Script checks on the real branch: prerequisites
      resolve `REPO_ROOT` to `.github` from the repository root
      and from inside `.github`
- [ ] T013 Probe feature: dry-run reports the next number,
      real creation lands in `.github/specs/`, probe deleted
      before the merge
- [ ] T014 Plan, tasks, template, and prerequisites checks
      pass on the probe feature
- [ ] T015 CLI checks: `specify integration list` succeeds
      from inside `.github` and from the repository root with
      `SPECIFY_INIT_DIR=.github`
- [ ] T016 Refresh on a disposable copy preserves the
      ratified constitution and creates no root `.specify/`
- [ ] T017 `git ls-files` shows no tracked path under
      `.specify/` or `specs/` at the root; `git log --follow`
      shows the move as a rename
- [ ] T018 Continuity test: a fresh session resumes from the
      repository files alone and completes a scoped change
- [ ] T019 Local gate green: gofumpt, golangci-lint,
      `go test -race ./...` with the coverage gate, prettier
      on the changed Markdown files
- [ ] T020 Implementation pull request open, CI green
      (super-linter, gofumpt, golangci-lint, test, build),
      merged with `gh pr merge --rebase` on the authorization
      of the owner
