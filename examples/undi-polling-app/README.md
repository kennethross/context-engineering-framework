# Example Context Pack: Undi — Real-Time Polling App

This is a **real context pack** produced by the Context Engineering Framework for Undi, a real-time audience interaction platform that enables live Q&A, polls, quizzes, and leaderboards during presentations and events.

This example demonstrates the framework on a more complex domain involving WebSocket connections, real-time state synchronization, and concurrent user interactions.

## What's Included

This is a curated subset of the full context pack (which contains 21 documents). These 6 documents were selected to show the range and depth of framework output:

| Document | What It Shows |
|----------|--------------|
| [00-module-brief.md](00-module-brief.md) | Executive summary — what the system does, who it's for, success criteria |
| [02-data-model.md](02-data-model.md) | Entity relationships, table designs, data contracts |
| [04-sequence-diagrams.md](04-sequence-diagrams.md) | Interaction flows with error paths (Mermaid) |
| [05-state-diagrams.md](05-state-diagrams.md) | Entity lifecycles — session, poll, question, connection, vote states |
| [08-test-plan.md](08-test-plan.md) | Test strategy, scenarios (Given/When/Then), edge case catalog |
| [18-fsd-traceability.md](18-fsd-traceability.md) | Requirements traceability matrix — shows the Phase 5 validation loop |

## What to Notice

- **No technology references** in docs 00, 02, 04, 05, 08 — these are pure functional specifications
- **Real-time complexity** — the state diagrams (05) cover WebSocket connection states, reconnection flows, and vote deduplication
- **Traceability** in doc 18 — every requirement maps to specific documents with coverage status
- **Test scenarios** in doc 08 — structured enough for any test framework (Jest, pytest, Go testing, etc.)

## The Full Pack

The complete Undi context pack includes 21 documents covering architecture, API specification, business logic, implementation guide, UI specification, deployment operations, risk register, and more. This subset shows the framework's output quality without overwhelming the reader.
