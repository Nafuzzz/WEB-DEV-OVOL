UC-01 (Si Kiat): Upload purchase orders and manage uploaded files

Actor: OVOL staff member
Goal: Get the right PO files into the system for extraction and keep them correct afterwards.
Preconditions: Staff have at least one PDF or HTML purchase order file.

Main flow:

1. Staff open Upload from the sidebar.
2. Staff select one or more PDF or HTML files. The system lists each selected filename with an × beside it, and staff use × to remove any file selected by mistake.
3. Staff optionally enter a workbook name. If they leave it blank, the system assigns the next number, such as Workbook 12.
4. Staff click Extract. The system saves the files, adds them to File History linked to the new workbook and opens Extraction Progress.
5. The system sends PDFs to UC-02 (Nafiz) and HTML files to UC-03 (Jayden). Staff can submit a mix of both formats or only one.

Alternative flow:

- 1a. Staff open File History to find an earlier file → they search by filename, or filter by file type, status or workbook. Each row shows the file's type, upload date, status and workbook. Staff can open the original file or its extraction result (UC-02, UC-03).
- 1b. Staff replace a file → in File History they choose Replace on that file's row, select the new copy and click Upload. The system marks the file as Not processed, keeps it linked to the same workbook and marks the workbook as Outdated only if it is active. Staff repeat this for each file they need to replace. The new files are extracted when staff regenerate or recreate the workbook (UC-05). If the new file is not PDF or HTML, the system asks for a supported file and the old file stays.
- 1c. Staff delete a file → in File History they choose Delete. The system names the file and explains that its extraction result will also be removed and its workbook marked as Outdated only if active. Staff confirm, or cancel to keep the file.
- 1d. No files have been uploaded yet → File History shows an empty state with a link to Upload.
- 1e. Staff open File History after deleting a workbook → each remaining file shows the workbook name followed by (Deleted), for example Workbook 12 (Deleted). Staff can open originals and saved results, replace files or delete individual files. Replacements show Not processed. Staff choose Recreate Workbook for the group to rebuild it from all remaining files (UC-05). This action is unavailable if no files remain.
- 2a. Staff select an unsupported file type → the system names the file, explains that only PDF and HTML are supported and keeps the valid selections.
- 2b. No files remain in the list → Extract stays unavailable until staff select a supported file.
- 4a. A file fails to upload → the system names it and lets staff retry or remove it.

Postcondition: Uploaded files are saved, listed in File History and linked to their workbook. Replaced or deleted files are shown there, and affected active workbooks become Outdated. Deleted workbooks stay Deleted until recreation succeeds.
CRUD: Create: upload files · Retrieve: search File History · Update: replace a file · Delete: delete a file



How to use: start a new Figma AI chat, paste the shared context once, then paste the prompts one at a time in the order below. Name every frame exactly as written in S so the prototype links between members' screens line up.


Finalised AI Prompt: 
Design OVOL's internal purchase order tool as a high-fidelity desktop prototype (1440 × 900, Inter, light grey #F8FAFC background, white panels, blue #2563EB primary buttons). Reuse the components on the SHARED page: Sidebar v2 (Upload, File History, Workbooks), Button, Status badge (green Processed, amber Missing details, red Could not extract, grey Not processed), Workflow step indicator and Demo / Device toggle. Every status colour has a text label. Show hover and keyboard focus states.

User: OVOL staff who retype purchase order details from PDF and HTML files into Pronto, which is slow and error-prone.
Business: OVOL Singapore, a paper and print media wholesaler. It values efficiency, accuracy and staff control. The tool never writes to Pronto, and an unreadable file is always shown by name.

Demo data: Workbook 12 has School-A.pdf (PO-1201, one missing quantity), School-B.html (PO-1202) and School-C.pdf (unreadable scan). Workbook 13 has School-D.pdf, School-E.html and School-F.pdf, all processed.

Create these frames and link the main actions:
1. "Upload Page" (empty) and "Workbook 12 - Upload Page" (three files chosen, optional workbook name, Extract button). Extract opens "Workbook 12 - Extraction progress".
2. "File History" (all uploaded files with search, filters, status, workbook, Open result / Replace / Delete) and "File History / Filtered by Workbook 12".
3. "File History / Replace file pop-up (School-C.pdf)" and "(School-A.pdf)": a dialog to choose a replacement file, with Cancel and Upload.
4. "File History / School-C.pdf replaced (1 of 2)" and "(2 of 2)": an amber banner "Workbook 12 is outdated" and replaced files shown as Not processed, with a Go to Workbooks button.
5. A mobile version of each frame (393 px wide, top bar, bottom tab bar, cards instead of tables), named "Mobile / " plus the desktop frame name.
