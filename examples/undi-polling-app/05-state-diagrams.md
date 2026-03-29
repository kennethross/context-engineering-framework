# Undi — State Diagrams (Doc 05)

**Module:** Undi — Audience Interaction Platform
**Author:** Flow Designer
**Date:** 2026-03-28
**Version:** 1.0
**Source Documents:** 01-architecture.md, 01b-business-logic.md, 02-data-model.md, 03-api-specification.md

---

## Index

| # | Entity | States |
|---|--------|--------|
| 1 | [Session Lifecycle](#1-session-lifecycle) | Draft → Active ↔ Paused → Ended |
| 2 | [Poll Lifecycle](#2-poll-lifecycle) | Draft → Active → Closed (re-launch from Closed) |
| 3 | [Question Lifecycle](#3-question-lifecycle) | Pending → Approved/Rejected; Approved → Answered/Dismissed; Pinned flag |
| 4 | [Participant Connection](#4-participant-connection) | Disconnected → Connecting → Connected → Reconnecting |
| 5 | [Vote State (per participant per poll)](#5-vote-state-per-participant-per-poll) | MC/Rating/Quiz and Word Cloud variants |

---

## 1. Session Lifecycle

### State Descriptions

| State | Who Can Enter | Participant Access | Presenter Access |
|-------|---------------|-------------------|-----------------|
| `Draft` | Created via POST /api/sessions | Cannot join | Configure, create polls |
| `Active` | Presenter starts or resumes | Join, vote, submit Q&A | Full control |
| `Paused` | Presenter pauses active session | Remain connected, read-only | Resume or end |
| `Ended` | Presenter ends (from Active or Paused) | Connections severed | View analytics, export |

### Diagram

```mermaid
stateDiagram-v2
    [*] --> Draft : CreateSession command\n[presenterId valid UUID]

    Draft --> Active : StartSession command\n[session.status == 'draft']\n[request.presenterId === session.presenterId]\nentry: Set activated_at\nentry: Open WebSocket channel\nentry: Broadcast session.started\nentry: SADD undi:active_sessions\nentry: HSET state.status = active

    Draft --> BLOCKED_DraftToPaused : PauseSession\n[REJECTED]
    BLOCKED_DraftToPaused --> [*] : Error: "Session has not been started yet"

    Draft --> BLOCKED_DraftToEnded : EndSession\n[REJECTED]
    BLOCKED_DraftToEnded --> [*] : Error: "Session has not been started yet"

    Active --> Paused : PauseSession command\n[session.status == 'active']\n[request.presenterId === session.presenterId]\nentry: Freeze vote/question/upvote endpoints\nentry: Broadcast session.paused\nentry: HSET state.status = paused

    Active --> Ended : EndSession command\n[session.status == 'active']\n[request.presenterId === session.presenterId]\nentry: Force-close active poll (if any)\nentry: Set ended_at = now()\nentry: Broadcast session.ended\nentry: Disconnect all WebSocket connections\nentry: SREM undi:active_sessions\nentry: Flush pending vote writes

    Paused --> Active : StartSession command (resume)\n[session.status == 'paused']\n[request.presenterId === session.presenterId]\nentry: Re-enable vote/question/upvote endpoints\nentry: Broadcast session.resumed\nentry: HSET state.status = active

    Paused --> Ended : EndSession command\n[session.status == 'paused']\n[request.presenterId === session.presenterId]\nentry: Same side effects as Active → Ended

    Active --> BLOCKED_ActiveToActive : StartSession\n[REJECTED]
    BLOCKED_ActiveToActive --> [*] : Error: "Session is already active"

    Paused --> BLOCKED_PausedToPaused : PauseSession\n[REJECTED]
    BLOCKED_PausedToPaused --> [*] : Error: "Session is already paused"

    Ended --> BLOCKED_EndedToAny : Any command\n[REJECTED — terminal state]
    BLOCKED_EndedToAny --> [*] : Error: "Session has ended and cannot be restarted"

    Ended --> [*] : Terminal state
```

### Guard Summary

| Transition | Guard Conditions | Error on Violation |
|------------|-----------------|-------------------|
| Any → Active | presenterId === session.presenter_id | 403 Forbidden |
| Draft → Active | status == 'draft' | 409 Conflict |
| Active → Paused | status == 'active' | 409 Conflict |
| Paused → Active | status == 'paused' | 409 Conflict |
| Active/Paused → Ended | status in ('active', 'paused') | 409 Conflict |
| Ended → Any | ALWAYS BLOCKED | 409 Conflict |
| Draft → Paused/Ended | ALWAYS BLOCKED | 409 Conflict |

---

## 2. Poll Lifecycle

### State Descriptions

| State | Visible to Participants | Votes Accepted | Notes |
|-------|------------------------|---------------|-------|
| `Draft` | No | No | Created by presenter; can be configured before launch |
| `Active` | Yes | Yes | Live — at most ONE active poll per session |
| `Closed` | Yes (results shown) | No | Final results available; can be re-launched |

### Key Constraint
**Rule POLL-SINGLE-01:** Only one poll may be `active` in a session at any time. Launching a second poll auto-closes the first (see auto-close transition).

### Diagram

```mermaid
stateDiagram-v2
    [*] --> Draft : CreatePoll command\n[session exists]\n[type, question, options valid]\nentry: Persist to Postgres (status = 'draft')\nentry: No Redis state yet

    Draft --> Active : LaunchPoll command\n[session.status == 'active']\n[poll.status == 'draft']\n[request.presenterId === session.presenterId]\n[no other poll active, OR auto-close executes first]\nentry: UPDATE polls SET status='active', activated_at=now()\nentry: UPDATE sessions SET active_poll_id = pollId\nentry: HSET session:state active_poll_id\nentry: SET poll:start_time (quiz only)\nentry: SET poll:timer EX timeLimitSecs (quiz only)\nentry: Publish poll.launched → fanout to all participants

    Active --> Closed : ClosePoll command (manual)\n[poll.status == 'active']\n[request.presenterId === session.presenterId]\nentry: UPDATE polls SET status='closed', closed_at=now()\nentry: UPDATE sessions SET active_poll_id = NULL\nentry: Calculate quiz scores (quiz type only)\nentry: Publish poll.closed\nentry: Publish poll.correct_answers_revealed (quiz only)\nentry: Publish leaderboard.updated (quiz only)

    Active --> Closed : Quiz timer expiry\n[poll.type == 'quiz']\n[poll:timer key expires in Redis]\n[poll.status == 'active' — idempotent check]\nentry: Same as manual close side effects

    Active --> Closed : LaunchPoll (another poll)\n[auto-close current active poll]\nentry: Same as manual close side effects\nnote: Atomic — close then activate new poll in one transaction

    Closed --> Active : LaunchPoll command (re-launch)\n[session.status == 'active']\n[poll.status == 'closed']\n[request.presenterId === session.presenterId]\nentry: UPDATE polls SET status='active', activated_at=now()\nentry: Vote tallies cleared in Redis on re-launch; Postgres vote records retained as historical archive — LAUNCH-RELAUNCH-01\nentry: Publish poll.launched → fanout

    Draft --> BLOCKED_DraftToClosed : ClosePoll\n[REJECTED]
    BLOCKED_DraftToClosed --> [*] : Error: "Poll must be launched before it can be closed"

    Closed --> BLOCKED_ClosedToDraft : No transition to draft\n[REJECTED]
    BLOCKED_ClosedToDraft --> [*] : Error: "Use re-launch to activate a closed poll"

    note right of Active
        Invariant: Only ONE poll may be
        Active per session at any time.
        LaunchPoll auto-closes any
        currently Active poll first.
    end note

    note right of Closed
        Re-launch is supported (FR-UNDI-014).
        Closed → Active directly.
        Vote tallies cleared in Redis on re-launch; Postgres vote records retained as historical archive — LAUNCH-RELAUNCH-01 (GAP-001 resolved).
    end note
```

### Guard Summary

| Transition | Guard Conditions | Error on Violation |
|------------|-----------------|-------------------|
| Draft → Active | session.status == 'active'; presenter auth; no other poll launching simultaneously | 409 / 403 |
| Active → Closed (manual) | poll.status == 'active'; presenter auth | 409 / 403 |
| Active → Closed (timer) | poll.type == 'quiz'; timer elapsed; idempotent (no-op if already closed) | — |
| Closed → Active (re-launch) | session.status == 'active'; presenter auth | 409 / 403 |
| Any → Active during pause | session.status == 'paused' → BLOCKED | 409 |

---

## 3. Question Lifecycle

### State Descriptions

| State | Visible to Participants | Visible to Presenter | Description |
|-------|------------------------|---------------------|-------------|
| `Pending` | No | Yes (moderation queue) | Submitted in Moderated mode; awaiting decision |
| `Approved` | Yes | Yes (feed) | Visible; accepting upvotes |
| `Rejected` | No | Yes (audit only) | Permanently hidden; terminal state in MVP |
| `Answered` | Yes | Yes | Presenter marked as answered; visual indicator shown |
| `Dismissed` | No | No | Soft-deleted; hidden from all views |

**Pin Note:** `isPinned` is a boolean flag on an `Approved` or `Answered` question, not a separate status. Pin / Unpin toggles this flag.

### Diagram

```mermaid
stateDiagram-v2
    [*] --> Pending : SubmitQuestion (moderated mode)\n[session.status == 'active']\n[qa_enabled == true]\n[qa_moderation_mode == 'moderated']\n[participant has display_name]\nentry: INSERT questions (status='pending')\nentry: No broadcast (not visible to participants)

    [*] --> Approved : SubmitQuestion (open mode)\n[session.status == 'active']\n[qa_enabled == true]\n[qa_moderation_mode == 'open']\n[participant has display_name]\nentry: INSERT questions (status='approved')\nentry: Publish question.submitted → fanout to all

    Pending --> Approved : ModerateQuestion (approve)\n[presenter only]\n[question.status == 'pending']\nentry: UPDATE questions SET status='approved'\nentry: Publish question.approved → fanout to all

    Pending --> Rejected : ModerateQuestion (reject)\n[presenter only]\n[question.status == 'pending']\nentry: UPDATE questions SET status='rejected'\nentry: No broadcast\nnote: Terminal in MVP — GAP-006 (no re-approval)

    Approved --> Answered : ModerateQuestion (mark-answered)\n[presenter only]\n[question.status == 'approved']\nentry: UPDATE questions SET status='answered'\nentry: Publish question.moderation_update → fanout

    Approved --> Dismissed : ModerateQuestion (dismiss)\n[presenter only]\n[question.status == 'approved']\nentry: UPDATE questions SET status='dismissed'\nentry: Publish question.moderation_update → fanout\nentry: Hidden from all participants

    Answered --> Dismissed : ModerateQuestion (dismiss)\n[presenter only]\n[question.status == 'answered']\nentry: UPDATE questions SET status='dismissed'\nentry: Publish question.moderation_update → fanout

    Approved --> Approved : Pin (toggle)\n[presenter only]\n[is_pinned = false → true]\n[Guard: unpin any currently-pinned question first]\n[Rule MOD-PIN-01: one pin at a time]\nentry: UPDATE questions SET is_pinned=true\nentry: Unpin previous (if any)\nentry: Publish question.moderation_update (isPinned=true)

    Approved --> Approved : Unpin (toggle)\n[presenter only]\n[is_pinned = true → false]\nentry: UPDATE questions SET is_pinned=false\nentry: Publish question.moderation_update (isPinned=false)

    Rejected --> [*] : Terminal — no recovery in MVP\nnote: GAP-006 unresolved

    Dismissed --> [*] : Terminal — no recovery

    note right of Pending
        Only exists in Moderated mode.
        In Open mode, questions skip
        Pending and start as Approved.
    end note

    note right of Approved
        isPinned is a flag, not a status.
        A question can be Approved + Pinned.
        Only one question pinned at a time
        per session (ASSUMPTION-004).
    end note
```

### Guard Summary

| Transition | Guard Conditions | Error on Violation |
|------------|-----------------|-------------------|
| Any moderation action | presenter auth (presenterId === session.presenter_id) | 403 |
| Participant upvote | question.status in ('approved', 'answered') | 404 (do not reveal pending/rejected) |
| Upvote | session.status == 'active' | 409 |
| Approve / Reject | question.status == 'pending' | 409 |
| Mark Answered | question.status == 'approved' | 409 |
| Dismiss | question.status in ('approved', 'answered') | 409 |
| Rejected → Any | BLOCKED in MVP | 409 |

---

## 4. Participant Connection

### State Descriptions

| State | Description | Notes |
|-------|-------------|-------|
| `Disconnected` | No connection established or connection fully terminated | Start state and recovery state |
| `Connecting` | HTTP join request in-flight; WebSocket upgrade pending | Transient |
| `Connected` | Active WebSocket connection; receiving events | Normal operating state |
| `Reconnecting` | Connection dropped; client auto-reconnect in progress | 30-second window (Rule RT-04) |
| `FallbackPolling` | WebSocket unavailable; client falling back to HTTP polling | Degraded mode (Rule RT-05) |

### Diagram

```mermaid
stateDiagram-v2
    [*] --> Disconnected : Initial state\n(participant has not joined yet)

    Disconnected --> Connecting : User navigates to join URL\nPOST /api/sessions/{joinCode}/join\n[session.status == 'active']

    Connecting --> Disconnected : Join rejected\n[session not joinable]\n[validation error]\n[unknown session]

    Connecting --> Connected : Join accepted + WS upgrade succeeds\n[participantId issued]\n[sessionToken stored in sessionStorage]\n[ConnectionEstablished event]\nentry: SADD undi:session:{id}:participants\nentry: Deliver current session state snapshot

    Connecting --> FallbackPolling : WebSocket upgrade fails\n[network/proxy blocks WS]\nentry: Client polls GET /api/sessions/{id}/state\nentry: every 5 seconds (Rule RT-05)

    Connected --> Reconnecting : Connection drop\n[network interruption, timeout, server restart]\nentry: Client starts 30-second reconnect timer\nentry: ConnectionDropped event\nentry: SREM undi:session:{id}:participants (on server-side timeout)

    Connected --> Disconnected : Graceful disconnect\n[session.ended event received]\n[OR: user closes tab voluntarily]\nentry: ConnectionDropped event\nentry: SREM undi:session:{id}:participants

    Reconnecting --> Connected : WS reconnect succeeds within 30s\n[presents sessionToken + lastSequenceNumber]\n[ConnectionRestored event]\nentry: SADD undi:session:{id}:participants\nentry: Replay missed events (LRANGE event queue)\nentry: Send current state snapshot

    Reconnecting --> Disconnected : 30-second reconnect window exceeded\n(Rule RT-04)\nentry: Client shows "Rejoin Session" prompt\nentry: User must manually re-join (full join flow)

    Reconnecting --> FallbackPolling : WebSocket unavailable after drop\n[client cannot establish persistent connection]\nentry: HTTP polling every 5 seconds

    FallbackPolling --> Connected : Persistent connection restored\n[WebSocket becomes available again]\nentry: Switch back to WS, replay missed events

    FallbackPolling --> Disconnected : Session ended\n[OR: participant closes tab]

    note right of Connected
        IsActive = true in Connection aggregate.
        LastSequenceReceived updated on each event.
        Presence tracked in Redis:
        undi:session:{id}:participants
    end note

    note right of Reconnecting
        Auto-reconnect window: 30 seconds (RT-04).
        Client holds lastSequenceNumber for replay.
        Server event queue holds up to 1,000 events
        for up to 30 minutes (Redis List TTL).
    end note

    note right of FallbackPolling
        Degraded mode — no push delivery.
        Reads Postgres directly (not Redis hot state).
        No missed-event sequencing in fallback mode.
    end note
```

### Guard Summary

| Transition | Guard Conditions | Error on Violation |
|------------|-----------------|-------------------|
| Disconnected → Connecting | session.status == 'active' | 409 (status-specific messages) |
| Reconnecting → Connected | sessionToken valid; within 30s | 4001 WS Close (unknown token) |
| Any state → Connected | session.status != 'ended' | Session ended → Disconnected |

---

## 5. Vote State (per Participant per Poll)

Two variants are modeled: the standard single-vote model (Multiple Choice, Rating, Quiz) and the multi-submission model (Word Cloud).

### 5A. Standard Vote State (Multiple Choice / Rating / Quiz)

**Invariant:** A participant may cast at most one vote on a Multiple Choice, Rating, or Quiz poll. Once voted, the state is terminal for that poll.

```mermaid
stateDiagram-v2
    [*] --> NotVoted : Poll transitions to Active\n[participant is in session]\nentry: Redis key undi:poll:{id}:voted:{pid} does NOT exist

    NotVoted --> Submitting : Participant submits vote\nPOST /api/polls/{pollId}/vote\n[session.status == 'active']\n[poll.status == 'active']\n[rate limit not exceeded]

    Submitting --> NotVoted : Vote rejected\n[validation failure]\n[400 — invalid option]\n[quiz: 409 — timer expired]

    Submitting --> Voted : Vote accepted\n[Redis SET NX succeeds]\n[Postgres INSERT succeeds]\n[poll.results_updated broadcast]\nentry: undi:poll:{id}:voted:{pid} = "1" (NX EX 172800)\nentry: HINCRBY poll:votes optionId\nentry: INSERT INTO votes

    Voted --> Voted : Poll remains active\n(no action available — already voted)\nnote: Additional vote attempts → 409 "Already voted"

    Voted --> ResultsVisible : Poll closed\n[poll.status == 'closed']\nentry: Final results displayed\nentry: For quiz: participantScore delivered\nentry: Correct answers revealed (quiz)

    ResultsVisible --> [*] : Session ends OR participant disconnects

    note right of NotVoted
        Dedup key does NOT exist in Redis.
        Any page refresh: client checks hasVoted
        from state snapshot on rejoin.
        SessionToken ensures same participantId
        is restored even after page refresh.
    end note

    note right of Voted
        Dedup key EXISTS in Redis (TTL 48h).
        State is permanent for this poll instance.
        If poll is re-launched (closed → active),
        vote tallies cleared in Redis; Postgres vote records retained as historical archive — LAUNCH-RELAUNCH-01 (GAP-001 resolved).
    end note
```

### 5B. Word Cloud Vote State (Multi-Submission)

**Invariant:** A participant may submit up to `config.maxSubmissions` words (1–5). Each submission is independent. The state tracks submission count, not a binary voted/not-voted flag.

```mermaid
stateDiagram-v2
    [*] --> NotSubmitted : Poll transitions to Active (word-cloud type)\n[participant in session]\nentry: Redis undi:poll:{id}:wc_count:{pid} = 0 (or absent)

    NotSubmitted --> Submitting : Participant submits first word\nPOST /api/polls/{pollId}/vote\n[session.status == 'active']\n[poll.status == 'active']

    Submitting --> NotSubmitted : Submission rejected\n[400 — empty / too long]\n[409 — session not active]\n[429 — rate limit]

    Submitting --> Submitted_1 : First word accepted\n[Redis GET wc_count < maxSubmissions]\n[word normalized (lowercase, trimmed)]\n[INCR wc_count → 1]\n[ZINCRBY poll:words word 1]\n[INSERT INTO votes]\nentry: wc_count = 1

    Submitted_1 --> Submitting : Participant submits another word\n[wc_count < maxSubmissions]

    Submitting --> Submitted_N : Nth word accepted\n[Redis GET wc_count < maxSubmissions]\nentry: wc_count = N

    Submitted_N --> Submitting : Participant submits another word\n[wc_count < maxSubmissions]

    Submitted_N --> MaxReached : Attempt when wc_count == maxSubmissions\n[GET wc_count >= maxSubmissions — reject]\nentry: 409 — "Maximum submissions reached"

    MaxReached --> MaxReached : All further submission attempts rejected\n409 on every attempt

    Submitted_1 --> ResultsVisible : Poll closed
    Submitted_N --> ResultsVisible : Poll closed
    MaxReached --> ResultsVisible : Poll closed
    NotSubmitted --> ResultsVisible : Poll closed (participant did not submit)

    ResultsVisible --> [*] : Session ends OR participant disconnects

    note right of Submitted_N
        N ranges from 1 to maxSubmissions (1–5).
        Each submission is a separate vote row in Postgres.
        Redis wc_count enforces the limit at O(1).
        Words are case-normalized before aggregation (VOTE-WC-02).
    end note

    note right of MaxReached
        No more submissions accepted.
        Existing submissions already reflected
        in word cloud display for all participants.
    end note
```

### Vote State Guard Summary

| Check | Rule | Mechanism |
|-------|------|-----------|
| Duplicate vote (MC/Rating/Quiz) | One vote per participant per poll | Redis SET NX — atomic dedup |
| Word cloud submission count | ≤ maxSubmissions | Redis wc_count check before INCR |
| Vote timing (quiz) | now() ≤ activatedAt + (timeLimitSeconds × 1000) | Server-side time check against Redis start_time |
| Poll status | poll.status == 'active' | Redis session state hash |
| Session status | session.status == 'active' | Redis active_sessions set |
| Rate limit | 1 vote/second per participantId | Redis sliding window counter |

---

## Cross-Entity State Dependencies

The following matrix shows how entity states constrain each other:

| Entity | Constrained By | Rule |
|--------|---------------|------|
| Participant can join | Session must be `Active` | BL §7 |
| Poll can be launched | Session must be `Active` | BL §2.2 |
| Vote can be cast | Session `Active` AND Poll `Active` | BL §3.1 |
| Question can be submitted | Session `Active` AND Q&A enabled | BL §5.1 |
| WebSocket connection valid | Session not `Ended` | Architecture §2.4 |
| Quiz score calculated | Poll transitions to `Closed` | BL §4.5 |
| Leaderboard updated | After all quiz scores calculated on `Closed` poll | Architecture §5.4 |

---

## Error and Terminal State Summary

| Entity | Error / Terminal States | Recovery |
|--------|------------------------|---------|
| Session | `Ended` — permanent terminal | No recovery. New session required. |
| Poll | `Closed` — soft terminal (re-launch possible) | Can re-launch to `Active` (FR-UNDI-014) |
| Question | `Rejected`, `Dismissed` — permanent terminal in MVP | No recovery. GAP-006 unresolved. |
| Participant Connection | `Disconnected` (after 30s timeout) | Manual rejoin via join link |
| Vote (MC/Rating/Quiz) | `Voted` — terminal for that poll instance | No vote change. Poll re-launch clears Redis tallies; Postgres vote records are retained — LAUNCH-RELAUNCH-01 (GAP-001 resolved). |
| Word Cloud | `MaxReached` — terminal for that poll instance | No more submissions for this participant |
