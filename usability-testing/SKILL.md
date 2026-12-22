---
name: usability-testing
description: Chooses and carries out the right usability evaluation the ISTQB way. Selects between usability review (informal, expert, heuristic evaluation), usability testing with think aloud sessions, and user surveys with standard questionnaires; then plans the evaluation, writes test scripts and tasks, prepares reviewers or participants, analyses findings with classification and severity, and writes a short, usable report. Use when asked to "evaluate the usability", "run a heuristic evaluation", "plan a usability test", "write usability test tasks", "which usability method should we use", "review this UI or prototype", "set up a user survey", "analyse usability test sessions" or "write the usability report". Also fits agile teams that need quick, low-cost usability checks. Accessibility needs go to accessibility-review.
metadata:
  title: "Usability Testing"
  activity: "Non-functional testing"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CT-UT v1.0 (2018)"
  glossary: "ISTQB Glossary terminology"
  summary: "Picks the right usability method, plans and runs a review, test or survey, and reports prioritised findings."
---
# Usability Testing

Choose the usability evaluation that fits the purpose, the project stage and the resources, run it in a controlled way, and turn what was observed into a short list of classified, severity-rated findings that stakeholders can act on. Usability describes how well particular users can reach particular goals in a particular context of use, judged by effectiveness, efficiency and satisfaction [UTFL-1.1.1]. A product can match its specification and still be hard to use.

Citations in square brackets name the learning objective (for example `[UTFL-5.3.3]`) or the CT-UT section a statement is based on. Statements marked "(practice note)" are practical guidance added beyond the syllabus.

## When to use

- A user asks to evaluate, review or test the usability of an application, prototype, design, user interface or document.
- A method must be chosen: usability review, usability test or user survey, for a given project stage, budget and team.
- A usability test must be planned: plan, script, tasks, participants, location, pilot; or sessions or a survey must be analysed.
- A heuristic evaluation or expert review of screens, flows or a prototype is wanted.
- Usability findings must be classified, rated, reported and "sold" to sceptical stakeholders, in a sequential or agile project.

## When not to use

- The focus is people with disabilities, assistive technology or conformance to accessibility standards → **accessibility-review**.
- The focus is mobile-specific behaviour (gestures, orientation, interrupts, platform look and feel) → **mobile-app-testing**; use this skill for the user-centred method around it.
- Free exploration without a usability question → **exploratory-testing**, which can use usability tours and heuristics.
- A finding is a functional defect (for example a dead link) → **defect-reporting**.
- The question is about formal acceptance against business needs → **acceptance-testing**.

## Inputs

Required: the **object of evaluation** (application, prototype, screens, design documents, or a description) and the **purpose** (what decision the result supports). Missing items become assumptions (practice note).

| Input | Used in | If missing — record an assumption and continue |
|---|---|---|
| Target users, user groups, personas | Steps 1, 3, 4 | Infer user groups from the product description; mark ASSUMED |
| Tasks users must accomplish; context of use (equipment, environment) | Steps 1, 4 | Derive the top tasks from the main goals of the product |
| Usability requirements (explicit, implicit, from standards or guidelines) | Steps 1, 5 | Draft candidate requirements as effectiveness, efficiency and satisfaction statements; mark ASSUMED |
| Project stage and lifecycle model (design, prototype, built; sequential or agile) | Step 2 | Assume the stage shown by the artefact supplied |
| Resources: time, money, usability specialists, access to real users | Step 2 | Assume a limited budget and no lab |
| Organisation's usability maturity (high, medium, low, very low) | Step 2 | Assume low; prefer evidence-based methods |
| Existing material: UI guidelines, earlier reports, session notes, recordings, questionnaire responses | Steps 5–7 | Design mode only |

Mode: with session notes, recordings or survey responses, work in **analysis mode** (Steps 6–8). Otherwise work in **design mode** (Steps 1–5 plus a report template). You can evaluate a user interface yourself as a reviewer (heuristic evaluation or expert review), but a single reviewer's findings are candidates until a second reviewer or a user confirms them. You cannot moderate sessions with real users: never invent participant behaviour, quotes, times, scores or survey answers; say what was not done.

## Workflow

### 1. Establish purpose, scope and context of use

- State what is evaluated and why. Usability evaluation addresses the direct interaction between users and the product; user experience evaluation also covers what happens before and after (advertising, training, support, delivery); accessibility evaluation addresses users with disabilities [UTFL-1.2.1].
- Describe the context of use: users, tasks, equipment, environment (physical, social, technical) [UTFL-1.1.1].
- Collect usability requirements: explicit (requirements, user stories), implicit expectations, and those from standards and guidelines. Frame each as effectiveness ("do the right things"), efficiency ("quickly") or satisfaction ("comfortably") [UTFL-1.1.2, UTFL-1.3.1].
- Fix the objectives of the evaluation: assess whether requirements are met, uncover problems to fix, measure usability; only usability testing also serves to convince stakeholders that serious problems exist [UTFL-1.1.2, UTFL-5.3.1].
- Classify it: formative (explore problems, early, guides design) or summative (measure, late, quantitative); qualitative or quantitative [UTFL-1.2.3]. Place it in the human-centred design cycle of analyse, design, evaluate, iterate; prototypes can be evaluated [UTFL-1.3.2].

### 2. Select the evaluation method

- Compare the three approaches: usability review, usability testing and user survey [UTFL-1.2.2], and select by the criteria purpose, usability maturity, completion time, project stage, resources, availability of end users and lifecycle model [UTFL-7.1.1]. See references/method-selection-and-agile-options.md for the decision aid.
- Rules from the syllabus: effectiveness → testing or review; efficiency requirements or measured improvement → quantitative testing; satisfaction → survey; low maturity → testing before review, because review results can be dismissed as opinion; no real users available → review; early prototype only → a formative method.
- In agile projects prefer methods that return results fast: rapid iterative testing and evaluation, quick informal sessions, weekly testing, short-form tests, reviews [UTFL-1.3.3].
- Mix methods that suit the stage: reviews early, testing later, a quick review before an expensive test [CT-UT 7.1.1]. Record the choice, the reasons and the methods rejected.

### 3. Plan the evaluation

- **Review** [UTFL-4.1.1]: agree goals with stakeholders; select the method (informal, expert, heuristic evaluation) and the reviewers.
- **Test** [UTFL-5.2.1, UTFL-5.3.1]: write a one-to-two-page plan with goals, user groups, roles (moderator, participants, note-taker, observers), the requirements referred to, the techniques (such as think aloud), number of participants, schedule and session length, moderator, resources and costs, location (face to face, remote, unmoderated), and how findings will be communicated. Stakeholders review and approve it.
- **Survey** [UTFL-6.2.1]: write a survey plan with goals, resources and schedule; interview users and stakeholders about what the survey should focus on.
- Name the risks that threaten the evaluation: unclear purpose, scheduling too late, no stakeholder involvement, and the others in references/test-sessions-surveys-and-reporting.md [UTFL-5.8.1].

### 4. Prepare the materials

- **Review**: choose the heuristics or guidelines each reviewer will apply; they must be recognised and understood by all reviewers. Do not invent a personal set [UTFL-4.2.2]. See references/review-and-heuristic-evaluation.md.
- **Test**: recruit representative participants; write the script (preparation, briefing, pre-session questions, tasks, post-session questions) [UTFL-5.3.2]; define the tasks [UTFL-5.3.3]; choose the location and decide on a lab [UTFL-5.3.4, UTFL-5.3.5]; run a pilot session and fix the script [CT-UT 5.3.6].
- **Survey**: select a standard questionnaire in preference to inventing questions (SUS, SUMI or WAMMI) [UTFL-6.3.1].
- Task rules: each task matches a goal of the test, is meaningful to the participant (ordering an item rather than changing a password), has the exact wording, preconditions, importance, data supplied, and completion and abandonment criteria. Start and end with simple tasks, put essential tasks early, order logically, avoid task dependencies [UTFL-5.3.3].

### 5. Conduct the evaluation

- **Review** [UTFL-4.1.1, UTFL-4.2.2]: optionally let the author present the product, only to inform. Each reviewer works alone, first asking who uses it, why, with what goals and from which viewpoint. For a heuristic evaluation, record only findings that can be attributed to a heuristic; others belong to an informal or expert review. Then the reviewers meet and keep only findings with consensus, present them, and one reviewer writes the report.
- **Test session** [UTFL-5.4.1]: prepare, brief the participant, interview before, moderate while the participant thinks aloud, interview after. The moderator is the only one who talks to the participant, observes quietly, does not demonstrate or entertain, and moves on to the next task when the participant is stuck.
- **Survey**: recruit, publish, remind non-responders, collect.
- If you cannot run sessions or a survey, deliver the prepared plan, script, tasks and questionnaire plus the evaluation you could do (for example a review), labelled as such.

### 6. Analyse findings, classify and rate

- From observations to findings [UTFL-5.5.1]: the note-taker records observations (events that help or hurt effectiveness, efficiency or satisfaction); after each session note-taker and moderator talk openly; at the end each separately extracts the most important findings, merges them into one list, logs the problems, tracks them to resolution and re-tests risky fixes.
- Limit and prioritise: report only the most important findings (rule of thumb 20–30 problems, 5–10 positive findings); compare with earlier reports to spot recurring problems.
- Classify each finding as usability problem, positive finding, good idea or functional problem (defect). Rate each usability problem as minor, major, critical or catastrophic from the participant's viewpoint using frequency, impact and persistence [UTFL-5.5.2]. A general claim needs at least two examples.
- Keep to what representative users could do with representative tasks. Opinions are reportable only if a majority volunteers them [CT-UT 5.6.1].
- For a survey, compute the score of the questionnaire per respondent and overall, and compare with the benchmark where one exists [UTFL-6.2.1, UTFL-6.3.1].

### 7. Report and communicate

- Write the report: executive summary (about one page), table of contents, findings and recommendations, objectives, purpose and requirements, method (including environment, script, anonymised participant list), contacts [CT-UT 5.6.4].
- Apply the best practices: involve and respect stakeholders; keep it short (at most 25 findings, 20 pages); include positive findings; rate all severities; stay to the point with short quotes; respect private recruitment data [UTFL-5.6.3]. See references/test-sessions-surveys-and-reporting.md.
- Prepare to overcome resistance: involve stakeholders in risk assessment, plan, script and tasks, and recruitment; make observing easy; review the report with them. In agile teams a verbal briefing and backlog items may replace the document [UTFL-5.6.2].
- When asked to review an existing report, check it against the required content and best practices [UTFL-5.6.1].

### 8. Control quality of the evaluation

- Check that the plan has its required content and approval, the script matches the purpose, the participants match the target profile, and the first sessions follow the script; compare your notes with the moderator's; check how findings are communicated and that the report follows best practice [UTFL-5.7.1].
- Check the output against the ten frequent mistakes: unclear purpose, scheduling too late, critical results ignored, wrong focus on minor details, over-active moderator, no post-session interview, stakeholders not involved, unusable report, no positive findings, findings not categorised [UTFL-5.8.1].

## Output format

```markdown
# Usability evaluation — <object of evaluation>

## Summary
- Purpose and decision supported:
- Method(s) used or planned, and why:
- Findings: <n> usability problems (<n> critical or worse), <n> positive, <n> good ideas, <n> functional problems
- Main recommendations: <2–4 lines>
- Evidence base: observed sessions | survey responses | review by <n> reviewer(s) (unconfirmed) | design only
- Status: AI-generated draft; <what was not done>

## 1. Context of use and requirements
- Users, tasks, equipment, environment:
- Usability requirements (R-1 ... with effectiveness / efficiency / satisfaction):

## 2. Method selection
| Criterion | Situation | Implication |
|---|---|---|
- Chosen: ... Rejected: ... (reason)

## 3. Plan
<review goals and reviewers | test plan items | survey plan>

## 4. Materials
<heuristics or guidelines | script, tasks (T-1 ...) with completion and abandonment criteria | questionnaire>

## 5. Findings
| ID | Classification | Severity | Finding | Evidence (task, session, heuristic) | Frequency / impact / persistence | Recommendation |
|---|---|---|---|---|---|---|

## 6. Positive findings
- P-1:

## 7. Results (survey scores or task outcomes, when measured)

## 8. Quality control
- Checks done and issues raised:

## Assumptions & open questions
- **A-1**: <assumption>. Affects: <step or finding>. Blocking: no
- **Q-1** (confirms A-1): <question>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] The purpose, the decision it supports and the context of use are stated; usability requirements are framed as effectiveness, efficiency or satisfaction.
- [ ] The method choice cites the selection criteria and the rejected alternatives; the choice fits the maturity, stage and resources.
- [ ] A test plan covers goals, user groups, roles, techniques, participants, schedule, moderator, cost, location and communication, and fits in one or two pages.
- [ ] Every task has wording, preconditions, importance, data, and completion and abandonment criteria; no task is system-oriented or opinion-based.
- [ ] Heuristic evaluation findings are each attributed to a recognised heuristic; unattributed findings are labelled as informal or expert review.
- [ ] Every finding has a classification and, for usability problems, a severity with its frequency, impact and persistence; the list is short and prioritised; positive findings are included.
- [ ] No observation, quote, timing, score or response is invented; findings from a single reviewer are marked unconfirmed.
- [ ] Functional defects are separated from usability problems and routed to defect reporting.
- [ ] The report has the required sections, an executive summary at the start and respects privacy of participants.
- [ ] The first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Purpose, scope, context of use | CT-UT 1.1, 1.2, 1.3 | UTFL-1.1.1, UTFL-1.1.2, UTFL-1.2.1, UTFL-1.2.3, UTFL-1.3.1, UTFL-1.3.2 |
| 2 Method selection | CT-UT 1.2, 1.3.2, 7.1.1 | UTFL-1.2.2, UTFL-1.3.3, UTFL-7.1.1 |
| 3 Planning | CT-UT 4.1, 5.2, 5.3.1, 6.2 | UTFL-4.1.1, UTFL-5.2.1, UTFL-5.3.1, UTFL-6.2.1 |
| 4 Materials | CT-UT 4.2, 5.3, 6.3 | UTFL-4.2.1, UTFL-4.2.2, UTFL-5.3.2, UTFL-5.3.3, UTFL-5.3.4, UTFL-5.3.5, UTFL-6.3.1 |
| 5 Conducting | CT-UT 4.1.1, 4.2.3, 5.4, 6.2 | UTFL-4.1.1, UTFL-4.2.2, UTFL-5.4.1, UTFL-6.2.1 |
| 6 Analysis, classification, rating | CT-UT 5.5, 5.6.1, 5.6.2 | UTFL-5.5.1, UTFL-5.5.2 |
| 7 Report and communication | CT-UT 5.6 | UTFL-5.6.1, UTFL-5.6.2, UTFL-5.6.3 |
| 8 Quality control, frequent mistakes | CT-UT 5.7, 5.8 | UTFL-5.7.1, UTFL-5.8.1 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **accessibility-review**: use it when the evaluation concerns users with disabilities or accessibility standards.
- **exploratory-testing**: use it for charter-based exploration of the product with usability heuristics when no formal evaluation is wanted.
- **defect-reporting**: use it for functional problems found during an evaluation.
- **mobile-app-testing**: use it for the mobile-specific usability conditions (platform look and feel, gestures, screen sizes).
- **acceptance-testing**: use it when the usability result feeds a formal acceptance decision.

## References

Read a reference only when you reach the step named.

| File | Read when |
|---|---|
| references/method-selection-and-agile-options.md | Steps 1–2: formative and summative evaluation, selection criteria, agile and low-cost forms, mixing methods. |
| references/review-and-heuristic-evaluation.md | Steps 3–5 for a review: six-step procedure, review types, ten heuristics with check questions, risks, finding format. |
| references/test-sessions-surveys-and-reporting.md | Steps 3–8 for tests and surveys: plan, script and task templates, session flow, analysis, severity, report outline, questionnaires, quality control and mistakes. |
