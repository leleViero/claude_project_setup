# LELESP Commands → Skills Migration — Design

## Context

The LELESP strategic planning framework currently exists as 9 slash commands in
`src/commands/lelesp.*.md`: `help`, `recall`, `stakeholders`, `risk`, `case`,
`requirements`, `wardley`, `roadmap`, `party`. Each is a standalone markdown
file with `$ARGUMENTS`-driven setup, reads/writes artifacts under
`projects/<project-name>/`, and several phases read prior phases' output for
traceability (stakeholders → risk → case → requirements → wardley → roadmap).
`lelesp.help` acts as an orchestrator: it initializes projects, reports status
via a table in `00-context.md`, and recommends the next command to run.

Commands are being treated as an outdated pattern in this repo in favor of the
Skill format already used elsewhere here (e.g. `src/skills/git-workflow-specialist/`,
`src/skills/markitdown/`, `src/skills/engineering/*`) — folders with a
`SKILL.md` (YAML frontmatter: `name`, `description`) and optional
`references/`/`modules/` files for progressive disclosure.

This repo also has a precedent for maintaining a skill/command family in two
locations: `src/` as the version-controlled source, `.claude/` as the active
copy used by Claude Code in this repository (see `CLAUDE.md`).

## Goals

- Migrate all 9 LELESP commands into individually-invocable Skills.
- Preserve the existing behavior of each phase (process, output file, output
  format) as closely as possible — this is a structural migration, not a
  content rewrite.
- Preserve the orchestration behavior currently in `lelesp.help` (init/status/
  next-step guidance).
- Avoid duplicating the ~5 lines of shared setup logic (resolve project from
  args, read `00-context.md`, read `vault-context.md` if present, update the
  status table) across all 9 files.
- Skill trigger descriptions must be scoped narrowly enough that they only
  fire within LELESP framework usage, not on generic mentions of "risk" or
  "stakeholders" elsewhere in a conversation.

## Non-goals

- Rewriting or improving the strategic-planning content/process itself.
- Adopting the full TDD/adversarial-pressure-testing skill-authoring process
  described in `superpowers:writing-skills` — that process targets reusable,
  discipline-enforcing personal skills. LELESP skills are a domain workflow
  template, and this repo's existing skills (`git-workflow-specialist`,
  `markitdown`, `engineering/*`) use the lighter frontmatter-only convention.
  This migration follows that existing repo convention instead.
- Deleting the old `src/commands/lelesp.*.md` files — the user will do this
  manually after the migration is verified.

## Architecture

10 folders under `src/skills/`:

```
src/skills/
  lelesp-shared/
    conventions.md
  lelesp-help/SKILL.md
  lelesp-recall/SKILL.md
  lelesp-stakeholders/SKILL.md
  lelesp-risk/SKILL.md
  lelesp-case/SKILL.md
  lelesp-requirements/SKILL.md
  lelesp-wardley/SKILL.md
  lelesp-roadmap/SKILL.md
  lelesp-party/SKILL.md
```

`lelesp-shared/` is not itself invocable (no `SKILL.md`) — it's a plain
reference folder that the other 9 skills point to.

After the `src/skills/` versions are complete, the same 10 folders are copied
verbatim into `.claude/skills/` so the family is active in this repository,
mirroring the existing `src/commands/` → `.claude/commands/` pattern used for
the git-flow commands.

### `lelesp-shared/conventions.md`

Contains the logic currently repeated near-verbatim at the top of every
command file:

- How to resolve `<project-name>` from the free-text argument (match a folder
  under `projects/`, or use the sole existing project if only one exists).
- Reading `projects/<project-name>/00-context.md` for domain/objective.
- Reading `projects/<project-name>/vault-context.md` if present, and how to
  use it to enrich the phase (this instruction differs slightly per phase
  today — the shared doc will hold the common form, "read vault-context.md
  and use its insights to inform X," and each `SKILL.md` keeps its one-line
  phase-specific framing, e.g. "...to surface non-obvious stakeholders" vs
  "...to surface domain-specific risks").
- How/when to update the status table in `00-context.md` after a phase
  completes.

Each of the 9 `SKILL.md` files replaces its current "Setup" section with a
short pointer: "Read `../lelesp-shared/conventions.md` for how to resolve the
project and load prior context," followed by any phase-specific setup steps
that aren't generic (e.g. `lelesp-risk` additionally reads
`01-stakeholders.md`; `lelesp-roadmap` reads all 5 prior artifacts).

### Per-skill frontmatter

```yaml
---
name: lelesp-<phase>
description: Use when running the LELESP strategic planning framework's <phase> phase — <1-sentence content trigger>, for a project in projects/<name>/
---
```

Every description names "LELESP strategic planning framework" explicitly so
these skills only auto-trigger in that context. `argument-hint`-style guidance
(what free text is expected) moves into the skill body since Skill frontmatter
in this repo doesn't use that field.

### `lelesp-help` (orchestrator)

Content is preserved almost as-is: the same 4 cases (init / status check /
framework question / no input). Two changes:

1. Case 3 ("framework question") answer updates to describe the skill-based
   model instead of slash commands.
2. All "suggest next command" language across all 9 skills changes from
   `` `/lelesp.xxx <project-name>` `` to naming the skill, e.g.
   "run `lelesp-stakeholders` next."

### The other 8 phase skills

Each keeps its existing Process/Output sections unchanged (stakeholder
mapping steps, risk scoring model, business case options, requirements
categories, Wardley evolution stages, roadmap phases, party personas). Only
the Setup section and cross-references to other commands are rewritten to
match the skill-based naming and the shared conventions file.

## Data flow

Unchanged from today: each phase reads `00-context.md` and whichever prior
artifacts exist (`01-stakeholders.md`, `02-risk.md`, etc.) directly from the
project folder, and writes its own numbered artifact. The shared conventions
doc centralizes *how* that reading happens, not *what* gets read — each
skill's own file still lists which specific prior artifacts it depends on.

## Error handling

Same as today, centralized in `lelesp-shared/conventions.md` once instead of
per-file: missing `00-context.md` → prompt to run `lelesp-help` first or
gather context inline; missing `vault-context.md` → skip vault enrichment
silently; `qpi`/vault unreachable (in `lelesp-recall`) → fall back to direct
filesystem keyword scan (unchanged, phase-specific, stays in
`lelesp-recall/SKILL.md`).

## Verification (adapted from this repo's lighter skill convention)

No adversarial subagent pressure-testing (out of scope per Non-goals). Manual
checks after building:

- Every `SKILL.md` has valid YAML frontmatter with `name` + `description`.
- `lelesp-help`'s routing logic still names the correct next skill for each
  status-table state.
- Spot-check one dependent skill (`lelesp-risk`) correctly references
  `../lelesp-shared/conventions.md` and still lists its phase-specific extra
  reads (`01-stakeholders.md`).
- `.claude/skills/lelesp-*` mirrors `src/skills/lelesp-*` exactly.

## Rollout steps

1. Write `lelesp-shared/conventions.md`.
2. Write the 9 `SKILL.md` files in `src/skills/`.
3. Copy the whole `lelesp-*` family into `.claude/skills/`.
4. Leave `src/commands/lelesp.*.md` in place — user deletes manually once
   satisfied.
5. Run the verification checks above.
