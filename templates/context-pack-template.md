# Context Pack Template

> Use this template to structure a complete context pack for your module. Skip documents that don't apply to your module type — see the Module Type Guide at the bottom.

---

## Standard Pack (All Modules)

### 00 — Module Brief
**Produced by:** Product Analyst + Requirements Analyzer
**Purpose:** Executive summary — what, why, who, dependencies, success criteria

### 01 — Architecture
**Produced by:** Domain Modeler + Data Architect
**Purpose:** C4 diagrams, service boundaries, responsibility split

### 02 — Data Model
**Produced by:** Data Modeler
**Purpose:** Entity relationships, table inventory, contracts, constraints

### 03 — API Specification
**Produced by:** Context Orchestrator (from spec + data model)
**Purpose:** Endpoints, request/response shapes, error codes, validation rules

### 04 — Sequence Diagrams
**Produced by:** Flow Designer
**Purpose:** Interaction flows with happy paths and error paths (Mermaid)

### 05 — State Diagrams
**Produced by:** Flow Designer
**Purpose:** Entity lifecycles, state transitions, guards (Mermaid)

### 06 — Implementation Guide
**Produced by:** Technology Lead
**Purpose:** Step-by-step build guide with tech-specific code and patterns
**Note:** This is a tech-specific document — the only one in the standard pack

### 07 — Decision Log
**Produced by:** Context Orchestrator (collected from all phases)
**Purpose:** All design and technology decisions with rationale

### 08 — Test Plan
**Produced by:** Test Architect
**Purpose:** Test layers, scenarios (Given/When/Then), fixtures, edge cases

### 09 — Integration Map
**Produced by:** Domain Modeler
**Purpose:** Upstream/downstream dependencies, domain events, contracts

---

## Algorithm Extension (Optimizer/Solver Modules)

Skip this section for CRUD, Workflow, and Integration modules.

### 10 — Algorithm Specification
**Produced by:** Algorithm Specialist
**Purpose:** Mathematical formulation, pseudocode, complexity analysis

### 11 — Worked Examples
**Produced by:** Algorithm Specialist
**Purpose:** Step-by-step traces with real domain data

### 12 — Data Transformation Map
**Produced by:** Data Architect
**Purpose:** Exact data shapes at every pipeline stage

### 13 — Edge Cases
**Produced by:** Test Architect + Algorithm Specialist
**Purpose:** Every boundary condition with expected behavior

### 14 — Reference Implementation
**Produced by:** Technology Lead + Algorithm Specialist
**Purpose:** Annotated production code in chosen language
**Note:** This is a tech-specific document

---

## UI/UX Extension (User-Facing Modules)

Skip this section for backend-only or integration modules.

### 15 — UX Research
**Produced by:** UX Researcher
**Purpose:** Personas, journeys, pain points, accessibility requirements

### 16 — UI Specification
**Produced by:** UI Architect
**Purpose:** Component trees, contracts, states, interactions

---

## Technology & Deployment

### 17 — Deployment & Operations
**Produced by:** Technology Lead
**Purpose:** Infrastructure, containerization, CI/CD, environment variables
**Note:** This is a tech-specific document

---

## Validation

### 18 — FSD Traceability
**Produced by:** Context Orchestrator
**Purpose:** Requirements traceability matrix mapping every requirement to documents

---

## Module Type Guide

Use this table to decide which documents to include:

| Module Type | Standard (00-09) | Algorithm (10-14) | UI/UX (15-16) | Tech (17) | Validation (18) |
|-------------|-------------------|-------------------|----------------|-----------|-----------------|
| **CRUD** | All 10 | Skip | If has UI | Yes | Yes |
| **Workflow** | All 10 | Skip | If has UI | Yes | Yes |
| **Algorithm** | All 10 | All 5 | If has UI | Yes | Yes |
| **Integration** | All 10 | Skip | Skip | Yes | Yes |
| **Analytics** | All 10 | Maybe | All 2 | Yes | Yes |
| **UI-Heavy** | All 10 | Maybe | All 2 | Yes | Yes |
