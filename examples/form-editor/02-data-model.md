# Data Model Design: Form Editor

**Source:** Form Editor FSD v1.0, FSD Analysis
**Author:** Data Modeler
**Date:** 2026-03-23

---

## 1. Entity-Relationship Diagram

```mermaid
erDiagram
    Form ||--o{ Response : "has many"
    Form ||--o{ FileUpload : "has many"
    Response ||--o{ FileUpload : "has many"

    Form {
        string id PK "UUID"
        string title "NOT NULL"
        string description "nullable"
        string slug "UNIQUE WHERE deletedAt IS NULL, NOT NULL"
        string pageMode "NOT NULL, default 'single'"
        string confirmationMessage "nullable"
        json blocks "NOT NULL, default '[]'"
        date createdAt "NOT NULL"
        date updatedAt "NOT NULL"
        date deletedAt "nullable (soft-delete)"
    }

    Response {
        string id PK "UUID"
        string formId FK "NOT NULL"
        json answers "NOT NULL, default '{}'"
        date submittedAt "NOT NULL"
    }

    FileUpload {
        string id PK "UUID"
        string formId FK "NOT NULL"
        string responseId FK "nullable"
        string blockId "NOT NULL"
        string filename "NOT NULL"
        string storagePath "NOT NULL"
        number fileSize "NOT NULL (bytes)"
        string mimeType "NOT NULL"
        date uploadedAt "NOT NULL"
    }
```

---

## 2. Table Definitions

### 2.1 Form

Stores form definitions including all block configurations as an embedded JSON array.

| Column | Type | Nullable | Default | Constraints | Description |
|--------|------|----------|---------|-------------|-------------|
| id | string (UUID) | NO | generated | PRIMARY KEY | Unique form identifier |
| title | string (255) | NO | `'Untitled Form'` | | Form display title |
| description | text | YES | NULL | | Optional form description |
| slug | string (255) | NO | generated | UNIQUE WHERE `deletedAt IS NULL` | URL-friendly identifier for public access. Partial unique index so soft-deleted forms release their slugs. |
| pageMode | string (10) | NO | `'single'` | CHECK (`'single'`, `'multi'`) | Single-page or multi-page layout |
| confirmationMessage | text | YES | NULL | | Custom thank-you message; falls back to system default when NULL |
| blocks | json | NO | `'[]'` | | Ordered array of block definitions (see Section 4) |
| createdAt | date | NO | current timestamp | | Record creation time |
| updatedAt | date | NO | current timestamp | | Last modification time (updated on every save) |
| deletedAt | date | YES | NULL | | Soft-delete timestamp; NULL means active |

**Soft-Delete Pattern:** All queries that list or load active forms MUST include the filter `deletedAt IS NULL`. The public form endpoint (`/forms/{slug}`) must also check this condition and return a 404/gone response if `deletedAt` is set.

### 2.2 Response

Stores individual form submissions. Each row represents one completed submission by a respondent.

| Column | Type | Nullable | Default | Constraints | Description |
|--------|------|----------|---------|-------------|-------------|
| id | string (UUID) | NO | generated | PRIMARY KEY | Unique response identifier |
| formId | string (UUID) | NO | — | FOREIGN KEY → Form.id | The form this response belongs to |
| answers | json | NO | `'{}'` | | Block-ID-to-value mapping (see Section 5) |
| submittedAt | date | NO | current timestamp | | Submission timestamp |

### 2.3 FileUpload

Stores metadata for uploaded files. The actual file content lives on the filesystem or object storage; this table tracks the reference.

| Column | Type | Nullable | Default | Constraints | Description |
|--------|------|----------|---------|-------------|-------------|
| id | string (UUID) | NO | generated | PRIMARY KEY | Unique file identifier |
| formId | string (UUID) | NO | — | FOREIGN KEY → Form.id | The form this file is associated with (set on upload) |
| responseId | string (UUID) | YES | NULL | FOREIGN KEY → Response.id, ON DELETE CASCADE | The response this file belongs to (set when response is submitted) |
| blockId | string | NO | — | | The block ID within the form that accepted this upload |
| filename | string (255) | NO | — | | Original filename as uploaded by the respondent |
| storagePath | string (1024) | NO | — | | Server-side path or object storage key |
| fileSize | number | NO | — | CHECK (> 0, <= 10485760) | File size in bytes (max 10 MB) |
| mimeType | string (127) | NO | — | | MIME type (e.g., `application/pdf`, `image/jpeg`) |
| uploadedAt | date | NO | current timestamp | | Upload timestamp |

> **Note:** Files are uploaded before the response is submitted. Initially, `responseId` is null and the file is associated with the form via `formId`. When the response is submitted, `responseId` is set to link the file to its response.

---

## 3. Relationships and Cardinality

| Relationship | Cardinality | FK Location | On Delete Behavior |
|---|---|---|---|
| Form → Response | One-to-Many | Response.formId → Form.id | RESTRICT (prevent deletion of Form with responses; use soft-delete instead) |
| Form → FileUpload | One-to-Many | FileUpload.formId → Form.id | RESTRICT (files reference the form for interim association before response submission) |
| Response → FileUpload | One-to-Many | FileUpload.responseId → Response.id | CASCADE (deleting a response removes its files) |
| Form → Block | One-to-Many (embedded) | Stored as JSON array in Form.blocks | N/A (embedded) |

Additional logical relationships (not enforced by FK):

- **Block → ConditionalLogic → Block:** A block's `conditionalLogic.conditions[].sourceBlockId` references another block's `id` within the same form. Enforced at application level; deleting a source block cascades removal of dependent rules.
- **FileUpload → Block:** `FileUpload.blockId` references a block ID within `Form.blocks`. Not a database-level FK since blocks are embedded JSON.
- **Response.answers → Block IDs:** The keys in the `answers` JSON object correspond to block IDs in the form's `blocks` array.

---

## 4. JSON Schema: Form Blocks Array

The `Form.blocks` column stores an ordered JSON array. Each element is a block object whose structure varies by type but shares a common envelope.

### 4.1 Common Block Envelope

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "FormBlocks",
  "type": "array",
  "items": {
    "$ref": "#/$defs/Block"
  },
  "$defs": {
    "Block": {
      "type": "object",
      "required": ["id", "type", "position"],
      "properties": {
        "id": {
          "type": "string",
          "description": "Unique block identifier within the form (UUID or nanoid)"
        },
        "type": {
          "type": "string",
          "enum": [
            "text_input", "number_input", "email_input", "phone_input",
            "url_input", "password_input", "dropdown", "radio", "checkbox",
            "multi_select", "date_time", "file_upload", "signature",
            "rating", "section_header", "paragraph", "divider",
            "page_break", "calculated", "repeatable_group"
          ],
          "description": "Block type key from the block type registry"
        },
        "label": {
          "type": "string",
          "description": "Display label / question text"
        },
        "placeholder": {
          "type": "string",
          "description": "Placeholder text for input fields"
        },
        "helpText": {
          "type": "string",
          "description": "Instructional text displayed below the field"
        },
        "required": {
          "type": "boolean",
          "default": false,
          "description": "Whether the field must be answered"
        },
        "position": {
          "type": "number",
          "minimum": 0,
          "description": "Zero-based order position in the form"
        },
        "settings": {
          "type": "object",
          "description": "Type-specific configuration (see §4.2)"
        },
        "conditionalLogic": {
          "$ref": "#/$defs/ConditionalLogic"
        }
      }
    },
    "ConditionalLogic": {
      "type": "object",
      "required": ["action", "logicOperator", "conditions"],
      "properties": {
        "action": {
          "type": "string",
          "enum": ["show", "hide"],
          "description": "Whether to show or hide this block when conditions are met"
        },
        "logicOperator": {
          "type": "string",
          "enum": ["and", "or"],
          "description": "How to combine multiple conditions"
        },
        "conditions": {
          "type": "array",
          "minItems": 1,
          "items": {
            "$ref": "#/$defs/Condition"
          }
        }
      }
    },
    "Condition": {
      "type": "object",
      "required": ["sourceBlockId", "operator"],
      "properties": {
        "sourceBlockId": {
          "type": "string",
          "description": "ID of the block whose answer to evaluate"
        },
        "operator": {
          "type": "string",
          "enum": [
            "equals", "not_equals", "contains",
            "greater_than", "less_than",
            "is_empty", "is_not_empty"
          ]
        },
        "value": {
          "description": "Expected value for comparison (not required for is_empty / is_not_empty)"
        }
      }
    }
  }
}
```

### 4.2 Type-Specific Settings

Each block type defines its own `settings` shape. Below are the settings objects for every supported block type.

| Block Type | Settings Properties |
|---|---|
| `text_input` | `{ minLength?: number, maxLength?: number }` |
| `number_input` | `{ minValue?: number, maxValue?: number, decimalPlaces?: number }` |
| `email_input` | `{}` (no extra settings) |
| `phone_input` | `{}` (no extra settings) |
| `url_input` | `{}` (no extra settings) |
| `password_input` | `{ minLength?: number }` |
| `dropdown` | `{ options: [{label: string, value: string}], allowOther: boolean }` |
| `radio` | `{ options: [{label: string, value: string}], layout: "vertical"\|"horizontal", allowOther: boolean }` |
| `checkbox` | `{ options: [{label: string, value: string}], minSelections?: number, maxSelections?: number }` |
| `multi_select` | `{ options: [{label: string, value: string}], minSelections?: number, maxSelections?: number }` |
| `date_time` | `{ mode: "date"\|"time"\|"datetime", minDate?: string, maxDate?: string }` |
| `file_upload` | `{ acceptedTypes: [string], maxFileSize: number, maxFiles: number }` |
| `signature` | `{}` (no extra settings) |
| `rating` | `{ scaleType: "stars"\|"numbers"\|"emojis", minValue: number, maxValue: number }` |
| `section_header` | `{ heading: string, description?: string }` |
| `paragraph` | `{ content: string }` |
| `divider` | `{}` (no settings) |
| `page_break` | `{}` (no settings) |
| `calculated` | `{ formula: string, referencedBlockIds: [string] }` |
| `repeatable_group` | `{ blocks: [Block], minRepetitions?: number, maxRepetitions?: number }` |

> **Note:** For layout-only blocks (`section_header`, `paragraph`, `divider`, `page_break`), the `label`, `placeholder`, `helpText`, and `required` fields in the common envelope are ignored. Their display content is in `settings`.

---

## 5. JSON Schema: Response Answers Object

The `Response.answers` column stores a flat JSON object mapping block IDs to respondent-provided values.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "ResponseAnswers",
  "type": "object",
  "description": "Keys are block IDs (string). Values vary by block type.",
  "additionalProperties": {
    "oneOf": [
      {
        "type": "string",
        "description": "text_input, email_input, phone_input, url_input, password_input, dropdown, radio"
      },
      {
        "type": "number",
        "description": "number_input, rating, calculated"
      },
      {
        "type": "string",
        "format": "date-time",
        "description": "date_time block (ISO 8601 string)"
      },
      {
        "type": "array",
        "items": { "type": "string" },
        "description": "checkbox, multi_select (array of selected values)"
      },
      {
        "type": "array",
        "items": {
          "$ref": "#/$defs/FileReference"
        },
        "description": "file_upload (array of file references)"
      },
      {
        "type": "string",
        "description": "signature (base64 data URI or file reference URL)"
      },
      {
        "type": "array",
        "items": {
          "type": "object",
          "description": "repeatable_group instance — keys are nested block IDs, values are answer values"
        },
        "description": "repeatable_group (array of group instances)"
      }
    ]
  },
  "$defs": {
    "FileReference": {
      "type": "object",
      "required": ["fileId", "filename"],
      "properties": {
        "fileId": {
          "type": "string",
          "description": "References FileUpload.id"
        },
        "filename": {
          "type": "string",
          "description": "Original filename for display"
        }
      }
    }
  }
}
```

### 5.1 Answer Value by Block Type

| Block Type | Answer Value Type | Example |
|---|---|---|
| `text_input` | string | `"John Doe"` |
| `number_input` | number | `42` |
| `email_input` | string | `"user@example.com"` |
| `phone_input` | string | `"+1 (555) 123-4567"` |
| `url_input` | string | `"https://example.com"` |
| `password_input` | string | `"s3cret"` (plain text) |
| `dropdown` | string | `"option_a"` |
| `radio` | string | `"yes"` |
| `checkbox` | string[] | `["opt1", "opt3"]` |
| `multi_select` | string[] | `["tag1", "tag2"]` |
| `date_time` | string (ISO 8601) | `"2026-03-23T14:30:00Z"` |
| `file_upload` | FileReference[] | `[{"fileId": "uuid", "filename": "doc.pdf"}]` |
| `signature` | string | `"data:image/png;base64,..."` or file URL |
| `rating` | number | `4` |
| `calculated` | number | `150.00` (computed server-side) |
| `repeatable_group` | object[] | `[{"blockA": "val", "blockB": 2}, ...]` |

> **Layout-only blocks** (`section_header`, `paragraph`, `divider`, `page_break`) do not appear in the answers object since they collect no data.

---

## 6. Indexes

Indexes are designed around the primary query patterns identified in the FSD.

### 6.1 Form Table Indexes

| Index Name | Column(s) | Type | Purpose |
|---|---|---|---|
| `pk_form` | `id` | PRIMARY KEY | Row lookup |
| `uq_form_slug` | `slug` | UNIQUE WHERE `deletedAt IS NULL` | Public form URL resolution (`/forms/{slug}`). Partial index ensures soft-deleted forms do not consume slugs. |
| `ix_form_list` | `deletedAt, updatedAt DESC` | COMPOSITE | List active forms sorted by last modified (FR-FE-002). Filter `deletedAt IS NULL`, order by `updatedAt DESC` |
| `ix_form_created` | `deletedAt, createdAt DESC` | COMPOSITE | Alternative sort by creation date |

### 6.2 Response Table Indexes

| Index Name | Column(s) | Type | Purpose |
|---|---|---|---|
| `pk_response` | `id` | PRIMARY KEY | Row lookup |
| `ix_response_form` | `formId, submittedAt DESC` | COMPOSITE | List responses by form sorted by date (FR-FE-080). Also supports response count per form for the form list (FR-FE-002) |

### 6.3 FileUpload Table Indexes

| Index Name | Column(s) | Type | Purpose |
|---|---|---|---|
| `pk_file_upload` | `id` | PRIMARY KEY | Row lookup and answer reference resolution |
| `ix_file_response` | `responseId` | INDEX | Cascade delete lookups; list files for a response (FR-FE-081) |
| `ix_file_block` | `responseId, blockId` | COMPOSITE | Find files for a specific block within a response |

---

## 7. Query Patterns

This section maps functional requirements to the indexes and access patterns defined above.

| Query | Used By | Access Pattern |
|---|---|---|
| List all active forms | FR-FE-002 | `SELECT ... FROM Form WHERE deletedAt IS NULL ORDER BY updatedAt DESC` → uses `ix_form_list` |
| Get response count per form | FR-FE-002 | `SELECT formId, COUNT(*) FROM Response GROUP BY formId` → uses `ix_response_form` |
| Load form by slug (public) | FR-FE-070 | `SELECT ... FROM Form WHERE slug = ? AND deletedAt IS NULL` → uses `uq_form_slug` + soft-delete check |
| Load form by ID (editor) | FR-FE-010–016 | `SELECT ... FROM Form WHERE id = ?` → uses `pk_form` |
| List responses for a form | FR-FE-080 | `SELECT ... FROM Response WHERE formId = ? ORDER BY submittedAt DESC` → uses `ix_response_form` |
| Get individual response | FR-FE-081 | `SELECT ... FROM Response WHERE id = ?` → uses `pk_response` |
| Get files for a response | FR-FE-081 | `SELECT ... FROM FileUpload WHERE responseId = ?` → uses `ix_file_response` |
| Soft-delete a form | FR-FE-003 | `UPDATE Form SET deletedAt = NOW() WHERE id = ?` → uses `pk_form` |
| Submit response | FR-FE-072 | `INSERT INTO Response (...)` + `INSERT INTO FileUpload (...)` (transactional) |
| Delete response + files | FR-FE-083 | `DELETE FROM Response WHERE id = ?` → CASCADE to FileUpload via `ix_file_response` |

---

## 8. Design Decisions and Notes

### 8.1 Blocks as Embedded JSON

Blocks are stored as a JSON array within the Form record rather than in a separate table. This reflects the FSD's design where blocks are always loaded and saved as a unit with the form, and simplifies the auto-save mechanism (FR-FE-090) by allowing a single atomic write.

**Trade-off:** Querying individual blocks across forms is not possible at the database level. This is acceptable for MVP since no requirement calls for cross-form block queries.

### 8.2 FileUpload as a Separate Table

Although file references appear in `Response.answers`, the `FileUpload` table exists as a first-class entity to:
- Enable CASCADE delete when a response is removed (FR-FE-083), including cleanup of server-side files
- Support server-side validation of file constraints (size, type)
- Decouple file storage metadata from the JSON answers blob

The `answers` JSON stores lightweight `FileReference` objects (`{fileId, filename}`) that point to `FileUpload.id`.

### 8.3 Soft-Delete for Forms Only

Per the FSD, only forms use soft-delete (FR-FE-003). Responses use hard-delete (FR-FE-083) with CASCADE to FileUpload. This keeps the response table clean and avoids unbounded growth of soft-deleted records.

### 8.4 No Authentication

The MVP has no user/account entity (Constraint C-001). All forms and responses are publicly accessible. When authentication is added later, a `userId` / `ownerId` foreign key can be added to the Form table.

### 8.5 Scalability Considerations

Per NFR 4.4, the MVP targets up to 100 forms and 10,000 responses per form. The index strategy is designed for this scale. The composite index on `Response(formId, submittedAt)` ensures response listing remains fast even at 10K rows per form.
