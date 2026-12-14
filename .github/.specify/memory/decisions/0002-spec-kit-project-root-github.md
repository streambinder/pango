# Move Spec Kit Project Root Inside .github

## Status

Accepted. Ratified 2026-12-14 by the repository owner.

## Context and Problem Statement

Pango carries its method artifacts in two places at the
repository root: `.specify/` holds the Spec Kit scaffolding,
and `specs/` holds the feature artifacts. The CI directory
`.github/` sits next to them. The fleet standard (unciae §25,
as amended by unciae master 59283c0, PR #235, merged
2026-12-14) now names one home for the method artifacts: the
Spec Kit project root is `.github/`, the artifacts of a feature
live in `.github/specs/NNN-<short-name>/`, the decision
register lives in `.github/.specify/memory/decisions/`, and
the constitution lives in
`.github/.specify/memory/constitution.md`. Pango still follows
the old root layout, so it diverges from the amended standard.

Spec Kit is directory-scoped: the project is the directory
that contains `.specify/`, and the scripts resolve that
directory as the project root. The move is a relocation of
two directories, not a change of tooling. The investigation
for specification 007 ran the moved layout on a temporary
copy of origin/master 7573fc3 with the Spec Kit 1.2.2 CLI and
proved that the scripts, the numbering, the templates, and
the CLI work from `.github/` without any environment variable,
and that a refresh from inside `.github` preserves the
ratified constitution. The same investigation proved the
sharpest edge: a refresh run from the repository root by
habit recreates a blank root `.specify/`, so the constitution
must prohibit it.

## Considered Options

1. Keep the current layout. The method artifacts stay at the
   repository root, against the amended standard.
2. Move both directories inside `.github/`. `.specify/`
   becomes `.github/.specify/` and `specs/` becomes
   `.github/specs/`, with `git mv` and no content change to
   any managed file.
3. Move only `.specify/` and leave `specs/` at the repository
   root.
4. Keep `.specify/` at the root as a symlink into `.github/`.
5. Patch the managed files so that `specs/` stays at the root
   while `.specify/` moves.

## Decision Outcome

Chosen option: option 2.

The two directories move together, in one commit, with
`git mv` and no content change to any managed file. The
constitution is amended through `/speckit.constitution`:
it records the decision register path as
`.github/.specify/memory/decisions/`, the Spec Kit project
root as `.github/`, the artifact path as
`.github/specs/NNN-<short-name>/`, the agent bootstrap rule,
the distinction between the project root and the repository
root, and the prohibition of a scaffolding refresh from the
repository root. The constitution version moves from 1.0.0
to 1.1.0. The CLI stays at 1.2.2, pinned by ADR 0001; the
v1.5.0 release is a separate decision. The move covers pango
only in this cycle.

Justification: option 1 costs nothing but keeps the
divergence from the amended standard. Option 3 splits the
feature numbering, because `create-new-feature.sh` hardcodes
`SPECS_DIR` to `$REPO_ROOT/specs` and would number the next
feature 001 while the six existing directories stay at the
root. Option 4 fights the `allow_symlinks: false` setting in
`init-options.json`. Option 5 is a fork at every upgrade:
every CLI refresh overwrites the patched scripts and
commands. Option 2 matches the layout that the amended
standard prescribes and that the praeludium pilot already
proved, so one operative form serves every adopted project.

## Consequences

- Positive: the repository root loses two tracked entries,
  and every method artifact sits under `.github/`.
- Positive: pango aligns to the amended fleet standard, so a
  new session finds the layout where the standard states it.
- Positive: the refresh rule is written down, so the re-init
  edge has one safe form and one documented prohibition.
- Negative: a session must treat `.github` as the Spec Kit
  project root and the repository root as the code root, and
  must never run a refresh from the repository root. The
  discipline is new, and a lapse recreates the old layout.
- Negative: `SPECIFY_FEATURE_DIRECTORY` takes a
  project-root-relative value or an absolute path, never a
  repository-root-relative value, which doubles `.github`.
- Neutral: no managed file changes content to move. The
  command references stay valid as project-root-relative
  paths.
