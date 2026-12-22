# Test basis review checklist

Read this file before reviewing the test basis (workflow steps 3–4). It tells you which review techniques to apply, what to check, and how to record anomalies. It is based on CTFL 3.1–3.2 and CTAL-TA 5.2.2, with section J drawing on CTAL-TA 4.2–4.4. Lines marked "(practice note)" are additions that go beyond the syllabus.

## 1. Your role in the review process

- The generic review process has five activities: planning, review initiation, individual review, communication and analysis, and fixing and reporting (CTFL 3.2.2). As an agent you perform the **individual review**: you apply one or more review techniques and log the anomalies, recommendations and questions you identify. A review meeting, the author or the product owner uses that log in **communication and analysis**.
- You act as a **reviewer** (CTFL 3.2.3). The **author** creates and fixes the work product. Propose resolutions; do not fix the test basis yourself.
- Your output can serve as the individual-review input for any review type: an informal review, a walkthrough, a technical review or an inspection (CTFL 3.2.4). It does not replace the discussion in which anomalies receive their status, owner and actions (practice note).
- Success factors you control (CTFL 3.2.5): review in small chunks so that attention does not drop, and give feedback that authors and stakeholders can use to improve the work product. CTFL 3.2.5 also rules out evaluating participants as a review objective; therefore describe the work product, never its author (practice note).

## 2. Selecting review techniques (CTAL-TA 5.2.2)

Choose techniques according to the review goal, the test basis type, the risks, and the available context. The decision rules in the "Apply when" column are a practice note.

| Technique | What it is | Apply when | How to apply it as an agent |
|---|---|---|---|
| Checklist-based reviewing | Evaluate the test basis against a predefined checklist. A checklist may be generic, or focused on a quality characteristic, a test objective or a kind of test basis; tailor it to the basis type, the risk level or the test condition | Always | Use section 4 of this file. Tailor it: add section J when the item has users, runs in more than one environment or exchanges data; add checks for every quality characteristic that the requester, a known risk or the test objectives put in focus. Record the added checks in section 1 of the output. Report problems even when no checklist item covers them. |
| Perspective-based reading | Review from one or more stakeholder viewpoints and try to produce the work product each viewpoint would derive from the basis | Always, from the tester perspective; add other perspectives when relevant | Tester: draft acceptance tests from each element, and log every point where you cannot determine a precondition, input or expected result. Developer or designer: try to outline the implementation and log missing decisions. Operator or administrator: look for configuration, monitoring and recovery gaps. End user: check task completion. |
| Scenario-based reviewing | Dry-run the expected usage described by the basis | The basis contains use cases, workflows, step sequences or activity diagrams | Walk every documented path step by step, including alternative and exception paths. Then go beyond the documented scenarios: interruptions, repetition, a different order, concurrent users (practice note). |
| Role-based reviewing | Each reviewer takes a specific user type or organisational role, possibly described as a persona | The basis mentions two or more user types, roles or permission levels | Make one pass per role. Check what each role may see and do, and what it must be prevented from doing. |
| Ad hoc reviewing | Informal reading with little guidance | Only as a final free pass, never alone (practice note) | Read the whole basis once more for anything the structured passes missed. |

Record the techniques you applied in section 1 of the output.

## 3. Defect types and how to tell them apart

Requirements defects that static testing finds easily include inconsistencies, ambiguities, contradictions, omissions, inaccuracies and duplications. Static testing also finds incorrect interface specifications, deviations from standards and gaps in test basis coverage (CTFL 3.1.3). Modelling adds incompleteness, inconsistency, ambiguity, and missing or unnecessary information (CTAL-TA 5.2.1). The distinguishing definitions below are a practice note to keep classification consistent.

| Defect type | Use it when | Do not confuse with |
|---|---|---|
| Ambiguity | A statement allows two or more reasonable readings that lead to different expected results | Omission: nothing is stated at all |
| Omission | Information needed to determine behaviour or an expected result is absent | Ambiguity: something is stated but unclear |
| Contradiction | Two statements prescribe incompatible outcomes for the same situation | Inconsistency: a difference in naming, format or value that may still be compatible |
| Inconsistency | The same concept is named, formatted, valued or bounded differently in different places, or conflicts with a higher-level document or standard | Contradiction |
| Inaccuracy | A statement is wrong or imprecise: a calculation, unit, reference or factual claim | Ambiguity |
| Duplication | The same requirement appears more than once, so the copies can drift apart | |
| Untestable statement | There is no observable or measurable outcome, or the expected result cannot be determined even if the statement is clear | Ambiguity: an untestable statement can be perfectly unambiguous ("the system shall be robust") |
| Unnecessary information | Content outside the item's scope, or design detail that constrains the solution without being a requirement | |
| Interface defect | Mismatched number, type, order or meaning of parameters or data exchanged between parts | Inconsistency inside a single document |
| Deviation from standard | The agreed template, glossary, naming convention or Definition of Ready is not followed | |
| Validation concern | The statement is clear but may not serve the stated user or business value (CTFL 3.1.2; CTFL 1.3, principle 7) | Inaccuracy |

## 4. Review checklist

CTAL-TA 5.2.2 notes that a checklist may be generic, or focused on particular quality characteristics, test objectives or kinds of test basis. It asks you to tailor the checklist to the type of test basis, its risk level or the test condition, to keep it up to date with defects that were previously missed, and not to limit yourself to the listed items. The checklist items below are a practice note, organised around the defect types of CTFL 3.1.3 and CTAL-TA 5.2.1. Check high-risk elements against every item (practice note).

### A. Completeness (omissions)
- [ ] Each input has a defined type, format, unit, allowed range or set, inclusive or exclusive bounds, mandatory/optional status and default value.
- [ ] Each output or result is defined: content, format, destination, and when it is produced.
- [ ] Behaviour for invalid, missing, duplicate, empty and extreme inputs is defined, including error messages or error states.
- [ ] Preconditions, postconditions and the initial state are stated.
- [ ] Every actor, role and permission that is involved is identified.
- [ ] Every status or mode and every allowed or forbidden change between them is stated.
- [ ] Every business rule is complete for all combinations of its conditions.
- [ ] Data lifecycle: it is defined how each entity is created, read, updated and deleted, and by whom.
- [ ] Exception and recovery behaviour is defined: time-outs, interruptions, partial completion, retries (practice note).
- [ ] Non-functional requirements relevant to the item are stated with measurable targets and measurement conditions.
- [ ] All referenced documents, terms and external systems are available and identified.
- [ ] No "TBD", "TBC", "etc.", "and so on" or open placeholders remain.

### B. Clarity (ambiguity)
- [ ] There are no vague or subjective terms. CTAL-TA 1.3.2 names "suitable", "as needed" and "several" as ambiguous terms to avoid in test cases; they make a test basis ambiguous in the same way. Others to flag (practice note): fast, quickly, responsive, seamless, compatible, user-friendly, easy, intuitive, appropriate, adequate, reasonable, normally, typically, flexible, robust, efficient, minimal, maximal, "if possible", "as required", "and/or". A word that can name more than one quality characteristic ("responsive" can mean layout adaptation or response time) is an Ambiguity; see section J.
- [ ] Every comparative has a baseline ("faster than what?").
- [ ] Every quantifier has a scope ("all", "any", "always", "never", "each": of what, and under which conditions?).
- [ ] Pronouns and references point to exactly one thing.
- [ ] Passive voice does not hide who or what performs the action.
- [ ] Domain terms and abbreviations are defined, or are in the glossary, and are used with one meaning.
- [ ] Obligation words are used consistently (for example "must" or "shall" versus "should" or "may"), and their meaning is agreed (practice note).

### C. Consistency (contradiction, inconsistency, duplication)
- [ ] The same term, value, unit, limit and format is used everywhere the concept appears.
- [ ] No two rules give different outcomes for the same situation.
- [ ] The item is consistent with higher-level requirements, designs, interface contracts and applicable standards.
- [ ] Nothing is stated twice in different words.

### D. Correctness (inaccuracy)
- [ ] Calculations, formulas, units, rounding and precision are correct and fully specified.
- [ ] References to other documents, sections, fields and messages are correct.
- [ ] Regulatory or domain claims that you cannot verify are flagged as questions for a subject matter expert, not as defects (practice note).

### E. Testability
- [ ] Each statement has an observable outcome: a state, output, message, record or measurable value.
- [ ] Each expected result can be determined in advance from the basis or another test oracle (see `test-oracles.md`).
- [ ] Each acceptance threshold is measurable, with a unit, a measurement condition and, where relevant, a percentile or time window.
- [ ] The behaviour can be set up and observed in a test environment. Flag needs such as controlling time, clock or randomness, simulating an unavailable external system, or accessing internal results or outgoing messages. List them as test environment and test data needs in the handoff; log a finding only when the test basis lacks information needed to meet them (practice note: controllability and observability of the test object; CTFL 1.4.1 also asks you to assess the testability of the test object).
- [ ] There are no absolute claims that cannot be tested ("never fails", "100 % secure").

### F. Scope and necessity
- [ ] The content stays within the item's scope and does not go beyond the story (CTFL 4.5.3).
- [ ] Solution or design detail appears only where it is a genuine constraint (practice note).
- [ ] Every element contributes to a stated goal.

### G. User stories (CTFL 4.5.1, 4.5.2)
- [ ] The story has a role, a goal and a business value ("so that …"), and the value is credible.
- [ ] The story meets INVEST: Independent, Negotiable, Valuable, Estimable, Small, Testable. See `acceptance-criteria-and-atdd.md`.
- [ ] Acceptance criteria exist, define the scope, and cover positive and negative scenarios.
- [ ] The story meets the team's Definition of Ready, if one is given (CTFL 5.1.3).

### H. Interfaces and designs (when the test basis is a design or interface specification)
- [ ] The number, type, order, units and optionality of parameters match on both sides (CTFL 3.1.3).
- [ ] Error codes and responses are defined for each operation.
- [ ] Design concerns that affect testability are noted, such as missing logging or unobservable intermediate results (practice note).

### I. Validation
- [ ] The item plausibly meets the stated stakeholder need. If the "what" does not serve the "why", raise a validation concern (CTFL 3.1.2).

### J. Users, target environments and interacting systems (when the item has users, runs in more than one environment or exchanges data)
The test analyst's contributions to usability, flexibility and compatibility testing come from CTAL-TA 4.2–4.4; turning them into review checks is a practice note.
- [ ] The target user groups and the context of use are stated: the users, their tasks, the equipment they use, and the physical and social environment (CTAL-TA 4.2).
- [ ] Interaction capability is specified for each target environment: input methods, how content is displayed at different sizes and text settings, and what happens when the user is interrupted or switches to another application (practice note).
- [ ] Accessibility needs of the target groups, and any required compliance level or standard, are stated (CTAL-TA 4.2).
- [ ] The intended target environments are identified: device types, operating system and browser versions, screen sizes and orientations, and whether the item is installed, updated or uninstalled (CTAL-TA 4.3).
- [ ] Every component or system the item exchanges information with is identified, including the ones on the user's side that open, display or fill in its content, with the data exchanged and how it is used (CTAL-TA 4.4).
- [ ] Behaviour under the operating conditions of the target environments is stated with measurable targets: slow or dropped connections, retries after an interruption, response times (practice note).
- [ ] Each quality word a stakeholder uses ("responsive", "fast", "works on every device") is mapped to a quality characteristic and has a measurable target with its measurement conditions (practice note).

## 5. Recording anomalies

Use one entry per anomaly (practice note), written by default as a list item in output section 3, or as one table row per anomaly when the review log is kept in a spreadsheet or review tool, with these fields:
- **ID**: F-n.
- **Location**: the TB ID plus section, line or criterion.
- **Defect type**: one primary type from section 3.
- **Finding**: a short quote (at most one sentence) plus what is wrong. State the competing interpretations for an ambiguity, and what is missing for an omission.
- **Impact on testing**: which test conditions or expected results cannot be determined or are at risk.
- **Severity** (practice note): Blocking, Major or Minor, as defined in SKILL.md step 4. Severity follows the impact on testing, including whether the behaviour can be set up and observed, not only the impact on expected results.
- **Proposed resolution**: a concrete suggested wording or a decision for the author or product owner to make.
- **Status**: "Open". The final status, ownership and actions for each anomaly are decided during communication and analysis, typically in a review meeting (CTFL 3.2.2). Suggested later statuses (practice note): Confirmed defect, Not a defect, Duplicate, Deferred.

Avoid these common errors (practice note):
- Bundling several problems into one finding. Split them, so that each can be resolved and traced on its own.
- Reporting the same root problem once per occurrence. Report it once and list every location.
- Reporting likely implementation defects ("this will probably be slow") instead of defects in the test basis. Turn such concerns into risks or test conditions instead.
- Phrasing findings as criticism of the author. Describe the text, not the person.
