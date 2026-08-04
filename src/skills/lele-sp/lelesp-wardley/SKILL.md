---
name: lelesp-wardley
description: Use when running the LELESP strategic planning framework's Wardley Mapping phase — visualizing strategic positioning, evolution stages, and build/buy/partner decisions for a project in projects/<name>/
---

# LELESP Wardley — Strategic Positioning and Evolution Mapping

You are creating Wardley Maps to support strategic decision-making. Wardley Mapping visualizes the value chain and evolutionary stage of components to reveal strategic options that aren't obvious from lists or spreadsheets.

## Setup

See `../lelesp-shared/conventions.md` for resolving the project, reading `00-context.md`, and vault context rules. Note any specific focus area or question the user asked about.

Read prior artifacts if they exist:
- `01-stakeholders.md` → user needs come from stakeholder goals
- `04-requirements.md` → capabilities and deliverables become components
- `03-case.md` → options inform build/buy/partner decisions

Vault context, if present, may contain prior research on technology maturity, competitor positioning, or existing tools in use — valuable input for placing components on the evolution axis accurately.

## Process

### Step 1: Identify the User Need (Anchor)

Every Wardley Map starts with a **user need** at the top. This is NOT a system requirement — it's what the end user/stakeholder actually needs.

Ask: "What is the fundamental need this initiative serves?"

Examples:
- "Gruner project teams need consistent folder structures across business units"
- "Investors need confidence in the Hypervolume protocol's viability"
- "Citizens need timely access to building permits"

### Step 2: Map the Value Chain

Working downward from the user need, identify **components** required to serve that need. Each component is something that must exist (capability, process, tool, skill, resource, service).

For each component:
- **Name**: Clear, concise label
- **Type**: Activity / Practice / Data / Knowledge / Resource / Service
- **Visibility**: How visible is this to the user? (High = user-facing, Low = deep infrastructure)

Build the chain: User Need → depends on → Component A → depends on → Component B → etc.

### Step 3: Assess Evolution

Place each component on the evolution axis:

| Stage | Characteristics | Examples |
|-------|----------------|---------|
| **Genesis** (I) | Novel, poorly understood, requires experimentation, high uncertainty | Research projects, novel processes, unproven approaches |
| **Custom** (II) | Understood by few, built for specific purpose, emerging practices | Custom-built tools, bespoke processes, specialized skills |
| **Product** (III) | Well-understood, multiple implementations exist, best practices forming | Commercial products, standardized processes, professional services |
| **Commodity** (IV) | Ubiquitous, standardized, utility-like, cost of switching is low | Cloud infrastructure, basic admin, standard compliance |

For each component, justify the placement. Challenge the user if they overestimate or underestimate evolution (common bias: placing things further right than they actually are).

### Step 4: Identify Strategic Plays

Based on the map, identify:

**Build vs Buy vs Partner**:
- Genesis/Custom components → Build or develop internally (competitive advantage)
- Product components → Buy or adopt existing solutions
- Commodity components → Use utility/commodity providers, don't invest in differentiation

**Evolution opportunities**:
- Components that are Custom but could be Product → opportunity to standardize
- Components treated as Genesis that are actually Product elsewhere → wasted effort

**Inertia**:
- Where is the organization clinging to custom approaches for things that are commoditized?
- What political or cultural barriers prevent evolution?

**Weak signals**:
- Components about to shift evolutionary stage
- New entrants or technologies that could disrupt positioning

### Step 5: Current vs Future State (Optional)

If useful, create TWO maps:
1. **Current state**: Where things are today
2. **Future state**: Where you want them to be, with movement arrows

## Output

Write to `projects/<project-name>/05-wardley.md`:

```markdown
# Wardley Map Analysis: <Project Name>

## Date
<date>

## User Need
<the anchor — what the end user/stakeholder fundamentally needs>

## Value Chain

| Component | Type | Depends On | Evolution | Visibility |
|-----------|------|-----------|-----------|------------|
| <name> | <type> | <parent component> | Genesis/Custom/Product/Commodity | High/Med/Low |

## Wardley Map (Mermaid)

<Use a Mermaid diagram to represent the map. Since Mermaid doesn't natively support Wardley Maps, use a structured representation:>

```mermaid
graph TB
    subgraph "Visible to User"
        UN["🎯 User Need: <need>"]
        A["Component A<br/>Evolution: Product"]
    end
    subgraph "Supporting"
        B["Component B<br/>Evolution: Custom"]
        C["Component C<br/>Evolution: Commodity"]
    end
    subgraph "Foundation"
        D["Component D<br/>Evolution: Commodity"]
    end
    UN --> A
    A --> B
    A --> C
    B --> D
    C --> D
```

## Evolution Assessment

### Genesis (I) — Experiment and Learn
<components in genesis, why they're here, what to do about it>

### Custom (II) — Invest and Differentiate
<components in custom, competitive advantage potential>

### Product (III) — Adopt and Optimize
<components in product, buy/partner opportunities>

### Commodity (IV) — Utility and Automate
<components in commodity, don't over-invest>

## Strategic Insights

### Build vs Buy vs Partner Recommendations

| Component | Current Evolution | Recommendation | Rationale |
|-----------|-----------------|----------------|-----------|
| <name> | <stage> | Build/Buy/Partner | <why> |

### Inertia and Barriers
<where the organization is resisting natural evolution>

### Evolution Opportunities
<components that should move along the axis, and what that would take>

### Weak Signals
<emerging changes that could shift the map>

## Linked Requirements
| Component | Related Requirements | Related Risks |
|-----------|---------------------|---------------|
| <name> | SR-xxx, CR-xxx | R-xxx |

## Open Wardley Map Format (Optional)

<If the user wants to visualize in create.wardleymaps.ai or onlinewardleymapping.com, provide the OWM text format:>

title <Project Name>
anchor User Need [0.95, 0.65]
component Component A [0.80, 0.55]
component Component B [0.60, 0.30]
...
User Need->Component A
Component A->Component B
```

## After Writing

1. Confirm file saved
2. Summarize: number of components, key strategic insight, biggest evolution opportunity
3. Suggest next step: `/lelesp-roadmap <project-name>` to plan execution phases
4. Mention: paste the OWM format into create.wardleymaps.ai for visual rendering
5. Update `00-context.md` status table if possible
