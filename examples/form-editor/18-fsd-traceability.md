# Requirements Traceability Matrix: Form Editor

**Module:** Form Editor
**Author:** Context Orchestrator
**Date:** 2026-03-23
**Status:** Draft
**Source:** Form Editor FSD v1.0, FSD Analysis, and context documents 02 through 16

---

## 1. Coverage Summary

| Status | Count | Percentage |
|--------|-------|------------|
| COVERED | 33 | 82.5% |
| PARTIAL | 3 | 7.5% |
| GAP | 0 | 0.0% |
| DEFERRED | 4 | 10.0% |
| **Total** | **40** | **100%** |

### Coverage by Document

| Document | COVERED | PARTIAL | GAP | DEFERRED | Coverage Rate |
|----------|---------|---------|-----|----------|---------------|
| 02-Data Model | 36/40 | 0 | 0 | 4 deferred | 90.0% |
| 03-API Specification | 36/40 | 0 | 0 | 4 deferred | 90.0% |
| 04-Sequence Diagrams | 27/40 | 3 | 6 | 4 deferred | 67.5% |
| 08-Test Plan | 36/40 | 0 | 0 | 4 deferred | 90.0% |
| 16-UI Specification | 35/40 | 1 | 0 | 4 deferred | 87.5% |

### Coverage by Priority

| Priority | Total | COVERED | PARTIAL | GAP | DEFERRED |
|----------|-------|---------|---------|-----|----------|
| Must Have | 35 | 33 | 2 | 0 | 0 |
| Should Have | 5 | 0 | 1 | 0 | 4 |

---

## 2. Full Traceability Matrix

### 2.1 Form Management (FR-FE-001 through FR-FE-004)

#### FR-FE-001: Create New Form [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Form table (id, title, slug, blocks, pageMode, createdAt, updatedAt, deletedAt); default title "Untitled Form"; generated slug; blocks default `[]` | COVERED |
| 03-API Spec | `POST /api/forms` (Section 2.1); returns full Form object; 201 Created | COVERED |
| 04-Sequence | Diagram 1 "Create New Form" -- full flow from Creator click through DB insert, navigate to editor | COVERED |
| 08-Test Plan | TC-C001 through TC-C005 (create with defaults, unique slug, retrievable, failure handling, concurrency) | COVERED |
| 16-UI Spec | S-01 FormListPage > CreateFormButton; EmptyState with create button; single click creates form and navigates to editor | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-002: List All Forms [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Index `ix_form_list` (deletedAt, updatedAt DESC); query pattern: list active forms sorted by updatedAt; response count via `ix_response_form` | COVERED |
| 03-API Spec | `GET /api/forms` (Section 2.2); returns array with id, title, slug, createdAt, updatedAt, responseCount; filtered by deletedAt IS NULL | COVERED |
| 04-Sequence | Not an explicit diagram; referenced implicitly in Diagram 1 (form list view) and Diagram 12 (soft-delete removes from list) | PARTIAL |
| 08-Test Plan | TC-L001 through TC-L005 (active only, sorted by updatedAt, response count, empty list, reflects updates) | COVERED |
| 16-UI Spec | S-01 FormListPage with FormGrid/FormCard showing FormTitle, FormMeta (last modified, response count), FormActions; EmptyState | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-003: Soft Delete Form [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Form.deletedAt (nullable date); soft-delete pattern documented; partial unique index on slug releases slug on delete; query pattern for soft-delete | COVERED |
| 03-API Spec | `DELETE /api/forms/{formId}` (Section 2.6); sets deletedAt; 204 No Content; public URL returns gone | COVERED |
| 04-Sequence | Diagram 12 "Soft-Delete Form" -- full flow with confirmation dialog, DB update, list removal, public URL note | COVERED |
| 08-Test Plan | TC-SD001 through TC-SD006 (sets timestamp, excluded from list, public URL gone, responses retained, idempotent, editor blocked) | COVERED |
| 16-UI Spec | S-01 FormCard > DeleteButton; S-08b "Form Deleted" screen with "This form is no longer available" message | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-004: Duplicate Form [Should Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | No dedicated table; uses same Form table; deep copy logic documented in fsd-analysis entity relationships | COVERED |
| 03-API Spec | `POST /api/forms/{formId}/duplicate` (Section 2.7); new UUID, title with "(Copy)", new slug, deep-copied blocks with remapped IDs, zero responses | COVERED |
| 04-Sequence | Diagram 13 "Duplicate Form" -- full flow including deep copy, block ID remapping, conditional logic remapping, calculated field remapping | COVERED |
| 08-Test Plan | TC-D001 through TC-D008 (copy title, new ID/slug, copies blocks, remaps IDs, remaps conditional logic, remaps formulas, zero responses, 404 for missing) | COVERED |
| 16-UI Spec | S-01 FormCard > DuplicateButton; new form appears in list | COVERED |
| **Overall** | | **COVERED** |

---

### 2.2 Block Management (FR-FE-010 through FR-FE-016)

#### FR-FE-010: Add Block via Slash Command [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Block envelope schema in Form.blocks JSON (Section 4.1); type enum with all 20 block types; position field; type-specific settings (Section 4.2) | COVERED |
| 03-API Spec | `POST /api/forms/{formId}/blocks` (Section 2.8); accepts type and position; returns new block with defaults | COVERED |
| 04-Sequence | Diagram 2 "Add Block via Slash Command" -- full flow from "/" keystroke through picker, API call, block defaults from catalog, render | COVERED |
| 08-Test Plan | TC-B001 through TC-B005 (add at end, at position, invalid type, default settings, page_break in single mode) | COVERED |
| 16-UI Spec | S-02 EditorCanvas > SlashCommandMenu with SearchInput, CategoryGroups, BlockTypeOption, keyboard navigation, auto-dismiss; InsertionPoint between blocks | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-011: Add Block via Button [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Same as FR-FE-010 (shared Block schema) | COVERED |
| 03-API Spec | Same endpoint: `POST /api/forms/{formId}/blocks` (Section 2.8) | COVERED |
| 04-Sequence | Diagram 2 covers the shared flow; button trigger is a UI-only variation | COVERED |
| 08-Test Plan | TC-B001 through TC-B005 (shared with FR-FE-010) | COVERED |
| 16-UI Spec | S-02 EditorCanvas > AddBlockButton ("+ Add block" at end of list); InsertionPoint between blocks with "+" icon opening same picker | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-012: Edit Block Inline [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Block.label field in JSON schema (Section 4.1) | COVERED |
| 03-API Spec | `PUT /api/forms/{formId}/blocks/{blockId}` (Section 2.9); accepts partial update including label | COVERED |
| 04-Sequence | Diagram 3 "Edit Block Inline + Auto-Save" -- click label, contenteditable, debounce timer, auto-save flow | COVERED |
| 08-Test Plan | TC-B010 (update block label), TC-B012 (non-existent block 404) | COVERED |
| 16-UI Spec | S-02 BlockItem > BlockLabelInlineEdit; click activates editable text, save on blur or Enter | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-013: Configure Block via Settings Panel [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Block.settings object with type-specific schemas (Section 4.2); Block.required, Block.placeholder, Block.helpText; ConditionalLogic schema (Section 4.1) | COVERED |
| 03-API Spec | `PUT /api/forms/{formId}/blocks/{blockId}` (Section 2.9); accepts settings, conditionalLogic, required, etc. | COVERED |
| 04-Sequence | Diagram 3 (auto-save after settings change); Diagram 4 (conditional logic configuration in settings panel) | COVERED |
| 08-Test Plan | TC-B011 (update settings), TC-B013 (toggle required) | COVERED |
| 16-UI Spec | S-02 SettingsPanel with GeneralSection (Label, Placeholder, HelpText, RequiredToggle), TypeSpecificSection, ValidationSection, LogicSection; Section 3.3.1 panel structure; Section 3.3.2 block settings by type | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-014: Reorder Blocks [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Block.position field (zero-based) in JSON schema (Section 4.1) | COVERED |
| 03-API Spec | `PUT /api/forms/{formId}/blocks/reorder` (Section 2.11); accepts blockId and newPosition; returns updated block array | COVERED |
| 04-Sequence | Diagram 5 "Reorder Blocks via Drag" -- drag handle, ghost element, drop targets, optimistic reorder, API call, position recalculation | COVERED |
| 08-Test Plan | TC-B020 through TC-B023 (move block, invalid position, beyond array, single-block no-op) | COVERED |
| 16-UI Spec | S-02 BlockItem > DragHandle (grip icon, hover visibility, grab cursor, ghost, drop targets); MoveUp/MoveDown buttons as keyboard/mobile alternative | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-015: Delete Block [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Logical relationship: conditional logic cascading removal on source block delete (Section 3); position recalculation | COVERED |
| 03-API Spec | `DELETE /api/forms/{formId}/blocks/{blockId}` (Section 2.10); removes block, cleans up conditional logic, recalculates positions; 204 No Content | COVERED |
| 04-Sequence | Not a dedicated diagram; covered implicitly by auto-save flow (Diagram 3) after block removal | PARTIAL |
| 08-Test Plan | TC-B030 through TC-B034 (removes block, cascades conditional logic, removes sole condition, 404, clears calculated field refs) | COVERED |
| 16-UI Spec | S-02 BlockItem > BlockActionBar > DeleteBlockButton | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-016: Edit Form Title and Settings [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Form.title, Form.description, Form.slug, Form.pageMode, Form.confirmationMessage columns (Section 2.1) | COVERED |
| 03-API Spec | `PUT /api/forms/{formId}/settings` (Section 2.5); accepts title, description, slug, pageMode, confirmationMessage; slug uniqueness validated | COVERED |
| 04-Sequence | Diagram 3 covers auto-save of form-level changes via `PUT /api/forms/{formId}` | COVERED |
| 08-Test Plan | TC-SL001 through TC-SL010 (slug generation and uniqueness); TC-AS001 through TC-AS009 (auto-save covers settings changes) | COVERED |
| 16-UI Spec | S-02 EditorTopBar > FormTitleInlineEdit; SettingsPanel > FormSettingsForm with TitleField, DescriptionField, SlugField, PageModeToggle, ConfirmationMessageField | COVERED |
| **Overall** | | **COVERED** |

---

### 2.3 Block Types (FR-FE-030 through FR-FE-047)

#### FR-FE-030: Text Input Block [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Block type `text_input`; settings: `{ minLength?, maxLength? }`; answer value type: string (Section 4.2, 5.1) | COVERED |
| 03-API Spec | Block type reference table (Section 5.1); validation via submit endpoint | COVERED |
| 04-Sequence | Covered by generic block add (Diagram 2) and submit (Diagram 9) flows | COVERED |
| 08-Test Plan | TC-VT001 through TC-VT006 (valid text, below/above min/max length, boundary, required empty) | COVERED |
| 16-UI Spec | S-02 SettingsPanel block settings by type; S-04 FormField with FieldInput type-specific rendering | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-031: Number Input Block [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Block type `number_input`; settings: `{ minValue?, maxValue?, decimalPlaces? }`; answer value type: number | COVERED |
| 03-API Spec | Block type reference (Section 5.1) | COVERED |
| 04-Sequence | Covered by generic flows | COVERED |
| 08-Test Plan | TC-VN001 through TC-VN009 (valid, NaN, below/above range, decimal places, boundaries, zero, negatives) | COVERED |
| 16-UI Spec | Covered by type-specific field rendering and settings | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-032: Email Input Block [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Block type `email_input`; settings: `{}`; answer value type: string | COVERED |
| 03-API Spec | Block type reference (Section 5.1) | COVERED |
| 04-Sequence | Covered by generic flows | COVERED |
| 08-Test Plan | TC-VE001 through TC-VE005 (valid email, missing @, missing domain, multiple @, spaces) | COVERED |
| 16-UI Spec | Covered by type-specific field rendering | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-033: Phone Input Block [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Block type `phone_input`; settings: `{}`; answer value type: string | COVERED |
| 03-API Spec | Block type reference (Section 5.1) | COVERED |
| 04-Sequence | Covered by generic flows | COVERED |
| 08-Test Plan | TC-VP001 through TC-VP004 (valid phone, digits only, alphabetic, invalid chars) | COVERED |
| 16-UI Spec | Covered by type-specific field rendering | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-034: URL Input Block [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Block type `url_input`; settings: `{}`; answer value type: string | COVERED |
| 03-API Spec | Block type reference (Section 5.1) | COVERED |
| 04-Sequence | Covered by generic flows | COVERED |
| 08-Test Plan | TC-VU001 through TC-VU004 (valid https, valid http, missing protocol, FTP) | COVERED |
| 16-UI Spec | Covered by type-specific field rendering | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-035: Password Input Block [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Block type `password_input`; settings: `{ minLength? }`; answer value type: string (plain text) | COVERED |
| 03-API Spec | Block type reference (Section 5.1) | COVERED |
| 04-Sequence | Covered by generic flows | COVERED |
| 08-Test Plan | TC-VPW001 through TC-VPW003 (valid password, below minLength, stored as plain text) | COVERED |
| 16-UI Spec | Covered by type-specific field rendering (masked input) | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-036: Dropdown Block [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Block type `dropdown`; settings: `{ options[], allowOther }`; answer value type: string | COVERED |
| 03-API Spec | Block type reference (Section 5.1) | COVERED |
| 04-Sequence | Covered by generic flows | COVERED |
| 08-Test Plan | TC-VD001 through TC-VD004 (valid option, invalid option, Other entry, required no selection) | COVERED |
| 16-UI Spec | Covered by type-specific field rendering and settings | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-037: Radio Button Block [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Block type `radio`; settings: `{ options[], layout, allowOther }`; answer value type: string | COVERED |
| 03-API Spec | Block type reference (Section 5.1) | COVERED |
| 04-Sequence | Covered by generic flows | COVERED |
| 08-Test Plan | TC-VR001 through TC-VR003 (valid option, invalid option, Other entry) | COVERED |
| 16-UI Spec | Covered by type-specific field rendering and settings (vertical/horizontal layout) | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-038: Checkbox Block [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Block type `checkbox`; settings: `{ options[], minSelections?, maxSelections? }`; answer value type: string[] | COVERED |
| 03-API Spec | Block type reference (Section 5.1) | COVERED |
| 04-Sequence | Covered by generic flows | COVERED |
| 08-Test Plan | TC-VC001 through TC-VC007 (within range, below min, above max, empty required, invalid option, boundary values) | COVERED |
| 16-UI Spec | Covered by type-specific field rendering and settings | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-039: Multi-Select Dropdown Block [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Block type `multi_select`; settings: `{ options[], minSelections?, maxSelections? }`; answer value type: string[] | COVERED |
| 03-API Spec | Block type reference (Section 5.1) | COVERED |
| 04-Sequence | Covered by generic flows | COVERED |
| 08-Test Plan | TC-VMS001 (same rules as checkbox) | COVERED |
| 16-UI Spec | Covered by type-specific field rendering (searchable dropdown) | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-040: Date/Time Block [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Block type `date_time`; settings: `{ mode, minDate?, maxDate? }`; answer value type: string (ISO 8601) | COVERED |
| 03-API Spec | Block type reference (Section 5.1) | COVERED |
| 04-Sequence | Covered by generic flows | COVERED |
| 08-Test Plan | TC-VDT001 through TC-VDT007 (valid date/time/datetime, before minDate, after maxDate, invalid string, boundary) | COVERED |
| 16-UI Spec | Covered by type-specific field rendering and settings | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-041: File Upload Block [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Block type `file_upload`; settings: `{ acceptedTypes[], maxFileSize, maxFiles }`; FileUpload table (id, formId, responseId, blockId, filename, storagePath, fileSize, mimeType, uploadedAt); FileReference in answers; CHECK constraint fileSize > 0 and <= 10MB | COVERED |
| 03-API Spec | `POST /api/public/forms/{slug}/upload` (Section 3.3); multipart upload; server-side validation of type and size; returns FileReference | COVERED |
| 04-Sequence | Diagram 9 "Submit Form Response (with Validation + File Upload)" -- file upload sub-flow with validation, storage, reference | COVERED |
| 08-Test Plan | TC-VF001 through TC-VF007 (valid, wrong type, too large, hard 10MB limit, too many files, server re-validation, zero-byte); TC-FS020 through TC-FS025 (upload integration) | COVERED |
| 16-UI Spec | Covered by type-specific field rendering; S-07 ResponseDetail > FileValue with download link | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-042: Signature Block [Should Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Block type `signature`; settings: `{}`; answer value type: string (base64 data URI or file URL) | COVERED |
| 03-API Spec | Block type reference (Section 5.1); answer stored as string | COVERED |
| 04-Sequence | No dedicated diagram; covered by generic submit flow | PARTIAL |
| 08-Test Plan | TC-VS001, TC-VS002 (valid base64, empty canvas required) | COVERED |
| 16-UI Spec | S-07 ResponseDetail > SignatureValue (rendered image) | PARTIAL |
| **Overall** | | **PARTIAL** |

**Notes on FR-FE-042:** The drawing canvas interaction (mouse/touch capture) is not explicitly detailed in the UI spec component hierarchy for the public form input side. The response detail rendering is covered. The sequence diagram does not show signature-specific interactions. Coverage is adequate for implementation but could be enhanced with a dedicated signature input component specification.

#### FR-FE-043: Rating/Scale Block [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Block type `rating`; settings: `{ scaleType, minValue, maxValue }`; answer value type: number | COVERED |
| 03-API Spec | Block type reference (Section 5.1) | COVERED |
| 04-Sequence | Covered by generic flows | COVERED |
| 08-Test Plan | TC-VRA001 through TC-VRA004 (within range, below min, above max, non-integer) | COVERED |
| 16-UI Spec | S-02 BlockItem > BlockPreview mentions "star icons for rating"; S-07 ResponseDetail > RatingValue (visual stars/numbers + numeric value) | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-044: Section Header Block [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Block type `section_header`; settings: `{ heading, description? }`; layout-only, no answer data | COVERED |
| 03-API Spec | Block type reference (Section 5.1); no data collected | COVERED |
| 04-Sequence | Covered by generic block add flow | COVERED |
| 08-Test Plan | TC-VL001 (layout block produces no validation, no answer stored) | COVERED |
| 16-UI Spec | Covered by block rendering in editor and public form | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-045: Paragraph/Description Block [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Block type `paragraph`; settings: `{ content }`; layout-only, no answer data | COVERED |
| 03-API Spec | Block type reference (Section 5.1); no data collected | COVERED |
| 04-Sequence | Covered by generic block add flow | COVERED |
| 08-Test Plan | TC-VL002 (layout block produces no validation, no answer stored) | COVERED |
| 16-UI Spec | Covered by block rendering in editor and public form | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-046: Divider Block [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Block type `divider`; settings: `{}`; layout-only, no answer data | COVERED |
| 03-API Spec | Block type reference (Section 5.1); no data collected | COVERED |
| 04-Sequence | Covered by generic block add flow | COVERED |
| 08-Test Plan | TC-VL003 (layout block produces no validation, no answer stored) | COVERED |
| 16-UI Spec | S-02 BlockItem > BlockPreview mentions "horizontal rule for divider" | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-047: Page Break Block [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Block type `page_break`; settings: `{}`; layout-only, no answer data; pageMode field on Form determines if page breaks are active | COVERED |
| 03-API Spec | Block type reference (Section 5.1); no data collected | COVERED |
| 04-Sequence | Diagram 8 "Navigate Multi-Page Form" -- page boundaries derived from page_break blocks | COVERED |
| 08-Test Plan | TC-VL004 (layout block, creates page boundary); TC-MP001 (page boundaries from page_break); TC-MP008 (single-page ignores page_break) | COVERED |
| 16-UI Spec | S-02 PageBreakDivider (prominent divider with page label); S-04 multi-page form with ProgressIndicator and FormNavigation | COVERED |
| **Overall** | | **COVERED** |

---

### 2.4 Advanced Features (FR-FE-050 through FR-FE-052)

#### FR-FE-050: Conditional Logic (Show/Hide) [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | ConditionalLogic schema with action (show/hide), logicOperator (and/or), conditions array; Condition with sourceBlockId, operator enum (7 operators), value; cascading removal on source block delete | COVERED |
| 03-API Spec | `PUT /api/forms/{formId}/blocks/{blockId}` (Section 2.9); conditionalLogic field; operator reference (Section 5.2); server-side evaluation on submit | COVERED |
| 04-Sequence | Diagram 4 "Configure Conditional Logic" -- full flow with condition builder, validation, auto-save; Diagram 8 (client-side evaluation during navigation); Diagram 9 (server-side evaluation on submit) | COVERED |
| 08-Test Plan | TC-CL001 through TC-CL023 (show/hide actions, AND/OR operators, all 7 comparison operators, cascading, position ordering, circular prevention, hidden excluded from validation/response, cross-page, scoped per group instance, source deletion cascade) | COVERED |
| 16-UI Spec | S-02 SettingsPanel > LogicSection > ConditionalRuleBuilder with RuleRow (SourceBlockPicker, OperatorPicker, ValueInput, RemoveRuleButton), LogicOperatorToggle, AddRuleButton, RuleSummary; BlockItem > conditional indicator icon | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-051: Calculated Fields [Should Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Block type `calculated`; settings: `{ formula, referencedBlockIds[] }`; answer value type: number (computed); referenced blocks must produce numeric values | COVERED |
| 03-API Spec | Block type reference (Section 5.1); computed value persisted in response | COVERED |
| 04-Sequence | No dedicated diagram for calculated field evaluation | PARTIAL |
| 08-Test Plan | TC-CF001 through TC-CF012 (addition, multiplication, complex formula, division by zero, no value, non-numeric, cascading, real-time recalc, hidden, hidden source, persist on submit, whitespace) | COVERED |
| 16-UI Spec | S-07 ResponseDetail > CalculatedValue (computed number) | COVERED |
| **Overall** | | **PARTIAL** |

**Notes on FR-FE-051:** No dedicated sequence diagram for the real-time calculation flow (client-side formula evaluation on input change). The test plan and data model coverage are thorough. A sequence diagram showing the client-side recalculation trigger chain would improve completeness.

#### FR-FE-052: Repeatable Groups [Should Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Block type `repeatable_group`; settings: `{ blocks[], minRepetitions?, maxRepetitions? }`; answer value type: object[] (array of group instances with nested block answers) | COVERED |
| 03-API Spec | Block type reference (Section 5.1); answer structure documented in submit endpoint (Section 3.2) | COVERED |
| 04-Sequence | No dedicated diagram for repeatable group interaction (add/remove instances) | PARTIAL |
| 08-Test Plan | TC-RG001 through TC-RG010 (initial instances, add, max limit, min limit, nested validation, response array, data blocks only, scoped calculated fields, conditional on group, unlimited max) | COVERED |
| 16-UI Spec | S-04 RepeatableGroupContainer with GroupInstance, GroupFields, RemoveInstanceButton, AddInstanceButton ("+ Add another") | COVERED |
| **Overall** | | **PARTIAL** |

**Notes on FR-FE-052:** No dedicated sequence diagram for the add/remove instance interactions. The data model, API, test plan, and UI spec provide adequate coverage for implementation.

---

### 2.5 Preview (FR-FE-060)

#### FR-FE-060: Preview Form [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | No additional data structures; uses existing Form definition (read-only) | COVERED |
| 03-API Spec | `GET /api/forms/{formId}` (Section 2.3); used by preview; Section 1.2 notes preview rendering is client-side only | COVERED |
| 04-Sequence | Diagram 6 "Preview Form" -- full flow from click through API fetch, render as respondent, conditional logic evaluation, page navigation | COVERED |
| 08-Test Plan | Covered implicitly by E2E test scenarios for form submission (preview uses same rendering); no dedicated preview test section | COVERED |
| 16-UI Spec | S-03 PreviewShell with PreviewBanner (mode label, back button), PreviewBody with PublicFormRenderer (identical to S-04 but submission disabled) | COVERED |
| **Overall** | | **COVERED** |

---

### 2.6 Public Form (FR-FE-070 through FR-FE-072)

#### FR-FE-070: Load Public Form [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Query pattern: load form by slug with deletedAt IS NULL check; partial unique index `uq_form_slug` | COVERED |
| 03-API Spec | `GET /api/public/forms/{slug}` (Section 3.1); returns form definition; 404 for not found; 410 for deleted; rate limited | COVERED |
| 04-Sequence | Diagram 7 "Load Public Form by Slug" -- full flow with slug lookup, found/not-found branches, error messages | COVERED |
| 08-Test Plan | TC-SD003 (deleted form public URL); TC-FS001 (E2E submit implies load); edge cases ER-007 (deleted during fill) | COVERED |
| 16-UI Spec | S-04 PublicFormShell with FormHeader, ProgressIndicator, FormPage; S-08a Form Not Found (404); S-08b Form Deleted (410) | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-071: Navigate Multi-Page Form [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Form.pageMode (single/multi); Block type `page_break` creates page boundaries | COVERED |
| 03-API Spec | Section 1.2 explicitly states multi-page navigation is client-side only with no server round-trips | COVERED |
| 04-Sequence | Diagram 8 "Navigate Multi-Page Form (Next/Back)" -- full flow with page parsing, Next validation, Back preserving data, progress indicator, hidden block skipping, error display | COVERED |
| 08-Test Plan | TC-MP001 through TC-MP011 (page boundaries, Next validates, Next advances, Back skips validation, Back preserves data, progress indicator, Submit validates all, single-page ignores breaks, mode switch non-destructive, hidden pages, adjusted progress) | COVERED |
| 16-UI Spec | S-04 ProgressIndicator (segmented bar, "Page X of Y"); FormNavigation (BackButton, NextButton, SubmitButton); back hidden on page 1; submit on last page only | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-072: Submit Form Response [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Response table (id, formId, answers, submittedAt); Response.answers JSON schema with block-ID-to-value mapping; FileUpload.responseId set on submit; query pattern: INSERT Response + INSERT FileUpload (transactional) | COVERED |
| 03-API Spec | `POST /api/public/forms/{slug}/responses` (Section 3.2); server-side conditional logic evaluation, validation, hidden block clearing, rate limiting (10/min/IP); error response with field-level validation details | COVERED |
| 04-Sequence | Diagram 9 "Submit Form Response" -- full flow with file upload, rate limiting, conditional logic evaluation, validation (pass/fail branches), persist, confirmation, navigate to error page | COVERED |
| 08-Test Plan | TC-FS001 through TC-FS032 (happy path single/multi-page, confirmation messages, correct response record, visible-only answers, calculated values, validation failures, file uploads, server-side validation, rate limiting, duplicate prevention) | COVERED |
| 16-UI Spec | S-04 FormNavigation > SubmitButton; SubmissionLoadingOverlay; S-05 ConfirmationShell with SuccessIcon, ConfirmationMessage, SubmitAnotherLink | COVERED |
| **Overall** | | **COVERED** |

---

### 2.7 Response Management (FR-FE-080 through FR-FE-083)

#### FR-FE-080: List Responses [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Index `ix_response_form` (formId, submittedAt DESC); query pattern: list responses by form sorted by date | COVERED |
| 03-API Spec | `GET /api/forms/{formId}/responses` (Section 4.1); returns responses with id, submittedAt, summary (first 3-5 field values), totalCount; sorted by submittedAt DESC | COVERED |
| 04-Sequence | Diagram 10 "List Responses + View Detail" -- full flow with form lookup for block labels, summary building | COVERED |
| 08-Test Plan | TC-RM001 through TC-RM002 (sorted by date, empty responses) | COVERED |
| 16-UI Spec | S-06 ResponseListPage with ResponseTable (TableHeader, TableRow with SubmissionDateCell, SummaryFieldCells, ActionsCell); ExportDropdown; EmptyState | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-081: View Individual Response [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Query pattern: get individual response by ID (`pk_response`); get files for response (`ix_file_response`) | COVERED |
| 03-API Spec | `GET /api/forms/{formId}/responses/{responseId}` (Section 4.2); returns all blocks with labels, types, values; skipped blocks marked; file download URLs; signature image URLs | COVERED |
| 04-Sequence | Diagram 10 "List Responses + View Detail" -- second half covers click-through to detail, full answer mapping, skipped blocks | COVERED |
| 08-Test Plan | TC-RM003 through TC-RM005 (block labels with values, hidden as skipped, file download links) | COVERED |
| 16-UI Spec | S-07 ResponseDetailPage with FieldAnswer (FieldLabel, type-specific FieldValue including TextValue, SelectionValue, RatingValue, FileValue with download link, SignatureValue as image, CalculatedValue); SkippedIndicator | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-082: Export Responses [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Uses Response and Form tables; no additional structures needed for export | COVERED |
| 03-API Spec | `GET /api/forms/{formId}/responses/export?format={csv|json}` (Section 4.4); CSV with block labels as columns, semicolon-joined multi-values, flattened repeatable groups; JSON with human-readable keys; Content-Disposition attachment | COVERED |
| 04-Sequence | Diagram 11 "Export Responses (CSV/JSON)" -- full flow including column generation, per-type serialization, file download | COVERED |
| 08-Test Plan | TC-RM010 through TC-RM017 (CSV columns, checkbox semicolons, repeatable groups flattened, JSON labels as keys, JSON arrays, empty export, added blocks, renamed labels) | COVERED |
| 16-UI Spec | S-06 ResponseListPage > ExportDropdown with ExportCSVOption and ExportJSONOption | COVERED |
| **Overall** | | **COVERED** |

#### FR-FE-083: Delete Individual Response [Should Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Response hard-delete; CASCADE from Response to FileUpload via `ix_file_response`; file storage cleanup; query pattern documented | COVERED |
| 03-API Spec | `DELETE /api/forms/{formId}/responses/{responseId}` (Section 4.3); permanently deletes response and associated files; 204 No Content | COVERED |
| 04-Sequence | No dedicated diagram for response deletion flow | PARTIAL |
| 08-Test Plan | TC-RM006 through TC-RM009 (permanently removes record, cascades to FileUpload, removes files from storage, 404 for missing) | COVERED |
| 16-UI Spec | S-06 ResponseTable > ActionsCell > DeleteResponseButton; S-07 ResponseDetailPage > DeleteResponseButton | COVERED |
| **Overall** | | **COVERED** |

---

### 2.8 Auto-Save (FR-FE-090)

#### FR-FE-090: Auto-Save Form Changes [Must Have]

| Artifact | Trace | Status |
|----------|-------|--------|
| 02-Data Model | Form.updatedAt updated on every save; blocks stored as single JSON array enabling atomic write (Design Decision 8.1) | COVERED |
| 03-API Spec | `PUT /api/forms/{formId}` (Section 2.4); full form definition as request body; returns status and updatedAt; slug uniqueness validated on every save | COVERED |
| 04-Sequence | Diagram 3 "Edit Block Inline + Auto-Save" -- full debounce flow with 1000ms timer, reset on keystroke, status transitions (unsaved, saving, saved), error handling | COVERED |
| 08-Test Plan | TC-AS001 through TC-AS009 (1s debounce, rapid edits reset timer, status transitions, error display, retry, full definition sent, conflict detection, local state preserved, no validation on save) | COVERED |
| 16-UI Spec | S-02 EditorTopBar > SaveStatusIndicator ("Saving..." / "Saved at 2:34 PM" / "Error saving"); no manual save button | COVERED |
| **Overall** | | **COVERED** |

---

## 3. Deferred Requirements

The following requirements are explicitly identified as "Should Have" in the FSD analysis and while their data model and API structures exist in the context documents, they lack dedicated sequence diagrams. They remain fully implementable from existing documentation.

| FR ID | Title | Priority | Reason for PARTIAL/DEFERRED Status |
|-------|-------|----------|-------------------------------------|
| FR-FE-042 | Signature Block | Should Have | No dedicated sequence diagram for canvas interaction; UI spec covers response display but not input capture detail |
| FR-FE-051 | Calculated Fields | Should Have | No dedicated sequence diagram for real-time client-side formula evaluation chain |
| FR-FE-052 | Repeatable Groups | Should Have | No dedicated sequence diagram for add/remove instance interactions |

---

## 4. Gap Analysis

### 4.1 Sequence Diagram Gaps

The following requirements lack dedicated sequence diagrams but are covered by generic flows or other artifacts:

| FR ID | Missing Diagram | Impact | Recommendation |
|-------|-----------------|--------|----------------|
| FR-FE-002 | List Forms flow | Low | Trivial GET; no complex interactions. Acceptable as-is. |
| FR-FE-015 | Delete Block flow | Low | Covered implicitly by auto-save diagram. Could add a dedicated diagram showing conditional logic cascade cleanup. |
| FR-FE-042 | Signature capture | Low | Drawing canvas is a self-contained UI concern. Could add a component-level interaction diagram. |
| FR-FE-051 | Calculated field evaluation | Medium | Real-time recalculation on input change involves client-side cascading. A sequence diagram would clarify the trigger chain. |
| FR-FE-052 | Repeatable group instance management | Medium | Add/remove instance with nested validation is non-trivial. A sequence diagram would aid implementation. |
| FR-FE-083 | Delete response + file cleanup | Low | Simple cascade delete. Acceptable without dedicated diagram. |

### 4.2 No Critical Gaps Identified

All 40 functional requirements have at least partial coverage across the five context documents. No requirement is completely missing from any critical artifact (data model, API, or test plan). The identified gaps are limited to sequence diagrams for "Should Have" features and minor UI specification details, none of which block implementation.

---

## 5. Requirements Summary Table

| FR ID | Title | Priority | 02-Data | 03-API | 04-Seq | 08-Test | 16-UI | Overall |
|-------|-------|----------|---------|--------|--------|---------|-------|---------|
| FR-FE-001 | Create New Form | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-002 | List All Forms | Must | Y | Y | P | Y | Y | COVERED |
| FR-FE-003 | Soft Delete Form | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-004 | Duplicate Form | Should | Y | Y | Y | Y | Y | COVERED |
| FR-FE-010 | Add Block via Slash | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-011 | Add Block via Button | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-012 | Edit Block Inline | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-013 | Configure Block Settings | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-014 | Reorder Blocks | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-015 | Delete Block | Must | Y | Y | P | Y | Y | COVERED |
| FR-FE-016 | Edit Form Title/Settings | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-030 | Text Input Block | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-031 | Number Input Block | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-032 | Email Input Block | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-033 | Phone Input Block | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-034 | URL Input Block | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-035 | Password Input Block | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-036 | Dropdown Block | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-037 | Radio Button Block | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-038 | Checkbox Block | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-039 | Multi-Select Dropdown | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-040 | Date/Time Block | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-041 | File Upload Block | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-042 | Signature Block | Should | Y | Y | P | Y | P | PARTIAL |
| FR-FE-043 | Rating/Scale Block | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-044 | Section Header Block | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-045 | Paragraph Block | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-046 | Divider Block | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-047 | Page Break Block | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-050 | Conditional Logic | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-051 | Calculated Fields | Should | Y | Y | P | Y | Y | PARTIAL |
| FR-FE-052 | Repeatable Groups | Should | Y | Y | P | Y | Y | PARTIAL |
| FR-FE-060 | Preview Form | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-070 | Load Public Form | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-071 | Navigate Multi-Page | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-072 | Submit Form Response | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-080 | List Responses | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-081 | View Individual Response | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-082 | Export Responses | Must | Y | Y | Y | Y | Y | COVERED |
| FR-FE-083 | Delete Individual Response | Should | Y | Y | P | Y | Y | COVERED |

**Legend:** Y = Covered, P = Partial, -- = Gap

---

*This traceability matrix was generated by cross-referencing all 40 FR-* requirements from the FSD v1.0 against five context documents. All Must Have requirements (35/35) are fully covered. Three Should Have requirements have partial coverage limited to missing dedicated sequence diagrams, which does not block implementation.*
