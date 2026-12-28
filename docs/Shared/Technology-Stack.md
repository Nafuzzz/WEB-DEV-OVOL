# OVOL technology stack

**Week 13 group design · Draft for team review · 28 December 2026**

OVOL staff need to turn mixed PDF and HTML purchase orders into one Excel workbook for manual entry into Pronto. We propose one Flask application on the demonstration laptop. All five features use the same database and the same rules for deciding which orders can enter Excel. Staff review exceptions and control what they enter into Pronto.

The project guidebook (sections 2.3–2.6) requires Python classes and objects, Flask, Jinja2, persistent storage and data validation. The team selected the remaining tools to support the [system architecture](System-Architecture.md) and the five use cases.

## 1. Application and interface

| Technology | Where and why we use it |
|---|---|
| Python and Flask | Each feature has a Flask Blueprint, a group of related web routes. Members can develop their own routes and services independently. One application lets the workflow controller call those services directly without maintaining separate servers. |
| Jinja2 and HTML | One base template supplies navigation. A shared result template displays either PDF or HTML orders. A single change to how missing quantities appear reaches both screens. |
| Bootstrap 5 and shared CSS | Bootstrap supplies a responsive grid and common controls. Shared CSS applies the Figma colours, spacing and text styles. At narrow widths, stack file actions and let wide item tables scroll within their panel. Bundle assets locally so the demo can run offline. |
| JavaScript and the browser Fetch API | After one click, the browser requests one file at a time and updates progress without reloading the page. A single-file retry updates only its File History row. Flask decides which actions are allowed, even if a browser button is disabled. |

### How the Python classes work together

The model–view–controller pattern separates stored data, screens and requests. Model classes represent records such as a source file or order. Jinja2 views display them. Flask controllers handle requests and delegate processing to service objects.

The shared `WorkflowController` chooses a `PdfExtractor` or `HtmlExtractor` from the validated file type. Both implement `extract(source)` and return the same fields for orders, items and failures. This is **polymorphism**. The controller calls the same operation on either object. Each extractor keeps its parsing rules inside its own class, which illustrates **encapsulation**.

For example, Nafiz can change how a GeBIZ annex links to its order without changing Jayden’s HTML parser. Skyler and Jun Kang can test validation and Excel generation with sample results before either parser is complete.

## 2. Storage and recovery

| Technology | Decision and trade-off |
|---|---|
| SQLite | One local database file per developer keeps setup simple and preserves records after restarting Flask. A single operator generates few simultaneous writes. A shared database server would add setup work with little benefit for this demonstration. |
| Flask-SQLAlchemy | Maps the ten shared tables to Python classes. Central definitions keep relationships consistent across features. Enable foreign keys on every SQLite connection. Save a file attempt and its progress together in one transaction so both updates succeed or both roll back. |
| Private local file storage | Keep originals and generated workbooks outside the public static folder. Store generated file keys and version references in SQLite. Write a temporary export and check the workbook revision before replacing the previous copy. Track file cleanup separately because a database rollback cannot restore a deleted file. |

**Workbook 12 example.** If two of three files need another attempt, `PROCESSING_RUN_FILE` records just those two file IDs and versions. The controller skips completed attempts after a refresh. Skyler then checks all three current results together. Staff can continue with usable orders after review. If none are usable, the server blocks Excel generation.

Closing the page pauses further requests after the current one finishes. Saving progress makes it possible to resume. This approach avoids a separate background service for the classroom demonstration.

## 3. Document processing

| Tool | Purpose | Limit or safeguard |
|---|---|---|
| pdfplumber | Read PDF text and its position to link item rows across pages, including the GeBIZ annex. | The three supplied PDFs have extractable text. Test each layout separately. Flag image-only scans as unreadable because this version has no optical character recognition. |
| Beautiful Soup with Python’s HTML parser | Read order fields and product rows without running embedded scripts. Exclude standalone notes. | The test HTML will be reconstructed from two screenshots. It can test the agreed layout, but compatibility with the original portal markup remains unverified. |
| Python Decimal | Validate quantities and money exactly before saving. Store whole quantities and integer cents in SQLite. | Accept 3.1500 as 315 cents. Flag 3.155 for review instead of rounding it. Preserve missing values separately from zero. |
| openpyxl | Write an editable Excel workbook with whole quantities, numeric money cells displayed to two decimal places and source filenames. | Keep reviewed missing or invalid values blank. Force imported text to remain literal so spreadsheet software cannot treat it as a formula. Both download locations serve the same saved export. |
| ReportLab | Create a PDF issue report from saved findings so staff can share affected filenames and item lines without sending the entire workbook. | Use the same findings as Summary and Issues. Mark earlier findings outdated when the source changes. |

Both extractors pass their results to one validation service. An order needs a PO number and at least one readable item description to qualify for Excel. The service flags other missing required values for review. It checks invoicing PO number and Sub-Business Unit only for GeBIZ orders.

## 4. Deployment, security and growth

**Local demonstration.** Run the application on the laptop’s loopback address with debug mode off. Use fictional records in GitHub. Keep customer documents, generated files, database contents and secret keys outside version control. Test desktop and mobile widths in the browser on that laptop.

**Protect staff data.** Limit upload size, inspect file content and reject unsupported formats. Escape extracted text in Jinja2 and never display uploaded HTML as a live page. Protect requests that change data against cross-site request forgery. Store only workbook and run references in the session. Check that each requested file belongs to the selected workbook before serving it. Block workbook deletion during processing and require explicit confirmation of permanent deletion.

**If OVOL needs shared access.** The demonstration assumes one trusted operator. Before network deployment, add staff sign-in, permissions, HTTPS and a production application server. If simultaneous writes cause delays, move to a server database such as PostgreSQL. If processing must continue after the browser closes, move the same extraction services to a background worker. Multiple application machines would also need shared private file storage.

## 5. Checks for the team

| Design decision | Evidence to collect after coding approval |
|---|---|
| Shared extractor interface | Process a PDF and reconstructed HTML together. Verify both use the same result template and validation rules. |
| Reliable progress | Refresh during a retry. Confirm each selected file counts once and unchanged results remain available. |
| Safe output | Export a missing quantity, a zero and text beginning with an equals sign. Verify a blank cell, a numeric zero and literal text respectively. |
| Responsive interface | At 393 px and 1440 px, check that staff can reach every file action and read the item details. |

**AI collaboration record.** ChatGPT drafted this document from the project guidebook, the team’s system architecture, the OVOL design review and the Week 13 GitHub guide. Retain this draft alongside the team’s revisions and reasons. Student self-check, two peer annotations and tutor approval are pending.
