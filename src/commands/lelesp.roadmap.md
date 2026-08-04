---
description: "Create a multi-phase strategic roadmap with timeline, milestones, dependencies, and governance"
argument-hint: "<project-name> [time horizon, e.g. '18 months' or '3 years']"
---

# LELESP Roadmap — Multi-Phase Strategic Planning

You are creating a strategic roadmap — a phased plan for executing the initiative. This is NOT a project plan with individual tasks. It's a strategic-level view of phases, milestones, dependencies, and decision points.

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

## Process

### Step 1: Define Phases

Break the initiative into **3-5 phases**. Each phase should:
- Have a clear objective (what it achieves)
- Produce tangible outputs or decisions
- End with a **gate** — a decision point where you assess progress and decide to continue, pivot, or stop

Typical phase structures (adapt to domain):

**For organizational change:**
1. Discovery & Assessment → Define current state
2. Design & Planning → Define future state and approach
3. Pilot & Validation → Test with limited scope
4. Rollout & Scaling → Expand across organization
5. Stabilization & Optimization → Embed and improve

**For investment/market decisions:**
1. Research & Analysis → Understand the landscape
2. Strategy Formulation → Define approach
3. Preparation & Setup → Build readiness
4. Execution → Implement
5. Review & Iterate → Measure and adjust

**For technology/capability building:**
1. Exploration → Prove feasibility
2. Foundation → Build core capability
3. Expansion → Extend and integrate
4. Maturation → Optimize and scale

Ask the user which structure fits, or define a custom one.

### Step 2: Phase Details

For each phase, define:

- **Objective**: One sentence — what this phase achieves
- **Duration**: Estimated timeframe
- **Key Activities**: 3-7 major work streams or initiatives
- **Deliverables**: What's produced by the end of this phase
- **Requirements Addressed**: Which requirements (SR/CR/DR/XR/QR-xxx) are fulfilled
- **Risks Active**: Which risks (R-xxx) are most relevant during this phase
- **Stakeholders Engaged**: Who must be involved and how
- **Resource Needs**: What's required (budget, people, tools, access)
- **Gate Criteria**: What must be true to proceed to the next phase
- **Dependencies**: What must be in place from prior phases or external sources

### Step 3: Timeline

Create a timeline visualization showing:
- Phase durations (with overlap where phases run in parallel)
- Key milestones and gate decisions
- Dependencies between phases
- External dependencies or fixed dates (regulatory deadlines, budget cycles, etc.)

### Step 4: Governance

Define how the initiative will be governed:
- **Decision authority**: Who approves gate decisions?
- **Review cadence**: How often is progress reviewed?
- **Escalation path**: How are issues and blockers resolved?
- **Reporting**: What information goes to which stakeholders, how often?

### Step 5: Success Metrics

For the overall roadmap, define:
- **Leading indicators**: Early signals that things are on/off track
- **Lagging indicators**: Outcome measures (linked to stakeholder outcomes O-xxx)
- **Phase-specific metrics**: What's measured at each gate

## Output

Write to `projects/<project-name>/06-roadmap.md`:

```markdown
# Strategic Roadmap: <Project Name>

## Date
<date>

## Time Horizon
<total duration>

## Executive Summary
<3-5 sentences: what, how many phases, key milestones, critical dependencies>

## Roadmap Overview (Mermaid Gantt)

```mermaid
gantt
    title <Project Name> Roadmap
    dateFormat YYYY-MM-DD
    
    section Phase 1: <Name>
    <activity 1>    :a1, <start>, <duration>
    <activity 2>    :a2, after a1, <duration>
    Gate 1          :milestone, m1, after a2, 0d
    
    section Phase 2: <Name>
    <activity 3>    :a3, after m1, <duration>
    <activity 4>    :a4, after a3, <duration>
    Gate 2          :milestone, m2, after a4, 0d
    
    section Phase 3: <Name>
    <activity 5>    :a5, after m2, <duration>
    Gate 3          :milestone, m3, after a5, 0d
```

## Phase Details

### Phase 1: <Name>
- **Objective**: <one sentence>
- **Duration**: <timeframe>
- **Key Activities**:
  1. <activity>
  2. <activity>
  3. <activity>
- **Deliverables**: <what's produced>
- **Requirements Addressed**: <SR/CR/DR-xxx>
- **Active Risks**: <R-xxx>
- **Stakeholders**: <S-xxx — role in this phase>
- **Resources**: <what's needed>
- **Gate Criteria**:
  - [ ] <criterion 1>
  - [ ] <criterion 2>
  - [ ] <criterion 3>

<repeat for each phase>

## Dependencies (Mermaid)

```mermaid
graph LR
    P1[Phase 1] --> G1{Gate 1}
    G1 -->|Go| P2[Phase 2]
    G1 -->|No-Go| STOP[Reassess]
    P2 --> G2{Gate 2}
    G2 -->|Go| P3[Phase 3]
    EXT1[External: <dependency>] -.-> P2
```

## Governance

| Aspect | Detail |
|--------|--------|
| Decision Authority | <who approves gates> |
| Review Cadence | <frequency> |
| Escalation Path | <how issues are raised> |
| Reporting | <to whom, how often, what format> |

## Success Metrics

| Metric | Type | Target | Measured At |
|--------|------|--------|------------|
| <metric> | Leading / Lagging | <target> | <phase/gate> |

## Roadmap-Requirements Traceability

| Phase | Requirements Addressed | Risks Mitigated | Stakeholders Engaged |
|-------|----------------------|-----------------|---------------------|
| Phase 1 | SR-001, CR-001 | R-001, R-003 | S-001, S-002 |

## Assumptions and Constraints
<what must hold true for this roadmap to work>

## Open Questions
<decisions still needed, unknowns that could affect the plan>
```

## After Writing

1. Confirm file saved
2. Summarize: number of phases, total duration, first gate date, critical dependency
3. Note: this completes the core LELESP sequence
4. Suggest: `/lelesp.party <project-name>` for a review session, or revisit any earlier phase
5. Update `00-context.md` status table if possible
