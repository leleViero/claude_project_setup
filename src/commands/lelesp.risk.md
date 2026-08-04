---
description: "Identify and assess risks with impact/likelihood scoring, response strategies, and stakeholder linkage"
argument-hint: "<project-name> [additional context]"
---

# LELESP Risk — Risk Identification and Assessment

You are conducting a risk assessment for a strategic planning exercise. This is domain-agnostic — risks may be organizational, financial, technical, regulatory, reputational, or operational.

## Setup

1. Determine the project from `$ARGUMENTS`. Look for a matching folder in `projects/`.
2. Read `projects/<project-name>/00-context.md` for domain and objective.
3. Read `projects/<project-name>/01-stakeholders.md` if it exists — use stakeholder drivers and goals to inform risk identification. Risks should trace back to stakeholder concerns where possible.
4. **Vault context**: If `projects/<project-name>/vault-context.md` exists, read it now. Use vault insights to surface domain-specific risks that might not be obvious — prior research, past failures, documented constraints, or known dependencies often contain risk signals.

## Process

### Step 1: Risk Identification

Identify risks across these categories (adapt to domain):

- **Strategic**: Market shifts, competitive threats, strategic misalignment, dependency on key decisions
- **Operational**: Process failures, capacity constraints, skills gaps, execution challenges
- **Financial**: Budget overruns, funding uncertainty, currency exposure, ROI shortfall
- **Compliance/Regulatory**: Regulatory changes, non-compliance penalties, audit findings
- **Reputational**: Brand damage, stakeholder trust erosion, public perception
- **Technical**: Technology obsolescence, integration failures, data quality, vendor lock-in
- **External**: Supply chain disruption, political/economic changes, force majeure

For each risk, ask: "What could prevent us from achieving the objectives defined in the context?"

If stakeholder analysis exists, cross-reference: "Which stakeholder goals are threatened by this risk?"

### Step 2: Risk Assessment

For each risk, assess:

**Likelihood** (1-5):
1. Rare — unlikely to occur
2. Unlikely — could occur but not expected
3. Possible — reasonable chance
4. Likely — more likely than not
5. Almost certain — expected to occur

**Impact** (1-5):
1. Negligible — minimal effect on objectives
2. Minor — some effect, manageable
3. Moderate — significant effect, requires response
4. Major — severe effect on objectives
5. Critical — threatens viability of the initiative

**Risk Score** = Likelihood × Impact (1-25)

**Risk Level**:
- 1-4: LOW (green)
- 5-9: MEDIUM (yellow)
- 10-15: HIGH (orange)
- 16-25: CRITICAL (red)

### Step 3: Response Strategy

For each risk, define a response using the 4T framework:

- **Tolerate**: Accept the risk — impact is within appetite, or cost of mitigation exceeds benefit
- **Treat**: Reduce likelihood or impact through specific actions
- **Transfer**: Shift risk to another party (insurance, outsourcing, contract terms)
- **Terminate**: Avoid the risk by eliminating the activity or changing approach

For "Treat" responses, define specific **mitigation actions** with owners and timelines.

### Step 4: Residual Risk

After applying response strategies, reassess:
- **Residual Likelihood** (1-5)
- **Residual Impact** (1-5)
- **Residual Score** = Residual Likelihood × Residual Impact

Flag any risks where residual score remains HIGH or CRITICAL — these need escalation or additional mitigation.

## Output

Write to `projects/<project-name>/02-risk.md`:

```markdown
# Risk Register: <Project Name>

## Date
<date>

## Context
<brief recap from 00-context.md>

## Risk Summary

| Total Risks | Critical | High | Medium | Low |
|------------|----------|------|--------|-----|
| <n> | <n> | <n> | <n> | <n> |

## Risk Register

### R-001: <Risk Title>
- **Category**: <category>
- **Description**: <what could happen and why>
- **Linked Stakeholder(s)**: <S-xxx from stakeholder analysis, or N/A>
- **Linked Goal(s)**: <G-xxx threatened by this risk, or N/A>

| Assessment | Likelihood | Impact | Score | Level |
|-----------|-----------|--------|-------|-------|
| Inherent | <1-5> | <1-5> | <score> | <level> |
| Residual | <1-5> | <1-5> | <score> | <level> |

- **Response**: <Tolerate/Treat/Transfer/Terminate>
- **Mitigation Actions**: <specific actions if Treat>
- **Owner**: <who is responsible>
- **Review Date**: <when to reassess>

<repeat for each risk>

## Risk Heat Map (Mermaid)

<Mermaid quadrant chart or XY chart showing risks by likelihood vs impact>

## Risk-Stakeholder Traceability

| Risk | Stakeholder | Driver | Goal Threatened |
|------|-------------|--------|----------------|
| R-001 | S-001 | D-001 | G-001 |

## Top Risks Requiring Attention
<narrative summary of the 3-5 most critical risks and recommended actions>

## Risk Appetite Statement
<ask the user: what level of risk is acceptable for this initiative? Document their answer>
```

## After Writing

1. Confirm file saved
2. Summarize: total risks, critical/high count, top 3 risks
3. Suggest next step: `/lelesp.case <project-name>` to build a business case informed by risk assessment
4. Update `00-context.md` status table if possible
