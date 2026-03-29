# Undi — Sequence Diagrams (Doc 04)

**Module:** Undi — Audience Interaction Platform
**Author:** Flow Designer
**Date:** 2026-03-28
**Version:** 1.0
**Source Documents:** 01-architecture.md, 01b-business-logic.md, 02-data-model.md, 03-api-specification.md

---

## Index

| # | Flow | Key Participants |
|---|------|----------------|
| 1 | [Create Session](#1-create-session) | Presenter → API → Postgres |
| 2 | [Join Session](#2-join-session) | Participant → API → Postgres → WebSocket → Redis |
| 3 | [Launch Poll](#3-launch-poll) | Presenter → API → Postgres → Kafka → Consumer → WebSocket |
| 4 | [Cast Vote (Multiple Choice)](#4-cast-vote-multiple-choice) | Participant → API → Redis → Postgres → Kafka → Consumer → WebSocket |
| 5 | [Cast Vote (Quiz)](#5-cast-vote-quiz) | Participant → API → Redis → Postgres → Kafka → Consumer → WebSocket |
| 6 | [Close Poll](#6-close-poll) | Presenter → API → Postgres → Redis → Kafka → Consumer → WebSocket |
| 7 | [Submit Question (Q&A)](#7-submit-question-qa) | Participant → API → Postgres → Kafka/Queue → WebSocket |
| 8 | [Upvote Question](#8-upvote-question) | Participant → API → Redis → Postgres → Kafka → WebSocket |
| 9 | [Reconnect After Drop](#9-reconnect-after-drop) | Participant → WebSocket → Redis (replay) |
| 10 | [End Session](#10-end-session) | Presenter → API → Postgres → Kafka → Consumer → WebSocket → Redis |

---

## 1. Create Session

**Precondition:** Presenter has a browser-generated UUID stored in localStorage (`presenterId`).
**Postcondition:** Session persisted in Postgres with `status = draft`. No Redis state, no Kafka event.

```mermaid
sequenceDiagram
    autonumber
    participant P as Presenter<br/>(Browser SPA)
    participant API as API<br/>(Command Handler)
    participant PG as Postgres<br/>(sessions table)

    Note over P: presenterId loaded from localStorage<br/>User enters title + optional description

    P->>API: POST /api/sessions<br/>X-Presenter-Id: {uuid}<br/>{ title, description? }

    Note over API: Validate X-Presenter-Id format (UUID v4)<br/>Validate title: 1–100 chars<br/>Validate description: 0–500 chars

    rect rgb(255, 248, 220)
        Note over API: Error Path — Validation failure
        API-->>P: 400 VALIDATION_ERROR<br/>{ error: { code, message, details } }
    end

    API->>PG: INSERT INTO sessions<br/>{ id, title, description, status='draft',<br/>join_link, presenter_id, settings, created_at }

    rect rgb(255, 248, 220)
        Note over PG,API: Error Path — DB write failure
        PG-->>API: DB error
        API-->>P: 500 Internal Server Error
    end

    PG-->>API: Row created

    API-->>P: 201 Created<br/>{ id, title, status: 'draft',<br/>joinLink, joinUrl, settings, createdAt }

    Note over P: Store session ID for presenter dashboard<br/>Display join link / QR code to share
```

---

## 2. Join Session

**Precondition:** Session is `active`. Participant has the join link.
**Postcondition:** Participant record created in Postgres; participant added to Redis presence set; WebSocket connection established; current session state delivered.

```mermaid
sequenceDiagram
    autonumber
    participant PA as Participant<br/>(Browser SPA)
    participant API as API<br/>(Command Handler)
    participant PG as Postgres<br/>(participants table)
    participant RD as Redis<br/>(hot state)
    participant WS as WebSocket Gateway<br/>(Connection Manager)

    Note over PA: Arrives via join URL (e.g. undi.app/join/{joinCode})<br/>Checks sessionStorage for existing sessionToken

    Note over PA,API: Two-step join resolution:<br/>Step 1 — resolve joinCode to session UUID<br/>Step 2 — join the session using the UUID

    PA->>API: GET /api/sessions/join/{joinCode}

    Note over API: Rule JOIN-01: Validate join link format<br/>Rule JOIN-02: Resolve session by join_link

    API-->>PA: 200 OK<br/>{ id (session UUID), status, title, ... }

    PA->>API: POST /api/sessions/{uuid}/join<br/>{ displayName? }

    Note over API: Session UUID resolved; proceed with join validation

    API->>RD: HGET undi:session:{id}:state status

    rect rgb(255, 248, 220)
        Note over RD,API: Error Paths — Session not joinable
        RD-->>API: status = 'draft'
        API-->>PA: 409 — "This session has not started yet"
        RD-->>API: status = 'paused'
        API-->>PA: 409 — "This session is currently paused"
        RD-->>API: status = 'ended'
        API-->>PA: 409 — "This session has ended"
    end

    RD-->>API: status = 'active'

    Note over API: Check sessionStorage token in request<br/>Rule DUP-04: If known token, reuse participant record

    alt First-time join
        API->>PG: SELECT id FROM participants<br/>WHERE session_id = ? AND session_token = ?
        PG-->>API: No row found
        API->>PG: INSERT INTO participants<br/>{ id, session_id, display_name,<br/>session_token (generated), joined_at }
        PG-->>API: Participant row created
    else Rejoining (known sessionToken)
        API->>PG: SELECT id FROM participants<br/>WHERE session_id = ? AND session_token = ?
        PG-->>API: Existing participant row
        Note over API: Reuse participantId — votes still linked
    end

    API->>RD: SADD undi:session:{id}:participants {participantId}

    Note over API: Fetch current session state for delivery<br/>(active poll, voted status, Q&A feed)

    API->>RD: HGETALL undi:session:{id}:state<br/>HGETALL undi:poll:{activePollId}:votes (if poll active)
    RD-->>API: Current hot state

    API-->>PA: 200 OK<br/>{ participantId, sessionToken,<br/>sessionState, activePoll?, hasVoted? }

    Note over PA: Store sessionToken in sessionStorage

    PA->>WS: WS CONNECT<br/>{ sessionId, participantId, sessionToken }

    Note over WS: Authenticate token against participant record<br/>Register connection → ConnectionEstablished event

    WS-->>PA: WS Connected<br/>ConnectionId assigned

    rect rgb(255, 248, 220)
        Note over WS,PA: Error Path — WS upgrade failure
        WS-->>PA: Connection refused (invalid token)<br/>Fall back to HTTP polling every 5s (RT-05)
    end
```

---

## 3. Launch Poll

**Precondition:** Session is `active`. Presenter owns session. Poll is in `draft` or `closed` status.
**Postcondition:** Any previously active poll is auto-closed; new poll is `active`; all participants receive `poll.launched` event.

```mermaid
sequenceDiagram
    autonumber
    participant PR as Presenter<br/>(Browser SPA)
    participant API as API<br/>(LaunchPoll Handler)
    participant PG as Postgres<br/>(polls, sessions)
    participant RD as Redis<br/>(hot state)
    participant KF as Kafka<br/>(Event Bus)
    participant CN as RT Consumer<br/>(Fanout Worker)
    participant WS as WebSocket Gateway<br/>(Session Channel)
    participant PA as All Participants<br/>(Browser SPAs)

    Note over PR: Presenter clicks "Launch" on a poll

    PR->>API: POST /api/polls/{pollId}/launch<br/>X-Presenter-Id: {uuid}

    Note over API: Rule SES-AUTH-01: Validate presenterId === session.presenter_id<br/>Rule LAUNCH-01: Session must be active<br/>Rule LAUNCH-03: Poll belongs to session<br/>Rule LAUNCH-04: Poll status must be draft or closed

    rect rgb(255, 248, 220)
        Note over API: Error Paths
        API-->>PR: 403 — "Only the presenter can launch polls"
        API-->>PR: 409 — "Session is not active"
        API-->>PR: 404 — "Poll not found in this session"
        API-->>PR: 409 — "Poll cannot be launched from its current status"
    end

    API->>PG: SELECT * FROM polls<br/>WHERE session_id = ? AND status = 'active'
    PG-->>API: Existing active poll? (may be null)

    alt Existing active poll found (auto-close)
        Note over API: Rule LAUNCH-AUTOCLOSE-01: Auto-close existing poll first
        API->>PG: UPDATE polls SET status='closed', closed_at=now()<br/>WHERE id = {existingPollId}
        API->>RD: HSET undi:session:{id}:state active_poll_id ""
        Note over API: If existing poll is quiz type → trigger score calculation<br/>(see Close Poll flow)
    end

    API->>PG: UPDATE polls SET status='active', activated_at=now()<br/>WHERE id = {pollId}
    API->>PG: UPDATE sessions SET active_poll_id = {pollId}<br/>WHERE id = {sessionId}

    API->>RD: HSET undi:session:{id}:state active_poll_id {pollId}

    alt Quiz poll type
        Note over API: Rule LAUNCH-TIMER-01: Record server-side activation time
        API->>RD: SET undi:poll:{pollId}:start_time {now_ms}
        API->>RD: SET undi:poll:{pollId}:timer {pollId}<br/>EX {time_limit_seconds}
        Note over RD: Key expiry will trigger auto-close via keyspace notification
    end

    PG-->>API: Poll activated

    Note over API: Build poll.launched event payload<br/>(correctAnswerIndices intentionally excluded — VOTE-QZ-04)

    API->>KF: PUBLISH poll.launched<br/>{ sessionId, pollId, type, question, options,<br/>config (no correct answers, timeLimitSeconds for quiz), activatedAt }

    API-->>PR: 200 OK<br/>{ poll: { id, status: 'active', activatedAt } }

    KF->>CN: CONSUME poll.launched

    CN->>WS: FANOUT to all connections in session channel

    WS->>PA: WS event: poll.launched<br/>{ poll data, timeLimitSeconds (quiz only) }

    Note over PA: Participant screens animate new poll<br/>Countdown timer starts (quiz only — cosmetic)<br/>Note: clients convert timeLimitSeconds × 1000 to ms locally for countdown display

    rect rgb(255, 248, 220)
        Note over RD,CN: Error Path — Consumer lag / restart
        Note over KF: Events durable in Kafka — consumer replays on recovery<br/>Participants may receive event up to 1s delayed (RT-02)
    end
```

---

## 4. Cast Vote (Multiple Choice)

**Precondition:** Session `active`. Poll `active`. Participant is registered in session.
**Postcondition:** Vote deduplicated via Redis; tally incremented; persisted to Postgres; results broadcast to all.

```mermaid
sequenceDiagram
    autonumber
    participant PA as Participant<br/>(Browser SPA)
    participant API as API<br/>(VoteOnPoll Handler)
    participant RD as Redis<br/>(dedup + aggregates)
    participant PG as Postgres<br/>(votes table)
    participant KF as Kafka<br/>(Event Bus)
    participant CN as RT Consumer<br/>(Fanout Worker)
    participant WS as WebSocket Gateway<br/>(Session Channel)
    participant ALL as All Participants<br/>(Browser SPAs)

    Note over PA: Participant selects option(s) and submits

    PA->>API: POST /api/polls/{pollId}/vote<br/>X-Session-Token: {token}<br/>{ value: optionId | optionId[] }

    Note over API: Pre-validation (fail-fast order):<br/>1. Session active check (Redis)<br/>2. Poll active check (Redis)<br/>3. Participant in session check<br/>4. Rate limit check (1 req/sec per participantId)

    rect rgb(255, 248, 220)
        Note over API: Error Paths — Pre-validation
        API-->>PA: 409 — "Session is not active"
        API-->>PA: 409 — "This poll is not currently accepting votes"
        API-->>PA: 403 — "You are not a participant in this session"
        API-->>PA: 429 — "Please wait before voting again"
    end

    Note over API: Rule VOTE-MC-02: Validate option IDs exist in poll<br/>Rule VOTE-MC-03: Enforce allowMultipleSelections

    rect rgb(255, 248, 220)
        Note over API: Error Paths — Vote value validation
        API-->>PA: 400 — "Invalid option: does not exist on this poll"
        API-->>PA: 400 — "This poll does not allow multiple selections"
    end

    Note over API: Rule DUP-02: Atomic Redis dedup check

    API->>RD: SET undi:poll:{pollId}:voted:{participantId} "1" NX EX 172800

    rect rgb(255, 248, 220)
        Note over RD,API: Error Path — Duplicate vote
        RD-->>API: null (key already existed)
        API-->>PA: 409 — "You have already voted on this poll"
    end

    RD-->>API: OK (first vote — key set atomically)

    API->>RD: HINCRBY undi:poll:{pollId}:votes {optionId} 1<br/>(for each selected option)
    RD-->>API: Updated vote count

    API->>PG: INSERT INTO votes<br/>{ id, poll_id, participant_id, value, created_at }
    Note over PG: Async write acceptable — Redis is source for live results<br/>Postgres is source of record for analytics/export

    rect rgb(255, 248, 220)
        Note over PG,API: Error Path — Postgres write failure
        Note over API: Log error; Redis already updated<br/>Retry queue for persistence (eventual consistency)
    end

    PG-->>API: Vote persisted

    API->>KF: PUBLISH poll.results_updated<br/>{ sessionId, pollId, results: { totalVotes, options[] } }

    API-->>PA: 200 OK<br/>{ voteId, pollId, castAt }

    KF->>CN: CONSUME poll.results_updated

    CN->>RD: HGETALL undi:poll:{pollId}:votes<br/>(latest aggregate for broadcast payload)
    RD-->>CN: Current vote tallies

    CN->>WS: FANOUT to all session connections

    WS->>ALL: WS event: poll.results_updated<br/>{ pollId, totalVotes, options: [{ id, voteCount, percentage }] }

    Note over ALL: All participant + audience display screens<br/>animate updated bar chart / results in real-time

    rect rgb(255, 248, 220)
        Note over WS,CN: Error Path — Consumer restart
        Note over KF: Kafka retains event; consumer replays<br/>Max broadcast delay stays under RT-02 (1s) under normal load
    end
```

---

## 5. Cast Vote (Quiz)

**Precondition:** Session `active`. Quiz poll `active` and within time window. Participant registered.
**Postcondition:** Same as Multiple Choice plus `responseTimeMs` recorded server-side; score calculated at poll close (not here).

```mermaid
sequenceDiagram
    autonumber
    participant PA as Participant<br/>(Browser SPA)
    participant API as API<br/>(VoteOnPoll Handler)
    participant RD as Redis<br/>(dedup + timer + aggregates)
    participant PG as Postgres<br/>(votes table)
    participant KF as Kafka<br/>(Event Bus)
    participant CN as RT Consumer<br/>(Fanout Worker)
    participant WS as WebSocket Gateway<br/>(Session Channel)
    participant ALL as All Participants<br/>(Browser SPAs)

    Note over PA: Participant selects answer option on quiz poll<br/>Client displays countdown timer (cosmetic only)

    PA->>API: POST /api/polls/{pollId}/vote<br/>X-Session-Token: {token}<br/>{ value: optionId }

    Note over API: Same pre-validation as Multiple Choice (steps 1–4):<br/>Session active, Poll active, Participant valid, Rate limit

    Note over API: Rule VOTE-QZ-05: Timer guard<br/>Check if now() > activatedAt + (timeLimitSeconds × 1000)

    API->>RD: GET undi:poll:{pollId}:start_time
    RD-->>API: activatedAt (ms)

    rect rgb(255, 248, 220)
        Note over RD,API: Error Path — Timer expired
        Note over API: now() > activatedAt + (timeLimitSeconds × 1000)
        API-->>PA: 409 — "Time has expired for this quiz question"
    end

    Note over API: Rule VOTE-QZ-03: Server computes responseTimeMs<br/>responseTimeMs = now() - activatedAt<br/>(client NEVER provides this value — prevents manipulation)

    Note over API: Rule VOTE-QZ-02: Validate option ID exists in poll

    rect rgb(255, 248, 220)
        Note over API: Error Path — Invalid option
        API-->>PA: 400 — "Invalid option: does not exist on this poll"
    end

    API->>RD: SET undi:poll:{pollId}:voted:{participantId} "1" NX EX 172800

    rect rgb(255, 248, 220)
        Note over RD,API: Error Path — Duplicate vote
        RD-->>API: null (already voted)
        API-->>PA: 409 — "You have already voted on this poll"
    end

    RD-->>API: OK (first vote)

    API->>RD: HINCRBY undi:poll:{pollId}:votes {optionId} 1
    RD-->>API: Updated tally

    Note over API: Rule VOTE-QZ-04: correctAnswerIndices never in response<br/>Score NOT calculated here — deferred to ClosePoll (SCORE-TRIGGER-01)

    API->>PG: INSERT INTO votes<br/>{ id, poll_id, participant_id, value,<br/>response_time_ms (server-computed), created_at }
    PG-->>API: Vote persisted

    API->>KF: PUBLISH poll.results_updated<br/>{ sessionId, pollId, results: { totalVotes, options[] } }
    Note over KF: No correct answers in payload — quiz still active

    API-->>PA: 200 OK<br/>{ voteId, pollId, castAt }
    Note over PA: Client shows "Answer submitted" confirmation<br/>Countdown continues (cosmetic)

    KF->>CN: CONSUME poll.results_updated
    CN->>RD: HGETALL undi:poll:{pollId}:votes
    RD-->>CN: Current tallies
    CN->>WS: FANOUT results_updated to all connections

    WS->>ALL: WS event: poll.results_updated<br/>{ pollId, options: [{ id, voteCount, percentage }] }
    Note over ALL: Results shown (which option is winning)<br/>Correct answers still hidden until poll closes
```

---

## 6. Close Poll

**Precondition:** Poll is `active`. Triggered by presenter command OR quiz timer expiry.
**Postcondition:** Poll is `closed`. Final results broadcast. For quiz: scores calculated, answers revealed, leaderboard updated.

```mermaid
sequenceDiagram
    autonumber
    participant PR as Presenter / Timer<br/>(Manual or Auto)
    participant API as API<br/>(ClosePoll Handler)
    participant PG as Postgres<br/>(polls, votes, quiz_scores)
    participant RD as Redis<br/>(aggregates + leaderboard)
    participant KF as Kafka<br/>(Event Bus)
    participant CN as RT Consumer<br/>(Fanout Worker)
    participant WS as WebSocket Gateway<br/>(Session Channel)
    participant ALL as All Participants<br/>(Browser SPAs)

    Note over PR: Presenter clicks "Close Poll"<br/>OR: Redis keyspace notification fires for<br/>undi:poll:{pollId}:timer key expiry (quiz auto-close)

    PR->>API: POST /api/polls/{pollId}/close<br/>X-Presenter-Id: {uuid}

    Note over API: Rule SES-AUTH-01: Validate presenter identity<br/>Validate poll is active (409 if already closed)<br/>Rule LAUNCH-TIMER-02: Timer is no-op if poll already closed (idempotent)

    rect rgb(255, 248, 220)
        Note over API: Error Paths
        API-->>PR: 403 — "Only the presenter can close polls"
        API-->>PR: 409 — "This poll is not currently active"
    end

    API->>PG: UPDATE polls SET status='closed', closed_at=now()<br/>WHERE id = {pollId}
    API->>PG: UPDATE sessions SET active_poll_id = NULL<br/>WHERE id = {sessionId}

    API->>RD: HSET undi:session:{id}:state active_poll_id ""

    API->>RD: HGETALL undi:poll:{pollId}:votes
    RD-->>API: Final vote tallies (snapshot)

    alt Quiz poll type
        Note over API: Rule SCORE-TRIGGER-01: Calculate scores at close time

        API->>PG: SELECT * FROM votes WHERE poll_id = {pollId}
        PG-->>API: All vote records (with response_time_ms)

        Note over API: For each vote:<br/>score = isCorrect ? floor(1000 * timeRemaining / (timeLimitSeconds × 1000)) : 0<br/>timeRemaining = (timeLimitSeconds × 1000) - responseTimeMs

        API->>PG: UPSERT quiz_scores (batch)<br/>{ participant_id, poll_id, session_id,<br/>points_awarded, cumulative_total, calculated_at }
        PG-->>API: Scores persisted

        API->>RD: ZINCRBY undi:session:{id}:leaderboard<br/>-{points} {participantId} (for each participant)
        RD-->>API: Leaderboard updated

        API->>RD: ZRANGE undi:session:{id}:leaderboard 0 -1 WITHSCORES
        RD-->>API: Ranked leaderboard data

        Note over API: Build quiz-specific events:<br/>- poll.correct_answers_revealed (per-participant personalized scores)<br/>- leaderboard.updated (full ranking)
    end

    API->>KF: PUBLISH poll.closed<br/>{ sessionId, pollId, finalResults }

    alt Quiz type
        API->>KF: PUBLISH poll.correct_answers_revealed<br/>{ sessionId, pollId, correctAnswerIndices }
        API->>KF: PUBLISH leaderboard.updated<br/>{ sessionId, leaderboard[] }
    end

    API-->>PR: 200 OK<br/>{ poll: { id, status: 'closed', closedAt, finalResults } }

    KF->>CN: CONSUME poll.closed, poll.correct_answers_revealed, leaderboard.updated

    CN->>WS: FANOUT poll.closed to all connections

    WS->>ALL: WS event: poll.closed<br/>{ pollId, finalResults: { totalVotes, options[] } }

    alt Quiz type
        CN->>WS: FANOUT poll.correct_answers_revealed (personalized per participant)
        WS->>ALL: WS event: poll.correct_answers_revealed<br/>{ pollId, correctAnswerIndices,<br/>participantScore (individual, personalized) }

        CN->>WS: FANOUT leaderboard.updated
        WS->>ALL: WS event: leaderboard.updated<br/>{ leaderboard: [{ rank, displayName, totalScore }] }
    end

    Note over ALL: Correct answers highlighted on screen<br/>Personal score shown ("You scored 667 pts")<br/>Leaderboard animates on Audience Display

    rect rgb(255, 248, 220)
        Note over PG,API: Error Path — Score calculation failure
        Note over API: Log error; partial scores may exist<br/>Re-trigger score calculation on retry<br/>poll.closed still broadcast (results available even if scores fail)
    end
```

---

## 7. Submit Question (Q&A)

**Precondition:** Session `active`. Q&A enabled. Participant registered with display name.
**Postcondition:** Question persisted. If Open mode → Kafka broadcast to all. If Moderated → routed to presenter approval queue only.

```mermaid
sequenceDiagram
    autonumber
    participant PA as Participant<br/>(Browser SPA)
    participant API as API<br/>(SubmitQuestion Handler)
    participant RD as Redis<br/>(rate limit + session state)
    participant PG as Postgres<br/>(questions table)
    participant KF as Kafka<br/>(Event Bus)
    participant CN as RT Consumer<br/>(Fanout Worker)
    participant WS as WebSocket Gateway<br/>(Session Channel)
    participant ALL as All Participants<br/>(Browser SPAs)
    participant PR as Presenter<br/>(Browser SPA)

    Note over PA: Participant types question and submits

    PA->>API: POST /api/sessions/{id}/questions<br/>X-Session-Token: {token}<br/>{ text: "..." }

    Note over API: Validate session active<br/>Rule MOD-TOGGLE-01: Check qa_enabled in Redis

    API->>RD: HGET undi:session:{id}:state qa_enabled
    RD-->>API: qa_enabled flag

    rect rgb(255, 248, 220)
        Note over RD,API: Error Path — Q&A disabled
        API-->>PA: 409 — "Q&A is currently disabled for this session"
    end

    Note over API: Rate limit check: 1 question per 10 seconds per participantId

    API->>RD: GET rate_limit:question:{participantId}

    rect rgb(255, 248, 220)
        Note over RD,API: Error Path — Rate limit
        API-->>PA: 429 — "Please wait before submitting another question"
    end

    Note over API: Validate text: 1–500 chars<br/>Validate participant has display_name (required for Q&A)

    rect rgb(255, 248, 220)
        Note over API: Error Paths — Validation
        API-->>PA: 400 — "Question text must be between 1 and 500 characters"
        API-->>PA: 400 — "Display name required for Q&A participation"
    end

    API->>RD: HGET undi:session:{id}:state qa_moderation_mode
    RD-->>API: 'open' or 'moderated'

    alt Open mode (status = 'approved' immediately)
        API->>PG: INSERT INTO questions<br/>{ id, session_id, participant_id, text,<br/>author_display_name, status='approved', created_at }
        PG-->>API: Question created

        API->>KF: PUBLISH question.submitted<br/>{ sessionId, question: { id, text, authorDisplayName,<br/>status: 'approved', upvoteCount: 0, isPinned: false } }

        API-->>PA: 201 Created<br/>{ question: { id, text, status: 'approved' } }

        KF->>CN: CONSUME question.submitted
        CN->>WS: FANOUT to all session connections
        WS->>ALL: WS event: question.submitted<br/>{ question data (approved, visible) }
        Note over ALL: Question appears in Q&A feed for all participants

    else Moderated mode (status = 'pending')
        API->>PG: INSERT INTO questions<br/>{ id, session_id, participant_id, text,<br/>author_display_name, status='pending', created_at }
        PG-->>API: Question created

        Note over API: No Kafka broadcast — question is not visible to participants yet

        API-->>PA: 201 Created<br/>{ question: { id, text, status: 'pending' } }
        Note over PA: Participant sees "Question submitted — awaiting approval"

        Note over PR: Presenter's moderation queue is updated<br/>via their existing GET /api/sessions/{id}/questions?status=pending
    end

    rect rgb(255, 248, 220)
        Note over PG,API: Error Path — DB write failure
        API-->>PA: 500 Internal Server Error
        Note over API: Question not created; participant should retry
    end
```

---

## 8. Upvote Question

**Precondition:** Session `active`. Question exists with `approved` or `answered` status.
**Postcondition:** Toggle behavior — upvote added or removed. Redis updated first; Postgres updated; broadcast to all.

```mermaid
sequenceDiagram
    autonumber
    participant PA as Participant<br/>(Browser SPA)
    participant API as API<br/>(ToggleUpvote Handler)
    participant RD as Redis<br/>(rate limit + upvote state)
    participant PG as Postgres<br/>(upvotes + questions)
    participant KF as Kafka<br/>(Event Bus)
    participant CN as RT Consumer<br/>(Fanout Worker)
    participant WS as WebSocket Gateway<br/>(Session Channel)
    participant ALL as All Participants<br/>(Browser SPAs)

    Note over PA: Participant clicks upvote button on a question

    PA->>API: POST /api/questions/{questionId}/upvote<br/>X-Session-Token: {token}

    Note over API: Rule MOD-UPVOTE-03: Session must be active<br/>Rate limit: 1 upvote toggle per second per participantId

    API->>RD: GET rate_limit:upvote:{participantId}

    rect rgb(255, 248, 220)
        Note over RD,API: Error Path — Rate limit
        API-->>PA: 429 — "Please wait before toggling upvote again"
    end

    Note over API: Rule MOD-UPVOTE-02: Question must be participant-visible<br/>(status = 'approved' or 'answered')

    API->>PG: SELECT id, status FROM questions<br/>WHERE id = {questionId} AND session_id = {sessionId}
    PG-->>API: Question (or null)

    rect rgb(255, 248, 220)
        Note over PG,API: Error Path — Question not found or not visible
        API-->>PA: 404 — "Question not found"
        Note over API: Do NOT reveal existence of pending/rejected questions
    end

    Note over API: Rule MOD-UPVOTE-01: Toggle behavior<br/>Check if upvote already exists for (questionId, participantId)

    API->>PG: SELECT id FROM upvotes<br/>WHERE question_id = ? AND participant_id = ?
    PG-->>API: Existing upvote? (null or row)

    alt No existing upvote — ADD upvote
        API->>PG: INSERT INTO upvotes { question_id, participant_id, created_at }
        API->>PG: UPDATE questions SET upvote_count = upvote_count + 1<br/>WHERE id = {questionId}
        PG-->>API: Upvote added
        Note over API: newUpvoteCount = previous + 1
    else Existing upvote — REMOVE upvote
        API->>PG: DELETE FROM upvotes WHERE id = {upvoteId}
        API->>PG: UPDATE questions SET upvote_count = upvote_count - 1<br/>WHERE id = {questionId}
        PG-->>API: Upvote removed
        Note over API: newUpvoteCount = previous - 1
    end

    API->>KF: PUBLISH question.upvote_updated<br/>{ sessionId, questionId, newUpvoteCount }

    API-->>PA: 200 OK<br/>{ questionId, newUpvoteCount, userHasUpvoted: boolean }

    KF->>CN: CONSUME question.upvote_updated

    CN->>WS: FANOUT to all session connections

    WS->>ALL: WS event: question.upvote_updated<br/>{ questionId, newUpvoteCount }

    Note over ALL: Q&A feed re-sorts in real time<br/>Upvote count animates for all viewers

    rect rgb(255, 248, 220)
        Note over PG,API: Error Path — DB write failure (either step)
        Note over API: Upvote inconsistency possible — retry logic should reconcile<br/>upvote_count against upvotes table on next read
    end
```

---

## 9. Reconnect After Drop

**Precondition:** Participant had an active WebSocket connection that dropped. Client has `sessionToken` and `lastEventSequenceNumber`.
**Postcondition:** Missed events replayed in order. Connection restored. Participant rejoins presence set.

```mermaid
sequenceDiagram
    autonumber
    participant PA as Participant<br/>(Browser SPA)
    participant WS as WebSocket Gateway<br/>(Connection Manager)
    participant RD as Redis<br/>(event queue + session state)
    participant PG as Postgres<br/>(participants)
    participant API as API<br/>(Session State Handler)

    Note over PA: Network drop detected<br/>Client auto-reconnect timer starts (Rule RT-04: 30s window)

    PA->>WS: WS CONNECT<br/>{ sessionId, sessionToken, lastSequenceNumber }

    Note over WS: Re-authenticate sessionToken against participant record

    WS->>PG: SELECT id FROM participants<br/>WHERE session_id = ? AND session_token = ?
    PG-->>WS: Participant ID resolved

    rect rgb(255, 248, 220)
        Note over PG,WS: Error Path — Unknown token (session expired or cleared storage)
        WS-->>PA: WS Close: 4001 — "Unknown session token"
        Note over PA: After 30s without reconnect, client prompts<br/>"Rejoin Session" (full re-join flow)
    end

    WS->>RD: SADD undi:session:{id}:participants {participantId}
    Note over WS: Re-add to presence set (may have been removed on drop)

    WS->>RD: LRANGE undi:session:{id}:events 0 -1
    RD-->>WS: Event list (up to 1,000 events, newest first)

    Note over WS: Filter events where sequenceNumber > lastSequenceNumber<br/>Sort ascending (oldest first for replay order)

    WS->>PA: WS Connected (ConnectionRestored)

    loop Replay each missed event in sequence order
        WS->>PA: WS event: {missed event N}<br/>{ sequenceNumber, eventType, payload }
    end

    Note over WS: MissedEventsReplayed domain event recorded<br/>replayedCount = number of events sent

    WS->>RD: HGETALL undi:session:{id}:state
    RD-->>WS: Current session state (status, activePollId, etc.)

    WS->>PA: WS event: connection.restored<br/>{ currentSessionState, missedEventCount }

    Note over PA: UI reconciles to current state<br/>Any partially-displayed polls are refreshed<br/>Quiz countdown resynchronized if poll active

    rect rgb(255, 248, 220)
        Note over WS,RD: Edge Case — Sequence gap too large (>1,000 events)
        Note over WS: Cannot replay fully from event queue<br/>Fall back: send full state snapshot instead
        WS->>API: GET /api/sessions/{id}/state (internal)
        API->>RD: HGETALL session state
        API->>PG: Query current poll, question feed
        API-->>WS: Full current state
        WS->>PA: WS event: state.snapshot<br/>{ full current session state }
    end

    rect rgb(255, 248, 220)
        Note over PA: Fallback — 30s reconnect window exceeded
        PA->>API: POST /api/sessions/{uuid}/join<br/>{ sessionToken (from sessionStorage) }
        Note over API: Rule DUP-04: Known token → reuse participant record<br/>Full re-join flow (sequence diagram 2). UUID is stored from initial join; no joinCode resolution needed on reconnect.
    end
```

---

## 10. End Session

**Precondition:** Session is `active` or `paused`. Presenter owns session.
**Postcondition:** Session `ended`. Any active poll force-closed. All WebSocket connections disconnected. Redis keys left to expire naturally.

```mermaid
sequenceDiagram
    autonumber
    participant PR as Presenter<br/>(Browser SPA)
    participant API as API<br/>(EndSession Handler)
    participant PG as Postgres<br/>(sessions, polls)
    participant RD as Redis<br/>(session state + presence)
    participant KF as Kafka<br/>(Event Bus)
    participant CN as RT Consumer<br/>(Fanout Worker)
    participant WS as WebSocket Gateway<br/>(Session Channel)
    participant ALL as All Participants<br/>(Browser SPAs)

    Note over PR: Presenter clicks "End Session"

    PR->>API: PATCH /api/sessions/{id}/status<br/>X-Presenter-Id: {uuid}<br/>{ action: "end" }

    Note over API: Rule SES-AUTH-01: Validate presenter owns session<br/>Guard: session.status must be 'active' or 'paused'

    rect rgb(255, 248, 220)
        Note over API: Error Paths
        API-->>PR: 403 — "Only the presenter can end this session"
        API-->>PR: 409 — "Session is already ended"
        API-->>PR: 409 — "Session has not been started yet" (draft)
    end

    Note over API: Check for any active poll — force close first (Rule SES-SIDE-EFFECT-01)

    API->>PG: SELECT id, type FROM polls<br/>WHERE session_id = ? AND status = 'active'
    PG-->>API: Active poll (if any)

    alt Active poll exists
        Note over API: Force-close the poll<br/>(same logic as manual ClosePoll — triggers quiz scoring if applicable)
        API->>PG: UPDATE polls SET status='closed', closed_at=now()
        API->>RD: HSET undi:session:{id}:state active_poll_id ""
        Note over API: Quiz score calculation happens here if type = quiz
    end

    API->>PG: UPDATE sessions<br/>SET status='ended', ended_at=now()<br/>WHERE id = {sessionId}

    API->>RD: HSET undi:session:{id}:state status "ended"
    API->>RD: SREM undi:active_sessions {sessionId}
    API->>RD: DEL undi:session:{id}:participants<br/>(presence set — clear immediately)

    Note over API: Flush any pending async vote writes to Postgres

    API->>PG: Flush pending vote batch writes (if any)
    PG-->>API: All data persisted

    API->>KF: PUBLISH session.ended<br/>{ sessionId, endedAt, summary: { participantCount, pollCount } }

    API-->>PR: 200 OK<br/>{ session: { id, status: 'ended', endedAt } }

    KF->>CN: CONSUME session.ended

    CN->>WS: FANOUT session.ended to all connections in channel

    WS->>ALL: WS event: session.ended<br/>{ sessionId, endedAt, message: "Session has ended" }

    Note over ALL: Participant screens show "Session ended" state<br/>No more interaction possible

    WS->>WS: Disconnect all connections for this session channel
    Note over WS: ConnectionDropped events emitted for all connections

    Note over RD: Redis keys for this session left to natural TTL expiry<br/>(no forced deletion — data persists for post-session reads)

    rect rgb(255, 248, 220)
        Note over KF,CN: Error Path — Consumer down during end
        Note over KF: session.ended event durable in Kafka<br/>When consumer recovers, broadcasts session.ended<br/>Participants may stay connected briefly but cannot vote
    end

    Note over PR: Presenter redirected to analytics / export view<br/>EngagementMetrics computation triggered (async)
```

---

## Diagram Notes

### Component Key

| Label | Role |
|-------|------|
| `Presenter (Browser SPA)` | The session owner's browser client |
| `Participant (Browser SPA)` | Audience member browser client |
| `API (Command Handler)` | Application layer, processes commands |
| `Postgres` | Durable source of record (sessions, polls, votes, participants) |
| `Redis` | Hot state layer (dedup, aggregates, presence, event queue) |
| `Kafka` | Async event bus decoupling write path from broadcast |
| `RT Consumer` | Kafka consumer; performs fanout to WebSocket gateway |
| `WebSocket Gateway` | Manages persistent connections and delivers events to browsers |

### Async Boundary

All flows that pass through Kafka are **eventually consistent** — the write returns to the client before all participants receive the broadcast. Target delivery latency: < 1 second (Rule RT-02).

### Error State Convention

All error paths are shown in yellow (`rect rgb(255, 248, 220)`) rectangles and appear after the happy path step they guard against.
