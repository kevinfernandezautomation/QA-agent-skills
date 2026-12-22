# Anomaly log, decisions and review report

Read section 1 at step 7, sections 2–3 at step 8 and section 4 at step 9. Citations in brackets name the syllabus section a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

## 1. Recording anomalies

During the individual review, each reviewer records anomalies, recommendations and questions [FL-3.2.2]. Use one row per item with these fields (practice note for the field list):

| Field | Content |
|---|---|
| ID | R-n, unique over the review (prefix with a reviewer code if several reviewers log separately) |
| Location | Section, line, page, diagram element or file and line |
| Description | What is wrong or unclear, stated about the work product, not about the author |
| Source | Reviewer or role, checklist item, scenario, or "ad hoc" |
| Class | Defect, recommendation, question, or not a defect (assigned in step 8; the reviewer proposes) |
| Severity | The organisation's scale; default: critical (blocks use or has serious consequences), major (important part wrong or missing), minor (small problem, cosmetic) |
| Status | Open, accepted, rejected, deferred, fixed, verified |
| Owner | Role responsible for the action |
| Action | What will be done, by when |

Writing rules (practice note):
- One anomaly per row, with enough text to be understood without the reviewer present.
- Describe the defect itself, not only the symptom or the reviewer's reaction.
- Quote or point to the text that is wrong, and say what the expected content is, with its source.
- Keep suggestions separate from findings: a recommendation is not a defect.
- Never rate or comment on the author.

## 2. Communication and analysis

The anomalies identified by reviewers are not necessarily defects, so each must be analysed and discussed, and a decision made on its status, owner and required actions [FL-3.2.2]. In a meeting the participants also decide the review status of the work product, the actions required and whether a follow-up review is needed [FL-3.2.2].

Procedure (practice note):
1. Merge the lists. Combine duplicates (same location and same issue) into one row, keeping the sources.
2. Group by theme (for example "unit handling", "error messages") and by location so that one fix can resolve several rows.
3. For each row decide the class: a defect (the work product is wrong or incomplete), a recommendation (improvement the author may adopt), a question (needs an answer before it can be classed), or not a defect (reviewer misunderstanding; record the reason).
4. Assign severity to defects and an owner and action to every accepted row.
5. List what could not be decided and why (missing information, a decision outside the review).
6. Where an AI agent prepared the analysis, mark each decision "proposed" until the humans with decision authority confirm it.

Decision rules to propose (practice note):
- A question that blocks classification is escalated with the person who can answer it.
- A disagreement between reviewers is recorded with both views; the moderator or the author's manager decides.
- Anything outside the stated scope goes into a separate list for the owner of that scope.

## 3. Exit criteria and review result

Evaluate the findings against the exit criteria that the plan defined [FL-3.2.2]. Once the exit criteria are reached, the work product can be accepted [FL-3.2.2].

| Exit criterion (example) | Measure | Result | Met |
|---|---|---|---|
| Scope fully reviewed | Pages or elements reviewed ÷ in scope | 18 of 20 | No |
| No critical defect open | Count of open critical defects | 0 | Yes |
| Major defects owned | Major defects with owner and date ÷ majors | 5 of 5 | Yes |

Review result (practice note for the wording):
- Accepted: criteria met, no further review.
- Accepted after changes: criteria met when named changes are done and verified by the moderator or author's lead.
- Follow-up review needed: changes are large or touch parts that were not re-checked.
- Rejected: scope or quality too poor for the review to continue; return to the author.

## 4. Metrics and report

Collect data for the stakeholders and for process improvement (practice note, except that inspections collect metrics to improve the lifecycle and the inspection process [FL-3.2.4]):
- Size reviewed, preparation effort and meeting effort per reviewer.
- Anomalies by class and severity; defects per unit of size.
- Defect types and the phase in which they were introduced, for later classification.
- Defects found per reviewer technique, to see which technique paid off.
- Open actions and their age.

Do not report metrics per person; evaluating participants is never an objective of a review [FL-3.2.5].

Follow-up (practice note):
- Defect reports: one per accepted defect, referencing R-IDs and the work product version; a review defect needs no reproduction steps because static testing finds defects directly [FL-3.1.3].
- Verification: the author or moderator checks each fix against the row before closing it.
- Feedback loop: add the defect types the checklist did not catch to the checklist; pass recurring defect types and their phase of introduction to **root-cause-analysis**; share the lessons with the authors in the next planning [FL-3.2.5, TA-5.3.2].
- Preservation: store the plan, the anomaly log and the result so that the next review of the same product can start from them.
