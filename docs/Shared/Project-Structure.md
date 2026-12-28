# OVOL application folder structure

**Week 13 group design · 28 December 2026 · Proposed layout for review**

Each member owns one feature folder and one matching folder for CSS and JavaScript. The five features run in one Flask application and share ten database tables, one processing workflow and a common set of screen layouts. This document describes the intended structure after tutor approval.

## 1. Where each member works

All feature paths below start at `app/features/`. The matching style and script folders start at `app/static/features/`. For example, Nafiz edits `app/features/pdf_extraction/` and `app/static/features/pdf_extraction/`.

| Member | Folder | Screens and responsibilities | Main models |
|---|---|---|---|
| Si Kiat · UC-01 | `uploads/` | Upload and File History. Accept, list, replace and delete originals. Show the correct action for each file. | Workbook, SourceFile |
| Nafiz · UC-02 | `pdf_extraction/` | PDF results and PDF parsing, including later pages and GeBIZ annexes. | ExtractionResult, PurchaseOrder, OrderItem |
| Jayden · UC-03 | `html_extraction/` | HTML results and parsing. Separate product lines from notes and identify notifications without orders. | ExtractionResult, PurchaseOrder, OrderItem |
| Skyler · UC-04 | `reports/` | Summary and Issues, order validation, review decisions and PDF report download. | Report, Issue |
| Jun Kang · UC-05 | `workbooks/` | Workbooks, Excel generation progress, export, download, rename, regenerate and permanent deletion. | Workbook, ExcelFile |
| Shared workflow | `app/shared/` from the project root | Extraction progress, coordinated retries and handoffs between features. | ProcessingRun, ProcessingRunFile |

The person who displays an action can call its owner’s route. For example, Si Kiat displays **Re-extract** in File History. Nafiz handles the request for a PDF and Jayden handles it for HTML. Skyler’s **Download Excel** button uses Jun Kang’s existing download route.

## 2. Proposed project layout

This tree shows where the application fits alongside the existing use cases and design records. Section 3 expands each feature folder.

```text
WEB-DEV-OVOL/
├── README.md
├── AGENTS.md
├── .gitignore
├── requirements.txt
├── run.py
├── config/
│   ├── __init__.py
│   ├── development.py
│   └── testing.py
├── app/
│   ├── __init__.py
│   ├── extensions.py
│   ├── models/
│   │   ├── __init__.py
│   │   ├── workbook.py
│   │   ├── source_file.py
│   │   ├── extraction.py
│   │   ├── reporting.py
│   │   └── processing.py
│   ├── features/
│   │   ├── __init__.py
│   │   ├── uploads/
│   │   ├── pdf_extraction/
│   │   ├── html_extraction/
│   │   ├── reports/
│   │   └── workbooks/
│   ├── shared/
│   │   ├── __init__.py
│   │   ├── routes.py
│   │   ├── workflow.py
│   │   ├── extraction_schema.py
│   │   ├── results.py
│   │   ├── storage.py
│   │   ├── statuses.py
│   │   └── validation.py
│   ├── templates/
│   │   ├── base.html
│   │   ├── extraction_progress.html
│   │   ├── extraction_result.html
│   │   ├── components/
│   │   └── errors/
│   └── static/
│       ├── vendor/
│       ├── css/shared.css
│       ├── js/progress.js
│       ├── icons/
│       ├── fonts/
│       └── features/
│           ├── uploads/
│           ├── pdf_extraction/
│           ├── html_extraction/
│           ├── reports/
│           └── workbooks/
├── instance/
│   ├── ovol.db
│   ├── uploads/
│   ├── exports/
│   └── temp/
├── tests/
│   ├── fixtures/
│   ├── doubles/
│   └── integration/
└── docs/
    ├── shared/
    └── week-13/
```

Keep the five existing use case Markdown files at the repository root. The local `instance/` directory and its contents must stay out of Git.

### Startup and configuration

| File or folder | Purpose |
|---|---|
| `run.py` | Start the same application on each laptop. |
| `app/__init__.py` | Create the Flask app, load settings, initialise extensions and register all five feature Blueprints plus the shared routes. A Blueprint groups related routes and templates. |
| `app/extensions.py` | Define the shared Flask-SQLAlchemy database object once. Features use it without importing the running application. |
| `config/` | Select local development settings or an isolated test database and file store. Keep secret values outside Git. |
| `requirements.txt` | Record the agreed Python packages and tested versions so each laptop runs the same dependencies. |
| `README.md`, `AGENTS.md` and `.gitignore` | Explain setup, record editing boundaries and exclude local files, secrets, virtual environments and caches. |

## 3. Inside a feature

Nafiz’s folder illustrates the common pattern. Each member uses their own feature name. Only PDF and HTML need an extractor.

```text
app/features/pdf_extraction/
├── __init__.py
├── routes.py
├── services.py
├── extractor.py
├── templates/
│   └── pdf_extraction/
│       └── result.html
└── tests/
    ├── test_pdf_routes.py
    └── test_pdf_extractor.py
```

| Part | What belongs here |
|---|---|
| Model · `app/models/` | Define the data once. Both extractors use the same purchase order and item classes. |
| View · `templates/<feature>/` | Display data with Jinja2. Prefix template names with the feature folder so Flask can distinguish `pdf_extraction/result.html` from `html_extraction/result.html`. |
| Controller · `routes.py` | Receive the request, check its inputs, call a service and return a page, progress data, a download or an error. |
| Service · `services.py` | Carry out the feature’s business rules. Keep document parsing and database changes out of templates. |
| `__init__.py` | Define the feature Blueprint, point it at its templates folder and load its routes. |
| `tests/` | Test this feature’s requests and business rules with fictional inputs. |

### Feature-specific files

| Folder | Templates inside its named template directory | Additional Python files |
|---|---|---|
| `uploads/` | `upload.html`, `file_history.html` | Use `services.py` for upload and replacement rules. |
| `pdf_extraction/` | `result.html` | `extractor.py` contains PdfExtractor. |
| `html_extraction/` | `result.html` | `extractor.py` contains HtmlExtractor. |
| `reports/` | `summary.html`, `unavailable.html` | `checks.py` decides order usability. `pdf_report.py` creates the downloadable report. |
| `workbooks/` | `workbooks.html`, `generation_progress.html` | `excel.py` builds the spreadsheet. |

Each feature may add `style.css` and `page.js` in its own static folder when needed. Use the same responsive template for desktop and mobile. Keep Bootstrap assets in `vendor/` and shared spacing, colours and typography in `shared.css`.

## 4. What the team shares

### Database models

| File in app/models/ | Tables defined |
|---|---|
| `workbook.py` | WORKBOOK, EXCEL_FILE |
| `source_file.py` | SOURCE_FILE |
| `extraction.py` | EXTRACTION_RESULT, PURCHASE_ORDER, ORDER_ITEM |
| `reporting.py` | REPORT, ISSUE |
| `processing.py` | PROCESSING_RUN, PROCESSING_RUN_FILE |

Use [Shared-Database.md](Shared-Database.md) for field names, keys, constraints and deletion rules. Each developer uses a local copy of the same schema. A change to a shared field affects everyone who reads it.

### Workflow and storage

| File in app/shared/ | Single responsibility |
|---|---|
| `routes.py` | Handle progress checks, the next processing step and group retries. |
| `workflow.py` | Coordinate extractors, validation and Excel generation. Check workbook revisions before continuing. Preserve completed counters when a source is removed. |
| `extraction_schema.py` | Define the common result structure for PDF and HTML, including partial orders and failure reasons. |
| `results.py` | Save or remove results, orders and items consistently. Keep deliberately deleted results excluded until replacement or explicit re-extraction. |
| `storage.py` | Resolve private storage keys, save originals and temporary exports, and coordinate file cleanup. |
| `statuses.py` | Define shared status values and display labels. Derive Outdated by comparing revisions. |
| `validation.py` | Provide common field checks, including whole quantities and exact cents. Skyler’s `checks.py` applies the business rules to all current orders. |

Register the feature services when creating the app. The workflow controller calls those services directly. Avoid importing another feature’s route handlers or sending web requests back to the same Flask app.

### Shared screens and controls

- `base.html` supplies page structure, navigation and slots for feature content, styles and scripts.
- `components/` contains reusable navigation, buttons, status badges, tables, progress bars, dialogs, alerts and empty states. `errors/` contains common error pages.
- Both result views extend `extraction_result.html`. Each supplies its own actions. The shared template displays order details, missing fields and item rows.
- `extraction_progress.html` serves mixed PDF and HTML runs. Jun Kang’s generation page reuses the progress bar and `progress.js` while showing Excel-specific messages.

## 5. Route ownership

The [Week 13 route reference](https://github.com/Nafuzzz/WEB-DEV-OVOL/blob/main/docs/week-13/README.md#api-route-reference) proposes 26 operations. Each method and path combination belongs to one route file. Here, `{f}`, `{w}` and `{r}` are file, workbook and run IDs.

| Route file under app/ | Paths and methods | Count |
|---|---|---:|
| `features/uploads/routes.py` | POST /uploads · GET /files · GET /files/{f}/original · PUT and DELETE /files/{f} | 5 |
| `features/pdf_extraction/routes.py` | POST, GET, PUT and DELETE /files/{f}/pdf-result | 4 |
| `features/html_extraction/routes.py` | POST, GET, PUT and DELETE /files/{f}/html-result | 4 |
| `features/reports/routes.py` | POST, GET, PATCH and DELETE /workbooks/{w}/report · GET /workbooks/{w}/report.pdf | 5 |
| `features/workbooks/routes.py` | GET /workbooks · PATCH and DELETE /workbooks/{w} · POST and GET /workbooks/{w}/excel | 5 |
| `shared/routes.py` | GET /runs/{r} · POST /runs/{r}/next · POST /workbooks/{w}/retry | 3 |

The 26 operations above are unchanged. Three additional GET routes open HTML screens. See [Feature-Communication.md](Feature-Communication.md) for the handoffs and examples.

| Screen | Proposed page URL | Owner and route file |
|---|---|---|
| Upload | `GET /` | Si Kiat · `features/uploads/routes.py` |
| Extraction Progress | `GET /runs/{r}/extraction` | Shared · `shared/routes.py` |
| Excel Generation Progress | `GET /runs/{r}/generation` | Jun Kang · `features/workbooks/routes.py` |

Both progress pages read the same saved run through `GET /runs/{r}`. Opening a page never creates a run or repeats an upload.

## 6. Example walkthrough — re-extract one PDF

1. **File History.** Si Kiat’s template shows Re-extract for a PDF whose result was deliberately deleted. The original file still exists.
2. **Request.** The browser sends `POST /files/1/pdf-result` because the saved result is absent. Nafiz’s controller checks that file 1 belongs to the expected workbook and is a PDF.
3. **Processing.** The shared controller starts a one-file run. PdfExtractor reads the original through the storage service and returns the common result structure.
4. **Save.** The workflow checks the file version and workbook revision. The result service saves the attempt, clears the deletion flag and records the run outcome in the same transaction.
5. **Screen update.** The browser changes only that row to Open result or Retry. The previous report and Excel export remain Outdated. Staff choose Regenerate separately.
6. **Stale page.** If an earlier browser tab submits Continue to Excel, Flask rejects it with HTTP 409. The screen directs staff to regenerate.

## 7. How to work independently after approval

Prepare the shared app, register all feature folders and supply fictional examples before individual coding. Put sample inputs and expected results in `tests/fixtures/`. Use `tests/doubles/` for temporary replacements that simulate unfinished services in tests only. Keep real customer documents and generated downloads outside the repository.

| Member | First independent test | Expected outcome |
|---|---|---|
| Si Kiat | Upload one valid PDF and one unsupported file with a simulated extractor. | The valid file remains available. The page names the rejected file. |
| Nafiz | Use a fictional two-page PDF with the product lines on page two. | The item lines belong to the correct PO. Deleting the result keeps the original. |
| Jayden | Use fictional HTML reconstructed from the two screenshot views. | Two product lines are captured and standalone notes are excluded. |
| Skyler | Load mixed Workbook 12 results, including two files with identical names but different IDs in a separate test. | Only the affected IDs are retried. Multiple issues on one file produce one retry. |
| Jun Kang | Generate an export from clean Workbook 13 data, then simulate a failed replacement export. | Both download locations use the same file. A failed save preserves the previous export. |

Use `tests/integration/` to check the full flow from upload to download, including a stale review, a deliberately deleted result and a completed 3/3 run after one source is removed. Use a temporary database and private test directory so tests cannot change a developer’s normal files.

**When a shared change is needed**, describe the affected fields, screens or routes in one GitHub pull request. Include a test for the affected behaviour and ask the members who use it to review. Keep routine feature changes inside the owner’s folders.

## 8. Design records

Store this file with [System-Architecture.md](System-Architecture.md), [Technology-Stack.md](Technology-Stack.md), [Shared-Database.md](Shared-Database.md) and the shared ERD under `docs/shared/` when the team uploads its design. Keep each member’s own `06-Folder-Structure.md` under `docs/week-13/<member>/`. Each person should trace an action from their own approved screen and explain the shared dependencies.

**AI collaboration record.** ChatGPT drafted the layout using the team’s architecture, technology choices, database design and Week 13 guide. Feature filenames and the testing layout are proposals. Preserve the prompt and draft alongside student revisions. Self-checks, two teammate annotations and tutor approval remain pending.
