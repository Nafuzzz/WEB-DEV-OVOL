# OVOL feature communication

**Step 7 · Group design proposal · 28 December 2026**

The browser sends requests to one Flask application. The shared workflow controller calls the five members’ Python services directly. Each service returns data to the controller. The browser uses the controller’s response to decide which page to show. This lets the team test a feature with sample inputs while other features are unfinished.

## 1. Which URL opens which screen?

The [Week 13 guide](https://github.com/Nafuzzz/WEB-DEV-OVOL/blob/main/docs/week-13/README.md#api-route-reference) lists 26 operations. The first three rows below add page addresses to that list. The remaining rows reuse existing operations. Desktop and mobile use the same addresses.

| Screen | Open with GET | Owner | What staff see |
|---|---|---|---|
| Upload | `/` | Si Kiat | Empty form with file selection and optional workbook name. |
| Extraction Progress | `/runs/{r}/extraction` | Shared | Files attempted, total selected and current stage, including validation. |
| Excel Generation Progress | `/runs/{r}/generation` | Jun Kang | Generation status for this run. |
| File History | `/files` | Si Kiat | Source files and actions. Use `/files?workbook_id=12` for the proposed workbook filter. |
| PDF result | `/files/{f}/pdf-result` | Nafiz | Shared results layout with the selected PDF’s data. |
| HTML result | `/files/{f}/html-result` | Jayden | Same layout with the selected HTML file’s data. |
| Summary and Issues | `/workbooks/{w}/report` | Skyler | Findings, review actions and Excel outcome. |
| Workbooks | `/workbooks` | Jun Kang | Saved workbooks and management actions. |

**IDs identify different things.** In the example below, workbook 12 groups three uploaded files. Run 41 is one attempt to process them. A later retry has a different run ID but keeps workbook ID 12. Replace `{r}` with a run ID, `{w}` with a workbook ID and `{f}` with a file ID.

**Reading versus processing.** Opening `GET /runs/41/extraction` returns the page. Its script reads `GET /runs/41` for the latest status. Only `POST /runs/41/next` advances the work. A refresh checks saved progress first. It never repeats the original upload.

## 2. One workbook from upload to download

```mermaid
flowchart TD
  A["Si Kiat · Save files"] --> B["Shared · Start run"]
  B --> C{"Next file type"}
  C -->|PDF| D["Nafiz · Read PDF"]
  C -->|HTML| E["Jayden · Read HTML"]
  D --> F["Save attempt and update count"]
  E --> F
  F -->|More files| C
  F -->|All attempted| G["Skyler · Check all current results"]
  G -->|Clean| H["Jun Kang · Generate Excel"]
  G -->|Issues| I["Skyler · Show findings"]
  I -->|Retry affected files| B
  I -->|Continue with usable orders| H
  H --> J["Skyler · Show outcome"]
  J -->|Ready| K["Download saved Excel file"]
```

A failed file counts as an attempt. If no order has both a PO number and at least one readable item description, the server blocks Continue to Excel. Staff can retry eligible files or replace originals through File History.

| Handoff | Sender supplies | Receiver does |
|---|---|---|
| Upload → workflow | Accepted file IDs, workbook ID, revision, file versions and types | Save the run and its selected files. Return a progress URL and any rejected filenames. If nothing is accepted, stay on Upload and create no run. |
| Workflow → extractor | One saved source with a verified type, file ID and version | Read the original through private storage. Return the common result below, including partial data or a failure reason. |
| Extractor → shared result service | Current result and selected run entry | Recheck workbook revision and file version. Save the result, orders, items and progress together. Count the attempt once. |
| Workflow → Skyler | All current results for the workbook, including failures | Save findings with the workbook revision. Count files, orders and affected lines separately. Decide whether generation can start. |
| Skyler → Jun Kang | Validated revision, usable orders, item lines, findings and review decision | Recheck eligibility on the server. Build an export from saved data. Keep missing or invalid values blank. |
| Jun Kang → Skyler | Generation outcome and saved export reference on success | Update the report. Show Download Excel on success or a retry action on failure. |

## 3. Data both extractors return

Nafiz and Jayden use the same field names in `app/shared/extraction_schema.py`. Each extractor reads its own format. The shared result service maps these fields to the [database](Shared-Database.md). This proposed example uses fictional values and omits no header fields.

```json
{
  "file_id": 101,
  "version": 1,
  "status": "Missing details",
  "reason": null,
  "orders": [
    {
      "platform": "GeBIZ",
      "po_number": "PO-1201",
      "invoicing_po": "INV-1201",
      "sub_business_unit": "Finance",
      "address": "Example School, Store 1",
      "contact_name": "Example Buyer",
      "contact_number": "00000000",
      "instructions": "Deliver to the store",
      "order_status": null,
      "items": [
        {"line_no": 1, "description": "A4 paper", "quantity": 2, "unit_price": 315, "amount": 630},
        {"line_no": 2, "description": "A3 paper", "quantity": null, "unit_price": 630, "amount": null}
      ]
    }
  ]
}
```

- Money in this result uses integer cents. The first line represents two units at $3.15 each, totalling $6.30. A missing value is `null`. Preserve a real zero.
- Keep identifiers and phone numbers as text. For the HTML test layout use Order No. as the PO number. Preserve PDF suffixes and link later pages to the correct order.
- For an unreadable file, return `Could not extract`, a readable reason and an empty orders list. Continue with the other files.
- Skyler checks all current results even when every extractor reports `Processed`. Each issue uses the source file ID when available. A filename is for display only.

## 4. Progress and screen changes

After `POST /uploads` accepts the files, return the new workbook and run IDs, the extraction page URL and any file errors. The progress pages share this proposed status response from `GET /runs/41` and `POST /runs/41/next`.

```json
{
  "workbook_id": 12,
  "run_id": 41,
  "revision": 1,
  "stage": "Extracting",
  "attempted": 2,
  "total": 3,
  "next_url": "/runs/41/extraction"
}
```

| Saved stage | Browser behaviour |
|---|---|
| Extracting | Stay on Extraction Progress. Request the next pending file only after the previous response. |
| Validating | Show “Checking results”. The next step checks the whole workbook, including unchanged results. |
| Awaiting review | Stop automatic requests and open the report. Enable Continue only for usable orders and a current revision. |
| Generating | Open Excel Generation Progress. Advance the generation step once. Show generation status separately from file counts. |
| Completed | Open the current report for a full workbook run. A one-file action updates its File History row instead. |
| Failed | Stop automatic requests. Show the failure and recovery action on the report if available, otherwise on the current screen. |
| Cancelled | Stop automatic requests. Show the outdated report or return to Workbooks if the report is unavailable. |

When the returned URL matches the current page, update the display in place. Opening an old progress link should read the saved stage before advancing. Closing the page pauses further requests after the current one finishes. The server checks the saved run entry and rejects stale changes even when two tabs are open.

## 5. Decisions, retries and downloads

| Staff action | Request and handoff |
|---|---|
| Continue to Excel | Skyler’s page sends `POST /workbooks/12/excel` with mode `continue`, the reviewed run ID and expected revision. Jun Kang’s service verifies the saved report and usable orders. Return the generation URL for that run. |
| Retry affected files | `POST /workbooks/12/retry` with the expected revision starts a new run. Select distinct eligible source IDs from current findings. Skip deliberately deleted results. Recheck the full workbook afterwards. |
| Extract or Re-extract one file | In File History, POST to the matching PDF or HTML result URL when no result exists. Use PUT to retry an existing failed attempt. Show Extracting on that row. Finish with Open result or Retry. Leave earlier outputs Outdated until regeneration. |
| Replace an original | `PUT /files/101` accepts a replacement of a supported type. On success, increment the file version, clear its deleted-result flag and invalidate the old review. A rejected replacement leaves the original untouched. |
| Regenerate | `POST /workbooks/12/excel` with mode `regenerate` and the current revision starts a new run. Extract replacements, reuse unchanged results and repeat validation. If no files need extraction, begin at validation without showing a 0/0 progress bar. |
| Retry failed generation | Use the same Excel operation with proposed mode `retry_generation`. Check the revision and previous decision. Retry only the export when the data remains current. Preserve the last saved copy until the new one succeeds. |
| Download | Both pages use `GET /workbooks/12/excel`. Skyler’s PDF uses `GET /workbooks/12/report.pdf`. Retrying a download retrieves the saved output without rerunning extraction. |

Automatic generation uses the same Python service as manual generation. A browser cannot mark an export Ready by supplying its own outcome. The report service checks the saved generation result.

## 6. Checks each member can run independently after approval

| Scenario | Expected result |
|---|---|
| Workbook 12 has a missing quantity in A, a clean HTML order in B and an unreadable C | Show 3/3 attempted, two usable orders and review before Excel. Retry A and C only. Validate A, B and C together afterwards. |
| Workbook 13 has only clean results | Skip manual review, generate once and show the same saved export from both download locations. |
| Two files share a name and only file 2 has issues | Retry file 2 once even if several findings refer to it. Never guess a source from the filename. |
| An original changes during review | Mark older outputs Outdated. Disable Continue and group retry. A stale request returns HTTP 409 with a regeneration action. |
| Staff delete one result, then regenerate | Keep its source. Skip that result until explicit re-extraction or replacement. |
| Staff delete a source after 3/3 completed | Keep the historical count. Clear the old issue’s source link and preserve its displayed filename. |
| Staff delete a workbook | Reject deletion during processing with HTTP 409. After confirmed deletion, old links return HTTP 404 without order details. |

**Review evidence.** ChatGPT drafted this proposal from the [project structure](Project-Structure.md), [system architecture](System-Architecture.md), database design and GitHub guide. The three page URLs, response examples, filter name and Excel modes are proposed team conventions. Retain student revisions and both peer annotations separately. Tutor approval remains pending.
