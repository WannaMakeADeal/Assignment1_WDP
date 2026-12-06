# Adil — Import a source report

Ovol ReportBridge | PS 9g | Week 9

## User story

As a finance staff member receiving a Pronto report, I want to import it with the right layout and keep the original so I can trace a questionable value back to its source.

## Actors, preconditions and outcomes

Actor: finance staff member using the local workstation. Trigger: a Pronto TXT report needs analysis. Preconditions: the local app is running and a matching mapping template exists. Success: an immutable source and parsed records are stored together.

1. Staff choose Import a TXT report, enter a meaningful name, choose the layout and select the file.
2. The server checks extension, size, encoding and exact-file duplication.
3. The selected parser returns records, known layout exclusions and unrecognised source lines.
4. One database transaction creates the report, its column snapshot, records, cells, issues and audit event.
5. Staff view the report, rename it, download the exact original bytes, or confirm deletion.

Alternatives: bad extension, empty/binary file, invalid template or duplicate digest produces an explanation and creates no report. A structurally unknown line remains visible for review. A report with no included records cannot export. Deletion cascades to rows and exports while retaining audit history.

Journey: “I have a text report” → choose file/layout → inspect extracted records → continue to review. Screen trace: reports.html, report_form.html, report_detail.html, confirm.html. Data trace: reports, report_columns, records, cells, issues and audit_events.

## Screen sequence

Reports → Import a TXT report → Report detail

| Stage | What to show and verify |
| --- | --- |
| Successful path | Choose `demo_errors.txt` and **Simple delimited TXT**. Import and show the three extracted product records, the flagged quantity and the original filename. Pass the report to the reviewer. |
| Alternate or exception path | Try importing those same bytes again under a different filename. The app explains the duplicate and leaves the existing report available. An unsupported file should leave the report list unchanged. |

## Wireframe brief

Use the user story, screen sequence and expected outcomes above as the prompt input. Design editable screens for Reports, Import and Report detail. Label the layout selector and show the selected filename. Add a duplicate-file state with a clear way back to Reports. Connect the successful import to UC03. Use only synthetic practice data. Keep the main screens in Adil’s section of the shared team prototype.

## Review and refinement evidence

Ask a teammate to find the original file after they encounter a duplicate. Check whether they understand which report was kept and whether a second report was created. Record the observed behaviour, the resulting change and what happened when a teammate tried it again. Link the first frame and revised frame from the shared prototype.

**Figma Make review and refinement (UC01):** The original import screen showed four source lines and three likely records. The preview did not explain what happens to flagged lines and invalid values after import. The revised screen adds a note next to Import & review that labels the record count as provisional and explains what gets checked after import. Slide 10 shows the original and revised import form with the same practice file and layout.

**Figma retest:** Clicking **Import & review** for demo_errors.txt opened the review page with three product rows. It flagged one invalid quantity and one unrecognised line, confirming that the preview count was provisional.

**Demo verification:** In ReportBridge, we selected the Simple delimited TXT layout and imported `samples/demo_errors.txt`. The report showed three product rows, one invalid quantity and one unrecognised line. This confirms the import hands the report over to record review with both issues visible.

**Prototype:** Open the fullscreen Figma link in the team README and start at Reports → Import report.
