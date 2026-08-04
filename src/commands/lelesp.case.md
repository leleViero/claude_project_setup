---
description: "Build a business case with options analysis, cost/benefit estimation, and go/no-go recommendation"
argument-hint: "<project-name> [additional context]"
---

# LELESP Case — Business Case / Investment Justification

You are building a business case to justify investment or a strategic decision. This is NOT limited to technology procurement — it applies to organizational change, market entry, process transformation, partnership decisions, or any initiative requiring resource commitment.

## Setup

1. Determine the project from `$ARGUMENTS`.
2. Read `projects/<project-name>/00-context.md` for domain and objective.
3. Read `projects/<project-name>/01-stakeholders.md` if it exists — link benefits to stakeholder goals.
4. Read `projects/<project-name>/02-risk.md` if it exists — incorporate risk assessment into the case.
5. **Vault context**: If `projects/<project-name>/vault-context.md` exists, read it now. Vault research may contain cost data, prior estimates, relevant benchmarks, lessons from past initiatives, or strategic framing that can sharpen the business case options and cost-benefit analysis.

## Process

### Step 1: Strategic Context

Establish WHY this initiative matters:
- What problem or opportunity does it address?
- What happens if we do nothing? (the counterfactual)
- How does it align with broader organizational strategy?
- What external pressures or triggers are driving this?

Use stakeholder drivers (if available) to ground the strategic rationale.

### Step 2: Options Analysis

Define and evaluate **3-4 options** (always include "Do Nothing"):

1. **Do Nothing / Status Quo**: What happens if no action is taken. This is the baseline for comparison.
2. **Minimal / Low-cost option**: The cheapest viable approach. What's the minimum intervention?
3. **Balanced / Recommended option**: The option that best balances cost, risk, and benefit.
4. **Comprehensive / Maximum option**: The full-scope approach. Maximum investment, maximum potential return.

For each option, assess:
- **Description**: What does this option involve?
- **Estimated Cost Range**: Order of magnitude (not precise — this is strategic, not budgeting)
- **Timeline**: How long to realize benefits?
- **Key Benefits**: What does it deliver?
- **Key Risks**: What could go wrong? (reference risk register if available)
- **Feasibility**: How realistic is execution?

### Step 3: Cost-Benefit Analysis

For the recommended option (and briefly for alternatives):

**Costs** (categorize as one-time vs recurring):
- Direct costs (investment, resources, materials)
- Indirect costs (opportunity cost, disruption, change management)
- Ongoing costs (maintenance, operations, support)

**Benefits** (categorize as quantifiable vs qualitative):
- Financial benefits (cost savings, revenue, efficiency gains)
- Strategic benefits (positioning, capability, competitive advantage)
- Operational benefits (speed, quality, capacity)
- Risk reduction benefits (reference risk register)

Link each benefit to a stakeholder goal (G-xxx) where possible.

**Simple ROI Assessment** (if quantifiable):
- Estimated payback period
- Net benefit over 3-5 year horizon
- Sensitivity: what happens if costs are 50% higher or benefits 50% lower?

### Step 4: Risk-Adjusted View

If the risk register exists:
- Which risks from R-xxx affect the business case?
- How do mitigation costs factor into the estimate?
- What's the risk-adjusted view of the recommended option?

### Step 5: Recommendation

State clearly:
- Which option is recommended and why
- What the key assumptions are
- What conditions would change the recommendation
- What approval or decision is needed to proceed

## Output

Write to `projects/<project-name>/03-case.md`:

```markdown
# Business Case: <Project Name>

## Date
<date>

## Executive Summary
<3-5 sentences: what, why, how much, what's the ask>

## Strategic Context
<why this matters, what happens if we don't act>

## Options Analysis

### Option 0: Do Nothing
- **Description**: <status quo>
- **Cost**: <zero additional, but note ongoing costs of current state>
- **Benefits**: None — risks of inaction include: <list>
- **Verdict**: <why this is inadequate>

### Option 1: <Minimal Approach>
- **Description**: <what>
- **Estimated Cost**: <range>
- **Timeline**: <duration>
- **Benefits**: <list>
- **Risks**: <list, reference R-xxx>
- **Feasibility**: <assessment>

### Option 2: <Balanced / Recommended>
- **Description**: <what>
- **Estimated Cost**: <range>
- **Timeline**: <duration>
- **Benefits**: <list>
- **Risks**: <list, reference R-xxx>
- **Feasibility**: <assessment>
- ⭐ **RECOMMENDED**

### Option 3: <Comprehensive>
- **Description**: <what>
- **Estimated Cost**: <range>
- **Timeline**: <duration>
- **Benefits**: <list>
- **Risks**: <list, reference R-xxx>
- **Feasibility**: <assessment>

## Options Comparison

| Criterion | Do Nothing | Minimal | Balanced | Comprehensive |
|-----------|-----------|---------|----------|---------------|
| Cost | - | <range> | <range> | <range> |
| Timeline | - | <time> | <time> | <time> |
| Risk Level | <level> | <level> | <level> | <level> |
| Benefit Score | 0 | <1-10> | <1-10> | <1-10> |
| Feasibility | - | <H/M/L> | <H/M/L> | <H/M/L> |

## Cost-Benefit Analysis (Recommended Option)

### Costs
| Category | Type | Estimate | Notes |
|----------|------|----------|-------|
| <item> | One-time / Recurring | <amount/range> | <notes> |

### Benefits
| Benefit | Type | Value | Linked Goal |
|---------|------|-------|-------------|
| <benefit> | Financial / Strategic / Operational | <estimate> | G-xxx |

### ROI Summary
- **Estimated Payback**: <period>
- **Net Benefit (3yr)**: <range>
- **Sensitivity**: <what-if scenarios>

## Risk-Adjusted View
<how identified risks affect the case, reference R-xxx>

## Recommendation
<clear statement: proceed with Option X because...>

### Key Assumptions
<what must be true for this case to hold>

### Decision Required
<what approval or commitment is needed>

## Benefit-Stakeholder Traceability

| Benefit | Stakeholder | Goal | Outcome |
|---------|-------------|------|---------|
| <benefit> | S-xxx | G-xxx | O-xxx |
```

## After Writing

1. Confirm file saved
2. Summarize: recommended option, estimated cost range, key assumption
3. Suggest next step: `/lelesp.requirements <project-name>` to define detailed scope
4. Update `00-context.md` status table if possible
