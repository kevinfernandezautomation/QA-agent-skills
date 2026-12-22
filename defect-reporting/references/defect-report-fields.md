# Defect report fields and writing rules

Read this before writing the first defect report (workflow step 6), and whenever the team's template, workflow states or rules for formal reports are unknown. Citations in parentheses name the syllabus section a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

## 1. What a defect report must achieve

A defect report serves three purposes (CTFL 5.5):

- give whoever handles and resolves the defect enough information to resolve it;
- allow the quality of the work product to be tracked;
- supply data for improving the development and test process.

CTAL-TM 2.3.5 adds that the information should support managing the report through its lifecycle and assessing project status, product quality and process capability. Collect only data that serves one of these purposes in the given context; every extra field costs effort and can confuse the person entering it (CTAL-TM 2.3.5).

## 2. Fields

"Source" shows where the field comes from. Tools often fill identifier, dates, author and initial status automatically (CTFL 5.5; CTAL-TM 2.3.5).

| Field | What to write | Source |
|---|---|---|
| Identifier | Unique; provisional (DR-1, DR-2, …) until the defect management tool assigns one | CTFL 5.5 |
| Title | Short summary of the anomaly: what fails, where, under which condition | CTFL 5.5; CTAL-TM 2.3.5 (mandatory) |
| Summary | One or two sentences: failure, triggering condition, consequence | Practice note |
| Date observed, organisation, author and role | When the anomaly was seen; who reported it and in which role. If drafted by an agent, say so and name the human reviewer when known | CTFL 5.5 |
| Test object and test environment | Test object name and version, build or commit; test items and their release; platform, configuration, data set, dependencies | CTFL 5.5; CTAL-TM 2.3.5 |
| Versions | First version in which the failure was seen; last version seen without it, or `unknown – needed`; every other version or environment where it was seen, with its source | Practice note |
| Context | Test case being run, test activity, SDLC phase, test technique, checklist or test data used (CTFL 5.5); test level when known, otherwise `unknown – needed` or "assumed (A-n)" (practice note) | CTFL 5.5 |
| Description and steps to reproduce | Enough detail to reproduce and resolve: numbered steps that detected the anomaly, plus relevant test logs, database dumps, screenshots or recordings | CTFL 5.5; CTAL-TM 2.3.5 (mandatory) |
| Expected and actual results | Both stated explicitly; expected result with its source | CTFL 5.5 |
| Severity | Degree of impact on stakeholders' interests or requirements, with rationale | CTFL 5.5; CTAL-TM 2.3.5 (mandatory) |
| Priority | Priority to fix, marked "proposed", with rationale | CTFL 5.5; CTAL-TM 2.3.5 (mandatory) |
| Status | Current state in the defect workflow (section 4) | CTFL 5.5; CTAL-TM 2.3.5 |
| References | Test case, requirement or user story, connected defect reports; risk IDs where a risk register exists (practice note) | CTFL 5.5; CTAL-TM 2.3.5 |
| Owner | Person or role currently responsible; leave for triage if unknown | CTAL-TM 2.3.5 |
| Phase detected | Project and SDLC phase or test level in which the anomaly was found | CTAL-TM 2.3.5 |
| Impact and workaround | Who and what is affected, consequences of fixing or not fixing, available workaround, affected requirements | CTAL-TM 2.3.5 |
| Classification | Component or subsystem; defect type; work product where introduced; quality characteristic affected | CTAL-TM 2.3.5; see `classification-and-root-cause.md` |
| Root-cause hypothesis | Labelled unconfirmed; see `classification-and-root-cause.md` | CTFL 1.2.3; CTAL-TA 5.3.2 |
| Change history | Actions taken to isolate, fix and confirm; normally kept by the tool | CTAL-TM 2.3.5 |

The output template in SKILL.md covers every field above except Change history, which the tool keeps. Owner goes with Status. Phase detected goes under Classification.

Defect reports about non-functional quality characteristics need the conditions under which the failure occurred, for example load conditions for a performance problem (CTAL-TM 2.3.5).

ISO/IEC/IEEE 29119-3 provides a template and calls these documents incident reports (CTFL 5.5).

## 3. Writing rules

Title (practice note):

- Pattern: `<what fails> <where> <when / under which condition>`.
- Name the observable symptom, not the suspected cause.
- No vague verbs ("does not work", "is broken"), no blame, no emotion, no capital letters for emphasis.
- Illustration, using a neutral input field that accepts integers 1–100: "Input field rejects upper boundary value 100 with 'value out of range'" rather than "Validation broken".

Steps to reproduce (practice note):

- Start from a defined state (version, configuration, user role, data set) and list preconditions separately.
- One action per step, with the exact data value entered or sent.
- Keep only the steps needed to trigger the failure; say if the steps were reduced from a longer test case.
- Give the frequency when the failure is intermittent ("3 of 10 runs").
- When only automated results are available, reconstruct the steps from the test case as SKILL.md step 6 describes. Never invent an interface, endpoint or data value.

Expected and actual results:

- Expected: the behaviour the test oracle defines, with its source (requirement ID, acceptance criterion, test case ID, specification section). If no oracle was available, write "assumed oracle" and add an assumption.
- Actual: exactly what happened, including messages, codes and values copied verbatim from the evidence. No interpretation.

Evidence (practice note):

- Log excerpts: only the relevant lines, with timestamps and the identifiers of the request, test or session.
- Attach or reference screenshots, recordings and dumps by file name; do not paste large files.
- Mask credentials, tokens and the personal data of real people.
- Synthetic test data that triggers the failure may stay verbatim, labelled as synthetic (see SKILL.md, Inputs).

General (practice note):

- One defect per report. If you find a second deviation, write a second report and link the two.
- Facts in the description; hypotheses only in the root-cause section.
- Do not prescribe the fix. A short "suspected location" belongs in the root-cause hypothesis.
- Write for a reader who did not see the test run.

## 4. Defect workflow and states

A defect report moves through a defect workflow, and in most states one person owns it (CTAL-TM 2.3.1). A simple workflow (CTAL-TM 2.3.1):

| State | Meaning |
|---|---|
| Open (also called New) | Report created |
| In progress | Analysis or fix under way |
| Rejected | Not accepted by the person processing it, with the reason recorded (e.g. invalid information, incorrect test, duplicate) |
| Resolved (also called Fixed or Ready for retest) | Fix delivered; a tester runs a confirmation test, often with the report's reproduction steps |
| Closed | Terminal state, after a successful confirmation test or to acknowledge a rejection |

Teams often add states such as Re-opened, Accepted, Clarification or Deferred (CTAL-TM 2.3.1). CTFL 5.5 gives further status examples, among them re-opened, deferred, duplicate, awaiting confirmation testing and waiting to be fixed. Rules for your output:

- Set new reports to the team's initial state, or "Open" when the workflow is unknown.
- If a report already exists in the tool for a duplicate, a false-positive result or a blocked run, propose "Rejected" with the reason, or the team's dedicated state. These records are useful later for improving the test process (CTAL-TM 2.3.1). If no report exists, do not create one: record the item in output section 3 with "Tool record: none needed", or in section 4.
- Propose "Re-opened" when a failure returns after a confirmed fix.
- Never move a report to "Closed" yourself unless the confirmation test passed and the team's process allows the tester to close it.

## 5. When a formal report is needed

Teams using Agile software development often exchange defect information without formal reports. Formal reports are still expected for defects that (CTAL-TM 2.3.3):

- block other current work and cannot be fixed straight away within the team;
- cannot be resolved within the current iteration (some teams use "not fixed on the day it was found");
- must be resolved by, or together with, other teams or a supplier;
- are explicitly requested to be reported, for example because nobody can work on them immediately.

Follow the team's documented rule when it exists. Without one, produce full reports and mention in the assumptions that a lighter format may be acceptable. Defects that cannot be resolved in the same iteration are commonly added to the product backlog (CTAL-TM 2.3.3).

## 6. Static testing variant

For defects found by reviews or static analysis (CTFL 1.1.2; CTFL 5.5): replace steps to reproduce and actual result with the location in the work product (document section, model element, file and line), what is wrong, and the rule, standard or related test basis element it violates. Keep severity, proposed priority, classification and references.

## 7. Common defects in defect reports (practice note)

Check your reports against these before finishing; CTAL-TM 2.3.6 notes that duplicate and rejected reports reveal the quality of defect report creation.

- Several defects in one report, or one defect spread over several reports.
- Title that names a cause or a solution instead of the symptom.
- "See attached log" with no excerpt and no timestamps.
- Missing version, environment or test data, so the failure cannot be reproduced.
- Expected result missing or without a source.
- Severity and priority set to the same value without a rationale.
- Speculation presented as fact.
