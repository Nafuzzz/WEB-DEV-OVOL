## UC-04 (Skyler): Review the Summary & Issues Report and Download Excel

**Actor:** OVOL staff member

**Goal:** See what was extracted, decide what to do about any issues, share the report when a file needs to be sent again, and download the workbook.

**Preconditions:** Extraction has finished for every file in the workbook, including failed attempts.

### Main flow

1. The system checks the combined PDF and HTML results for missing fields and unreadable files. For example, it checks for a missing quantity on any item line, and for a missing invoicing PO number only on a GeBIZ order.
2. The system creates and saves the report for the workbook. It counts files, POs and affected item lines separately.
3. If issues exist, Summary and Issues opens. Each issue shows the source filename, what happened and, where available, the PO number and item line.
4. Staff review the findings and click Continue to Excel. The system starts UC-05 (Jun Kang) with the usable data.
5. When generation finishes, the same page updates its Excel section with the outcome and the number of POs in the workbook.
6. Staff click Download Excel and use the workbook for manual entry into Pronto.

### Alternative flow

- **1a.** Staff reopen a saved report → in Workbooks they choose View report. Summary and Issues shows the saved extraction findings and the recorded Excel outcome. If Excel generation has not run yet, the Excel section shows it as pending.
- **1b.** Staff delete a saved report → on the reopened report they choose Delete report and confirm. The system removes the report and the Workbooks row shows that no report is saved. The files, results and workbook stay. Processing the workbook again creates a new report. Deleting the whole workbook (UC-05) also removes its report and issues. Opening an old report link then shows an unavailable notice with no order details or downloads.
- **3a.** No issues are detected → the system saves the report and starts UC-05 automatically. Staff first see the page at step 5.
- **3b.** A file needs to be sent again → staff click Download report. The system downloads the report as a PDF listing each affected file and, where available, its PO number, item line and problem. Staff send it to the customer who issued the PO so they can send a clearer or corrected file, which staff then upload through Replace in File History (UC-01).
- **4a.** Staff choose Retry affected files → the system returns to Extraction Progress, retries those files and refreshes the report. If all issues clear, Excel generation starts automatically.
- **4b.** A value is missing in the original PO → the report names the field. Staff can continue with it blank, or replace the source file through File History (UC-01).
- **4c.** No usable orders were extracted → Continue to Excel is unavailable. Staff can retry, or replace the affected files through File History (UC-01).
- **4d.** Check the [shared field rules](docs/week-13/README.md#purchase-order-field-rules). A usable order needs a PO number and at least one readable item description. Flag other missing or invalid values for review. Exclude unusable orders and deliberately removed results with reasons. Recheck all current results after a group retry.
- **5a.** Excel generation failed → the Excel section shows the failure. Staff click Retry Excel generation, which repeats UC-05 using the saved extraction results.
- **6a.** The download fails → staff retry the download using the same saved workbook.

### Postcondition

The workbook has a saved report covering extraction and Excel generation. Staff have downloaded the workbook or know which files need attention.

### CRUD

- **Create:** save the report
- **Retrieve:** reopen it from Workbooks or download it
- **Update:** refresh it after a retry or regeneration
- **Delete:** delete the report

---

## Figma AI prompt · Skyler

*Documentation note: These five consolidated prompt groups summarise the 11 iterative design prompts. They are not verbatim copies of the original AI chat.*

How to use: start a new Figma AI chat, paste the shared context once, then paste the prompts one at a time in the order below. Name every frame exactly as written in S so the prototype links between members' screens line up.

### Shared context (paste once at the start of each Figma AI chat)

**U — User**

The primary user is an OVOL staff member who processes purchase orders (POs) from government agencies and schools. Staff need to review the extracted purchase order details, identify missing information or unsuccessful extractions, and ensure they understand what is included in the consolidated Excel workbook before manually entering the information into Pronto.

The user needs a clear summary of extraction results, identifiable issues, recovery options and access to the generated workbook without having to inspect every individual purchase order manually.

**B — Business**

OVOL Singapore is a wholesale distributor of paper and print media and part of the Japan Pulp & Paper Group. Its goal for this project is to improve operational efficiency and reduce human errors when processing purchase orders from government agencies and schools.

The Summary and Issues feature provides a quality-control checkpoint between extraction, Excel generation and manual entry into Pronto. Missing values must not be invented, and unreadable files must not be silently excluded without informing staff.

Staff remain in control of whether to proceed with usable information, retry extraction or request corrected source files. The tool generates Excel workbooks for manual entry and does not directly write information into Pronto.

**A — Aesthetic**

Create a high-fidelity prototype consistent with the existing OVOL PO Extraction Tool.

Desktop frames are 1440 × 900 px with:

- Light grey page background: #F8FAFC.
- White content panels with 1 px #E2E8F0 borders and 12 px corner radius.
- Primary text: #0F172A.
- Secondary text: #475569 or #64748B.
- Inter typography throughout.
- Page headings: 24–30 px Semi Bold.
- Section headings: 16–20 px Semi Bold.
- Body and table text: 14 px Regular.

Reuse the shared components on the SHARED page:

1. **Sidebar v2:** 240 px wide, containing Upload, File History and Workbooks. No sidebar item is highlighted on processing and summary pages.
2. **Primary buttons:** #2563EB background with white text and 8 px corner radius.
3. **Secondary buttons:** White background with #CBD5E1 border.
4. **Danger buttons:** White background with red border and text.
5. Status badges:
   - **Processed:** Green background #DCFCE7 and text #15803D.
   - **Missing details:** Amber background #FEF3C7 and text #B45309.
   - **Could not extract:** Red background #FEE2E2 and text #B91C1C.
   - **Not processed:** Grey background #F3F4F6 and text #4B5563.
6. **Workflow step indicator:** Upload, Extraction, Excel Generation and Summary. Completed steps are green, active steps are blue and pending steps are grey.
7. **Desktop / Mobile toggle:** Positioned at the bottom of the desktop sidebar and in the mobile top bar. This is a presentation control rather than an actual application feature.

Use clear visual hierarchy, consistent spacing, accessible colour contrast and simple outlined icons. Pair every status colour with a text label.

Maintain consistent fictional purchase order data across all group members' screens.

---

### Prompt 1 · Summary and Issues (Before Excel)

**S — Screen**

Create a Summary and Issues page for Workbook 12, allowing staff to review extraction results before Excel generation.

**C — Constraints**

1. Display 2 usable POs from 3 source files, with their respective extraction statuses.
2. Highlight the missing quantity in School-A.pdf and the unreadable School-C.pdf.
3. Explain that the missing quantity remains blank and the unreadable file will be excluded.
4. Provide Download report, Retry affected files and Continue to Excel buttons.
5. Maintain the shared OVOL layout, colours and navigation.

---

### Prompt 2 · Summary and Issues (Workbook Ready)

**S — Screen**

Create three workbook-ready states showing the extraction results and Excel generation outcome for Workbook 12, Workbook 12 after regeneration and Workbook 13.

**C — Constraints**

1. Reuse the Before Excel layout, with Excel Generation completed and Summary active.
2. For Workbook 12, display 2 usable POs, the missing quantity and the excluded file.
3. For Workbook 12 after regeneration and Workbook 13, display 3 successfully processed POs with no detected issues.
4. Provide Download Excel, Download report, Back to Workbooks and Delete report buttons.
5. Remind staff to verify flagged information before manually entering the data into Pronto.

---

### Prompt 3 · Summary and Issues (Exception Handling)

**S — Screen**

Create three exception states for no usable orders, Excel generation failure and download failure.

**C — Constraints**

1. No usable orders: Display the failed extraction results, disable Continue to Excel and allow staff to retry or replace affected files.
2. Excel generation failed: Display the failure and allow staff to retry generation using saved extraction results.
3. Download failed: Allow staff to retry downloading the saved workbook without repeating extraction or generation.
4. Use clear error messages, consistent red indicators and appropriate recovery actions.

---

### Prompt 4 · Delete Report Confirmation

**S — Screen**

Create a confirmation dialog that appears when staff select Delete report on the Summary and Issues page.

**C — Constraints**

1. Display a confirmation message identifying the report being deleted.
2. Explain that only the saved report will be removed, while the original files, extraction results and Excel workbook remain available.
3. Provide Cancel and Delete report buttons, with a red destructive confirmation action.
4. After confirmation, return staff to Workbooks and indicate that no report is saved.

---

### Prompt 5 · Mobile responsive designs

**S — Screen**

Create mobile versions of the three main Workbook 12 Summary and Issues screens: Before Excel, Workbook ready and Workbook ready after regeneration.

**C — Constraints**

1. Use 393 × 852 px mobile frames with vertically scrollable content.
2. Replace the desktop sidebar with a fixed top bar and bottom navigation bar.
3. Convert source file tables into stacked cards and make action buttons full width.
4. Maintain the same extraction results, issue messages, functionality and visual identity as the desktop versions.
5. Connect the Desktop / Mobile toggles to their corresponding frames in both directions.

### Orginal Figma AI prompts used to make the prototype

### Summary and Issues (Before Excel)

**S — Screen**

Create a desktop frame named “Workbook 12 / Summary and Issues / Before Excel” for the OVOL PO Extraction Tool.

Reuse the existing shared layout, typography, sidebar, buttons, status badges and workflow progress indicator.

**C — Constraints**

- Show Upload and Extraction as completed, Excel Generation as pending and Summary as active.
- Display “2 of 3 files produced usable POs.”
- Display 2 purchase orders and 3 readable item lines.
- Create three extraction status cards:
  - Processed: 1
  - Missing details: 1
  - Could not extract: 1

**Source files table**

- School-A.pdf — PO-1201 — Missing details.
- School-B.html — PO-1202 — Processed.
- School-C.pdf — Could not extract.

**Issues section**

- School-A.pdf: Missing quantity for A3 copier paper on item line 2 of PO-1201.
- School-C.pdf: Unreadable scanned PDF. No purchase order data could be extracted.

**Excel results section**

Display that Excel has not been generated yet.

Explain that if staff continue, the missing quantity will remain blank and School-C.pdf will be excluded from the workbook.

**Action buttons**

- Download report — Download a PDF containing the identified issues.
- Retry affected files — Retry School-A.pdf and School-C.pdf only.
- Continue to Excel — Primary blue button that proceeds to Workbook 12 Excel Generation Progress.

Do not show Download Excel because the workbook has not been generated.

Maintain the existing OVOL design system and do not modify other group members' frames.

### Summary and Issues (Before Excel) - Mobile Version

**S — Screen**

Create a separate mobile frame named “Mobile / Workbook 12 / Summary and Issues / Before Excel” based on the existing desktop Before Excel page.

Do not resize or modify the original desktop frame.

**C — Constraints**

**Mobile layout**

- Frame dimensions: 393 × 852 px.
- Use a fixed 56 px top navigation bar.
- Use a fixed 64 px bottom navigation bar containing Upload, File History and Workbooks.
- Use vertically scrollable content with 16 px side padding.
- Display the Desktop / Mobile toggle with Mobile selected.

**Workflow progress**

- Display “Step 3 of 4 · Review before Excel.”
- Replace the desktop workflow indicator with four compact progress bars.

**Extraction results**

Display “2 of 3 files produced usable POs.”

Keep three compact status cards in one row:

- Processed: 1.
- Missing details: 1.
- Could not extract: 1.

Convert the source files table into vertically stacked cards:

- School-A.pdf — PO-1201 — Missing details.
- School-B.html — PO-1202 — Processed.
- School-C.pdf — Could not extract.

**Issues and Excel results**

Preserve the missing quantity and unreadable PDF warnings from the desktop version.

Explain that the missing quantity remains blank and School-C.pdf will be excluded if staff continue.

**Action buttons**

Use full-width, vertically stacked buttons in the following order:

1. Continue to Excel — Primary blue button.
2. Download report — Secondary button.
3. Retry affected files — Secondary button.

Maintain the same information, functionality, colours and typography as the desktop version.

Connect the Desktop / Mobile toggles in both directions between the corresponding frames.


### Summary and Issues (Workbook Ready)

**S — Screen**

Create a desktop frame named “Workbook 12 / Summary and Issues / Workbook ready.”

Reuse the existing Before Excel frame and maintain the same layout, sidebar, typography, colours and shared components.

**C — Constraints**

Show Upload, Extraction and Excel Generation as completed, with Summary active.

Preserve the existing extraction results:

- 2 of 3 files produced usable POs.
- 2 purchase orders.
- 3 readable item lines.
- Processed: 1.
- Missing details: 1.
- Could not extract: 1.

Keep the existing source files table and issue descriptions unchanged.

**Excel results section**

Update the Excel results section to display:

“Workbook ready · 2 POs included.”

Explain that:

- The missing quantity in School-A.pdf remains blank.
- School-C.pdf was excluded from the generated workbook.
- Staff should verify flagged information before manually entering the data into Pronto.

**Action buttons**

Replace the previous Before Excel actions with:

- Download Excel — Primary blue button.
- Download report — Secondary button.
- Back to Workbooks — Secondary button.
- Delete report — Red outlined destructive button.

Remove Continue to Excel and Retry affected files because Excel generation has already been completed.

Ensure that selecting View report from Workbooks reopens the saved Summary and Issues report.

Maintain the same visual hierarchy and layout as the Before Excel page.

### Summary and Issues (Workbook Ready) - Mobile Version

**S — Screen**

Create a separate mobile frame named “Mobile / Workbook 12 / Summary and Issues / Workbook ready” based on the existing desktop Workbook Ready page.

Reuse the mobile layout created for the Before Excel page.

**C — Constraints**

**Mobile layout**

- Frame dimensions: 393 × 852 px.
- Retain the fixed top bar and bottom navigation.
- Maintain vertically scrollable content and consistent spacing.
- Display Mobile as selected in the device toggle.

**Workflow progress**

Display “Step 4 of 4 · Summary.”

Show the first three progress bars as completed and the final bar as active.

**Extraction results**

Preserve the existing extraction findings:

- 2 of 3 files produced usable POs.
- Processed: 1.
- Missing details: 1.
- Could not extract: 1.

Display the source files using stacked cards instead of a desktop table.

**Issues section**

Retain both existing issues:

- School-A.pdf has a missing quantity.
- School-C.pdf could not be extracted.

**Excel results**

Display “Workbook ready · 2 POs included.”

Explain that the missing quantity remains blank and School-C.pdf has been excluded from the workbook.

Remind staff to verify flagged information before manual entry into Pronto.

**Action buttons**

Use full-width, vertically stacked buttons in the following order:

1. Download Excel — Primary blue button.
2. Download report — Secondary button.
3. Back to Workbooks — Secondary button.
4. Delete report — Red outlined destructive button.

Ensure all buttons are accessible through vertical scrolling without being obstructed by the bottom navigation.

Connect the Desktop / Mobile toggles to their corresponding frames in both directions.

Do not modify the existing desktop frames.

### Summary and Issues (After Regeneration)

**S — Screen**

Create a desktop frame named “Workbook 12 / Summary and Issues / Workbook ready (after regenerating).”

Reuse the existing Workbook Ready frame and maintain the same layout, design system and shared components.

**C — Constraints**

Display the updated extraction results after the affected source files have been replaced and Workbook 12 has been regenerated.

Update the summary to display:

“3 of 3 files produced usable POs.”

Update the extraction status cards:

- Processed: 3.
- Missing details: 0.
- Could not extract: 0.

**Source files table**

- School-A(1).pdf — PO-1201 — Processed.
- School-B.html — PO-1202 — Processed.
- School-C(1).pdf — PO-1203 — Processed.

Use replacement filenames consistent with the existing File History pages.

**Issues section**

Remove the previous warning messages and replace them with a green success message:

“No issues detected. All required fields are present.”

**Excel results section**

Display:

“Workbook ready · 3 POs included.”

Explain that the workbook is ready for manual entry into Pronto.

**Action buttons**

Retain the following actions:

- Download Excel — Primary blue button.
- Download report — Secondary button.
- Back to Workbooks — Secondary button.
- Delete report — Red outlined destructive button.

Show Upload, Extraction and Excel Generation as completed, with Summary active.

Preserve the existing layout and visual consistency. Do not introduce an unconfirmed item-line count or modify other frames.

### Summary and Issues (After Regeneration) - Mobile Version

**S — Screen**

Create a separate mobile frame named “Mobile / Workbook 12 / Summary and Issues / Workbook ready (after regenerating).”

Use the existing Mobile Workbook Ready page as the design reference.

**C — Constraints**

**Mobile layout**

- Frame dimensions: 393 × 852 px.
- Maintain the existing fixed top bar and bottom navigation.
- Preserve vertically scrollable content, stacked cards, typography and full-width action buttons.
- Display Mobile as selected in the device toggle.

**Workflow progress**

Display “Step 4 of 4 · Summary,” with the first three steps completed and Summary active.

**Extraction results**

Update the summary to display:

“3 of 3 files produced usable POs.”

Update the extraction status cards:

- Processed: 3.
- Missing details: 0.
- Could not extract: 0.

**Source file cards**

- School-A(1).pdf — PO-1201 — Processed.
- School-B.html — PO-1202 — Processed.
- School-C(1).pdf — PO-1203 — Processed.

Maintain the replacement filenames used in the corresponding desktop version.

**Issues section**

Remove the previous warning messages.

Display a green success panel containing:

“No issues detected. All required fields are present.”

**Excel results**

Display “Workbook ready · 3 POs included.”

Explain that the workbook is ready for manual entry into Pronto.

Do not introduce an unconfirmed item-line count.

**Action buttons**

Retain the four full-width action buttons:

1. Download Excel — Primary blue button.
2. Download report — Secondary button.
3. Back to Workbooks — Secondary button.
4. Delete report — Red outlined destructive button.

Maintain the same functionality and visual identity as the desktop version.

Connect the Desktop / Mobile toggles in both directions.

Create only this new mobile frame without modifying the existing desktop or mobile frames.


