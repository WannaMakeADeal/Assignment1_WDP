# Lance — Maintain a mapping template

Ovol ReportBridge | PS 9g | Week 9

## User story

As the finance staff member who sets up report layouts, I want a reusable mapping so item codes stay text and numeric quantities and values land in the correct Excel columns.

## Actors, preconditions and outcomes

Actor: staff member familiar with a report layout. Preconditions: its field boundaries or delimiter are known. Success: future imports use the saved mapping.

1. Open Mapping templates and choose New template.
2. Choose the built-in stock parser, delimited TXT or fixed-width TXT.
3. For custom layouts, define each heading, data type, required flag and field range where applicable.
4. Validate names, ordering, ranges and supported types before saving parent and column rows atomically.
5. Read the schema details, edit the layout, or confirm deletion.

Alternatives: repeated names, invalid delimiter, malformed CSV definitions or overlapping ranges return errors without replacing the current configuration. The stock parser retains its built-in schema. Updating or deleting a template never reparses existing reports: imported reports retain snapshots.

Journey: identify layout → define columns → check schema → reuse on next import. Screen trace: templates.html, template_form.html, template_detail.html. Data trace: templates and template_columns, with immutable snapshots in reports/report_columns.

## Screen sequence

Mapping templates → New template → Template detail → Import a TXT report

| Stage | What to show and verify |
| --- | --- |
| Successful path | Show the synthetic line `PAPER-A4|A4 copier paper|120|456.00`. Explain that `120` maps to Quantity and `456.00` to Total Value. Save or inspect the layout, then show how staff select it on the import form. |
| Alternate or exception path | Try repeating a column heading while editing a practice template. The save should fail and the stored mapping should stay intact. A later valid edit applies to future imports; the earlier report keeps its snapshot. |

## Wireframe brief

Use the user story, screen sequence and expected outcomes above as the prompt input. Design editable screens for the template list, editor and saved layout. Show the pipe delimiter and the four column types. Add a repeated-heading error and a return to the editable fields. Link the layout selection back to UC01. Use only synthetic practice data. Keep the main screens in Lance’s section of the shared team prototype.

## Review and refinement evidence

Give a teammate the source line without help. Check whether they can point out which fields receive `120` and `456.00` and identify the heading that caused the save error. Record the observed behaviour, the resulting change and what happened when a teammate tried it again. Link the first frame and revised frame from the shared prototype.

**Figma Make review and refinement (UC02):** The original mapping screen identified quantity and total value, but the four values in the source line had no position markers. The revised screen numbers the source values 1–4 to match the editable columns and places each sample directly below its heading. The paper row shows position 3 (`120`) mapping to Quantity and position 4 (`456.00`) mapping to Total Value. Slide 11 shows both states.

**Figma retest:** Position 3 matched Quantity (120), and position 4 matched Total Value (456.00). Clicking **Use this mapping** returned to the import form with **Simple delimited TXT** selected.

**Demo verification:** We opened the Simple delimited TXT template in ReportBridge and checked the four headings in order: Item Code, Description, Quantity and Total Value. In the PAPER-A4 example, `120` belongs under Quantity and `456.00` belongs under Total Value. Adil selects this same layout when importing the practice report.

**Prototype:** Open the fullscreen Figma link in the team README and go to Check the mapping.
