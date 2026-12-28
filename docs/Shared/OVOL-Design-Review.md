# OVOL | High-level design for team review
Draft 4 · 27 December 2026 · **Awaiting student checks, two peer annotations and tutor Green Card**

ChatGPT assisted with every section. Preserve this draft alongside the team's revised version. This is planning material. No implementation or sign-off is implied.

## 1. Architecture and deployment

One Flask application runs locally on the demonstration laptop. Each developer has a private database and private file directory. A browser session remembers the current workbook and progress run. Saved results come from the database so users can reopen earlier work. Session state alone does not grant access to private data.

```mermaid
flowchart TD
  A[Responsive browser and Jinja views] --> B[Flask feature controllers]
  B --> C[Upload and File History]
  C --> D[Shared workflow controller]
  D --> E[PDF service]
  D --> F[HTML service]
  E --> G[Saved results in SQLite]
  F --> G
  G --> H[Validation and report]
  H --> I{Usable orders?}
  I -->|None| J[Review and retry]
  I -->|Issues| J
  I -->|Clean| K[Excel service]
  J -->|Retry affected files| D
  J -->|Continue with usable orders| K
  K --> L[Private Excel storage]
  L --> M[Update report and enable download]
  B --> N[Workbook management]
  N -->|Regenerate| D
  N -->|Confirm deletion while idle| O[Remove workbook data and stored files]
```

Both extractors return the same order and item fields. One controller counts each attempted file once, including failures. Wait for every attempt before checking the combined results. Keep generation failures visible with a retry action. A repeated click must not create a second workbook.

For a classroom demo, process one file per request and show saved progress after each response. For larger workloads consider a background worker and server database. Keep originals and exports outside static assets. Validate file type and size, generate private storage names, escape extracted text, never execute uploaded HTML and write untrusted spreadsheet text as literal values. Use synthetic examples in GitHub.

## 2. Technology choices

| Choice | Reason |
|---|---|
| Python classes, Flask and Jinja2 | Required by guidebook pages 4–5. Model classes represent stored records. Controllers handle requests. Service classes perform extraction, checks and generation. |
| SQLite with Flask-SQLAlchemy | SQLite stores data in one local file. The optional library maps Python objects to tables, reducing repeated database code across five features. Enable foreign keys on each connection. |
| Bootstrap 5, shared custom CSS and limited JavaScript | Use Bootstrap for responsive layouts, tables, dialogs, dropdowns and progress bars. Use JavaScript to update extraction progress and handle page actions. |
| pdfplumber and BeautifulSoup | Extract PDF text and parse HTML locally. Test layout support separately. Use a reconstructed HTML test file based on the two JPGs. Original HTML markup is unavailable. |
| openpyxl and ReportLab | Produce editable Excel files and downloadable PDF issue reports locally. |

## 3. Proposed shared database

PK identifies a row. FK links a row to another table. Each table has an integer primary key except ProcessingRunFile, which uses two foreign keys together. References are required integer foreign keys unless marked optional. Store dates as UTC ISO text. Use text for phone and PO numbers to preserve prefixes. Use integer quantities and integer cents for exact two-place money values. Missing fields use NULL. Zero is a value.

| Table | Fields besides id | Rules |
|---|---|---|
| Workbook | name TEXT, revision INTEGER, created_at TEXT | Nonblank name. Revision increases after input changes. Permanent deletion removes this row. |
| SourceFile | workbook_id FK Workbook, filename TEXT, storage_key TEXT unique, kind TEXT, version INTEGER, result_deleted BOOLEAN DEFAULT FALSE, uploaded_at TEXT | PDF or HTML. Replacement increments version. |
| ExtractionResult | file_id FK SourceFile unique, version INTEGER, status TEXT, reason TEXT optional | One current attempt per file. Only matching versions count. Without an attempt, show Result deleted if flagged, otherwise Not processed. |
| PurchaseOrder | result_id FK ExtractionResult, platform TEXT, po_number TEXT, invoicing_po TEXT, sub_business_unit TEXT, address TEXT, contact_name TEXT, contact_number TEXT, instructions TEXT, order_status TEXT | Extracted fields may be missing. Keep suffixes. Check GeBIZ-specific fields only for GeBIZ. |
| OrderItem | order_id FK PurchaseOrder, line_no INTEGER, description TEXT, quantity INTEGER, unit_price INTEGER (cents), amount INTEGER (cents) | Unique order and positive line number. Allow missing extracted values. |
| Report | workbook_id FK Workbook unique, revision INTEGER, generated_at TEXT, excel_outcome TEXT | One current report. Deleting it leaves the workbook and Excel file intact. |
| Issue | report_id FK Report, source_file_id FK SourceFile optional ON DELETE SET NULL, filename TEXT, po_number TEXT optional, line_no INTEGER optional, field TEXT optional, message TEXT | Snapshot labels preserve the finding when a source changes. Cascade on report deletion. |
| ExcelFile | workbook_id FK Workbook unique, revision INTEGER, storage_key TEXT unique, generated_at TEXT | Older revision means Outdated. Replace only after successful save. |
| ProcessingRun | workbook_id FK Workbook, revision INTEGER, stage TEXT, attempted INTEGER, total INTEGER | Require 0 <= attempted <= total. Allow one active run per workbook. |
| ProcessingRunFile | run_id FK ProcessingRun, file_id FK SourceFile, file_version INTEGER, status TEXT | Composite PK (run_id, file_id). Same workbook only. |

Deleting one source removes its result, orders and items. Deleting only a result keeps its source. Both changes mark an existing export and report Outdated. Deleting only a report removes its issues and keeps the workbook, files, results and export.

**Permanent workbook deletion (UC-05).** Show the workbook name and upload count. Warn that removal is permanent and offer Cancel. Check again at confirmation and block deletion during active processing (409). Cancel changes nothing. Scope deletion to the selected workbook ID. Enable SQLite foreign keys and cascade deletion along all ten parent-to-child relationships, including processing runs. Explicitly remove the stored uploads and Excel file too. Track storage keys until cleanup succeeds and report failures instead of claiming success. Never delete files on the user's device or another workbook's data.

After success (204), refresh Workbooks and File History and clear affected session links. Old links return 404 with no order details or downloads. Processing the same documents again requires a fresh upload. Reject stale runs if the revision changes.

## 4. Individual interfaces for review

Paths below use {w}, {f} and {r} for workbook, file and run IDs. These are proposed internal web routes. Each owner must check them against their screens. Successful reads return 200. Creation returns 201 and the new ID. Updates return 200 and updated state. Deletions return 204. Return 400 for invalid input, 404 for missing records, 409 for stale or conflicting state, 413 for excessive size and 415 for unsupported formats. Errors include a code, readable message and affected field when known.

| Owner | Proposed operations | Input and output |
|---|---|---|
| Si Kiat UC-01 | POST /uploads, GET /files, GET /files/{f}/original, PUT /files/{f}, DELETE /files/{f} | Files and optional workbook name → workbook, file and run IDs plus per-file errors. Filter list by filename, kind, status and workbook. Replacement takes one file and returns version and processing status. |
| Nafiz UC-02 | POST, GET, PUT, DELETE /files/{f}/pdf-result | Create from saved PDF, read details, re-extract current version, or remove result. Return source, version, status, failure reason and orders with items. Reject wrong kind. |
| Jayden UC-03 | POST, GET, PUT, DELETE /files/{f}/html-result | Same shape as PDF. An email notification with no order returns a recorded failure and guidance to supply the actual PO. |
| Skyler UC-04 | POST, GET, PATCH, DELETE /workbooks/{w}/report, GET /workbooks/{w}/report.pdf | Validate current results, read report, update generation outcome or delete report. Return separate file, PO and affected line counts, issues and Excel outcome. PDF download returns a file. |
| Jun Kang UC-05 | GET /workbooks, PATCH or DELETE /workbooks/{w}, POST /workbooks/{w}/excel, GET /workbooks/{w}/excel | Search by workbook or filename. Rename with name. Generate with mode initial or regenerate and expected revision. Return run ID. Both screens download the same saved Excel file. |
| Shared | GET /runs/{r}, POST /runs/{r}/next, POST /workbooks/{w}/retry | Return stage, attempted, total and next screen. Retry affected file IDs only. Enforce review before generation and block when no usable orders exist. |

## 5. Folder and screen ownership

| Location | Ownership |
|---|---|
| app/models/ | Shared database classes and relationships. Each member explains their feature's tables. |
| app/features/uploads, pdf_extraction, html_extraction, reports, workbooks | Individual controllers, service classes, feature templates and tests. Each owner works within one folder. |
| app/shared/ | Workflow, storage, statuses, extraction format and validation helpers |
| app/templates/ | Base layout, navigation, workflow steps, shared extraction progress and shared results. Use blocks for individual actions. |
| app/templates/components/ | Buttons, badges, file tables, empty states, error messages, filters, dialogs and download controls |
| app/static/ | Bootstrap 5 CSS and JavaScript bundle, shared custom CSS, icons, fonts, progress script and feature-specific assets |
| config/ and instance/ | Settings separate from private runtime files. Exclude instance from Git. |
| tests/fixtures/ | Synthetic Workbook 12 with mixed outcomes and Workbook 13 with clean results |
| docs/ | Design drafts, student revisions, review records and setup instructions |

All five members use the shared Jinja template `base.html`. Load Bootstrap 5 CSS first, then the shared custom CSS so it can override Bootstrap defaults. Include the Bootstrap JavaScript bundle once in `base.html`. Use Figma as the visual reference for colours, typography, buttons, cards, navigation, the sidebar, tables and progress bars.

Use Upload, File History and Workbooks on desktop and mobile. Keep one page per task with different states. Check long tables, missing values, failure messages, keyboard navigation and narrow widths. Do not implement the Figma demo device switch as a production control.

## 6. Independent review and testing

| Owner | Check before approval | Test after approval |
|---|---|---|
| Si Kiat | Verify file version and deletion rules | Mixed valid and invalid uploads, replacement and filtered history |
| Nafiz | Map GeBIZ annex and SAP item pages to the common fields | Preserve multi-page line items, re-extract a replacement and delete only its result |
| Jayden | Map the two screenshot views into a single synthetic HTML test order | Test two products, two note rows, missing fields, notification, replacement and deletion |
| Skyler | Confirm required fields and definition of usable order | Clean, partial and zero usable orders. Retry only affected files. |
| Jun Kang | Check revision rules and shared download | Regenerate after replacement and test Cancel, processing conflicts, full removal, old links and isolation of another workbook |

### Review record

Source inputs were the five GitHub use cases, Figma SHARED and APP FLOW screen names, WDP problem statement, G-ID22 file inventory and guidebook pages 4–7 and 10–11. Prompt summary was to minimise dependencies while maintaining individual ownership and matching the responsive prototype. Retain the original conversation prompts with the revision record.

## Purchase order field rules

Use these fields for PDF and HTML extraction, validation and Excel output. Required means a missing value raises an issue. Keep missing values blank in Excel and use NULL in the database. Never replace them with zero.

| Field | Required for | Data type |
|---|---|---|
| PO number | All | TEXT |
| PO number for invoicing | GeBIZ only | TEXT |
| Delivery address | All | TEXT |
| Contact number | All | TEXT |
| Point of contact | All | TEXT |
| Item description | All | TEXT |
| Quantity | All | INTEGER |
| Unit price | All | Decimal, 2 decimal places |
| Amount | All | Decimal, 2 decimal places |
| Delivery instructions | All | TEXT |
| Sub-Business Unit | GeBIZ only | TEXT |

- **Mapping.** For HTML use **Order No.** as the PO number. Keep Customer Ref and Invoice No. separate. Preserve leading zeros, prefixes and suffixes. Check description, quantity, unit price and amount on each item.
- **Numbers.** Accept 200.0000 as 200 and 3.1500 as 3.15. Flag fractional quantities and prices or amounts with non-zero digits beyond two decimal places for review. Do not silently round. Use exact decimal arithmetic and store valid money values as integer cents in SQLite. Show two decimal places in Excel.
- **Complete.** All applicable fields are present and valid. If the entire run has no issues, generate Excel automatically.
- **Incomplete but usable.** A PO number and at least one readable item description are present. If other values are missing or invalid, show the issues and let staff decide whether to continue with blanks.
- **Unusable.** Without a PO number or any readable item description, exclude that order from the order rows and report the reason. Disable Continue to Excel if no usable orders remain.

## File History and retry tracking

| File status | Result | Action before Replace and Delete |
|---|---|---|
| Processed or Missing details | Open result | No extra action |
| Result deleted | No result | Re-extract |
| Could not extract | No result | Retry |
| Not processed | No result | Extract |

**One file.** Use the existing PDF or HTML result route. POST creates a missing result, including one deliberately deleted. PUT replaces an existing attempt. Show an inline spinner and Extracting… on that row, prevent duplicate actions and show Open result or Retry when finished. Keep the workbook and previous report Outdated until Regenerate runs validation and rebuilds the export. A row action never starts Excel.

**Deliberate deletion.** Set SOURCE_FILE.result_deleted to true when staff remove just the result. Keep the source. Skip that file during automatic retries and regeneration and explain the exclusion. Clear the flag on replacement or when saving an explicit new attempt, including a failed one. A failed attempt offers Retry.

**Run tracking.** PROCESSING_RUN_FILE links a run to each selected source. The pair (run_id, file_id) uniquely identifies a row. Record file_version and status (Pending, Processing, Completed or Failed). Include only files from the run's workbook. Save the result and final status together. Count Completed and Failed once each. Check the file version and workbook revision before saving. Resume from these rows after refresh. A single-file run has one row. Retry affected files creates a new run for affected files only, then validates all current results together.

| Review | Reviewer and date | Finding, change and reason |
|---|---|---|
| Student self-check against use case, wireframe and rubric | Pending | Pending |
| Teammate 1 annotation | Pending | Pending |
| Teammate 2 annotation | Pending | Pending |
| Student revised version and decisions | Pending | Pending |
| Tutor Green Card | Pending | Coding waits for approval |

## 7. Design decisions from the team

Use OVOL-Barker.drawio for the logical model. Relationships represent the foreign keys listed in section 3. The physical schema adds a unique result per source, a unique report and export per workbook, and a unique line number within each order. Deleting a workbook removes the entire related record set.

Jayden will reconstruct HTML for testing after tutor approval, following the tutor guidance relayed by Nafiz. The two JPGs ending 482770a and 482770b show Sales Order Archive Enquiry for the same order. Use one fictional order with header and line sections. Do not reproduce client identifiers or guess redacted text. This checks the chosen markup only. It cannot verify the structure of an original portal download.

| Screenshot evidence | Expected test outcome |
|---|---|
| Header and detail views of one order | One order in the combined test file |
| Two product rows and two Note rows | Two items, ignoring standalone notes as products |
| Quantities 100 and 5, prices 3.1500 and 6.3000 | Show 3.15 and 6.30. Ex-tax line amounts are 315.00 and 31.50, totalling 346.50. |
| Order No., Invoice No. and Customer Ref | Use Order No. for the PO number. Keep Invoice No. and Customer Ref separate. |
| Customer address and Finished status | Do not assume a delivery address or PO status from these alone. Flag required missing fields. |

AI revision record. ChatGPT revised the HTML testing plan after Nafiz clarified the tutor's direction, added screenshot checks and drew the Barker model. Student evaluation and both peer reviews remain pending. Keep the earlier draft for comparison.

## Agreed file and review rules

- **Identify the source.** ISSUE.source_file_id optionally references SOURCE_FILE.id within the report's workbook. Use distinct eligible IDs for group retry. Never select by filename. On source deletion, set the link to NULL and retain the filename. Deleting a report removes its issues.
- **Keep completed totals.** Deleting a source removes its run selections. Preserve the original attempted and total counters of completed runs. A completed 3/3 stays 3/3.
- **Prevent outdated exports.** When inputs change during review, cancel the pending review and mark previous outputs Outdated. Disable Continue to Excel and group retry. Reject stale requests on the server with HTTP 409. Offer Regenerate workbook to revalidate current results.
