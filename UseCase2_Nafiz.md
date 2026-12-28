# Nafiz PDF extraction

## UC-02 (Nafiz): Extract and review PDF purchase order details

**Actor:** OVOL staff member, through the Extract action

**Goal:** Capture the order and item details from each PDF for the consolidated excel workbook, and let staff check what was captured.

**Preconditions:** At least one PDF has been uploaded (UC-01).

**Main flow:**

1. The system reads each PDF, including the GeBIZ, Ariba/SAP and Coupa layouts.
2. It captures the PO number, delivery address, contact name and number, delivery instructions, and each item's description, quantity, unit price and amount. For GeBIZ orders, it also captures the invoicing PO number and Sub-Business Unit.
3. On the extraction Progress page the progress bar & counter updates as each file finishes.
4. The system saves the extraction results against the source PDF and its associated workbook in File History (UC-01).
5. The system passes the extracted information and any extraction failures to UC-04 (Skyler) for validation alongside the HTML extraction results. If no issues are detected, UC-04 automatically starts Excel generation (UC-05, Jun Kang).

**Alternative flow:**

- 2b. A field/value cannot be extracted → the system flags it for the extraction results page and summary and issues page and leaves the missing value blank then continues to extract all other details.
- 2c. A file is unreadable or the layout cannot be processed → the system records the filename and the reason where known, and continues with the remaining files.
- 4b. If there are issues in extraction as mentioned in 2b, 2c do not open excel generation (UC-05) automatically and instead open summary and issues page (UC-04) to allow user to consider whether to proceed.
- 6a. Staff review a saved result → in File History (UC-01) they choose Open result on a PDF row. The PDF Extraction Result page shows the source filename, workbook, order details and item lines, with Missing values highlighted.
- 6b. Staff delete a saved result → on the PDF Extraction Result page they choose Delete extraction result and confirm. The system removes the result, keeps the original file in File History (UC-01) and marks the workbook as Outdated. If staff cancel, the result stays.
- 6c. Staff replace a poor scan → they use Replace in File History (UC-01). When staff regenerate the workbook (UC-05), the system re-extracts the file and updates the same results page.
- 6d. For a deleted PDF result, choose Re-extract beside No result in File History. Process only that PDF. Show Open result or Retry on the same row. Regenerate separately to update Excel.

**Postcondition:** Each PDF has a saved result or an identifiable failure, and staff can trace each item back to its PO, source file and excel workbook.

**CRUD:** Create: extract and save the result · Retrieve: open the PDF result · Update: re-extract after a replacement · Delete: delete the result

### Figma AI prompt

**Template from helper prompt B in FreshSave_usecase.md:**

> Create a [fidelity] [device] wireframe of the [screen name] for [product name], a [product type] by [company].
>
> The target user is [persona: age, context, goals, pain points].
>
> The business [background, brand values, goal].
>
> The screen must include [components, top to bottom], and a [error/empty state from the alternative flow].
>
> Constraints: [accessibility, platform, layout rules].
>
> Style: [grayscale, placeholder images, label tone].

#### Extraction Progress Page

Create a high-fidelity desktop wireframe of the Extraction Progress screen for OVOL PO Extraction Tool, an internal web app by OVOL Singapore. Use a 1440 px desktop frame and match the team’s shared layout.

**USER AND BUSINESS CONTEXT**

OVOL staff process purchase orders from government agencies and schools. They currently retype item descriptions, quantities and prices. The app extracts PO details into a consolidated Excel workbook to reduce manual entry and errors. OVOL Singapore distributes paper and print media and wants staff to retain control over what goes into Pronto. Extracted orders must remain traceable to their source files.

**SCREEN LAYOUT**

Reuse the shared left sidebar and light-grey background. Arrange the main content from top to bottom:

1. Heading: “Extracting purchase order details”
2. Workbook name: “Workbook 12”
3. Progress card: A progress bar filled to two-thirds and the label “2 of 3 files processed”.

**PROTOTYPE BEHAVIOUR**

Count PDF and HTML files together. Update the progress bar and counter each time a file finishes, including files with missing details or extraction failures.

**STYLE AND ACCESSIBILITY**

Use white content panels, clear typography and short labels. Show progress as both a bar and a text counter. Omit placeholder imagery.

#### PDF Extraction Results Page

Create exactly one high-fidelity desktop wireframe of the “PDF Extraction Result” screen for OVOL PO Extraction Tool, an internal web app by OVOL Singapore. Use UC-10 as the basis for this screen.

**USER**

The target user is an OVOL staff member who processes purchase orders from government agencies and schools. Staff currently retype item details and use this screen to inspect the saved information extracted from a PDF. Age is unspecified.

**BUSINESS**

OVOL Singapore distributes paper and print media and values efficiency, accuracy and staff control over what goes into Pronto. Emphasise that staff can inspect extracted order and item details before relying on them in the consolidated workbook.

**SCREEN CONTENT**

Use School-A.pdf from Workbook 12 as the example result.

1. Header. Make “PO-1201” the first and most prominent heading. Show “PDF Extraction Result” and the source filename “School-A.pdf” below it. Put a red button labelled “Delete extraction result” at the top right.
2. Order details. Use a separate card with labelled fields for PO number, delivery address, contact name, contact number and delivery instructions.
3. Item lines. Use a table with Description, Quantity, Unit price and Amount columns. On item line 2, show “Missing” in the Quantity cell with an amber highlight. Keep the other extracted details visible.
4. Invent data for Order Details and Item Lines.
5. Delete confirmation. Configure the red button to open a confirmation dialog over this same screen. Use the title “Delete extraction result?” and the message “This removes the saved extraction result for School-A.pdf. The original PDF will remain available. The system will mark the workbook as Outdated.” Include “Cancel” and a red “Delete extraction result” button. Cancel closes the dialog and keeps the result visible.

**CONSTRAINTS**

Use the shared 1440 px desktop layout and left sidebar. Keep order details above the item table. Use visible text labels and sufficient contrast for the missing value and delete action. Display extracted information and the source filename as plain text. Keep the confirmation within the single result frame as an overlay.

**STYLE**

Match the team’s light-grey background. Use white panels to distinguish order details from item lines, with clear headings, short labels and no placeholder imagery.