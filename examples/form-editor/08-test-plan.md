# Test Plan: Form Editor

**Module:** Form Editor
**Author:** Test Architect
**Date:** 2026-03-23
**Status:** Draft
**Source:** Form Editor FSD v1.0, Data Model, Business Logic Analysis, Integration Map

---

## 1. Test Strategy

### 1.1 Testing Pyramid

```
         ┌─────────┐
         │   E2E   │   ~10% of tests
         │ (Cypress/│   Critical user journeys only
         │Playwright│
         ├─────────┤
         │Integration│  ~25% of tests
         │  Tests    │  API endpoints, DB queries,
         │           │  cross-component interactions
         ├───────────┤
         │ Unit Tests │  ~65% of tests
         │            │  Business logic, validation,
         │            │  conditional engine, formula
         │            │  parser, slug generation
         └────────────┘
```

### 1.2 Tool Approach

| Layer | Tool | Purpose |
|-------|------|---------|
| Unit | Vitest / Jest | Pure logic: validation rules, conditional engine, formula parser, slug generator, export serialization |
| Integration | Vitest + Supertest (or equivalent) | API endpoint contract testing, database repository operations, file storage adapter |
| E2E | Playwright | Full browser-based user journeys across editor, preview, public form, and response management |
| Component | Testing Library (React/Vue) | UI component rendering, form interactions, settings panel behavior |
| API Contract | REST-assured or Supertest | Request/response schema validation for every endpoint |
| Performance | k6 or Artillery | Load testing submission endpoint, concurrent form access |

### 1.3 Coverage Targets

| Scope | Target | Rationale |
|-------|--------|-----------|
| Business logic (validation, conditional, calculated, slug) | >= 95% line coverage | Core invariants; any bug here corrupts data |
| API endpoints | 100% endpoint coverage, >= 90% branch coverage | Every route must be verified for success and error paths |
| Data model / repositories | >= 90% line coverage | Soft-delete filter, cascade behavior, index usage |
| UI components | >= 80% line coverage | Visual rendering; some paths covered better by E2E |
| E2E critical paths | 12-15 scenario scripts | Cover every primary user journey end-to-end |
| Overall project | >= 85% line coverage | Balanced investment across pyramid |

### 1.4 Test Data Strategy

- **Factories:** Dedicated factory functions for Form, Block, Response, FileUpload entities with sensible defaults and override capability.
- **Fixtures:** Pre-built JSON fixtures for each of the 20 block types with valid and invalid configurations.
- **Seeding:** Database seed script for integration/E2E tests producing: 5 forms (single-page, multi-page, with conditional logic, with calculated fields, with repeatable groups), 50 responses with varied answer shapes.
- **Cleanup:** Each integration test suite uses transaction rollback or database truncation to ensure isolation.

---

## 2. Test Scenarios per Feature Group

### 2.1 Form CRUD

#### 2.1.1 Create Form (FR-FE-001)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-C001 | Create new form with defaults | Unit + Integration | Form created with title "Untitled Form", empty blocks array, generated UUID, generated slug, pageMode "single", createdAt/updatedAt set |
| TC-C002 | Created form has unique slug | Integration | Slug follows pattern `untitled-form-{short-id}`, no collision with existing slugs |
| TC-C003 | Created form is immediately retrievable | Integration | GET `/api/forms/{formId}` returns the newly created form |
| TC-C004 | Creation failure returns error | Integration | Simulate DB failure; POST `/api/forms` returns 500 with error envelope |
| TC-C005 | Concurrent creation produces unique slugs | Integration | Two simultaneous POST requests produce distinct slugs |

#### 2.1.2 List Forms (FR-FE-002)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-L001 | List returns only active forms | Integration | Soft-deleted forms excluded from results |
| TC-L002 | List sorted by updatedAt DESC | Integration | Most recently modified form appears first |
| TC-L003 | List includes response count per form | Integration | Each form summary contains accurate `responseCount` |
| TC-L004 | Empty list returns empty array | Integration | No forms: returns `[]`, not error |
| TC-L005 | List reflects changes after form update | Integration | Update a form title, re-list: updated title and new updatedAt appear |

#### 2.1.3 Duplicate Form (FR-FE-004)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-D001 | Duplicate creates copy with "(Copy)" title | Integration | New form title is `"{Original Title} (Copy)"` |
| TC-D002 | Duplicate generates new ID and slug | Integration | New form has different UUID and slug from source |
| TC-D003 | Duplicate copies all blocks | Integration | Block count, types, labels, settings match source |
| TC-D004 | Duplicate remaps block IDs | Unit | All block IDs in the copy are new UUIDs, not the source IDs |
| TC-D005 | Duplicate remaps conditional logic sourceBlockIds | Unit | `conditionalLogic.conditions[].sourceBlockId` references the new block IDs |
| TC-D006 | Duplicate remaps calculated field formulas | Unit | `{oldBlockId}` references in formulas replaced with new block IDs |
| TC-D007 | Duplicate has zero responses | Integration | New form has responseCount 0 |
| TC-D008 | Duplicate of non-existent form returns 404 | Integration | POST `/api/forms/{invalid}/duplicate` returns 404 |

#### 2.1.4 Soft-Delete Form (FR-FE-003)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-SD001 | Soft-delete sets deletedAt timestamp | Integration | Form record has non-null `deletedAt` |
| TC-SD002 | Soft-deleted form excluded from list | Integration | GET `/api/forms` does not include the deleted form |
| TC-SD003 | Soft-deleted form's public URL returns gone | Integration | GET `/api/public/forms/{slug}` returns 404/410 with message "This form is no longer available" |
| TC-SD004 | Responses retained after soft-delete | Integration | Response records still exist in DB for the deleted form |
| TC-SD005 | Delete already-deleted form is idempotent or returns error | Integration | DELETE on already-deleted form returns 404 or succeeds silently |
| TC-SD006 | Cannot open editor for deleted form | Integration | GET `/api/forms/{deletedId}` returns 404 or redirect signal |

---

### 2.2 Block Management

#### 2.2.1 Add Block (FR-FE-010, FR-FE-011)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-B001 | Add block at end of empty form | Integration | Block added at position 0, form has 1 block |
| TC-B002 | Add block at specific position | Integration | Block inserted at position N, subsequent blocks shifted by +1 |
| TC-B003 | Add block with invalid type | Integration | Returns 400 with validation error |
| TC-B004 | Added block has default settings for its type | Unit | Dropdown block created with empty options array, allowOther false, etc. |
| TC-B005 | Add page_break block in single-page mode | Unit | Block is added (stored) but ignored during rendering |

#### 2.2.2 Edit Block (FR-FE-012, FR-FE-013)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-B010 | Update block label | Integration | Label persisted; auto-save triggers |
| TC-B011 | Update block settings | Integration | Settings persisted correctly for each block type |
| TC-B012 | Update non-existent block returns 404 | Integration | PUT `/api/forms/{id}/blocks/{invalid}` returns 404 |
| TC-B013 | Toggle required flag | Unit | Block `required` flips between true/false |

#### 2.2.3 Reorder Blocks (FR-FE-014)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-B020 | Move block from position 2 to position 0 | Unit + Integration | All positions recalculated correctly |
| TC-B021 | Reorder with invalid position (negative) | Integration | Returns 400 |
| TC-B022 | Reorder with position beyond array length | Integration | Block placed at end or returns 400 |
| TC-B023 | Reorder single-block form is no-op | Integration | Returns success, no change |

#### 2.2.4 Delete Block (FR-FE-015)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-B030 | Delete block removes it from form | Integration | Block count decreases by 1, positions recalculated |
| TC-B031 | Delete block cascades conditional logic cleanup | Unit | Blocks referencing deleted block have those conditions removed |
| TC-B032 | Delete source block that is sole condition removes conditionalLogic entirely | Unit | Target block's `conditionalLogic` property removed (block becomes always visible) |
| TC-B033 | Delete non-existent block returns 404 | Integration | Returns 404 |
| TC-B034 | Delete block clears calculated field references | Unit | Calculated fields referencing deleted block have formula invalidated or cleaned |

---

### 2.3 Block Type Validation (20 Types)

Each block type is tested with its type-specific validation rules. Common validation pipeline tested once, then type-specific rules per block.

#### 2.3.1 Common Validation Pipeline

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-V001 | Hidden block skips all validation | Unit | Block with conditional logic evaluating to hidden: no errors emitted, value cleared |
| TC-V002 | Layout block skips validation | Unit | section_header, paragraph, divider, page_break produce no validation errors |
| TC-V003 | Required block with empty value fails | Unit | Error: "This field is required" |
| TC-V004 | Optional block with empty value passes | Unit | No error |
| TC-V005 | Type-specific rules run only when value present | Unit | Optional field with value triggers type checks |

#### 2.3.2 text_input (FR-FE-030)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-VT001 | Valid text within length bounds | Unit | No error |
| TC-VT002 | Text below minLength | Unit | Error: "Must be at least {minLength} characters" |
| TC-VT003 | Text above maxLength | Unit | Error: "Must be no more than {maxLength} characters" |
| TC-VT004 | Exactly at minLength boundary | Unit | No error |
| TC-VT005 | Exactly at maxLength boundary | Unit | No error |
| TC-VT006 | Empty string on required field | Unit | Error: "This field is required" |

#### 2.3.3 number_input (FR-FE-031)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-VN001 | Valid number within range | Unit | No error |
| TC-VN002 | Non-numeric input (NaN) | Unit | Error: invalid number |
| TC-VN003 | Value below minValue | Unit | Error: "Value must be at least {minValue}" |
| TC-VN004 | Value above maxValue | Unit | Error: "Value must be at most {maxValue}" |
| TC-VN005 | Decimal places exceeded | Unit | Error when digits after decimal > decimalPlaces |
| TC-VN006 | Exactly at minValue boundary | Unit | No error |
| TC-VN007 | Exactly at maxValue boundary | Unit | No error |
| TC-VN008 | Zero as valid number | Unit | No error (if within range) |
| TC-VN009 | Negative numbers | Unit | Valid if within range |

#### 2.3.4 email_input (FR-FE-032)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-VE001 | Valid email (user@example.com) | Unit | No error |
| TC-VE002 | Missing @ symbol | Unit | Error: "Please enter a valid email address" |
| TC-VE003 | Missing domain | Unit | Error |
| TC-VE004 | Multiple @ symbols | Unit | Error |
| TC-VE005 | Spaces in email | Unit | Error |

#### 2.3.5 phone_input (FR-FE-033)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-VP001 | Valid phone "+1 (555) 123-4567" | Unit | No error |
| TC-VP002 | Digits only "5551234567" | Unit | No error |
| TC-VP003 | Alphabetic characters "abc123" | Unit | Error: "Please enter a valid phone number" |
| TC-VP004 | Special chars not in allowed set | Unit | Error |

#### 2.3.6 url_input (FR-FE-034)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-VU001 | Valid https URL | Unit | No error |
| TC-VU002 | Valid http URL | Unit | No error |
| TC-VU003 | Missing protocol "example.com" | Unit | Error: "Please enter a valid URL starting with http:// or https://" |
| TC-VU004 | FTP protocol | Unit | Error |

#### 2.3.7 password_input (FR-FE-035)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-VPW001 | Valid password meeting minLength | Unit | No error |
| TC-VPW002 | Password below minLength | Unit | Error |
| TC-VPW003 | Password stored as plain text | Unit | Value in response is unhashed string |

#### 2.3.8 dropdown (FR-FE-036)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-VD001 | Valid option selected | Unit | No error |
| TC-VD002 | Value not in options (allowOther=false) | Unit | Error |
| TC-VD003 | "Other" custom text (allowOther=true) | Unit | No error if non-empty |
| TC-VD004 | Required dropdown with no selection | Unit | Error: "This field is required" |

#### 2.3.9 radio (FR-FE-037)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-VR001 | Valid option selected | Unit | No error |
| TC-VR002 | Invalid option value | Unit | Error |
| TC-VR003 | "Other" with allowOther enabled | Unit | No error if non-empty text |

#### 2.3.10 checkbox (FR-FE-038)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-VC001 | Selections within min/max range | Unit | No error |
| TC-VC002 | Selections below minSelections | Unit | Error |
| TC-VC003 | Selections above maxSelections | Unit | Error |
| TC-VC004 | Empty array on required field | Unit | Error |
| TC-VC005 | Invalid option value in array | Unit | Error |
| TC-VC006 | Exactly at minSelections boundary | Unit | No error |
| TC-VC007 | Exactly at maxSelections boundary | Unit | No error |

#### 2.3.11 multi_select (FR-FE-039)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-VMS001 | Same rules as checkbox | Unit | Same behavior as checkbox validation |

#### 2.3.12 date_time (FR-FE-040)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-VDT001 | Valid date in "date" mode | Unit | No error |
| TC-VDT002 | Valid time in "time" mode | Unit | No error |
| TC-VDT003 | Valid datetime in "datetime" mode | Unit | No error |
| TC-VDT004 | Date before minDate | Unit | Error |
| TC-VDT005 | Date after maxDate | Unit | Error |
| TC-VDT006 | Invalid date string | Unit | Error |
| TC-VDT007 | Exactly at minDate boundary | Unit | No error |

#### 2.3.13 file_upload (FR-FE-041)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-VF001 | Valid file type and size | Integration | No error, file stored |
| TC-VF002 | File type not in acceptedTypes | Integration | Error: invalid file type |
| TC-VF003 | File exceeds maxFileSize | Integration | Error: file too large |
| TC-VF004 | File exceeds 10MB hard limit (C-003) | Integration | Error even if block allows larger |
| TC-VF005 | Number of files exceeds maxFiles | Integration | Error |
| TC-VF006 | Server-side re-validation after client upload | Integration | Server rejects invalid file even if client allowed it |
| TC-VF007 | Zero-byte file | Integration | Rejected by CHECK constraint (fileSize > 0) |

#### 2.3.14 signature (FR-FE-042)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-VS001 | Non-empty canvas data (valid base64) | Unit | No error |
| TC-VS002 | Empty canvas on required field | Unit | Error: "This field is required" |

#### 2.3.15 rating (FR-FE-043)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-VRA001 | Value within [minValue, maxValue] | Unit | No error |
| TC-VRA002 | Value below minValue | Unit | Error |
| TC-VRA003 | Value above maxValue | Unit | Error |
| TC-VRA004 | Non-integer when scale expects integers | Unit | Error |

#### 2.3.16 section_header (FR-FE-044)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-VL001 | Layout block produces no validation | Unit | No error, no answer stored |

#### 2.3.17 paragraph (FR-FE-045)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-VL002 | Layout block produces no validation | Unit | No error, no answer stored |

#### 2.3.18 divider (FR-FE-046)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-VL003 | Layout block produces no validation | Unit | No error, no answer stored |

#### 2.3.19 page_break (FR-FE-047)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-VL004 | Layout block produces no validation; creates page boundary in multi mode | Unit | No error, page split occurs |

#### 2.3.20 calculated (FR-FE-051)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-VCA001 | Read-only: no respondent validation | Unit | No validation errors emitted |
| TC-VCA002 | Referenced block yields NaN: display "--" | Unit | Result is "--" or 0 |
| TC-VCA003 | Division by zero: display "--" | Unit | Result is "--", not Infinity |

#### 2.3.21 repeatable_group (FR-FE-052)

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-VRG001 | Instances within [minRepetitions, maxRepetitions] | Unit | No error |
| TC-VRG002 | Instances below minRepetitions | Unit | Error: "At least {minRepetitions} entries are required" |
| TC-VRG003 | Nested block validation per instance | Unit | Errors attributed to specific instance and block |
| TC-VRG004 | Page breaks not allowed inside group | Unit | Editor rejects inserting page_break into group |

---

### 2.4 Conditional Logic

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-CL001 | Show action: conditions met -> block visible | Unit | Block renders |
| TC-CL002 | Show action: conditions not met -> block hidden | Unit | Block hidden, value cleared |
| TC-CL003 | Hide action: conditions met -> block hidden | Unit | Block hidden, value cleared |
| TC-CL004 | Hide action: conditions not met -> block visible | Unit | Block renders |
| TC-CL005 | AND operator: all conditions must be true | Unit | Partial match = false |
| TC-CL006 | OR operator: any condition true suffices | Unit | Single match = true |
| TC-CL007 | equals operator with string value | Unit | Exact match required |
| TC-CL008 | not_equals operator | Unit | Inverse of equals |
| TC-CL009 | contains operator on string | Unit | Substring match |
| TC-CL010 | contains operator on array (checkbox) | Unit | Array includes value |
| TC-CL011 | greater_than operator on number | Unit | Numeric comparison |
| TC-CL012 | less_than operator on number | Unit | Numeric comparison |
| TC-CL013 | is_empty on null/undefined/""/[] | Unit | All empty variants return true |
| TC-CL014 | is_not_empty inverse | Unit | Non-empty values return true |
| TC-CL015 | Cascading: C depends on B depends on A | Unit | Hiding A hides B (value cleared), which hides C (value cleared) |
| TC-CL016 | Value clearing on hide propagates cascading re-evaluation | Unit | Clearing B's value triggers C's re-evaluation |
| TC-CL017 | Source block must precede target (position ordering) | Unit | Editor rejects condition referencing a later block |
| TC-CL018 | Circular dependency prevention | Unit | Cannot create cycle due to position constraint |
| TC-CL019 | Hidden block excluded from validation | Unit | Required hidden block does not produce error |
| TC-CL020 | Hidden block excluded from submitted response | Unit | Answer key absent for hidden blocks |
| TC-CL021 | Cross-page conditional logic (block on page 3 depends on page 1) | E2E | Changing page 1 answer hides block on page 3 |
| TC-CL022 | Conditional logic within repeatable group scoped per instance | Unit | Instance 1's condition does not affect instance 2 |
| TC-CL023 | Source block deletion cascades condition removal | Unit | After deleting source, dependent block's conditionalLogic cleaned |

---

### 2.5 Calculated Fields

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-CF001 | Simple addition: `{a} + {b}` | Unit | Correct sum |
| TC-CF002 | Multiplication: `{a} * {b}` | Unit | Correct product |
| TC-CF003 | Complex formula with parentheses: `({a} + {b}) * {c}` | Unit | Operator precedence respected |
| TC-CF004 | Division by zero | Unit | Result is "--" |
| TC-CF005 | Referenced block has no value | Unit | Substitutes 0; displays "--" |
| TC-CF006 | Referenced block has non-numeric value | Unit | Treats as 0; displays "--" |
| TC-CF007 | Cascading: calc field B references calc field A | Unit | B recalculates when A changes |
| TC-CF008 | Recalculation on every input change | Component | Value updates in real-time |
| TC-CF009 | Hidden calculated field: value cleared | Unit | Conditional logic hides calc field; value not in response |
| TC-CF010 | Source block hidden: treated as 0 | Unit | Formula uses 0 for hidden source |
| TC-CF011 | Calculated value persisted in response on submit | Integration | `answers[calcBlockId]` contains numeric result |
| TC-CF012 | Formula tokenization handles whitespace | Unit | `{a}  +  {b}` parsed correctly |

---

### 2.6 Repeatable Groups

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-RG001 | Initial render shows minRepetitions instances | Component | Default 1 instance rendered |
| TC-RG002 | "+ Add another" adds an instance | Component | Instance count increases by 1 |
| TC-RG003 | "+ Add another" hidden at maxRepetitions | Component | Button disabled/hidden when limit reached |
| TC-RG004 | "Remove" button hidden at minRepetitions | Component | Cannot remove below minimum |
| TC-RG005 | Nested validation per instance | Unit | Each instance validated independently; errors tagged with instance index |
| TC-RG006 | Response stores array of objects | Integration | `answers[groupId]` is array of `{nestedBlockId: value}` objects |
| TC-RG007 | Group must contain at least one data block | Unit | Editor rejects group with only layout blocks |
| TC-RG008 | Calculated field inside group scoped to instance | Unit | Formula references resolve within same instance |
| TC-RG009 | Conditional logic can show/hide entire group | Unit | External condition hides the whole group |
| TC-RG010 | maxRepetitions null means unlimited | Unit | No upper bound check applied |

---

### 2.7 Multi-Page Navigation + Per-Page Validation

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-MP001 | Page boundaries derived from page_break blocks | Unit | `[A, B, page_break, C]` yields 2 pages: `[[A,B], [C]]` |
| TC-MP002 | Next button validates current page only | E2E | Required field on page 1 empty: error shown, stays on page 1 |
| TC-MP003 | Next button advances on valid page | E2E | All required fields filled: moves to page 2 |
| TC-MP004 | Back button skips validation | E2E | Navigate back freely without validation |
| TC-MP005 | Back button preserves entered data | E2E | Return to previous page: values intact |
| TC-MP006 | Progress indicator shows "Page X of Y" | Component | Correct page numbers displayed |
| TC-MP007 | Submit validates ALL pages | E2E | Error on page 1 while on page 3: navigates to page 1 with errors |
| TC-MP008 | Single-page mode ignores page_break blocks | Unit | All blocks render on one page |
| TC-MP009 | Page mode switch multi->single is non-destructive | Integration | Page breaks retained in blocks array but ignored |
| TC-MP010 | All blocks on a page hidden by conditional logic | Unit | Page skipped or shown empty (recommended: skip) |
| TC-MP011 | Progress calculation adjusts for skipped pages | Unit | `totalPages` excludes empty pages |

---

### 2.8 Form Submission

#### 2.8.1 Happy Path

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-FS001 | Submit valid single-page form | E2E | Response persisted, confirmation message shown |
| TC-FS002 | Submit valid multi-page form | E2E | All pages validated, response persisted |
| TC-FS003 | Custom confirmation message displayed | E2E | Form's `confirmationMessage` shown, not default |
| TC-FS004 | Default confirmation when custom is null | E2E | "Thank you for your response!" shown |
| TC-FS005 | Response record created with correct formId and timestamp | Integration | DB record matches expectations |
| TC-FS006 | Answers contain only visible block values | Integration | Hidden blocks absent from answers |
| TC-FS007 | Calculated field values persisted | Integration | `answers[calcId]` contains computed number |

#### 2.8.2 Validation Failures

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-FS010 | Required field empty: submission blocked | E2E | Validation errors shown inline |
| TC-FS011 | Type-specific validation failure | E2E | Error messages per block type |
| TC-FS012 | Multi-page: errors on earlier page | E2E | Navigates to first page with errors |
| TC-FS013 | Multiple errors across multiple pages | Integration | All errors collected; first error page shown |

#### 2.8.3 File Uploads

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-FS020 | Upload valid file during form fill | Integration | FileReference returned, stored in answer |
| TC-FS021 | Upload file exceeding size limit | Integration | 413 error with size message |
| TC-FS022 | Upload file with disallowed MIME type | Integration | 415 error with type message |
| TC-FS023 | Upload more files than maxFiles | Integration | 400 error |
| TC-FS024 | File metadata persisted in FileUpload table | Integration | Record has correct filename, storagePath, fileSize, mimeType |
| TC-FS025 | Response answers contain FileReference objects | Integration | `{fileId, filename}` structure in answers |
| TC-FS026 | Duplicate submission prevention | E2E | Submit button disabled after first click; second submit blocked |

#### 2.8.4 Server-Side Validation

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-FS030 | Server re-validates all fields (not trusting client) | Integration | Tampered request with invalid data returns 400 |
| TC-FS031 | Server evaluates conditional logic before validation | Integration | Server correctly skips hidden blocks |
| TC-FS032 | Rate limiting on submission endpoint | Integration | 11th submission within 1 minute from same IP returns 429 |

---

### 2.9 Response Management

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-RM001 | List responses for a form sorted by submittedAt DESC | Integration | Newest first |
| TC-RM002 | List responses for form with zero responses | Integration | Empty array, message "No responses yet" |
| TC-RM003 | View individual response detail | Integration | All block labels with corresponding answer values |
| TC-RM004 | Hidden blocks shown as "Skipped" in response detail | Integration | Missing answer keys displayed as skipped |
| TC-RM005 | File uploads show download links in detail view | Integration | FileReference resolved to downloadable URL |
| TC-RM006 | Delete response permanently removes record | Integration | Record gone from DB |
| TC-RM007 | Delete response cascades to FileUpload records | Integration | Associated FileUpload rows deleted |
| TC-RM008 | Delete response removes files from storage | Integration | File storage adapter `delete` called for each file |
| TC-RM009 | Delete non-existent response returns 404 | Integration | 404 error |
| TC-RM010 | Export CSV generates correct columns | Unit | "Response ID", "Submitted At" + block labels as headers |
| TC-RM011 | Export CSV serializes checkbox values as semicolon-separated | Unit | `"Red; Blue; Green"` format |
| TC-RM012 | Export CSV handles repeatable groups (flattened) | Unit | Columns: `"Group 1 > Name"`, `"Group 1 > Phone"`, etc. |
| TC-RM013 | Export JSON uses block labels as keys | Unit | Human-readable keys, not block IDs |
| TC-RM014 | Export JSON preserves array structures | Unit | Checkbox arrays, file arrays, repeatable group arrays intact |
| TC-RM015 | Export with no responses: button disabled | Component | Message "No responses to export" |
| TC-RM016 | Export handles blocks added after some responses | Unit | New column appears; older responses have empty cells |
| TC-RM017 | Export uses current block label (not historical) | Unit | Renamed field uses new name in export |

---

### 2.10 Auto-Save

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-AS001 | Edit triggers debounced save after 1 second of inactivity | Unit | Save fires 1000ms after last change |
| TC-AS002 | Rapid edits reset the debounce timer | Unit | Timer restarts on each keystroke; only one save call |
| TC-AS003 | Save status transitions: idle -> unsaved -> saving -> saved | Component | Status indicator shows correct state |
| TC-AS004 | Save failure shows "Error saving" | Component | Status shows error with retry affordance |
| TC-AS005 | Edit after error transitions back to unsaved and queues retry | Unit | Next debounce expiry retries the save |
| TC-AS006 | Save sends full form definition to server | Integration | PUT `/api/forms/{id}` body contains complete form |
| TC-AS007 | Server compares updatedAt for conflict detection | Integration | Stale `updatedAt` produces conflict response |
| TC-AS008 | Failed save does not discard local state | Component | Editor retains all local changes after network error |
| TC-AS009 | Auto-save does not validate form definition | Unit | Invalid configurations (e.g., broken formula references) saved as-is |

---

### 2.11 Slug Generation + Uniqueness

| ID | Scenario | Type | Expected Result |
|----|----------|------|-----------------|
| TC-SL001 | "Customer Feedback" -> "customer-feedback" | Unit | Correct slug |
| TC-SL002 | "My Form #1 (Test)" -> "my-form-1-test" | Unit | Special chars removed |
| TC-SL003 | "  Spaces  Everywhere  " -> "spaces-everywhere" | Unit | Trimmed, collapsed |
| TC-SL004 | "---Leading---" -> "leading" | Unit | Leading/trailing hyphens stripped |
| TC-SL005 | Empty string -> "untitled-form" | Unit | Fallback slug |
| TC-SL006 | Slug collision auto-resolves with numeric suffix | Unit | `"customer-feedback-1"` if original taken |
| TC-SL007 | Multiple collisions increment suffix | Unit | `"customer-feedback-2"` if `-1` also taken |
| TC-SL008 | Manual slug edit validates uniqueness | Integration | Conflict returns error "This URL is already taken" |
| TC-SL009 | Slug uniqueness check excludes current form | Unit | Editing own slug to same value does not conflict |
| TC-SL010 | Default slug on create includes short-id | Unit | Pattern: `"untitled-form-{8chars}"` |

---

## 3. Edge Cases Catalog

### 3.1 Boundary Conditions

| ID | Category | Edge Case | Expected Behavior |
|----|----------|-----------|-------------------|
| EC-001 | Form | Form with zero blocks submitted | Submission succeeds with empty answers `{}` or is prevented at UI level |
| EC-002 | Form | Form with maximum theoretical blocks (e.g., 500) | Performance: editor remains responsive within NFR < 100ms |
| EC-003 | Text | minLength = 0 (effectively optional length check) | No minimum enforced |
| EC-004 | Text | minLength = maxLength (exact length required) | Only exact-length strings accepted |
| EC-005 | Number | minValue = maxValue (exact value required) | Only exact value accepted |
| EC-006 | Number | decimalPlaces = 0 (integers only) | No decimal point allowed |
| EC-007 | Number | Very large numbers (Number.MAX_SAFE_INTEGER) | Handled without overflow |
| EC-008 | Checkbox | minSelections = maxSelections | Exact selection count required |
| EC-009 | Checkbox | maxSelections = total options | All options selectable (no constraint effectively) |
| EC-010 | Date | minDate = maxDate | Only one specific date selectable |
| EC-011 | File | maxFiles = 0 | Should this be blocked in editor? Edge case for validation |
| EC-012 | File | File with 0 bytes | Rejected by CHECK constraint (fileSize > 0) |
| EC-013 | Rating | minValue = maxValue (e.g., both 5) | Only one value selectable |
| EC-014 | Repeatable | minRepetitions = maxRepetitions | Fixed number of instances (no add/remove) |
| EC-015 | Repeatable | maxRepetitions = 0 | Invalid configuration; editor should prevent |
| EC-016 | Slug | Title with only special characters "!!!" | Slug becomes "untitled-form" (fallback) |
| EC-017 | Slug | Very long title (255+ chars) | Slug truncated or limited to 255 char column |
| EC-018 | Multi-page | Form with only page_break blocks (no data blocks) | All pages empty; submit with empty answers |
| EC-019 | Multi-page | Single block between two page_breaks | One block per page renders correctly |
| EC-020 | Conditional | All blocks on form hidden by conditional logic | Empty form; submit button still works with empty answers |
| EC-021 | Calculated | Self-referencing formula `{self}` | Prevented by position constraint or detected as error |
| EC-022 | Calculated | Deeply nested calculation chain (A->B->C->D->E) | All cascade correctly without stack overflow |
| EC-023 | Export | Response with unicode/emoji values | CSV properly encoded (UTF-8 BOM) |
| EC-024 | Export | Block label containing commas or quotes | CSV escapes properly |
| EC-025 | Answers | Extra keys in answers not matching any block | Ignored during response display and export |

### 3.2 Error Scenarios

| ID | Scenario | Expected Behavior |
|----|----------|-------------------|
| ER-001 | Database connection lost during form save | Auto-save shows "Error saving", local state preserved |
| ER-002 | Database connection lost during submission | 500 error, respondent sees retry option |
| ER-003 | File storage unavailable during upload | Upload endpoint returns 500, partial upload cleaned up |
| ER-004 | Corrupted JSON in Form.blocks column | Form load returns error; editor shows recovery message |
| ER-005 | Response references blocks that no longer exist in form | Display shows "Unknown field" or omits gracefully |
| ER-006 | Concurrent form edits from two browser tabs | Last-write-wins; no data corruption |
| ER-007 | Form deleted while respondent is filling it out | Submission returns 404/410; respondent sees "form no longer available" |
| ER-008 | File deleted from storage but FileUpload record remains | Download returns 404; display indicates file unavailable |
| ER-009 | Slug manually set to empty string | Rejected; slug is NOT NULL |
| ER-010 | XSS attempt in block label | Sanitized on render; no script execution |
| ER-011 | SQL injection in slug | Parameterized queries prevent injection |
| ER-012 | Extremely large JSON payload in form definition | Request size limit enforced at API layer |

### 3.3 Race Conditions

| ID | Scenario | Expected Behavior |
|----|----------|-------------------|
| RC-001 | Two auto-saves fire simultaneously | Server serializes writes; last updatedAt wins |
| RC-002 | Form soft-deleted while auto-save in flight | Save returns 404; editor redirects to form list |
| RC-003 | Block deleted while its settings panel is open | Settings panel closes or shows deleted message |
| RC-004 | File upload completes after form is deleted | Orphan file; cleanup job or immediate rejection |
| RC-005 | Simultaneous submissions for the same form | Both succeed independently; no response collision |
| RC-006 | Slug changed while respondent loads public form | Respondent on old slug sees 404; new slug works |
| RC-007 | Response deleted while export is in progress | Export may exclude the deleted response or include it (depending on timing) |
| RC-008 | Two forms created with same title simultaneously | Both get unique slugs via suffix resolution |

---

## 4. Failure Mode Analysis (FMEA)

### 4.1 Form Authoring Service

| Component | Failure Mode | Severity (1-10) | Likelihood (1-10) | Detection (1-10) | RPN | Mitigation |
|-----------|-------------|-----------------|-------------------|------------------|-----|------------|
| CreateForm | DB write failure | 7 | 2 | 2 | 28 | Return 500 with retry; client preserves intent |
| CreateForm | Slug collision on concurrent creates | 4 | 3 | 3 | 36 | Retry with incremented suffix; unique constraint catches at DB level |
| AutoSave | Network timeout | 5 | 4 | 1 | 20 | Status shows "Error saving"; retry on next edit; local state preserved |
| AutoSave | Conflict (stale updatedAt) | 6 | 2 | 2 | 24 | Show conflict indicator; allow reload or force-save |
| AutoSave | Debounce timer lost (tab crash) | 7 | 2 | 8 | 112 | Browser `beforeunload` warning if unsaved changes |
| AddBlock | Invalid block type | 3 | 1 | 1 | 3 | Validate against block type registry; return 400 |
| DeleteBlock | Orphaned conditional logic references | 8 | 3 | 3 | 72 | Cascading cleanup logic (Section 2.7 of business logic); unit tests |
| DeleteBlock | Orphaned calculated field references | 7 | 3 | 4 | 84 | Formula invalidation on block delete; unit tests |
| DuplicateForm | Failed ID remapping | 9 | 2 | 3 | 54 | Deep-clone with complete remap function; comprehensive unit tests |
| DuplicateForm | Partial copy (crash mid-operation) | 8 | 1 | 5 | 40 | Wrap in transaction; rollback on failure |
| SoftDelete | Delete form with responses orphans data | 5 | 3 | 4 | 60 | By design: responses retained; documented behavior |
| SlugGeneration | Non-URL-safe chars leak through | 6 | 2 | 2 | 24 | Regex sanitization; unit tests with unicode edge cases |
| ReorderBlocks | Position gaps or duplicates | 7 | 2 | 3 | 42 | Recalculate all positions sequentially after reorder |

### 4.2 Form Submission Service

| Component | Failure Mode | Severity (1-10) | Likelihood (1-10) | Detection (1-10) | RPN | Mitigation |
|-----------|-------------|-----------------|-------------------|------------------|-----|------------|
| LoadPublicForm | Form not found / deleted | 3 | 3 | 1 | 9 | Return 404 with user-friendly message |
| SubmitResponse | Validation bypass (client tamper) | 9 | 3 | 2 | 54 | Full server-side validation; never trust client |
| SubmitResponse | DB write failure | 8 | 2 | 2 | 32 | Return 500; respondent retries; idempotency protection |
| SubmitResponse | Partial write (response saved, files not) | 9 | 1 | 5 | 45 | Transaction wrapping: response + file records atomic |
| UploadFile | Storage full | 8 | 2 | 3 | 48 | Monitor storage; return 500 with clear message |
| UploadFile | Malicious file content (virus) | 8 | 3 | 7 | 168 | MVP: type/size validation only; future: virus scan integration |
| UploadFile | File exceeds 10MB | 3 | 4 | 1 | 12 | Server-side size check before storage |
| RateLimit | Bypass via IP spoofing | 5 | 3 | 6 | 90 | Basic IP-based; acceptable for MVP; enhance later |
| ConditionalLogicEval | Server evaluation mismatch with client | 8 | 2 | 4 | 64 | Shared evaluation library or identical algorithm; integration tests |

### 4.3 Response Management Service

| Component | Failure Mode | Severity (1-10) | Likelihood (1-10) | Detection (1-10) | RPN | Mitigation |
|-----------|-------------|-----------------|-------------------|------------------|-----|------------|
| ListResponses | Slow query at 10K responses | 5 | 3 | 3 | 45 | Composite index `ix_response_form`; monitor query time |
| ViewResponse | Block schema drift (form modified after response) | 6 | 4 | 5 | 120 | Gracefully handle missing/extra answer keys; show "Unknown" for orphans |
| DeleteResponse | File deletion fails (storage error) | 7 | 2 | 4 | 56 | Retry file deletion; mark for cleanup job if persistent failure |
| DeleteResponse | CASCADE fails (FK constraint) | 8 | 1 | 2 | 16 | Transaction; DB-level ON DELETE CASCADE |
| ExportCSV | Memory overflow on large export | 6 | 2 | 5 | 60 | Stream CSV generation; do not buffer entire dataset |
| ExportCSV | Special characters in values break CSV | 5 | 4 | 3 | 60 | Proper CSV escaping (RFC 4180); unit tests |
| ExportJSON | Circular reference in repeatable group | 7 | 1 | 4 | 28 | Flat response structure prevents circular refs |

### 4.4 Conditional Logic Engine

| Component | Failure Mode | Severity (1-10) | Likelihood (1-10) | Detection (1-10) | RPN | Mitigation |
|-----------|-------------|-----------------|-------------------|------------------|-----|------------|
| Evaluator | Circular dependency causes infinite loop | 10 | 1 | 3 | 30 | Position ordering prevents cycles; max recursion depth guard |
| Evaluator | Source block ID references non-existent block | 7 | 2 | 2 | 28 | Treat missing source as empty; log warning |
| Evaluator | Type mismatch (greater_than on string) | 5 | 3 | 4 | 60 | Type coercion or treat as false; unit tests per operator/type combination |
| ValueClearing | Cascade clearing corrupts unrelated data | 9 | 1 | 3 | 27 | Clear only the specific hidden block; comprehensive cascade tests |

### 4.5 Calculated Field Engine

| Component | Failure Mode | Severity (1-10) | Likelihood (1-10) | Detection (1-10) | RPN | Mitigation |
|-----------|-------------|-----------------|-------------------|------------------|-----|------------|
| FormulaParser | Malformed formula string | 5 | 3 | 2 | 30 | Parser returns error; display "--"; save formula as-is for editing |
| FormulaParser | Code injection via formula | 9 | 2 | 3 | 54 | Whitelist tokens: block refs, numbers, operators, parens only; never execute arbitrary expressions |
| Evaluator | Stack overflow on deep chain | 7 | 1 | 4 | 28 | Max chain depth limit (e.g., 20); error if exceeded |
| Evaluator | Floating-point precision | 4 | 5 | 5 | 100 | Round to reasonable decimal places; document behavior |

---

## 5. API Test Matrix

### 5.1 Form Authoring Endpoints

| Method | Endpoint | Scenario | Expected Status | Response Body |
|--------|----------|----------|----------------|---------------|
| POST | `/api/forms` | Create new form successfully | 201 | Form object with id, title, slug |
| POST | `/api/forms` | DB failure | 500 | `{ error, code }` |
| GET | `/api/forms` | List active forms | 200 | Array of FormSummary |
| GET | `/api/forms` | No forms exist | 200 | `[]` |
| GET | `/api/forms/{formId}` | Valid form ID | 200 | Full Form object |
| GET | `/api/forms/{formId}` | Non-existent form ID | 404 | `{ error: "Form not found" }` |
| GET | `/api/forms/{formId}` | Soft-deleted form | 404 | `{ error: "Form not found" }` |
| PUT | `/api/forms/{formId}` | Auto-save valid form definition | 200 | SaveStatus |
| PUT | `/api/forms/{formId}` | Auto-save non-existent form | 404 | `{ error }` |
| PUT | `/api/forms/{formId}` | Auto-save with stale updatedAt | 409 | `{ error: "Conflict" }` |
| PUT | `/api/forms/{formId}` | Invalid form definition body | 400 | `{ error, details }` |
| PUT | `/api/forms/{formId}/settings` | Update valid settings | 200 | Updated Form |
| PUT | `/api/forms/{formId}/settings` | Slug conflict | 409 | `{ error: "This URL is already taken" }` |
| PUT | `/api/forms/{formId}/settings` | Invalid pageMode value | 400 | `{ error, details }` |
| DELETE | `/api/forms/{formId}` | Soft-delete active form | 200 or 204 | void |
| DELETE | `/api/forms/{formId}` | Non-existent form | 404 | `{ error }` |
| DELETE | `/api/forms/{formId}` | Already deleted form | 404 | `{ error }` |
| POST | `/api/forms/{formId}/duplicate` | Duplicate active form | 201 | New Form object |
| POST | `/api/forms/{formId}/duplicate` | Duplicate non-existent form | 404 | `{ error }` |
| POST | `/api/forms/{formId}/blocks` | Add valid block type | 201 | Block object |
| POST | `/api/forms/{formId}/blocks` | Add invalid block type | 400 | `{ error }` |
| POST | `/api/forms/{formId}/blocks` | Add to non-existent form | 404 | `{ error }` |
| PUT | `/api/forms/{formId}/blocks/{blockId}` | Update block settings | 200 | Updated Block |
| PUT | `/api/forms/{formId}/blocks/{blockId}` | Update non-existent block | 404 | `{ error }` |
| DELETE | `/api/forms/{formId}/blocks/{blockId}` | Remove block | 200 or 204 | void |
| DELETE | `/api/forms/{formId}/blocks/{blockId}` | Remove non-existent block | 404 | `{ error }` |
| PUT | `/api/forms/{formId}/blocks/reorder` | Valid reorder | 200 | void |
| PUT | `/api/forms/{formId}/blocks/reorder` | Invalid position (negative) | 400 | `{ error }` |
| PUT | `/api/forms/{formId}/blocks/reorder` | Non-existent block ID | 404 | `{ error }` |

### 5.2 Form Submission Endpoints

| Method | Endpoint | Scenario | Expected Status | Response Body |
|--------|----------|----------|----------------|---------------|
| GET | `/api/public/forms/{slug}` | Valid active form | 200 | Form (respondent view, no internal IDs exposed) |
| GET | `/api/public/forms/{slug}` | Non-existent slug | 404 | `{ error: "This form doesn't exist or has been removed" }` |
| GET | `/api/public/forms/{slug}` | Soft-deleted form slug | 410 | `{ error: "This form is no longer available" }` |
| POST | `/api/public/forms/{slug}/responses` | Valid submission (all fields) | 201 | `{ responseId, confirmationMessage }` |
| POST | `/api/public/forms/{slug}/responses` | Validation failure (required field missing) | 400 | `{ error, details: [{ blockId, messages }] }` |
| POST | `/api/public/forms/{slug}/responses` | Validation failure (type-specific) | 400 | `{ error, details: [{ blockId, messages }] }` |
| POST | `/api/public/forms/{slug}/responses` | Submission to non-existent form | 404 | `{ error }` |
| POST | `/api/public/forms/{slug}/responses` | Submission to deleted form | 410 | `{ error }` |
| POST | `/api/public/forms/{slug}/responses` | Rate limit exceeded | 429 | `{ error: "Too many submissions" }` |
| POST | `/api/public/forms/{slug}/responses` | Server error during persist | 500 | `{ error }` |
| POST | `/api/public/forms/{slug}/upload` | Valid file upload | 201 | FileReference `{ fileId, filename }` |
| POST | `/api/public/forms/{slug}/upload` | File exceeds maxFileSize | 413 | `{ error: "File too large" }` |
| POST | `/api/public/forms/{slug}/upload` | File exceeds 10MB hard limit | 413 | `{ error: "File too large" }` |
| POST | `/api/public/forms/{slug}/upload` | Disallowed MIME type | 415 | `{ error: "File type not allowed" }` |
| POST | `/api/public/forms/{slug}/upload` | Upload to non-existent form | 404 | `{ error }` |
| POST | `/api/public/forms/{slug}/upload` | Storage unavailable | 500 | `{ error }` |

### 5.3 Response Management Endpoints

| Method | Endpoint | Scenario | Expected Status | Response Body |
|--------|----------|----------|----------------|---------------|
| GET | `/api/forms/{formId}/responses` | List responses (has data) | 200 | Array of ResponseSummary sorted by submittedAt DESC |
| GET | `/api/forms/{formId}/responses` | List responses (no data) | 200 | `[]` |
| GET | `/api/forms/{formId}/responses` | Non-existent form | 404 | `{ error }` |
| GET | `/api/forms/{formId}/responses/{responseId}` | Valid response | 200 | Full response detail with block labels |
| GET | `/api/forms/{formId}/responses/{responseId}` | Non-existent response | 404 | `{ error }` |
| GET | `/api/forms/{formId}/responses/{responseId}` | Response belongs to different form | 404 | `{ error }` |
| DELETE | `/api/forms/{formId}/responses/{responseId}` | Delete valid response | 200 or 204 | void |
| DELETE | `/api/forms/{formId}/responses/{responseId}` | Delete non-existent response | 404 | `{ error }` |
| GET | `/api/forms/{formId}/responses/export?format=csv` | Export CSV with responses | 200 | CSV file download (`Content-Type: text/csv`) |
| GET | `/api/forms/{formId}/responses/export?format=json` | Export JSON with responses | 200 | JSON file download (`Content-Type: application/json`) |
| GET | `/api/forms/{formId}/responses/export?format=csv` | Export with no responses | 200 or 204 | Empty CSV with headers only, or error indicating no data |
| GET | `/api/forms/{formId}/responses/export?format=invalid` | Invalid format parameter | 400 | `{ error: "Invalid export format" }` |
| GET | `/api/forms/{formId}/responses/export` | Missing format parameter | 400 | `{ error: "Format parameter required" }` |
| GET | `/api/forms/{formId}/responses/export?format=csv` | Non-existent form | 404 | `{ error }` |

---

## 6. E2E Critical Path Scenarios

These are the 15 end-to-end test scripts that cover the primary user journeys.

| # | Journey | Steps | Key Assertions |
|---|---------|-------|----------------|
| 1 | Create and edit a form | Create form -> rename title -> add 3 blocks -> configure settings -> verify auto-save | Form persisted with correct blocks and title |
| 2 | Slash command block insertion | Open editor -> type "/" -> filter -> select block -> verify insertion | Block appears at correct position; settings panel opens |
| 3 | Drag reorder blocks | Create form with 4 blocks -> drag block 3 to position 1 -> verify order | Positions updated; auto-save triggers |
| 4 | Conditional logic show/hide | Create form with dropdown + text field -> configure "show when dropdown = X" -> preview -> select X -> verify text appears -> select Y -> verify text hidden | Dynamic visibility + value clearing |
| 5 | Multi-page form flow | Create multi-page form (3 pages) -> preview -> fill page 1 -> next -> fill page 2 -> back -> verify data preserved -> next -> next -> submit | Progress indicator, navigation, per-page validation |
| 6 | Calculated fields live update | Create form with price, quantity, calculated total -> preview -> enter values -> verify total updates | Real-time calculation |
| 7 | Repeatable group add/remove | Create form with repeatable group (min 1, max 3) -> preview -> add instance -> remove instance -> validate | Instance management, nested validation |
| 8 | Public form submission (happy path) | Create form -> get slug -> open public URL -> fill all fields -> submit -> verify confirmation | Full respondent journey |
| 9 | Public form validation failures | Open public form with required fields -> submit empty -> verify errors -> fix errors -> submit -> verify success | Inline error display, error resolution |
| 10 | File upload and submission | Create form with file upload block -> open public form -> upload valid file -> upload invalid file -> verify errors -> submit with valid file | File validation, upload, submission |
| 11 | Response management lifecycle | Create form -> submit 3 responses -> view response list -> view detail -> delete one -> verify list updated | Response CRUD |
| 12 | CSV export | Create form -> submit responses with varied data types -> export CSV -> verify columns and values | Export correctness |
| 13 | JSON export | Same as above for JSON format -> verify structure | Export correctness |
| 14 | Duplicate form with conditional logic | Create form with conditional logic + calculated fields -> duplicate -> verify all references remapped -> edit duplicate independently | Remap integrity |
| 15 | Soft-delete and public URL disabled | Create form -> submit response -> soft-delete -> verify form gone from list -> verify public URL shows "no longer available" -> verify responses retained in DB | Soft-delete behavior |

---

*This test plan is derived from the Form Editor FSD v1.0, data model, business logic analysis, and integration map (2026-03-23).*
