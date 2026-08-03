# LELESP Commands → Skills Migration Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Convert the 9 `src/commands/lelesp.*.md` slash commands into 9 individually-invocable Skills plus one shared conventions reference, all under `src/skills/lele-sp/`.

**Architecture:** Each phase becomes its own `SKILL.md` inside `src/skills/lele-sp/lelesp-<phase>/`. A non-invocable `src/skills/lele-sp/lelesp-shared/conventions.md` centralizes the setup logic (project resolution, reading `00-context.md`, vault-context rules, status-table updates) that was duplicated near-verbatim across all 9 command files. Each skill's own file keeps its phase-specific process/output sections unchanged and only rewrites its Setup section (to point at the shared doc) and any `/lelesp.xxx` cross-references (to the hyphenated skill name).

**Tech Stack:** Plain markdown files with YAML frontmatter (no code, no build step).

## Global Constraints

- All new files live under `src/skills/lele-sp/` (per the approved spec at `docs/superpowers/specs/2026-08-03-lelesp-skills-migration-design.md`).
- Frontmatter has exactly two fields: `name` (hyphenated, e.g. `lelesp-stakeholders`) and `description` (third-person, starts with "Use when running the LELESP strategic planning framework..." — no `argument-hint`, matching this repo's existing skill convention, not the slash-command convention).
- Every `description` explicitly names "LELESP strategic planning framework" so the skill only auto-triggers in that context.
- All `/lelesp.<phase>` (dot) cross-references become `/lelesp-<phase>` (hyphen) — this is the only naming transformation needed for cross-references, since skill names are hyphenated and remain explicitly invocable with a leading slash.
- Do not modify or delete `src/commands/lelesp.*.md` — the user removes those manually later.
- Do not create anything under `.claude/skills/` — that mirroring step was removed from the approved spec.
- No adversarial subagent pressure-testing (out of scope per spec Non-goals). Verification is: valid frontmatter, and zero remaining `/lelesp\.` (dot) references in each new file, checked with Grep.

---

### Task 1: `lelesp-shared/conventions.md`

**Files:**
- Create: `src/skills/lele-sp/lelesp-shared/conventions.md`

**Interfaces:**
- Produces: a reference doc other tasks' `SKILL.md` files point to via the relative path `../lelesp-shared/conventions.md`.

- [ ] **Step 1: Write the file**

Create `src/skills/lele-sp/lelesp-shared/conventions.md` with exactly this content:

```markdown
# LELESP Shared Conventions

Common setup logic for all LELESP phase skills. Each phase's own SKILL.md
lists any additional phase-specific reads on top of this.

## Resolving the Project

The user's request will reference a project by name, or say "status", or
give a topic. To find the project:

1. Look for a matching folder under `projects/<project-name>/`.
2. If no project name is given but exactly one project exists in `projects/`,
   use that one.
3. If no project name is given and multiple projects exist, ask the user
   which project this is for.
4. If the named project folder doesn't exist, ask the user to run the
   `lelesp-help` skill first to initialize it, or gather the context now
   (domain, objective, constraints) and proceed.

## Reading Context

1. Read `projects/<project-name>/00-context.md` for the project's domain and
   objective.
2. Read any prior-phase artifacts this phase depends on (each phase skill
   lists its own — e.g. `01-stakeholders.md`, `02-risk.md`).

## Vault Context

If `projects/<project-name>/vault-context.md` exists, read it. It contains
synthesized insights from the user's Obsidian vault (built by `lelesp-recall`)
relevant to this project. Use it to ground this phase's output in the user's
own prior research rather than generic reasoning — reference vault sources
where they add substance (e.g., "Per vault research on X..."). If the file
doesn't exist, proceed without it; vault context is optional enrichment, not
a requirement.

## Updating Status

After writing this phase's output file, if `projects/<project-name>/00-context.md`
has a status table, update this phase's row to ✅ Complete with the output
filename.
```

- [ ] **Step 2: Verify**

Read the file back and confirm it has 4 `##` sections (Resolving the Project,
Reading Context, Vault Context, Updating Status) and no `$ARGUMENTS` or
`/lelesp.` text anywhere in it.

- [ ] **Step 3: Commit**

```bash
git add "src/skills/lele-sp/lelesp-shared/conventions.md"
git commit -m "Add shared LELESP skill conventions doc"
```

---

### Task 2: `lelesp-recall/SKILL.md`

**Files:**
- Create: `src/skills/lele-sp/lelesp-recall/SKILL.md`
- Reference (read-only): `src/commands/lelesp.recall.md`, `src/skills/lele-sp/lelesp-shared/conventions.md`

**Interfaces:**
- Consumes: `../lelesp-shared/conventions.md` (Task 1)
- Produces: skill name `lelesp-recall`, referenced by Task 10 (`lelesp-help`, which lists `lelesp-recall` as phase 0 in its status table and suggestions).

- [ ] **Step 1: Read the source file**

Read `src/commands/lelesp.recall.md` in full.

- [ ] **Step 2: Write the new file**

Copy the entire content of `src/commands/lelesp.recall.md` into a new file at
`src/skills/lele-sp/lelesp-recall/SKILL.md`, then apply exactly these two edits
and nothing else:

**Edit A — replace the frontmatter block:**

Find:
```
---
description: "Search the Obsidian vault for notes relevant to a project and build a vault context file for enriching strategic exercises"
argument-hint: "<project-name> [topic or question — optional]"
---
```

Replace with:
```
---
name: lelesp-recall
description: Use when running the LELESP strategic planning framework and enriching a project with relevant notes from the user's Obsidian vault, before or during any phase
---
```

**Edit B — replace the Setup section:**

Find:
```
## Setup

1. Determine the project from `$ARGUMENTS`. Look for a matching folder in `projects/`.
2. If a project name is present, read `projects/<project-name>/00-context.md` to understand the domain and objective.
3. If no project name is given but only one project exists in `projects/`, use that.
4. If there is an optional topic or question in `$ARGUMENTS` (after the project name), use it to focus the search. Otherwise, derive search topics from the project context.
```

Replace with:
```
## Setup

See `../lelesp-shared/conventions.md` for resolving the project and reading `00-context.md`.

If there is an optional topic or question after the project name in what the user asked, use it to focus the search. Otherwise, derive search topics from the project context.
```

Leave every other section (Phase 1, Phase 2, Phase 3, After Writing, Important Notes) exactly as it is in the source file.

- [ ] **Step 3: Verify**

Use Grep on the new file for the pattern `\$ARGUMENTS|/lelesp\.` — expect zero matches. Confirm the frontmatter has `name: lelesp-recall` and a `description:` line.

- [ ] **Step 4: Commit**

```bash
git add "src/skills/lele-sp/lelesp-recall/SKILL.md"
git commit -m "Add lelesp-recall skill"
```

---

### Task 3: `lelesp-stakeholders/SKILL.md`

**Files:**
- Create: `src/skills/lele-sp/lelesp-stakeholders/SKILL.md`
- Reference (read-only): `src/commands/lelesp.stakeholders.md`

**Interfaces:**
- Consumes: `../lelesp-shared/conventions.md` (Task 1)
- Produces: skill name `lelesp-stakeholders`, referenced by Task 4 (`lelesp-risk` reads `01-stakeholders.md`) and Task 10 (`lelesp-help`).

- [ ] **Step 1: Read the source file**

Read `src/commands/lelesp.stakeholders.md` in full.

- [ ] **Step 2: Write the new file**

Copy the entire content of `src/commands/lelesp.stakeholders.md` into a new
file at `src/skills/lele-sp/lelesp-stakeholders/SKILL.md`, then apply exactly
these three edits and nothing else:

**Edit A — replace the frontmatter block:**

Find:
```
---
description: "Map stakeholders, their drivers, goals, and measurable outcomes with full traceability"
argument-hint: "<project-name> [additional context]"
---
```

Replace with:
```
---
name: lelesp-stakeholders
description: Use when running the LELESP strategic planning framework's stakeholder-mapping phase — identifying stakeholders, their drivers, SMART goals, and measurable outcomes for a project in projects/<name>/
---
```

**Edit B — replace the Setup section:**

Find:
```
## Setup

1. Determine the project from `$ARGUMENTS`. Look for a matching folder in `projects/`.
2. Read `projects/<project-name>/00-context.md` to understand the domain and objective.
3. If the context file doesn't exist, ask the user to run `/lelesp.help <project-name>` first, OR gather the context now (domain, objective, constraints) and proceed.
4. **Vault context**: If `projects/<project-name>/vault-context.md` exists, read it now. Use the synthesized insights and relevant notes to inform your stakeholder identification — prior research may surface non-obvious stakeholders, known drivers, or previously documented relationships. Reference vault sources where they add substance (e.g., "Per vault research on X...").
```

Replace with:
```
## Setup

See `../lelesp-shared/conventions.md` for resolving the project, reading `00-context.md`, and vault context rules.

Vault context, if present, may surface non-obvious stakeholders, known drivers, or previously documented relationships — reference vault sources where they add substance (e.g., "Per vault research on X...").
```

**Edit C — update the next-step suggestion:**

Find:
```
3. Suggest next step: `/lelesp.risk <project-name>` to assess risks informed by stakeholder drivers
```

Replace with:
```
3. Suggest next step: `/lelesp-risk <project-name>` to assess risks informed by stakeholder drivers
```

Leave every other section unchanged.

- [ ] **Step 3: Verify**

Use Grep on the new file for `\$ARGUMENTS|/lelesp\.` — expect zero matches.
Confirm frontmatter has `name: lelesp-stakeholders`.

- [ ] **Step 4: Commit**

```bash
git add "src/skills/lele-sp/lelesp-stakeholders/SKILL.md"
git commit -m "Add lelesp-stakeholders skill"
```

---

### Task 4: `lelesp-risk/SKILL.md`

**Files:**
- Create: `src/skills/lele-sp/lelesp-risk/SKILL.md`
- Reference (read-only): `src/commands/lelesp.risk.md`

**Interfaces:**
- Consumes: `../lelesp-shared/conventions.md` (Task 1), reads `01-stakeholders.md` produced by `lelesp-stakeholders` (Task 3)
- Produces: skill name `lelesp-risk`, referenced by Task 5 (`lelesp-case` reads `02-risk.md`) and Task 10.

- [ ] **Step 1: Read the source file**

Read `src/commands/lelesp.risk.md` in full.

- [ ] **Step 2: Write the new file**

Copy the entire content of `src/commands/lelesp.risk.md` into a new file at
`src/skills/lele-sp/lelesp-risk/SKILL.md`, then apply exactly these three
edits and nothing else:

**Edit A — replace the frontmatter block:**

Find:
```
---
description: "Identify and assess risks with impact/likelihood scoring, response strategies, and stakeholder linkage"
argument-hint: "<project-name> [additional context]"
---
```

Replace with:
```
---
name: lelesp-risk
description: Use when running the LELESP strategic planning framework's risk phase — identifying and scoring risks by likelihood and impact, and defining response strategies, for a project in projects/<name>/
---
```

**Edit B — replace the Setup section:**

Find:
```
## Setup

1. Determine the project from `$ARGUMENTS`. Look for a matching folder in `projects/`.
2. Read `projects/<project-name>/00-context.md` for domain and objective.
3. Read `projects/<project-name>/01-stakeholders.md` if it exists — use stakeholder drivers and goals to inform risk identification. Risks should trace back to stakeholder concerns where possible.
4. **Vault context**: If `projects/<project-name>/vault-context.md` exists, read it now. Use vault insights to surface domain-specific risks that might not be obvious — prior research, past failures, documented constraints, or known dependencies often contain risk signals.
```

Replace with:
```
## Setup

See `../lelesp-shared/conventions.md` for resolving the project, reading `00-context.md`, and vault context rules.

Read `projects/<project-name>/01-stakeholders.md` if it exists — use stakeholder drivers and goals to inform risk identification. Risks should trace back to stakeholder concerns where possible.

Vault context, if present, may surface domain-specific risks that aren't obvious — prior research, past failures, documented constraints, or known dependencies often contain risk signals.
```

**Edit C — update the next-step suggestion:**

Find:
```
3. Suggest next step: `/lelesp.case <project-name>` to build a business case informed by risk assessment
```

Replace with:
```
3. Suggest next step: `/lelesp-case <project-name>` to build a business case informed by risk assessment
```

Leave every other section unchanged.

- [ ] **Step 3: Verify**

Use Grep on the new file for `\$ARGUMENTS|/lelesp\.` — expect zero matches.
Confirm frontmatter has `name: lelesp-risk`.

- [ ] **Step 4: Commit**

```bash
git add "src/skills/lele-sp/lelesp-risk/SKILL.md"
git commit -m "Add lelesp-risk skill"
```

---

### Task 5: `lelesp-case/SKILL.md`

**Files:**
- Create: `src/skills/lele-sp/lelesp-case/SKILL.md`
- Reference (read-only): `src/commands/lelesp.case.md`

**Interfaces:**
- Consumes: `../lelesp-shared/conventions.md` (Task 1), reads `01-stakeholders.md` (Task 3) and `02-risk.md` (Task 4)
- Produces: skill name `lelesp-case`, referenced by Task 6 (`lelesp-requirements` reads `03-case.md`) and Task 10.

- [ ] **Step 1: Read the source file**

Read `src/commands/lelesp.case.md` in full.

- [ ] **Step 2: Write the new file**

Copy the entire content of `src/commands/lelesp.case.md` into a new file at
`src/skills/lele-sp/lelesp-case/SKILL.md`, then apply exactly these three
edits and nothing else:

**Edit A — replace the frontmatter block:**

Find:
```
---
description: "Build a business case with options analysis, cost/benefit estimation, and go/no-go recommendation"
argument-hint: "<project-name> [additional context]"
---
```

Replace with:
```
---
name: lelesp-case
description: Use when running the LELESP strategic planning framework's business-case phase — building an options analysis, cost/benefit estimate, and go/no-go recommendation for a project in projects/<name>/
---
```

**Edit B — replace the Setup section:**

Find:
```
## Setup

1. Determine the project from `$ARGUMENTS`.
2. Read `projects/<project-name>/00-context.md` for domain and objective.
3. Read `projects/<project-name>/01-stakeholders.md` if it exists — link benefits to stakeholder goals.
4. Read `projects/<project-name>/02-risk.md` if it exists — incorporate risk assessment into the case.
5. **Vault context**: If `projects/<project-name>/vault-context.md` exists, read it now. Vault research may contain cost data, prior estimates, relevant benchmarks, lessons from past initiatives, or strategic framing that can sharpen the business case options and cost-benefit analysis.
```

Replace with:
```
## Setup

See `../lelesp-shared/conventions.md` for resolving the project, reading `00-context.md`, and vault context rules.

Read `projects/<project-name>/01-stakeholders.md` if it exists — link benefits to stakeholder goals. Read `projects/<project-name>/02-risk.md` if it exists — incorporate risk assessment into the case.

Vault context, if present, may contain cost data, prior estimates, relevant benchmarks, lessons from past initiatives, or strategic framing that can sharpen the business case options and cost-benefit analysis.
```

**Edit C — update the next-step suggestion:**

Find:
```
3. Suggest next step: `/lelesp.requirements <project-name>` to define detailed scope
```

Replace with:
```
3. Suggest next step: `/lelesp-requirements <project-name>` to define detailed scope
```

Leave every other section unchanged.

- [ ] **Step 3: Verify**

Use Grep on the new file for `\$ARGUMENTS|/lelesp\.` — expect zero matches.
Confirm frontmatter has `name: lelesp-case`.

- [ ] **Step 4: Commit**

```bash
git add "src/skills/lele-sp/lelesp-case/SKILL.md"
git commit -m "Add lelesp-case skill"
```

---

### Task 6: `lelesp-requirements/SKILL.md`

**Files:**
- Create: `src/skills/lele-sp/lelesp-requirements/SKILL.md`
- Reference (read-only): `src/commands/lelesp.requirements.md`

**Interfaces:**
- Consumes: `../lelesp-shared/conventions.md` (Task 1), reads `01-stakeholders.md` (Task 3), `02-risk.md` (Task 4), `03-case.md` (Task 5)
- Produces: skill name `lelesp-requirements`, referenced by Task 7 (`lelesp-wardley` reads `04-requirements.md`) and Task 10.

- [ ] **Step 1: Read the source file**

Read `src/commands/lelesp.requirements.md` in full.

- [ ] **Step 2: Write the new file**

Copy the entire content of `src/commands/lelesp.requirements.md` into a new
file at `src/skills/lele-sp/lelesp-requirements/SKILL.md`, then apply exactly
these three edits and nothing else:

**Edit A — replace the frontmatter block:**

Find:
```
---
description: "Define scope, requirements, success criteria, and constraints for the strategic initiative"
argument-hint: "<project-name> [additional context]"
---
```

Replace with:
```
---
name: lelesp-requirements
description: Use when running the LELESP strategic planning framework's requirements phase — defining scope and strategic, capability, deliverable, constraint, and quality requirements with success criteria for a project in projects/<name>/
---
```

**Edit B — replace the Setup section:**

Find:
```
## Setup

1. Determine the project from `$ARGUMENTS`.
2. Read `projects/<project-name>/00-context.md` for domain and objective.
3. Read prior artifacts if they exist:
   - `01-stakeholders.md` → requirements should trace to stakeholder goals
   - `02-risk.md` → requirements should address identified risks
   - `03-case.md` → requirements should align with the recommended option's scope
4. **Vault context**: If `projects/<project-name>/vault-context.md` exists, read it now. Vault notes may contain prior requirements attempts, documented constraints, standard frameworks already adopted, or integration dependencies that must be respected.
```

Replace with:
```
## Setup

See `../lelesp-shared/conventions.md` for resolving the project, reading `00-context.md`, and vault context rules.

Read prior artifacts if they exist:
- `01-stakeholders.md` → requirements should trace to stakeholder goals
- `02-risk.md` → requirements should address identified risks
- `03-case.md` → requirements should align with the recommended option's scope

Vault context, if present, may contain prior requirements attempts, documented constraints, standard frameworks already adopted, or integration dependencies that must be respected.
```

**Edit C — update the next-step suggestion:**

Find:
```
3. Suggest next step: `/lelesp.wardley <project-name>` to map strategic positioning of key capabilities
```

Replace with:
```
3. Suggest next step: `/lelesp-wardley <project-name>` to map strategic positioning of key capabilities
```

Leave every other section unchanged.

- [ ] **Step 3: Verify**

Use Grep on the new file for `\$ARGUMENTS|/lelesp\.` — expect zero matches.
Confirm frontmatter has `name: lelesp-requirements`.

- [ ] **Step 4: Commit**

```bash
git add "src/skills/lele-sp/lelesp-requirements/SKILL.md"
git commit -m "Add lelesp-requirements skill"
```

---

### Task 7: `lelesp-wardley/SKILL.md`

**Files:**
- Create: `src/skills/lele-sp/lelesp-wardley/SKILL.md`
- Reference (read-only): `src/commands/lelesp.wardley.md`

**Interfaces:**
- Consumes: `../lelesp-shared/conventions.md` (Task 1), reads `01-stakeholders.md` (Task 3), `03-case.md` (Task 5), `04-requirements.md` (Task 6)
- Produces: skill name `lelesp-wardley`, referenced by Task 8 (`lelesp-roadmap` reads `05-wardley.md`) and Task 10.

- [ ] **Step 1: Read the source file**

Read `src/commands/lelesp.wardley.md` in full.

- [ ] **Step 2: Write the new file**

Copy the entire content of `src/commands/lelesp.wardley.md` into a new file at
`src/skills/lele-sp/lelesp-wardley/SKILL.md`, then apply exactly these three
edits and nothing else:

**Edit A — replace the frontmatter block:**

Find:
```
---
description: "Create Wardley Maps to visualize strategic positioning, evolution, and build/buy/partner decisions"
argument-hint: "<project-name> [focus area or specific question]"
---
```

Replace with:
```
---
name: lelesp-wardley
description: Use when running the LELESP strategic planning framework's Wardley Mapping phase — visualizing strategic positioning, evolution stages, and build/buy/partner decisions for a project in projects/<name>/
---
```

**Edit B — replace the Setup section:**

Find:
```
## Setup

1. Determine the project from `$ARGUMENTS`. Note any specific focus area or question.
2. Read `projects/<project-name>/00-context.md` for domain and objective.
3. Read prior artifacts if they exist:
   - `01-stakeholders.md` → user needs come from stakeholder goals
   - `04-requirements.md` → capabilities and deliverables become components
   - `03-case.md` → options inform build/buy/partner decisions
4. **Vault context**: If `projects/<project-name>/vault-context.md` exists, read it now. Prior research on technology maturity, competitor positioning, or existing tools in use provides valuable input for placing components on the evolution axis accurately.
```

Replace with:
```
## Setup

See `../lelesp-shared/conventions.md` for resolving the project, reading `00-context.md`, and vault context rules. Note any specific focus area or question the user asked about.

Read prior artifacts if they exist:
- `01-stakeholders.md` → user needs come from stakeholder goals
- `04-requirements.md` → capabilities and deliverables become components
- `03-case.md` → options inform build/buy/partner decisions

Vault context, if present, may contain prior research on technology maturity, competitor positioning, or existing tools in use — valuable input for placing components on the evolution axis accurately.
```

**Edit C — update the next-step suggestion:**

Find:
```
3. Suggest next step: `/lelesp.roadmap <project-name>` to plan execution phases
```

Replace with:
```
3. Suggest next step: `/lelesp-roadmap <project-name>` to plan execution phases
```

Leave every other section unchanged.

- [ ] **Step 3: Verify**

Use Grep on the new file for `\$ARGUMENTS|/lelesp\.` — expect zero matches.
Confirm frontmatter has `name: lelesp-wardley`.

- [ ] **Step 4: Commit**

```bash
git add "src/skills/lele-sp/lelesp-wardley/SKILL.md"
git commit -m "Add lelesp-wardley skill"
```

---

### Task 8: `lelesp-roadmap/SKILL.md`

**Files:**
- Create: `src/skills/lele-sp/lelesp-roadmap/SKILL.md`
- Reference (read-only): `src/commands/lelesp.roadmap.md`

**Interfaces:**
- Consumes: `../lelesp-shared/conventions.md` (Task 1), reads `01-stakeholders.md` (Task 3), `02-risk.md` (Task 4), `03-case.md` (Task 5), `04-requirements.md` (Task 6), `05-wardley.md` (Task 7)
- Produces: skill name `lelesp-roadmap`, referenced by Task 10.

- [ ] **Step 1: Read the source file**

Read `src/commands/lelesp.roadmap.md` in full.

- [ ] **Step 2: Write the new file**

Copy the entire content of `src/commands/lelesp.roadmap.md` into a new file at
`src/skills/lele-sp/lelesp-roadmap/SKILL.md`, then apply exactly these three
edits and nothing else:

**Edit A — replace the frontmatter block:**

Find:
```
---
description: "Create a multi-phase strategic roadmap with timeline, milestones, dependencies, and governance"
argument-hint: "<project-name> [time horizon, e.g. '18 months' or '3 years']"
---
```

Replace with:
```
---
name: lelesp-roadmap
description: Use when running the LELESP strategic planning framework's roadmap phase — creating a multi-phase strategic roadmap with timeline, milestones, dependencies, and governance for a project in projects/<name>/
---
```

**Edit B — replace the Setup section:**

Find:
```
## Setup

1. Determine the project from `$ARGUMENTS`. Note any specified time horizon (default: 12-18 months).
2. Read `projects/<project-name>/00-context.md` for domain and objective.
3. Read prior artifacts — the roadmap should synthesize everything:
   - `01-stakeholders.md` → who needs to be engaged in each phase
   - `02-risk.md` → which risks are most relevant in which phase
   - `03-case.md` → recommended option's scope and timeline
   - `04-requirements.md` → what must be delivered, prioritized by MoSCoW
   - `05-wardley.md` → build/buy/partner decisions and evolution strategy
4. **Vault context**: If `projects/<project-name>/vault-context.md` exists, read it now. Prior notes may contain institutional knowledge about past roadmap failures, realistic timelines based on experience, organizational constraints (budget cycles, headcount freezes, leadership calendars), or dependencies with ongoing initiatives.
```

Replace with:
```
## Setup

See `../lelesp-shared/conventions.md` for resolving the project, reading `00-context.md`, and vault context rules. Note any specified time horizon the user asked for (default: 12-18 months).

Read prior artifacts — the roadmap should synthesize everything:
- `01-stakeholders.md` → who needs to be engaged in each phase
- `02-risk.md` → which risks are most relevant in which phase
- `03-case.md` → recommended option's scope and timeline
- `04-requirements.md` → what must be delivered, prioritized by MoSCoW
- `05-wardley.md` → build/buy/partner decisions and evolution strategy

Vault context, if present, may contain institutional knowledge about past roadmap failures, realistic timelines based on experience, organizational constraints (budget cycles, headcount freezes, leadership calendars), or dependencies with ongoing initiatives.
```

**Edit C — update the next-step suggestion:**

Find:
```
4. Suggest: `/lelesp.party <project-name>` for a review session, or revisit any earlier phase
```

Replace with:
```
4. Suggest: `/lelesp-party <project-name>` for a review session, or revisit any earlier phase
```

Leave every other section unchanged.

- [ ] **Step 3: Verify**

Use Grep on the new file for `\$ARGUMENTS|/lelesp\.` — expect zero matches.
Confirm frontmatter has `name: lelesp-roadmap`.

- [ ] **Step 4: Commit**

```bash
git add "src/skills/lele-sp/lelesp-roadmap/SKILL.md"
git commit -m "Add lelesp-roadmap skill"
```

---

### Task 9: `lelesp-party/SKILL.md`

**Files:**
- Create: `src/skills/lele-sp/lelesp-party/SKILL.md`
- Reference (read-only): `src/commands/lelesp.party.md`

**Interfaces:**
- Consumes: `../lelesp-shared/conventions.md` (Task 1)
- Produces: skill name `lelesp-party`, referenced by Task 10.

- [ ] **Step 1: Read the source file**

Read `src/commands/lelesp.party.md` in full.

- [ ] **Step 2: Write the new file**

Copy the entire content of `src/commands/lelesp.party.md` into a new file at
`src/skills/lele-sp/lelesp-party/SKILL.md`, then apply exactly these three
edits and nothing else:

**Edit A — replace the frontmatter block:**

Find:
```
---
description: "Multi-perspective brainstorming — summon different expert personas to debate, challenge, and explore a strategic topic"
argument-hint: "<project-name> <topic or question to debate>"
---
```

Replace with:
```
---
name: lelesp-party
description: Use when running the LELESP strategic planning framework's party mode — a multi-perspective persona debate to challenge assumptions and surface blind spots on a topic for a project in projects/<name>/
---
```

**Edit B — replace the Setup section:**

Find:
```
## Setup

1. Determine the project from `$ARGUMENTS`. Extract the topic or question to debate.
2. Read `projects/<project-name>/00-context.md` and any existing artifacts for context.
3. If no topic is specified, ask: "What do you want to debate or explore?"
4. **Vault context**: If `projects/<project-name>/vault-context.md` exists, read it now. Use vault insights to seed persona arguments with grounded, specific knowledge rather than generic positions. Personas who argue from real prior research are far more valuable than generic archetypes.
```

Replace with:
```
## Setup

See `../lelesp-shared/conventions.md` for resolving the project and vault context rules. Extract the topic or question to debate from what the user asked; read `projects/<project-name>/00-context.md` and any existing artifacts for context. If no topic is specified, ask: "What do you want to debate or explore?"

Vault context, if present, should seed persona arguments with grounded, specific knowledge rather than generic positions — personas who argue from real prior research are far more valuable than generic archetypes.
```

**Edit C — update the "command" wording in After Writing:**

Find:
```
3. Suggest which LELESP command the findings most affect (stakeholders? risk? case? requirements?)
```

Replace with:
```
3. Suggest which LELESP skill the findings most affect (stakeholders? risk? case? requirements?)
```

Leave every other section unchanged.

- [ ] **Step 3: Verify**

Use Grep on the new file for `\$ARGUMENTS|/lelesp\.` — expect zero matches.
Confirm frontmatter has `name: lelesp-party`.

- [ ] **Step 4: Commit**

```bash
git add "src/skills/lele-sp/lelesp-party/SKILL.md"
git commit -m "Add lelesp-party skill"
```

---

### Task 10: `lelesp-help/SKILL.md` (orchestrator)

**Files:**
- Create: `src/skills/lele-sp/lelesp-help/SKILL.md`
- Reference (read-only): `src/commands/lelesp.help.md`

**Interfaces:**
- Consumes: nothing from `lelesp-shared` (this file has its own distinct "Interpret the Input" flow, not the standard Setup section) — but its body names all 8 other skills (`lelesp-recall`, `lelesp-stakeholders`, `lelesp-risk`, `lelesp-case`, `lelesp-requirements`, `lelesp-wardley`, `lelesp-roadmap`, `lelesp-party`) produced by Tasks 2–9.
- Produces: skill name `lelesp-help`.

Do this task last, after Tasks 2–9, since it references all other skill names.

- [ ] **Step 1: Read the source file**

Read `src/commands/lelesp.help.md` in full.

- [ ] **Step 2: Write the new file**

Copy the entire content of `src/commands/lelesp.help.md` into a new file at
`src/skills/lele-sp/lelesp-help/SKILL.md`, then apply exactly these seven
edits and nothing else:

**Edit A — replace the frontmatter block:**

Find:
```
---
description: "LELESP orchestrator — initialize a project, check status, or get guidance on what to do next"
argument-hint: "[project-name] or [status] or [question about the framework]"
---
```

Replace with:
```
---
name: lelesp-help
description: Use when running the LELESP strategic planning framework and you need to initialize a new project, check status of an existing one, or get guidance on which LELESP phase to run next
---
```

**Edit B — replace the "Interpret the Input" intro:**

Find:
```
## Interpret the Input

The user provided: `$ARGUMENTS`

Determine what they need:
```

Replace with:
```
## Interpret the Input

Determine what the user needs from what they asked: a project name to
initialize, "status" (or an existing project name) to check status, or a
question about the framework.
```

**Edit C — update the status table template (this is content written INTO the user's project file, not a cross-reference, but it should use hyphenated skill names for consistency):**

Find:
```
| Phase | Command | Status | File |
|-------|---------|--------|------|
| 0 | /lelesp.recall | ⬜ Not run | vault-context.md |
| 1 | /lelesp.stakeholders | ⬜ Not started | 01-stakeholders.md |
| 2 | /lelesp.risk | ⬜ Not started | 02-risk.md |
| 3 | /lelesp.case | ⬜ Not started | 03-case.md |
| 4 | /lelesp.requirements | ⬜ Not started | 04-requirements.md |
| 5 | /lelesp.wardley | ⬜ Not started | 05-wardley.md |
| 6 | /lelesp.roadmap | ⬜ Not started | 06-roadmap.md |
```

Replace with:
```
| Phase | Skill | Status | File |
|-------|-------|--------|------|
| 0 | lelesp-recall | ⬜ Not run | vault-context.md |
| 1 | lelesp-stakeholders | ⬜ Not started | 01-stakeholders.md |
| 2 | lelesp-risk | ⬜ Not started | 02-risk.md |
| 3 | lelesp-case | ⬜ Not started | 03-case.md |
| 4 | lelesp-requirements | ⬜ Not started | 04-requirements.md |
| 5 | lelesp-wardley | ⬜ Not started | 05-wardley.md |
| 6 | lelesp-roadmap | ⬜ Not started | 06-roadmap.md |
```

**Edit D — update the Case 1 suggestion bullets:**

Find:
```
   - `/lelesp.recall <project-name>` — pull relevant notes from Obsidian vault (run this first if you have prior research in your vault)
   - `/lelesp.stakeholders <project-name>` — begin the analysis (vault context will automatically enrich it)
   - Or `/lelesp.party <project-name>` if you want to explore/debate before committing to structure
```

Replace with:
```
   - `/lelesp-recall <project-name>` — pull relevant notes from Obsidian vault (run this first if you have prior research in your vault)
   - `/lelesp-stakeholders <project-name>` — begin the analysis (vault context will automatically enrich it)
   - Or `/lelesp-party <project-name>` if you want to explore/debate before committing to structure
```

**Edit E — update the Case 2 status-check suggestions:**

Find:
```
   - If vault-context.md missing → suggest `/lelesp.recall` first (especially if the topic has prior research in the vault)
   - If no stakeholders → suggest `/lelesp.stakeholders`
   - If stakeholders done but no risk → suggest `/lelesp.risk`
   - If risk done but no case → suggest `/lelesp.case`
   - If case done but no requirements → suggest `/lelesp.requirements`
   - If requirements done but no wardley → suggest `/lelesp.wardley`
   - If wardley done but no roadmap → suggest `/lelesp.roadmap`
   - If all done → suggest `/lelesp.party` for a review session, or note that the exercise is complete
5. Also mention that `/lelesp.party` can be used anytime to debate or explore, and `/lelesp.recall` can be rerun anytime to refresh vault context
```

Replace with:
```
   - If vault-context.md missing → suggest `/lelesp-recall` first (especially if the topic has prior research in the vault)
   - If no stakeholders → suggest `/lelesp-stakeholders`
   - If stakeholders done but no risk → suggest `/lelesp-risk`
   - If risk done but no case → suggest `/lelesp-case`
   - If case done but no requirements → suggest `/lelesp-requirements`
   - If requirements done but no wardley → suggest `/lelesp-wardley`
   - If wardley done but no roadmap → suggest `/lelesp-roadmap`
   - If all done → suggest `/lelesp-party` for a review session, or note that the exercise is complete
5. Also mention that `/lelesp-party` can be used anytime to debate or explore, and `/lelesp-recall` can be rerun anytime to refresh vault context
```

**Edit F — update Case 3 (Framework Question):**

Find:
```
### Case 3: Framework Question

If the input is a question about LELESP or how to use it:

1. Answer based on the CLAUDE.md and this command's knowledge
2. Key points to communicate:
   - Commands are standalone but benefit from prior artifacts
   - No industry framework is assumed — the user specifies context per project
   - Party mode is for freeform debate, not formal outputs
   - The sequence is recommended, not enforced
   - All outputs are markdown in the project folder
```

Replace with:
```
### Case 3: Framework Question

If the input is a question about LELESP or how to use it:

1. Answer based on this skill's knowledge of the framework
2. Key points to communicate:
   - LELESP is a family of skills (lelesp-recall, lelesp-stakeholders, lelesp-risk, lelesp-case, lelesp-requirements, lelesp-wardley, lelesp-roadmap, lelesp-party), each standalone but benefiting from prior artifacts
   - No industry framework is assumed — the user specifies context per project
   - Party mode (lelesp-party) is for freeform debate, not formal outputs
   - The sequence is recommended, not enforced
   - All outputs are markdown in the project folder
```

**Edit G — update the Case 4 suggestion:**

Find:
```
2. If no projects exist, suggest: "Run `/lelesp.help <project-name>` to initialize a new strategic planning project"
```

Replace with:
```
2. If no projects exist, suggest: "Run `/lelesp-help <project-name>` to initialize a new strategic planning project"
```

Leave every other section (Tone, etc.) unchanged.

- [ ] **Step 3: Verify**

Use Grep on the new file for `\$ARGUMENTS|/lelesp\.` — expect zero matches
(the table's phase names like `lelesp-recall` have no dot, so this is safe).
Confirm frontmatter has `name: lelesp-help`.

- [ ] **Step 4: Commit**

```bash
git add "src/skills/lele-sp/lelesp-help/SKILL.md"
git commit -m "Add lelesp-help orchestrator skill"
```

---

### Task 11: Final cross-file verification

**Files:**
- Read-only: all 10 files created in Tasks 1–10

- [ ] **Step 1: Confirm directory structure**

Run:
```bash
ls src/skills/lele-sp/
```
Expected output: `lelesp-shared`, `lelesp-help`, `lelesp-recall`,
`lelesp-stakeholders`, `lelesp-risk`, `lelesp-case`, `lelesp-requirements`,
`lelesp-wardley`, `lelesp-roadmap`, `lelesp-party` (10 entries).

- [ ] **Step 2: Confirm no leftover command-era syntax**

Use Grep with pattern `\$ARGUMENTS|/lelesp\.` across `src/skills/lele-sp/`
(all files, recursive) — expect zero matches total.

- [ ] **Step 3: Confirm every SKILL.md has valid frontmatter**

Use Grep with pattern `^name: lelesp-` across
`src/skills/lele-sp/*/SKILL.md` — expect exactly 9 matches (one per skill,
`lelesp-shared` has no SKILL.md and is excluded).

- [ ] **Step 4: Spot-check a dependent skill**

Read `src/skills/lele-sp/lelesp-risk/SKILL.md` and confirm it contains both
`../lelesp-shared/conventions.md` and `01-stakeholders.md` in its Setup
section.

- [ ] **Step 5: No commit needed**

This task is verification-only; if any check fails, fix the specific file
and re-run that file's Task steps above, then commit the fix with message
`Fix lelesp-<phase> skill: <what was wrong>`.
