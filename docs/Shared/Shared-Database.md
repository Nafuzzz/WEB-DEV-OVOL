# OVOL shared database

**Week 13 group design · Draft for review · 28 December 2026**

The five features share one SQLite database. A workbook groups the uploaded files. Each file keeps at most one current extraction result. A report explains what staff need to review, and a separate Excel export contains the usable orders. Both outputs record which version of the workbook they describe.

Use this document with the Barker diagram, [system architecture](System-Architecture.md), [technology stack](Technology-Stack.md) and [Week 13 guide](https://github.com/Nafuzzz/WEB-DEV-OVOL/blob/main/docs/week-13/README.md). The diagram shows logical relationships. The tables below specify how to store them in SQLite.

## 1. Who writes what?

| Feature | Writes | Reads and handoff |
|---|---|---|
| Si Kiat · Upload and File History | Creates WORKBOOK through the shared service. Adds, replaces and removes SOURCE_FILE records. | Reads the current result and deletion flag to choose the action for each file. Passes file IDs to the controller. |
| Nafiz · PDF and Jayden · HTML | Both use the same service to save EXTRACTION_RESULT, PURCHASE_ORDER and ORDER_ITEM. Each parser handles its own format. | Read file type and version. Return partial data or a failure reason for every attempted file. |
| Skyler · Summary and Issues | Creates or refreshes REPORT and ISSUE. Records the Excel outcome returned by Jun Kang. | Checks all current results together. Supplies findings to the screen, PDF report and Excel service. |
| Jun Kang · Workbooks and Excel | Renames and deletes WORKBOOK records. Saves EXCEL_FILE after successful generation. | Reads current orders, items and validation findings. Both download buttons use the same stored export. |
| Shared workflow controller | Writes PROCESSING_RUN and PROCESSING_RUN_FILE. Coordinates workbook revision changes and result deletion flags. | Checks progress, prevents duplicate saves and decides when to validate or stop. |

These are responsibilities for the shared code. Each developer uses a separate local database with the same schema and fictional test data.

## 2. Relationships in the Barker diagram

Read each row in both directions. The parent may have the listed number of children. Each child must have one parent per listed relationship except the optional ISSUE link to SOURCE_FILE. Every issue belongs to one report and may refer to one source file. For example, an unreadable file may have a failed result with no purchase orders.

| Parent | Child | Children per parent | Foreign key on child |
|---|---|---|---|
| WORKBOOK | SOURCE_FILE | Zero or many | workbook_id |
| SOURCE_FILE | EXTRACTION_RESULT | Zero or one | file_id |
| EXTRACTION_RESULT | PURCHASE_ORDER | Zero or many | result_id |
| PURCHASE_ORDER | ORDER_ITEM | Zero or many | order_id |
| WORKBOOK | REPORT | Zero or one | workbook_id |
| SOURCE_FILE | ISSUE | Zero or many | source_file_id (optional) |
| REPORT | ISSUE | Zero or many | report_id |
| WORKBOOK | EXCEL_FILE | Zero or one | workbook_id |
| WORKBOOK | PROCESSING_RUN | Zero or many | workbook_id |
| PROCESSING_RUN | PROCESSING_RUN_FILE | Zero or many | run_id |
| SOURCE_FILE | PROCESSING_RUN_FILE | Zero or many | file_id |

A file can appear in several runs. A run can process several files. PROCESSING_RUN_FILE resolves this many-to-many relationship and records the version attempted in each run. An extraction run needs at least one selected file. A regeneration that reuses all existing results can skip extraction.

## 3. Data dictionary

**Key.** PK means primary key, the unique identifier of a row. FK means foreign key, a reference to a parent row. All fields are required unless marked **optional**. Optional values use SQL NULL. A blank quantity and a quantity of zero mean different things.

Every table except PROCESSING_RUN_FILE has an **id INTEGER PRIMARY KEY**. This common field is included here once. Each FK below references the named table's id. Both parts of the combined primary key must be non-null. Store timestamps as UTC text in ISO 8601 format. Use server-generated storage keys for private files. Never identify a file by its displayed filename alone.

### 3.1 WORKBOOK

One processing job that staff can find, rename and regenerate.

| Field | SQLite type | Rules |
|---|---|---|
| name | TEXT | Nonblank display name. Assign a default when omitted. |
| revision | INTEGER | Start at 1. Increase when the inputs or saved results change. |
| created_at | TEXT | Creation time. Renaming preserves this value and the revision. |

### 3.2 SOURCE_FILE

One uploaded original. Replacing it keeps the file ID.

| Field | SQLite type | Rules |
|---|---|---|
| workbook_id | INTEGER | FK WORKBOOK. |
| filename | TEXT | Original display name. Nonblank. Duplicates are allowed. |
| storage_key | TEXT | Unique private location key. |
| kind | TEXT | pdf or html after content validation. |
| version | INTEGER | Positive, starting at 1. Increment on replacement. |
| result_deleted | INTEGER | Boolean stored as 0 or 1. Default 0. Set to 1 only for deliberate result deletion. |
| uploaded_at | TEXT | Time the current version was uploaded. |

### 3.3 EXTRACTION_RESULT

One current attempt, including an unsuccessful attempt.

| Field | SQLite type | Rules |
|---|---|---|
| file_id | INTEGER | Unique FK SOURCE_FILE. Prevents two current results for one file. |
| version | INTEGER | Positive. Must match SOURCE_FILE.version when saved. |
| status | TEXT | Processed, Missing details or Could not extract. |
| reason | TEXT | Optional. Require a nonblank explanation for Could not extract. |

### 3.4 PURCHASE_ORDER

One header per extracted order. Optional storage lets staff review incomplete records.

| Field | SQLite type | Rules |
|---|---|---|
| result_id | INTEGER | FK EXTRACTION_RESULT. Several orders may come from one file. |
| platform | TEXT | Optional. Identifies the source layout when known. |
| po_number | TEXT | Optional. Preserve leading zeros and suffixes. Required for a usable order. |
| invoicing_po | TEXT | Optional. Check for GeBIZ orders only. |
| sub_business_unit | TEXT | Optional. Check for GeBIZ orders only. |
| address | TEXT | Optional. Delivery address. |
| contact_name | TEXT | Optional. Point of contact. |
| contact_number | TEXT | Optional. Preserve prefixes and formatting. |
| instructions | TEXT | Optional. Delivery instructions. |
| order_status | TEXT | Optional. Preserve stated cancellation or completion status. |

### 3.5 ORDER_ITEM

One product line. Standalone notes do not become items.

| Field | SQLite type | Rules |
|---|---|---|
| order_id | INTEGER | FK PURCHASE_ORDER. |
| line_no | INTEGER | Positive. The pair (order_id, line_no) must be unique across all pages of that order. |
| description | TEXT | Optional. At least one readable description is required per usable order. |
| quantity | INTEGER | Optional. Whole units only. |
| unit_price | INTEGER | Optional. Store exact cents. |
| amount | INTEGER | Optional. Store the extracted line amount in cents. |

### 3.6 REPORT

One saved validation summary per workbook, including a clean report with zero issues.

| Field | SQLite type | Rules |
|---|---|---|
| workbook_id | INTEGER | Unique FK WORKBOOK. |
| revision | INTEGER | Positive workbook revision checked. |
| generated_at | TEXT | Time of validation. |
| excel_outcome | TEXT | Proposed values Pending, Ready, Failed or Blocked. Derive Outdated from the revision. |

### 3.7 ISSUE

One finding. Snapshot labels keep the original explanation readable after replacement.

| Field | SQLite type | Rules |
|---|---|---|
| report_id | INTEGER | FK REPORT. |
| source_file_id | INTEGER | Optional FK SOURCE_FILE.id. Use ON DELETE SET NULL. Validate that the file belongs to the report workbook. |
| filename | TEXT | Nonblank filename at validation time. |
| po_number | TEXT | Optional. Blank when no PO could be read. |
| line_no | INTEGER | Optional. Positive when present. |
| field | TEXT | Optional. Affected field, such as quantity. |
| message | TEXT | Nonblank explanation and suggested action. |

### 3.8 EXCEL_FILE

One saved Excel export per workbook.

| Field | SQLite type | Rules |
|---|---|---|
| workbook_id | INTEGER | Unique FK WORKBOOK. |
| revision | INTEGER | Positive workbook revision used to generate the export. |
| storage_key | TEXT | Unique key for the saved private export. |
| generated_at | TEXT | Time of successful generation. |

### 3.9 PROCESSING_RUN

One workflow execution. A retry creates a new run.

| Field | SQLite type | Rules |
|---|---|---|
| workbook_id | INTEGER | FK WORKBOOK. |
| revision | INTEGER | Positive expected workbook revision. Reject stale writes. |
| stage | TEXT | Proposed values Extracting, Validating, Awaiting review, Generating, Completed, Failed or Cancelled. |
| attempted | INTEGER | Default 0. Count terminal file attempts once. Must be between 0 and total. |
| total | INTEGER | Number of files selected at the start. Zero or greater. |

### 3.10 PROCESSING_RUN_FILE

One selected file in one run. This table has no separate id.

| Field | SQLite type | Rules |
|---|---|---|
| run_id | INTEGER | FK PROCESSING_RUN. First part of PK. |
| file_id | INTEGER | FK SOURCE_FILE. Second part of PK. |
| file_version | INTEGER | Positive version selected for this run. Keep it unchanged after replacement. |
| status | TEXT | Pending, Processing, Completed or Failed. |

## 4. Integrity and validation

**SQLite constraints.** Enable foreign keys on every connection. Use NOT NULL, UNIQUE and CHECK for the rules above. Enforce the combined key (run_id, file_id) and unique pair (order_id, line_no). Use a partial unique index on workbook_id for runs in Extracting, Validating or Generating so two active jobs cannot update the same workbook. Index non-unique foreign keys used for joins, including PROCESSING_RUN_FILE.file_id.

**Flask checks.** Before adding a file to a run, compare the workbook IDs of the run and file. Two valid foreign keys alone do not guarantee they belong together. Before saving, check the expected workbook revision, selected file version and run state. Store the result, its orders and items, the terminal file status and progress update in one transaction. If any part fails, roll back the entire change.

**Revision rule proposed for review.** Assign one new revision when a change invalidates existing output. A run that changes results reserves that revision once before processing. Its own individual file saves keep the same revision. If another action changes the revision, reject remaining stale writes. Renaming and downloading leave the revision unchanged. A report or export whose revision differs from the workbook is Outdated.

**Order checks.** A usable order needs a PO number and at least one readable item description. For the reconstructed HTML example, use Order No. as the PO number. Keep Customer Ref and Invoice No. distinct. Flag missing delivery, contact and item details for review. Check the two GeBIZ-only fields only when applicable. If no orders qualify, block Excel generation. If some qualify, explain exclusions before staff continue.

**Number checks.** Parse numbers with Python Decimal. Accept 200.0000 units as 200 and 3.1500 dollars as 315 cents. Flag 2.5 units or 3.155 dollars and leave the invalid value blank. Never silently round or substitute zero. Display money with two decimal places in Excel.

## 5. What changes when staff take action?

| Action | Database effect |
|---|---|
| Upload | Create the workbook and accepted source rows. Start a run with one selection per accepted file. |
| Open File History | Show Open result for Processed or Missing details. Offer Retry for a failed attempt. With no result, offer Re-extract if result_deleted is 1, otherwise Extract. |
| Replace a file | Validate the replacement first. Keep the source ID, increment version, clear result_deleted and remove obsolete extracted data. Invalidate existing outputs. |
| Extract, retry or re-extract one file | Create a one-file run. Save the new attempt and clear result_deleted even if it fails. Leave previous outputs Outdated. Do not start Excel. |
| Retry affected files | Select distinct, non-null source_file_id values from current issues. Check workbook membership and eligibility. Never match by filename. Skip deliberately deleted results. After processing, validate all current results together. |
| Regenerate | Process replacements, reuse unchanged results and explain any deliberately excluded files. Refresh the report. Save the new export only after successful generation and a final revision check. |
| Delete a result | Remove the result, orders and items. Keep the source, set result_deleted to 1 and invalidate outputs. Only explicit re-extraction or replacement clears this exclusion. |
| Delete a source | Remove its original, result, orders, items and dependent run selections. Keep the workbook. Preserve completed run counters as historical totals. Block deletion while a run is processing. |
| Delete a report | Remove its issues and the report only. Keep the workbook, originals, results and Excel export. |
| Delete a workbook | Confirm the workbook name and file count. Block deletion during active processing. Permanently remove all ten tables’ rows for that workbook, clean up its private files and clear stale session references. Other workbooks and downloaded copies remain untouched. |

Use cascading deletion for all relationships in section 2 except SOURCE_FILE to ISSUE. Deleting a file clears ISSUE.source_file_id and preserves the snapshot filename. Deleting its report still removes the issue. Deleting a child never deletes its parent. Changing a result or source must also invalidate the workbook through the service. Database cascades cannot remove physical files. Record pending cleanup durably before removing file references and retry failed cleanup separately.

## 6. Worked checks for Workbook 12

| Step | Expected outcome |
|---|---|
| Process School-A.pdf with a missing quantity, School-B.html with a complete order and unreadable School-C.pdf | Three attempts, two usable orders assuming both have a PO number and description, one failed result. Record the missing quantity and unreadable file separately. Show review before Excel. |
| Retry A and C | The new run contains two selection rows. Keep B’s result. Refreshing after A finishes resumes at C. A repeated completion request cannot increment attempted twice. |
| Both retries succeed with complete data | Recheck A, B and C. If no issues remain, save a clean report and generate one current export. |
| Delete A’s result and regenerate | A stays in File History with Re-extract. Regeneration excludes A and explains why. It cannot silently recreate A’s result. |
| All remaining orders lack a number or readable description | Save the report and block generation. An earlier export must not appear current. |

## 7. Second normal form check

A candidate key is a minimal set of fields that uniquely identifies a row. Second normal form (2NF) requires each non-key field to depend on the whole of every candidate key.

| Tables | Candidate keys and reasoning |
|---|---|
| WORKBOOK, PURCHASE_ORDER, ISSUE, PROCESSING_RUN | Each uses id alone. Names, PO numbers and messages can repeat. |
| SOURCE_FILE, EXTRACTION_RESULT, REPORT, EXCEL_FILE | Each has id. SOURCE_FILE also has storage_key, EXTRACTION_RESULT has file_id, REPORT has workbook_id, and EXCEL_FILE has both workbook_id and storage_key as separate unique identifiers. All are single-field keys. |
| ORDER_ITEM | Either id or (order_id, line_no) identifies the line. Its description, quantity, unit price and amount depend on the specific line within that order. |
| PROCESSING_RUN_FILE | Only (run_id, file_id) identifies the selection. The attempted version and outcome can differ across runs for the same file and across files in the same run. |

The proposed keys support 2NF. The run counters are stored summaries. Update them in the same transaction as the selection status and test them against the selected rows before any source deletion.

## 8. Agreed rules and acceptance checks

| Scenario | Expected behaviour |
|---|---|
| Two files named School-A.pdf have IDs 1 and 2. Only file 2 has two issues. | Store 2 on both issues. Retry file 2 once. A missing link never triggers a filename search. |
| Staff delete file 2 after a completed run showed 3/3. | Keep the original 3/3 counters. Remove file 2 and its run selections. Clear its issue links but keep the displayed filename on the outdated report until it is refreshed or deleted. |
| Staff replace a file while reviewing a report. | Cancel the pending review, increment the workbook revision and mark previous outputs Outdated. Disable Continue to Excel and group retry. Offer Regenerate workbook. |
| A second tab submits the earlier report. | Flask rejects the stale request with HTTP 409 even if the button still appears enabled. Regeneration checks current results again before allowing export. |

**AI collaboration record.** ChatGPT prepared this draft from OVOL-Barker.drawio, OVOL-Design-Review.md, System-Architecture.md, Technology-Stack.md and the GitHub Week 13 guide. The stage names, revision timing and cleanup approach are proposals. Keep the original prompt, draft, student revisions and reasons. Student self-check, two teammate annotations and tutor Green Card remain pending.
