---
name: state-transition-testing
description: Models state-dependent behaviour as a state diagram and a state table and derives test sequences from it. Identifies states, events, guard conditions and actions, finds undefined transitions and other defects in the test basis, chooses all states, valid transitions (0-switch), all transitions, N-switch or round-trip coverage with a rationale, derives event sequences with the expected action and resulting state after each step, and reports coverage with numerator and denominator. Use when asked for "state transition tests", "state machine tests", "lifecycle or status workflow tests", "valid and invalid transitions", "state table", "0-switch or 1-switch coverage", "round trip tests", or to check whether a state model is complete. Not for stateless rule combinations (decision-table-testing), ordered limits (boundary-value-analysis) or parameter combinations (combinatorial-testing).
metadata:
  title: "State Transition Testing"
  activity: "Test analysis & design"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CTFL v4.0.1; ISTQB CTAL-TA v4.0"
  glossary: "ISTQB Glossary terminology"
  summary: "Models states, events and guards, finds undefined transitions and derives test sequences for the chosen transition coverage."
---
# State Transition Testing

Model behaviour that depends on the current state, turn the model into a state table that shows every valid and invalid transition, choose a coverage criterion on purpose, and derive event sequences that reach it. Report coverage as coverage items exercised over coverage items identified.

Citations in square brackets, such as [FL-4.2.4], name the learning objective of the syllabus section a statement is based on (FL = CTFL v4.0.1, TA = CTAL-TA v4.0). Statements marked "(practice note)" are practical guidance added beyond the syllabi.

## When to use

- The reaction to an event depends on the current state: lifecycles of entities, status workflows, dialogs, modes of a device, protocols, control logic, session handling [TA-3.2.2].
- A user asks for state transition tests, state machine tests, tests for a status workflow, valid and invalid transition tests, or 0-switch, 1-switch or round-trip coverage.
- A state diagram or state table exists and its completeness or coverage must be checked.
- A specification describes statuses and allowed changes in prose and the model must be built first.

## When not to use

- The same combination of conditions always gives the same outcome, whatever happened before → use **decision-table-testing**.
- Only a numeric limit or threshold matters → use **boundary-value-analysis**. Use it for numeric guard conditions inside this model.
- The question is which parameter combinations to test → use **combinatorial-testing**.
- A whole test basis needs technique selection across several techniques → use **test-design**.

## Inputs

Required: a **test basis** that describes states or statuses and what changes them: a state diagram, a state table, a lifecycle description, requirements, user stories or a protocol specification.

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Existing state model | Step 2 | Build it from the prose; note every inference |
| Initial state and final states | Steps 2, 7 | Assume the state the object has when created; treat a state with no outgoing transition as final only if the test basis says so |
| Expected behaviour on events not allowed in a state | Step 3 | Assume "event rejected, state unchanged" and record a test basis defect |
| Risk level (e.g. from risk-based-testing) and mandated criteria | Step 5 | Assume medium (valid transitions); assume high for safety-related, financial or security behaviour |
| How the state can be observed or set | Steps 7, 8 | Use observable actions and outputs as stand-ins for the state; record it |
| Existing test cases | Step 9 | Design from scratch |
| Ability to execute tests | Step 9 | Assume design only and say so in the Summary |

Never stall on missing information (practice note). Record each gap as an assumption (A-n) with its impact. Raise an open question (Q-n) only when the answer could change a transition, an expected result or a coverage count, and name the assumption it would confirm.

## Workflow

### 1. Fix the scope and confirm the behaviour is stateful

- Name the test object and level. Split the test basis into elements B-1, B-2, … with their source.
- Check that the reaction to an event depends on the current state [TA-3.2.2]. If it does not, use decision-table-testing.
- Expected results come from the test basis only, never from running or reading the implementation (practice note).

### 2. Build or verify the state model

- List states, an initial state, final states if any, events, guard conditions and actions. A state hides internal detail; choose states that make the behaviour understandable to stakeholders [TA-3.2.2].
- Write each transition as `event [guard condition] / action`; guard and action may be omitted when absent or irrelevant. Transitions are treated as instantaneous [FL-4.2.4].
- If the test basis already has a model, check that it shows the behaviour at the level of detail needed, that it contains the test conditions, and adapt it or build a new one where it does not [TA-3.2.2]. Variants such as extended finite state machines, statecharts and UML state machines are acceptable [TA-3.2.2].
- Build the model by rules in `references/state-model-construction.md`. Give states, events and actions IDs (S1, E1, A1) with a legend.

### 3. Build the state table and account for every cell

- A state table is equivalent to the diagram. Rows are states, columns are events together with their guard conditions, and each cell holds the target state and the resulting action, if any. Empty cells are invalid transitions, which the table shows explicitly and the diagram does not [FL-4.2.4].
- Give each guard outcome its own column: the event with the guard true and with the guard false are different columns (practice note).
- For every empty cell, state the expected behaviour (event ignored, rejected with a message, state unchanged, undefined). Where the test basis is silent, record a test basis defect and an assumption; do not guess silently.

### 4. Check the model for defects

- Modelling reveals defects in the specification before any test runs [TA-3.2.2]. Look for: no initial state; unreachable states; non-final states with no way out; two transitions for one state, event and guard with different targets; guards that overlap or leave a gap; transitions the domain obviously needs but the test basis lacks; actions nobody can observe.
- Record each as a test basis defect (D-n) with the effect on the test design; do not fix it silently (practice note).

### 5. Choose the coverage criterion and justify it

| Criterion | Coverage items | Coverage = |
|---|---|---|
| All states | the states | states exercised ÷ all states [FL-4.2.4] |
| Valid transitions (0-switch) | single valid transitions | valid transitions exercised ÷ all valid transitions [FL-4.2.4] |
| All transitions | every transition shown in the state table, valid and invalid | valid transitions exercised plus invalid transitions attempted ÷ all cells of the table [FL-4.2.4] |
| N-switch | valid sequences of N+1 consecutive transitions; a 1-switch is an incoming and an outgoing transition at one state | N-switches exercised ÷ all N-switches [TA-3.2.2] |
| Round trip | loops whose start and end state are the same and in which no other state occurs twice | round trips exercised ÷ all round trips [TA-3.2.2] |

- All states is weaker than valid transitions. Valid transitions is the most widely used. Full valid transitions coverage guarantees full all states coverage; full all transitions coverage guarantees both and should be the minimum for mission- and safety-critical software [FL-4.2.4].
- 0-switch and 1-switch are common in practice. Require 2-switch or higher only where unexpected event sequences are a high risk, because the number of N-switches may grow exponentially with N [TA-3.2.2].
- Practice note: medium risk, valid transitions; high risk, all transitions plus 1-switch or round trips; low risk, all states or valid transitions. Follow any criterion a standard or contract mandates.
- Whichever criterion you choose, test each invalid transition that the test basis explicitly forbids, and report it as part of all transitions coverage (practice note).

### 6. List the coverage items

- Number every coverage item of the chosen criterion in a table: states, valid transitions (T-n), invalid cells, 1-switches (pairs of transitions) or round trips. Counting rules are in `references/coverage-criteria-and-sequences.md`.
- Never leave coverage items implicit. Show the total for each criterion you report.

### 7. Derive the test sequences

- A test case is a sequence of events from a stated start state, with the resulting state changes and actions; one test case usually covers several transitions [FL-4.2.4].
- Cover the valid transitions with as few and as short sequences as you can; extend a sequence to the next uncovered transition by the shortest valid path. Procedure and a worked example are in `references/coverage-criteria-and-sequences.md`.
- Test only one invalid transition in a test case, to avoid defect masking, where one defect hides another [FL-4.2.4]. Reach the source state by valid transitions, attempt the invalid event, check the specified rejection and stop.
- For a guard on a numeric value, choose data on both sides of its threshold with boundary-value-analysis [FL-4.2.2].
- State the preconditions needed to place the test object in the start state, and the data that satisfies or violates each guard. Use synthetic data.

### 8. Determine the expected results

- For every step give the event with its data, the expected action and the expected resulting state. For an invalid event, give the specified rejection behaviour and that the state does not change.
- Name the oracle (B-n or model element) for each expected result and tag unspecified ones "ASSUMED (A-n)".
- If the state is not directly visible, say how you will observe it (an output, a status field, the set of events accepted next). If it cannot be observed at all, record that as a test basis defect (practice note).

### 9. Measure coverage, trace it and, where possible, execute

- Show numerator and denominator for each criterion, trace each coverage item to the test cases that exercise it, and list uncovered items with reasons.
- If you can execute tests, run the sequences and compare each step with the expected state and action. On a mismatch, check the oracle first, then hand the failure to **defect-reporting** with the sequence up to the failing step. If you can only design, state "designed, not executed".

## Output format

```markdown
# State transition testing — <test object> (<test level>)

## Summary
- Test basis: <B-IDs, source, version>
- Model: <n> states, <n> events (<n> columns with guards), <n> valid transitions, <n> invalid cells
- Criterion: <name(s)> — reason: <risk level, standard>
- Test cases: <n> (<n> sequences, <n> single invalid-transition tests)
- Coverage, per criterion: <exercised>/<identified> = <%>
- Test basis defects: <n>; assumptions: <n>; open questions: <n> (<n> blocking)
- Execution status: designed only / executed (<n> passed, <n> failed, <n> not run)

## 1. Model
Legend: S1 = ..., E1 = ..., A1 = ...
Transitions: `S1 --E1 [guard] / A1--> S2` (one per line)

## 2. State table
| State \ Event | E1 | E2 | E3 |
|---|---|---|---|
| S1 (initial) | S2 / A1 | | |

## 3. Coverage items
| ID | Coverage item | Kind (state, valid, invalid, N-switch, round trip) |
|---|---|---|

## 4. Test cases
### TC-1 <title that states the objective>
- Covers: <coverage items> · priority <high / medium / low>
- Start state and preconditions: ...
- Steps:

| Step | Event (data) | Expected action | Expected state |
|---|---|---|---|
| 1 | E1 (...) | A1 | S2 |

## 5. Coverage achieved
| Criterion | Exercised / identified | Coverage | Not covered (reason) |
|---|---|---|---|

Coverage item → test cases:
- T-1: TC-1

## 6. Test basis defects found
- D-1 (B-n): <missing transition, undefined invalid event, overlapping guards>. Effect on the tests: ...

## Assumptions & open questions
- **A-1**: <assumption>. Why: <gap>. Affects: TC-... Blocking: no
- **Q-1** (confirms A-1): <question>. Affects: ... Blocking: yes / no
```

Show the state table with states as rows and events as columns. For a sparse table with many events, a compact form (one row per state: valid transitions and invalid events) is acceptable if every state-event cell is still accounted for; say which form you use.

## Quality checks before you finish

- [ ] The initial state is stated, every state-event cell of the state table is accounted for, and empty cells are called invalid transitions.
- [ ] Each guard outcome has its own column; guards neither overlap nor leave gaps, or the gap is recorded as a defect.
- [ ] The coverage criterion is named with a reason, and coverage items are listed with IDs and totals.
- [ ] No test case attempts more than one invalid transition, and each invalid transition test reaches its source state by valid transitions.
- [ ] Every step names the event, expected action and expected resulting state; every invalid step states that the state does not change (or what the test basis says).
- [ ] No claim of coverage relies on an implication the syllabus does not state; the stated ones are: valid transitions imply all states, and all transitions imply both.
- [ ] Coverage is numerator/denominator; uncovered items have reasons.
- [ ] Unspecified behaviours are test basis defects with assumptions; the Summary states the execution status; no real personal data appears.

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Scope and stateful behaviour | CTAL-TA 3.2.2 | TA-3.2.2 |
| 2 State model | CTFL 4.2.4; CTAL-TA 3.2.2 | FL-4.2.4, TA-3.2.2 |
| 3 State table, invalid transitions | CTFL 4.2.4 | FL-4.2.4 |
| 4 Model defects | CTAL-TA 3.2.2 | TA-3.2.2 |
| 5 Criterion choice (all states, valid, all transitions) | CTFL 4.2.4 | FL-4.2.4 |
| 5 Criterion choice (N-switch, round trip) | CTAL-TA 3.2.2 | TA-3.2.2 |
| 6 Coverage items | CTFL 4.2.4; CTAL-TA 3.2.2 | FL-4.2.4, TA-3.2.2 |
| 7 Test sequences, one invalid transition per test | CTFL 4.2.4; CTFL 4.2.2 | FL-4.2.4, FL-4.2.2 |
| 8 Expected results | CTFL 4.2.4 | FL-4.2.4 |
| 9 Coverage measurement | CTFL 4.2.4; CTAL-TA 3.2.2 | FL-4.2.4, TA-3.2.2 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **test-design**: use it to select techniques for a whole test basis; it calls on state transition testing for state-dependent behaviour.
- **boundary-value-analysis**: use it for numeric guard conditions in the model.
- **decision-table-testing**: use it for the rule logic inside a guard or for stateless rules.
- **risk-based-testing**: supplies the risk level that sets the coverage criterion.
- **defect-reporting**: use it for failures found while running the sequences.

## References

| File | Read when |
|---|---|
| references/state-model-construction.md | Steps 2–4: finding states, events, guards and actions in prose, building the state table, listing undefined transitions and model defects. |
| references/coverage-criteria-and-sequences.md | Steps 5–7: counting coverage items per criterion, deriving short test sequences, a worked example with counts and sequences. |
