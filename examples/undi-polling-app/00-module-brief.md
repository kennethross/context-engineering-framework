# Undi — Module Brief (Doc 00)

**Module:** Undi — Audience Interaction Platform
**Author:** Product Analyst
**Date:** 2026-03-28
**Version:** 1.0
**Source FSD:** Undi FSD v1.0

---

## 1. Module Overview

Undi (Malay: "to vote") is a real-time audience interaction platform that enables presenters to engage audiences through live Q&A sessions and interactive polls during meetings, conferences, classrooms, or any event requiring audience participation. Presenters create sessions with a unique shareable link, then orchestrate polls and Q&A while participants join from any browser and interact in real-time. Results are visible to everyone simultaneously, animated live as responses come in, with support for projector display, quiz leaderboards, and post-session CSV export.

---

## 2. Problem Statement

Traditional presentations are one-way: the audience listens but cannot easily signal confusion, cast preferences, or surface popular questions. Existing solutions (Slido, Mentimeter, Kahoot) are third-party SaaS tools with licensing friction. Undi solves this by providing a self-hosted, lightweight audience engagement platform with:

- No mandatory authentication barrier for participants (join by link)
- Multiple interaction modes (Q&A, polls, quiz/gamification) in a single session
- A projector-ready audience display usable without additional hardware
- Post-session data owned by the presenter and exportable as CSV

---

## 3. Target Users

| Role | Description | MVP Status |
|------|-------------|------------|
| Presenter | Creates and controls sessions; manages polls, Q&A, and the audience display; reviews analytics | In scope |
| Participant | Joins via a shared link; votes on polls, submits and upvotes questions | In scope |
| Admin | Manages platform settings, user accounts, system health | Post-MVP |

Key participant characteristic: minimal technical skill required — any modern browser with JavaScript enabled is sufficient. Participants are anonymous for polls; display name is required only for Q&A.

---

## 4. Key Capabilities

### 4.1 Session Management
Create, configure, start, pause, and end sessions. Each session gets a unique unguessable join link. Sessions have a lifecycle: Draft → Active → Paused → Ended. Presenter identity is browser-local (UUID in localStorage) for MVP; proper auth is deferred.

### 4.2 Live Q&A
Participants submit questions tagged with their display name. Other participants upvote questions (toggle behavior, one per question). The presenter can operate in open mode (questions immediately visible) or moderated mode (questions require approval before appearing). Presenter actions include: approve, reject, pin, mark answered, dismiss.

### 4.3 Interactive Polls
Four poll types:
- **Multiple Choice** — 2–8 options, single or multi-select, anonymous voting
- **Word Cloud** — free-text submissions, visualized by frequency; configurable max submissions per participant (1–5, default 3)
- **Rating Scale** — configurable numeric range (2–10 span), shows distribution + average
- **Quiz** — correct answers + optional timer (10–120s); scores based on correctness and response speed

One poll can be active at a time per session. Launching a new poll auto-closes the previous one.

### 4.4 Quiz / Leaderboard
Quiz polls score participants on correctness and speed: `floor(1000 × timeRemaining / timeLimit)` for correct answers, 0 for incorrect. A cumulative leaderboard ranks all participants across all quiz polls in the session, breaking ties by earliest submission.

### 4.5 Audience Display
A full-screen, projector-optimized view under presenter control. Modes: animated poll results (bar charts, word clouds, rating distributions), live Q&A feed, leaderboard, or join instructions with session link and QR code. Updates animate in real-time as events arrive.

### 4.6 Presenter Dashboard
Presenter dashboard listing all their sessions (status, participant count, poll count, question count) with filter and sort. Per-session analytics (participation rate, engagement metrics, quiz score distributions) available after session ends. CSV export for polls, questions, quiz results, and participant data.

> **Terminology note:** "Presenter Dashboard" here refers to the session management and analytics features covered by FR-UNDI-020 through FR-UNDI-022 — these are MVP Must Have requirements. This is distinct from the "Platform Admin Panel" (user account management, system health monitoring) which is a post-MVP capability assigned to the Admin role in Section 3.

---

## 5. Success Criteria

| Criterion | Measurement |
|-----------|-------------|
| Real-time delivery | All session events reach connected participants within 1 second |
| Poll result latency | Visual update within 500ms of a vote |
| Session join time | Participant sees active session within 3 seconds of opening the link |
| Duplicate vote prevention | No participant can vote twice on the same non-word-cloud poll, including after page refresh |
| Data integrity | All session data retained for 90 days minimum; CSV export contains raw (non-aggregated) data |
| Scale | 5,000 concurrent participants per session; 50 concurrent active sessions |
| Uptime | 99.5% in production; graceful fallback to 5-second polling if WebSocket fails |
| Moderation correctness | Questions in moderated mode are never visible to participants until explicitly approved |

---

## 6. Scope Boundaries

### In Scope (MVP)
- Session lifecycle management (create, start, pause, end)
- Four poll types: multiple choice, word cloud, rating scale, quiz
- Live Q&A with open and moderated modes
- Upvoting, pinning, answering, dismissing questions
- Quiz scoring and cumulative leaderboard
- Full-screen audience display (projector view)
- Presenter dashboard and per-session analytics
- CSV export of all session data
- Real-time delivery via persistent connection with auto-reconnect and missed-event queuing
- Duplicate vote prevention using browser-session token
- Anonymous participation for polls; display-name participation for Q&A
- Responsive design for desktop and mobile browsers

### Explicitly Out of Scope (MVP)
- Video/audio streaming or screen sharing
- Chat or messaging between participants
- Payment processing or subscription management
- Native mobile applications
- Third-party integrations (Slack, Teams, Zoom, calendar systems, SSO)
- Presenter authentication (replaced by browser UUID in MVP)
- Co-presenter support
- Recurring or scheduled sessions
- PDF report generation (CSV only)
- Word cloud profanity filtering
- Platform Admin Panel (user account management, system health monitoring — post-MVP; see Admin role in Section 3)

---

## 7. User Stories

### Presenter Stories

| ID | As a Presenter I want to... | So that... |
|----|----------------------------|------------|
| US-P-01 | Create a session with a unique join link | I can invite my audience without requiring them to register |
| US-P-02 | Configure Q&A moderation before going live | I can prevent off-topic or inappropriate questions from appearing |
| US-P-03 | Launch a multiple choice poll mid-session | I can quickly gauge audience opinion on a topic |
| US-P-04 | Create a word cloud prompt | I can visually surface the most common themes from free-text responses |
| US-P-05 | Run a timed quiz with scoring | I can gamify the session and engage the audience competitively |
| US-P-06 | Show the leaderboard on the projector display | I can reward top quiz performers and build excitement |
| US-P-07 | Approve or reject questions from the moderation queue | I can keep the Q&A focused and appropriate |
| US-P-08 | Pin the most important question to the top of the feed | I can direct group attention to the question I am about to answer |
| US-P-09 | View per-session analytics after the session ends | I can measure engagement and improve future presentations |
| US-P-10 | Export all session data as CSV | I can share results with stakeholders or analyze them in spreadsheet tools |

### Participant Stories

| ID | As a Participant I want to... | So that... |
|----|------------------------------|------------|
| US-PP-01 | Join a session by clicking a link without registering | I can participate immediately without friction |
| US-PP-02 | Vote on an active poll and see live results | I can see how my answer compares to the group instantly |
| US-PP-03 | Submit a question with my display name | I can ask the presenter something relevant |
| US-PP-04 | Upvote questions from other participants | I can surface questions I also want answered |
| US-PP-05 | Submit words to a word cloud prompt | I can contribute to a visual brainstorm |
| US-PP-06 | Answer a timed quiz question and see my score | I can compete with others and see where I stand on the leaderboard |
| US-PP-07 | See current session state immediately after joining mid-session | I do not miss the context of what is happening |
| US-PP-08 | Reconnect automatically if my connection drops briefly | I do not lose my place or need to rejoin manually |

---

## 8. Dependencies

### External Dependencies (MVP)
None. Undi is a standalone web application with no external system integrations in MVP.

### Infrastructure Dependencies
| Dependency | Purpose |
|------------|---------|
| WebSocket server | Real-time event delivery to all connected participants |
| Persistent data store | Session, poll, vote, question, and score storage; 90-day retention |
| Browser localStorage | Presenter identity persistence (UUID); participant session token |
| QR code generation library | Join instructions display mode |

### Future Integration Points (Post-MVP)
- SSO / identity providers — for proper presenter authentication
- Presentation tool plugins — for embedding Undi controls in slide decks
- Calendar systems — for scheduled session creation
- Communication platforms — Slack, Teams, Zoom integrations

---

## 9. Module Classification

| Attribute | Value |
|-----------|-------|
| **Type** | UI-Heavy — Real-Time Interactions |
| **Views** | 8+ distinct views (presenter dashboard, session setup, live control, analytics, export; participant join, session, waiting; audience display ×4 modes) |
| **Interaction Model** | Persistent WebSocket connections; event-driven state updates; animated real-time rendering |
| **Concurrency Profile** | Up to 5,000 simultaneous WebSocket connections per session; 50 concurrent sessions |
| **Data Volume** | Write-heavy during active sessions (votes, questions, upvotes); read-heavy on audience display |
| **Security Model** | Role-separated per session (presenter vs. participant); anonymous votes; session-scoped tokens for duplicate prevention |
| **State Complexity** | Multi-entity state machine (session lifecycle, poll lifecycle, question status, quiz scores, leaderboard) |
| **Specialist Implications** | Requires careful WebSocket connection management, optimistic UI updates, and reconnection/event-replay strategy. Audience display rendering must be frame-rate smooth under high vote throughput. |
