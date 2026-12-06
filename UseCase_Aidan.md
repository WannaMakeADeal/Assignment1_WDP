# Aidan — Save and download a reviewed Excel export

Ovol ReportBridge | PS 9g | Week 9

## User story

As a finance analyst, I want to save and download the exact reviewed workbook so I can calculate totals and later retrieve the version I sent.

## Actors, preconditions and outcomes

Actor: finance staff member. Preconditions: the report has at least one included row, no invalid included values and no open source exceptions. Success: a saved XLSX snapshot is available for analysis.

1. Choose Create Excel export and enter a useful label.
2. The service locks a consistent database transaction, revalidates included rows and computes a reviewed-data fingerprint.
3. The workbook writer creates typed Data cells, source-line provenance, metadata, exclusions and an audit sheet.
4. Store workbook bytes and SHA-256, then show a download link.
5. Staff may rename or delete the saved export. Download always returns its stored bytes.

Alternatives: validation failures block export without creating a conversion. Changes made after export require a new snapshot. Deleting a saved export retains the source report and its reviewed records.

Journey: “My rows are ready” → name export → download → analyse in Excel. Screen trace: export_form.html, export_detail.html and report_detail.html. Data trace: conversions with reports and audit_events.

## Screen sequence

Report detail → Create Excel export → Saved export → Excel Data sheet

| Stage | What to show and verify |
| --- | --- |
| Successful path | Save a named export of the reviewed `demo_errors.txt` report and open the downloaded workbook. In Data, verify three product rows and a numeric quantity of `25` for `BOARD-01`. The comment stays outside the Data sheet. |
| Alternate or exception path | Before review, the report sends staff to the first outstanding issue. After a further correction, downloading the old saved export still returns the earlier workbook. A new export captures revised data. |

## Wireframe brief

Use the user story, screen sequence and expected outcomes above as the prompt input. Design editable screens for blocked export, export naming, saved download and a sample Data sheet. Give the blocked screen a direct route back to UC03. Show the workbook label on the saved state so the user can identify the correct version. Use only synthetic practice data. Keep the main screens in Aidan’s section of the shared team prototype.

## Review and refinement evidence

Ask a teammate what they would do when export is blocked and which workbook they would reopen after a later correction. Verify they can distinguish the old workbook from the fresh one. Record the observed behaviour, the resulting change and what happened when a teammate tried it again. Link the first frame and revised frame from the shared prototype.

**Figma Make review and refinement (UC04):** The original Workbook saved screen offered Preview Data sheet without explaining where the worksheet would open. The revised button reads Preview saved Data sheet and has helper text that says it opens the worksheet in the browser. The comparison in slide 12 shows the same workbook summary: three stock records, zero open issues and one excluded comment.

**Figma retest:** Clicking **Preview saved Data sheet** opened the Data worksheet in the browser. It showed three product rows, including BOARD-01 with quantity 25, matching the saved workbook summary.

**Demo verification:** We exported the reviewed report and opened the workbook’s Data sheet. It contained three product rows, with a numeric quantity of `25` for BOARD-01. The excluded comment was recorded on the Exclusions sheet.

**Prototype:** Open the fullscreen Figma link in the team README and go to Export to Excel.
