UC-03 (Jayden): Extract and review HTML purchase order details

Actor: OVOL staff member, through the Extract action
Goal: Capture HTML purchase orders in the same format as PDF orders, and let staff check what was captured.
Preconditions: At least one HTML file has been uploaded (UC-01).

Main flow:

1. The system reads each HTML file and updates the same Extraction Progress page used for PDFs.
2. It captures the same order, delivery, contact and item fields as UC-02, including the two GeBIZ fields where they apply.
3. It keeps each item line linked to its order and source file, and keeps the full PO identifier, including any partial-delivery suffix, and any stated order status.
4. The system saves the result against the source HTML file and its workbook, and passes it to UC-04 (Skyler).

Alternative flow:
- 2a. A field or item value is missing → the system saves the available values and leaves the missing value blank.
- 2b. The HTML is only an email notification or has no readable order details → the system names the file and explains that staff need the actual PO. Other files continue processing.
- 4a. Staff review a saved result → in File History they choose Open result on an HTML row. The HTML Extraction Result page shows the source filename, workbook, order header and item lines.
- 4b. Staff delete a saved result → on the HTML Extraction Result page they choose Delete extraction result and confirm. The system removes the result, keeps the original file in File History and marks the workbook as Outdated. If staff cancel, the result stays.
- 4c. Staff have a corrected HTML file → they use Replace in File History (UC-01). When staff regenerate the workbook (UC-05), the system re-extracts the file and updates the same result.
- 4d. In File History choose Re-extract beside No result to process only the retained HTML file. Show Open result or Retry. Regenerate separately to update Excel. Use Order No. as the PO number, keeping Customer Ref and Invoice No. separate.

Postcondition: Each attempted HTML file has a saved result or an identifiable failure, and its usable details can be combined with the PDF results.
CRUD: Create: extract and save the result · Retrieve: open the HTML result · Update: re-extract after a replacement · Delete: delete the result

Figma Ai prompt:
U — User
The primary user is an OVOL staff member who processes purchase orders (POs) from government agencies and schools. They spend time reading POs in different formats and manually typing details such as item descriptions, quantities and prices. This repetitive work slows them down and makes it easy to mistype or miss information. They need a tool that automatically extracts PO details into one Excel workbook, reducing the time and errors involved in manual data entry.

B — Business
OVOL Singapore is a wholesale distributor of paper and print media and part of the Japan Pulp & Paper Group. In its order-processing workflow, OVOL prioritises efficiency, accuracy and keeping staff in control of what goes into Pronto, its business system. Its goal for this project is to reduce the time staff spend retyping purchase order details and lower the risk of human error when processing orders from government agencies and schools. Staff enter the results into Pronto by hand; the tool never writes to Pronto. No file is ever silently dropped: an unreadable file is always shown by name.

A — Aesthetic
High-fidelity desktop prototype for OVOL's internal purchase order tool. Desktop frames are 1440 × 900 px with a light grey page background (#F8FAFC), white panels with a 1 px #E2E8F0 border and 12 px corner radius, dark text #0F172A and secondary text #475569 or #64748B. Use Inter throughout: page headings 24 to 30 px Semi Bold, section headings 16 to 20 px Semi Bold, body and table text 14 px Regular, labels 12 to 13 px.
Reuse the shared components on the SHARED page instead of drawing new ones
Sidebar v2: 240 px wide, full height, white, 1 px #E2E8F0 right border, 24 px padding. Title "OVOL PO Extraction Tool" 16 px Semi Bold. Three navigation items, Upload, File History and Workbooks, each 44 px tall with 6 px radius and 14 px Regular labels. States: Default (no fill, #0F172A), Active (#EFF6FF fill, #2563EB label), Hover (#F1F5F9 fill), Focus (1 px #2563EB outline).
Button: 8 px radius, 8 px top and bottom and 16 px side padding, 14 px Semi Bold label. Primary = #2563EB fill, white label. Secondary = white fill, 1 px #CBD5E1 border, #334155 label. Danger = white fill, 1 px #FCA5A5 border, #B91C1C label. Primary disabled = Primary at 45% opacity.
Status badge: pill, 4 px top and bottom and 10 px side padding, a 6 px dot before a 12 px Semi Bold label. Processed = #DCFCE7 fill, #15803D text. Missing details = #FEF3C7 fill, #B45309 text. Could not extract = #FEE2E2 fill, #B91C1C text. Not processed = #F3F4F6 fill, #4B5563 text.
Workflow step indicator: four steps, Upload, Extraction, Excel Generation and Summary, joined by 1 px #E2E8F0 connectors. Each step is a 28 px circle and a 14 px Medium label. Completed = #15803D circle with a white check and green label. Active = #2563EB circle with a white step number and blue label. Pending = white circle with a grey number and #64748B label.
Demo / Device toggle: a pill segmented control reading "Desktop | Mobile" (12 px Medium), white with a 1 px #CBD5E1 border; the active segment is #0F172A with white text. It is a presentation control, not part of the real app. On desktop frames place it inside the sidebar area at x 16, y 760 with Desktop active.
Pair every status colour with its text label, meet WCAG AA contrast and show visible hover and keyboard focus states. No gradients, heavy shadows or illustrations; use only simple outlined icons. Use the fictional demo data exactly as written: Workbook 12 contains School-A.pdf (PO-1201, line 2 A3 copier paper has no quantity), School-B.html (PO-1202) and School-C.pdf (scan too blurry to read). Workbook 13 contains School-D.pdf (PO-1301), School-E.html (PO-1302) and School-F.pdf (PO-1303). Link the main actions so the team can click through the workflow during the demo


Prompt 1 · HTML Extraction Results Page
S — Screen
Create one 1440 × 900 desktop frame named "Workbook 12 - HTML Extraction Results Page", with its delete confirmation and "result deleted" state as hidden layers in the same frame. Staff reach it from Open result on School-B.html in File History to check what was extracted from that HTML purchase order.
C — Constraints
1. Match the layout of "Workbook 12 - PDF Extraction Results Page (School-A.pdf)" exactly, so both result pages look like one system. Frame background #F3F4F6.
2. Sidebar v2 with File History active, and "OVOL Singapore" / "Internal staff workspace" (12 px, #586474) at the bottom.
3. Page header: back link "← Back to File History" 14 px Medium #64748B; heading "PO-1202" 32 px Semi Bold #111827; "HTML Extraction Result" 18 px Medium; "School-B.html" 14 px #586474; breadcrumb "Workbook 12  /  Saved extraction" 13 px #586474. On the right, a red "Delete extraction result" button (220 × 44 px, #B42318 fill, white 14 px Semi Bold label, 6 px radius).
4. Review banner (48 px tall, #EAF0F7, 6 px radius): "Review the saved order and item details before relying on them in the consolidated workbook."
5. "Order details" panel (white, 1 px #DDE2E8 border, 8 px radius) with "Saved information" on the right of its header. Row 1: PO number = PO-1202 | Contact name = Mr Lim Wei Jie | Contact number = +65 6XXX XXXX. Row 2: Delivery address = 34 Example Road, School B General Office, Level 1, Singapore | Delivery instructions = Deliver on weekdays between 9 am and 3 pm. Report to the General Office on arrival.
6. "Item lines" panel (same style) with "1 item line" on the right of its header. Columns: Description, Quantity, Unit price (right-aligned), Amount (right-aligned). One 64 px row: A4 coloured copier paper, 80 gsm (carton) | 5 | S$32.00 | S$160.00. Below the panel: "All fields in this order were extracted. No values are missing." 12 px #586474.
7. All extracted values are read-only: no inputs, edit icons, or Save, Re-extract, Download Excel or Export to Pronto buttons.
8. Hidden layer, delete confirmation: full-frame #101828 overlay at 42% with a centred white 560 × 256 px dialog (12 px radius). Title "Delete this extraction result?" 24 px Semi Bold; text "This removes the saved result for School-B.html. The original file stays in Workbook 12, and any saved workbook will be marked as outdated." 14 px #586474. Buttons: "Cancel" (white, 1 px #C7CFD9 border), which changes nothing, and "Delete extraction result" (#B42318).
9. Hidden layer, result deleted: white 1120 × 200 px panel (8 px radius) with "Extraction result deleted" 24 px Semi Bold and "School-B.html is still in Workbook 12. To extract it again, open File History and select Re-extract on its row." 14 px #586474.
10. Prototype: "← Back to File History" opens "File History"; "Delete extraction result" shows the delete confirmation layer.


Prompt 2 · HTML Extraction Results Page (Mobile)
S — Screen
Create one 393 × 852 mobile frame named "Mobile / Workbook 12 - HTML Extraction Results Page", placed 80 px to the right of its desktop frame. It shows the same saved extraction for School-B.html, laid out for a phone.
C — Constraints
1. Shared mobile rules: 393 px wide (iPhone 16), 852 px tall, growing taller only if the content needs it. 56 px Mobile / Top bar at the top (white, 1 px #E2E8F0 bottom border, "OVOL PO Extraction Tool" 15 px Semi Bold on the left, Demo / Device toggle with Mobile active on the right). 64 px Mobile / Tab bar at the bottom (white, 1 px #E2E8F0 top border) with Upload, File History and Workbooks, each a 20 px outlined icon above an 11 px label; active tab #2563EB Semi Bold, others #64748B.
2. Content column with 16 px side padding, 20 px top padding and 16 px gaps. Tables become stacked white cards (1 px #E2E8F0 border, 12 px radius, 14 to 16 px padding), and buttons stretch to full width. Keep the same wording, data, colours and components as the desktop frame.
3. From top to bottom: "←  Back to File History"; "PO-1202" 22 px Semi Bold; "HTML Extraction Result · School-B.html"; "Workbook 12  /  Saved extraction".
4. Review banner as a #EAF0F7 card, then Order details as single-column label and value pairs.
5. The item line as a #F8FAFC card: the description on top, with a Quantity | Unit price | Amount row below it. Then the 12 px note "All fields in this order were extracted. No values are missing."
6. Full-width Danger button "Delete extraction result" at the end of the content. File History is the active tab.
7. Prototype: "←  Back to File History" opens "Mobile / File History", and the Demo / Device toggle links to the desktop frame in both directions.