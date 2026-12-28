# OVOL purchase order system architecture

**Week 15 group design · 28 December 2026 · Ready for team review**

OVOL staff upload PDF and HTML purchase orders together, check extraction problems and download one Excel workbook for manual entry into Pronto. The application never writes to Pronto. One Flask application serves all five features. Each feature has its own Python code and uses the same local database and private file store.

## 1. Components and data flow

The browser sends requests to Flask. Flask calls the feature services directly in Python. The database holds structured records, and the file store holds the uploaded documents and Excel exports.

```mermaid
flowchart TD
  User["OVOL staff"] --> Browser["Responsive browser interface"]
  Browser -->|Files and actions| Routes["Flask controllers"]
  subgraph App["One Flask application on the demonstration laptop"]
    Routes -->|Page data| Views["Jinja2 templates"]
    Routes -->|Upload and history| Files["UC-01 File service"]
    Routes -->|Start, resume or retry| Flow["Shared workflow controller"]
    Routes -->|Read or change a result| Results["Shared result service"]
    Routes -->|Report actions| Check["UC-04 Validation and reports"]
    Routes -->|Manage or download| Excel["UC-05 Workbooks and Excel"]
    Flow -->|PDF| PDF["UC-02 PDF extractor"]
    Flow -->|HTML| HTML["UC-03 HTML extractor"]
    PDF -->|Orders or failure| Results
    HTML -->|Orders or failure| Results
    Flow -->|All attempts complete| Check
    Check -->|Review decision| Flow
    Flow -->|Generation allowed| Excel
    Excel -->|Generation outcome| Check
    Files --> Data["Shared models and storage functions"]
    Flow -->|Run progress| Data
    Results --> Data
    Check --> Data
    Excel --> Data
    Data -->|Read source| PDF
    Data -->|Read source| HTML
  end
  Views -->|HTML pages| Browser
  Routes -->|Progress data or downloads| Browser
  Data <-->|Records| DB[("SQLite")]
  Data <-->|Uploads and exports| Disk["Private files outside static assets"]
  Browser -->|Excel download| Staff["Staff check workbook and enter orders in Pronto"]
```

Arrows show requests, returned data and dependencies. The next diagram shows the order of events. The validation service returns a decision to the workflow controller, which alone advances processing. The workbook service manages saved workbooks and checks generation permissions even if a caller bypasses the interface.

## 2. What happens after Extract

```mermaid
flowchart TD
  A["Upload accepted files and create one workbook"] --> B["Process the next PDF or HTML file"]
  B --> C["Save result or failure and update progress"]
  C --> D{"Files left in this run?"}
  D -->|Yes| B
  D -->|No| E["Validate all current results and save report"]
  E --> F{"Usable orders?"}
  F -->|None| G["Show issues and disable Continue"]
  F -->|Some| H{"Any issues?"}
  H -->|No| I["Generate Excel"]
  H -->|Yes| J["Review issues before Excel"]
  G --> K["Retry affected files or replace and regenerate"]
  J -->|Retry or replace| K
  K --> B
  J -->|Staff choose Continue| I
  I --> L{"Saved successfully?"}
  L -->|No| M["Record failure and offer Retry Excel"]
  M -->|Reuse validated results| I
  L -->|Yes| N["Update report and offer the saved workbook"]
```

**Workbook 12 example.** School-A.pdf has a missing quantity, School-B.html is complete and School-C.pdf is unreadable. All three attempts count towards progress. The report shows two usable orders and two issues. Staff can continue with a blank quantity and a named exception for School-C.pdf, or retry A and C. A retry has a total of two files. Validation still considers B's saved result alongside the two new attempts.

## 3. Feature boundaries

| Owner | Service and responsibility | What the next feature receives |
|---|---|---|
| Si Kiat · UC-01 | Validate uploads, store originals, manage File History and replacements. Keep valid selections when one file fails. | Workbook ID, accepted file IDs, file types, versions and any upload errors. |
| Nafiz · UC-02 | Read GeBIZ, SAP and Coupa PDFs. Link later item pages and annexes to the correct order. Flag unreadable scans. | The common extraction result, including partial data or a failure reason. |
| Jayden · UC-03 | Parse HTML without running scripts. Distinguish product lines from notes. Flag notifications without an actual order. | The same result structure as PDF, so validation uses one set of rules. |
| Skyler · UC-04 | Check current results together, count files, orders and affected lines separately, and produce Summary and Issues and its PDF download. | Current report, issues, usable order count and whether staff must review before generation. |
| Jun Kang · UC-05 | Generate and manage Excel exports, rename workbooks and handle permanent deletion. | Saved export reference and outcome for the report. Workbooks and Summary download the same file. |

**Common extraction result.** Both extractors return the source file ID and version, status, failure reason if known, and a list of orders. Each order carries its full PO identifier, platform, delivery address, contact name and number, instructions, order status and item lines. GeBIZ adds the invoicing PO number and sub-business unit. Each item has a line number, description, quantity, unit price and amount. Preserve missing values separately from zero. A missing quantity can produce a warning without discarding the order.

## 4. How the team shares code and data

The project uses Model–View–Controller (MVC). Models describe stored data, views display it and controllers handle requests. Services hold the business rules so the same checks apply from every screen.

| Location | Responsibility |
|---|---|
| `app/models/` | Python classes for the ten shared tables. Database relationships keep each order linked to its source. |
| `app/templates/` and `app/static/` | Shared Jinja base, navigation, progress, results, reusable controls and responsive styling. |
| `app/features/` | Separate uploads, PDF, HTML, reports and workbooks folders. Each contains its own Flask routes, service classes, feature views and tests. |
| `app/shared/` | Workflow controller, file access, extraction result structure, shared status rules and validation helpers. |
| `instance/` and `config/` | Private database, documents and exports under instance. Keep configuration separate and secrets out of Git. |
| `tests/fixtures/` | Fictional clean and mixed results for independent feature tests. |

**Object-oriented design.** A proposed `WorkflowController` selects a `PdfExtractor` or `HtmlExtractor` from the validated file type. Both provide the same `extract(source)` operation. Each class handles its own document format. The controller can use either one without knowing how it reads a table. A shared result service saves their output, and the validation and Excel services can be tested using sample results before either extractor is complete.

**Storage.** WORKBOOK groups SOURCE_FILE records. Each source has at most one current EXTRACTION_RESULT, which can hold PURCHASE_ORDER records and their ORDER_ITEM lines. REPORT groups ISSUE records. EXCEL_FILE points to the saved export. PROCESSING_RUN records progress for one workbook revision. The database stores private storage keys instead of document contents.

## 5. Progress, changes and recovery

- **One click, multiple files.** The browser starts one run, then JavaScript requests one file at a time through `POST /runs/{r}/next`. Save each attempt and its progress together. Count failures once. Use `GET /runs/{r}` to resume after a refresh. Closing the page pauses further requests after the current request finishes.
- **Retry safely.** Allow one active run per workbook. Record its selected file IDs and completed steps so duplicate requests cannot count a file twice. Recheck the expected revision before saving. Persist each selected file and its version in PROCESSING_RUN_FILE.
- **Replace or remove.** Replacement increments the source version and marks it Not processed. A changed source or result invalidates prior validation and marks existing outputs Outdated. Show a warning on the old report. Regenerate processes replacements, reuses unchanged results and repeats validation. Rename alone leaves the data unchanged.
- **Keep deletion scopes separate.** Deleting a result keeps its original. Deleting a source removes that file and its extracted data. Deleting a report removes its issues but keeps the workbook and export. Never silently restore a result that staff deliberately removed.
- **Delete a workbook permanently.** Confirm the name, upload count and scope. Cancel changes nothing. Block deletion during active processing. Remove the workbook and its dependent rows, then complete tracked cleanup of private files and exports. Preserve other workbooks and copies on staff devices. Clear stale filters and session references. Old links return an unavailable notice without order details.
- **Failed export.** Write a temporary export and replace the previous saved copy only after success. Recheck the revision before publishing. Retry generation from current validated results. A failed download retries the saved file without rerunning extraction.

## 6. Deployment and technology choices

For the demonstration, run Flask locally on one laptop, bind to the local machine and disable debug mode. The browser, application, SQLite database and private documents live on that laptop. Each developer uses a separate copy with matching tables and fictional examples. A responsive layout supports small screens. Access from another device would need a separate network deployment.

| Choice | Reason and limit |
|---|---|
| Python classes, Flask and Jinja2 | Meet the course requirements. Separate feature controllers and services let five people work in one application without running five servers. |
| Bootstrap 5, shared CSS and JavaScript | Reuse responsive layouts, controls and progress behaviour while matching the Figma design. Bundle assets locally for the demonstration. |
| SQLite and Flask-SQLAlchemy | A local database needs little setup. Model classes keep relationships consistent. Enable foreign keys on every connection. SQLite suits the demonstration with limited simultaneous writes. |
| pdfplumber and BeautifulSoup | Read text-based PDF layouts and HTML locally. Image-only scans require separate recognition support. Report unreadable files in this version. |
| openpyxl and ReportLab | Produce an editable Excel document for manual Pronto entry and a separate PDF issue report from the saved findings. |

**Privacy and security.** Store only workbook and run references in the session. Check identifiers and file ownership against the current workbook on the server. Validate upload size, format and contents, generate private filenames, escape displayed text and write imported spreadsheet text as literal values. Use request protection for changes, keep secrets outside Git and exclude customer documents from fixtures and logs. The local demonstration assumes one trusted operator. A session identifier alone cannot establish staff identity.

**Scaling beyond the demonstration.** For shared staff access, add user authentication, permission checks, HTTPS and a production application server. For long-running uploads, move processing to a background worker so it can continue after the browser closes. Use a server database for concurrent writes and private shared storage if multiple application machines need the same files. Keep the extraction and validation interfaces unchanged.

## 7. Review checklist

| Try this | Expected behaviour |
|---|---|
| Clean PDF and HTML upload | Both finish before validation. Excel starts automatically once and both download buttons retrieve the same export. |
| Mixed Workbook 12 example | Show issues before generation. Retry only the two affected files and recheck all three. |
| All files unreadable | Block generation in the interface and on the server. Allow replacement or retry. |
| Refresh or double-click during processing | Resume saved progress without duplicate results or exports. Reject stale updates. |
| Replace a source, then simulate a failed save | Mark earlier output Outdated. Preserve the previous export until a successful save. |
| Delete a report, then delete an idle workbook | Report deletion preserves the export. Confirmed workbook deletion removes only its own records and stored files. |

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

**Evidence and approval.** ChatGPT assisted with all sections and diagrams using the OVOL problem statement, Project Guidebook DIT_CIP_2_5.pdf (pp. 4–7 and 10), OVOL-Design-Review.md draft 4, OVOL-Barker.drawio and the five GitHub use cases. Preserve this AI version, the actual prompt and the team's revisions. Student self-check, two annotated teammate reviews and tutor Green Card remain pending before coding.

[Week 13 guide and route reference](https://github.com/Nafuzzz/WEB-DEV-OVOL/blob/main/docs/week-13/README.md) · [Figma prototype](https://www.figma.com/design/JRLQtwD6mvuD7IbbzqyZhN/Web-Dev-Project-ovol?node-id=0-1)

## Agreed file and review rules

- **Identify the source.** ISSUE.source_file_id optionally references SOURCE_FILE.id within the report's workbook. Use distinct eligible IDs for group retry. Never select by filename. On source deletion, set the link to NULL and retain the filename. Deleting a report removes its issues.
- **Keep completed totals.** Deleting a source removes its run selections. Preserve the original attempted and total counters of completed runs. A completed 3/3 stays 3/3.
- **Prevent outdated exports.** When inputs change during review, cancel the pending review and mark previous outputs Outdated. Disable Continue to Excel and group retry. Reject stale requests on the server with HTTP 409. Offer Regenerate workbook to revalidate current results.
