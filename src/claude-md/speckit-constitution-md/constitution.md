<!--
Sync Impact Report
- Version change: 10.0.0 → 10.1.0 (MINOR: sections restructured to match the Spec Kit constitution template; no principle removed or redefined)
- Modified principles: none
- Added sections: Development Workflow (split out of Governance, per template SECTION_3)
- Renamed sections: "Quality Gates (enforced in CI)" → "Quality Gates" (template SECTION_2)
- Removed sections: none
- Templates requiring updates:
  - ⚠ .specify/templates/plan-template.md — confirm Constitution Check gate references Principles I–VII
  - ⚠ .specify/templates/tasks-template.md — confirm test tasks precede implementation (Principle VI)
- Follow-up TODOs: replace [PROJECT_NAME] when adopting this constitution in a project
-->

# [PROJECT_NAME] Constitution

## Core Principles

### I. Dependency Rule (NON-NEGOTIABLE)
- Layers, outer → inner: Frameworks & Drivers → Interface Adapters → Use Cases → Entities.
- Source-code dependencies MUST point **inward only**. Inner code MUST NOT import, name, or know any outer type: no framework, ORM, HTTP, DB, UI, or serialization annotations in Entities or Use Cases.
- Data crosses a boundary as plain DTOs **owned by the inner layer**. Entities, DB rows, and request objects MUST NOT cross a boundary.

### II. Boundaries & Plugins
- Every outward need of a use case (persistence, messaging, clock, IDs, external APIs, presenters) MUST be a **port** (interface) declared in the use-case layer and implemented by an adapter.
- Frameworks, DB, web, and UI are details. They MUST be swappable without editing Entities or Use Cases.
- Concrete classes MUST be instantiated and wired **only in Main** (composition root).

### III. Screaming Architecture
- Top-level folders MUST name business capabilities (`billing/`, `enrollment/`), not frameworks or layers.
- One use case = one interactor with one public entry point, named as a verb phrase (`PlaceOrder`).

### IV. SOLID
- **SRP**: a module has one reason to change, meaning one actor.
- **OCP**: add behavior through new implementations. A `switch`/`if` on type is allowed once, inside a factory.
- **LSP**: subtypes honor the base contract. No `NotImplemented`, no `instanceof` checks on callers.
- **ISP**: clients depend only on the methods they call.
- **DIP**: policy depends on abstractions; abstractions never depend on details.

### V. Components
- No dependency cycles between modules (ADP).
- Depend toward stability (SDP); stable modules are abstract (SAP).
- Code that changes together lives together (CCP). Don't force clients to depend on code they don't use (CRP).

### VI. Test-First (NON-NEGOTIABLE)
- Three Laws of TDD: no production code without a failing test; write only enough test to fail; write only enough code to pass. Then refactor (Red-Green-Refactor).
- Tests are F.I.R.S.T. (fast, independent, repeatable, self-validating, timely): one concept per test, Arrange-Act-Assert.
- Entities and Use Cases MUST be tested with **no** framework, DB, network, or filesystem.
- Test code meets the same standards as production code.

### VII. Clean Code
- **Names**: intention-revealing, pronounceable, searchable. Classes are nouns, methods are verbs. No encodings, abbreviations, or Hungarian notation. One word per concept.
- **Functions**: do one thing at one level of abstraction. ≤ 20 lines (aim for ≤ 10). ≤ 3 parameters (prefer 0–2). No boolean flag parameters, no output parameters, no hidden side effects. Command-Query Separation.
- **Errors**: use exceptions, not error codes. Never return or pass `null`; use Special Case / Null Object instead. Wrap third-party APIs. Never swallow an exception.
- **Objects vs data**: objects hide data and expose behavior, data structures expose data and have no behavior, and no hybrids. Follow the Law of Demeter: no `a.b().c().d()` chains.
- **Classes**: small and highly cohesive, with few instance variables.
- **Comments**: explain *why*, never *what*. No commented-out code, journal comments, noise comments, or TODOs without a ticket.
- **Formatting**: newspaper order (step-down rule), with callers placed above callees.
- **Simple Design**, in priority order: passes all tests, reveals intent, has no duplication, uses the fewest elements.
- **Boy Scout Rule**: leave touched code cleaner than you found it.

## Quality Gates

All gates are enforced in CI; a failing gate blocks merge.

- An architecture test (ArchUnit / dependency-cruiser / import-linter or equivalent) MUST enforce Principles I and V.
- Lint limits: function ≤ 20 lines, ≤ 3 params, cyclomatic complexity ≤ 5, zero warnings.
- Every requirement in `spec.md` MUST map to at least one test; all tests pass.

## Development Workflow

- `plan.md` MUST pass the Constitution Check before research (Phase 0) and again after design (Phase 1).
- Any deviation goes in the `plan.md` Complexity Tracking table, listing the violation, why it's needed, and the simpler alternative that was rejected. A deviation without an entry is a defect.
- Every PR review MUST verify compliance with this constitution.

## Governance

- This constitution supersedes all other practices and guidance. Use `CLAUDE.md` for runtime development guidance; it MUST NOT contradict this document.
- Amendments: by PR that updates this file, the Sync Impact Report, and any dependent Spec Kit templates.
- Versioning follows semantic versioning: MAJOR = a principle removed or redefined; MINOR = a principle or section added or materially expanded; PATCH = clarifications and wording fixes.

**Version**: 10.1.0 | **Ratified**: 2025-11-01 | **Last Amended**: 2026-11-30
