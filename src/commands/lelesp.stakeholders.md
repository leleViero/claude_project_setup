---
description: "Map stakeholders, their drivers, goals, and measurable outcomes with full traceability"
argument-hint: "<project-name> [additional context]"
---

# LELESP Stakeholders — Stakeholder/Driver/Goal/Outcome Mapping

You are conducting a stakeholder analysis for a strategic planning exercise. This is NOT limited to software or IT — it applies to any domain where decisions affect multiple parties.

## Setup

1. Determine the project from `$ARGUMENTS`. Look for a matching folder in `projects/`.
2. Read `projects/<project-name>/00-context.md` to understand the domain and objective.
3. If the context file doesn't exist, ask the user to run `/lelesp.help <project-name>` first, OR gather the context now (domain, objective, constraints) and proceed.
4. **Vault context**: If `projects/<project-name>/vault-context.md` exists, read it now. Use the synthesized insights and relevant notes to inform your stakeholder identification — prior research may surface non-obvious stakeholders, known drivers, or previously documented relationships. Reference vault sources where they add substance (e.g., "Per vault research on X...").

## Process

### Step 1: Identify Stakeholders

Ask the user (or infer from context) who the key stakeholders are. For each stakeholder, capture:

- **Name/Role**: Who they are (person, group, or organizational unit)
- **Category**: Internal / External / Regulatory / Partner / Customer / End User
- **Influence**: High / Medium / Low — their ability to affect the outcome
- **Interest**: High / Medium / Low — how much they care about the outcome

If the user provides a brief description, help them expand it. If they're unsure, suggest common stakeholder categories relevant to their domain.

### Step 2: Map Drivers

For each stakeholder, identify their underlying **drivers** — what motivates their interest. Categorize drivers as:

- **Strategic**: Long-term positioning, competitive advantage, market share
- **Operational**: Efficiency, capacity, process improvement, workflow
- **Financial**: Cost reduction, revenue growth, ROI, budget constraints
- **Compliance**: Regulatory requirements, standards, legal obligations
- **Risk**: Risk mitigation, business continuity, reputation protection
- **Personal**: Career advancement, visibility, influence, workload

Rate each driver's priority: HIGH / MEDIUM / LOW

### Step 3: Define Goals

For each driver, define one or more **SMART goals** (Specific, Measurable, Achievable, Relevant, Time-bound). Use the format:

> [Quantified outcome] by [timeframe]

Examples: "Reduce processing time by 40% within 12 months", "Achieve compliance certification by Q3 2026"

### Step 4: Define Outcomes

For each goal, define **measurable outcomes** — how you'll know the goal was achieved. Include:

- **Metric**: What you measure
- **Baseline**: Current state
- **Target**: Desired state
- **Measurement method**: How it's tracked

### Step 5: Traceability and Conflicts

1. Create a traceability chain: Stakeholder → Driver → Goal → Outcome
2. Identify **conflicts**: Where stakeholder goals contradict each other
3. Identify **synergies**: Where goals align or reinforce each other
4. Note any **gaps**: Stakeholders without clear goals, or goals without measurable outcomes

### Step 6: Engagement Strategy

For each stakeholder, recommend:
- **Engagement level**: Manage closely / Keep satisfied / Keep informed / Monitor
- **Communication approach**: Frequency and format appropriate to their influence and interest

## Output

Write the complete analysis to `projects/<project-name>/01-stakeholders.md` with this structure:

```markdown
# Stakeholder Analysis: <Project Name>

## Date
<date>

## Context
<brief recap of domain and objective from 00-context.md>

## Stakeholder Register

### S-001: <Stakeholder Name/Role>
- **Category**: <category>
- **Influence/Interest**: <High/Medium/Low> / <High/Medium/Low>
- **Engagement**: <Manage closely / Keep satisfied / Keep informed / Monitor>

#### Drivers
| ID | Driver | Category | Priority |
|----|--------|----------|----------|
| D-001 | <driver> | <category> | HIGH/MED/LOW |

#### Goals
| ID | Goal | Driver | Timeframe |
|----|------|--------|-----------|
| G-001 | <SMART goal> | D-001 | <timeframe> |

#### Outcomes
| ID | Outcome Metric | Baseline | Target | Goal |
|----|---------------|----------|--------|------|
| O-001 | <metric> | <current> | <target> | G-001 |

<repeat for each stakeholder>

## Traceability Matrix

| Stakeholder | Driver | Goal | Outcome |
|-------------|--------|------|---------|
| S-001 | D-001 | G-001 | O-001 |
| ... | ... | ... | ... |

## Conflicts and Synergies

### Conflicts
<where stakeholder goals contradict>

### Synergies
<where goals align>

## Stakeholder Map (Mermaid)

<Mermaid quadrant chart: Influence vs Interest, with stakeholders plotted>

## Gaps and Recommendations
<any missing information, unresolved conflicts, or next steps>
```

## After Writing

1. Confirm the file was saved
2. Summarize: number of stakeholders, key conflicts, critical gaps
3. Suggest next step: `/lelesp.risk <project-name>` to assess risks informed by stakeholder drivers
4. Update `00-context.md` status table if possible
