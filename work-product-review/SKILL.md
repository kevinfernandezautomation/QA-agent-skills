---
name: work-product-review
description: Plans and runs an ISTQB-style review of any work product that can be read, such as requirements, user stories, designs, test plans, test cases, models, contracts, user guides or code. Chooses the review type (informal review, walkthrough, technical review, inspection), the roles, the review technique (ad hoc, checklist-based, scenario-based, role-based, perspective-based) and a tailored checklist, then performs the individual review, records and classifies anomalies, supports the decision against exit criteria and reports follow-up actions. Use when asked to "review this document", "plan an inspection", "run a walkthrough", "which type of review should we use", "make a review checklist", "list the review findings", "is this ready to approve" or "set up a peer review".
metadata:
  title: "Work Product Review"
  activity: "Reviews & defects"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CTFL v4.0.1; ISTQB CTAL-TA v4.0; ISTQB CTAL-TTA v4.0"
  glossary: "ISTQB Glossary terminology"
  summary: "Plans a review of any work product: type, roles, technique and checklist, then records anomalies, decisions and follow-up."
---
# Work Product Review

Plan and carry out a review of one work product so that anomalies are found early, decisions about them are made, and the results improve both the product and the way it is made. Reviews are static testing: they examine a work product directly instead of running it [FL-3.1.3]. The review process has five activities (planning, review initiation, individual review, communication and analysis, fixing and reporting), and each review type applies them with a different degree of formality [FL-3.2.2, FL-3.2.4].

Citations in brackets name the learning objective or syllabus section a statement is based on, for example [FL-3.2.4] or [TA-5.2.2]. Statements marked "(practice note)" are practical guidance added beyond the syllabi.

## When to use

- A user asks for a review, peer review, walkthrough, technical review or inspection of a document, model, plan, test work product or code.
- A user asks which review type, roles, technique or checklist fits a work product, or wants a review checklist created or updated.
- Review findings (anomalies) from several reviewers must be consolidated, classified and turned into decisions and actions.
- A work product must be judged against exit criteria before it is approved or handed on.

## When not to use

- The work product is a test basis and the main aim is to derive test conditions, testable acceptance criteria and open questions → **test-analysis** (it reviews as part of its job).
- The object is source code or an architecture and the aim is tool-style analysis (control flow, data flow, complexity, leaks) → **static-analysis**.
- Testware produced by generative AI must be checked for hallucinations or reasoning errors → **ai-testware-review**.
- A failed test must be reported → **defect-reporting**. This skill produces anomalies and decisions; confirmed defects can then be reported there.
- Finding the causes of many defects → **root-cause-analysis**.

## Inputs

Required: the work product under review, in a readable form.

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Purpose of the review and the review objectives | Steps 1–3 | Infer from the request; default objective: find anomalies and decide whether the product is ready for the next step |
| Work product version, size and type | Steps 1–2, 5 | State the version you saw; estimate size; classify the type |
| Related work products (the test basis or specification the product must agree with, standards, templates) | Steps 2, 7 | Review for internal consistency only and list what could not be checked |
| Quality characteristics and focus areas, risk of the work product | Steps 2–3 | Use correctness, completeness, consistency and clarity; assume medium risk |
| Available people, roles, effort and deadline | Steps 3–4 | Assume one reviewer (you) and plan the roles for humans to fill |
| Existing checklist, review standard, organisational definitions of severity | Steps 5, 7 | Use `references/review-techniques-and-checklists.md` and a three-level severity scale |
| Exit criteria | Steps 2, 8 | Propose measurable criteria and ask for confirmation |

Never stall. Record each gap as an assumption (A-n) with its impact and continue; raise a question (Q-n) only where the answer could change a classification, a decision or an exit criterion.

What you can do: an AI agent can plan the review, act as one or more reviewers in the individual review, consolidate anomalies and draft the decisions and report. It cannot hold the review meeting or speak for other people. Mark reviewer findings by source and prepare the agenda and open points for the humans who decide (practice note).

## Workflow

### 1. Identify the work product and why it is reviewed

- Confirm the work product can be examined by static testing: anything that can be read and understood, or that tools can analyse [FL-3.1.1]. Name its type, version, author role and the work product it is based on.
- State the value expected: defects found before they reach later phases cost less to remove, and early, frequent feedback from stakeholders avoids misunderstandings and rework [FL-3.1.2, FL-3.2.1].
- Note what a review will not find: failures that appear only when the software runs. Static and dynamic testing find different kinds of defects and complement each other [FL-3.1.3].

### 2. Plan: purpose, scope and exit criteria

Read `references/review-types-roles-and-planning.md` section 3.

- Define the scope: purpose, work product, quality characteristics to evaluate, focus areas, supporting information such as standards, effort and timeframe [FL-3.2.2].
- Set clear objectives and measurable exit criteria. Evaluating the participants is never an objective [FL-3.2.5].
- If the work product is too large for one review, split it into small chunks so that concentration holds, and invoke the process once per chunk [FL-3.2.2, FL-3.2.5].

### 3. Choose the review type

Read `references/review-types-roles-and-planning.md` section 1.

- Select informal review, walkthrough, technical review or inspection by the objective, then check the fit against project needs, resources, the work product type and risk, business domain and culture [FL-3.2.4].
- Weigh the formality needed: the development lifecycle followed, maturity of the process, criticality and complexity of the work product, legal or regulatory requirements and the need for an audit trail [FL-3.2.4].
- The same work product can be reviewed twice with different types, for example informal first and a formal one later [FL-3.2.4].
- Write down the chosen type, why it fits and which alternatives you rejected.

### 4. Assign roles

Read `references/review-types-roles-and-planning.md` section 2.

- Assign manager, author, moderator or facilitator, scribe or recorder, reviewer(s) and review leader, noting that one person may hold several roles [FL-3.2.3]. Choose reviewers with the knowledge the focus areas need: project members, subject matter experts or other stakeholders.
- Make sure participants know how to fulfil their roles; plan training or a short briefing where they do not [FL-3.2.5].
- Name the roles you will take yourself; mark all others "to be assigned".

### 5. Choose the review technique and prepare the checklist

Read `references/review-techniques-and-checklists.md`.

- Select the individual review technique from the goals, project objectives, resources, work product type, risks, business domain and culture: ad hoc, checklist-based, scenario-based, role-based or perspective-based [TA-5.2.2].
- Tailor a checklist to the work product type, risk level and quality characteristics. A checklist is not exhaustive: reviewers are not limited to the listed items [TA-5.2.2, CTAL-TTA 5.2].
- For code or pseudo-code, use the code review checklist in **static-analysis** [TTA-5.2.2].

### 6. Initiate the review and prepare

- Give each participant the work product, the related documents, the checklist, the scope and exit criteria, the deadlines and the way to record anomalies [FL-3.2.2].
- Allow adequate preparation time; reviewers need it whatever the review type, including the technical test analyst [FL-3.2.5, TTA-5.1.1].
- A good preparation covers understanding what is written, deciding what is missing, verifying technical correctness and checking consistency with related work products, including items to be integrated [CTAL-TTA 5.1].

### 7. Perform the individual review

- Each reviewer assesses the work product with the chosen technique and records anomalies, recommendations and questions [FL-3.2.2]. Where you act as reviewer, do this yourself and stay within the scope.
- Record every item with location, description, the checklist item or scenario that led to it, and a first classification (see `references/anomaly-log-and-review-report.md` section 1).
- Look beyond the checklist and beyond documented scenarios [TA-5.2.2]. Review a work product against others, not in isolation [CTAL-TTA 5.1].

### 8. Communicate, analyse and decide

Read `references/anomaly-log-and-review-report.md` sections 2–3.

- Consolidate the anomaly lists, merge duplicates (ad hoc reviews produce many [TA-5.2.2]) and discuss the rest. Anomalies are not necessarily defects, so decide for each one its status, owner and action [FL-3.2.2].
- Evaluate the findings against the exit criteria and state the review result: accepted, accepted after changes, follow-up review needed, or rejected (practice note for these labels). Decide whether a follow-up review is needed [FL-3.2.2].
- Record the decisions and the new anomalies raised during discussion, as the scribe does [FL-3.2.3].

### 9. Fix, report and follow up

- Create a defect report for every defect so that corrective action can be followed; accept the work product only when the exit criteria are met [FL-3.2.2]. Use **defect-reporting** for the reports.
- Report the review results, including effort and counts, to stakeholders and authors so that they can improve the product and their own activities [FL-3.2.5, FL-3.2.1].
- Feed defect data and missed-defect patterns back: update the checklist, and pass recurring causes to **root-cause-analysis** [TA-5.1.1, TA-5.3.2].

## Output format

```markdown
# Review — <work product> (<version>)

## Summary
- Review type: <type> — Reason: <objective and context>
- Scope: <part of the work product>, <size>; technique: <technique>; checklist: <name or "none">
- Participants and roles: <role: person or "to be assigned">
- Anomalies: <n> total — <n> defects, <n> recommendations, <n> questions, <n> not a defect; by severity: <critical/major/minor counts>
- Exit criteria: <met | partly met | not met>; review result: <accepted | accepted after changes | follow-up review needed | rejected>
- Status: AI-prepared draft; decisions marked "proposed" need the review participants

## 1. Review plan
<objectives, scope, exit criteria (measurable), type and rationale, roles, technique and checklist, effort and timeframe, chunking>

## 2. Anomaly log
| ID | Location | Description | Source (reviewer, checklist item or scenario) | Class | Severity | Status | Owner | Action |
|---|---|---|---|---|---|---|---|---|

## 3. Analysis and decisions
<duplicates merged, anomalies rejected with reason, decisions per anomaly>

## 4. Exit criteria evaluation and review result
| Exit criterion | Measure | Result | Met |
|---|---|---|---|

## 5. Follow-up and feedback
- Defects to report: <IDs>; follow-up review: <yes | no, why>
- Checklist updates, prevention ideas, items for root cause analysis

## Assumptions & open questions
- **A-1**: <assumption>. Why: <gap>. Affects: <IDs>. Blocking: no
- **Q-1** (confirms A-1): <question>. Affects: <IDs>. Blocking: yes | no
```

## Quality checks before you finish

- [ ] The review type is justified by objectives and context, and the alternatives are named.
- [ ] Scope, objectives and exit criteria are stated; the exit criteria are measurable and do not evaluate people.
- [ ] Every role is assigned or marked "to be assigned"; findings are tagged with their source.
- [ ] The technique and checklist fit the work product type, and the review looked beyond the checklist.
- [ ] Every anomaly has a location, a description, a class, a status, an owner and an action, or is marked as awaiting a decision.
- [ ] Duplicates are merged and rejected anomalies carry a reason.
- [ ] The review result follows from the exit criteria; unmet criteria are listed.
- [ ] The report lists what was not reviewed and why.
- [ ] After the title, the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Work product and value of the review | CTFL 3.1, 3.2.1 | FL-3.1.1, FL-3.1.2, FL-3.1.3, FL-3.2.1 |
| 2 Planning, exit criteria | CTFL 3.2.2, 3.2.5 | FL-3.2.2, FL-3.2.5 |
| 3 Review type | CTFL 3.2.4 | FL-3.2.4 |
| 4 Roles | CTFL 3.2.3, 3.2.5 | FL-3.2.3, FL-3.2.5 |
| 5 Technique and checklist | CTAL-TA 5.2.2; CTAL-TTA 5.2 | TA-5.2.2, TTA-5.2.2 |
| 6 Initiation and preparation | CTFL 3.2.2; CTAL-TTA 5.1 | FL-3.2.2, TTA-5.1.1 |
| 7 Individual review | CTFL 3.2.2; CTAL-TA 5.2.2 | FL-3.2.2, TA-5.2.2 |
| 8 Communication, analysis, decision | CTFL 3.2.2, 3.2.3 | FL-3.2.2, FL-3.2.3 |
| 9 Fixing, reporting, prevention | CTFL 3.2.2, 3.2.5; CTAL-TA 5.1, 5.3.2 | FL-3.2.2, FL-3.2.5, TA-5.1.1, TA-5.3.2 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **test-analysis**: when the work product is a test basis and the aim is test conditions and testable acceptance criteria.
- **static-analysis**: for code and architecture, with the code and architecture checklists and tool-style analysis.
- **defect-reporting**: to turn confirmed defects from the anomaly log into complete defect reports.
- **root-cause-analysis**: to analyse recurring defect types found in reviews and to prevent them.
- **ai-testware-review**: when the work product was generated by AI and needs verification for AI-specific errors.

## References

| File | Read when |
|---|---|
| references/review-types-roles-and-planning.md | Steps 2–4: comparing review types, selecting by context, assigning roles, writing the review plan and success factors. |
| references/review-techniques-and-checklists.md | Step 5 (and 7): the five review techniques and tailored checklists by work product type. |
| references/anomaly-log-and-review-report.md | Steps 7–9: recording and classifying anomalies, decisions, exit criteria, metrics and the report. |
