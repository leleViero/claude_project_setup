# AGENTS.md

Binding rules: `.specify/memory/constitution.md` (Clean Architecture + Clean Code). This file is the operational checklist.

## Layer map (adapt paths, keep direction)
| Folder | Contains | May import |
|---|---|---|
| `src/<capability>/domain` | Entities, value objects, domain rules | stdlib only |
| `src/<capability>/application` | Use-case interactors, ports (interfaces), request/response DTOs | `domain` |
| `src/<capability>/adapters` | Controllers, presenters, repository/gateway implementations | `application`, `domain` |
| `src/infrastructure` | Framework, DB, HTTP, queue config | anything |
| `src/main` | Composition root; the **only** place concrete adapters are constructed | anything |

## Loop for every change
1. Name the layer of each file before you touch it.
2. Write one failing test, then the minimum code to pass, then refactor. Repeat.
3. Run tests, lint, and the architecture check. Don't stop until all are green.
4. Clean what you touched (Boy Scout). Don't refactor unrelated files in the same change.

## Hard limits
- Function ≤ 20 lines, ≤ 3 params, complexity ≤ 5, one level of abstraction.
- No boolean or output parameters. A function either changes state or returns a value, never both.
- Names reveal intent: classes are nouns, methods are verbs, no abbreviations.

## Never
- Import a framework, ORM, HTTP, or DB type into `domain` or `application`.
- Pass entities or DB rows across a boundary (use DTOs instead).
- `new` a concrete adapter outside `main`.
- Return or accept `null`. Swallow an exception. Return error codes.
- Chain calls on other objects' internals (`a.b().c()`).
- Switch on type outside a factory.
- Leave commented-out code, write "what" comments, or add a TODO without a ticket.
- Add global mutable state or singletons outside `main`.
- Skip, weaken, or delete a test to get green.
- Mock types you don't own. Wrap them behind a port and mock the port.

## Done means
Tests pass, lint and the architecture check pass, every `spec.md` requirement has a test, and any constitution deviation is logged in the `plan.md` Complexity Tracking table.
