# Sequence Diagrams: Form Editor

**Module:** Form Editor
**Designer:** Flow Designer
**Date:** 2026-03-23
**Status:** Draft
**Source:** `01-architecture.md`, `09-integration-map.md`, `business-logic-analysis.md`, `form-editor-fsd.md`

---

## 1. Create New Form

```mermaid
sequenceDiagram
    participant Creator as Form Creator
    participant UI as Form List View
    participant API as API Layer
    participant Auth as Form Authoring Service
    participant Catalog as Block Catalog
    participant DB as Database

    Creator->>UI: Click "Create New Form"
    UI->>API: POST /api/forms
    API->>Auth: CreateForm()
    Auth->>Auth: Generate unique form ID
    Auth->>Auth: Generate default slug (untitled-form-{short-id})
    Auth->>Auth: Set title = "Untitled Form"
    Auth->>DB: Insert Form (id, title, slug, blocks=[], createdAt)
    DB-->>Auth: Persisted Form
    Auth-->>Auth: Raise FormCreated event
    Auth-->>API: Form (id, title, slug)
    API-->>UI: Form object
    UI->>UI: Navigate to Editor View
    UI-->>Creator: Editor opens with blank form
```

---

## 2. Add Block via Slash Command

```mermaid
sequenceDiagram
    participant Creator as Form Creator
    participant Editor as Block Editor View
    participant API as API Layer
    participant Auth as Form Authoring Service
    participant Catalog as Block Catalog
    participant DB as Database

    Creator->>Editor: Type "/" in editor canvas
    Editor->>Editor: Display block type picker dropdown
    Creator->>Editor: Type search text (e.g., "drop")
    Editor->>Editor: Filter block types by search text
    Creator->>Editor: Select "Dropdown" from list
    Editor->>API: POST /api/forms/{formId}/blocks {type: "dropdown", position: N}
    API->>Auth: AddBlock(formId, "dropdown", position)
    Auth->>Catalog: GetBlockTypeDefinition("dropdown")
    Catalog-->>Auth: BlockTypeDefinition (defaults, settingsSchema, validationSchema)
    Auth->>Auth: Create Block entity with defaults
    Auth->>Auth: Insert block at position N, shift subsequent blocks
    Auth->>Auth: Validate contiguous positions
    Auth->>DB: Update Form.blocks
    DB-->>Auth: Updated Form
    Auth-->>Auth: Raise BlockAdded event
    Auth-->>API: Block (id, type, label, settings, position)
    API-->>Editor: Block object
    Editor->>Editor: Render block in canvas at position N
    Editor->>Editor: Open settings panel for new block
    Editor-->>Creator: New Dropdown block visible, settings panel open
```

---

## 3. Edit Block Inline + Auto-Save

```mermaid
sequenceDiagram
    participant Creator as Form Creator
    participant Editor as Block Editor View
    participant Timer as Debounce Timer
    participant API as API Layer
    participant Auth as Form Authoring Service
    participant DB as Database

    Creator->>Editor: Click on block label text
    Editor->>Editor: Enable inline editing (contenteditable)
    Creator->>Editor: Type new label text
    Editor->>Editor: Update local form state
    Editor->>Editor: Set save status = "unsaved"
    Editor->>Timer: Reset debounce timer (1000ms)

    Note over Timer: Creator pauses typing...

    Creator->>Editor: Continue typing more text
    Editor->>Timer: Reset debounce timer (1000ms)

    Note over Timer: 1 second of inactivity elapses

    Timer->>Editor: Debounce expires
    Editor->>Editor: Set save status = "saving"
    Editor->>API: PUT /api/forms/{formId} {full form definition}
    API->>Auth: AutoSaveForm(formId, formDefinition)
    Auth->>DB: Update Form record
    DB-->>Auth: OK
    Auth-->>Auth: Raise FormAutoSaved event
    Auth-->>API: SaveStatus("saved")
    API-->>Editor: SaveStatus
    Editor->>Editor: Set save status = "saved"
    Editor-->>Creator: "Saved" indicator with checkmark
```

---

## 4. Configure Conditional Logic

```mermaid
sequenceDiagram
    participant Creator as Form Creator
    participant Editor as Block Editor View
    participant Settings as Settings Panel
    participant API as API Layer
    participant Auth as Form Authoring Service
    participant DB as Database

    Creator->>Editor: Select a block (e.g., Block C)
    Editor->>Settings: Open settings panel for Block C
    Creator->>Settings: Click "Add Conditional Logic"
    Settings->>Settings: Display condition builder UI

    Creator->>Settings: Select source block (Block A)
    Settings->>Settings: Validate Block A precedes Block C (position check)
    Creator->>Settings: Select operator ("equals")
    Creator->>Settings: Enter comparison value ("Yes")
    Creator->>Settings: Set logic operator ("and")
    Creator->>Settings: Set action ("show")

    Note over Settings: Creator may add additional conditions

    Creator->>Settings: Save conditional logic
    Settings->>Editor: Update local form state with ConditionalLogic
    Editor->>Editor: Set save status = "unsaved"

    Note over Editor: Debounce timer expires (1s)

    Editor->>API: PUT /api/forms/{formId} {form definition with updated conditional logic}
    API->>Auth: AutoSaveForm(formId, formDefinition)
    Auth->>Auth: Validate sourceBlockIds reference existing blocks
    Auth->>Auth: Validate sourceBlockIds precede target block by position
    Auth->>DB: Update Form record
    DB-->>Auth: OK
    Auth-->>Auth: Raise ConditionalLogicUpdated event
    Auth-->>API: SaveStatus("saved")
    API-->>Editor: SaveStatus
    Editor-->>Creator: "Saved" indicator
```

---

## 5. Reorder Blocks via Drag

```mermaid
sequenceDiagram
    participant Creator as Form Creator
    participant Editor as Block Editor View
    participant API as API Layer
    participant Auth as Form Authoring Service
    participant DB as Database

    Creator->>Editor: Hover over block drag handle
    Editor->>Editor: Highlight drag handle
    Creator->>Editor: Drag block from position 3
    Editor->>Editor: Show visual drag indicator (ghost element)
    Editor->>Editor: Show drop target indicators between blocks
    Creator->>Editor: Drop block at position 1
    Editor->>Editor: Optimistically reorder blocks in local state
    Editor->>API: PUT /api/forms/{formId}/blocks/reorder {blockId, newPosition: 1}
    API->>Auth: ReorderBlock(formId, blockId, newPosition=1)
    Auth->>Auth: Remove block from old position
    Auth->>Auth: Insert at new position
    Auth->>Auth: Recalculate all block positions (contiguous from 0)
    Auth->>DB: Update Form.blocks positions
    DB-->>Auth: OK
    Auth-->>Auth: Raise BlockReordered event
    Auth-->>API: void
    API-->>Editor: Success
    Editor-->>Creator: Blocks displayed in new order
```

---

## 6. Preview Form

```mermaid
sequenceDiagram
    participant Creator as Form Creator
    participant Editor as Block Editor View
    participant Preview as Preview View
    participant API as API Layer
    participant Auth as Form Authoring Service
    participant DB as Database

    Creator->>Editor: Click "Preview" button
    Editor->>API: GET /api/forms/{formId}
    API->>Auth: GetFormForPreview(formId)
    Auth->>DB: Query Form by ID
    DB-->>Auth: Form definition (blocks, settings, page mode)
    Auth-->>API: Form (read-only definition)
    API-->>Preview: Form object
    Preview->>Preview: Render form as respondent would see it
    Preview->>Preview: Apply page mode (single or multi-page)
    Preview->>Preview: Evaluate conditional logic for visibility
    Preview-->>Creator: Interactive preview of the form

    Note over Creator,Preview: Creator can interact with preview (fill fields, navigate pages) but cannot submit
```

---

## 7. Load Public Form by Slug

```mermaid
sequenceDiagram
    participant Respondent
    participant Browser as Public Form View
    participant API as API Layer
    participant Sub as Form Submission Service
    participant Auth as Form Authoring Service
    participant DB as Database

    Respondent->>Browser: Navigate to /forms/{slug}
    Browser->>API: GET /api/public/forms/{slug}
    API->>Sub: LoadPublicForm(slug)
    Sub->>Auth: GetFormBySlug(slug)
    Auth->>DB: Query Form WHERE slug = {slug} AND deletedAt IS NULL
    alt Form found
        DB-->>Auth: Form definition
        Auth-->>Sub: Form
        Sub-->>API: Form (respondent view: blocks, settings, page mode, confirmation message)
        API-->>Browser: Form object
        Browser->>Browser: Render first page of form
        Browser-->>Respondent: Form displayed, ready for input
    else Form not found or deleted
        DB-->>Auth: null
        Auth-->>Sub: Not found
        Sub-->>API: 404 / "Form unavailable"
        API-->>Browser: Error response
        Browser-->>Respondent: "This form is no longer available"
    end
```

---

## 8. Navigate Multi-Page Form (Next/Back)

```mermaid
sequenceDiagram
    participant Respondent
    participant UI as Public Form View
    participant Logic as Conditional Logic Engine
    participant Validator as Validation Pipeline

    Note over UI: Form loaded with pageMode = "multi"
    UI->>UI: Parse blocks into pages (split on page_break blocks)
    UI->>UI: Render Page 1 with progress indicator "Page 1 of N"

    Respondent->>UI: Fill fields on Page 1
    Respondent->>UI: Click "Next"
    UI->>Logic: Evaluate conditional visibility for Page 1 blocks
    Logic-->>UI: Visibility map (which blocks are visible)
    UI->>Validator: validateCurrentPage(page1Blocks, answers)
    Validator->>Validator: Skip hidden blocks
    Validator->>Validator: Skip layout blocks
    Validator->>Validator: Check required + type-specific rules for visible blocks

    alt Validation passes
        Validator-->>UI: No errors
        UI->>UI: Advance to Page 2
        UI->>Logic: Re-evaluate visibility for Page 2 blocks
        UI->>UI: Update progress indicator "Page 2 of N"
        UI-->>Respondent: Page 2 displayed
    else Validation fails
        Validator-->>UI: Errors [{blockId, messages}]
        UI->>UI: Display inline error messages on failing blocks
        UI-->>Respondent: Errors shown, stays on Page 1
    end

    Note over Respondent,UI: Back navigation

    Respondent->>UI: Click "Back"
    UI->>UI: Navigate to previous page (NO validation)
    UI->>UI: Preserve all entered answers in client state
    UI->>UI: Update progress indicator
    UI-->>Respondent: Previous page displayed with prior answers intact
```

---

## 9. Submit Form Response (with Validation + File Upload)

```mermaid
sequenceDiagram
    participant Respondent
    participant UI as Public Form View
    participant API as API Layer
    participant Sub as Form Submission Service
    participant Store as File Storage
    participant DB as Database

    Respondent->>UI: Attach file to file_upload block
    UI->>API: POST /api/public/forms/{slug}/upload (multipart)
    API->>Sub: UploadFile(formId, fileData)
    Sub->>Sub: Validate file type against block's acceptedTypes
    Sub->>Sub: Validate file size <= maxFileSize (10MB max)
    alt File valid
        Sub->>Store: store(fileData, metadata)
        Store-->>Sub: FileReference (path, size, mimeType)
        Sub-->>API: FileReference
        API-->>UI: FileReference
        UI->>UI: Store FileReference in answer set
        UI-->>Respondent: File upload confirmed
    else File invalid
        Sub-->>API: Error (type/size violation)
        API-->>UI: Error
        UI-->>Respondent: "File type not allowed" or "File too large"
    end

    Respondent->>UI: Click "Submit"
    UI->>API: POST /api/public/forms/{slug}/responses {answerSet}
    API->>Sub: SubmitResponse(slug, answerSet)
    Sub->>Sub: Rate limit check (IP: max 10/min/form)
    alt Rate limit exceeded
        Sub-->>API: 429 Too Many Requests
        API-->>UI: Error
        UI-->>Respondent: "Too many submissions. Please wait."
    end
    Sub->>Sub: Evaluate conditional logic (determine visible blocks)
    Sub->>Sub: Clear hidden block answers
    Sub->>Sub: Validate ALL visible required fields (across all pages)
    alt Validation passes
        Sub->>DB: Insert FormSubmission (id, formId, answers, submittedAt)
        DB-->>Sub: ResponseId
        Sub-->>Sub: Raise ResponseSubmitted event
        Sub-->>API: ResponseId, confirmationMessage
        API-->>UI: Confirmation
        UI-->>Respondent: Confirmation message displayed
    else Validation fails
        Sub-->>API: 400 { error, code: "VALIDATION_ERROR", details: { fields: { blockId: "message" } } }
        API-->>UI: Errors
        UI->>UI: Navigate to first page with errors
        UI->>UI: Display inline errors
        UI-->>Respondent: Errors shown on relevant page
    end
```

---

## 10. List Responses + View Detail

```mermaid
sequenceDiagram
    participant Creator as Form Creator
    participant UI as Response Manager View
    participant API as API Layer
    participant RM as Response Management Service
    participant Auth as Form Authoring Service
    participant DB as Database

    Creator->>UI: Navigate to responses for a form
    UI->>API: GET /api/forms/{formId}/responses
    API->>RM: ListResponses(formId)
    RM->>DB: Query responses WHERE formId = {formId}
    DB-->>RM: Response records
    RM->>Auth: GetForm(formId)
    Auth->>DB: Query Form (for block labels)
    DB-->>Auth: Form definition
    Auth-->>RM: Form (block labels, types)
    RM->>RM: Build ResponseSummary list (id, submittedAt, preview fields)
    RM-->>API: List of ResponseSummary
    API-->>UI: Response list
    UI-->>Creator: Response table displayed

    Creator->>UI: Click on a specific response row
    UI->>API: GET /api/forms/{formId}/responses/{responseId}
    API->>RM: ViewResponse(responseId)
    RM->>DB: Query response by ID
    DB-->>RM: Full response (answers)
    RM->>Auth: GetForm(formId)
    Auth-->>RM: Form (block labels, types, order)
    RM->>RM: Map answers to FieldAnswer objects (label, type, displayValue)
    RM->>RM: Mark missing blocks as "Skipped" (hidden by conditional logic)
    RM-->>API: ResponseView (fieldAnswers with labels)
    API-->>UI: Full response detail
    UI-->>Creator: Response detail view with labeled answers
```

---

## 11. Export Responses (CSV/JSON)

```mermaid
sequenceDiagram
    participant Creator as Form Creator
    participant UI as Response Manager View
    participant API as API Layer
    participant RM as Response Management Service
    participant Auth as Form Authoring Service
    participant DB as Database

    Creator->>UI: Click "Export CSV" (or "Export JSON")
    UI->>API: GET /api/forms/{formId}/responses/export?format=csv
    API->>RM: ExportResponses(formId, CSV)
    RM->>DB: Query all responses for formId
    DB-->>RM: All response records
    RM->>Auth: GetForm(formId)
    Auth->>DB: Query Form
    DB-->>Auth: Form definition
    Auth-->>RM: Form (block labels, types, order)
    RM->>RM: Generate column headers from block labels
    RM->>RM: Add fixed columns (Response ID, Submitted At)
    RM->>RM: For each response, serialize answers per block type
    Note over RM: checkbox/multi_select -> semicolon-separated<br/>file_upload -> URL references<br/>date_time -> ISO 8601
    RM->>RM: Assemble CSV (or JSON) binary
    RM-->>RM: Raise ResponsesExported event
    RM-->>API: File binary (Content-Disposition: attachment)
    API-->>UI: File download
    UI-->>Creator: CSV/JSON file downloaded
```

---

## 12. Soft-Delete Form

```mermaid
sequenceDiagram
    participant Creator as Form Creator
    participant UI as Form List View
    participant API as API Layer
    participant Auth as Form Authoring Service
    participant DB as Database

    Creator->>UI: Click "Delete" on a form
    UI->>UI: Display confirmation dialog ("This form will be moved to trash")
    Creator->>UI: Confirm deletion

    UI->>API: DELETE /api/forms/{formId}
    API->>Auth: SoftDeleteForm(formId)
    Auth->>DB: Query Form by ID (verify exists and not already deleted)
    DB-->>Auth: Form (deletedAt IS NULL)
    Auth->>Auth: Set deletedAt = current timestamp
    Auth->>DB: Update Form (set deletedAt)
    DB-->>Auth: OK
    Auth-->>Auth: Raise FormSoftDeleted event
    Auth-->>API: Success
    API-->>UI: Success
    UI->>UI: Remove form from list (optimistic or reactive)
    UI-->>Creator: Form no longer visible in list

    Note over Creator,DB: Public URL /forms/{slug} now returns<br/>"This form is no longer available"<br/>Responses are retained but inaccessible
```

---

## 13. Duplicate Form

```mermaid
sequenceDiagram
    participant Creator as Form Creator
    participant UI as Form List View
    participant API as API Layer
    participant Auth as Form Authoring Service
    participant DB as Database

    Creator->>UI: Click "Duplicate" on a form
    UI->>API: POST /api/forms/{formId}/duplicate
    API->>Auth: DuplicateForm(formId)
    Auth->>DB: Query source Form (full definition with blocks)
    DB-->>Auth: Source Form

    Auth->>Auth: Generate new form ID
    Auth->>Auth: Set title = "{Original Title} (Copy)"
    Auth->>Auth: Generate new unique slug
    Auth->>Auth: Deep copy all blocks with NEW block IDs

    Note over Auth: Critical: Remap all internal references
    Auth->>Auth: Remap sourceBlockId in all ConditionalLogic conditions
    Auth->>Auth: Remap {blockId} references in calculated field formulas

    Auth->>Auth: Set createdAt/updatedAt = now, deletedAt = null
    Auth->>DB: Insert new Form (with all copied blocks)
    DB-->>Auth: Persisted new Form
    Auth-->>Auth: Raise FormDuplicated event (sourceFormId, newFormId)
    Auth-->>API: New Form (id, title, slug, blocks)
    API-->>UI: New Form object
    UI->>UI: Add new form to list
    UI-->>Creator: New form "{Title} (Copy)" appears in list
```

---

*This document captures the primary interaction sequences for the Form Editor module. All diagrams are technology-agnostic and derived from the bounded context architecture, integration map, business logic analysis, and FSD v1.0.*
