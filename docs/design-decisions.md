# Design Decisions

> The key architectural choices behind the framework and why they were made.

## Tech-Agnostic First, Tech-Specific Last

**Decision:** All design documents (00-13, 15-16) contain no technology references; Technology Lead is the only bridge to concrete technology.

**Rationale:** This makes context packs reusable across stacks. A team can generate one pack and implement it in Python or TypeScript without redoing design work. The design layer stays stable even as the technology layer evolves.

**Alternative considered:** Embedding technology choices throughout all documents — rejected because it creates vendor lock-in in documentation and requires full regeneration when the stack changes.

---

## Model-Agnostic Context

**Decision:** Context packs are structured documentation that works with any AI model or human engineer.

**Rationale:** Models are commoditized and change frequently. Documentation that depends on a specific model's quirks becomes debt over time. Good context is universal — it works because it is clear and complete, not because it exploits a particular model's strengths.

**Alternative considered:** Optimizing for a single model's capabilities — rejected because it creates fragile, non-portable documentation that degrades as models are updated or replaced.

---

## Specialist Roles Over Monolithic Roles

**Decision:** Each role has a single responsibility — Algorithm Specialist does math, not code; Test Architect designs test plans, not test files.

**Rationale:** This mirrors the single responsibility principle. Specialist roles produce higher quality output because they focus on one domain. They also enable parallel execution — roles that do not depend on each other can run simultaneously, reducing total time to a complete context pack.

**Alternative considered:** One "do everything" role — rejected because quality degrades when a single role attempts domain modeling, algorithm design, and test planning in one pass.

---

## Functional Specification as Genesis Document

**Decision:** The functional specification (FSD) is the source of truth, and everything traces back to it.

**Rationale:** Without a single source of truth, requirements drift across documents and become inconsistent. The FSD provides a stable reference point that Phase 5 validates against, ensuring all downstream documents remain aligned to the original intent.

**Alternative considered:** Organic, bottom-up documentation — rejected because it provides no traceability and no reliable way to validate completeness.

---

## Module Type Detection Drives Scope

**Decision:** The framework adapts document count based on module type: CRUD gets 10 documents, Algorithm gets 15, UI-Heavy gets 17 or more.

**Rationale:** A simple CRUD module does not need algorithm specifications. An optimizer does not need UI component specs. Adaptive scope prevents over-engineering simple modules and under-documenting complex ones, keeping documentation effort proportional to actual complexity.

**Alternative considered:** A fixed document count for all modules — rejected because it wastes effort on simple modules while leaving gaps on complex ones.

---

## Validation Loop Is Not Optional

**Decision:** Phase 5 traces every requirement to context documents, and the pack is not delivered until 100% of requirements are either COVERED or explicitly DEFERRED.

**Rationale:** Without validation, gaps hide in the context pack and surface only during implementation — when they are expensive to fix. The traceability matrix makes gaps visible before a single line of code is written, shifting the cost of discovery to the cheapest possible moment.

**Alternative considered:** Trusting that specialist roles covered everything — rejected because gaps always exist, especially at the boundaries between roles where handoff assumptions go unchecked.
