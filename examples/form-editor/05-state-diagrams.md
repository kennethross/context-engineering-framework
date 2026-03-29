# State Diagrams: Form Editor

**Module:** Form Editor
**Designer:** Flow Designer
**Date:** 2026-03-23
**Status:** Draft
**Source:** `01-architecture.md`, `09-integration-map.md`, `business-logic-analysis.md`, `form-editor-fsd.md`

---

## 1. Form Lifecycle

The Form aggregate root transitions through creation, active editing, and soft-deletion. Soft-delete is reversible at the data layer (deletedAt is a timestamp, not a hard delete), though restore is deferred beyond MVP.

```mermaid
stateDiagram-v2
    [*] --> Created : CreateForm command

    Created --> Editing : Editor opens (first edit)

    state Editing {
        [*] --> Idle
        Idle --> Modified : User edits title, blocks, settings
        Modified --> Idle : Auto-save completes
        Modified --> Modified : Additional edits (resets debounce)
    }

    Editing --> SoftDeleted : SoftDeleteForm command
    Created --> SoftDeleted : SoftDeleteForm command (before any edits)

    Editing --> Editing : DuplicateForm (source unchanged)

    SoftDeleted --> [*] : Data retained, UI inaccessible

    note right of Created
        - ID and slug generated
        - Title = "Untitled Form"
        - blocks = []
    end note

    note right of SoftDeleted
        - deletedAt timestamp set
        - Excluded from form list
        - Public URL disabled
        - Responses retained
    end note
```

---

## 2. Auto-Save State Machine

The auto-save mechanism uses a debounced save strategy. Every editor change resets a 1-second timer. The save fires only after 1 second of inactivity. This state machine governs the save status indicator displayed to the form creator.

```mermaid
stateDiagram-v2
    [*] --> Idle : Form loaded from server

    Idle --> Dirty : User edits form
    Dirty --> Dirty : User edits again (reset debounce timer)
    Dirty --> Saving : Debounce timer expires (1s inactivity)
    Saving --> Saved : Server responds 200 OK
    Saving --> Error : Server responds with error / network failure
    Saved --> Dirty : User edits form
    Error --> Dirty : User edits form (queues retry)
    Error --> Saving : Manual retry triggered

    note right of Idle
        Display: (none) or "Saved"
    end note

    note right of Dirty
        Display: (none -- too brief)
        Timer running, resets on each edit
    end note

    note right of Saving
        Display: "Saving..."
        Full form definition sent to server
    end note

    note right of Saved
        Display: "Saved" (with checkmark)
    end note

    note right of Error
        Display: "Error saving"
        Local state preserved (not discarded)
        Retry on next edit or manual action
    end note
```

### Transition Table

| Current State | Event | Next State | Side Effect |
|---|---|---|---|
| Idle | User edits | Dirty | Start debounce timer (1000ms) |
| Dirty | User edits | Dirty | Reset debounce timer |
| Dirty | Debounce expires | Saving | Send PUT /api/forms/{formId} |
| Saving | Server 200 OK | Saved | Update save indicator |
| Saving | Server error | Error | Show error indicator; preserve local state |
| Saved | User edits | Dirty | Start debounce timer |
| Error | User edits | Dirty | Start debounce timer (implicitly queues retry) |
| Error | Manual retry | Saving | Re-send PUT /api/forms/{formId} |

---

## 3. Block Selection State

Blocks in the editor canvas have a three-state selection model: no block is selected, a block is selected (settings panel visible), or a block is being actively inline-edited.

```mermaid
stateDiagram-v2
    [*] --> None : Editor loaded

    None --> Selected : Click on a block
    Selected --> None : Click on empty canvas area
    Selected --> Selected : Click on a different block
    Selected --> Editing : Click on block label text (inline edit)
    Editing --> Selected : Press Enter / blur from label
    Editing --> None : Press Escape

    note right of None
        - No settings panel displayed
        - All blocks in default visual state
    end note

    note right of Selected
        - Block highlighted with selection border
        - Settings panel open for this block
        - Drag handle visible
    end note

    note right of Editing
        - Block label is contenteditable
        - Settings panel remains open
        - Text cursor active in label
    end note
```

### Transition Table

| Current State | Event | Next State | Side Effect |
|---|---|---|---|
| None | Click block | Selected | Open settings panel for block |
| Selected | Click empty canvas | None | Close settings panel |
| Selected | Click different block | Selected | Switch settings panel to new block |
| Selected | Click block label | Editing | Enable inline text editing |
| Editing | Enter / blur | Selected | Commit label change; trigger auto-save |
| Editing | Escape | None | Discard label change; close settings panel |

---

## 4. Public Form State

The public form (respondent-facing) progresses through loading, active page interaction, submission, and confirmation. Error states handle load failures and submission failures.

```mermaid
stateDiagram-v2
    [*] --> Loading : Respondent navigates to /forms/{slug}

    Loading --> Ready : Form loaded successfully
    Loading --> FormUnavailable : Form not found or soft-deleted

    state Ready {
        [*] --> ActivePage
        ActivePage --> ActivePage : Fill fields, interact with inputs
        ActivePage --> Validating : Click "Submit" (single-page) or "Next" (multi-page)

        Validating --> ActivePage : Validation fails (show inline errors)
        Validating --> Submitting : All validations pass + "Submit" clicked
        Validating --> NextPage : Per-page validation passes + "Next" clicked

        state NextPage <<choice>>
        NextPage --> ActivePage : Advance to next page
    }

    Ready --> Submitting : Final submit after all validations pass

    Submitting --> Confirmed : Server accepts response (200)
    Submitting --> SubmissionError : Server rejects (rate limit, validation, network)
    SubmissionError --> Ready : User corrects and retries

    Confirmed --> [*] : Confirmation message displayed

    FormUnavailable --> [*] : "This form is no longer available"

    note right of Loading
        GET /api/public/forms/{slug}
    end note

    note right of Submitting
        POST /api/public/forms/{slug}/responses
        Rate limit + server-side validation
    end note

    note right of Confirmed
        Display form's confirmationMessage
        or default "Thank you" text
    end note
```

---

## 5. Multi-Page Navigation State

For forms with `pageMode = "multi"`, pages are derived by splitting blocks on `page_break` entries. Navigation involves per-page validation on forward movement and free navigation backward.

```mermaid
stateDiagram-v2
    [*] --> Page1 : Form loaded, pages parsed from page_break blocks

    Page1 --> ValidatingForward : Click "Next"
    ValidatingForward --> Page1 : Validation fails (stay, show errors)
    ValidatingForward --> Page2 : Validation passes

    Page2 --> ValidatingForward2 : Click "Next"
    ValidatingForward2 --> Page2 : Validation fails
    ValidatingForward2 --> Page3 : Validation passes

    Page2 --> Page1 : Click "Back" (no validation, data preserved)

    Page3 --> Page2 : Click "Back" (no validation, data preserved)
    Page3 --> ValidatingSubmit : Click "Submit"
    ValidatingSubmit --> Page3 : Validation fails on current page
    ValidatingSubmit --> PageWithErrors : Validation fails on earlier page
    PageWithErrors --> Page1 : Navigate to first page with errors
    ValidatingSubmit --> Submitting : All pages valid

    Submitting --> [*] : Response persisted, confirmation shown

    note right of ValidatingForward
        Validate only current page blocks:
        - Skip hidden blocks
        - Skip layout blocks
        - Check required + type rules
    end note

    note right of ValidatingSubmit
        Validate ALL pages:
        - Navigate to first page with errors
        - Full validation pipeline
    end note

    note left of Page1
        Progress: "Page 1 of N"
        Show "Next" button
        No "Back" button
    end note

    note left of Page3
        Progress: "Page N of N"
        Show "Back" + "Submit" buttons
        No "Next" button
    end note
```

### Navigation Rules

| Current | Action | Validation | Result |
|---|---|---|---|
| Any page | Click "Next" | Current page only | Advance if valid; show errors if not |
| Any page (not first) | Click "Back" | None | Go to previous page; all data preserved |
| Last page | Click "Submit" | All pages | Submit if all valid; navigate to first error page if not |

### Progress Indicator

```
progressText = "Page {currentPage} of {totalPages}"
progressPercent = (currentPage / totalPages) * 100
```

Pages where all visible blocks are hidden by conditional logic are recommended to be auto-skipped, adjusting totalPages accordingly.

---

## 6. Conditional Block Visibility State

Each block with conditional logic has its own visibility state. Visibility is re-evaluated reactively whenever a referenced source block's answer changes. Cascading dependencies are resolved via topological evaluation (source blocks must precede dependent blocks by position).

```mermaid
stateDiagram-v2
    [*] --> Visible : Block has no conditional logic (always visible)
    [*] --> Evaluating : Block has conditional logic, form loads

    Evaluating --> Shown : Conditions evaluate to SHOW
    Evaluating --> Hidden : Conditions evaluate to HIDE

    Shown --> Evaluating : Source block answer changes
    Hidden --> Evaluating : Source block answer changes

    note right of Evaluating
        For each condition:
          1. Resolve source block
          2. If source is hidden, treat its value as null
          3. Evaluate operator against answer
        Combine with AND/OR logic operator
        Apply action (show/hide)
    end note

    note right of Shown
        - Block rendered in form
        - Block included in validation
        - Answer preserved in state
    end note

    note right of Hidden
        - Block not rendered
        - Block excluded from validation
        - Answer CLEARED from state
        - May cascade to dependent blocks
    end note
```

### Evaluation Algorithm

```
function evaluateVisibility(block, allBlocks, answers):

    if block has no conditionalLogic:
        return VISIBLE

    for each condition in block.conditionalLogic.conditions:
        sourceBlock = findBlock(condition.sourceBlockId)
        if evaluateVisibility(sourceBlock, allBlocks, answers) == HIDDEN:
            answers[sourceBlock.id] = null  // treat hidden source as empty

    combinedResult = evaluate conditions with logicOperator (AND/OR)

    if block.conditionalLogic.action == "show":
        return combinedResult ? SHOWN : HIDDEN
    else:  // action == "hide"
        return combinedResult ? HIDDEN : SHOWN
```

### Cascade Effects

```mermaid
stateDiagram-v2
    state "Block A (source)" as A
    state "Block B (depends on A)" as B
    state "Block C (depends on B)" as C

    A --> B : A's answer changes
    B --> C : B's visibility changes, cascades

    note right of A
        Answer change triggers
        re-evaluation of B
    end note

    note right of B
        If B becomes hidden:
        - B's answer cleared
        - C re-evaluates (B's value now null)
    end note

    note right of C
        C may also become hidden
        if its condition on B
        no longer holds
    end note
```

### Invariants

| # | Invariant | Enforcement |
|---|---|---|
| 1 | Source block must precede target block by position | Editor validates on condition creation |
| 2 | No circular dependencies | Guaranteed by position ordering (topological) |
| 3 | Hidden blocks are never validated | Validation pipeline skips hidden blocks |
| 4 | Hidden block values are cleared | Conditional engine clears on hide transition |
| 5 | Clearing may cascade | Recursive evaluation propagates changes forward |

---

*This document captures the state machines for all stateful entities in the Form Editor module. All diagrams are technology-agnostic and derived from the bounded context architecture, integration map, business logic analysis, and FSD v1.0.*
