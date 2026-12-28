# UC-05 (Jun Kang): Generate and manage the consolidated Excel workbook

**Actor:** OVOL staff member using automatic generation, Continue to Excel, Regenerate or Workbooks management

**Goal:** Produce one workbook for manual entry into Pronto, and manage saved workbooks.

**Preconditions:** For Excel generation, the checks in UC-04 have finished and at least one usable order exists.

**Main flow:**

1. The system opens Excel Generation Progress and retrieves the current extraction results for the workbook.
2. It combines the usable PDF and HTML details into one workbook. Each item keeps its PO number and source filename, missing values stay blank, and any cancellation or completion status stays visible.
3. It lists the reported issues, including unreadable files by name, so staff can follow up.
4. The system saves the workbook, adds or updates its row in Workbooks and returns the outcome to UC-04, which opens Summary and Issues.

**Alternative flow:**

- 1a. Staff open Workbooks from the sidebar → they search by workbook name or by a filename inside it. Each row shows the date, number of files and POs, issues and status. Selecting the file count opens File History filtered to that workbook.
- 1b. Staff download a saved workbook again → they choose Download on its row. The system delivers the saved file without rerunning extraction or generation. If the download fails, staff can retry.
- 1c. Staff rename a workbook → they choose Rename, enter a name and save. Its files, results and report stay linked. Cancel keeps the current name.
- 1d. A workbook is Outdated because a file or result was replaced or deleted (UC-01, UC-02, UC-03) → staff choose Regenerate. The system first opens Extraction Progress and extracts the replaced files again (UC-02, UC-03), then runs steps 1 to 4 with the current results and updates the same workbook.
- 1e. Staff choose Delete on a workbook. Show its name and upload count, explain the full scope and warn that deletion cannot be undone. Cancel leaves everything unchanged. After confirmation, permanently remove the workbook and all its app-stored source files, extraction results, orders, items, report, issues, Excel export and processing runs. Remove its entries from Workbooks and File History. Leave other workbooks, original documents on the user’s device and earlier downloads untouched.
- 1f. If processing is in progress, block deletion and ask staff to wait. Check again at confirmation. If the workbook is already gone, refresh the list. To process those documents again, staff must upload them as a new workbook.
- 2a. Some files failed but others produced usable orders → the system includes the usable orders and lists the failed filenames among the issues.
- 2b. Follow the [shared field rules](docs/week-13/README.md#purchase-order-field-rules). Export whole quantities and display money to two decimal places. Leave missing or invalid fields blank after review. Exclude unusable orders and deliberately removed results. Regenerate uses current results and processes outstanding replacements without restoring deleted results.
- 4a. Generation or saving fails → the system records the failure. Staff use Retry Excel generation in UC-04 without repeating extraction.

**Postcondition:** Workbooks reflects successful saves, renames and regenerations. A generation failure allows retry. After permanent deletion, old links cannot open the workbook, its files or report.

**CRUD:** Create: generate the workbook · Retrieve: Workbooks list and download · Update: rename or regenerate · Delete: delete the workbook

---

## Figma AI prompt 

### U — User

The primary user is an OVOL staff member who processes purchase orders (POs) from government agencies and schools. They spend time reading POs in different formats and manually typing details such as item descriptions, quantities and prices. This repetitive work slows them down and makes it easy to mistype or miss information. They need a tool that automatically extracts PO details into one Excel workbook, reducing the time and errors involved in manual data entry.

### B — Business

OVOL Singapore is a wholesale distributor of paper and print media and part of the Japan Pulp & Paper Group. In its order-processing workflow, OVOL prioritises efficiency, accuracy and keeping staff in control of what goes into Pronto, its business system. Its goal for this project is to reduce the time staff spend retyping purchase order details and lower the risk of human error when processing orders from government agencies and schools. Staff enter the results into Pronto by hand; the tool never writes to Pronto. No file is ever silently dropped: an unreadable file is always shown by name.

### A — Aesthetic

High-fidelity desktop prototype for OVOL's internal purchase order tool. Desktop frames are 1440 × 900 px with a light grey page background (#F8FAFC), white panels with a 1 px #E2E8F0 border and 12 px corner radius, dark text #0F172A and secondary text #475569 or #64748B. Use Inter throughout: page headings 24 to 30 px Semi Bold, section headings 16 to 20 px Semi Bold, body and table text 14 px Regular, labels 12 to 13 px.

Reuse the shared components on the SHARED page instead of drawing new ones:

1. **Sidebar v2:** 240 px wide, full height, white, 1 px #E2E8F0 right border, 24 px padding. Title "OVOL PO Extraction Tool" 16 px Semi Bold. Three navigation items, Upload, File History and Workbooks, each 44 px tall with 6 px radius and 14 px Regular labels. States: Default (no fill, #0F172A), Active (#EFF6FF fill, #2563EB label), Hover (#F1F5F9 fill), Focus (1 px #2563EB outline).

2. **Button:** 8 px radius, 8 px top and bottom and 16 px side padding, 14 px Semi Bold label. Primary = #2563EB fill, white label. Secondary = white fill, 1 px #CBD5E1 border, #334155 label. Danger = white fill, 1 px #FCA5A5 border, #B91C1C label. Primary disabled = Primary at 45% opacity.

3. **Status badge:** pill, 4 px top and bottom and 10 px side padding, a 6 px dot before a 12 px Semi Bold label. Processed = #DCFCE7 fill, #15803D text. Missing details = #FEF3C7 fill, #B45309 text. Could not extract = #FEE2E2 fill, #B91C1C text. Not processed = #F3F4F6 fill, #4B5563 text.

4. **Workflow step indicator:** four steps, Upload, Extraction, Excel Generation and Summary, joined by 1 px #E2E8F0 connectors. Each step is a 28 px circle and a 14 px Medium label. Completed = #15803D circle with a white check and green label. Active = #2563EB circle with a white step number and blue label. Pending = white circle with a grey number and #64748B label.

5. **Demo / Device toggle:** a pill segmented control reading "Desktop | Mobile" (12 px Medium), white with a 1 px #CBD5E1 border; the active segment is #0F172A with white text. It is a presentation control, not part of the real app. On desktop frames place it inside the sidebar area at x 16, y 760 with Desktop active.

Pair every status colour with its text label, meet WCAG AA contrast and show visible hover and keyboard focus states. No gradients, heavy shadows or illustrations; use only simple outlined icons. Use the fictional demo data exactly as written: Workbook 12 contains School-A.pdf (PO-1201, line 2 A3 copier paper has no quantity), School-B.html (PO-1202) and School-C.pdf (scan too blurry to read). Workbook 13 contains School-D.pdf (PO-1301), School-E.html (PO-1302) and School-F.pdf (PO-1303). Link the main actions so the team can click through the workflow during the demo.

---

## Prompt 1 · Excel Generation Progress

### S — Screen

Create three 1440 × 900 desktop frames that share one layout: "Workbook 12 / Excel Generation Progress" (from 2 POs), "Workbook 13 / Excel Generation Progress" (from 3 POs) and "Workbook 12 / Excel Generation Progress (Regenerate)" (from 3 POs, after the replaced files were extracted again). Include the loading state and the success state.

### C — Constraints

1. Sidebar v2 with no item active.

2. Page header: breadcrumb "Workbook 12 / Excel Generation" 14 px #475569 (Workbook 13 on the Workbook 13 frame), heading "Excel Generation Progress" 24 px Semi Bold and "Preparing your consolidated Excel workbook." 14 px #475569.

3. Workflow step indicator: Upload and Extraction completed with green checks, Excel Generation active in blue, Summary pending.

4. Centred white generation panel (1 px #E2E8F0 border, 12 px radius): an outlined spreadsheet icon in a light blue circle; "Generating Excel for Workbook 12 from 2 POs." 20 px Semi Bold ("Workbook 13 from 3 POs" and "Workbook 12 from 3 POs" on the other frames); "Combining usable purchase order details into one workbook." 14 px #475569; a 480 × 8 px indeterminate loading bar (#E2E8F0 track with a short #2563EB segment moving across); an info icon with "No action is required. Summary and Issues will open automatically." 14 px #475569.

5. Do not show percentages, estimated times or technical processing stages, and add no buttons: download and retry belong to the Summary and Issues page.

6. Success state (variant of the same panel): the icon becomes a green check, the title becomes "Excel workbook generated successfully", the line reads "2 purchase orders have been consolidated into one workbook." (3 on the other two frames), the bar is full and green, and the note reads "Workbook saved. Opening Summary and Issues…". Keep the surrounding layout.

7. Prototype: after a short delay switch to the success state, then open the matching report: "Workbook 12 / Summary and Issues / Workbook ready", "Workbook 13 / Summary and Issues / Workbook ready" or "Workbook 12 / Summary and Issues / Workbook ready (after regenerating)".

---

## Prompt 2 · Workbooks

### S — Screen

Create one 1440 × 900 frame named "Workbook". Each upload creates one workbook. On the Workbook page, staff can download a saved workbook, view its report, rename it or delete it.

### C — Constraints

1. Sidebar v2 with Workbooks active.

2. Main area 1200 px wide, 40 px top and 48 px side padding, 24 px gaps. Header "Workbooks" 24 px Semi Bold and "Each upload creates one workbook. Download it, view its report or open the files it was made from." 14 px #64748B.

3. Toolbar: a 360 × 40 px search field with placeholder "Search by workbook or file name" (it also finds a workbook by a filename inside it) and an "All statuses" dropdown (150 px).

4. Table card (white, 1 px #E2E8F0 border, 12 px radius). Header row 44 px, #F8FAFC, 12 px Semi Bold #64748B labels: Workbook (170 px), Created (130 px), Files (90 px), POs (60 px), Status (220 px), Actions (remaining). Body rows 56 px with 1 px dividers: workbook name as a blue 14 px Medium link; Created 14 px #475569; Files as a blue link such as "3 files"; POs as a number; Status as a 7 px coloured dot plus 13 px Medium text (green #166534 "Ready · No issues" or amber #B45309 "Ready · 2 issues"); Actions = Secondary "Download", Secondary "View report", 13 px Medium #475569 "Rename" and 13 px Medium red "Delete". For Delete, show the confirmation from UC-05 step 1e. After success return to the refreshed list.

5. Rows: Workbook 13, 10 Dec 2026, 3 files, 3, Ready · No issues · Workbook 12, 9 Dec 2026, 3 files, 2, Ready · 2 issues · Workbook 11, 2 Dec 2026, 3 files, 3 · Workbook 10, 28 Nov 2026, 4 files, 4 · Workbook 9, 25 Nov 2026, 2 files, 2 · Workbook 8, 21 Nov 2026, 5 files, 5 · Workbook 7, 18 Nov 2026, 3 files, 3 (all except Workbook 12 are Ready · No issues).

6. Below the table: "Select a file count to see those files in File History." 13 px #64748B.

7. Prototype: Workbook 12 and its "3 files" link open "File History / Filtered by Workbook 12"; View report on Workbook 12 opens "Workbook 12 / Summary and Issues / Workbook ready".

---

## Prompt 3 · Workbooks / Workbook 12 outdated (after replacing files)

### S — Screen

Create one 1440 × 900 frame named "Workbooks / Workbook 12 outdated (after replacing files)", shown after staff replaced School-A.pdf and School-C.pdf in File History.

### C — Constraints

1. Same layout as Prompt 2.

2. Between the header and the toolbar, a full-width amber banner (#FFFBEB fill, 1 px #FDE68A border, 10 px radius, 14 px top and bottom and 20 px side padding): "Workbook 12 is outdated" 14 px Semi Bold #92400E and "School-A.pdf and School-C.pdf were replaced. Regenerate to extract them again and rebuild the workbook." 13 px #92400E, with a Primary button "Regenerate Workbook 12" on the right.

3. The Workbook 12 row shows an amber dot with "Outdated · 2 files replaced" and its actions become a Primary "Regenerate" button, "Rename" and "Delete" (no Download or View report until it is regenerated).

4. Prototype: both Regenerate buttons open "Workbook 12 - Extraction progress (Regenerate)", which leads to "Workbook 12 / Excel Generation Progress (Regenerate)" and then the updated report.

---

## Prompt 4 · Mobile versions

### S — Screen

Create mobile versions of Workbook 12 / Excel Generation Progress, Workbook 12 / Excel Generation Progress (Regenerate), Workbooks and Workbooks / Workbook 12 outdated (after replacing files).

### C — Constraints

Mobile rules shared by every mobile frame: 393 px wide (iPhone 16); keep 852 px tall unless the content is longer, then let the frame grow. Put a 56 px Mobile / Top bar at the top (white, 1 px #E2E8F0 bottom border, "OVOL PO Extraction Tool" 15 px Semi Bold on the left, Demo / Device toggle with Mobile active on the right). Put a 64 px Mobile / Tab bar at the bottom (white, 1 px #E2E8F0 top border) with Upload, File History and Workbooks, each a 20 px outlined icon above an 11 px label; the active tab is #2563EB Semi Bold and the others #64748B. The content column has 16 px side padding, 20 px top padding and 16 px gaps. Page titles are 22 px Semi Bold. Tables become stacked white cards (1 px #E2E8F0 border, 12 px radius, 14 to 16 px padding). Buttons stretch to full width. The step indicator becomes a line such as "Step 2 of 4 · Extraction" (12 px Semi Bold, #2563EB) above four 4 px bars: green #16A34A for done, blue #2563EB for current, #E2E8F0 for pending. Keep the same wording, data, colours and components as the desktop frame so the two versions look like one product. Name each mobile frame "Mobile / " plus the desktop frame name, place it 80 px to the right of its desktop frame, and link each frame's toggle to its counterpart in both directions.

1. **Excel generation:** title "Excel Generation Progress" with "Workbook 12 · Preparing your consolidated Excel workbook." (or "Rebuilding" on the regenerate frame), the step line at step 3, then a centred card with the icon in a light blue circle, the "Generating Excel for Workbook 12 from 2 POs." title (3 POs on the regenerate frame), the 14 px line, a 6 px indeterminate bar and the 12 px note. No tab is active.

2. **Workbooks:** title "Workbooks" with "Each upload creates one workbook.", the search field, then one card per workbook: name as a 15 px Semi Bold blue link with the status dot and text on the right; a 12 px line such as "9 Dec 2026 · 3 files · 2 POs" with "3 files" as a blue link; then Download and View report buttons side by side and a "•••" menu for Rename and Delete. Workbooks is the active tab.

3. **Outdated:** the amber banner stacks its title, text and a full-width Primary "Regenerate Workbook 12" button; the Workbook 12 card shows "Outdated · 2 files replaced" and a full-width Primary "Regenerate" button.

4. **Prototype:** mirror the desktop links between the mobile frames.
