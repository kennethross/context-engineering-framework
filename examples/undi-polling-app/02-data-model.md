# Undi — Data Model (Doc 02)

**Module:** Undi — Audience Interaction Platform
**Author:** Data Modeler
**Date:** 2026-03-28
**Version:** 1.0
**Source Documents:** Undi FSD v1.0, 00-requirements-extract.md, 00-module-brief.md

---

## 1. Overview

This document specifies the complete data model for Undi across two persistence layers:

- **PostgreSQL** — durable, source-of-truth storage for all session data with 90-day minimum retention
- **Redis** — ephemeral hot state for live session activity (vote aggregates, active participant lists, quiz timers, event queues)

Data flows from Redis during live sessions into Postgres on persistence events (poll close, session end, periodic flush). Analytics and export always read from Postgres.

---

## 2. Entity Relationship Diagram

```mermaid
erDiagram
    sessions {
        string id PK
        string title
        string description
        string status
        string join_link
        string presenter_id
        json   settings
        date   created_at
        date   ended_at
    }

    polls {
        string id PK
        string session_id FK
        string type
        string question
        string status
        json   config
        date   created_at
    }

    poll_options {
        string id PK
        string poll_id FK
        string text
        number sort_order
    }

    participants {
        string id PK
        string session_id FK
        string display_name
        string session_token
        date   joined_at
    }

    votes {
        string id PK
        string poll_id FK
        string participant_id FK
        string value
        number response_time_ms
        date   created_at
    }

    questions {
        string id PK
        string session_id FK
        string participant_id FK
        string text
        string author_display_name
        string status
        number upvote_count
        boolean is_pinned
        date   created_at
    }

    upvotes {
        string id PK
        string question_id FK
        string participant_id FK
        date   created_at
    }

    quiz_scores {
        string participant_id PK,FK
        string poll_id PK,FK
        string session_id FK
        number points_awarded
        number cumulative_total
    }

    sessions ||--o{ polls : "contains"
    sessions ||--o{ participants : "has"
    sessions ||--o{ questions : "receives"
    polls ||--o{ poll_options : "has"
    polls ||--o{ votes : "collects"
    polls ||--o{ quiz_scores : "produces"
    participants ||--o{ votes : "casts"
    participants ||--o{ questions : "submits"
    participants ||--o{ upvotes : "places"
    participants ||--o{ quiz_scores : "earns"
    questions ||--o{ upvotes : "receives"
```

---

## 3. Table Definitions

### 3.1 `sessions`

Represents a presenter-created interactive event. The central aggregate root for all Undi data.

#### Columns

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `id` | string (UUID v4) | NOT NULL | generated | Primary key. UUID generated at session creation. |
| `title` | string (1–100 chars) | NOT NULL | — | Session title entered by presenter. |
| `description` | string (0–500 chars) | NULL | NULL | Optional description of the session. |
| `status` | string (enum) | NOT NULL | `'draft'` | Session lifecycle state. Values: `draft`, `active`, `paused`, `ended`. |
| `join_link` | string | NOT NULL | generated | Unguessable unique URL path segment used in the participant join URL. Cryptographically random (e.g. 12-character URL-safe token). |
| `presenter_id` | string (UUID) | NOT NULL | — | Browser-generated UUID stored in presenter's localStorage. Identifies session ownership. No FK (no auth table in MVP). |
| `settings` | json (object) | NOT NULL | `'{}'` | Structured session configuration. See JSONB shape below. |
| `created_at` | date (timestamp with timezone) | NOT NULL | `now()` | When the session was created. |
| `ended_at` | date (timestamp with timezone) | NULL | NULL | When the session was ended. NULL until session reaches `ended` status. |

#### JSONB Shape — `settings`

```json
{
  "qa_enabled": true,
  "polls_enabled": true,
  "qa_moderation_mode": "open"
}
```

| Field | Type | Values | Description |
|-------|------|--------|-------------|
| `qa_enabled` | boolean | `true` / `false` | Whether the Q&A feature is active for this session. |
| `polls_enabled` | boolean | `true` / `false` | Whether polls are active for this session. |
| `qa_moderation_mode` | string | `"open"` / `"moderated"` | Open: questions appear immediately. Moderated: questions require presenter approval. |

#### Constraints

| Constraint | Type | Definition |
|------------|------|------------|
| `pk_sessions` | PRIMARY KEY | `id` |
| `uq_sessions_join_link` | UNIQUE | `join_link` — join links must be globally unique |
| `check_sessions_title_length` | CHECK | `length(title) >= 1 AND length(title) <= 100` |
| `check_sessions_status` | CHECK | `status IN ('draft', 'active', 'paused', 'ended')` |
| `check_sessions_ended_at` | CHECK | `ended_at IS NULL OR ended_at >= created_at` |
| `not_null_title` | NOT NULL | `title` |
| `not_null_join_link` | NOT NULL | `join_link` |
| `not_null_presenter_id` | NOT NULL | `presenter_id` |

#### Indexes

| Index | Columns | Type | Rationale |
|-------|---------|------|-----------|
| `pk_sessions` | `id` | B-tree (primary) | Row lookup by ID in all FK joins |
| `idx_sessions_join_link` | `join_link` | B-tree (unique) | Participant join flow: resolve session from URL token — hot path |
| `idx_sessions_presenter_id` | `presenter_id` | B-tree | Presenter dashboard: list all sessions for a given presenter UUID |
| `idx_sessions_status` | `status` | B-tree | Filter active sessions for concurrency monitoring; filter ended sessions for retention cleanup |
| `idx_sessions_presenter_created` | `presenter_id, created_at DESC` | Composite B-tree | Presenter dashboard sort: most recent sessions first — avoids in-memory sort on large presenter histories |

---

### 3.2 `polls`

Represents a single interactive poll within a session. Supports four poll types, each with type-specific configuration stored in `config`.

#### Columns

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `id` | string (UUID v4) | NOT NULL | generated | Primary key. |
| `session_id` | string (UUID) | NOT NULL | — | FK → `sessions.id`. The owning session. |
| `type` | string (enum) | NOT NULL | — | Poll type. Values: `multiple-choice`, `word-cloud`, `rating`, `quiz`. |
| `question` | string (1–300 chars) | NOT NULL | — | The poll question or prompt text shown to participants. |
| `status` | string (enum) | NOT NULL | `'draft'` | Poll lifecycle state. Values: `draft`, `active`, `closed`. |
| `config` | json (object) | NOT NULL | `'{}'` | Type-specific configuration. See JSONB shapes below. |
| `created_at` | date (timestamp with timezone) | NOT NULL | `now()` | When the poll was created. |
| `activated_at` | date (timestamp with timezone) / null | NULL | — | When the poll was launched (transitioned to `active`). Required for quiz scoring: server-side `responseTimeMs = now() - activated_at`. NULL while poll is in `draft` status. |
| `closed_at` | date (timestamp with timezone) / null | NULL | — | When the poll was closed (transitioned to `closed`). NULL while poll is `draft` or `active`. Used for analytics and audit. |

#### JSONB Shape — `config` by poll type

**Multiple Choice**
```json
{
  "allow_multiple_selections": false
}
```

**Word Cloud**
```json
{
  "max_submissions_per_participant": 3,
  "max_word_length": 25
}
```

| Field | Type | Range | Default |
|-------|------|-------|---------|
| `max_submissions_per_participant` | number | 1–5 | 3 |
| `max_word_length` | number | 1–50 | 25 |

**Rating Scale**
```json
{
  "scale_min": 1,
  "scale_max": 5,
  "min_label": "Poor",
  "max_label": "Excellent"
}
```

| Field | Type | Constraint | Description |
|-------|------|------------|-------------|
| `scale_min` | number | — | Minimum value on the scale |
| `scale_max` | number | max - min between 2 and 10 | Maximum value on the scale |
| `min_label` | string | optional | Label for the low end |
| `max_label` | string | optional | Label for the high end |

**Quiz**
```json
{
  "time_limit_seconds": 30,
  "correct_option_indices": [1],
  "options_revealed_at": null
}
```

| Field | Type | Constraint | Description |
|-------|------|------------|-------------|
| `time_limit_seconds` | number | 10–120 | Timer duration. NULL means no time limit. |
| `correct_option_indices` | array of number | min 1 element | Indices into `poll_options` for correct answers. Never sent to client until poll closes. |
| `options_revealed_at` | date / null | NULL until closed | Timestamp when correct answers were revealed. |

> **Security note (NFR-SEC-02):** The `correct_option_indices` field must never be serialized in any API response while the poll is in `active` status. The application layer is responsible for this filtering. A future post-MVP hardening may separate quiz answer storage into a dedicated `quiz_answers` table with stricter row-level permissions.

#### Constraints

| Constraint | Type | Definition |
|------------|------|------------|
| `pk_polls` | PRIMARY KEY | `id` |
| `fk_polls_session` | FOREIGN KEY | `session_id → sessions.id ON DELETE CASCADE` |
| `check_polls_type` | CHECK | `type IN ('multiple-choice', 'word-cloud', 'rating', 'quiz')` |
| `check_polls_status` | CHECK | `status IN ('draft', 'active', 'closed')` |
| `check_polls_question_length` | CHECK | `length(question) >= 1 AND length(question) <= 300` |
| `not_null_session_id` | NOT NULL | `session_id` |
| `not_null_type` | NOT NULL | `type` |

#### Indexes

| Index | Columns | Type | Rationale |
|-------|---------|------|-----------|
| `pk_polls` | `id` | B-tree (primary) | Row lookup |
| `idx_polls_session_id` | `session_id` | B-tree | List all polls for a session (presenter poll list, analytics, export) |
| `idx_polls_session_status` | `session_id, status` | Composite B-tree | Find the currently active poll in a session — called on every vote cast to validate poll state |
| `idx_polls_type` | `type` | B-tree | Filter quiz polls for leaderboard queries and score calculation |

---

### 3.3 `poll_options`

Stores the ordered answer options for multiple-choice and quiz polls. Separating options from the poll row avoids variable-width arrays in the poll table and allows clean vote-by-option-id referencing.

#### Columns

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `id` | string (UUID v4) | NOT NULL | generated | Primary key. |
| `poll_id` | string (UUID) | NOT NULL | — | FK → `polls.id`. The owning poll. |
| `text` | string (1–100 chars) | NOT NULL | — | The option text displayed to participants. |
| `sort_order` | number (integer) | NOT NULL | — | Display order of this option (0-indexed). |

> **Design note:** `poll_options` is not in the original task table list but is essential for normalizing multiple-choice and quiz poll options. The `votes.value` field for these poll types will store the `poll_option.id` (not the option text), ensuring referential stability if option text is ever corrected before launch.

#### Constraints

| Constraint | Type | Definition |
|------------|------|------------|
| `pk_poll_options` | PRIMARY KEY | `id` |
| `fk_poll_options_poll` | FOREIGN KEY | `poll_id → polls.id ON DELETE CASCADE` |
| `uq_poll_option_sort_order` | UNIQUE | `(poll_id, sort_order)` — prevents duplicate sort positions per poll |
| `check_poll_option_text_length` | CHECK | `length(text) >= 1 AND length(text) <= 100` |
| `not_null_poll_id` | NOT NULL | `poll_id` |
| `not_null_sort_order` | NOT NULL | `sort_order` |

#### Indexes

| Index | Columns | Type | Rationale |
|-------|---------|------|-----------|
| `pk_poll_options` | `id` | B-tree (primary) | Row lookup |
| `idx_poll_options_poll_id` | `poll_id` | B-tree | Retrieve all options for a poll in sort order |

---

### 3.4 `participants`

Represents a single browser session joining a Undi session. One participant row per browser-session join event. The `id` (participantId) is the authoritative identity used for duplicate-vote deduplication in Redis.

#### Columns

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `id` | string (UUID v4) | NOT NULL | generated | Primary key. The participant's identity within this session. |
| `session_id` | string (UUID) | NOT NULL | — | FK → `sessions.id`. The session joined. |
| `display_name` | string (1–50 chars) | NULL | NULL | The display name entered by the participant. Required for Q&A. NULL for anonymous poll-only participants. |
| `session_token` | string | NOT NULL | — | Cryptographically random token generated server-side and stored in client `sessionStorage`. Used to re-identify a returning participant as the same `id` (participantId) after page refresh. The deduplication check in Redis uses `participantId`, not this token. |
| `joined_at` | date (timestamp with timezone) | NOT NULL | `now()` | When this participant joined the session. |

#### Constraints

| Constraint | Type | Definition |
|------------|------|------------|
| `pk_participants` | PRIMARY KEY | `id` |
| `fk_participants_session` | FOREIGN KEY | `session_id → sessions.id ON DELETE CASCADE` |
| `uq_participants_session_token` | UNIQUE | `(session_id, session_token)` — one participant record per browser token per session |
| `not_null_session_id` | NOT NULL | `session_id` |
| `not_null_session_token` | NOT NULL | `session_token` |

#### Indexes

| Index | Columns | Type | Rationale |
|-------|---------|------|-----------|
| `pk_participants` | `id` | B-tree (primary) | FK join target from votes, questions, upvotes, quiz_scores |
| `idx_participants_session_id` | `session_id` | B-tree | List all participants in a session (analytics, export, participant count) |
| `idx_participants_session_token` | `session_id, session_token` | Composite B-tree (unique) | Participant re-identification on rejoin: resolve returning participant's `id` (participantId) from their stored token — hot path |

---

### 3.5 `votes`

Records every individual vote cast by a participant. Append-only. The `value` field is polymorphic: its meaning depends on poll type.

#### Columns

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `id` | string (UUID v4) | NOT NULL | generated | Primary key. |
| `poll_id` | string (UUID) | NOT NULL | — | FK → `polls.id`. The poll being voted on. |
| `participant_id` | string (UUID) | NOT NULL | — | FK → `participants.id`. The voter. |
| `value` | string | NOT NULL | — | Polymorphic vote value. Interpretation depends on poll type: `poll_option.id` (multiple-choice/quiz), free text word/phrase (word-cloud), numeric string `"1"`–`"10"` (rating). Stored as string to accommodate all types without a nullable union column pattern. |
| `response_time_ms` | number (integer) | NULL | NULL | Milliseconds from poll launch to vote submission. Populated only for quiz polls; NULL for all others. Used in scoring formula (FR-UNDI-017). |
| `created_at` | date (timestamp with timezone) | NOT NULL | `now()` | When the vote was recorded. |

#### Constraints

| Constraint | Type | Definition |
|------------|------|------------|
| `pk_votes` | PRIMARY KEY | `id` |
| `fk_votes_poll` | FOREIGN KEY | `poll_id → polls.id ON DELETE CASCADE` |
| `fk_votes_participant` | FOREIGN KEY | `participant_id → participants.id ON DELETE CASCADE` |
| `uq_votes_participant_poll` | UNIQUE | `(poll_id, participant_id)` — prevents duplicate votes. **Exception:** this constraint is NOT applied for `word-cloud` polls; uniqueness for word cloud is enforced at the application layer using submission count tracking in Redis. |
| `not_null_poll_id` | NOT NULL | `poll_id` |
| `not_null_participant_id` | NOT NULL | `participant_id` |
| `not_null_value` | NOT NULL | `value` |

> **Design decision on word-cloud uniqueness:** The DB-level unique constraint `(poll_id, participant_id)` cannot be applied universally because word-cloud polls allow up to 5 submissions per participant. Options: (a) drop the unique constraint globally and enforce all duplicate prevention in the application + Redis layer, or (b) retain the constraint and insert one row per word with a compound key `(poll_id, participant_id, submission_number)`. **Recommendation: option (b)** — add a `submission_number` column (nullable, populated only for word-cloud type) and apply a unique constraint on `(poll_id, participant_id, submission_number)`. The tech-lead should resolve this during implementation. For now the constraint definition above reflects the simpler default; word-cloud exception is application-enforced.

#### Indexes

| Index | Columns | Type | Rationale |
|-------|---------|------|-----------|
| `pk_votes` | `id` | B-tree (primary) | Row lookup |
| `idx_votes_poll_id` | `poll_id` | B-tree | Aggregate results for a poll (real-time results, export) — highest frequency query in the system |
| `idx_votes_participant_poll` | `participant_id, poll_id` | Composite B-tree | Duplicate vote check on submission; also used for per-participant vote history export |
| `idx_votes_poll_created_at` | `poll_id, created_at` | Composite B-tree | Time-series analysis per poll (analytics, response speed distribution for quiz scoring) |

---

### 3.6 `questions`

Represents a question submitted by a participant to the session Q&A. Supports full question lifecycle including moderation, upvoting, pinning, and answering.

> **Build plan note:** This table is defined now but implemented in Plan 2 (Q&A feature build). The schema is stable for FK reference; application logic is deferred.

#### Columns

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `id` | string (UUID v4) | NOT NULL | generated | Primary key. |
| `session_id` | string (UUID) | NOT NULL | — | FK → `sessions.id`. The session this question belongs to. |
| `participant_id` | string (UUID) | NOT NULL | — | FK → `participants.id`. The submitting participant. |
| `text` | string (1–500 chars) | NOT NULL | — | The question text. |
| `author_display_name` | string | NOT NULL | — | Snapshot of the participant's display name at submission time. Denormalized to preserve authorship if `participants.display_name` changes. |
| `status` | string (enum) | NOT NULL | `'pending'` | Question lifecycle state. Values: `pending`, `approved`, `rejected`, `answered`, `dismissed`. |
| `upvote_count` | number (integer) | NOT NULL | `0` | Cached count of upvotes. Authoritative count is derived from `upvotes` table; this field is a write-through cache updated on every upvote toggle. Enables sort-by-popularity without a COUNT join. |
| `is_pinned` | boolean | NOT NULL | `false` | Whether the presenter has pinned this question to the top of the feed. |
| `created_at` | date (timestamp with timezone) | NOT NULL | `now()` | When the question was submitted. |

#### Status Transitions

```
pending → approved   (presenter approves)
pending → rejected   (presenter rejects)
approved → answered  (presenter marks answered)
approved → dismissed (presenter dismisses)
approved → pinned    (not a status — is_pinned flag)
```

#### Constraints

| Constraint | Type | Definition |
|------------|------|------------|
| `pk_questions` | PRIMARY KEY | `id` |
| `fk_questions_session` | FOREIGN KEY | `session_id → sessions.id ON DELETE CASCADE` |
| `fk_questions_participant` | FOREIGN KEY | `participant_id → participants.id ON DELETE CASCADE` |
| `check_questions_status` | CHECK | `status IN ('pending', 'approved', 'rejected', 'answered', 'dismissed')` |
| `check_questions_upvote_count` | CHECK | `upvote_count >= 0` |
| `check_questions_text_length` | CHECK | `length(text) >= 1 AND length(text) <= 500` |
| `not_null_author_display_name` | NOT NULL | `author_display_name` |

#### Indexes

| Index | Columns | Type | Rationale |
|-------|---------|------|-----------|
| `pk_questions` | `id` | B-tree (primary) | Row lookup |
| `idx_questions_session_id` | `session_id` | B-tree | List all questions for a session (Q&A feed, export) |
| `idx_questions_session_status` | `session_id, status` | Composite B-tree | Fetch moderation queue (pending); fetch visible feed (approved, answered) — separate query patterns |
| `idx_questions_session_pinned_upvotes` | `session_id, is_pinned DESC, upvote_count DESC` | Composite B-tree | Q&A feed sort order: pinned first, then by popularity — avoids in-memory sort for large Q&A sessions |
| `idx_questions_participant_id` | `participant_id` | B-tree | Per-participant question history for export |

---

### 3.7 `upvotes`

Records individual upvote events. One row per participant per question (toggle creates/deletes this row). The `questions.upvote_count` is maintained as a write-through cache against this table.

> **Build plan note:** Implemented in Plan 2 alongside `questions`.

#### Columns

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `id` | string (UUID v4) | NOT NULL | generated | Primary key. |
| `question_id` | string (UUID) | NOT NULL | — | FK → `questions.id`. The question being upvoted. |
| `participant_id` | string (UUID) | NOT NULL | — | FK → `participants.id`. The participant upvoting. |
| `created_at` | date (timestamp with timezone) | NOT NULL | `now()` | When the upvote was placed. |

#### Constraints

| Constraint | Type | Definition |
|------------|------|------------|
| `pk_upvotes` | PRIMARY KEY | `id` |
| `fk_upvotes_question` | FOREIGN KEY | `question_id → questions.id ON DELETE CASCADE` |
| `fk_upvotes_participant` | FOREIGN KEY | `participant_id → participants.id ON DELETE CASCADE` |
| `uq_upvotes_question_participant` | UNIQUE | `(question_id, participant_id)` — enforces one upvote per participant per question at the database level |

#### Indexes

| Index | Columns | Type | Rationale |
|-------|---------|------|-----------|
| `pk_upvotes` | `id` | B-tree (primary) | Row lookup |
| `idx_upvotes_question_participant` | `question_id, participant_id` | Composite B-tree (unique) | Upvote toggle check: has this participant already upvoted this question — called on every upvote action |
| `idx_upvotes_question_id` | `question_id` | B-tree | Count upvotes per question for reconciliation (upvote_count cache repair) |

---

### 3.8 `quiz_scores`

Stores per-participant, per-quiz-poll scoring results. Also maintains the `cumulative_total` which aggregates all quiz scores across the session for leaderboard ranking. The table is upserted (not inserted) on each quiz poll close.

> **Build plan note:** Defined now; consumed in Plan 1 (quiz feature) for leaderboard (FR-UNDI-017, FR-UNDI-018).

#### Columns

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `participant_id` | string (UUID) | NOT NULL | — | FK → `participants.id`. The participant who earned the score. Part of composite PK. |
| `poll_id` | string (UUID) | NOT NULL | — | FK → `polls.id`. The quiz poll this score is for. Part of composite PK. |
| `session_id` | string (UUID) | NOT NULL | — | FK → `sessions.id`. Denormalized from poll for efficient leaderboard queries without joining through polls. |
| `points_awarded` | number (integer) | NOT NULL | — | Points scored for this specific quiz poll. Range: 0–1000. Formula: `correct ? floor(1000 * time_remaining_ms / time_limit_ms) : 0`. Note: stored as seconds in `polls.config.time_limit_seconds`; convert to ms for scoring: `timeLimitMs = timeLimitSeconds * 1000`. |
| `cumulative_total` | number (integer) | NOT NULL | `0` | Running sum of `points_awarded` across all quiz polls in the session for this participant. Updated on every quiz poll close. |
| `calculated_at` | date (timestamp with timezone) | NOT NULL | `now()` | When this score row was calculated (poll close time). Used for audit and tie-breaking (SCORE-CUM-02). |

#### Constraints

| Constraint | Type | Definition |
|------------|------|------------|
| `pk_quiz_scores` | PRIMARY KEY | `(participant_id, poll_id)` |
| `fk_quiz_scores_participant` | FOREIGN KEY | `participant_id → participants.id ON DELETE CASCADE` |
| `fk_quiz_scores_poll` | FOREIGN KEY | `poll_id → polls.id ON DELETE CASCADE` |
| `fk_quiz_scores_session` | FOREIGN KEY | `session_id → sessions.id ON DELETE CASCADE` |
| `check_quiz_scores_points` | CHECK | `points_awarded >= 0 AND points_awarded <= 1000` |
| `check_quiz_scores_cumulative` | CHECK | `cumulative_total >= 0` |

#### Indexes

| Index | Columns | Type | Rationale |
|-------|---------|------|-----------|
| `pk_quiz_scores` | `(participant_id, poll_id)` | B-tree (primary) | Upsert lookup: does a score row exist for this participant × poll combination |
| `idx_quiz_scores_session_leaderboard` | `session_id, cumulative_total DESC` | Composite B-tree | Leaderboard query: rank all participants in a session by cumulative score — the critical query for FR-UNDI-018 |
| `idx_quiz_scores_poll_id` | `poll_id` | B-tree | Retrieve all scores for a specific quiz poll (per-poll analytics, export) |

---

## 4. Redis Data Structures

Redis serves as the hot-state layer for all live session activity. It is not the source of truth — Postgres is. Redis data is used for sub-second response requirements and is periodically or event-triggered flushed to Postgres.

### 4.1 Active Session Registry

**Key:** `undi:active_sessions`
**Type:** Set
**TTL:** None (managed by session lifecycle)
**Content:** Set of session IDs currently in `active` or `paused` status.
**Purpose:** Rapid check of whether a session is live without querying Postgres. Used on participant join and vote validation.

---

### 4.2 Session State (Hot Copy)

**Key:** `undi:session:{sessionId}:state`
**Type:** Hash
**TTL:** 24 hours from last write (sessions are expected to complete within a day)
**Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `status` | string | Current session status (`active`, `paused`, `ended`) |
| `active_poll_id` | string | ID of the currently active poll; empty string if none |
| `presenter_id` | string | Presenter UUID — used for fast authorization checks without DB hit |
| `qa_moderation_mode` | string | `open` or `moderated` |
| `qa_enabled` | string | `"1"` or `"0"` |
| `polls_enabled` | string | `"1"` or `"0"` |

**Purpose:** Eliminates Postgres reads for the hot path of every incoming vote and WebSocket event. Synchronized from Postgres on session start; written back to Postgres on any settings change.

---

### 4.3 Poll Vote Aggregates

**Key:** `undi:poll:{pollId}:votes`
**Type:** Hash
**TTL:** 48 hours from poll creation
**Fields (multiple-choice / quiz):**
```
option_id_1 → "42"    (count of votes for this option)
option_id_2 → "18"
option_id_3 → "7"
```

**Key (word-cloud):** `undi:poll:{pollId}:words`
**Type:** Sorted Set
**TTL:** 48 hours
**Members:** Lowercase normalized word/phrase strings
**Score:** Submission count (ZINCRBY on each submission)
**Purpose:** Real-time frequency ranking for word cloud display without DB aggregation.

**Key (rating):** `undi:poll:{pollId}:ratings`
**Type:** Hash
**Fields:**
```
"1" → "5"     (count of participants who rated 1)
"2" → "12"
"3" → "34"
"4" → "28"
"5" → "9"
total_sum → "332"    (running sum for average calculation)
total_count → "88"   (total votes cast)
```

**Purpose:** Enables instant average calculation (`total_sum / total_count`) and histogram display without Postgres aggregation.

---

### 4.4 Participant Presence

**Key:** `undi:session:{sessionId}:participants`
**Type:** Set
**TTL:** 6 hours (covers full session duration with margin)
**Content:** Set of `participantId` strings currently connected.
**Purpose:** Live participant count for presenter dashboard; disconnect detection. Membership added on WebSocket connect, removed on disconnect.

---

### 4.5 Vote Deduplication

**Key:** `undi:poll:{pollId}:voted:{participantId}`
**Type:** String (flag)
**TTL:** 48 hours
**Value:** `"1"`
**Purpose:** O(1) duplicate vote check before hitting Postgres. Checked before recording any vote. Set atomically with the vote write. Eliminates race-condition duplicate votes under high concurrency.

**Key (word-cloud submission count):** `undi:poll:{pollId}:wc_count:{participantId}`
**Type:** String (integer)
**TTL:** 48 hours
**Value:** Current submission count for this participant on this word-cloud poll
**Purpose:** Enforce `max_submissions_per_participant` limit in Redis before writing to Postgres.

---

### 4.6 Quiz Timer

**Key:** `undi:poll:{pollId}:start_time`
**Type:** String (Unix timestamp milliseconds)
**TTL:** Poll time limit + 60 seconds buffer
**Value:** Millisecond timestamp when the quiz poll was launched.
**Purpose:** Compute `response_time_ms = current_time - start_time` on vote receipt for scoring. Server-side authoritative timer prevents client-side manipulation.

**Key:** `undi:poll:{pollId}:timer`
**Type:** String (expiry key — used as timer trigger)
**TTL:** Exactly `time_limit_seconds` from poll launch
**Value:** Poll ID
**Purpose:** Key expiry event triggers auto-close of the quiz poll when timer expires. Requires Redis keyspace notifications enabled.

---

### 4.7 Quiz Leaderboard (Live)

**Key:** `undi:session:{sessionId}:leaderboard`
**Type:** Sorted Set
**TTL:** 24 hours
**Members:** `participantId` strings
**Score:** Negative cumulative quiz score (negated to get descending rank via ZRANGE ... WITHSCORES)
**Purpose:** O(log N) leaderboard update on each quiz poll close; O(N log N) full leaderboard read. Updated atomically via `ZINCRBY` when `quiz_scores` is written. Sync'd to Postgres `quiz_scores.cumulative_total` on each poll close.

---

### 4.8 WebSocket Event Queue (Missed Events)

**Key:** `undi:session:{sessionId}:events`
**Type:** List (LPUSH / LRANGE)
**TTL:** 30 minutes
**Content:** Serialized event payloads (JSON strings) in chronological order (most recent at head).
**Max length:** 1,000 events (trimmed with LTRIM on push)
**Purpose:** Supports auto-reconnect with missed-event replay (NFR-AVAIL-03, FR-UNDI-008 reconnect behavior). On reconnect, client provides last received event sequence number; server replays events since that point from this list.

---

## 5. Data Lifecycle

### 5.1 Session Start

```
Presenter clicks "Start"
  → Postgres: UPDATE sessions SET status = 'active'
  → Redis: HSET undi:session:{id}:state status active
  → Redis: SADD undi:active_sessions {sessionId}
  → WebSocket: broadcast session_started event to all connected clients
```

### 5.2 Poll Launch

```
Presenter launches poll
  → Postgres: UPDATE polls SET status = 'active' (previous active poll → 'closed')
  → Redis: HSET undi:session:{id}:state active_poll_id {pollId}
  → Redis: SET undi:poll:{pollId}:start_time {timestamp_ms}
  → Redis (quiz only): SET undi:poll:{pollId}:timer {pollId} EX {time_limit_seconds}
  → WebSocket: broadcast poll_launched event with poll data (no correct answers)
```

### 5.3 Vote Cast

```
Participant submits vote
  → Redis: GET undi:poll:{pollId}:voted:{participantId}  [duplicate check]
  → If exists: reject with "already voted"
  → If not exists:
      → Redis: HINCRBY undi:poll:{pollId}:votes {option_id} 1  [update aggregate]
      → Redis: SET undi:poll:{pollId}:voted:{participantId} 1 EX 172800
      → Postgres: INSERT INTO votes (async, via write queue)
      → WebSocket: broadcast poll_results_updated event with new aggregate counts
```

### 5.4 Quiz Poll Close (Timer Expiry or Manual)

```
Timer key expires (or presenter manually closes)
  → Redis keyspace notification triggers close handler
  → Redis: HGETALL undi:poll:{pollId}:votes  [final vote snapshot]
  → For each participant vote:
      → Calculate points_awarded
      → ZINCRBY undi:session:{sessionId}:leaderboard -{points} {participantId}
  → Postgres: UPDATE polls SET status = 'closed'
  → Postgres: INSERT INTO quiz_scores (batch upsert all participants)
  → WebSocket: broadcast poll_closed event with correct answers + leaderboard
```

### 5.5 Session End

```
Presenter ends session
  → Postgres: UPDATE sessions SET status = 'ended', ended_at = now()
  → Redis: SREM undi:active_sessions {sessionId}
  → Redis: HSET undi:session:{id}:state status ended
  → Flush any pending vote writes to Postgres
  → WebSocket: broadcast session_ended to all participants (triggers disconnect)
  → Redis keys: allow natural TTL expiry (no forced deletion; data will expire)
```

### 5.6 Participant Reconnect

```
Participant WebSocket reconnects (auto-reconnect)
  → Client sends: session_token + last_event_sequence_number
  → Server: LRANGE undi:session:{sessionId}:events 0 -1  [retrieve event queue]
  → Filter events since last_event_sequence_number
  → Send missed events in order
  → Re-add participant to presence set
  → Send current session state from Redis hash
```

---

## 6. Retention Policy

### 6.1 Minimum Retention

All session data (sessions, polls, poll_options, participants, votes, questions, upvotes, quiz_scores) must be retained for a minimum of **90 days** from `sessions.ended_at` (NFR-SCALE-04).

### 6.2 Retention Implementation

A scheduled cleanup job runs nightly and permanently deletes sessions where:

```
sessions.ended_at < now() - INTERVAL '90 days'
AND sessions.status = 'ended'
```

Cascade deletes via FK relationships will automatically remove associated polls, poll_options, participants, votes, questions, upvotes, and quiz_scores.

Sessions with `status != 'ended'` (draft, active, paused) are never subject to retention deletion regardless of age — a human intervention is required to end or clean up abandoned sessions.

### 6.3 Draft Session Cleanup (Advisory)

Abandoned draft sessions (status = `draft`, never started, older than 30 days) may be cleaned up on a separate, more aggressive schedule. This is not a hard requirement from the FSD but is a platform hygiene recommendation. The tech-lead should decide the threshold and whether to use soft-delete or hard-delete for draft cleanup.

### 6.4 Redis TTL Summary

| Key Pattern | TTL | Rationale |
|-------------|-----|-----------|
| `undi:session:{id}:state` | 24 hours | Sessions complete within a day in normal use |
| `undi:poll:{pollId}:votes` | 48 hours | Covers session duration + post-session analytics window |
| `undi:poll:{pollId}:words` | 48 hours | As above |
| `undi:poll:{pollId}:ratings` | 48 hours | As above |
| `undi:session:{id}:participants` | 6 hours | Presence list only needed during live session |
| `undi:poll:{pollId}:voted:{participantId}` | 48 hours | Prevents duplicate votes after reconnect |
| `undi:poll:{pollId}:wc_count:{participantId}` | 48 hours | Submission count enforcement |
| `undi:poll:{pollId}:start_time` | 72 hours | Buffer past poll lifecycle |
| `undi:poll:{pollId}:timer` | time_limit_seconds | Exact quiz timer; expiry event triggers close |
| `undi:session:{id}:leaderboard` | 24 hours | Covers session and immediate post-session view |
| `undi:session:{id}:events` | 30 minutes | Reconnect window; older events stale |

---

## 7. Analytics Read Model

### Session Analytics (computed, not stored)

The `GET /sessions/:id/analytics` endpoint computes metrics on-the-fly from existing tables:

- **Total participants:** `COUNT` from `participants` WHERE `session_id`
- **Peak participants:** `MAX` from Redis session participant tracking (or approximate from participant join timestamps)
- **Per-poll participation:** `COUNT votes / COUNT participants` for each poll
- **Q&A metrics:** `COUNT questions`, `SUM upvotes`, `AVG upvotes` per question
- **Quiz metrics:** `AVG score`, score distribution from `quiz_scores`

No additional table needed for MVP. Post-MVP: consider a `session_analytics` materialized view for performance.

---

## 8. Migration Strategy Notes

> Migration execution is owned by Dr. Elena Vasquez (`/migration-mapper`). Notes here are for planning context only.

### 7.1 Schema Creation Order

Tables must be created in dependency order (FK references must exist before referencing tables):

```
1. sessions
2. polls              (FK → sessions)
3. poll_options       (FK → polls)
4. participants       (FK → sessions)
5. votes              (FK → polls, participants)
6. questions          (FK → sessions, participants)       — Plan 2
7. upvotes            (FK → questions, participants)      — Plan 2
8. quiz_scores        (FK → participants, polls, sessions)
```

### 7.2 No Legacy Data

Undi is a greenfield module with no existing data to migrate. All tables are created fresh. Migration is schema-only (DDL), no data transformation required.

### 7.3 Plan 1 / Plan 2 Split

| Plan | Tables Created | Tables Deferred |
|------|---------------|-----------------|
| Plan 1 (MVP Core) | `sessions`, `polls`, `poll_options`, `participants`, `votes`, `quiz_scores` | `questions`, `upvotes` |
| Plan 2 (Q&A Feature) | `questions`, `upvotes` | — |

`questions` and `upvotes` tables should still be included in Plan 1 migration scripts as empty table definitions (DDL only, no application code) to avoid schema drift between plans and to allow FK constraints to be defined cleanly.

### 7.4 Index Creation Strategy

For the initial launch with zero data, all indexes are created inline with table creation (`CREATE INDEX` in the migration). For any future index additions on a live table with large data volumes, indexes must be created with `CREATE INDEX CONCURRENTLY` to avoid table locks.

### 7.5 Word Cloud Vote Uniqueness Resolution

Before Plan 1 migration runs, the tech-lead must decide:

- **Option A:** Add `submission_number` column to `votes` with a unique constraint on `(poll_id, participant_id, submission_number)`. Cleanest DB-level enforcement.
- **Option B:** Drop the `(poll_id, participant_id)` unique constraint entirely and enforce all duplicate prevention in Redis + application layer.

This decision must be recorded in the implementation spec before `votes` table migration is authored.

---

## 9. Open Design Questions

| ID | Question | Impact | Owner |
|----|----------|--------|-------|
| DM-OQ-1 | Word-cloud vote uniqueness: Option A (`submission_number` column) or Option B (application-layer only)? | Affects `votes` table schema and constraint | Tech-lead |
| DM-OQ-2 | Should `correct_option_indices` move to a separate `quiz_answers` table for stricter row-level access control? | Security hardening, schema complexity | Tech-lead + Security review |
| DM-OQ-3 | Is 24-hour Redis TTL for session state sufficient for edge cases (e.g. overnight paused sessions)? | Risk of Redis cache miss requiring Postgres fallback | Infrastructure |
| DM-OQ-4 | Should `presenter_id` (bare UUID, no FK) have an indexed lookup table for multi-session ownership in post-MVP? | Affects schema evolution when auth is added | Product/Tech-lead |
| DM-OQ-5 | Are Redis keyspace notification events reliable enough for quiz timer in a clustered Redis setup? | Affects quiz auto-close reliability under scale | Infrastructure |

---

*Document produced by Data Modeler*
*Next step: Hand off for migration planning and concrete type mapping.*
