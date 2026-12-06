# Ming Kong — Review and correct records

Ovol ReportBridge | PS 9g | Week 9

## User story

As a finance reviewer, I want to see each flagged value beside its original line and record my decision so I can explain why the workbook differs from the source.

## Actors, preconditions and outcomes

Actor: finance reviewer. Preconditions: a source has been imported. Success: included records contain valid fields and unknown source lines have explicit decisions.

1. Open a record beside the original source text.
2. Correct a field and provide a reason. The server validates all values and checks the submitted revision before updating cells.
3. Alternatively, exclude a record with a reason, restore it, or delete it with an audit entry retaining its prior values.
4. Review each unrecognised line. Recover it as a validated, source-linked record or explicitly exclude it as non-data.
5. Return to the report and confirm there are no invalid included records or open source exceptions.

Alternatives: a missing required field or bad decimal leaves saved values unchanged. A stale edit returns HTTP 409. A reviewed source issue cannot be recovered or excluded again. Manual record creation requires a source line that exists in the uploaded file.

Journey: “This value looks wrong” → compare source → correct with reason → verify saved values/audit. Screen trace: record_detail.html, record_form.html, issue.html and confirm.html. Data trace: records, cells, issues and audit_events.

## Screen sequence

Report detail → Review first invalid record → Save reviewed record → Review first unknown line → Report detail

| Stage | What to show and verify |
| --- | --- |
| Successful path | Find `BOARD-01`, replace `twenty five` with `25`, and enter the reason. Then exclude the separate non-data comment with its own reason. Return to show both issues have been resolved. |
| Alternate or exception path | Try saving a non-numeric quantity or leaving a required field empty. The prior saved value should remain. If the comment is still unresolved, the report is still unready for export. An out-of-date edit must be reloaded before retrying. |

## Wireframe brief

Use the user story, screen sequence and expected outcomes above as the prompt input. Design the flagged report, a correction screen showing original and reviewed values, and a separate decision screen for the unknown line. Show a still-blocked state between the two decisions. Connect the resolved report to UC04. Use only synthetic practice data. Keep the main screens in Ming Kong’s section of the shared team prototype.

## Review and refinement evidence

Ask a teammate to correct `BOARD-01`, then ask whether it is ready to export. Check if they spot and can explain the remaining comment decision without help. Record the observed behaviour, the resulting change and what happened when a teammate tried it again. Link the first frame and revised frame from the shared prototype.

**Figma review and refinement:** When we entered `25` and left the reason blank, Save correction stayed grey without explaining why. We revised the screen in Figma Make to label the reason as required and display “Enter a reason to enable Save correction.” Slide 7 shows the actual Figma screen before and after the change.

**Demo verification:** In ReportBridge, we corrected BOARD-01 to `25`, saved a reason, then reviewed and excluded the separate non-data comment with its own reason. The report was then ready to export.
