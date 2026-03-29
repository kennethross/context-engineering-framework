# Undi — Test Plan (Doc 08)

**Module:** Undi — Audience Interaction Platform
**Author:** Test Architect
**Date:** 2026-03-28
**Version:** 1.2
**Source Documents:** Undi FSD v1.0, 01b-business-logic.md, 02-data-model.md, 03-api-specification.md, 19-risk-register.md


---

## Table of Contents

1. [Test Strategy](#1-test-strategy)
2. [Test Layers](#2-test-layers)
3. [Test Fixtures](#3-test-fixtures)
4. [FR-to-Test Mapping Table](#4-fr-to-test-mapping-table)
5. [Test Scenarios Per Feature Group](#5-test-scenarios-per-feature-group)
   - [Session Management (FR-001 to FR-006)](#51-session-management)
   - [Live Q&A (FR-007 to FR-009)](#52-live-qa)
   - [Polls (FR-010 to FR-016)](#53-polls)
   - [Quiz Scoring (FR-017, FR-018)](#54-quiz-scoring)
   - [Audience Display & Admin (FR-019 to FR-022)](#55-audience-display--admin)
   - [Real-Time (FR-023, FR-024)](#56-real-time)
6. [Edge Cases Catalog](#6-edge-cases-catalog)
7. [FMEA — Failure Mode and Effects Analysis](#7-fmea)
8. [Performance Test Scenarios](#8-performance-test-scenarios)
9. [Example Test Code](#9-example-test-code)
10. [Smoke Test Script](#10-smoke-test-script)
11. [Frontend Test Requirements](#11-frontend-test-requirements)
12. [Execution Order](#12-execution-order)
13. [Coverage Matrix](#13-coverage-matrix)

---

## 1. Test Strategy

### 1.1 Objectives

This test plan verifies that every functional requirement in the Undi FSD v1.0 is satisfied, that all business rules in doc 01b are correctly implemented, and that the system withstands the load and failure conditions described in the risk register (doc 19).

The plan is organized by risk priority. CRITICAL and HIGH risks from doc 19 drive the selection of performance scenarios, edge cases, and FMEA coverage.

### 1.2 Technology Stack

| Layer | Framework | Runner | Notes |
|-------|-----------|--------|-------|
| Unit | Vitest | `vitest run` | Pure function tests, no I/O |
| Integration | Vitest + supertest (or Hono test client) | `vitest run` | Real Postgres + Redis; no Kafka mocking |
| WebSocket | Vitest + `ws` client | `vitest run --pool=forks` | Requires running server process |
| End-to-End | Playwright | `playwright test` | Full browser flows |
| Performance | k6 | `k6 run` | WebSocket + HTTP load scenarios |

### 1.3 Infrastructure Requirements

| Environment | Postgres | Redis | Kafka | Server |
|-------------|----------|-------|-------|--------|
| Unit | None | None | None | None |
| Integration | Local Docker instance, schema migrated | Local Docker instance | None (mocked or disabled) | In-process Hono |
| WebSocket | Local Docker (Postgres + Redis) | Local Docker | Mocked consumer | Running Hono server (port 3001) |
| E2E | Full Docker Compose stack | Full Docker Compose stack | Full Docker Compose stack | Running on localhost |
| Performance | Staging environment | Staging environment | Staging environment | Staging cluster |

### 1.4 Risk-Driven Priorities

Tests directly covering CRITICAL risks from doc 19 are marked **P0**. Tests for HIGH risks are **P1**. All others are **P2**.

| Risk ID | Priority Driver |
|---------|----------------|
| TECH-02, SCALE-01 | P0 — WebSocket scaling |
| TECH-03, DATA-01 | P0 — Redis deduplication correctness |
| SEC-01, SEC-02, SEC-04 | P0 — Authorization and vote manipulation |
| TECH-04, TECH-05 | P1 — Latency and reconnection |
| TECH-06 | P1 — Quiz timer accuracy |

---

## 2. Test Layers

| Layer | What It Proves | Infrastructure Needed | Typical Speed | Target Coverage |
|-------|---------------|----------------------|---------------|-----------------|
| **Unit** | Business logic, scoring formula, validation rules, state machine transitions | None | < 5ms per test | 100% of functions in `services/`, `lib/`, `validators/` |
| **Integration** | API routes produce correct HTTP responses, database writes are correct, Redis keys are set/read correctly | Postgres + Redis | 50–500ms per test | All API endpoints × happy + error paths |
| **WebSocket** | Connection lifecycle, event delivery, reconnection, missed event replay | Postgres + Redis + running server | 100ms–2s per test | All 14 event types from doc 01b §9.1 |
| **E2E** | Full user flows work from browser through to data persistence | Full stack | 5–30s per flow | All primary user journeys + 3 critical edge flows |
| **Performance** | System meets SLAs under defined load conditions | Staging cluster | 5–30 min per run | NFRs: 5,000 WS/session, 1,000 votes/s, < 1s latency |

---

## 3. Test Fixtures

### Fixture FX-01: Minimal Draft Session
**Records:** 1 session
**Key Characteristic:** Status = `draft`, no polls, no participants, default settings
**Expected Result:** Returned by `GET /api/sessions/:id`, status `draft`, `participantCount` = 0, `pollCount` = 0

### Fixture FX-02: Active Session with All Poll Types
**Records:** 1 session (active), 4 polls (1 per type, all in `draft`), 0 participants
**Key Characteristic:** Used to test poll creation and launch flows without interference
**Expected Result:** Each poll has a distinct `type` value and correct default config values per type

### Fixture FX-03: Active Session with Active Multiple Choice Poll + 10 Participants
**Records:** 1 session (active), 1 poll (multiple-choice, active, 3 options), 10 participants (each with a unique `sessionToken`)
**Key Characteristic:** Participant IDs `p-01` through `p-10`; none have voted
**Expected Result:** Poll `voteCount` per option = 0; duplicate check keys absent in Redis

### Fixture FX-04: Active Quiz Session — Timer Nearing Expiry
**Records:** 1 session (active), 1 poll (quiz, active, `timeLimitMs` = 10,000, `activatedAt` = `now - 9500ms`)
**Key Characteristic:** 500ms remain on the timer; used to test VOTE-QZ-05
**Expected Result:** Votes received after `activatedAt + 10,000ms` are rejected with `409`

### Fixture FX-05: Ended Session with Full Data
**Records:** 1 session (ended), 3 polls (2 multiple-choice closed, 1 quiz closed), 50 participants, 150 votes, 20 questions (15 approved, 5 pending), quiz_scores for 50 participants
**Key Characteristic:** Used for analytics, export, and leaderboard tests
**Expected Result:** `GET /api/sessions/:id/analytics` computes participation rate correctly; export produces correct CSV row counts

### Fixture FX-06: Moderated Q&A Session
**Records:** 1 session (active, `qaModerationMode: "moderated"`), 10 participants, 5 questions (3 pending, 2 approved)
**Key Characteristic:** Tests presenter moderation actions and participant visibility rules
**Expected Result:** Participant view contains only 2 questions; presenter view contains all 5

### Fixture FX-07: Word Cloud Poll with Max Submissions
**Records:** 1 session (active), 1 poll (word-cloud, active, `maxSubmissions = 3`), participant `p-01` with 3 existing word submissions in Redis
**Key Characteristic:** Redis counter `undi:poll:{pollId}:wc_count:p-01` = 3
**Expected Result:** Next submission from `p-01` is rejected with `409`

### Fixture FX-08: Quiz Leaderboard — Tie Scenario
**Records:** 1 session (ended), 2 quiz polls, 3 participants: Alice (total 850 pts, last vote at T+5s), Bob (total 850 pts, last vote at T+8s), Carol (total 720 pts)
**Key Characteristic:** Alice and Bob tie; Alice submitted her last vote 3 seconds earlier
**Expected Result:** Leaderboard order: Alice (rank 1), Bob (rank 2), Carol (rank 3) — per SCORE-CUM-02

---

## 4. FR-to-Test Mapping Table

| FR Code | Test File | Min Tests | Key Scenarios |
|---------|-----------|-----------|---------------|
| FR-UNDI-001 | `sessions.test.ts` | 5 | create valid, reject empty title, reject title > 100 chars, join link unique across two sessions, default settings applied |
| FR-UNDI-002 | `sessions.test.ts` | 4 | update settings draft session, update settings active session + WS broadcast, non-presenter rejected, invalid moderation mode rejected |
| FR-UNDI-003 | `sessions.test.ts` | 5 | start draft session, resume paused session, reject already-active, reject ended, SES-AUTH-01 enforcement |
| FR-UNDI-004 | `sessions.test.ts` | 4 | pause active session, reject pause on draft, reject pause on ended, WS broadcast `session.paused` event |
| FR-UNDI-005 | `sessions.test.ts` | 5 | end active session, end paused session, reject end on draft, reject end on ended, active poll auto-closed on end |
| FR-UNDI-006 | `sessions.test.ts` + `participants.test.ts` | 6 | join active session, reject join on draft, reject join on ended, reject join on paused, display name required when Q&A enabled, session state delivered on join |
| FR-UNDI-007 | `questions.test.ts` | 5 | submit to open session (immediate), submit to moderated session (to queue), reject when Q&A disabled, reject text > 500 chars, reject missing display name |
| FR-UNDI-008 | `questions.test.ts` | 5 | upvote adds count, second upvote removes (toggle), reject upvote on pending question, reject upvote in paused session, reject self-upvote (MOD-UPVOTE-04) |
| FR-UNDI-009 | `questions.test.ts` | 7 | approve, reject, pin, unpin, mark-answered, dismiss, non-presenter rejected |
| FR-UNDI-010 | `polls.test.ts` | 5 | create with 2 options, create with 8 options, reject 1 option, reject 9 options, reject question > 300 chars |
| FR-UNDI-011 | `polls.test.ts` | 4 | create word cloud, default config applied, reject maxSubmissions > 5, reject maxWordLength > 50 |
| FR-UNDI-012 | `polls.test.ts` | 4 | create rating 1-5, create rating 1-10, reject min >= max, reject span > 10 |
| FR-UNDI-013 | `polls.test.ts` | 5 | create quiz, correct answer stored server-side, correct answer NOT in response, reject out-of-range index, reject no correct answers |
| FR-UNDI-014 | `polls.test.ts` | 5 | launch draft poll, launch auto-closes existing active poll, re-launch closed poll, reject launch on ended session, reject launch while paused |
| FR-UNDI-015 | `votes.test.ts` | 12 | MC vote records, MC duplicate rejected, WC vote up to max, WC max exceeded, rating in range, rating out of range, quiz vote with response time, invalid option ID, vote on closed poll, vote in paused session, word cloud empty string, word cloud case normalization |
| FR-UNDI-016 | `polls.test.ts` | 4 | manual close, quiz auto-close on timer, close already-closed (no-op), correct answers revealed on quiz close |
| FR-UNDI-017 | `scoring.test.ts` | 7 | score = 667 (10s/30s), score = 1000 (immediate), score = 0 (incorrect), score = 0 (timeout), score = 16 (29.5s/30s), score = 700 (3s/10s), cumulative total accumulates across polls |
| FR-UNDI-018 | `leaderboard.test.ts` | 4 | leaderboard ordered descending, tie broken by earlier submission, empty leaderboard when no quiz polls, leaderboard updates after each quiz closes |
| FR-UNDI-019 | `display.test.ts` | 3 | audience display returns correct poll results shape, Q&A feed sorted by upvotes, leaderboard mode returns ranked list |
| FR-UNDI-020 | `dashboard.test.ts` | 4 | list all sessions for presenter, filter by status, pagination correct, empty state when no sessions |
| FR-UNDI-021 | `analytics.test.ts` | 4 | participation rate per poll calculated correctly, quiz score distribution correct, empty analytics for session with 0 polls, total participants and peak count |
| FR-UNDI-022 | `export.test.ts` | 5 | export all produces ZIP, export polls CSV correct columns, export questions CSV correct columns, export participants CSV correct columns, empty scope returns headers-only CSV |
| FR-UNDI-023 | `websocket.test.ts` | 8 | connect and receive `session.started`, receive `poll.launched`, receive `poll.results_updated` on vote, receive `session.ended`, disconnect handled, reconnect within 30s receives missed events, correct answers NOT in `poll.launched` payload, event sequence numbers monotonically increasing |
| FR-UNDI-024 | `dedup.test.ts` | 6 | first vote allowed, second vote blocked (MC), word cloud counter incremented, word cloud max enforced, Redis SET NX atomicity (concurrent requests), identity persists across reconnect via sessionToken |

---

## 5. Test Scenarios Per Feature Group

### 5.1 Session Management

#### TS-001: Create Session — Happy Path
**Priority:** P0
**Layer:** Integration
**Given:** Presenter with ID `presenter-abc` sends `POST /api/sessions` with `{ title: "Team Retro Q1" }`
**When:** Request completes successfully
**Then:** Response is `201 Created`; body contains `id` (UUID), `status: "draft"`, `joinLink` (non-empty, unique), `settings.qaEnabled: true`, `settings.pollsEnabled: true`, `settings.qaModerationMode: "open"`; session row exists in Postgres

#### TS-002: Create Session — Title Boundary Validation
**Priority:** P0
**Layer:** Unit
**Given:** Validation function called with title = `""` (empty)
**When:** Validation runs
**Then:** Returns error `"Title must be between 1 and 100 characters"`

**Given:** Title = `"A".repeat(101)` (101 characters)
**When:** Validation runs
**Then:** Returns error `"Title must be between 1 and 100 characters"`

**Given:** Title = `"A"` (1 character)
**When:** Validation runs
**Then:** Returns valid

**Given:** Title = `"A".repeat(100)` (exactly 100 characters)
**When:** Validation runs
**Then:** Returns valid

#### TS-003: Start Session — Valid Transition
**Priority:** P0
**Layer:** Integration
**Given:** A session in `draft` status exists; requester is the presenter
**When:** `PATCH /api/sessions/:id/status` is called with `{ action: "start" }`
**Then:** Response is `200`; `status` = `"active"`; WebSocket broadcast event `session.started` is emitted to all connected clients

#### TS-004: Start Session — Invalid Transitions
**Priority:** P0
**Layer:** Integration
**Given:** Session is `active`
**When:** `PATCH /api/sessions/:id/status` is called with `{ action: "start" }`
**Then:** `409 Conflict`, `code: "INVALID_STATE_TRANSITION"`, message `"Session is already active"`

**Given:** Session is `ended`
**When:** `PATCH /api/sessions/:id/status` is called with `{ action: "start" }`
**Then:** `409 Conflict`, message `"Session has ended and cannot be restarted"`

**Given:** Session is `draft`, requester presenterId does NOT match session.presenter_id
**When:** `PATCH /api/sessions/:id/status` is called with `{ action: "start" }`
**Then:** `403 Forbidden`, `code: "FORBIDDEN"` — rule SES-AUTH-01

#### TS-005: End Session — Active Poll Auto-Closed
**Priority:** P0
**Layer:** Integration
**Given:** Session is `active`; one poll is currently `active`
**When:** `PATCH /api/sessions/:id/status` is called with `{ action: "end" }` by presenter
**Then:** Session status = `"ended"`; the previously active poll status = `"closed"`; `poll.closed` event broadcast before `session.ended` event

#### TS-006: Join Session — State-Specific Responses
**Priority:** P0
**Layer:** Integration
**Given:** Session is in `draft`
**When:** `POST /api/sessions/:id/join` is called
**Then:** `409`, message `"This session has not started yet — please wait for the presenter to begin"`

**Given:** Session is `ended`
**When:** Join is called
**Then:** `409`, message `"This session has ended"`

**Given:** Session is `paused`
**When:** Join is called
**Then:** `409`, message `"This session is currently paused — please wait for the presenter to resume"` — per ASSUMPTION-005

**Given:** Session is `active`, Q&A enabled, no displayName provided
**When:** Join is called
**Then:** `400`, message `"Display name is required to participate in Q&A"` — rule JOIN-NAME-01

**Given:** Session is `active`, Q&A disabled, no displayName provided
**When:** Join is called
**Then:** `201`; participant created without display name; `sessionToken` returned

#### TS-007: Join Session — State Snapshot Delivered
**Priority:** P1
**Layer:** Integration
**Given:** Session `active`; poll `active` with option A = 3 votes, option B = 7 votes; participant `p-existing` has already voted on this poll; 2 visible Q&A questions
**When:** New participant joins
**Then:** Response includes: current active poll with vote counts (anonymized), `hasVoted: false` for new participant, Q&A feed with 2 questions sorted by upvote count descending

### 5.2 Live Q&A

#### TS-020: Submit Question — Open Mode
**Priority:** P1
**Layer:** Integration
**Given:** Active session, `qaModerationMode: "open"`, participant `p-01` with display name "Alice"
**When:** `POST /api/sessions/:id/questions` with `{ text: "What is the roadmap?" }`
**Then:** `201`; question status = `"approved"`; `upvoteCount` = 0; `question.submitted` WebSocket event broadcast to all participants immediately

#### TS-021: Submit Question — Moderated Mode
**Priority:** P1
**Layer:** Integration
**Given:** Active session, `qaModerationMode: "moderated"`, participant `p-01`
**When:** Submit question
**Then:** `201`; question status = `"pending"`; question NOT broadcast to other participants; question appears in presenter moderation queue

#### TS-022: Upvote Toggle
**Priority:** P1
**Layer:** Integration
**Given:** Question with `upvoteCount` = 5; participant `p-02` has not upvoted it
**When:** `POST /api/questions/:id/upvote`
**Then:** `200`; `upvoteCount` = 6; `userHasUpvoted: true`; `question.upvote_updated` broadcast

**When:** Same participant calls upvote again
**Then:** `200`; `upvoteCount` = 5; `userHasUpvoted: false`

#### TS-023: Moderate Question — Presenter Actions
**Priority:** P1
**Layer:** Integration
**Given:** Fixture FX-06; presenter calls approve on question `q-pending-01`
**When:** `PATCH /api/questions/q-pending-01/moderate` with `{ action: "approve" }`
**Then:** `200`; question status = `"approved"`; `question.approved` event broadcast to all participants

**Given:** Presenter pins question `q-approved-01`
**When:** Moderate with `{ action: "pin" }`
**Then:** `200`; `isPinned: true`; any previously pinned question has `isPinned: false` — rule MOD-PIN-01

**Given:** Participant attempts to moderate any question
**When:** `PATCH /api/questions/:id/moderate`
**Then:** `403 Forbidden` — rule from §5.3.3 of business logic doc

### 5.3 Polls

#### TS-030: Create Multiple Choice Poll — Boundary Validation
**Priority:** P0
**Layer:** Unit
**Given:** Poll config with 1 option
**When:** Validator runs
**Then:** Error `"Poll must have between 2 and 8 options"`

**Given:** Poll config with 9 options
**When:** Validator runs
**Then:** Error `"Poll must have between 2 and 8 options"`

**Given:** Poll config with exactly 2 options
**When:** Validator runs
**Then:** Valid

**Given:** Poll config with exactly 8 options
**When:** Validator runs
**Then:** Valid

#### TS-031: Create Quiz Poll — Correct Answer Handling
**Priority:** P0
**Layer:** Integration
**Given:** Presenter creates quiz poll with `correctAnswerIndices: [1]` and 4 options
**When:** `POST /api/polls` with `sessionId` in body
**Then:** `201`; response body does NOT contain `correctAnswerIndices` — rule VOTE-QZ-04
**And:** Database row contains `correctAnswerIndices` in `config` column (server-only field)

#### TS-032: Launch Poll — Auto-Close Existing
**Priority:** P0
**Layer:** Integration
**Given:** Session active; poll A is `active`; poll B is `draft`
**When:** Presenter launches poll B
**Then:** Poll A status = `"closed"`; `poll.closed` event broadcast; Poll B status = `"active"`; `poll.launched` event broadcast; both state changes occur atomically

#### TS-033: Launch Poll — Blocked on Ended Session
**Priority:** P0
**Layer:** Integration
**Given:** Session status = `"ended"` (or `"paused"`)
**When:** Presenter attempts to launch any poll
**Then:** `409`; poll status unchanged

#### TS-034: Vote on Multiple Choice Poll — Full Validation Chain
**Priority:** P0
**Layer:** Integration
**Given:** Active poll, participant `p-01` not yet voted; valid option ID `opt-B`
**When:** `POST /api/polls/:id/vote` with `{ voteValue: "opt-B" }`
**Then:** `200`; vote persisted to Postgres; Redis key `undi:poll:{pollId}:voted:p-01` set to `"1"` with NX; `poll.results_updated` event broadcast with updated tally

**When:** `p-01` votes again immediately
**Then:** `409`, `code: "DUPLICATE_VOTE"`, message `"You have already voted on this poll"` — rule VOTE-MC-01

#### TS-035: Vote on Word Cloud Poll — Submission Counter
**Priority:** P1
**Layer:** Integration
**Given:** Word cloud poll with `maxSubmissions: 3`; participant `p-02` has 2 prior submissions (Redis counter = 2)
**When:** `p-02` submits a third word
**Then:** `200`; Redis counter = 3; vote persisted

**When:** `p-02` submits a fourth word
**Then:** `409`, message `"You have reached the maximum number of submissions for this poll"` — rule VOTE-WC-01

#### TS-036: Vote on Word Cloud — Text Normalization
**Priority:** P1
**Layer:** Unit
**Given:** Word cloud vote processor receives `voteValue = "  Python  "` and then `voteValue = "PYTHON"`
**When:** Both are processed
**Then:** Both normalize to `"python"` (rule VOTE-WC-02); stored word = `"python"` for both; frequency aggregation counts both as the same word

#### TS-037: Vote on Rating Poll — Range Enforcement
**Priority:** P1
**Layer:** Unit
**Given:** Rating poll with `scaleMin: 1`, `scaleMax: 5`
**When:** Vote submitted with `voteValue: 0`
**Then:** Error `"Rating value must be between 1 and 5"` — rule VOTE-RAT-02

**When:** Vote submitted with `voteValue: 6`
**Then:** Error `"Rating value must be between 1 and 5"`

**When:** Vote submitted with `voteValue: 3.5` (non-integer)
**Then:** Error `"Rating value must be between 1 and 5"` — ASSUMPTION-002 (integers only)

**When:** Vote submitted with `voteValue: 3`
**Then:** Valid

#### TS-038: Vote After Quiz Timer Expiry
**Priority:** P0
**Layer:** Integration
**Given:** Fixture FX-04 (quiz timer expired 100ms ago; poll still shows `active` in DB due to race)
**When:** Vote submitted
**Then:** `409`, message `"Time has expired for this quiz question"` — rule VOTE-QZ-05 (server-side time check before poll status check)

#### TS-039: Close Poll — Quiz Auto-Close
**Priority:** P0
**Layer:** Integration
**Given:** Active quiz poll with 30s timer; 3 participants have voted; timer fires
**When:** Server-side timer auto-close event triggers
**Then:** Poll status = `"closed"`; `quiz_scores` records created for all 3 participants; `poll.closed` event broadcast with `correctAnswerIndices` revealed; `leaderboard.updated` event broadcast; no more votes accepted

### 5.4 Quiz Scoring

#### TS-050: Score Calculation — Correct Answer Fast
**Priority:** P0
**Layer:** Unit
**Given:** `isCorrect: true`, `timeLimitMs: 30000`, `responseTimeMs: 10000`
**When:** `calculateQuizScore()` is called
**Then:** `score = floor(1000 * (30000 - 10000) / 30000) = floor(666.67) = 667` — per §4.3 Example 1

#### TS-051: Score Calculation — Correct Answer at Last Millisecond
**Priority:** P0
**Layer:** Unit
**Given:** `isCorrect: true`, `timeLimitMs: 30000`, `responseTimeMs: 29999`
**When:** `calculateQuizScore()` is called
**Then:** `score = floor(1000 * 1 / 30000) = floor(0.033) = 0` — minimum score for a correct answer

#### TS-052: Score Calculation — Incorrect Answer
**Priority:** P0
**Layer:** Unit
**Given:** `isCorrect: false`, `responseTimeMs: 1000`, `timeLimitMs: 30000`
**When:** `calculateQuizScore()` is called
**Then:** `score = 0` regardless of response time

#### TS-053: Score Calculation — Timeout (No Answer)
**Priority:** P0
**Layer:** Unit
**Given:** Participant did not submit a vote; quiz closes
**When:** Score batch runs for this participant
**Then:** `pointsAwarded = 0`; `quiz_scores` row created with 0 points — timeout treated as incorrect per §4.2

#### TS-054: Cumulative Score — Multiple Quiz Polls
**Priority:** P0
**Layer:** Integration
**Given:** Fixture FX-05 (2 quiz polls closed); participant `p-01` scored 667 on quiz 1, 700 on quiz 2
**When:** `GET /api/sessions/:id/leaderboard`
**Then:** `p-01` `cumulativeTotal = 1367`; sorted descending

#### TS-055: Leaderboard Tie-Breaking
**Priority:** P1
**Layer:** Integration
**Given:** Fixture FX-08 (Alice and Bob tied at 850, Alice's last vote earlier)
**When:** `GET /api/sessions/:id/leaderboard`
**Then:** Alice rank 1, Bob rank 2 — rule SCORE-CUM-02: `ORDER BY cumulative_total DESC, last_submission_at ASC`

#### TS-056: Response Time — Server-Side Computation
**Priority:** P0
**Layer:** Integration
**Given:** Quiz poll with `activatedAt` = T; participant submits vote at T + 5,000ms; participant's request claims `responseTimeMs: 100` in body
**When:** Vote is processed
**Then:** `vote.response_time_ms` stored = actual server delta (`≈ 5000ms`), NOT the client-supplied `100ms` — rule VOTE-QZ-03 (client-supplied time is ignored)

### 5.5 Audience Display & Admin

#### TS-060: Session Dashboard — Presenter Isolation
**Priority:** P0
**Layer:** Integration
**Given:** Presenter A has 3 sessions; Presenter B has 2 sessions; both use different `X-Presenter-Id` headers
**When:** Presenter A calls `GET /api/sessions`
**Then:** Response contains exactly Presenter A's 3 sessions; no sessions from Presenter B

#### TS-061: Analytics — Empty Data Handling
**Priority:** P1
**Layer:** Integration
**Given:** Session ended with 0 polls and 0 participants
**When:** `GET /api/sessions/:id/analytics`
**Then:** `200`; `participantMetrics.total = 0`; `pollMetrics = []`; no division-by-zero error — edge case from spec section 4

#### TS-062: Export — CSV Column Integrity
**Priority:** P1
**Layer:** Integration
**Given:** Fixture FX-05 (50 participants, 3 polls, 20 questions)
**When:** `GET /api/sessions/:id/export?scope=all`
**Then:** ZIP file contains at least `polls.csv`, `questions.csv`, `participants.csv`, `quiz_results.csv`; each file has the correct header row; `questions.csv` has 20 rows (excluding header); `participants.csv` has 50 rows

### 5.6 Real-Time

#### TS-070: WebSocket — Connect and Receive Events
**Priority:** P0
**Layer:** WebSocket
**Given:** Active session; WebSocket client connects with valid `sessionToken`
**When:** Presenter launches a poll
**Then:** Client receives `poll.launched` event within 1 second; event contains `poll.id`, `poll.type`, `poll.question`, `poll.options`; event does NOT contain `correctAnswerIndices`

#### TS-071: WebSocket — Reconnection with Missed Event Replay
**Priority:** P0
**Layer:** WebSocket
**Given:** Session active; client connected with last-seen sequence number `seq: 42`; client disconnects for 10 seconds; 3 events (seq 43, 44, 45) occur during disconnect
**When:** Client reconnects and sends `{ lastSeq: 42 }` in reconnect handshake
**Then:** Server delivers events 43, 44, 45 in order; client's view is consistent with live participants — per FR-UNDI-023 and TECH-05 mitigation

#### TS-072: WebSocket — Reconnect Timeout (>30 seconds)
**Priority:** P1
**Layer:** WebSocket
**Given:** Client disconnects for more than 30 seconds
**When:** Client reconnects
**Then:** Server sends a `reconnect.stale` message prompting the client to reload the full state (not a replayed event stream) — per FR-UNDI-023

#### TS-073: WebSocket — Disconnect on Session End
**Priority:** P0
**Layer:** WebSocket
**Given:** Client connected to active session
**When:** Presenter calls `END` on the session
**Then:** Client receives `session.ended` event; WebSocket connection is closed by the server with an appropriate close code

#### TS-074: Concurrent Vote Deduplication — Race Condition
**Priority:** P0
**Layer:** Integration
**Given:** Active poll; participant `p-race` sends two vote requests simultaneously (within same millisecond)
**When:** Both requests are processed
**Then:** Exactly one vote is recorded in Postgres; exactly one Redis key exists; second request returns `409` — rule DUP-02: atomic `SET NX`

#### TS-075: Results Broadcast Latency Verification
**Priority:** P0
**Layer:** WebSocket
**Given:** Active poll; 100 WebSocket clients connected
**When:** One participant votes
**Then:** All 100 clients receive `poll.results_updated` event; server-measured broadcast latency (from vote receipt to last client delivery) < 1,000ms

---

## 6. Edge Cases Catalog

### 6.1 Poll Lifecycle Edge Cases

| # | Case | Input | Expected Behavior |
|---|------|-------|-------------------|
| EC-01 | Vote on closed poll | `POST /api/polls/:id/vote` where poll.status = `closed` | `409`, message `"This poll is not currently accepting votes"` — rule from §3.1 |
| EC-02 | Vote with invalid option ID | `voteValue: "option-does-not-exist"` on MC poll | `400`, message `"Invalid option: the selected option does not exist on this poll"` — VOTE-MC-02 |
| EC-03 | Launch poll on ended session | `LaunchPoll` when `session.status = "ended"` | `409`, message `"Session is not active"` — poll launch guard chain step 2 |
| EC-04 | Launch poll in paused session | `LaunchPoll` when `session.status = "paused"` | `409`, message `"Cannot launch polls while session is paused"` — rule from §2.3 |
| EC-05 | Re-launch closed poll | `LaunchPoll` on `poll.status = "closed"` | `200`; poll transitions to `active`; `poll.launched` event broadcast — rule LAUNCH-RELAUNCH-01 |
| EC-06 | Close already-closed poll | `ClosePoll` on `poll.status = "closed"` | No-op; `200` returned; no event broadcast — per FR-UNDI-016 error handling |
| EC-07 | Quiz timer auto-close while manual close in flight | Timer fires at same time as presenter manual close request | One close wins; second is a no-op; idempotent — rule LAUNCH-TIMER-02 |

### 6.2 Session State Edge Cases

| # | Case | Input | Expected Behavior |
|---|------|-------|-------------------|
| EC-10 | Join ended session | Join endpoint called with ended session | `409` with message `"This session has ended"` |
| EC-11 | Join draft session | Join endpoint called with draft session | `409` with message `"This session has not started yet"` |
| EC-12 | End session with 0 polls | `EndSession` on active session, no polls created | Session ends; analytics shows `pollMetrics: []`; no error |
| EC-13 | Pause already-paused session | `PauseSession` when `status = "paused"` | `409`, message `"Session is already paused"` |
| EC-14 | Restart ended session | `StartSession` when `status = "ended"` | `409`, message `"Session has ended and cannot be restarted"` |
| EC-15 | Presenter ID header missing | Any presenter-only endpoint without `X-Presenter-Id` | `400` or `403` with appropriate message |

### 6.3 Concurrent and Race Conditions

| # | Case | Input | Expected Behavior |
|---|------|-------|-------------------|
| EC-20 | Same participant votes twice simultaneously (MC) | Two requests with same `sessionToken` within 1ms | One vote accepted; one rejected `409`; Redis `SET NX` atomicity ensures no double-write |
| EC-21 | Same participant submits word cloud simultaneously | Two concurrent requests, counter at `maxSubmissions - 1` | One accepted; one rejected; counter does not exceed `maxSubmissions` |
| EC-22 | Two presenters attempt to launch different polls simultaneously | Two `LaunchPoll` requests against the same session within 1ms | One wins; the other either finds the new poll already active or triggers a second auto-close; DB transaction ensures consistency |
| EC-23 | Vote arrives 1ms after quiz timer expiry | `activatedAt + timeLimitMs = T`; vote arrives at `T + 1ms` | Rejected — rule VOTE-QZ-05 checks server time even if poll status not yet updated |

### 6.4 Word Cloud Edge Cases

| # | Case | Input | Expected Behavior |
|---|------|-------|-------------------|
| EC-30 | Empty string submission | `voteValue: ""` | `400`, message `"Word submission cannot be empty"` — rule VOTE-WC-04 |
| EC-31 | Whitespace-only submission | `voteValue: "   "` | `400` after trim — rule VOTE-WC-05 |
| EC-32 | Max length exactly | `voteValue: "A".repeat(maxWordLength)` | Accepted |
| EC-33 | Exceeds max length by 1 | `voteValue: "A".repeat(maxWordLength + 1)` | `400`, message `"Submission exceeds maximum word length of {n} characters"` — rule VOTE-WC-03 |
| EC-34 | Special characters (emoji, Unicode) | `voteValue: "🚀 rocket"` | Accepted and stored; display layer must sanitize for XSS — SEC-06 mitigation |
| EC-35 | Case normalization consistency | Submits `"Python"`, `"PYTHON"`, `"python"` | All stored as `"python"`; frequency count = 3 — rule VOTE-WC-02 |

### 6.5 Q&A Edge Cases

| # | Case | Input | Expected Behavior |
|---|------|-------|-------------------|
| EC-40 | Question text exactly 500 characters | `text: "A".repeat(500)` | Accepted |
| EC-41 | Question text 501 characters | `text: "A".repeat(501)` | `400` validation error |
| EC-42 | Upvote pending question | Participant tries to upvote `status: "pending"` question | `404`, message `"Question not found"` — rule MOD-UPVOTE-02 (pending existence not revealed) |
| EC-43 | Upvote rejected question | Same as EC-42 | `404` — same rule |
| EC-44 | Approve already-rejected question | Presenter calls approve on `status: "rejected"` question | `409` — rejected is terminal (no re-approval path in MVP) |
| EC-45 | Q&A disabled; submit question | `qaEnabled: false` | `409`, message `"Q&A is currently disabled for this session"` — rule MOD-TOGGLE-01 |
| EC-46 | Submit question in paused session | Session `status: "paused"` | `409`, message `"Session is not active"` |
| EC-47 | Self-upvote prevention (MOD-UPVOTE-04) | Participant `p-01` submitted question `q-01` (`q-01.participantId = p-01`); `p-01` calls `POST /api/questions/q-01/upvote` | `404`, message `"Question not found"` — rule MOD-UPVOTE-04 (same response as non-visible question — prevents API enumeration of authorship) |

### 6.6 Rating Scale Edge Cases

| # | Case | Input | Expected Behavior |
|---|------|-------|-------------------|
| EC-50 | Scale min = max | `scaleMin: 5, scaleMax: 5` | `400` — invalid range (min must be < max) |
| EC-51 | Scale span > 10 | `scaleMin: 1, scaleMax: 12` | `400` — invalid span (max - min must be ≤ 10) |
| EC-52 | Rating value = scaleMin (boundary) | `voteValue: scaleMin` | Accepted — rule VOTE-RAT-02 inclusive boundary |
| EC-53 | Rating value = scaleMax (boundary) | `voteValue: scaleMax` | Accepted |
| EC-54 | Rating value = scaleMin - 1 | `voteValue: scaleMin - 1` | `400` — rule VOTE-RAT-02 |
| EC-55 | Non-integer rating | `voteValue: 3.5` | `400` — ASSUMPTION-002 |

### 6.7 Analytics and Export Edge Cases

| # | Case | Input | Expected Behavior |
|---|------|-------|-------------------|
| EC-60 | Session with 0 participants, 0 polls ended | `GET /api/sessions/:id/analytics` | `200`; all metric values = 0 or empty arrays; no division-by-zero |
| EC-61 | Session with polls but 0 votes on some polls | Analytics for poll with `voteCount = 0` | Participation rate = 0% for that poll; no division-by-zero error |
| EC-62 | Export on session with no data for requested scope | `GET /export?scope=questions` when no questions exist | `200`; returns CSV with headers only, 0 data rows |
| EC-63 | Export on active session | `GET /export` while session `status = "active"` | `200`; exports current state data (FR-UNDI-022 precondition: any status) |

---

## 7. FMEA

### 7.1 API Server (Hono)

| Component | Failure Mode | Severity | Likelihood | Detection | Mitigation |
|-----------|-------------|----------|------------|-----------|------------|
| Hono API Server | Process crash | CRITICAL | Low | Health check probe fails; load balancer removes node | Auto-restart via process manager (PM2/supervisord); horizontal replicas |
| Hono API Server | Memory leak (WebSocket handles not released) | HIGH | Medium | Memory gauge rises monotonically; OOM eventually | Connection lifecycle tests; monitor `process.memoryUsage()`; enforce max connection timeout |
| Hono API Server | Slow response under load (> 3s on join) | HIGH | Medium | P99 latency alert | Connection pool limits; async vote path; benchmark before launch |
| Hono API Server | Incorrect presenter authorization (SEC-04) | CRITICAL | Low | Integration test: participant token rejected on presenter routes | Auth middleware unit test with participant token; E2E test verifying `403` |
| Hono API Server | Incorrect CORS configuration exposes endpoints | MEDIUM | Low | Security audit | CORS configuration tests; verify origin header enforcement |

### 7.2 Kafka

| Component | Failure Mode | Severity | Likelihood | Detection | Mitigation |
|-----------|-------------|----------|------------|-----------|------------|
| Kafka Broker | Broker unavailable | CRITICAL | Medium | Consumer lag = 0 (no messages consumed); liveness probe | Dead-letter topic; graceful degradation to direct Redis broadcast (TECH-01 mitigation) |
| Kafka Broker | Message ordering violated (wrong partition key) | HIGH | Low | Integration test: verify event sequence number is monotonically increasing | Partition by `sessionId` (SCALE-02 mitigation); tested in WebSocket scenario TS-071 |
| Kafka Producer | Silent message drop | CRITICAL | Low | Monitor topic offset vs. produced count | Idempotent producer configuration; test with producer failure injection |
| Kafka Consumer | Consumer lag builds up | HIGH | Medium | Consumer lag alert > 500ms | Alert on lag; tune `linger.ms = 0`; benchmark at 1,000 votes/s |
| Kafka Consumer | Duplicate event delivery (at-least-once semantics) | MEDIUM | Medium | Duplicate `poll.results_updated` events observed at client | Idempotent event handlers on client; sequence number dedup on consumer |

### 7.3 Redis

| Component | Failure Mode | Severity | Likelihood | Detection | Mitigation |
|-----------|-------------|----------|------------|-----------|------------|
| Redis | Server crash loses all in-memory state | CRITICAL | Medium | Connection refused; API returns `500` on vote; Redis health check fails | AOF persistence (`appendfsync everysec`); TECH-03 mitigation; Postgres as source of truth |
| Redis | `SET NX` fails under network partition | CRITICAL | Low | Duplicate votes appear in Postgres | Vote uniqueness constraint on Postgres `(poll_id, participant_id)`; reject at DB level as backup |
| Redis | Memory exhaustion (`maxmemory` hit) | HIGH | Medium | Redis memory usage gauge > 85%; eviction of non-TTL keys | `maxmemory-policy: noeviction` for critical keys; separate DB for cache vs. session state — SCALE-04 mitigation |
| Redis | Stale keys persist after session end | LOW | Low | Redis memory grows over time | Set TTL on all session-scoped keys at `EndSession`; key expiry tests |
| Redis | Rate limit key incorrect (INCR overflow) | MEDIUM | Very Low | Participant blocked when they should not be | Use `EXPIRE` reset on rate limit key; test with rapid sequential requests |

### 7.4 PostgreSQL

| Component | Failure Mode | Severity | Likelihood | Detection | Mitigation |
|-----------|-------------|----------|------------|-----------|------------|
| Postgres | Connection pool exhaustion | HIGH | Medium | API timeouts; `pool exhausted` error logged | PgBouncer in transaction mode; max pool size configured per service; alert at 80% pool utilization |
| Postgres | Write throughput saturation (1,000 votes/s) | HIGH | Medium | Insert latency rises; consumer lag builds | Batch inserts from Kafka consumer (SCALE-03 mitigation); benchmark before launch |
| Postgres | Schema migration failure mid-execution | HIGH | Low | Partial schema state; API errors | Expand-contract migration pattern; migration tests on representative dataset — DATA-06 mitigation |
| Postgres | Slow analytics query on large dataset | MEDIUM | Medium | `GET /analytics` response > 5s | Composite indexes on `(session_id, poll_id)`; pre-aggregate on session close — DATA-07 mitigation |
| Postgres | Row-level lock contention on `polls` table | MEDIUM | Low | High wait events in `pg_stat_activity` | Use `SELECT FOR UPDATE SKIP LOCKED` pattern in poll launch transaction |

### 7.5 WebSocket Server

| Component | Failure Mode | Severity | Likelihood | Detection | Mitigation |
|-----------|-------------|----------|------------|-----------|------------|
| WebSocket Server | File descriptor limit reached (OS-level) | CRITICAL | High at scale | New connections refused; `EMFILE` errors in logs | Increase `ulimit -n`; horizontal sharding — TECH-02 mitigation; test at 5,000 connections per node |
| WebSocket Server | Sticky session routing failure | HIGH | Medium | Client reconnects to different node; misses events | Redis Pub/Sub inter-node bus; test cross-node event delivery |
| WebSocket Server | Heartbeat failure causes stale connections | MEDIUM | Low | Participant count in Redis higher than actual | Implement ping/pong; remove participant from Redis set on pong timeout |
| WebSocket Server | Broadcast storm (fan-out bottleneck) | HIGH | Medium | CPU spikes; broadcast latency > 1s | Benchmark at 5,000 clients; use async fan-out with backpressure |
| WebSocket Server | Event replay buffer overflow | MEDIUM | Low | Old events not available for reconnecting clients | Capped list in Redis (`LTRIM` to last 100 events per session); test with rapid reconnect after many events |

### 7.6 Kafka Consumer

| Component | Failure Mode | Severity | Likelihood | Detection | Mitigation |
|-----------|-------------|----------|------------|-----------|------------|
| Consumer | Crash during quiz score calculation | CRITICAL | Low | Poll closed but `quiz_scores` rows not created; `leaderboard.updated` not broadcast | Transactional consumer (Postgres write + Redis update in same operation); health alert on consumer crash |
| Consumer | Processing an event twice (redelivery) | MEDIUM | Medium | Duplicate `quiz_scores` entries | Idempotency check: `INSERT ... ON CONFLICT DO NOTHING` on `quiz_scores`; test redelivery scenario |
| Consumer | Consumer falls behind (high lag) | HIGH | Medium | Latency alert; participants see stale results | Monitor consumer lag; circuit breaker: if lag > 1s, switch to synchronous broadcast path |

---

## 8. Performance Test Scenarios

All performance tests run against the staging environment. Pass/fail thresholds are derived from FSD §4.1 NFRs.

### 8.1 PF-01: WebSocket Connection Ramp — 5,000 Concurrent Connections
**Tool:** k6 with WebSocket support
**Scenario:** Ramp from 0 to 5,000 WebSocket connections over 60 seconds; hold for 120 seconds; all connected to the same session
**Thresholds:**
- Connection success rate > 99.5%
- Memory per connected server process < 4 GB at peak
- No file descriptor errors in server logs
**Instrumented Metric:** `undi_ws_active_connections` gauge

### 8.2 PF-02: Vote Throughput — 1,000 Votes/Second
**Tool:** k6
**Scenario:** 1,000 unique virtual users (each with a unique `sessionToken`) submit one vote each to an active multiple-choice poll within 1 second (simulated burst); repeat for 30 seconds
**Thresholds:**
- 99th percentile vote HTTP response time < 200ms
- 0% duplicate vote records in Postgres (uniqueness constraint not violated)
- Kafka consumer lag < 500ms throughout
**Instrumented Metric:** `undi_kafka_consumer_lag`, `undi_vote_processing_duration_ms`

### 8.3 PF-03: Results Broadcast Latency Under Load
**Tool:** k6 + custom WebSocket timing harness
**Scenario:** 5,000 WebSocket clients connected; one client votes; measure the time from vote submission (server receipt) to receipt of `poll.results_updated` event on all 5,000 clients; sample 100th client delivery time as proxy for broadcast tail latency
**Thresholds:**
- Median broadcast latency < 200ms
- 99th percentile broadcast latency < 1,000ms (NFR hard limit from FSD §2.5)
**Instrumented Metric:** `undi_broadcast_latency_ms` (server-side, from event publish to last WS send)

### 8.4 PF-04: Session Join Time Under Concurrent Load
**Tool:** k6
**Scenario:** 500 concurrent join requests to the same active session within 5 seconds
**Thresholds:**
- 95th percentile join response time < 3,000ms (NFR: "Session join must complete within 3 seconds")
- All join requests succeed with `201`

### 8.5 PF-05: Export Generation — Large Session
**Tool:** k6 (single sequential request)
**Scenario:** Trigger export for a session with 5,000 participants, 10 polls, 2,000 questions; measure generation time
**Thresholds:**
- Export completes in < 10,000ms (NFR: "Export generation < 10 seconds")

---

## 9. Example Test Code

> These examples specify exact test structure and assertions. A language-specific engineer implements them in Vitest (for unit/integration) and the `ws` library (for WebSocket tests). They are not pseudo-code — every assertion maps to a real API contract.

### 9.1 API Route Integration Test — Create Session

```typescript
// File: src/tests/integration/sessions.test.ts
// Framework: Vitest + supertest (or Hono test client)
// Infrastructure: real Postgres (Docker), real Redis (Docker)

describe('POST /api/sessions', () => {
  it('creates a draft session with unique join link', async () => {
    // GIVEN
    const presenterId = crypto.randomUUID()
    const requestBody = { title: 'Team Retro Q1' }

    // WHEN
    const response = await request(app)
      .post('/api/sessions')
      .set('X-Presenter-Id', presenterId)
      .send(requestBody)

    // THEN
    expect(response.status).toBe(201)
    expect(response.body.data.status).toBe('draft')
    expect(response.body.data.joinLink).toBeTruthy()
    expect(response.body.data.title).toBe('Team Retro Q1')
    expect(response.body.data.settings.qaEnabled).toBe(true)
    expect(response.body.data.settings.pollsEnabled).toBe(true)
    expect(response.body.data.settings.qaModerationMode).toBe('open')

    // Verify join link uniqueness — create second session, links must differ
    const response2 = await request(app)
      .post('/api/sessions')
      .set('X-Presenter-Id', presenterId)
      .send({ title: 'Second Session' })
    expect(response2.body.data.joinLink).not.toBe(response.body.data.joinLink)

    // Verify persistence
    const dbRow = await db.query('SELECT * FROM sessions WHERE id = $1', [response.body.data.id])
    expect(dbRow.rows[0].status).toBe('draft')
    expect(dbRow.rows[0].presenter_id).toBe(presenterId)
  })

  it('rejects empty title with 400 VALIDATION_ERROR', async () => {
    // GIVEN
    const presenterId = crypto.randomUUID()

    // WHEN
    const response = await request(app)
      .post('/api/sessions')
      .set('X-Presenter-Id', presenterId)
      .send({ title: '' })

    // THEN
    expect(response.status).toBe(400)
    expect(response.body.error.code).toBe('VALIDATION_ERROR')
    expect(response.body.error.details.title).toContain('1 and 100 characters')
  })

  it('rejects title over 100 characters with 400', async () => {
    // GIVEN
    const longTitle = 'A'.repeat(101)

    // WHEN / THEN
    const response = await request(app)
      .post('/api/sessions')
      .set('X-Presenter-Id', crypto.randomUUID())
      .send({ title: longTitle })

    expect(response.status).toBe(400)
    expect(response.body.error.code).toBe('VALIDATION_ERROR')
  })

  it('rejects request without X-Presenter-Id header', async () => {
    // GIVEN — no presenter header

    // WHEN
    const response = await request(app)
      .post('/api/sessions')
      .send({ title: 'Valid Title' })

    // THEN
    expect(response.status).toBeOneOf([400, 403])
    expect(response.body.error).toBeDefined()
  })
})
```

### 9.2 WebSocket Integration Test — Connect and Receive poll.launched Event

```typescript
// File: src/tests/websocket/poll-events.test.ts
// Framework: Vitest + ws (npm package)
// Infrastructure: running Hono server + real Postgres + real Redis

import WebSocket from 'ws'

describe('WebSocket — poll.launched event', () => {
  let sessionId: string
  let pollId: string
  let sessionToken: string
  const presenterId = crypto.randomUUID()

  beforeEach(async () => {
    // Create and start session via HTTP
    const sessionRes = await request(app)
      .post('/api/sessions')
      .set('X-Presenter-Id', presenterId)
      .send({ title: 'WS Test Session' })
    sessionId = sessionRes.body.data.id

    await request(app)
      .post(`/api/sessions/${sessionId}/start`)
      .set('X-Presenter-Id', presenterId)

    // Create a draft poll
    const pollRes = await request(app)
      .post(`/api/polls`)
      .set('X-Presenter-Id', presenterId)
      .send({ sessionId, type: 'multiple-choice', question: 'Q?', options: ['A', 'B', 'C'] })
    pollId = pollRes.body.data.id

    // Join session as participant to get sessionToken
    const joinRes = await request(app)
      .post(`/api/sessions/${sessionId}/join`)
      .send({ displayName: 'Tester' })
    sessionToken = joinRes.body.data.sessionToken
  })

  it('receives poll.launched event when presenter launches a poll', async () => {
    // GIVEN — WebSocket client connected with valid session token
    const wsUrl = `ws://localhost:3001/ws/sessions/${sessionId}?token=${sessionToken}`
    const ws = new WebSocket(wsUrl)

    const receivedEvents: any[] = []
    ws.on('message', (data) => {
      receivedEvents.push(JSON.parse(data.toString()))
    })

    await new Promise<void>((resolve) => ws.on('open', resolve))

    // WHEN — Presenter launches the poll
    const launchStart = Date.now()
    await request(app)
      .post(`/api/polls/${pollId}/launch`)
      .set('X-Presenter-Id', presenterId)

    // THEN — Event received within 1 second
    await vi.waitFor(() => {
      const pollLaunchedEvents = receivedEvents.filter(e => e.event === 'poll.launched')
      expect(pollLaunchedEvents).toHaveLength(1)
    }, { timeout: 1000 })

    const event = receivedEvents.find(e => e.event === 'poll.launched')
    expect(event.poll.id).toBe(pollId)
    expect(event.poll.type).toBe('multiple-choice')
    expect(event.poll.options).toHaveLength(3)
    // CRITICAL: correct answers must NOT be in the event payload
    expect(event.poll.correctAnswerIndices).toBeUndefined()
    expect(event.poll.config?.correctAnswerIndices).toBeUndefined()

    const latency = Date.now() - launchStart
    expect(latency).toBeLessThan(1000) // NFR: < 1 second delivery

    ws.close()
  })
})
```

### 9.3 Service Unit Test — Quiz Score Calculation

```typescript
// File: src/tests/unit/scoring.test.ts
// Framework: Vitest
// Infrastructure: None

import { calculateQuizScore } from '@/services/scoring'

describe('calculateQuizScore', () => {
  describe('correct answers', () => {
    it('awards 667 points for correct answer at 10s on 30s timer', () => {
      // GIVEN — Example 1 from business logic doc §4.3
      const result = calculateQuizScore({
        isCorrect: true,
        responseTimeMs: 10_000,
        timeLimitMs: 30_000,
      })
      // THEN
      expect(result).toBe(667) // floor(1000 * 20000 / 30000) = floor(666.67) = 667
    })

    it('awards 1000 points for immediate correct answer (responseTimeMs = 0)', () => {
      const result = calculateQuizScore({
        isCorrect: true,
        responseTimeMs: 0,
        timeLimitMs: 30_000,
      })
      expect(result).toBe(1000) // floor(1000 * 30000 / 30000) = 1000
    })

    it('awards 0 points for correct answer at last millisecond (responseTimeMs = timeLimitMs - 1)', () => {
      const result = calculateQuizScore({
        isCorrect: true,
        responseTimeMs: 29_999,
        timeLimitMs: 30_000,
      })
      // floor(1000 * 1 / 30000) = floor(0.033) = 0
      expect(result).toBe(0)
    })

    it('awards 700 points for correct answer at 3s on 10s timer', () => {
      // GIVEN — Example 4 from business logic doc §4.3
      const result = calculateQuizScore({
        isCorrect: true,
        responseTimeMs: 3_000,
        timeLimitMs: 10_000,
      })
      expect(result).toBe(700) // floor(1000 * 7000 / 10000) = 700
    })
  })

  describe('incorrect answers', () => {
    it('awards 0 points for incorrect answer regardless of response time', () => {
      const fastIncorrect = calculateQuizScore({ isCorrect: false, responseTimeMs: 500, timeLimitMs: 30_000 })
      const slowIncorrect = calculateQuizScore({ isCorrect: false, responseTimeMs: 29_000, timeLimitMs: 30_000 })
      expect(fastIncorrect).toBe(0)
      expect(slowIncorrect).toBe(0)
    })
  })

  describe('boundary conditions', () => {
    it('returns 0 for responseTimeMs equal to timeLimitMs (voted exactly at deadline)', () => {
      const result = calculateQuizScore({
        isCorrect: true,
        responseTimeMs: 30_000,
        timeLimitMs: 30_000,
      })
      // floor(1000 * 0 / 30000) = 0
      expect(result).toBe(0)
    })

    it('returns integer (floor applied correctly)', () => {
      const result = calculateQuizScore({ isCorrect: true, responseTimeMs: 10_000, timeLimitMs: 30_000 })
      expect(Number.isInteger(result)).toBe(true)
    })
  })
})
```

### 9.4 Redis Helper Unit Test — Duplicate Vote Prevention

```typescript
// File: src/tests/unit/dedup.test.ts
// Framework: Vitest
// Infrastructure: Real Redis (Docker) — integration layer for this helper

import { checkAndMarkVoted, isWordCloudLimitReached } from '@/lib/redis/dedup'
import { createRedisClient } from '@/lib/redis/client'

describe('Redis duplicate vote prevention', () => {
  let redis: ReturnType<typeof createRedisClient>
  const pollId = 'poll-dedup-test-001'
  const participantId = 'participant-dedup-test-001'

  beforeEach(async () => {
    redis = createRedisClient()
    // Clean up any keys from prior test run
    await redis.del(`undi:poll:${pollId}:voted:${participantId}`)
  })

  afterAll(async () => {
    await redis.quit()
  })

  it('returns true (allowed) on first vote and false (duplicate) on second — atomic SET NX', async () => {
    // GIVEN — no prior vote key exists
    const firstResult = await checkAndMarkVoted(redis, pollId, participantId, 3600)
    // THEN — first call allows the vote
    expect(firstResult).toBe(true) // "true" means "allowed to vote"

    // WHEN — same participant attempts to vote again
    const secondResult = await checkAndMarkVoted(redis, pollId, participantId, 3600)
    // THEN — second call blocks the vote
    expect(secondResult).toBe(false) // "false" means "duplicate detected"
  })

  it('concurrent SET NX calls allow exactly one vote under race condition', async () => {
    // GIVEN — fire 10 concurrent vote attempts simultaneously
    const results = await Promise.all(
      Array.from({ length: 10 }, () =>
        checkAndMarkVoted(redis, pollId, `concurrent-participant-${Math.random()}`.slice(0, 36), 3600)
      )
    )
    // All should succeed since each has a unique participant ID
    expect(results.every(r => r === true)).toBe(true)

    // Same participant ID raced 10 times — only 1 should win
    const raceKey = `race-participant-${Date.now()}`
    const raceResults = await Promise.all(
      Array.from({ length: 10 }, () => checkAndMarkVoted(redis, `poll-race-${Date.now()}`, raceKey, 3600))
    )
    // Each uses a unique poll ID here so all should succeed — adjust for actual race test:
    // For a true race: same pollId, same participantId, parallel calls
    const trueRacePollId = `poll-true-race-${Date.now()}`
    const trueRaceParticipant = `participant-true-race-${Date.now()}`
    const trueRaceResults = await Promise.all(
      Array.from({ length: 10 }, () => checkAndMarkVoted(redis, trueRacePollId, trueRaceParticipant, 3600))
    )
    const allowedCount = trueRaceResults.filter(r => r === true).length
    expect(allowedCount).toBe(1) // CRITICAL: exactly one vote allowed — DUP-02
  })

  it('word cloud limit check returns false when at maxSubmissions', async () => {
    // GIVEN — counter already at maxSubmissions = 3
    await redis.set(`undi:poll:${pollId}:wc_count:${participantId}`, '3')

    // WHEN
    const result = await isWordCloudLimitReached(redis, pollId, participantId, 3)

    // THEN
    expect(result).toBe(true) // limit reached — reject submission
  })

  it('word cloud allows submission when counter below maxSubmissions', async () => {
    // GIVEN — counter at 2, max = 3
    await redis.set(`undi:poll:${pollId}:wc_count:${participantId}`, '2')

    // WHEN
    const result = await isWordCloudLimitReached(redis, pollId, participantId, 3)

    // THEN
    expect(result).toBe(false) // under limit — allow submission
  })
})
```

---

## 10. Smoke Test Script

The smoke test verifies the core user journey end-to-end: create session → join → vote → see results → end. Each step depends on the previous. Run with `--runInBand` or Playwright `page.goto()` in sequence.

### Journey: Full Poll Lifecycle

```
Step 1: POST /api/sessions
  Headers: X-Presenter-Id: {generated UUID}
  Body: { title: "Smoke Test Session" }
  → Expect: 201; store response.data.id as SESSION_ID; store response.data.joinLink as JOIN_LINK

Step 2: POST /api/polls
  Headers: X-Presenter-Id: {same UUID}
  Body: { sessionId: "{SESSION_ID}", type: "multiple-choice", question: "Favourite framework?", options: ["React", "Vue", "Svelte"] }
  → Expect: 201; store response.data.id as POLL_ID

Step 3: PATCH /api/sessions/{SESSION_ID}/status
  Headers: X-Presenter-Id: {same UUID}
  Body: { action: "start" }
  → Expect: 200; response.data.status = "active"

Step 4: POST /api/sessions/{SESSION_ID}/join
  Body: { displayName: "Smoke Tester" }
  → Expect: 201; store response.data.sessionToken as SESSION_TOKEN; store response.data.participantId as PARTICIPANT_ID

Step 5: POST /api/polls/{POLL_ID}/launch
  Headers: X-Presenter-Id: {same UUID}
  → Expect: 200; response.data.status = "active"

Step 6: POST /api/polls/{POLL_ID}/vote
  Headers: X-Session-Token: {SESSION_TOKEN}
  Body: { voteValue: {first option ID from step 2 response} }
  → Expect: 200; no error

Step 7: POST /api/polls/{POLL_ID}/vote (duplicate)
  Headers: X-Session-Token: {SESSION_TOKEN}
  Body: { voteValue: {same option ID} }
  → Expect: 409; code = "DUPLICATE_VOTE"

Step 8: GET /api/polls/{POLL_ID}/results
  → Expect: 200; vote count for selected option = 1; other options = 0

Step 9: POST /api/polls/{POLL_ID}/close
  Headers: X-Presenter-Id: {same UUID}
  → Expect: 200; response.data.status = "closed"

Step 10: PATCH /api/sessions/{SESSION_ID}/status
  Headers: X-Presenter-Id: {same UUID}
  Body: { action: "end" }
  → Expect: 200; response.data.status = "ended"

Step 11: GET /api/sessions/{SESSION_ID}/analytics
  Headers: X-Presenter-Id: {same UUID}
  → Expect: 200; participantMetrics.total = 1; pollMetrics has 1 poll with 1 vote
```

**Verification:** Each step checks HTTP status code AND response body shape.
**Dependencies:** Steps are strictly sequential — each uses IDs from previous steps.
**Failure behaviour:** Any step failing stops the run; the failure step and response body are reported.
**Runner:** Implement as a Vitest file with `--pool=vmForks --sequence.concurrent=false`, or as a Playwright test with `page.request`.

---

## 11. Frontend Test Requirements

### 11.1 Component Render Tests

Every P0 presenter component must render correctly in all states. States to test for each component:

| Component | Loading | Empty | Error | Success | Disabled |
|-----------|---------|-------|-------|---------|---------|
| SessionDashboard | Shows skeleton rows | Shows "Create your first session" prompt + create button | Shows error banner + retry | Shows session list with status badges | N/A |
| PollList | Shows skeleton | Shows "No polls yet" + create button | Shows error | Shows poll cards with type icons | N/A |
| LiveControl | Shows connecting indicator | N/A | Shows "Session not found" | Shows active poll + Q&A panel | Buttons disabled when session paused |
| LeaderboardView | Shows skeleton | Shows "No quiz polls yet" | Shows error | Shows ranked participant list | N/A |
| WordCloudDisplay | Shows loading | Shows empty cloud | Shows error | Shows cloud proportionally sized | N/A |

### 11.2 Form Validation Tests

| Form | Tests Required |
|------|---------------|
| CreateSessionForm | Empty title → inline error; title > 100 chars → inline error; valid title → calls POST /api/sessions; API 400 → inline error displayed |
| CreatePollForm (Multiple Choice) | Fewer than 2 options → error; more than 8 → error; empty option text → error; valid → creates poll |
| CreatePollForm (Rating) | scaleMin >= scaleMax → error; span > 10 → error; valid 1-5 → creates poll |
| CreatePollForm (Quiz) | No correct answer selected → error; correct answer index out of range → error; valid → creates poll with `correctAnswerIndices` sent |
| JoinSessionForm | Empty display name when Q&A enabled → error; display name > 50 chars → error; valid → calls POST /api/sessions/:id/join |

### 11.3 Route Guard Tests

| Route | Unauthenticated | Wrong Role | Correct Role |
|-------|----------------|------------|--------------|
| `/dashboard` | Redirect to `/` (or show empty state — MVP has no auth) | N/A | Renders presenter dashboard |
| `/sessions/:id/live` | Presenter panel hidden if `X-Presenter-Id` mismatch | Participant trying to access → presenter controls hidden | Presenter sees full control panel |
| `/join/:joinLink` | Always accessible | N/A | Renders join form |
| `/sessions/:id/analytics` | N/A | Participant directly accessing URL → 403 response from API | Presenter sees analytics |

### 11.4 Participant Vote Flow Tests

| Flow | Test |
|------|------|
| Vote on MC poll | Select option → submit → "Vote recorded" confirmation shown; vote button disabled after submission |
| Vote on closed poll | Poll transitions to closed while participant viewing → vote button disabled; "Poll has ended" message shown |
| Word cloud submission | Submit word → word appears in local preview; submission counter decrements; at max → input disabled |
| Rating vote | Slide to value → submit → confirmation; re-click → "Already voted" state |
| Quiz countdown timer | Timer renders correctly from `activatedAt + timeLimitMs`; when reaches 0 → vote button disabled |
| Optimistic UI failure | Submit vote → server returns 500 → error message "Your vote may not have been submitted. Tap to retry." shown (UX-02 mitigation) |

---

## 12. Execution Order

Tests must run in this order to prevent fixture pollution and respect infrastructure dependencies.

```
Phase 1: Unit Tests (no infrastructure)
  1.1  scoring.test.ts          — quiz score formula
  1.2  validation.test.ts       — all input validators (title, poll options, rating scale, word cloud config)
  1.3  state-machine.test.ts    — session and poll state transition logic
  1.4  dedup-logic.test.ts      — duplicate prevention logic (pure, no Redis)

Phase 2: Integration Tests (Postgres + Redis, no Kafka)
  2.1  sessions.test.ts         — session CRUD and state transitions
  2.2  participants.test.ts     — join, token generation, state snapshot delivery
  2.3  polls.test.ts            — all poll type creation, launch, close
  2.4  votes.test.ts            — all poll type voting, validation chain
  2.5  questions.test.ts        — Q&A submit, upvote, moderate
  2.6  dedup.test.ts            — Redis SET NX dedup (requires Redis)
  2.7  leaderboard.test.ts      — score aggregation and tie-breaking
  2.8  analytics.test.ts        — session analytics calculation
  2.9  export.test.ts           — CSV export correctness
  2.10 dashboard.test.ts        — session list, filtering, pagination

Phase 3: WebSocket Tests (Postgres + Redis + running server)
  3.1  websocket-connect.test.ts          — connect, authenticate, receive state snapshot
  3.2  websocket-events.test.ts           — all 14 event types from business logic §9.1
  3.3  websocket-reconnect.test.ts        — disconnect, reconnect within 30s, missed event replay
  3.4  websocket-concurrent.test.ts       — concurrent votes, race condition dedup under WS load

Phase 4: E2E Tests (full stack)
  4.1  smoke-full-journey.spec.ts         — create → start → join → vote → close → end
  4.2  quiz-full-flow.spec.ts             — quiz poll with scoring, leaderboard display
  4.3  moderated-qa-flow.spec.ts          — submit → moderation queue → approve → visible
  4.4  export-download.spec.ts            — full session → end → export → verify ZIP contents

Phase 5: Performance Tests (staging only, not in CI)
  5.1  k6/ws-connections.js               — PF-01: 5,000 WebSocket connections
  5.2  k6/vote-throughput.js              — PF-02: 1,000 votes/second
  5.3  k6/broadcast-latency.js            — PF-03: results broadcast latency under load
  5.4  k6/join-concurrency.js             — PF-04: 500 concurrent joins
  5.5  k6/export-generation.js            — PF-05: large session export time
```

---

## 13. Coverage Matrix

| Requirement | Test Scenarios | Phase |
|-------------|---------------|-------|
| FR-UNDI-001 | TS-001, TS-002 | 1, 2 |
| FR-UNDI-002 | TS-003 (settings broadcast), integration `sessions.test.ts` | 2, 3 |
| FR-UNDI-003 | TS-003, TS-004 | 2 |
| FR-UNDI-004 | TS-004 (pause), EC-13 | 2 |
| FR-UNDI-005 | TS-005, EC-14, EC-12 | 2 |
| FR-UNDI-006 | TS-006, TS-007, EC-10, EC-11 | 2 |
| FR-UNDI-007 | TS-020, TS-021, EC-45, EC-46 | 2 |
| FR-UNDI-008 | TS-022, EC-42, EC-43, EC-47 | 2 |
| FR-UNDI-009 | TS-023, EC-44 | 2 |
| FR-UNDI-010 | TS-030 | 1, 2 |
| FR-UNDI-011 | TS-035, TS-036, EC-30 to EC-35 | 1, 2 |
| FR-UNDI-012 | EC-50 to EC-55 | 1, 2 |
| FR-UNDI-013 | TS-031 | 2 |
| FR-UNDI-014 | TS-032, TS-033, EC-05 | 2 |
| FR-UNDI-015 | TS-034, TS-035, TS-036, TS-037, TS-038, EC-01, EC-02 | 1, 2 |
| FR-UNDI-016 | TS-039, EC-06, EC-07 | 2 |
| FR-UNDI-017 | TS-050, TS-051, TS-052, TS-053, TS-056 | 1, 2 |
| FR-UNDI-018 | TS-054, TS-055 | 2 |
| FR-UNDI-019 | TS-060 (display mode variants) | 2, 4 |
| FR-UNDI-020 | TS-060 | 2 |
| FR-UNDI-021 | TS-061, EC-60, EC-61 | 2 |
| FR-UNDI-022 | TS-062, EC-62, EC-63 | 2 |
| FR-UNDI-023 | TS-070, TS-071, TS-072, TS-073, TS-075 | 3 |
| FR-UNDI-024 | TS-074, 9.4 dedup tests, EC-20, EC-21, EC-22, EC-23 | 1, 2, 3 |

**Critical Risk Coverage:**

| Risk ID | Covered By |
|---------|-----------|
| TECH-02, SCALE-01 | PF-01 (5,000 WS connections) |
| TECH-03, DATA-01 | Redis FMEA §7.3; dedup tests; crash recovery scenario (manual staging test) |
| TECH-04 | PF-03 (broadcast latency); TS-075 |
| TECH-05 | TS-071, TS-072 (reconnection replay) |
| TECH-06 | TS-056 (server-side response time); TS-038 (timer expiry guard) |
| SEC-01 | TS-004 (SES-AUTH-01); TS-023 (participant rejected on moderation) |
| SEC-02 | TS-074 (concurrent dedup); 9.4 Redis dedup tests |
| SEC-04 | TS-004, TS-023 — 403 on presenter-only routes with participant token |

---

*Test Plan v1.2 — Undi Audience Interaction Platform*
*Produced by Test Architect*
*Reviewed against: Undi FSD v1.0, 01b-business-logic.md v1.0, 02-data-model.md v1.0, 03-api-specification.md v1.0, 19-risk-register.md v1.0*
