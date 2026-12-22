---
name: test-analysis
description: Performs ISTQB test analysis on any test basis (user stories, epics, backlog items, requirements, specifications, use cases, business rules, interface or API specs, designs, models). Reviews it to find ambiguities, omissions, contradictions, inconsistencies and untestable statements; derives prioritised test conditions traceable to the test basis; rewrites acceptance criteria into testable Given/When/Then or rule-oriented form for ATDD/BDD; identifies test oracles; and lists questions for the product owner. Use when the user asks "what should we test", "review this story/requirement/spec", "is this testable", "is this story ready", "find gaps or ambiguities", "improve the acceptance criteria", "write Given/When/Then", "three amigos", "backlog refinement", "test conditions", "test basis", "traceability matrix", "requirements coverage" or "questions for the PO". Does not design detailed test cases or test data; hands off to test-design.
metadata:
  summary: "Reviews a user story, requirement or specification before development, finds what is unclear or missing, and turns it into prioritised test conditions and testable acceptance criteria."
  title: "Test Analysis"
  activity: "Test analysis & design"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CTFL v4.0.1; ISTQB CTAL-TA v4.0"
  glossary: "ISTQB Glossary terminology"
---
# Test Analysis

Perform the ISTQB test analysis activity on whatever test basis you are given: evaluate it as a reviewer to find its defects and testability problems early, then decide *what to test*, expressed as prioritised test conditions that trace back to the test basis (CTFL 1.4.1; CTAL-TA 1.2.1). Produce review findings, test conditions, testable acceptance criteria, test oracles and questions for the product owner, so that test design can start from a clarified, agreed test basis.

Citations in parentheses name the syllabus section a statement is based on. Statements marked "(practice note)" are practical guidance added beyond the syllabi.

## When to use

- The user supplies or points to any readable work product that will serve as a test basis (CTFL 3.1.1): user story, epic, backlog item, requirements specification, use case, business rules, interface or API specification, UI description, design document, model, or meeting/conversation notes.
- The user asks what to test, whether something is testable or "ready", to review or challenge a requirement, to find gaps, or to improve or write acceptance criteria.
- Before backlog refinement, a "three amigos" session or an ATDD/BDD specification workshop, to prepare draft acceptance criteria and questions.
- When the test basis changes and existing test conditions and traceability must be updated.

## When not to use

- Deriving test cases, coverage items, concrete test data, or applying a test technique such as boundary value analysis → **test-design** (give it the Ready test conditions).
- Building or maintaining a risk register, a full product risk analysis or a risk-based test approach → **risk-based-testing**. This skill only assigns provisional risk levels to order test conditions.
- Reporting a failure observed while executing tests, or writing individual defect reports for a tracker → **defect-reporting**.
- Verifying test cases, scripts or other testware produced by a generative AI → **ai-testware-review**.
- Static analysis or review of source code (practice note: outside the scope of this skill).

## Inputs

Required: the test basis, in any form (pasted text, files, tickets, diagrams, transcripts).

Use when available:
- Context: test object and test items, test level, software development lifecycle (SDLC), test objectives, criticality, and legal, regulatory or safety constraints. CTFL 1.4.2 explains how such contextual factors shape the test process.
- Existing product risks or risk register; Definition of Ready; team template for acceptance criteria; glossary.
- Related work products: higher-level requirements, designs, interface contracts, previous versions of the test basis, existing test conditions.

Rules for missing or unclear input:
- Do not stall. When information is missing or ambiguous, continue with an explicit assumption (A-n) if one reading is plausible enough to work with, or with a `[TBC – Q-n]` placeholder if only the owner of the test basis can supply the value or decision (see the severity rule in step 4). Either way, add a matching question (Q-n) under "Assumptions & open questions".
- Only if no test basis at all is available, ask for it in one sentence and list what you will need.
- Check the CTAL-TA 1.2.1 entry criteria for test analysis: test planning is done, so the scope, objectives and approach of testing are clear; the test basis is defined; the product risks identified so far have been evaluated (and documented where required). Record unmet criteria as assumptions and state their consequence; criteria that the same role must confirm can share one assumption and one question (practice note).
- Never present facts that are not in the test basis as requirements or expected results. You may use general domain knowledge to spot gaps: log the gap as a finding about what the test basis does not state (usually an Omission), say in the finding or its question that the concern comes from general domain knowledge, and never fill the gap yourself (practice note).

## Workflow

### 1. Establish context

Identify the test object, test items in scope, test level and SDLC. If the test level is unknown, assume system or acceptance testing and record it (practice note). Default test objectives for this activity are: evaluating the test basis as a work product, and preparing both the verification that specified requirements are fulfilled and the validation that stakeholder needs are met (CTFL 1.1.1). Where the context is regulated or safety-related, increase detail and make traceability complete (practice note, consistent with CTFL 1.4.2).

### 2. Inventory the test basis

Split it into atomic elements: one requirement statement, acceptance criterion, business rule, flow step, data definition or non-functional requirement each. Keep existing identifiers when they are unique across the whole test basis; otherwise assign TB-1, TB-2, … and keep the original numbering (for example "AC 3") in the source column, so that it cannot be confused with the AC-n IDs of step 7. Record source, location and version. Include verbal or conversation information you were given (CTAL-TA 1.2.1). This includes statements about the test object in the request itself, such as its main usage context or a quality characteristic the requester stresses: inventory each one as a TB element with the source "requester, to be confirmed", use it as a review focus (step 3) and an impact factor (step 9), and ask the product owner to confirm it (practice note). Analyse in small chunks, such as one story or one section at a time (CTFL 3.2.5). List referenced documents you do not have as assumptions.

### 3. Select review techniques (CTAL-TA 5.2.2)

Read `references/test-basis-review-checklist.md` now. The techniques come from CTAL-TA 5.2.2; the rules for when to apply each one are a practice note. Apply:
- always checklist-based reviewing, with the checklist tailored to the test basis type, the risk level and the quality characteristics in focus, including any the requester stresses (CTAL-TA 5.2.2). Add checklist section J whenever the test object has users, runs in more than one environment or exchanges data with other systems. Do not limit yourself to the listed items, and record the checks you added;
- always perspective-based reading from the tester perspective: attempt to draft acceptance tests from each element; every point where you cannot determine an input, a precondition or an expected result is a finding;
- scenario-based reviewing when the test basis contains use cases, workflows, step sequences or activity diagrams (dry-run them, then think beyond the documented scenarios);
- role-based reviewing when two or more user types, roles or permission levels appear (review once per role or persona);
- ad hoc reviewing only as a final free pass, never alone.

Record the techniques you applied.

### 4. Find and record anomalies

Review each element against the checklist and classify each anomaly with one primary defect type:

| Defect type | What it looks like | Source |
|---|---|---|
| Ambiguity | More than one reasonable interpretation; vague terms; undefined terms or abbreviations; unclear referents | CTFL 3.1.3; CTAL-TA 5.2.1 |
| Omission | Missing input, output, rule, error handling, state, role, data definition, non-functional requirement, or a "TBD" | CTFL 3.1.3; CTAL-TA 5.2.1 |
| Contradiction | Two statements that cannot both be true for the same situation | CTFL 3.1.3 |
| Inconsistency | The same concept named, valued, formatted or bounded differently; conflict with a higher-level document or standard | CTFL 3.1.3; CTAL-TA 5.2.1 |
| Inaccuracy | A statement that is incorrect or imprecise (calculation, unit, reference, rule) | CTFL 3.1.3 |
| Duplication | The same requirement stated more than once, risking divergence | CTFL 3.1.3; CTAL-TA 5.2.1 |
| Untestable statement | No observable, measurable outcome, or no way to determine the expected result | CTFL 1.4.1 (assess testability); CTFL 4.5.1 (Testable) |
| Unnecessary information | Content beyond the scope of the item, or detail that does not belong in it | CTAL-TA 5.2.1 |
| Interface defect | Mismatched number, type or order of parameters; incompatible data definitions | CTFL 3.1.3 (incorrect interface specifications) |
| Deviation from standard | Violates the agreed template, glossary or Definition of Ready | CTFL 3.1, 3.1.3; CTFL 5.1.3 |
| Validation concern | May not reflect the actual stakeholder need or value | CTFL 3.1.2; CTFL 1.3 (principle 7) |

The type names follow the cited sections where those sections name a defect type. "Untestable statement" and "Validation concern" are labels this skill gives to concerns the cited sections describe, and the "What it looks like" column is a practice note.

Rules:

- Treat every finding as an anomaly with status "Open". Its final status, for example confirmed defect, is decided by the people responsible during communication and analysis, typically in a review meeting (CTFL 3.2.2). You act in the reviewer role; the author fixes the work product (CTFL 3.2.3). Propose a resolution, but do not silently rewrite the test basis.
- Give each finding a location, a short quote (at most one sentence), why it is a problem, its impact on testing, and a proposed resolution.
- Assign a severity, i.e. the degree of impact of the anomaly, judged here by its impact on testing; its impact on operation is reflected in the risk levels of step 9 (practice note scale):
    - **Blocking**: the expected result, or whether the behaviour can be set up or observed at all, depends on a value, rule or policy that only the owner of the test basis can supply, so any assumption would be a guess (for example a limit, a threshold or a security policy). Use a `[TBC – Q-n]` placeholder, not an assumption; the affected test conditions are Blocked.
    - **Major**: one reading or provision is plausible enough to assume (A-n), but the answer could change expected results or how the test is set up and observed.
    - **Minor**: a clarity or editorial issue with no effect on expected results or test setup.
- Needs for controlling or observing the test object (for example controlling time, simulating an unavailable external system, reading what is sent to it) are testability needs. List them in the handoff as test environment and test data needs; log a finding only when the test basis lacks information needed to meet them (practice note; CTFL 1.4.1 asks you to assess the testability of the test object).
- Phrase findings about the work product, never about its author (practice note, in line with CTFL 3.2.5, which rules out evaluating participants as a review objective).
- Do not invent findings. If an element is clear and testable, mark it testable. Do not report style preferences as defects.

### 5. Model where text hides defects (CTAL-TA 5.2.1)

Read `references/modelling-to-find-specification-defects.md`. Nearly every test basis contains at least one of these: business rules that combine two or more conditions; behaviour that depends on a status, mode or history; input or output value ranges or classes; entity lifecycles (create/read/update/delete); multi-step flows with decisions; or diagrams and decision tables of its own. Skip modelling only when none appears, and say so. Build the smallest model that exposes gaps (practice note), link its elements to the TB IDs, log each anomaly it reveals as a finding, and keep the model as analysis evidence. Do not derive test cases from it.

### 6. Check user stories (CTFL 4.5.1)

Read `references/acceptance-criteria-and-atdd.md`. For each user story, check the three Cs (card, conversation, confirmation), the role/goal/value format, the INVEST criteria, the presence of acceptance criteria covering both positive and negative scenarios (CTFL 4.5.2), and the team's Definition of Ready if one is given (CTFL 5.1.3). Log each violation as a finding, and summarise all checks, including those that pass, in the "User story check" line of output section 3.

### 7. Rewrite acceptance criteria into testable form (CTFL 4.5.2)

Use `references/acceptance-criteria-and-atdd.md` again. Use the team's existing format if one exists. Otherwise use scenario-oriented criteria (Given/When/Then) for behaviour and sequences, and rule-oriented criteria (verification list or input/output table) for rules, validations and calculations (this choice of format is a practice note). Preserve the original intent and label every criterion with exactly one of Unchanged, Clarified, Split, Assumed (A-n) or Added (F-n); the reference gives the order to use when several apply (practice note). Use explicit placeholders such as `[TBC – Q-3]` for values only the product owner can supply. This prepares the ATDD specification workshop (CTFL 4.5.3). Deriving test cases from the criteria is handed to test-design.

### 8. Derive test conditions

Read `references/test-conditions-prioritisation-traceability.md`. Identify testable features, then define test conditions for each test item in scope (CTFL 1.4.1; CTAL-TA 1.2.1):
- Work in stages: high-level conditions first, then more detailed ones where the risk is higher and the test basis is precise enough.
- Each condition states one testable aspect, i.e. *what* must be verified, not *how*, and traces to at least one test basis element, acceptance criterion or assumption.
- Cover positive and negative behaviour, and the three functional suitability sub-characteristics: functional completeness, correctness and appropriateness (CTAL-TA 4.1).
- Consider each non-functional quality characteristic listed in CTFL 2.2.2. Create a condition when the test basis or a known risk calls for it. When one appears relevant but is unspecified, log an omission and ask a question instead of inventing a target value. For usability, flexibility (adaptability, installability) and compatibility (interoperability), apply the test analyst's contributions in CTAL-TA 4.2–4.4: identify the target user groups and context of use, accessibility needs, the intended target environments, and the systems the test object exchanges information with.
- Map each quality concern stated in everyday words ("fast", "responsive", "secure", "works everywhere") to the characteristic or sub-characteristic it could mean. If it could mean more than one, log an Ambiguity, ask which is meant with the candidates as options, and cover every candidate until it is answered (practice note).
- When acceptance criteria exist, treat each criterion rewritten in step 7 as a test condition (CTFL 4.5.2) and add further conditions only for aspects the criteria do not cover. Log each such aspect as an Omission finding and propose a matching criterion labelled Added (F-n), so that it appears in sections 3 and 4 of the output.
- Do not write test steps, concrete input values or expected values that the test basis does not state; that is test design (CTFL 1.4.1; CTAL-TA 1.3.1).

### 9. Prioritise test conditions by risk level (CTFL 1.4.1; CTFL 5.2.1)

Use the given risk register or risk levels and cite risk IDs. If none exist, assign a provisional qualitative risk level (High/Medium/Low) from likelihood and impact (CTFL 5.2.3), using the factors in CTAL-TA 2.1: how often and how critically a feature is used, how critical the affected business objective is, possible financial, environmental or reputational harm, legal or safety needs, and the quality of the test basis. Because test basis quality is one of these factors, rate the likelihood one level higher, and no more, for areas where you logged Blocking or Major findings (practice note). Risk is rarely spread evenly across a test object, so CTAL-TA 2.1 assesses each test item separately; go one step further and rate impact per test condition, by the consequence if that aspect fails, not by the importance of the whole feature (practice note). A concern the requester stresses shows what that stakeholder considers a significant risk (CTAL-TA 2.1); raise the impact only of the conditions it directly concerns (practice note). Map High to priority 1 (also Very high, if a given risk register uses it), Medium to 2 and Low to 3 (practice note), give a one-phrase rationale, and label the levels "provisional". If more than about half of the conditions end at priority 1, re-check the impact ratings, because priorities that do not discriminate cannot order the work; if the result stands, say why in the handoff (practice note). Recommend risk-based-testing when risk levels will drive scope or release decisions.

### 10. Identify test oracles (CTAL-TA 1.3.4)

For each test condition, name what will determine its expected result. Read `references/test-oracles.md`; it also covers behaviour that is non-deterministic, probabilistic, data-intensive or computationally hard to predict. Never fabricate expected results. A missing oracle is a finding plus a question, and you propose a solution type for it. When the only gap is a missing measurable target, also propose an interim human or partial oracle, for example an exploratory session or a usability review with a named role as the oracle, so that the concern can be explored while the question is open; pass/fail tests still wait for the target (practice note; CTAL-TA 1.3.4 notes that human oracles suit exploratory testing).

### 11. Build traceability and check coverage (CTFL 1.4.4)

Link each test basis element to its findings, acceptance criteria and test conditions in both directions. Every element without a test condition needs a stated reason: out of scope, informative only, or blocked by F-n. Every test condition without a test basis element must trace to an assumption, or be removed. Report analysis coverage as the number of in-scope test basis elements with at least one test condition, divided by the total number of in-scope elements (practice note).

### 12. Write questions for the product owner (CTFL 3.2.1; CTFL 2.1.5)

Address them to the product owner, or to whoever owns the test basis in a non-Agile context. Write one question per decision needed and reference the related finding. The following question rules are a practice note: ask the parts of one decision together (for example a limit's value, unit and bound), and let assumptions that the same role confirms share one question; prefer closed or multiple-choice questions with options; state the assumption used until the question is answered, or, for a Blocking question, the placeholder and the conditions it blocks; mark the question Blocking or Non-blocking; order the questions by blocking status, then by the priority of the affected test conditions; address each question to a role (product owner, business analyst, architect, test lead), not to a named person. Recommend that stakeholders review the test conditions (CTAL-TA 1.2.1) and that the findings be discussed in a review session (CTFL 3.2.2).

### 13. Decide readiness and hand off

Give each test condition a status (practice note): Ready, Ready with assumption (A-n) or Blocked (F-n/Q-n). A condition is Blocked only when its expected result cannot be stated even with an assumption. A condition whose expected result is known, but whose test data or test environment depends on an open question, stays Ready or Ready (A-n); list that dependency under the test environment and test data needs. Give an overall verdict (practice note): *Ready for test design*, *Ready with assumptions* or *Not ready*. Hand the Ready conditions to test-design, ordered by priority, and list the Blocked conditions with what unblocks them and any interim oracle from step 10.

## Output format

Scale the output to the input (practice note). For a single short story, keep every section and write "None" in empty ones. Merge findings that share one root cause and one resolution, listing every location, and name in the Summary the few questions whose answers unblock the most.

Readability (practice note):
- Use tables for structured, short values (IDs, codes, levels, counts, statuses, a one-sentence quote or test condition) and lists or labelled blocks for longer text. By default, put findings, acceptance criteria, oracles, assumptions and questions in lists: one bullet per ID, starting with the ID in bold, with the other fields as short labelled parts. Avoid HTML such as `<br>` inside table cells.
- Keep each model in the natural form of its technique, for example a decision table with conditions and actions as rows and one column per rule (CTFL 4.2.3), or a state table with states as rows and events as columns (CTFL 4.2.4). Traceability may be a matrix or a list per test basis element.
- If the user's tool needs a specific format, such as spreadsheet columns, a review tool or a test management import, follow that format and keep the fields of this template, for example one row per finding.

```markdown
# Test analysis: <test basis name or ID, version/date>

## Summary
- Test basis: <what was analysed>; <n> elements (TB-1 … TB-n)
- Readiness verdict: Ready for test design | Ready with assumptions | Not ready (<one-line reason>)
- Findings: <n> (Blocking <n>, Major <n>, Minor <n>); most important: <F-x, F-y>
- Test conditions: <n> (priority 1: <n>, 2: <n>, 3: <n>; Blocked: <n>); analysis coverage: <covered>/<total> = <x>%
- Stated focus: <concern the requester stressed> → <F-…, COND-…> (omit if none)
- Open questions: <n> (blocking: <n>); answer first: <at most five Q-IDs>
- Status: AI-generated draft; verify with ai-testware-review before use

## 1. Context and scope
- Test object / test items: …
- Test level and SDLC: … | Test objectives: …
- In scope: … | Out of scope: …
- Review techniques applied, and checks added to the checklist: …
- Entry criteria (CTAL-TA 1.2.1): met / not met (see A-n)

## 2. Test basis inventory
| ID | Element (short quote or paraphrase) | Source, location, version | Testability |
|----|-------------------------------------|---------------------------|-------------|
| TB-1 | … | <doc> AC 3, v2 | Testable / Testable (A-n) / Not testable (F-n) |

## 3. Review findings (anomalies)
- User story check (CTFL 4.5.1): three Cs: …; INVEST: …; Definition of Ready: … (each violation is a finding below)
- **F-1** (TB-3; Ambiguity; Blocking; Open): "<short quote>" can be read as … or …. Impact: <expected result for … cannot be determined>. Resolution: <specify …> (Q-1).

## 4. Testable acceptance criteria
- **AC-1** (Clarified | Split | Assumed A-n | Added F-n | Unchanged; TB-n). Original: "<original>" (or "none").
  Given … When … Then …
- A rule-oriented criterion may use a verification list or an input/output table with the columns the rule needs.

## 5. Test conditions
| ID | Test condition (what to verify) | Quality characteristic | Traces to | Likelihood | Impact | Risk level → priority | Oracle | Status |
|----|---------------------------------|------------------------|-----------|------------|--------|-----------------------|--------|--------|
| COND-1 | Verify that … | Functional correctness | TB-2, AC-1 | Medium | High | High → 1 | OR-1 | Ready / Ready (A-n) / Blocked (Q-n) |

- Risk rationale (all levels provisional): COND-1: likelihood (<reason>); impact (<reason>)
- Characteristics not applicable: <characteristic> (<reason>)

## 6. Test oracles
- **OR-1** (COND-1, COND-2): <oracle type>: <source>. Oracle problem: no / yes (<factor>; F-n). Solution: <solution type; interim human or partial oracle>.

## 7. Traceability and coverage
| TB element | Risk ID / level | Findings | Acceptance criteria | Test conditions | Status / note |
|------------|-----------------|----------|---------------------|-----------------|---------------|
| TB-1 | R-2 / High | F-1 | AC-1, AC-2 | COND-1, COND-2 | Blocked by Q-1 |
- Uncovered elements and reasons: …
- Models built (if any) and the anomalies they revealed: … (append the models)

## 8. Handoff to test design
- Ready test conditions, by priority: COND-…
- Blocked test conditions, what unblocks them, and any interim oracle for exploratory testing: …
- Test environment and test data needs (testability): …
- Hints for test design, if useful (e.g., "rule combinations in TB-4 suit a decision table"): …

## Assumptions & open questions
### Assumptions
- **A-1**: <assumption>. Why: <F-n or entry criterion>. Affects: COND-…. Confirm with: <role> (Q-n).
### Questions for the product owner
- **Q-1** (Blocking; to: <role>; F-n): <question>? Options: (a) …; (b) …. Until answered: <A-n, or the placeholder and the Blocked COND-IDs>.
```

ID conventions (practice note): TB = test basis element, F = finding, AC = acceptance criterion, COND = test condition, OR = test oracle, A = assumption, Q = question. Do not use "TC" for test conditions, because it usually means test case.

## Quality checks before you finish

- [ ] After the title line, the first section is "Summary" and the last is "Assumptions & open questions".
- [ ] Tables hold short values (IDs, codes, levels, counts, a one-sentence quote or test condition); longer text such as findings, acceptance criteria, oracles, assumptions and questions is in lists keyed by ID unless the user's tool needs another format; no table cell contains HTML such as `<br>`; models keep the form of their technique.
- [ ] If the requester stressed a concern or usage context, the checklist was tailored for it, its everyday words were mapped to quality characteristics, and the Summary names the findings and conditions that address it.
- [ ] Every test basis element has an ID, a testability rating and a traceability entry. Every uncovered element has a stated reason.
- [ ] Every finding has a location, a defect type from the table, an impact on testing, a severity, a proposed resolution and the status "Open". None is a style preference, a duplicate, or a remark about the author.
- [ ] Defects in the test basis are called defects (or anomalies until confirmed), never failures: documentation such as a requirements specification can contain defects, and static testing finds them directly without causing failures (CTFL 1.2.3, 3.1.3). Use the glossary term "defect" rather than its synonym "bug" (practice note).
- [ ] Every test condition is one testable aspect, says *what* rather than *how*, traces to a test basis element or an assumption, and has a risk level, priority, oracle and status. If more than about half are priority 1, the impact ratings were re-checked and the handoff says why.
- [ ] Negative behaviour, the functional suitability sub-characteristics and the relevant non-functional quality characteristics were considered, or are explicitly marked not applicable.
- [ ] No test cases, test steps or invented concrete values appear. Every value shown comes from the test basis or is a `[TBC – Q-n]` placeholder.
- [ ] Rewritten acceptance criteria keep the original intent, are labelled with their change type, have observable and measurable outcomes, and contain no vague terms.
- [ ] No expected result was fabricated. Every oracle problem is recorded with a proposed solution.
- [ ] Every assumption has a matching question. Questions are answerable, name the role to ask, reference findings, state the interim assumption (or, for a Blocking question, the placeholder and the conditions it blocks), and list blocking questions first.
- [ ] Provisional risk levels are labelled "provisional". Any ISTQB section cited in the output appears in the traceability table below or in the note under it, and team conventions (severity scale, verdict, ID scheme) are not presented as ISTQB requirements.

## ISTQB traceability

| Workflow step | Syllabus section | Learning objective |
|---|---|---|
| 1 Establish context, entry criteria | CTFL 1.1.1, 1.4.2; CTAL-TA 1.2.1 | FL-1.1.1, FL-1.4.2, TA-1.2.1 |
| 2 Inventory the test basis | CTFL 1.4.1, 3.1.1, 3.2.5 | FL-1.4.1, FL-3.1.1, FL-3.2.5 |
| 3 Select review techniques, tailor the checklist | CTAL-TA 5.2.2, 4.2, 4.3, 4.4; CTFL 3.2.2, 3.2.4 | TA-5.2.2, TA-4.2.1, TA-4.3.1, TA-4.4.1, FL-3.2.2, FL-3.2.4 |
| 4 Find and record anomalies | CTFL 1.2.3, 3.1, 3.1.2, 3.1.3, 3.2.2, 3.2.3; CTAL-TA 5.1, 5.2 | FL-1.2.3, FL-3.1.2, FL-3.1.3, FL-3.2.2, FL-3.2.3, TA-5.1.1, TA-5.2.2 |
| 5 Model to detect defects | CTAL-TA 5.2.1 | TA-5.2.1 |
| 6 Check user stories | CTFL 4.5.1, 4.5.2, 5.1.3 | FL-4.5.1, FL-4.5.2, FL-5.1.3 |
| 7 Testable acceptance criteria | CTFL 4.5.2, 4.5.3, 2.1.3 | FL-4.5.2, FL-4.5.3 (specification-workshop part only), FL-2.1.3 |
| 8 Derive test conditions | CTFL 1.4.1, 1.4.3, 2.2.2, 4.1; CTAL-TA 1.2.1, 1.3.1, 4.1, 4.2, 4.3, 4.4 | FL-1.4.1, FL-1.4.3, FL-2.2.2, TA-1.2.1, TA-1.3.1, TA-4.1.1, TA-4.2.1, TA-4.3.1, TA-4.4.1 |
| 9 Prioritise by risk level | CTFL 1.4.1, 5.2.1, 5.2.3; CTAL-TA 2.1 | FL-1.4.1, FL-5.2.1, FL-5.2.3, TA-2.1.1 |
| 10 Identify test oracles | CTAL-TA 1.2.1, 1.3.4 | TA-1.2.1, TA-1.3.4 |
| 11 Traceability and coverage | CTFL 1.4.4 | FL-1.4.4 |
| 12 Questions and early feedback | CTFL 1.3 (principle 3), 2.1.5, 3.2.1, 3.2.2; CTAL-TA 1.2.1 | FL-1.3.1, FL-2.1.5, FL-3.2.1, FL-3.2.2, TA-1.2.1 |
| 13 Readiness and handoff | CTFL 1.4.1, 1.4.3, 5.1.3 | FL-1.4.1, FL-1.4.3, FL-5.1.3 |

CTFL 4.1 states that test techniques also support test analysis. It has no dedicated learning objective for that point. The skill and its references also cite, as pointers only and without claiming their learning objectives: CTFL 4.2.3 and 4.2.4 (the layout of decision tables and state tables used as models), CTAL-TA 1.2.2 (test conditions guiding experience-based testing), CTAL-TA 1.3.2 (ambiguous terms), CTAL-TA 2.2 (regression scope after a change) and CTAL-TA 3.3.2 (metamorphic testing).

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **risk-based-testing**: run it when the provisional risk levels need a proper product risk analysis, or when risk drives scope and release decisions. Feed its risk levels back into step 9.
- **test-design**: run it next. It takes the Ready test conditions and testable acceptance criteria and derives coverage items and test cases with measurable coverage.
- **defect-reporting**: use it when confirmed test basis defects must be logged as individual defect reports, or when failures are observed during test execution.
- **ai-testware-review**: use it as well when the test conditions or acceptance criteria you received were produced by a generative AI, or before AI-produced analysis output (including this skill's output) is adopted as official testware.

## References

| File | Read when |
|---|---|
| `references/test-basis-review-checklist.md` | Step 3, before reviewing (review technique selection, the full review checklist including section J on users, target environments and interacting systems, defect type definitions, how to record anomalies) |
| `references/modelling-to-find-specification-defects.md` | Step 5; nearly every test basis has rules, states, value ranges, lifecycles or flows (which model to build, the defect patterns each model reveals) |
| `references/test-conditions-prioritisation-traceability.md` | Step 8, before writing test conditions, and again at steps 9 and 11 (condition-writing rules, the analysis/design boundary, risk-based prioritisation, the traceability matrix, the coverage calculation) |
| `references/test-oracles.md` | Step 10 (oracle types, the test oracle problem, its solutions, interim oracles while a target is missing) |
| `references/acceptance-criteria-and-atdd.md` | Steps 6 and 7 (user story checks with the three Cs and INVEST, acceptance criteria formats, rewriting rules, the ATDD handoff) |
