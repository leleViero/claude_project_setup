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
