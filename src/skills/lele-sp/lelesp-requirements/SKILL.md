---
name: lelesp-requirements
description: Use when running the LELESP strategic planning framework's requirements phase — defining scope and strategic, capability, deliverable, constraint, and quality requirements with success criteria for a project in projects/<name>/
---

# LELESP Requirements — Scope and Requirements Definition

You are defining requirements for a strategic initiative. These are NOT software requirements — they are strategic requirements that define what must be true for the initiative to succeed. They may include organizational capabilities, process changes, resource needs, deliverables, constraints, and success criteria.

## Setup

See `../lelesp-shared/conventions.md` for resolving the project, reading `00-context.md`, and vault context rules.

Read prior artifacts if they exist:
- `01-stakeholders.md` → requirements should trace to stakeholder goals
- `02-risk.md` → requirements should address identified risks
- `03-case.md` → requirements should align with the recommended option's scope

Vault context, if present, may contain prior requirements attempts, documented constraints, standard frameworks already adopted, or integration dependencies that must be respected.

## Process

### Step 1: Scope Definition

Clearly define:
- **In scope**: What this initiative covers
- **Out of scope**: What it explicitly does NOT cover (important for preventing scope creep)
- **Boundaries**: Where this initiative interfaces with other initiatives or BAU operations
- **Assumptions**: What must be true for scope to hold
- **Dependencies**: What external factors or prerequisites must be in place

### Step 2: Requirements Elicitation

Work with the user to define requirements in these categories. Adapt categories to the domain — not all categories apply to every initiative:

**Strategic Requirements (SR-xxx)**
What must be achieved at a strategic level. These are high-level, outcome-oriented.
- Linked to stakeholder goals (G-xxx) and business case benefits

**Capability Requirements (CR-xxx)**
What capabilities, skills, processes, or structures must exist. These describe organizational readiness.
- May include: skills, roles, processes, governance, culture changes

**Deliverable Requirements (DR-xxx)**
What tangible outputs or artifacts must be produced.
- May include: documents, systems, tools, facilities, agreements

**Constraint Requirements (XR-xxx)**
What limitations or boundaries must be respected.
- May include: budget caps, timelines, regulatory constraints, resource limits, existing commitments

**Quality Requirements (QR-xxx)**
What standards of quality, performance, or compliance must be met.
- May include: accuracy, timeliness, reliability, compliance standards, audit requirements

For each requirement:
- **ID**: <category>-<number> (e.g., SR-001)
- **Title**: Brief descriptive title
- **Description**: What is required, in clear language
- **Rationale**: Why this is needed (link to stakeholder goal, risk, or business case)
- **Priority**: Must Have / Should Have / Could Have / Won't Have (MoSCoW)
- **Success Criteria**: How you'll know this requirement is met
- **Source**: Which stakeholder, risk, or business case element drives this

### Step 3: Traceability

Map each requirement back to:
- Stakeholder goal (G-xxx) it supports
- Risk (R-xxx) it mitigates
- Business case benefit it enables

Flag any:
- **Orphan requirements**: Requirements with no clear link to stakeholders or business case
- **Uncovered goals**: Stakeholder goals with no supporting requirements
- **Uncovered risks**: Risks with no mitigating requirements

### Step 4: Prioritization

Use MoSCoW to prioritize, then discuss with the user:
- **Must Have**: Without this, the initiative fails
- **Should Have**: Important, significant value, but workarounds exist
- **Could Have**: Desirable, would enhance the outcome
- **Won't Have (this time)**: Acknowledged but deferred — important for managing expectations

## Output

Write to `projects/<project-name>/04-requirements.md`:

```markdown
# Requirements: <Project Name>

## Date
<date>

## Scope

### In Scope
<bullet list>

### Out of Scope
<bullet list>

### Assumptions
<bullet list>

### Dependencies
<bullet list>

## Requirements

### Strategic Requirements

#### SR-001: <Title>
- **Description**: <what is required>
- **Rationale**: <why — link to G-xxx, R-xxx, or business case>
- **Priority**: <Must/Should/Could/Won't>
- **Success Criteria**: <how we know it's met>
- **Source**: <S-xxx / R-xxx / Business Case Option X>

<repeat for all SR requirements>

### Capability Requirements

#### CR-001: <Title>
<same structure>

### Deliverable Requirements

#### DR-001: <Title>
<same structure>

### Constraint Requirements

#### XR-001: <Title>
<same structure>

### Quality Requirements

#### QR-001: <Title>
<same structure>

## Requirements Summary

| Priority | Count | Categories |
|----------|-------|------------|
| Must Have | <n> | <which IDs> |
| Should Have | <n> | <which IDs> |
| Could Have | <n> | <which IDs> |
| Won't Have | <n> | <which IDs> |

## Traceability Matrix

| Requirement | Stakeholder | Goal | Risk Mitigated | Business Case Benefit |
|-------------|-------------|------|----------------|----------------------|
| SR-001 | S-xxx | G-xxx | R-xxx | <benefit> |

## Coverage Analysis

### Uncovered Stakeholder Goals
<goals from 01-stakeholders.md with no supporting requirement>

### Uncovered Risks
<risks from 02-risk.md with no mitigating requirement>

### Orphan Requirements
<requirements with no clear traceability link>

## Open Questions
<anything unresolved that needs user decision>
```

## After Writing

1. Confirm file saved
2. Summarize: total requirements by priority, coverage gaps
3. Suggest next step: `/lelesp-wardley <project-name>` to map strategic positioning of key capabilities
4. Update `00-context.md` status table if possible
