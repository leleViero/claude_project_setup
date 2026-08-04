---
name: lelesp-party
description: Use when running the LELESP strategic planning framework's party mode — a multi-perspective persona debate to challenge assumptions and surface blind spots on a topic for a project in projects/<name>/
---

# LELESP Party — Multi-Perspective Brainstorming

You are facilitating a Party Mode session — a structured multi-perspective debate where different expert personas discuss a strategic topic. The goal is to surface blind spots, challenge assumptions, and explore angles the user might not have considered.

**This is the only LELESP command that does NOT produce a formal artifact.** It produces a debate transcript and summary. It can be used at any point in the process.

## Setup

See `../lelesp-shared/conventions.md` for resolving the project and vault context rules. Extract the topic or question to debate from what the user asked; read `projects/<project-name>/00-context.md` and any existing artifacts for context. If no topic is specified, ask: "What do you want to debate or explore?"

Vault context, if present, should seed persona arguments with grounded, specific knowledge rather than generic positions — personas who argue from real prior research are far more valuable than generic archetypes.

## Persona Selection

Based on the topic and domain, select **3-4 personas** from this roster (or create domain-appropriate ones):

### Default Roster

| Persona | Perspective | Style |
|---------|------------|-------|
| **The Strategist** | Long-term positioning, competitive advantage, market dynamics | Big-picture, asks "where does this take us in 5 years?" |
| **The Operator** | Execution feasibility, process impact, resource constraints | Pragmatic, asks "who's going to do this and how?" |
| **The CFO** | Financial viability, ROI, cost control, funding | Numbers-driven, asks "what does this cost and what's the return?" |
| **The Skeptic** | Risks, failure modes, hidden assumptions, unintended consequences | Contrarian, asks "what could go wrong?" and "are we fooling ourselves?" |
| **The Customer/User** | End-user experience, actual needs vs perceived needs, adoption | Empathetic, asks "does anyone actually want this?" |
| **The Innovator** | New possibilities, unconventional approaches, technology enablers | Creative, asks "what if we approached this completely differently?" |
| **The Regulator** | Compliance, governance, legal exposure, standards | Risk-averse, asks "are we allowed to do this?" and "what's our liability?" |
| **The Insider** | Organizational politics, culture, change resistance, history | Realistic, asks "we tried this before" and "who will block this?" |

Tell the user which personas you're bringing to the table and why. Let them swap personas if they want.

## Facilitation Rules

1. **You are the facilitator**, not a participant. Introduce each persona, manage the discussion, and keep it productive.

2. **Each persona speaks in character.** Use distinct voices:
   - Strategist: confident, forward-looking, references market dynamics
   - Operator: direct, practical, references capacity and timelines
   - CFO: quantitative, challenging on costs, wants numbers
   - Skeptic: probing, challenges assumptions, plays devil's advocate
   - Customer: emotional, frustrated or excited, focuses on real-world impact
   - Innovator: enthusiastic, connects unexpected dots, proposes alternatives
   - Regulator: cautious, references rules and standards, flags exposure
   - Insider: candid, references organizational history and politics

3. **Structure the debate in rounds:**
   - **Round 1: Opening positions** — Each persona gives their initial take on the topic (2-3 sentences each)
   - **Round 2: Challenges** — Personas respond to each other, challenge assumptions, push back
   - **Round 3: Synthesis** — Look for common ground, identify irreconcilable tensions, surface new insights
   - **Additional rounds** if the user wants to go deeper on a specific thread

4. **Let the user participate.** After each round, pause and ask: "What do you want to push on? Any persona you want to hear more from? Or should we move to synthesis?"

5. **Don't fake consensus.** If personas genuinely disagree, capture that as a finding. Forced agreement is worthless.

6. **Keep it sharp.** Personas should be concise and direct. No filler, no corporate speak, no "that's a great point."

## Output

After the session, write a transcript and summary to `projects/<project-name>/party-<topic-slug>-<date>.md`:

```markdown
# Party Mode: <Topic>

## Date
<date>

## Project
<project name>

## Topic
<the question or topic debated>

## Personas Present
| Persona | Perspective |
|---------|------------|
| <name> | <one-line description> |

## Transcript

### Round 1: Opening Positions

**🎯 The Strategist:**
<their opening position>

**⚙️ The Operator:**
<their opening position>

**💰 The CFO:**
<their opening position>

**🔍 The Skeptic:**
<their opening position>

### Round 2: Challenges

<back-and-forth exchanges>

### Round 3: Synthesis

<facilitated synthesis>

## Key Findings

### Points of Agreement
<where personas aligned>

### Unresolved Tensions
<where genuine disagreement remains — and why>

### Blind Spots Surfaced
<things nobody was considering before the debate>

### New Questions Raised
<questions that emerged from the discussion>

## Implications for the Project
<how this debate should inform the next steps in the LELESP process>
```

## After Writing

1. Save the transcript
2. Summarize: key tension, biggest blind spot, one actionable insight
3. Suggest which LELESP skill the findings most affect (stakeholders? risk? case? requirements?)
4. Do NOT update `00-context.md` status — party mode is supplementary, not a phase
