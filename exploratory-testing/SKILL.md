---
name: exploratory-testing
description: Plans and runs exploratory testing the ISTQB way. Writes test charters with a mission, runs time-boxed sessions that record notes on a session sheet, applies error guessing, fault attacks and checklist-based testing, holds a debriefing and turns the findings into defect reports, coverage notes, new test cases and updated checklists. Use when asked to "explore this feature", "write a test charter", "plan exploratory sessions", "session-based testing", "what could go wrong here", "try to break this", "error guessing", "fault attack list", "make a testing checklist", "test with little documentation", or when specifications are thin, time is short, or formal test cases are not enough. For test cases from a defined test basis use test-design.
metadata:
  title: "Exploratory Testing"
  activity: "Test analysis & design"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CTFL v4.0.1; ISTQB CTAL-TA v4.0"
  glossary: "ISTQB Glossary terminology"
  summary: "Writes test charters, runs time-boxed exploratory sessions with notes, and turns findings into defects, coverage notes and new tests."
---
# Exploratory Testing

Plan, run and close out exploratory testing in a controlled way. Exploratory testing is a technique in which tests are designed, executed and evaluated at the same time while the tester learns about the test object [FL-4.4.2]. This skill structures it with test charters, time-boxed sessions, session sheets and a debriefing, supports it with error guessing, fault attacks and checklists, and makes sure that what is learned ends up in defect reports, coverage notes, new tests and better checklists.

Citations in square brackets name the syllabus learning objective or section a statement is based on, for example [FL-4.4.2] or [CTAL-TA 3.4.1]. Statements marked "(practice note)" are practical guidance added beyond the syllabi.

## When to use

- A user asks to explore, probe, "try to break" or "poke at" a feature, build, workflow or release, with or without a specification.
- The specification is thin, missing or out of date, or the time for testing is short [FL-4.4.2].
- Formal techniques (equivalence partitioning, decision tables and so on) have been applied and an experience-based complement is wanted to find what they miss [FL-4.1.1].
- Someone asks for test charters, session-based testing, a debrief, a fault attack list, an error guessing list or a checklist to guide testing [TA-3.4.1, TA-3.4.2].
- A past defect pattern or a new high-severity defect must be turned into targeted tests or a checklist item [FL-4.4.1, FL-4.4.3].
- A set of sessions has been run and the notes must be turned into a debrief, defects and follow-up work.

## When not to use

- The need is to derive traceable test cases with measured coverage from requirements, models or code (equivalence partitioning, boundary values, decision tables, state transitions, statement and branch coverage) → use **test-design**.
- The need is to decide what to test and review the test basis, or to find defects in the requirements themselves → use **test-analysis**.
- The need is to rank product risks to decide where to spend the sessions → use **risk-based-testing** first and bring its risk levels here.
- A failure was found and must be written up for the developers → use **defect-reporting**.
- The need is to choose what to re-run after a change → use **regression-testing**.
- The task is to check AI-generated charters, checklists or notes for invented content → use **ai-testware-review**.

## Inputs

Required: a **test object** (a feature, build, workflow, component or release) and a **time box** or effort budget. Everything else improves the charters; when it is missing, record an assumption and continue (practice note).

| Input | Used in | If missing (practice note) |
|---|---|---|
| Test basis of any kind (requirements, stories, help text, earlier versions, similar products) | Steps 2, 3 | Treat the test object's observable behaviour and domain knowledge as the only guide, and say so |
| Product risks or risk levels | Steps 3, 5 | Infer risks from the factors in Step 2; mark them as assumed |
| Defect history, failure data, support tickets, known weak areas | Steps 2, 4 | Use generic defect categories and label every list item "generic" |
| Number of testers, skills, time available | Step 5 | Plan one tester and one session per high-risk charter |
| Test environment, build, test data, credentials | Steps 5, 6 | Request them; if unavailable, work in design-only mode (Step 1) |
| Constraints: regulations, privacy rules, things the product must never do | Steps 3, 6 | Assume personal and production data must not be used |
| Existing test cases and checklists | Steps 4, 9 | Assume none and avoid duplicating obvious formal tests |

Decide the mode before anything else: **execute mode** when you can operate the test object (run it, call it, open it, read its logs); **design-only mode** when you can only read documents or code. Do not treat these as the same thing, and say which one applies in the Summary.

## Workflow

### 1. Decide that exploratory testing fits and fix the mode

- Confirm the reason for choosing it: few or inadequate specifications, significant time pressure on testing, or the wish to complement more formal techniques [FL-4.4.2]. Experience-based techniques can find defects that black-box and white-box techniques miss, and their effectiveness depends on the skill of the tester [FL-4.1.1].
- Decide the mix: exploratory sessions for open learning, error guessing or fault attacks where defect types are known [FL-4.4.1], checklists where a repeatable check of known aspects is wanted [FL-4.4.3]. Select it against the product risks and the situation, and state why [TA-3.5.1].
- Treat exploratory testing as a complement to formal techniques. Relying on it alone is reasonable mainly where coverage is hard to define, risk is low or the schedule is tight (practice note).
- State the mode (execute or design-only). In design-only mode you produce charters, lists, checklists and a session sheet template, and you never write observations, defects or "findings" that were not made. In execute mode every observation in the output must come from something you did.
- Practice note: your "experience" as an AI agent is generic domain knowledge. Prefer the test object's own defect history; label generic ideas as generic.

### 2. Gather the factors that shape the charters

Collect, from the inputs, what is known under these headings [TA-3.4.1]:

- **Customer and requirement factors**: client requirements, business use cases, quality requirements, user journey maps (how users interact with the system over time).
- **Product factors**: functional flows, principal goals of the product, features, software design, interfaces.
- **Project management factors**: time constraints, purpose of the project, estimated effort, business value.

Add the defect history, recent changes and known fragile areas (practice note). List each as a short fact with its source. Gaps are recorded as assumptions, not filled with invention.

### 3. Write the test charters

Use the template and rules in references/charters-and-session-sheets.md.

- Write one charter per mission. The lightweight mission form is "Explore [target] With [resources] To discover [information]" [TA-3.4.1].
- Treat each charter objective as a high-level test condition; the coverage items are identified and exercised during the session, not in advance [FL-4.4.2].
- Add the supporting information a tester needs: scope and exclusions, entry criteria, constraints, historical information, environment and data, and what the product must never do [TA-3.4.1]. Stay away from step-by-step instructions: more prescriptive charters reduce the room to explore (practice note).
- Size each charter so it fits one time box. Split a charter that cannot be finished in one session; merge ones that overlap.
- Give each charter an ID and a priority taken from the risk level of what it targets (practice note). Trace it to a risk, a test condition or a test basis element where one exists.

### 4. Prepare error guessing lists, fault attacks and checklists

Only where they add value to the charters; use references/error-guessing-and-fault-attacks.md and references/checklists.md.

- **Error guessing**: anticipate errors, defects and failures from how the application worked in the past, the errors developers tend to make and the failures seen in similar applications [FL-4.4.1]. Think in input, output, logic, computation, interface and data errors.
- **Fault attack**: build a list of the errors, defects and failures you consider possible, then design tests that find the defects, expose them or provoke the failures [FL-4.4.1]. Give each item an ID and link it to a charter.
- **Checklist**: write items as questions that can be checked separately and directly and answered yes, no or not applicable, with a priority [FL-4.4.3, TA-3.4.2]. Group them into categories. Leave out items a tool can check automatically, items that are entry or exit criteria, and items that are too general [FL-4.4.3].

### 5. Plan the sessions

- Assign each charter to a session with a fixed time box, a tester (or role) and a start time [FL-4.4.2]. Order the sessions by priority.
- Prepare the environment, the build identifier, synthetic test data and the means of taking notes (session sheet, screen capture, logs). Never use real personal data (practice note).
- Reserve time for the debriefing after each session and a reserve for charters that arise from discoveries (practice note).
- Where there are more charters than testers or time, say which charters are deferred and what risk that leaves. Crowd testing can add many testers with different devices and users, but gives less control and variable report quality, so weigh it before use [TA-3.4.3] (practice note).

### 6. Run each session (execute mode)

- Work inside the time box and keep to the mission. Design, execute and evaluate at the same time: observe, form a hypothesis, try it, compare the result with an oracle, adapt [FL-4.4.2].
- Use the oracles that exist and name the one you used: the specification, a previous version, a comparable product, user expectation, consistency within the product, or a standard (practice note). If no oracle exists for an observation, record it as a question, not a defect.
- Apply formal techniques inside the session where they fit, for example equivalence partitioning or boundary values on an input field, or state transitions on a workflow [FL-4.2.1, FL-4.2.2, FL-4.2.4]. Exploratory testing may incorporate other techniques.
- Record as you go, on the session sheet: steps followed, discoveries, coverage items identified and exercised, questions, ideas for further charters, defects and obstacles [FL-4.4.2]. Steps must be detailed enough to reproduce a failure.
- When a promising area appears, note it as a new charter rather than silently abandoning the mission; when the mission is complete before the time is up, stop or use the remaining time on the highest-priority new charter and record the change.

### 7. Handle findings during and after the session

- For each failure, confirm it can be repeated, capture the evidence, and hand it to defect-reporting with the session sheet reference.
- Separate four kinds of note: defect (an observed deviation against an oracle), question (no oracle), idea (a new charter or test condition), and obstacle (what blocked testing). Do not report a question as a defect.
- Test basis problems found on the way (missing, contradictory or untestable statements) go to test-analysis as test basis defects (practice note).

### 8. Hold the debriefing

The session is usually followed by a debriefing: a discussion between the tester and the stakeholders interested in the results [FL-4.4.2]. Use the agenda in references/charters-and-session-sheets.md. In execute mode record the outcome of each point; in design-only mode prepare the agenda and the questions to ask, and leave the outcomes empty.

- Decide per charter: mission accomplished, partly accomplished, or not started; what to do with the remaining time and with the new charters.
- Re-assess the product risks in the light of what was found (practice note).

### 9. Turn the findings into lasting work products

- **Defects**: list them with IDs and send them to defect-reporting.
- **Coverage notes**: for each charter, the coverage items identified and exercised, and the areas not reached. Exploratory testing has no recognised coverage measure, so report counts and the list of untouched areas, not a percentage (practice note).
- **New test cases**: turn findings and productive paths into test cases or charters for the next cycle; hand test cases that must be repeated to test-design and regression-testing (practice note).
- **Lists and checklists**: add items for new high-severity defects and remove items that stopped finding defects, because developers learn to avoid repeated errors [FL-4.4.3].
- Write the output below. Keep the Summary honest about mode, time spent and what was not covered.

## Output format

```markdown
# Exploratory testing — <test object> (<release or build>)

## Summary
- Mode: execute / design-only; time boxes: <n> planned, <n> run
- Charters: <n> written, <n> run, <n> deferred
- Defects found: <n> (<n> high severity); questions: <n>; new charters raised: <n>
- Coverage: <n> coverage items identified, <n> exercised; areas not reached: <list>
- Status: AI-generated draft; verify with ai-testware-review before use

## 1. Approach and factors
- Reason for exploratory testing: <thin specification / time pressure / complement>
- Factors: customer and requirement: <...>; product: <...>; project management: <...>
- Techniques used: <exploratory sessions / error guessing / fault attacks / checklist>; why: <...>

## 2. Test charters
### CH-1 <title> (priority <high / medium / low>)
- Mission: Explore <target> With <resources> To discover <information>
- Traces to: <risk, test condition or test basis element>
- Time box / tester / start: <...>
- Scope, exclusions, constraints, never-do: <...>

## 3. Error guessing list, fault attacks and checklists
| ID | Anticipated error, defect or failure (or checklist question) | Area | Priority | Linked charter |
|---|---|---|---|---|

## 4. Session log
### S-1 for CH-1
- Environment, build, data: <...>
- Steps and observations: <...>
- Coverage items identified / exercised: <list>
- Defects: <D-IDs>; questions: <Q-IDs>; ideas: <...>; obstacles: <...>
- Mission result: accomplished / partly / not started

## 5. Debriefing outcome
<per session: decisions, risk changes, new charters>

## 6. Findings
| ID | Kind (defect / question / idea / obstacle) | Description | Oracle | Session | Action |
|---|---|---|---|---|---|

## 7. Coverage notes and follow-up
- Coverage by charter: <identified / exercised counts>; not reached: <list>
- New test cases or charters: <list>; checklist and list updates: <list>

## Assumptions & open questions
- **A-1**: <assumption>. Why: <gap>. Affects: <CH or S IDs>
- **Q-1**: <question>. Affects: <...>. Blocking: yes / no
```

In design-only mode, sections 4 to 6 contain only the template and the text "Not run: design-only mode".

## Quality checks before you finish

- [ ] The mode (execute or design-only) is stated, and no observation, defect or result appears that was not actually produced.
- [ ] Every charter has a mission in the form explore, with, to discover; one clear objective; a time box; a priority; and a trace to a risk or test condition.
- [ ] Charters state scope, exclusions, constraints and what the product must never do, without step-by-step scripts.
- [ ] Each session has a session sheet with steps, discoveries, coverage items, questions and defects, and records the oracle used.
- [ ] Defects, questions, ideas and obstacles are kept apart; a finding without an oracle is a question.
- [ ] Error guessing and fault attack items name an anticipated error, defect or failure and are linked to a charter; generic items are labelled generic.
- [ ] Checklist items are questions answerable yes, no or not applicable, are specific, carry a priority and are grouped; none is automatable, an entry or exit criterion, or too general.
- [ ] A debriefing is held or prepared for every session, with decisions on remaining work.
- [ ] Coverage is reported as counts and a list of areas not reached, with no percentage claimed.
- [ ] No real personal data appears in the output; test data is synthetic.
- [ ] The output starts with a Summary and ends with "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Fit and mode | CTFL 4.1, 4.4.2; CTAL-TA 3.5.1 | FL-4.1.1, FL-4.4.2, TA-3.5.1 |
| 2 Charter factors | CTAL-TA 3.4, 3.4.1 | TA-3.4.1 |
| 3 Test charters | CTFL 4.4.2; CTAL-TA 3.4.1 | FL-4.4.2, TA-3.4.1 |
| 4 Error guessing and fault attacks | CTFL 4.4.1 | FL-4.4.1 |
| 4 Checklists | CTFL 4.4.3; CTAL-TA 3.4.2 | FL-4.4.3, TA-3.4.2 |
| 5 Session planning, crowd testing | CTFL 4.4.2; CTAL-TA 3.4 | FL-4.4.2, TA-3.4.3 |
| 6 Running sessions | CTFL 4.2, 4.4.2 | FL-4.2.1, FL-4.2.2, FL-4.2.4, FL-4.4.2 |
| 7 Findings | CTFL 4.4.2 | FL-4.4.2 |
| 8 Debriefing | CTFL 4.4.2 | FL-4.4.2 |
| 9 Lasting work products | CTFL 4.4.3; CTAL-TA 3.4.2 | FL-4.4.3, TA-3.4.2 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **test-design**: derives traceable test cases with measured coverage when a test basis exists; use it for the formal techniques that complement these sessions and for turning productive session paths into test cases.
- **risk-based-testing**: supplies the risk levels that decide which charters are run first and how much time they get.
- **defect-reporting**: turns the failures found in a session into defect reports.
- **test-analysis**: receives the test basis defects and unanswered questions found while exploring.
- **regression-testing**: use it to decide which of the new tests should be kept and re-run after later changes.

## References

| File | Read when |
|---|---|
| references/charters-and-session-sheets.md | Steps 3, 5, 6 and 8: charter template, charter sizing and quality, session sheet, debriefing agenda and session counts. |
| references/error-guessing-and-fault-attacks.md | Step 4: building an error guessing list or fault attack list, with attack ideas per error area. |
| references/checklists.md | Step 4 and Step 9: building, formatting, prioritising and maintaining a checklist for checklist-based testing. |
