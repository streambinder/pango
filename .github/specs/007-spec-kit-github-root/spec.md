# Feature Specification: Spec Kit Project Root Inside .github (Root del progetto Spec Kit dentro .github)

**Feature Branch**: `feat/007-spec-kit-github-root`

**Created**: 2026-12-14

**Status**: Ratified 2026-12-14 by the repository owner.

**Input**: User description: «PHASE 3 — pango: spec in bozza + PR
di spec per lo spostamento Spec Kit in .github. NON implementare,
NON mergiare».

## Clarifications

### Session 2026-12-14

- The current layout is Spec Kit 1.2.2, integration `generic`,
  pinned by ADR 0001. The Spec Kit project root is the repository
  root: `.specify/` and `specs/` sit in the repository root, and
  `.github/` holds only CI, linters, Dependabot, and workflows.
- Spec Kit is directory-scoped. The project is the directory that
  contains `.specify/`. The scripts resolve that directory as the
  project root. The CLI resolves it from the working directory or
  from `SPECIFY_INIT_DIR`.
- The move under test is: `.specify/` becomes
  `.github/.specify/`, and `specs/` becomes `.github/specs/`. The
  repository root loses two entries. No managed file changes
  content to move, because the managed paths are relative to the
  project root.
- The investigation ran from scratch on 2026-12-14 in a temporary
  copy (`/tmp/spec-kit-007-test`, `git archive` of origin/master
  7573fc3), with the Spec Kit 1.2.2 CLI installed on the machine
  (`specify 1.2.2`, `~/.local/bin/specify`). The test IDs below
  are the evidence. The temporary copy is deleted after the
  cycle; the evidence is this section.
- The local `master` branch was stale at 90e195f, behind
  origin/master 7573fc3, which carries the merged unsync change
  (PR #286). This specification branches from origin/master
  7573fc3. The next feature number on that base is 007.
- T1: `check-prerequisites.sh --json --paths-only`, run from the
  repository root without any environment variable, through the
  moved path `.github/.specify/scripts/bash/`, resolves
  `REPO_ROOT` to `.github` and `FEATURE_DIR` to
  `.github/specs/006-unsync-targeted-lookup`. Pass.
- T2: the same script, run from inside `.github` without any
  environment variable, resolves the same paths. Pass.
- T3: the same script, run from the repository root with
  `SPECIFY_INIT_DIR=.github`, resolves the same paths. Pass.
- T4: `check-prerequisites.sh` with
  `SPECIFY_FEATURE_DIRECTORY=.github/specs/006-unsync-targeted-lookup`
  resolves the doubled path
  `.github/.github/specs/006-unsync-targeted-lookup`, which does
  not exist. Relative values resolve under the project root,
  never under the repository root. Absolute values work (T7b).
- T5: `create-new-feature.sh --json --dry-run --short-name
probe-move "probe move"` computes the next number 007 by
  scanning `.github/specs/` and reports
  `.github/specs/007-probe-move/spec.md`. Pass. The description
  argument is required: the form without it prints the usage
  text on 1.2.2.
- T6: `create-new-feature.sh --json --number 900 --short-name
probe-move "probe move"` creates `.github/specs/900-probe-move/
spec.md` from the template and persists `feature.json` as
  `{"feature_directory":"specs/900-probe-move"}`. Pass.
- T7: `check-prerequisites.sh --json --paths-only` with
  `SPECIFY_FEATURE_DIRECTORY=specs/900-probe-move` resolves the
  probe feature. Pass. T7b with the absolute path resolves the
  same feature. Pass.
- T8: `resolve-template.sh spec-template` returns the spec
  template. Pass.
- T9: `setup-plan.sh --json` copies the plan template to
  `.github/specs/900-probe-move/plan.md`. Pass.
- T10: `setup-tasks.sh --json` returns the tasks template
  content and the template path
  `.github/.specify/templates/tasks-template.md`. It writes no
  file: the agent writes `tasks.md` from the content. This is
  the script behavior in the current layout too.
- T11: `check-prerequisites.sh --json --require-spec
--require-tasks --include-tasks` on the probe feature fails
  with `tasks.md not found`, because T10 writes no file. T11b
  with a `tasks.md` present passes. The failure is the expected
  behavior, not a defect of the move.
- T12: `specify check` from the repository root reports the CLI
  ready. The check does not depend on the project location.
- T13: `specify integration list` from the repository root
  without any environment variable fails with `Not a Spec Kit
project (no .specify/ directory)`. The CLI does not search
  into `.github`. Pass as evidence: the CLI needs the working
  directory or `SPECIFY_INIT_DIR`.
- T14: `specify integration list` from the repository root with
  `SPECIFY_INIT_DIR=.github` lists `generic` as installed and
  default. Pass.
- T15: `specify integration list` from inside `.github`
  without any environment variable lists `generic` as installed
  and default. Pass.
- T16a: `specify init --here --force --non-interactive
--integration generic --integration-options="--commands-dir
.specify/commands"` from the repository root, even with
  `SPECIFY_INIT_DIR=.github`, ignores `SPECIFY_INIT_DIR` and
  recreates a fresh root `.specify/` with a blank template
  constitution (`# [PROJECT_NAME] Constitution`). The moved
  `.github/.specify/` stays untouched. The result is two Spec
  Kit projects in one repository. This is the sharpest edge of
  the move: a refresh run from the repository root by habit
  silently recreates the old layout. The form without
  `--integration-options` fails on 1.2.2: `--integration
generic requires --integration-options with --commands-dir`.
- T16b: the same `specify init` form from inside `.github`
  refreshes the moved scaffolding in place. It preserves the
  ratified constitution, preserves `feature.json`, keeps
  `specs/` under `.github`, and creates no root `.specify/`.
  T17: the refresh differs from the untouched scaffolding in
  one line only, the `installed_at` timestamp of
  `generic.manifest.json`. Pass.
- T18: `common.sh` resolves the project root in three layers:
  `SPECIFY_INIT_DIR` first, then an upward search for
  `.specify` from the working directory, then the script
  location (`script_dir/../../..`). From the repository root
  the upward search finds nothing, so the script location
  resolves `.github`. This is why T1 passes without any
  environment variable.
- T19: the ten command files hold 92 references to `.specify`.
  Every command instructs the agent to run
  `.specify/scripts/bash/...` from the repository root. That
  literal path no longer exists after the move. The agent must
  run `.github/.specify/scripts/bash/...` instead. The
  references stay valid as project-root-relative paths only
  when the agent treats `.github` as the project root.
- T20: the lint exclusion regular expression in `.github/workflows/push.yml`
  (`\.specify/(commands|templates|scripts|workflows|
integrations)/.*` and `\.specify/[^/]+\.json`) matches the
  moved paths as substrings. The constitution and the decision
  register under `.github/.specify/memory/` stay linted, as
  before. The spec files under `.github/specs/` stay linted,
  as before. Pass by regular expression test; CI still has to prove it.
- T20b: the jscpd globs in `.github/linters/.jscpd.json`
  (`**/.specify/commands/**`, `**/.specify/templates/**`,
  `**/.specify/scripts/**`, `**/.specify/workflows/**`,
  `**/.specify/integrations/**`, `**/.specify/*.json`,
  `**/specs/**`) and the biome ignore `!**/.specify` match at
  any depth, so they still match the moved paths. Pass by glob
  test.
- T21: a fresh `git init` in the moved copy stages every moved
  file (193 files). `.github/.specify/.gitignore` still excludes
  `feature.json` (`git check-ignore` confirms). The moved spec
  files stay tracked. Pass.
- T22: the files that name the layout are: the ten command
  files, four scripts, three templates, one workflow file, and
  the constitution. The constitution names the decision register
  as `.specify/memory/decisions/` and the artifacts as
  `specs/NNN-<short-name>/` at the repository root. The tasks
  template names the input as `/specs/[###-feature-name]/`.
  The plan template names `/specs/[###-feature-name]/spec.md`.
  All are project-root-relative, so all stay valid under
  `.github`. The only files outside the moved trees that name
  the layout are `.github/workflows/push.yml` (the exclusion
  comment and regular expression), `.github/linters/.jscpd.json`, and
  `.github/linters/biome.json`.
- T23: the script run from `cmd/` without any environment
  variable resolves `.github` through the script-location
  fallback. Pass.
- T24: `specify self check` reports a newer CLI, v1.5.0. The
  installed CLI is 1.2.2, pinned by ADR 0001. This cycle does
  not upgrade the CLI. The upgrade is a separate decision.
- T25: unciae AGENTS.md §25 is amended (unciae master 59283c0,
  PR #235, merged 2026-12-14): the Spec Kit project root is
  `.github/`, the artifacts of a feature live in
  `.github/specs/NNN-<short-name>/`, the decision register lives
  in `.github/.specify/memory/decisions/`, and the constitution
  lives in `.github/.specify/memory/constitution.md`. The
  divergence the praeludium pilot flagged is resolved at the
  standard. This change aligns pango to the amended §25. No
  unciae amendment rides along with this cycle.
- T26: the repository root holds 16 tracked visible entries
  today (origin/master). The move removes `specs`, leaving 15.
  The gain is one visible entry; `.specify` is hidden. The
  root loses two tracked entries in total.
- The `feature.json` pointer is not tracked: the file is
  gitignored, and the checkout pointer is
  `specs/006-unsync-targeted-lookup`. That pointer is current:
  006 is the last spec on origin/master. Its relative value
  stays valid after the move, because it resolves under the new
  project root.
- `create-new-feature.sh` hardcodes `SPECS_DIR` to
  `$REPO_ROOT/specs` (line 279), where `REPO_ROOT` is the
  project root. That single line is why the two directories
  move together: the spec directory follows the `.specify`
  directory.

## Hypothesis Challenge

- The problem exists. The repository root carries method
  artifacts in two places, `.specify/` and `specs/`, next to
  the CI directory `.github/`. The amended fleet standard
  (§25, unciae 59283c0) names `.github/` as the one home for
  them. The move removes two root entries.
- The assumed cause holds. Spec Kit is directory-scoped, so
  the project root can sit inside `.github`. The scripts prove
  it: T1, T5, T6, T8, T9, and T11b pass without any environment
  variable, through the script-location fallback.
- The alternative of moving only `.specify` and leaving
  `specs/` at the repository root fails by code reading:
  `create-new-feature.sh` sets `SPECS_DIR` to
  `$REPO_ROOT/specs`, so it would create a new `.github/specs/`
  and number the next feature 001, while the six existing
  feature directories stay at the root. The numbering splits.
  This variant is rejected.
- The alternative of a symlink, `.specify` at the root pointing
  into `.github`, fails by configuration: `init-options.json`
  records `allow_symlinks: false`, and the bootstrap hierarchy
  must stay non-symlinked below the trusted project root. This
  variant is rejected.
- The alternative of patching the managed files so that
  `specs/` stays at the root while `.specify` moves fails by
  maintenance cost: every CLI refresh overwrites the patched
  scripts and commands, and the patch has to be re-applied at
  every upgrade. ADR 0001 already rejected fighting the
  framework for no functional gain. This variant is rejected.
- The alternative of keeping the current layout fails the
  amended standard only. It costs nothing and stays fully
  supported. It is the fallback if the owner rejects the
  re-init edge (T16a).
- The move is not a fork. No managed file changes content to
  move. The 92 command references stay valid as
  project-root-relative paths. The cost is a new session
  discipline: the agent must treat `.github` as the Spec Kit
  project root and the repository root as the code root, and
  must never run a refresh from the repository root.

## User Scenarios & Testing

### User Story 1 - Run a Spec Kit cycle from the moved layout (Priority: P1)

The owner opens a fresh session on pango after the move
and runs a bounded change through the Spec Kit cycle:
specify, plan, tasks, implement, converge.

**Why this priority**: the cycle is the only use of the moved
layout. If the cycle breaks, the move has no value.

**Independent Test**: a fresh session, with no prior context
except the repository files, creates a probe feature with the
moved scripts, writes its plan and tasks, and resolves its
prerequisites. The probe feature is deleted before the merge.

**Acceptance Scenarios**:

1. **Given** the moved layout, **When** the agent runs
   `create-new-feature.sh --json --dry-run`, **Then** the next
   number follows the highest number in `.github/specs/`.
2. **Given** a probe feature, **When** the agent runs
   `setup-plan.sh` and `setup-tasks.sh`, **Then** the plan
   template lands in the probe directory and the tasks
   template resolves from `.github/.specify/templates/`.
3. **Given** a probe feature with spec, plan, and tasks,
   **When** the agent runs `check-prerequisites.sh --json
--require-spec --require-tasks --include-tasks`, **Then**
   the command exits zero and reports the probe paths.

### User Story 2 - Find every method artifact under .github (Priority: P2)

The owner inspects the repository root and finds no method
artifact outside `.github/`: no `.specify/`, no `specs/`.

**Why this priority**: this is the stated goal of the change.
It is visible without running any tool.

**Independent Test**: `git ls-files` lists no tracked path
that starts with `.specify/` or `specs/`, and lists the moved
paths under `.github/.specify/` and `.github/specs/`.

**Acceptance Scenarios**:

1. **Given** the merged change, **When** the owner lists the
   repository root, **Then** `.specify` and `specs` are absent.
2. **Given** the merged change, **When** the owner runs
   `git log --follow` on a moved spec, **Then** the history shows
   the move as a rename, not a delete plus an add.

### User Story 3 - Refresh the scaffolding in place (Priority: P3)

The owner refreshes the Spec Kit scaffolding after a CLI
release, from inside `.github`, and the ratified constitution
survives the refresh.

**Why this priority**: the refresh is the recurring operation
that the move makes error-prone (T16a). It must have one safe
form and one documented prohibition.

**Independent Test**: a refresh run from inside `.github` on
a disposable copy changes only the `installed_at` timestamp
and creates no root `.specify/`.

**Acceptance Scenarios**:

1. **Given** the moved layout, **When** the owner runs
   `specify init --here --force` from inside `.github`,
   **Then** the constitution text is unchanged and no root
   `.specify/` appears.
2. **Given** the moved layout, **When** the owner reads the
   constitution, **Then** it states that a refresh from the
   repository root is prohibited.

### Edge Cases

- What happens when an agent session sets
  `SPECIFY_FEATURE_DIRECTORY` to a repository-root-relative
  path such as `.github/specs/007-x`? The scripts join it to
  the project root and fail with a doubled `.github` (T4).
  The session must use a project-root-relative value such as
  `specs/007-x`, or an absolute path.
- What happens when an agent session runs a CLI command from
  the repository root without `SPECIFY_INIT_DIR`? The CLI
  fails with `Not a Spec Kit project` (T13). The session must
  run from inside `.github` or export
  `SPECIFY_INIT_DIR=.github`.
- What happens when a session runs `specify init --here` from
  the repository root? The CLI recreates a blank root
  `.specify/` (T16a). The constitution prohibits it.
- What happens to `feature.json`? It stays excluded by the
  moved `.gitignore` (T21). Its stored relative value stays
  valid. Its pointer is current on origin/master (006, the
  last spec) and stays out of scope.

## Requirements

### Functional Requirements

- **FR-1**: The change moves `.specify/` to
  `.github/.specify/` with `git mv`, with no content change
  to any managed file.
- **FR-2**: The change moves `specs/` to `.github/specs/`
  with `git mv`, with no content change to any spec file.
  The move includes this specification, `007-spec-kit-github-
root`, which relocates with the rest of the tree.
- **FR-3**: `integration.json` stays unchanged. Its
  `commands-dir` value `.specify/commands` is relative to the
  project root, so it resolves to `.github/.specify/commands`
  after the move.
- **FR-4**: `init-options.json` stays unchanged, including
  `allow_symlinks: false` and `speckit_version: 1.2.2`.
- **FR-5**: The `.gitignore` inside `.specify/` moves with
  the directory and still excludes `feature.json`. No new
  ignore rule is added at the repository root.
- **FR-6**: The constitution is amended through
  `/speckit.constitution`. The amendment records the decision
  register path as `.github/.specify/memory/decisions/`, the
  Spec Kit project root as `.github/`, the artifact path as
  `.github/specs/NNN-<short-name>/`, and the refresh rule
  of FR-11. The constitution version moves from 1.0.0 to
  1.1.0. Principle I drops the exception for `specs/` and
  `.specify/` at the repository root.
- **FR-7**: `.github/workflows/push.yml` keeps its lint
  exclusion regular expression, which already matches the moved paths
  (T20). Its comment is updated to name the moved paths.
  `.github/linters/.jscpd.json` and `.github/linters/biome.json`
  need no change: their globs already match at any depth
  (T20b).
- **FR-8**: The constitution records the agent bootstrap rule:
  CLI commands run from inside `.github` or with
  `SPECIFY_INIT_DIR=.github`; scripts run as
  `.github/.specify/scripts/bash/...` from the repository
  root; `SPECIFY_FEATURE_DIRECTORY` takes a
  project-root-relative value such as `specs/007-x`, or an
  absolute path, never a repository-root-relative value.
- **FR-9**: The constitution records the root distinction:
  the scripts return `.github` as `REPO_ROOT`; the code, the
  tests, and the Git operations use the repository root. An
  agent session must never run `go test`, `gofumpt`,
  `golangci-lint`, or a Git command with `.github` as its
  working directory on the strength of `REPO_ROOT` alone.
- **FR-10**: The change does not upgrade Spec Kit. The CLI
  stays at 1.2.2, pinned by ADR 0001. The v1.5.0 release
  reported by `specify self check` (T24) is a separate
  decision.
- **FR-11**: The constitution prohibits `specify init --here`
  from the repository root. A scaffolding refresh runs only
  from inside `.github`.
- **FR-12**: The change aligns pango to unciae §25 as amended
  (unciae master 59283c0, PR #235, merged 2026-12-14), which
  already states the `.github` project root, the
  `.github/specs/NNN-<short-name>/` artifact path, the
  `.github/.specify/memory/decisions/` register, and the
  `.github/.specify/memory/constitution.md` constitution. No
  unciae amendment rides along with this cycle.
- **FR-13**: The implementation runs the continuity test: a
  fresh session resumes from the repository files alone and
  completes a scoped change with verifications, as §25
  requires for adoption.
- **FR-14**: The repository root loses exactly two tracked
  entries, `.specify` and `specs`. No other root entry moves.

### Key Entities

- **Spec Kit project root**: `.github/`, the directory that
  contains `.specify/`. It is the root the scripts and the
  CLI resolve. It is not the repository root.
- **Repository root**: the Git root. It holds the code, the
  tests, and `.github/`. It is the root for `go`, `git`,
  and the application.
- **Decision register**: `.github/.specify/memory/decisions/`,
  one MADR file per decision. ADR 0002 records this layout.

## Success Criteria

### Measurable Outcomes

- **SC-1**: `git ls-files` lists no tracked path under
  `.specify/` or `specs/` at the repository root, and lists
  every moved file under `.github/.specify/` or
  `.github/specs/`.
- **SC-2**: `git log --follow` on a moved spec shows the move
  as a rename.
- **SC-3**: In the moved layout, `create-new-feature.sh
--json --dry-run` reports the next number after the highest
  number in `.github/specs/`, and a real probe creation lands
  in `.github/specs/` with the template spec.
- **SC-4**: In the moved layout, `setup-plan.sh`,
  `setup-tasks.sh`, `resolve-template.sh`, and
  `check-prerequisites.sh --json --require-spec
--require-tasks --include-tasks` pass on a probe feature
  that holds spec, plan, and tasks.
- **SC-5**: `specify integration list` succeeds from inside
  `.github` without any environment variable, and from the
  repository root with `SPECIFY_INIT_DIR=.github`, and lists
  `generic` as installed and default.
- **SC-6**: A refresh run from inside `.github` on a
  disposable copy preserves the ratified constitution text,
  changes only the `installed_at` timestamp, and creates no
  root `.specify/`.
- **SC-7**: The push workflow is green on the implementation
  pull request: the lint job passes with the moved paths, and
  the Go job passes with the code untouched.
- **SC-8**: A fresh session resumes from the repository files
  alone, completes a scoped change, and shows the
  verifications of the change.
- **SC-9**: The constitution text states the project root,
  the bootstrap rule, the root distinction, and the refresh
  prohibition, and carries version 1.1.0.
- **SC-10**: The change matches the amended §25 text: the
  project root, the artifact path, the register, and the
  constitution sit where §25 states them. No divergence
  remains.

## Decisions

- D-1: The Spec Kit project root moves inside `.github`.
  The alternative of keeping the root layout costs nothing
  but misses the amended standard. The alternative of moving
  only `.specify` splits the feature numbering. The
  alternative of a symlink fights the `allow_symlinks: false`
  setting. The alternative of patching managed files is a
  fork at every upgrade.
- D-2: The two directories move together, in one commit,
  with `git mv` and no content change to managed files. A
  split move would leave a half-moved tree if the second
  half failed.
- D-3: The CLI stays at 1.2.2 in this cycle. An upgrade to
  1.5.0 changes the scaffolding and needs its own evaluation.
- D-4: The move covers pango only in this cycle. Praeludium
  moved in its own cycle 014. No fleet rollout rides along.
- D-5: The command files are not edited. Their `.specify`
  references stay valid as project-root-relative paths. The
  session discipline carries the difference, not a patch.

## Questions

- Q-1: Confirm that the CLI stays at 1.2.2 in this cycle and
  that v1.5.0 is a separate decision.
- Q-2: Confirm that the move covers pango only in this cycle,
  with no fleet rollout.
- Q-3: Confirm the bootstrap convention: absolute
  `SPECIFY_FEATURE_DIRECTORY` values when a session sets the
  variable by hand, project-root-relative values otherwise?
- Q-4: Confirm the constitution version bump to 1.1.0 for
  this amendment.

## Assumptions

- A-1: The owner ratified this specification, ADR 0002, and
  the answers to Q-1 through Q-4 on 2026-12-14.
- A-2: Spec Kit 1.2.2 and the `generic` integration stay in
  place for this cycle. No integration change rides along.
- A-3: The implementation touches no application code, no
  test, and no seed data. The Go job passes because the
  code is untouched.
- A-4: The `feature.json` pointer is current on origin/master
  (006, the last spec). The move neither fixes nor worsens it.
- A-5: The temporary test copy is evidence only. The
  implementation re-runs the script and CLI checks on the
  real branch; the investigation is not a substitute for the
  implementation verifications.
