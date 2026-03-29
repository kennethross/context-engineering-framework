# Context Engineering Framework

> Give any AI model the right context, and it delivers great results. This framework is how.

---

## The Problem

Most teams using AI coding agents get inconsistent results — brilliant one day, garbage the next. The instinct is to blame the model, switch to a bigger one, or write more elaborate prompts. None of that addresses the actual problem.

The real variable is context. Princeton's SWE-agent project found that changing the harness — the context and tools around the model — improved performance more than changing the underlying model itself. Block (formerly Square) measured 2-3x better agent performance on well-documented repositories versus poorly documented ones. The model wasn't the bottleneck. The information it was given was.

This is what Andrej Karpathy calls context engineering: "the discipline of designing systems that assemble the right information, in the right format, at the right time into an LLM's context window." This isn't prompt engineering — writing better instructions in a chat box. It's systems design — building the documentation infrastructure that makes any model effective on any codebase.

---

## The Key Insight

Two design boundaries make this framework unusually powerful:

**1. Tech-agnostic design documents.** The majority of the documentation pack contains zero technology references. Technology decisions happen once, at the end, in a single dedicated phase. The same context pack can drive implementation in Python, Go, TypeScript, or Rust — you swap the technology layer, not the design.

**2. Model-agnostic output.** The documentation pack works whether you hand it to Claude, GPT, Gemini, Copilot, or a human engineer. Good context is universal. This means your investment in documentation compounds across model generations instead of being tied to any one tool.

```
TECH-AGNOSTIC LAYER (pure functional — portable to any stack)
═══════════════════════════════════════════════════════════
  Specification Writer    → Functional spec with no technology references
  UX Researcher           → Personas, journeys (no framework names)
  UI Architect            → Component contracts (no React/Vue/Angular)
  Algorithm Specialist    → Math formulation & pseudocode (no Python/Go)
  Test Architect          → Test scenarios (no pytest/Jest/JUnit)
  Flow Designer           → Mermaid diagrams (no framework specifics)
  Domain Modeler          → Domain model (no ORM references)
  Data Modeler            → Abstract data model (no SQL dialect)

  Documents 00-13 and 15-16 contain ZERO technology-specific content.
═══════════════════════════════════════════════════════════
                         BRIDGE
═══════════════════════════════════════════════════════════
  Technology Lead         → Technology Decision Records
                            Maps abstract specs → concrete tech choices
                            e.g. "Python 3.12 + FastAPI + PostgreSQL"

  Documents 06, 14, 17 are tech-specific (produced by Technology Lead)
═══════════════════════════════════════════════════════════
TECH-SPECIFIC LAYER (implementation)
═══════════════════════════════════════════════════════════
  AI agents or engineers  → Actual code in chosen language
═══════════════════════════════════════════════════════════
```

---

## The Pipeline

The framework assembles context through five structured phases, moving from problem discovery to a complete documentation pack ready for any implementation agent.

```
HUMAN NEED ("I need a system that...")
  │
  ▼
Specification Writer ── Phase 0: CAPTURE
  │  Investigates the real problem through structured discovery
  │  Produces: Pure functional specification (no technology references)
  ▼
Context Orchestrator ── Phases 1-5: BUILD CONTEXT PACK
  │
  │  Phase 1: UNDERSTAND (parallel, tech-agnostic)
  │  ├── Requirements Analyzer    → Extract requirements from spec
  │  ├── Product Analyst          → Business context & user perspective
  │  ├── UX Researcher            → User journeys
  │  └── Context Orchestrator     → Classify module type
  │
  │  Phase 2: DESIGN (parallel, tech-agnostic)
  │  ├── Domain Modeler           → Domain model, bounded context
  │  ├── Data Modeler             → Abstract data model
  │  ├── Flow Designer            → Sequences & state machines
  │  ├── Algorithm Specialist     → Math formulation (if algorithm module)
  │  └── UI Architect             → Component specs (if UI module)
  │
  │  Phase 3: DEEPEN (depends on Phase 2)
  │  ├── Test Architect           → Test plan + edge cases
  │  ├── Data Architect           → Transformation maps (if algorithm)
  │  └── Algorithm Specialist     → Worked examples (if algorithm)
  │
  │  Phase 4: TECHNOLOGY (the ONLY tech-specific phase)
  │  └── Technology Lead          → Stack selection, implementation guide,
  │                                  reference implementation, deployment
  │
  │  Phase 5: VALIDATE
  │  └── Context Orchestrator     → Requirements traceability matrix
  │                                  every requirement → COVERED | PARTIAL | GAP | DEFERRED
  │                                  loops back to fill gaps until 100% coverage
  ▼
COMPLETE CONTEXT PACK (up to 19 documents)
  │
  │  Any AI model or engineer reads context → builds the system
  ▼
WORKING SOFTWARE
```

---

## The Document Set

### Standard Pack (00-09) — all modules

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

### Algorithm Extension (10-14) — optimizer/solver modules

| # | Document | Produced By | Purpose |
|---|----------|-------------|---------|
| 10 | `10-algorithm-specification.md` | Algorithm Specialist | Mathematical formulation, pseudocode, complexity analysis |
| 11 | `11-worked-examples.md` | Algorithm Specialist | Step-by-step traces with real domain data |
| 12 | `12-data-transformation-map.md` | Data Architect | Exact data shapes at every pipeline stage |
| 13 | `13-edge-cases.md` | Test Architect + Algorithm Specialist | Every boundary condition with expected behavior |
| 14 | `14-reference-implementation.md` | Technology Lead + Algorithm Specialist | Annotated production code in chosen language |

### UI/UX Extension (15-16) — user-facing modules

| # | Document | Produced By | Purpose |
|---|----------|-------------|---------|
| 15 | `15-ux-research.md` | UX Researcher | Personas, journeys, pain points, accessibility |
| 16 | `16-ui-specification.md` | UI Architect | Component trees, contracts, states, interactions |

### Technology & Deployment (17)

| # | Document | Produced By | Purpose |
|---|----------|-------------|---------|
| 17 | `17-deployment-operations.md` | Technology Lead | Infrastructure, containerization, CI/CD, env vars |

### Validation (18)

| # | Document | Produced By | Purpose |
|---|----------|-------------|---------|
| 18 | `18-fsd-traceability.md` | Context Orchestrator | Requirements traceability matrix, gap analysis |

Not every module needs all 19 documents. The framework adapts based on module type — see [Module Type Detection](docs/framework.md#module-type-detection).

---

## 10 Principles

The framework is built on ten principles, each grounded in real research. Brief versions here; see [10 Principles with Research](docs/principles.md) for the full evidence base.

1. **Context quality beats model capability.** SWE-agent found that harness changes outperformed model upgrades. Block measured 2-3x better performance from better documentation alone.

2. **The harness is the product.** Tobi Lutke's Shopify mandate framed context engineering as a core engineering skill. Models are becoming commoditized — the harness is the durable competitive advantage.

3. **Simple beats complex.** Anthropic's "Building Effective Agents" research endorses composable, auditable patterns over elaborate orchestration frameworks. Complexity compounds failure rates.

4. **The briefing document is the highest ROI intervention.** Block identified the project overview as the single most impactful addition to an AI agent's context. A well-written brief multiplies everything else.

5. **Agent instructions belong in version control.** Files like `CLAUDE.md`, `.cursorrules`, and `AGENTS.md` should be reviewed in pull requests, versioned with the codebase, and treated as first-class engineering artifacts.

6. **Mechanical enforcement beats documentation alone.** Linters and schema validators catch what written guidelines can't enforce. The framework uses structural checks to close the gap between intent and practice.

7. **Context window is RAM.** You can't load everything — page information in and out based on what's relevant to the current task. Curate aggressively.

8. **Feedback loops determine effectiveness.** The tighter the loop between agent action and human correction, the faster the system improves. Design for fast feedback, not long runs.

9. **Everything that helps humans helps agents.** Agents benefit from the same clarity, structure, and explicit reasoning that good documentation provides humans — they just need it stated more explicitly.

10. **Iterate continuously.** Add rules when the agent makes a mistake. Remove rules when they become stale or misleading. Context engineering is an ongoing practice, not a one-time setup.

---

## Built With

This framework was built using [Claude Code](https://claude.ai) + Claude Opus 4.6 as a human-AI collaboration. The research, skill design, pipeline architecture, and documentation were produced iteratively across multiple sessions.

While built with Claude, the framework itself is model-agnostic. The context packs it produces work with any AI model or human engineer — that's the whole point.

---

## Getting Started

**See what a context pack looks like:**
- [Form Editor example](examples/form-editor/) — a visual form builder (CRUD + UI-Heavy module)
- [Undi example](examples/undi-polling-app/) — a real-time polling app with WebSocket complexity (UI-Heavy + Workflow module)

Both are real context packs produced by the framework for real projects.

**Create your own:**
- Use the [context pack template](templates/context-pack-template.md) to structure your documentation
- Use the [skill template](templates/skill-template.md) to create specialist roles for your domain

**Dive deeper:**
- [Full Pipeline Reference](docs/framework.md) — detailed phase-by-phase breakdown
- [10 Principles with Research](docs/principles.md) — the evidence behind the approach
- [Design Decisions](docs/design-decisions.md) — why the framework works this way

---

## Feedback Welcome

This is v1. It's opinionated and probably wrong in places.

I'd especially love feedback on:
- **What's missing?** — Gaps in the document set, pipeline phases, or principles
- **What's over-engineered?** — Things that could be simpler
- **Does this map to your workflow?** — How does this compare to how you work with AI agents today?
- **Real-world testing** — Try it on a project and tell me what broke

Open an issue or start a discussion. PRs welcome.
