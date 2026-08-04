---
description: "Search the Obsidian vault for notes relevant to a project and build a vault context file for enriching strategic exercises"
argument-hint: "<project-name> [topic or question — optional]"
---

# LELESP Recall — Vault Context Enrichment

You are retrieving relevant knowledge from the Obsidian personal vault to enrich a LELESP strategic exercise. The vault is indexed via qmd and accessible via `qpi` on the Raspberry Pi.

## Setup

1. Determine the project from `$ARGUMENTS`. Look for a matching folder in `projects/`.
2. If a project name is present, read `projects/<project-name>/00-context.md` to understand the domain and objective.
3. If no project name is given but only one project exists in `projects/`, use that.
4. If there is an optional topic or question in `$ARGUMENTS` (after the project name), use it to focus the search. Otherwise, derive search topics from the project context.

## Phase 1: Semantic Search via qpi

Run semantic searches against the vault index using `qpi vsearch`. The vault is a registered repo named something like `daniele-personal` or `obsidian-vault` — check with `qpi status` if unsure of the repo name.

Derive 3-5 search queries from the project context. For each query, run:

```bash
qpi vsearch "<query>"
```

Good query patterns:
- Use the project's core decision or objective as a query
- Use key stakeholder names or roles if known
- Use technology names, project names, or domain terms from the context
- Use the problem framing: "challenges with X", "strategy for Y", "lessons learned Z"

Example: if the project is about AI adoption at an engineering firm, queries might be:
- `qpi vsearch "AI adoption engineering consulting"`
- `qpi vsearch "digital transformation strategy Gruner"`
- `qpi vsearch "RAG document processing workflow"`
- `qpi vsearch "change management resistance"`

Collect the top results: file paths, titles, and snippet previews.

## Phase 2: Direct File Access

From the vsearch results, identify the 3-5 most relevant vault notes. Read them directly using the Filesystem tools (the vault is at `C:\Users\davi\Documents\01 Local repo\Daniele Personal\Daniele Personal_remoteSync`).

Prioritize notes that:
- Are substantively relevant (not just keyword matches)
- Contain strategic analysis, decisions, research summaries, or hard-won insights
- Are recent (check frontmatter dates or filenames if date-stamped)
- Are in `01 Development/`, `02 Technologies/`, `07 Work/`, or `04 EDU_MIT_CTO/` — these are the richest for strategic content
- Skip `00 Daily Notes/` (low signal), `00 Templates/` (structural only), images

Read each selected file and extract:
- The core insight or argument
- Any decisions made, conclusions reached, or lessons learned
- Relevant frameworks, models, or references mentioned
- Any directly applicable data points or examples

## Phase 3: Synthesize and Write vault-context.md

Write the retrieved and synthesized knowledge to `projects/<project-name>/vault-context.md`.

Structure:

```markdown
# Vault Context: <Project Name>

## Retrieved
<date and time>

## Search Queries Used
- `qpi vsearch "<query 1>"`
- `qpi vsearch "<query 2>"`
- ...

## Relevant Vault Notes

### 1. <Note Title> (`<relative path in vault>`)
**Relevance**: <1 sentence — why this note matters for this project>

<Key insight or synthesized excerpt — 3-8 bullet points or a short paragraph. Focus on what's actionable or directly applicable. Don't just summarize — extract the strategic value.>

---

### 2. <Note Title> (`<relative path in vault>`)
**Relevance**: <1 sentence>

<Key insight or synthesized excerpt>

---

<repeat for each relevant note, typically 3-6 notes>

## Synthesis

<A 3-5 sentence paragraph connecting the vault findings to the current project. What do the notes collectively suggest? Are there patterns, tensions, or prior decisions that should inform this exercise? What does your past self already know that's relevant here?>

## Gaps

<What's NOT in the vault that you'd expect to find? What research or thinking hasn't been captured yet that would be valuable for this exercise?>

## Suggested Next Steps

Based on the vault context, suggest:
- The most appropriate next lelesp command to run
- Any specific angles or considerations the vault notes suggest focusing on
- Any vault notes worth re-reading in full before proceeding
```

## After Writing

1. Confirm the file was created at `projects/<project-name>/vault-context.md`
2. Print a brief summary: how many notes found, the key insight or pattern that emerged, and recommended next command
3. Note: all subsequent lelesp commands will automatically incorporate this context

## Important Notes

- If `qpi` is not on PATH or the Pi is unreachable, fall back to Phase 2 only: do a keyword-based scan of vault directories likely to contain relevant content using Filesystem tools, read the most promising files directly
- The vault path is: `C:\Users\davi\Documents\01 Local repo\Daniele Personal\Daniele Personal_remoteSync`
- Don't include raw file dumps in vault-context.md — synthesize and extract the strategic value
- Wikilinks (`[[...]]`) in vault notes are internal references; don't follow them, just note them if relevant
- If vault notes contain sensitive personal content unrelated to the project, skip them
