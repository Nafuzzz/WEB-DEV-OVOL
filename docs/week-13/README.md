# Week 13 design prompts and evidence guide

These are suggested starting points prepared with ChatGPT. They are not records of completed Week 13 work. Adapt them to your own decisions. Keep earlier planning drafts dated separately. Never backdate a prompt or have AI invent student revisions, peer comments or approval.

## Week 15 design review

The review is worth **10% of your module grade**. The team shares 5% and your individual work accounts for the other 5%.

| Deliverable | Assessment | Weightage | Already prepared | What you still need to do |
|---|---|---:|---|---|
| System architecture and technology stack | Group | 5% | The preliminary design review outlines the workflow and technology choices. | As a team, check the design against the Figma screens, explain why the tools fit the project and agree on the final diagram and write-up. |
| Database schema | Individual | 2% | A draft shared database diagram and [table assignments](#database-design-responsibilities) cover nine tables. | Draw your feature’s relationships, define fields, types, keys and constraints, check second normal form (2NF) and show how the tables support your use case and screens. |
| API interface design | Individual | 2% | The [API route reference](#api-route-reference) lists 26 proposed operations across the team. | Check your routes against each screen action. Specify what each request sends, what the app returns and how it handles errors. Include shared routes your feature uses. |
| Folder structure and AI design process | Individual | 1% | This guide provides a documentation layout, role prompts and an evidence checklist. The design draft proposes shared app folders. | Draw your feature’s Flask folder tree and explain what each file does. Save your actual prompts, original AI drafts, changes and reasons, self-check and review notes. |
| **Total** | | **10%** | | |

**Start in Week 13.** Use your approved use case and wireframes with the [setup instructions](#before-you-start) and your role prompt below. Save your work in your own folder. Have two teammates review and annotate your designs, address their feedback and obtain the tutor’s Green Card before coding.

Source: *Project Guidebook DIT_CIP_2_5.pdf*, pages 6–7 and 10–11.

## What changed in the use cases

Compare your earlier copy with the linked use case before starting your Week 13 design. The links open the current files.

| Member and use case | What changed | Why it matters |
|---|---|---|
| [Si Kiat · UC-01](../../UseCase1_SiKiat.md) | File History now lists only remaining uploads. When staff delete a workbook, remove its files from the list, clear its filter and show the empty state if nothing remains. | Staff should never see links to removed files. Deleting one file still keeps the workbook and marks it Outdated. |
| [Nafiz · UC-02](../../UseCase2_Nafiz.md) | Save PDF results first. Send results and failures to Skyler for checks alongside HTML results. Previously, a clean PDF could go straight to Excel. The delete confirmation now explains that removing a PDF result keeps the original PDF and marks the workbook Outdated. | A clean PDF cannot establish that every file passed. Checking both formats first prevents premature generation. The warning also tells staff when the saved export is stale. |
| [Jayden · UC-03](../../UseCase3_JaydenLohJiahao.md) | No change to the HTML use case. Deleting only an HTML result already keeps the source and marks the workbook Outdated. Whole-workbook deletion under UC-05 removes both. | The PDF and HTML features now follow the same result deletion rule. Check both deletion paths when testing. |
| [Skyler · UC-04](../../UseCase4_Skyler.md) | Added the outcome for an old report link after workbook deletion. Show an unavailable notice without order details or downloads. Deleting only the report still leaves the workbook, uploads and results intact. | Staff opening an old link should see that the report is gone and cannot download removed data. |
| [Jun Kang · UC-05](../../UseCase5_KohJunKang.md) | Previously, uploads stayed in File History after workbook deletion. Now show the workbook name, upload count and permanent deletion warning. Offer Cancel and block deletion during processing. Validation and at least one usable order are required for generation only. The screen instructions also drop the old Batch History reference. | Removing the entire workbook avoids leftover uploads and a separate recovery workflow. Staff can still manage a workbook that has no usable orders. Blocking deletion protects work in progress. |

**Team rule.** Regenerate an outdated workbook to update it. Confirming **Delete workbook** permanently removes the workbook, its uploaded copies, results, orders, items, report, issues, Excel export and processing history from the app. Other workbooks, originals on the user's device and previous downloads stay untouched. To process those files again, start a new upload.

## Team documentation structure

Team members and AI assistants can use this proposed layout for design records. The paths are relative to the repository root. Create each file as you produce the work. These names are team suggestions. Follow any required tutor template.

```text
docs/
├── shared/
│   ├── System-Architecture.md
│   ├── Technology-Stack.md
│   ├── Shared-Database.md
│   ├── Shared-ERD.drawio
│   └── Project-Structure.md
└── week-13/
    ├── README.md
    ├── Nafiz/
    ├── Jayden/
    ├── Si-Kiat/
    ├── Skyler/
    └── Jun-Kang/
```

Use the same nine filenames in each member's folder. For example, Nafiz's records go here.

```text
docs/week-13/Nafiz/
├── 01-Prompts.md
├── 02-AI-Generated-Draft.md
├── 03-Database-Schema.md
├── 04-Individual-ERD.drawio
├── 05-API-Interface.md
├── 06-Folder-Structure.md
├── 07-Self-Check-and-Revisions.md
├── 08-Peer-Reviews.md
└── 09-Tutor-Approval.md
```

Keep team decisions in `docs/shared/`. Link to them from your own folder and explain how they apply to your feature. Preserve the original AI draft separately from your revisions. Include a written explanation of each diagram in the corresponding database Markdown file.

## Database design responsibilities

The team uses one shared database. Use this proposed allocation to decide which tables to explain in your individual schema and diagram.

| Member | Primary tables |
|---|---|
| Si Kiat | `SOURCE_FILE` |
| Nafiz | `EXTRACTION_RESULT`, `PURCHASE_ORDER`, `ORDER_ITEM` |
| Jayden | `EXTRACTION_RESULT`, `PURCHASE_ORDER`, `ORDER_ITEM` |
| Skyler | `REPORT`, `ISSUE` |
| Jun Kang | `WORKBOOK`, `EXCEL_FILE` |
| Shared | `PROCESSING_RUN` |

In `03-Database-Schema.md` and `04-Individual-ERD.drawio`, include the links to other tables your feature depends on. Nafiz and Jayden share the same three extraction tables. Each should explain how their own input format (PDF or HTML) maps to those tables and how their feature handles extraction failures.

## API route reference

These proposed routes describe what each screen can ask Flask to do. Replace `{f}` with a file ID, `{w}` with a workbook ID and `{r}` with a processing run ID. In your own `05-API-Interface.md`, check each route against your screens and document inputs, responses and errors.

### Si Kiat — File management

| Method | URL | What it does |
|---|---|---|
| POST | `/uploads` | Upload multiple files with an optional workbook name. |
| GET | `/files` | View and filter file history. |
| GET | `/files/{f}/original` | Retrieve the original uploaded file. |
| PUT | `/files/{f}` | Replace one file and increase its version. |
| DELETE | `/files/{f}` | Delete the original file and its extraction result, orders and items. |

### Nafiz — PDF extraction

| Method | URL | What it does |
|---|---|---|
| POST | `/files/{f}/pdf-result` | Extract orders and items from the saved PDF file. |
| GET | `/files/{f}/pdf-result` | View the extraction status, failure reason and extracted data. |
| PUT | `/files/{f}/pdf-result` | Re-extract the current file version and update the result. |
| DELETE | `/files/{f}/pdf-result` | Delete the result, orders and items. Keep the original file. |

### Jayden — HTML extraction

| Method | URL | What it does |
|---|---|---|
| POST | `/files/{f}/html-result` | Extract orders and items from the saved HTML file. |
| GET | `/files/{f}/html-result` | View the extraction status, failure reason and extracted data. |
| PUT | `/files/{f}/html-result` | Re-extract the current file version and update the result. |
| DELETE | `/files/{f}/html-result` | Delete the result, orders and items. Keep the original file. |

Nafiz and Jayden share a results template and database tables. Each route checks the file type before extraction.

**Deletion example.** For PDF file 1, `DELETE /files/1` removes the original and its extracted data. `DELETE /files/1/pdf-result` keeps the PDF available for re-extraction. Either change makes an existing Excel export outdated.

### Skyler — Summary and issue reporting

| Method | URL | What it does |
|---|---|---|
| POST | `/workbooks/{w}/report` | Validate current results and generate a report. |
| GET | `/workbooks/{w}/report` | View the summary and issues. |
| PATCH | `/workbooks/{w}/report` | Update the Excel generation outcome. |
| DELETE | `/workbooks/{w}/report` | Delete the report and issues. Keep the workbook and Excel file. |
| GET | `/workbooks/{w}/report.pdf` | Download the report as a PDF. |

### Jun Kang — Excel generation

| Method | URL | What it does |
|---|---|---|
| GET | `/workbooks` | View and search workbook history. |
| PATCH | `/workbooks/{w}` | Rename the workbook. |
| DELETE | `/workbooks/{w}` | Confirm permanent deletion in the interface first. Return 204 after full removal, 409 while processing or 404 if missing. |
| POST | `/workbooks/{w}/excel` | Generate or regenerate an existing workbook. |

**Workbook deletion (UC-05).** After confirmation, permanently remove the workbook and all its app-stored source files, extraction results, orders, items, report, issues, Excel export and processing runs. Remove its entries from Workbooks and File History. Leave other workbooks, original documents on the user’s device and earlier downloads untouched. Display the name and upload count, warn that deletion cannot be undone and offer Cancel. Check for active processing again at confirmation. Use cascading foreign keys for dependent rows and explicitly remove stored uploads and exports. Old links return 404. A fresh upload creates a new workbook.
| GET | `/workbooks/{w}/excel` | Download the same saved Excel file from either download screen. |

### Shared — Extraction progress

| Method | URL | What it does |
|---|---|---|
| GET | `/runs/{r}` | Check the stage, attempted file count, total and next screen. |
| POST | `/runs/{r}/next` | Process the next step and return updated progress. |
| POST | `/workbooks/{w}/retry` | Retry only the affected files. |

## Before you start

1. Bring your approved use case, approved screen images or wireframe with screen names, and the team's current design and Barker diagram. Include relevant shared screens. Remove client data and use fictional examples.
2. Start a chat with your own role prompt below and attach the inputs. Then use prompts A–C in that chat. Check what the assistant can actually read.
3. Save the actual exchanges as you go. Keep one shared database and Flask project. Document your own feature and its connections to the other features. Flag conflicting proposals for team review before changing the shared design.

## Si Kiat · UC-01

> Help me review my OVOL feature in app/features/uploads/ for the Week 13 Flask design lab. Use my approved UC-01 and wireframes as primary evidence. Treat the shared design as a draft. Trace multi-file upload, history filters, opening an original, replacement and deletion. Show how SOURCE_FILE links to WORKBOOK, what a replacement does to file version and workbook revision, and how to report partial upload errors. Distinguish deleting a source from deleting only its result. First list the inputs you can read, map each scenario to a screen and flag missing evidence. Ask me about unresolved decisions. Design only, no application code.

## Nafiz · UC-02

> Help me review my OVOL feature in app/features/pdf_extraction/ for the Week 13 Flask design lab. Use my approved UC-02 and wireframes as primary evidence. Treat the shared design as a draft. Trace PDF extraction, progress, viewing results, re-extracting a replacement and deleting results while keeping the PDF. Map multi-page GeBIZ and SAP examples to SOURCE_FILE, EXTRACTION_RESULT, PURCHASE_ORDER and ORDER_ITEM. Account for GeBIZ-only fields, complete PO identifiers, later-page items, unreadable PDFs and stale exports. Explain how /files/{file_id}/pdf-result differs from HTML extraction. First list the inputs you can read, map each scenario to a screen and flag missing evidence. Ask me about unresolved decisions. Design only, no application code.

## Jayden · UC-03

> Help me review my OVOL feature in app/features/html_extraction/ for the Week 13 Flask design lab. Use my approved UC-03 and wireframes as primary evidence. Treat the shared design as a draft. Trace HTML extraction, shared progress, viewing results, re-extraction and deletion. Map SOURCE_FILE, EXTRACTION_RESULT, PURCHASE_ORDER and ORDER_ITEM to /files/{file_id}/html-result. Explain how to distinguish two product lines from note rows and handle a notification without a PO. Treat screenshot-based HTML as reconstructed test data. Compare the output with the PDF contract. First list the inputs you can read, map each scenario to a screen and flag missing evidence. Ask me about unresolved decisions. Design only, no application code.

## Skyler · UC-04

> Help me review my OVOL feature in app/features/reports/ for the Week 13 Flask design lab. Use my approved UC-04 and wireframes as primary evidence. Treat the shared design as a draft. Trace validation before Excel, review, retry, report updates, deletion and PDF download. Map REPORT and ISSUE to WORKBOOK and current extraction data. Distinguish counts of files, orders and lines. Check missing fields, no usable orders, outdated reports and how deleting a report affects Excel. Identify who owns retry and Excel download. First list the inputs you can read, map each scenario to a screen and flag missing evidence. Ask me about unresolved decisions. Design only, no application code.

## Jun Kang · UC-05

> Help me review my OVOL feature in app/features/workbooks/ for the Week 13 Flask design lab. Use my approved UC-05 and wireframes as primary evidence. Treat the shared design as a draft. Trace workbook search, rename, generation, download, regeneration, and permanent deletion. Map WORKBOOK and EXCEL_FILE to inputs, report and processing runs. Check outdated exports, failed regeneration, cancellation, blocked deletion during processing, complete cleanup, and how both download buttons reach the same export. First list the inputs you can read, map each scenario to a screen and flag missing evidence. Ask me about unresolved decisions. Design only, no application code.

## A. Database schema

> Propose my feature's part of the shared SQLite database. For every scenario and screen, show which tables and fields are read or changed and why. Identify shared dependencies and who writes each record. List each field's type, required or optional status, primary and foreign keys, uniqueness, checks and deletion rules. Describe relationships in both directions using Barker notation. Check at least second normal form by identifying candidate keys and any fields depending on only part of a key. Walk through one successful and one failed example. Flag conflicts with the shared model and explain alternatives.

## B. API interface

> Map each screen action and exception to an existing or proposed Flask route. Distinguish shared routes from my own. For every route give the HTTP method, resource path, preconditions, path and query parameters, body fields, types, required values, validation, database effects, success status and response fields, and possible errors with status codes and messages. Include fictional request and response examples. Identify file downloads and empty responses. Check CRUD coverage and point out missing or duplicate routes.

## C. Folder structure and integration

> Show my feature inside the shared Flask folder tree. Explain models (data), views (Jinja screens), controllers (requests), services (feature logic), tests, static assets and configuration. Mark shared versus individual files. Trace one user action through these parts and back to the screen. Explain how my feature fits the group architecture and technology stack. Flag assumptions and propose questions for my own self-check. Do not complete the review for me.

## Individual evidence record

Use the following checklist across files 01–09 in your own folder. Repeat the following for each artefact. Keep the actual AI draft alongside your revised version. Link shared documents at a specific revision when possible.

| Record | Fill in yourself |
|---|---|
| Date, author, feature and artefact | |
| Approved use case steps and screen references | |
| AI tool and sections assisted | |
| Exact prompts and follow-ups used | |
| Original AI output or link to saved Markdown draft | |
| Self-check against course checklist and specific findings | |
| Student revision alongside original, including reasons for accepting, changing or rejecting suggestions | |
| First teammate's annotation, date and your response | |
| Second teammate's annotation, date and your response | |
| Revised design and remaining decisions | |
| Tutor decision, date and any required revisions | |

Keep the group architecture and technology stack with the team's Markdown design records. Record actual reviews and wait for the tutor's Green Card before coding. Follow any Week 13 lab template supplied by the tutor.

Reference: Project Guidebook DIT_CIP_2_5.pdf, pp. 6–7 and 10–11. The prompt sequence and file layout above are suggestions.
