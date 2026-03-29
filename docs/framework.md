# Framework Reference — Full Pipeline

> Detailed breakdown of the 5-phase context engineering pipeline, document set, and validation process.

---

## 1. Skill Roles

The framework distributes responsibility across specialist roles. Most roles are tech-agnostic by design — they reason about the problem domain, not the implementation stack. Only the Technology Lead crosses this boundary intentionally.

| Role | Responsibility | Tech-Agnostic? |
|------|----------------|----------------|
| Specification Writer | Captures human needs, produces functional specification | Yes |
| Context Orchestrator | Orchestrates all roles, produces context pack | Yes (orchestrator) |
| Requirements Analyzer | Extracts structured requirements from specifications | Yes |
| Product Analyst | Business context, user perspective, stakeholder needs | Yes |
| UX Researcher | User journeys, personas, pain points, accessibility | Yes |
| Domain Modeler | Domain model, bounded context, integration map | Yes |
| Data Modeler | Abstract data model, entity relationships | Yes |
| Flow Designer | Sequence diagrams, state machines (Mermaid) | Yes |
| Algorithm Specialist | Math formulation, pseudocode, worked examples | Yes |
| UI Architect | Component specs, contracts, states, interactions | Yes |
| Test Architect | Test plans, edge case catalogs, fixtures | Yes |
| Data Architect | Data transformation and pipeline design | Yes |
| Technology Lead | Technology selection, implementation guide, deployment | **No** — intentionally tech-specific |
| Security Reviewer | Security review (optional) | Yes |

---

## 2. Phase-by-Phase Breakdown

The pipeline runs across five numbered phases (0–5). Phases 1 and 2 exploit parallelism aggressively. Phase 4 is the sole tech-specific phase. Phase 5 is a gate — no pack is delivered until it passes.

---

### Phase 0 — CAPTURE

**Purpose:** Investigate the real problem through structured discovery before any design begins.

**Roles:** Specification Writer (single role, sequential)

**Produces:**
- Functional specification (the source of truth for all downstream phases)

**Execution:** Sequential. The Specification Writer leads structured discovery sessions — asking clarifying questions, surfacing constraints, and resolving ambiguities — until the functional specification is complete and signed off. No downstream phase begins until Phase 0 is done.

---

### Phase 1 — UNDERSTAND

**Purpose:** Extract structured meaning from the specification and classify the module type.

**Execution:** Parallel (all roles run concurrently against the same specification).

| Role | Output |
|------|--------|
| Requirements Analyzer | Structured FR-* functional requirements extracted from spec |
| Product Analyst | Business context, user perspective, stakeholder needs |
| UX Researcher | User journeys, personas, pain points (if UI module) |
| Context Orchestrator | Module type classification (see Section 4) |

The Context Orchestrator's classification at the end of Phase 1 determines which optional document groups are activated for Phases 2 and 3.

---

### Phase 2 — DESIGN

**Purpose:** Produce all tech-agnostic design artifacts.

**Execution:** Parallel (roles run concurrently using Phase 1 outputs as inputs).

| Role | Documents Produced | Condition |
|------|--------------------|-----------|
| Domain Modeler | `01-architecture.md`, `09-integration-map.md` | Always |
| Data Modeler | `02-data-model.md` | Always |
| Flow Designer | `04-sequence-diagrams.md`, `05-state-diagrams.md` | Always |
| Algorithm Specialist | `10-algorithm-specification.md` | Algorithm modules only |
| UI Architect | `16-ui-specification.md` | UI modules only |

All Phase 2 documents are tech-agnostic. No stack decisions are made here.

---

### Phase 3 — DEEPEN

**Purpose:** Stress-test the design with edge cases, worked examples, and transformation maps.

**Execution:** Parallel, but depends on Phase 2 outputs being complete.

| Role | Documents Produced | Condition |
|------|--------------------|-----------|
| Test Architect | `08-test-plan.md`, `13-edge-cases.md` | Always (edge cases for algorithm modules) |
| Data Architect | `12-data-transformation-map.md` | Algorithm modules only |
| Algorithm Specialist | `11-worked-examples.md` | Algorithm modules only |

---

### Phase 4 — TECHNOLOGY

**Purpose:** Bridge from abstract design to concrete implementation. This is the only tech-specific phase in the pipeline.

**Execution:** Sequential (depends on all tech-agnostic design being complete).

**Role:** Technology Lead

| Document | Purpose |
|----------|---------|
| `06-implementation-guide.md` | Step-by-step build guide with tech-specific code and patterns |
| `14-reference-implementation.md` | Annotated production code in the chosen language (algorithm modules) |
| `17-deployment-operations.md` | Infrastructure, containerization, CI/CD, environment variables |

The Technology Lead reads every tech-agnostic document produced in Phases 1–3 and translates the abstract design into concrete technology choices, with rationale recorded in `07-decision-log.md`.

This is the bridge from abstract to concrete. Everything before this phase is reusable regardless of the stack chosen.

---

### Phase 5 — VALIDATE

**Purpose:** Guarantee that every requirement in the source specification is traceable to at least one context document.

**Execution:** Sequential gate. The pack is not delivered until this phase passes.

**Role:** Context Orchestrator

**Produces:** `18-fsd-traceability.md`

**Process:**
1. Extract all requirements from the functional specification
2. Trace each requirement to context documents (data model, API, flow, test plan, etc.)
3. Classify coverage for every requirement
4. Resolve gaps by looping back to the appropriate specialist role
5. Repeat until pass criteria are met

The traceability matrix uses five classification states: `COVERED`, `PARTIAL`, `GAP`, `DEFERRED`, `CONFLICT`.

See Section 5 for full validation process and pass criteria.

---

## 3. Document Set

### Standard Pack (00–09)

Produced for every module, regardless of type.

| # | Document | Produced By | Purpose |
|---|----------|-------------|---------|
| 00 | `00-module-brief.md` | Product Analyst + Requirements Analyzer | Executive summary: what, why, where, dependencies |
| 01 | `01-architecture.md` | Domain Modeler + Data Architect | C4 diagrams, service boundaries, responsibility split |
| 02 | `02-data-model.md` | Data Modeler | Entity relationships, table inventory, contracts |
| 03 | `03-api-specification.md` | Context Orchestrator | Endpoints, request/response shapes, error codes |
| 04 | `04-sequence-diagrams.md` | Flow Designer | Interaction flows with error paths (Mermaid) |
| 05 | `05-state-diagrams.md` | Flow Designer | Entity lifecycles, state transitions (Mermaid) |
| 06 | `06-implementation-guide.md` | Technology Lead | Step-by-step build guide with tech-specific code |
| 07 | `07-decision-log.md` | Context Orchestrator | All design + technology decisions with rationale |
| 08 | `08-test-plan.md` | Test Architect | Test layers, scenarios (Given/When/Then), fixtures |
| 09 | `09-integration-map.md` | Domain Modeler | Upstream/downstream dependencies, domain events |

### Algorithm Extension (10–14)

Activated when module type is classified as Algorithm.

| # | Document | Produced By | Purpose |
|---|----------|-------------|---------|
| 10 | `10-algorithm-specification.md` | Algorithm Specialist | Mathematical formulation, pseudocode, complexity analysis |
| 11 | `11-worked-examples.md` | Algorithm Specialist | Step-by-step traces with real domain data |
| 12 | `12-data-transformation-map.md` | Data Architect | Exact data shapes at every pipeline stage |
| 13 | `13-edge-cases.md` | Test Architect + Algorithm Specialist | Every boundary condition with expected behavior |
| 14 | `14-reference-implementation.md` | Technology Lead + Algorithm Specialist | Annotated production code in chosen language |

### UI/UX Extension (15–16)

Activated when module type has a significant UI component.

| # | Document | Produced By | Purpose |
|---|----------|-------------|---------|
| 15 | `15-ux-research.md` | UX Researcher | Personas, journeys, pain points, accessibility |
| 16 | `16-ui-specification.md` | UI Architect | Component trees, contracts, states, interactions |

### Technology & Deployment (17)

Always produced, but uniquely tech-specific.

| # | Document | Produced By | Purpose |
|---|----------|-------------|---------|
| 17 | `17-deployment-operations.md` | Technology Lead | Infrastructure, containerization, CI/CD, env vars |

### Validation (18)

The final gate document.

| # | Document | Produced By | Purpose |
|---|----------|-------------|---------|
| 18 | `18-fsd-traceability.md` | Context Orchestrator | Requirements traceability matrix, gap analysis |

---

## 4. Module Type Detection

The Context Orchestrator classifies the module type at the end of Phase 1. Classification determines which optional document groups are activated and which specialist roles are engaged in Phases 2 and 3.

| Module Type | Signals | Standard (00–09) | Algo (10–14) | UI/UX (15–16) | Tech (17) | Validate (18) |
|-------------|---------|:----------------:|:------------:|:-------------:|:---------:|:-------------:|
| **CRUD** | Entities, CRUD operations, simple business rules | All 10 | Skip | If has UI | Yes | Yes |
| **Workflow** | State machines, async processes, multi-step approvals | All 10 | Skip | If has UI | Yes | Yes |
| **Algorithm** | Optimization, solvers, math constraints, scoring | All 10 | All 5 | If has UI | Yes | Yes |
| **Integration** | External systems, adapters, sync, webhooks | All 10 | Skip | Skip | Yes | Yes |
| **Analytics** | Reports, dashboards, aggregations, time-series | All 10 | Maybe | All 2 | Yes | Yes |
| **UI-Heavy** | Rich interactions, real-time visualization, complex UX | All 10 | Maybe | All 2 | Yes | Yes |

**"Maybe"** means the Context Orchestrator evaluates whether the module's analytical or computational complexity warrants the Algorithm Extension. If it does, all five documents (10–14) are produced.

A module may have more than one type (e.g., a UI-Heavy Analytics module activates both extensions). When in doubt, activate the extension — it is cheaper to produce an extra document than to discover a gap in Phase 5.

---

## 5. Phase 5: Validation Process

Validation is not a review step — it is a formal traceability gate. The pack cannot be delivered until every requirement in the source specification has been explicitly accounted for.

### Process

1. **Extract** all requirements from the functional specification. Each requirement gets a unique identifier (e.g., `FR-001`, `FR-002`, ...).
2. **Trace** each requirement to one or more context documents. A requirement is traced if at least one document contains a direct, verifiable response to that requirement.
3. **Classify** the coverage status for each requirement using the five states below.
4. **Resolve** all GAPs and CONFLICTs by looping back to the appropriate specialist role, producing or updating the relevant document, then re-running the trace for affected requirements.
5. **Produce** `18-fsd-traceability.md` with the complete matrix and a summary of deferred items.

### Coverage Classification

| Status | Meaning |
|--------|---------|
| `COVERED` | Requirement is fully addressed by one or more context documents |
| `PARTIAL` | Requirement is addressed but incompletely — at least one aspect is missing |
| `GAP` | Requirement is not addressed by any context document |
| `DEFERRED` | Requirement is out of scope for this iteration; decision is logged in `07-decision-log.md` |
| `CONFLICT` | Two or more documents contradict each other in their response to this requirement |

### Pass Criteria

The context pack passes validation when all four conditions are met:

1. 100% of requirements are `COVERED` or explicitly `DEFERRED`
2. 0 `GAP` entries remain (all resolved or converted to `DEFERRED` with a decision log entry)
3. 0 `CONFLICT` entries remain (all resolved with documented rationale in `07-decision-log.md`)
4. Every `DEFERRED` requirement has a corresponding entry in `07-decision-log.md` explaining why it was deferred and under what conditions it would be addressed

If any condition is not met, the loop continues. The Context Orchestrator identifies which specialist role is responsible for each gap and requests the targeted update.

---

## 6. The Tech-Agnostic Boundary

The most important structural property of the framework is the hard boundary between tech-agnostic and tech-specific work.

```
┌─────────────────────────────────────────────────────────────┐
│                   TECH-AGNOSTIC ZONE                        │
│                                                             │
│  Phases 0–3  ·  Documents 00–05, 07–13, 15–16, 18         │
│                                                             │
│  Domain model · Data model · Flows · State machines        │
│  Algorithm spec · Worked examples · Edge cases             │
│  UX research · UI spec · Test plan · Traceability          │
│                                                             │
└─────────────────────────────┬───────────────────────────────┘
                              │
                   ═══════════╪═══════════
                     TECH BOUNDARY
                   ═══════════╪═══════════
                              │
┌─────────────────────────────▼───────────────────────────────┐
│                  TECH-SPECIFIC ZONE                         │
│                                                             │
│  Phase 4  ·  Documents 06, 14, 17                          │
│                                                             │
│  Implementation guide · Reference implementation           │
│  Deployment & operations                                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Why This Matters

The tech-agnostic zone captures the complete understanding of the problem — what the system must do, how it behaves, what data it manages, how components interact, and what edge cases must be handled. None of that understanding depends on whether you build in Python, Go, TypeScript, or Rust.

Only three documents sit in the tech-specific zone:

- `06-implementation-guide.md` — the how-to-build guide for a specific stack
- `14-reference-implementation.md` — annotated production code in a specific language
- `17-deployment-operations.md` — infrastructure and operations for a specific platform

This boundary creates three concrete benefits:

**1. Multi-stack evaluation.** Teams can produce the tech-agnostic pack once, then hand it to separate Technology Leads to produce competing implementation guides for different stacks. The evaluation is apples-to-apples because the design is identical.

**2. Pack reusability.** If a project later migrates its stack — say, from Node.js to Go — the tech-agnostic documents (17 out of 20) remain valid and unchanged. Only docs 06, 14, and 17 need to be reproduced.

**3. AI-model portability.** The context pack is structured to be consumed by any reasoning system — Claude, GPT, Gemini, or a human engineer reading a specification. The pack makes no assumptions about the reader's tooling. A team that switches AI tools midway through a project does not lose any of the context work already done.

The boundary is enforced by convention: specialist roles working in Phases 0–3 are explicitly prohibited from making technology-specific recommendations. If a technology preference surfaces during discovery or design, it is noted in `07-decision-log.md` as a candidate decision, then evaluated formally by the Technology Lead in Phase 4.
