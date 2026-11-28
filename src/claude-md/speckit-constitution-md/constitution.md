# Project Constitution

## Core Principles

### I. Dependency Rule (NON-NEGOTIABLE)
- Layers, outer → inner: Frameworks & Drivers → Interface Adapters → Use Cases → Entities.
- Source-code dependencies point **inward only**. Inner code MUST NOT import, name, or know any outer type: no framework, ORM, HTTP, DB, UI, or serialization annotations in Entities or Use Cases.
- Data crosses a boundary as plain DTOs **owned by the inner layer**. Never pass entities, DB rows, or request objects outward or inward.

### II. Boundaries & Plugins
- Every outward need of a use case (persistence, messaging, clock, IDs, external APIs, presenters) is a **port** (interface) declared in the use-case layer and implemented by an adapter.
- Frameworks, DB, web, and UI are details. They can be swapped without editing Entities or Use Cases.
- Concrete classes are instantiated and wired **only in Main** (composition root).

### III. Screaming Architecture
- Top-level folders name business capabilities (`billing/`, `enrollment/`), not frameworks or layers.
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
- Three Laws of TDD: no production code without a failing test; write only enough test to fail; write only enough code to pass. Then refactor.
- Tests are F.I.R.S.T. (fast, independent, repeatable, self-validating, timely): one concept per test, Arrange-Act-Assert.
- Entities and Use Cases are tested with **no** framework, DB, network, or filesystem.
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

## Quality Gates (enforced in CI)
- An architecture test (ArchUnit / dependency-cruiser / import-linter or equivalent) enforces Principles I and V.
- Lint limits: function ≤ 20 lines, ≤ 3 params, cyclomatic complexity ≤ 5, zero warnings.
- Every requirement in `spec.md` maps to at least one test; all tests pass.

## Governance
- This constitution overrides all other guidance. `plan.md` MUST pass the Constitution Check before research and again after design.
- Any deviation goes in the `plan.md` Complexity Tracking table, listing the violation, why it's needed, and the simpler alternative that was rejected. A deviation without an entry is a defect.
- Amendments: by PR with a semantic version bump (MAJOR = a principle removed or redefined).

**Version**: 10.0.0 | **Ratified**: 2025-11-01 | **Last Amended**: 2026-11-21
