# Collaboration and refinement record

Tool: OpenAI ChatGPT/Codex. Scope: requirements and source analysis, design, Python/Flask implementation, verification, documentation, handover and presentation preparation. The supplied code and documents include generated material. Individual student review and contributions remain to be recorded.

## Verified refinements
The implementation handles leading decimal points in the supplied report, preserves original bytes, isolates three known reference-description artefacts, blocks exports with unresolved issues, checks stale revisions and retains saved workbook bytes after later edits. The current regression run passes 49 cases with 91% statement coverage. The reference comparison covers 1,423 rows and 17,076 cells with no mismatches after the stated reference-only normalisation.

## Design lab records to complete
The guidebook requires use-case and design artefacts, prompt-and-refinement records, student evaluation, two annotated peer reviews and tutor approval. Keep the actual lab prompts, generated drafts, student revisions and reasons for accepting or rejecting each change in the repository. The included technical artefacts and automated checks do not establish that these personal review steps have happened.

For each record, identify the use case, exact prompt, retained output, specific student amendment, test result, reviewers and dated tutor decision. Record actual feedback and decisions. Do not mark unperformed reviews or approvals complete.

## Report review refinement in the supplied reference
The earlier report screen offered “Create Excel export” even when a rejected field needed attention. A report with no included records also showed “Ready to export”. A reviewer could have to search every page to find the problem.

The revised primary action opens the first invalid record across the entire report; otherwise it opens the first unresolved source line. A clean report offers export. An empty selection offers a reviewed record entry. The export service still validates every request.

Tests in tests/test_workflow.py place a bad record in position 51, then follow the separate unknown-line, clean and all-excluded states. All 49 regression cases pass. This is a documented tool-assisted change to the reference. Member evaluation and dated peer annotations remain open.
## Week 9 Figma Make refinement and retest

- **Tool and scope:** Figma Make was used for the shared ReportBridge prototype. This refinement applies to UC03, Ming Kong’s “Correct invalid quantity” screen.
- **Revision instruction:** Mark “Reason for correction” as required. If the quantity is valid and the reason is blank, show “Enter a reason to enable Save correction.” Keep Save disabled until both entries are valid and preserve the route to the remaining issue after saving.
- **Before:** After entering `25`, the Save correction button was grey and the form gave no explanation.
- **After:** The reason field is labelled required and the form explains what the user must enter. Slide 7 of the group PowerPoint shows both Figma screenshots side by side.
- **Retest:** We entered a reason, saved the correction and returned to Report review. BOARD-01 showed `25` and the remaining comment was still available for review. After excluding the comment, Workbook saved showed three stock records and zero open issues. The Data preview showed the three product rows, including BOARD-01 with quantity `25`.
- **Prototype:** Use the fullscreen Figma link in the team README.
### Additional Week 9 Figma Make refinements

The team supplied before-and-after Figma screenshots for three additional use cases. The AI revision instruction requested a provisional-count explanation beside import (UC01), source positions that match the editable mapping columns (UC02), and an explicit browser-preview action on the saved workbook screen (UC04). We checked the resulting screens against those requirements. Slides 10–12 document the visual changes. The correction-form refinement and its earlier retest remain documented above and on slide 7.
