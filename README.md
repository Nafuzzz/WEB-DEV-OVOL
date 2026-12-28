# OVOL • Start here after the proposal

**Your first task is to explain one action in your feature.** Open your row below, compare the latest use case with the Figma screen and write down what happens when someone clicks the button. You can do this in a browser. You don’t need Python, Git or a running website yet.

At the proposal presentation, we showed what OVOL staff would see. For the next assessment, we need to explain how the website will work behind those screens. Each person designs their own feature inside one shared application.

## 1. Find your part

Accept the GitHub invitation when it arrives and sign in with the invited account. If a link shows 404, check that you can open the [team repository](https://github.com/Nafuzzz/WEB-DEV-OVOL) first. The Figma links open the individual sections in the shared design.

| Member and feature | Open these first | Your first question |
|---|---|---|
| **Si Kiat** · Upload and File History | [UC-01](https://github.com/Nafuzzz/WEB-DEV-OVOL/blob/main/UseCase1_SiKiat.md) · [Figma](https://www.figma.com/design/JRLQtwD6mvuD7IbbzqyZhN/Web-Dev-Project-ovol?node-id=38-17) · [Your folder](https://github.com/Nafuzzz/WEB-DEV-OVOL/tree/main/docs/week-13/Si%20Kiat) | Replace School-C.pdf. What happens to the old result, the file version and the workbook? |
| **Nafiz** · PDF extraction | [UC-02](https://github.com/Nafuzzz/WEB-DEV-OVOL/blob/main/UseCase2_Nafiz.md) · [Figma](https://www.figma.com/design/JRLQtwD6mvuD7IbbzqyZhN/Web-Dev-Project-ovol?node-id=38-45) · [Your folder](https://github.com/Nafuzzz/WEB-DEV-OVOL/tree/main/docs/week-13/Nafiz) | Delete School-A.pdf’s result, then re-extract it. Which records disappear and which stay? |
| **Jayden** · HTML extraction | [UC-03](https://github.com/Nafuzzz/WEB-DEV-OVOL/blob/main/UseCase3_JaydenLohJiahao.md) · [Figma](https://www.figma.com/design/JRLQtwD6mvuD7IbbzqyZhN/Web-Dev-Project-ovol?node-id=38-75) · [Your folder](https://github.com/Nafuzzz/WEB-DEV-OVOL/tree/main/docs/week-13/Jayden) | Open School-B.html. How do you distinguish product rows from notes and map Order No. to the PO number? |
| **Skyler** · Summary and Issues | [UC-04](https://github.com/Nafuzzz/WEB-DEV-OVOL/blob/main/UseCase4_Skyler.md) · [Figma](https://www.figma.com/design/JRLQtwD6mvuD7IbbzqyZhN/Web-Dev-Project-ovol?node-id=38-87) · [Your folder](https://github.com/Nafuzzz/WEB-DEV-OVOL/tree/main/docs/week-13/Skyler) | Explain why Workbook 12 needs review and when Continue to Excel must be disabled. |
| **Jun Kang** · Workbooks and Excel generation | [UC-05](https://github.com/Nafuzzz/WEB-DEV-OVOL/blob/main/UseCase5_KohJunKang.md) · [Figma](https://www.figma.com/design/JRLQtwD6mvuD7IbbzqyZhN/Web-Dev-Project-ovol?node-id=38-81) · [Your folder](https://github.com/Nafuzzz/WEB-DEV-OVOL/tree/main/docs/week-13/Jun%20Kang) | Regenerate an outdated workbook. Which results can you reuse and which files need processing? |

**Try this before reading the technical documents.** Write four lines in your own notes. Use the exact screen and button names you see.

1. What does the staff member click?
2. What information does the app need to find?
3. What changes, and what stays the same?
4. What should staff see if it succeeds or fails?

For example, when staff delete a PDF extraction result, the app finds the file by its ID and removes the extracted order details. The original PDF stays in File History. The row offers **Re-extract** and the workbook becomes **Outdated**. If staff cancel, nothing changes.

## 2. What happens after the proposal?

| When | What we do | What you need to prepare |
|---|---|---|
| Before Week 13 | Refresh your understanding of the updated flow. | Read your current use case and compare it with the approved proposal screens. Note any differences to check. |
| Week 13 design lab | Use the approved use case and wireframes to design how the app works. | Draft your database design, screen requests and folder structure. Keep the actual prompts and original AI answers as you work. |
| Week 14 | Selected teams may present to the client. | Follow the tutor’s instructions if our team is nominated. |
| Week 15 design review | Present and explain the design. This assessment is worth **10% of the module**. | Complete your self-check and obtain annotations from two teammates. Show what you revised and why. |
| After the tutor’s Green Card | Begin application development. A Red Card means revise and resubmit the design first. | Use the shared starter when it is ready. Work in your feature folder and test your part. |
| Week 18 | Demonstrate the integrated application. | Be ready to explain your feature and show how it connects to the others. |

### Where the Week 15 marks come from

| Weight | What you should be able to explain |
|---|---|
| **5% group** | How the whole application fits together and why the team chose these technologies. |
| **2% individual** | What your feature saves, how its tables connect and what prevents invalid data. |
| **2% individual** | What each button asks the server to do, what it sends back and what happens on failure. |
| **1% individual** | Where your files belong and how you checked and improved the AI-assisted design. |

The shared documents are working drafts. You still need to explain your own design decisions. Follow any lab template or updated instructions your tutor provides.

## 3. Replay Workbook 12 together on screen

Open the [Workbook 12 Flow](https://www.figma.com/design/JRLQtwD6mvuD7IbbzqyZhN/Web-Dev-Project-ovol?node-id=387-3392). Use this section for the connected walkthrough. Use your individual section to study your own screens.

A **workbook** is the group of uploaded files that staff manage together. The **Excel export** is the spreadsheet generated from that group. A **run** is one attempt to process selected files. One workbook can have several runs.

| Step | What staff see | Who handles it |
|---|---|---|
| 1 | Upload School-A.pdf, School-B.html and School-C.pdf. Select Extract. | Si Kiat saves the originals. |
| 2 | One progress screen counts all three files. | Nafiz handles PDFs and Jayden handles HTML. Both return the same order and item fields. |
| 3 | School-A lacks a quantity, School-B is complete and School-C is unreadable. Staff see **3/3 attempted** and **2 usable orders**. | Skyler checks all results together. A usable order needs a PO number and at least one readable item description. |
| 4 | Staff review the issues. They can retry affected files, replace originals or continue with usable data. | A group retry processes A and C, then Skyler checks A, B and C together. No usable orders means no Excel generation. |
| 5 | Staff choose Continue to Excel. Reviewed missing values remain blank. | Jun Kang generates one spreadsheet. Skyler’s summary and Jun Kang’s Workbooks page download the same saved file. |
| 6 | Staff check the spreadsheet and manually enter orders into Pronto. | Our application stops at the download. |

For a clean workbook, validation still happens. If every check passes, Excel generation starts automatically.

## 4. What changed since the older screens?

The navigation now uses **Upload**, **File History** and **Workbooks**. If your old notes mention Batch History, open the current Workbooks design. Si Kiat owns File History. Jun Kang owns Workbooks.

| Staff action | Current behaviour |
|---|---|
| Fix one file | File History offers **Extract** for an unprocessed file, **Retry** for a failed attempt or **Re-extract** for a deleted result. Only that row changes. Excel generation waits for Regenerate. |
| Replace an original | Keep the same file ID and update its version. Mark old outputs Outdated. An older report cannot continue to Excel. |
| Delete a result | Keep the original. Regeneration skips that result until staff explicitly re-extract it or replace the file. |
| Delete a source file | Remove the original and its extracted data. Keep the workbook. A completed 3/3 run still shows its historical count. |
| Delete a report | Remove the report and its issues. Keep the files, extracted results and Excel export. |
| Delete a workbook | After confirmation, permanently remove the workbook and everything stored for it in the app. Copies already downloaded stay on the staff member’s device. |

Two files can share a filename. Always identify the intended file by its ID. See the [member-by-member changes](https://github.com/Nafuzzz/WEB-DEV-OVOL/blob/main/docs/week-13/README.md#what-changed-in-the-use-cases) for details. If a screen and a use case disagree, record both references and ask the affected owner to check before changing anything shared.

## 5. How to do your individual design work

Start with the [Week 13 guide](https://github.com/Nafuzzz/WEB-DEV-OVOL/blob/main/docs/week-13/README.md#before-you-start). Find the heading with your name. In the lab, give your AI assistant your approved use case, relevant screen images and the shared design material it can actually read. Use fictional data. If the assistant cannot open a private link, attach the relevant text or an anonymised screenshot.

Use your role prompt first, then work through **A, B and C** in the same conversation. Check each answer against your screen before moving on. Keep the original draft and your changes separately.

| Task | Plain-English meaning | Shared reference |
|---|---|---|
| A · Database schema and ERD | A schema lists the saved fields. An entity relationship diagram (ERD) shows how records connect. Draw your part using Barker’s notation and include the shared tables you rely on. | [Shared database](https://github.com/Nafuzzz/WEB-DEV-OVOL/blob/main/docs/Shared/Shared-Database.md) |
| B · API interface | An API describes how the browser asks the server to do something. For each button, identify the request, required information, successful result and possible errors. | [Feature communication](https://github.com/Nafuzzz/WEB-DEV-OVOL/blob/main/docs/Shared/Feature-Communication.md) · [Route list](https://github.com/Nafuzzz/WEB-DEV-OVOL/blob/main/docs/week-13/README.md#api-route-reference) |
| C · Folder structure | Show where your screen, request handler, processing rules and database classes belong. Trace one action through those files and back to the user. | [Project structure](https://github.com/Nafuzzz/WEB-DEV-OVOL/blob/main/docs/Shared/Project-Structure.md) |
| Group preparation | Explain where your feature sits in the overall workflow and why the team chose its tools. | [System architecture](https://github.com/Nafuzzz/WEB-DEV-OVOL/blob/main/docs/Shared/System-Architecture.md) · [Technology stack](https://github.com/Nafuzzz/WEB-DEV-OVOL/blob/main/docs/Shared/Technology-Stack.md) |

**Example for task B.** Opening the result for PDF file 101 uses `GET /files/101/pdf-result`. Confirming deletion uses `DELETE /files/101/pdf-result`. The address identifies the same result. The first word tells the server whether to read or remove it. Deleting the original uses a different address, `DELETE /files/101`.

### How to use the shared diagram for task A

1. Open [OVOL-Barker.drawio](https://github.com/Nafuzzz/WEB-DEV-OVOL/blob/main/docs/Shared/OVOL-Barker.drawio) on GitHub and download the raw file. If GitHub shows text or no preview, open the downloaded file in draw.io.
2. Find your tables in the [database responsibilities table](https://github.com/Nafuzzz/WEB-DEV-OVOL/blob/main/docs/week-13/README.md#database-design-responsibilities). Follow their connecting lines and check section 2 of the shared database document. For example, both PDF and HTML results link back to a source file.
3. Draw your own feature’s tables and the related tables it depends on. Save your diagram as `04-Individual-ERD.drawio` in your personal Week 13 folder. Leave the shared diagram unchanged.

## 6. Where to save your work

Use **Your folder** in section 1. The actual repository uses `docs/Shared/` with a capital S and the personal folders `Si Kiat` and `Jun Kang` include spaces. Keep those existing names. A file called `deletethis.md` only holds the folder open. Leave it alone and create your own files alongside it.

| Suggested files | When to add them |
|---|---|
| `01-Prompts.md` and `02-AI-Generated-Draft.md` | As you work, keep the exact prompts, tool name and original answers. |
| `03-Database-Schema.md` and `04-Individual-ERD.drawio` | After task A. Include keys, constraints and relationships. |
| `05-API-Interface.md` | After task B. Include success and failure examples. |
| `06-Folder-Structure.md` | After task C. Include your own example walkthrough. |
| `07-Self-Check-and-Revisions.md` | Record what you checked, changed or rejected and why. |
| `08-Peer-Reviews.md` | Record actual comments from two teammates and how you responded. |
| `09-Tutor-Approval.md` | Record the tutor’s actual decision and any requested changes when received. |

### Saving a first Markdown file through GitHub

A Markdown file is a text document ending in `.md`. You can draft it in VS Code or use GitHub in a browser.

1. Open your personal folder. Choose **Add file → Create new file**. For an existing document, open it and choose the pencil icon.
2. Enter the filename and your work. Use **Preview** to check headings and tables. For a diagram, save the editable draw.io file locally and use **Add file → Upload files**.
3. Choose **Commit changes**. A commit is a saved version. Give it a short description and select the option to create a new branch, such as `docs/nafiz-design` using your own name.
4. Open a pull request to `main`. This lets the team review your changes before combining them. Check **Files changed** to make sure only your intended files are included. For later edits on that same request, select your branch first.

**Ready for review?** You should be able to explain one normal action and one failure, identify which teammate receives your output, and show exactly what you changed after checking the AI draft. Ask two teammates for specific annotations once your design is ready.

*Guide prepared with ChatGPT from the OVOL use cases, shared design drafts, Week 13 guide and Project Guidebook DIT_CIP_2_5.pdf (pages 4–7 and 10–11). This guide covers preparation and design. It does not record completed reviews or tutor approval.*
