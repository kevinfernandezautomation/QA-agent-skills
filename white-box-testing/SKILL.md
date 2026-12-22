---
name: white-box-testing
description: Selects and applies ISTQB white-box test techniques to source code, pseudo-code or any control flow model, and derives test cases that reach a stated coverage level. Covers statement testing, decision and branch testing, modified condition/decision testing (MC/DC), multiple condition testing and API testing. Chooses the technique from risk, standards, coding style and defect history, measures coverage as exercised items over identified items, explains what a coverage figure does and does not prove, and closes coverage gaps. Use when asked to "write unit tests for this function", "reach 100% branch coverage", "what coverage do we need", "MC/DC for this condition", "why is coverage below target", "structural tests", "white-box test cases" or "test this API", or to review a coverage report.
metadata:
  title: "White-Box Testing"
  activity: "Test analysis & design"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CTAL-TTA v4.0; ISTQB CTFL v4.0.1"
  glossary: "ISTQB Glossary terminology"
  summary: "Picks a white-box technique for the situation, derives tests from the code's control flow, measures coverage and closes the gaps."
---
# White-Box Testing

Derive test cases from the internal structure and processing of a test object, so that a chosen coverage criterion is reached and measured. White-box techniques apply to code and to other structures with a control flow, such as business process flow charts [TTA 2.1]. Inputs are chosen to exercise parts of the structure; expected results always come from a source outside that structure, such as a requirement or design specification [TTA 2.1].

Citations in brackets name the learning objective or syllabus section a statement is based on, for example [TTA-2.3.1] or [CTFL 4.3.2]. Statements marked "(practice note)" are practical guidance added beyond the syllabi.

## When to use

- A user asks for unit or component tests derived from code, pseudo-code or a flow chart, or for tests that reach a stated coverage (statement, branch, decision, MC/DC, multiple condition).
- A user asks which coverage level a component needs, or whether a mandated coverage target is reached.
- A coverage report exists and its uncovered items must be analysed and closed.
- Decisions with several atomic conditions must be tested with a defined rigour (MC/DC or all combinations).
- A test object exposes an application programming interface that should be exercised directly [TTA-2.7.1].

## When not to use

- Tests derived from the specified behaviour (partitions, boundaries, rules, states) → **test-design**; its focused relatives are **boundary-value-analysis**, **decision-table-testing**, **state-transition-testing** and **combinatorial-testing**. Use them together with this skill when both structure and behaviour matter.
- Finding defects in code without running tests (control flow and data flow anomalies, complexity, review checklists) → **static-analysis**.
- Writing tests before the code in a red-green-refactor cycle → **test-driven-development**.
- Coverage that is not code-related, such as neuron coverage in neural networks, is outside this skill [CTFL 4.3] → **ml-model-testing**.
- Reporting a failure that a test revealed → **defect-reporting**.

## Inputs

Required: the code under test (source, pseudo-code or a control flow model). If only a prose description of the logic exists, model the control flow from it and say so.

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Specification, requirement or design for the unit (test oracle) | Step 5 | Derive expected results from the nearest requirement or documented intent; tag them ASSUMED; never from what the code currently does |
| Test level, test objectives | Steps 1–2 | Assume component (unit) testing |
| Risk level or criticality of the test object | Step 2 | Assume medium; assume high where a failure endangers people, money, data protection or legal compliance |
| Standard or contract that mandates a coverage criterion | Step 2 | None mandated |
| Coding style notes and historical defect data | Step 2 | Inspect the code for multi-condition decisions; no defect history assumed |
| Existing tests and a coverage report | Steps 7–8 | Start from zero |
| Ability to run tests and a coverage measuring tool | Step 7 | Design only: trace coverage by hand and label it "designed, not measured" |
| Interface description (for API testing) | Step 6 | Infer it from the code; list the inference |

Never stall on missing information. Record each gap as an assumption (A-n) with its impact and continue; raise a question (Q-n) only where the answer could change a test case, an expected result or the coverage target.

## Workflow

### 1. Fix the test object and how it will be exercised

- List the units in scope with IDs (U-1, U-2, …): function, method, class, module or flow, each with its version and entry and exit points.
- State how tests reach each unit (direct call, through an API, through a caller) and what is observable afterwards: return values, changed state, messages, calls to collaborators.
- Note that white-box testing considers the actual implementation, so it can reveal defects even when the specification is vague or outdated, but it cannot reveal requirements the code never implements [FL-4.3.3].
- Name the black-box or experience-based techniques that will complement the structural tests, so the output does not pass for complete test design [FL-4.1.1].

### 2. Select the technique and coverage level

Choose from the project situation, not from habit [TTA-2.8.1, FL-4.3.3]. Read `references/selection-api-and-gap-closing.md` section 1.

- Apply any coverage criterion a standard or contract mandates, with that document's own definition of the measure.
- Otherwise weigh the factors the syllabus names: the project's test strategy, the coding style (code with no multi-condition decisions makes MC/DC and multiple condition coverage wasteful) and historical defect data about which coverage level paid off [TTA-2.8.1]. Add risk and criticality (practice note).
- Pick per unit, not per project. State the technique, the target (usually 100% of the coverage items), the rationale, and the techniques you rejected with the reason.
- Order of strength: multiple condition is the most demanding, MC/DC needs far fewer tests for the same decision, decision/branch testing treats a decision as a whole, statement testing is the weakest. Branch coverage subsumes statement coverage [CTFL 4.3.2].

### 3. Build the control flow model and list the coverage items

Read `references/coverage-technique-procedures.md` section 1.

- Number the executable statements (S-n), the decisions (D-n), each decision's atomic conditions (C-n) and the decision outcomes. Include loop conditions, case/switch labels (with the implicit default), short-circuit operators and conditional expressions.
- Draw or tabulate the control flow graph. State the node convention (for example one node per basic block) and keep it throughout, because it fixes the branch count [CTFL 4.3.2].
- A branch is a transfer of control between two nodes, unconditional or conditional [CTFL 4.3.2]. Decision outcomes are the true/false outcomes, or the case outcomes, of each decision [TTA 2.3].
- Write the coverage items of the selected technique as a table with IDs; never leave them implicit.

### 4. Derive tests for the selected technique

Follow the procedure in `references/coverage-technique-procedures.md` sections 2–5. The rules:

- **Statement testing** [TTA-2.2.1, FL-4.3.1]: coverage items are executable statements; choose paths until every statement is exercised or an acceptable level is reached.
- **Decision and branch testing** [TTA-2.3.1, FL-4.3.2]: exercise every decision outcome (true and false, every case, loop entered and loop exited). A test case may exercise several outcomes. Code with no decisions still has one branch from entry to exit.
- **MC/DC** [TTA-2.4.1]: for every atomic condition, show that changing only that condition changes the decision outcome. With N independent atomic conditions in a decision, expect at least N+1 and at most 2N tests (practice note). Build the truth table, find the independence pairs, choose the smallest set that covers all pairs.
- **Multiple condition testing** [TTA-2.5.1]: exercise all combinations of atomic condition values per decision, 2^N for N independent atomic conditions; one test case may cover several combinations across decisions, and short-circuit evaluation reduces what can be exercised.
- Where the same variable occurs in several conditions of one decision (coupled conditions), MC/DC independence can be hard or impossible to show [TTA 2.4]. Record the coupling and how you handled it.

### 5. Determine inputs and expected results

- For each coverage item, work backwards through the path predicate: collect the conditions on the control flow path to the item, substitute earlier assignments, and solve for concrete input values. Reaching code at the end of a long path with many decisions can be hard [TTA 2.1].
- If no input can reach an item, treat it as a suspected unreachable-code defect, not a testing gap (see step 8).
- Take each expected result from the test oracle named in the inputs [TTA 2.1]. Never run the code to find out what it returns and write that down as the expected result (practice note).
- Specify test data and, where the unit has dependencies, the stubs, drivers or test doubles needed to steer a branch or observe a result (practice note).

### 6. Add API-level tests when the test object exposes an API

Applies only if an API is in scope. Read `references/selection-api-and-gap-closing.md` section 2.

- API testing exercises the interface directly instead of through a user interface and finds defects tied to that interface [TTA-2.7.1].
- Derive calls from the API description and the code behind it: valid and invalid parameters, call sequences, error responses and effects on state. Combine with the structural coverage from steps 3–4.

### 7. Measure and state coverage

Read `references/coverage-technique-procedures.md` section 6.

- Coverage = coverage items exercised ÷ coverage items identified × 100%, with numerator and denominator always shown [FL-4.3.1, FL-4.3.2].
- Statement coverage divides statements exercised by total statements. Branch coverage divides branches exercised by total branches. Decision coverage divides decision outcomes exercised by total decision outcomes. Multiple condition coverage divides exercised combinations by total combinations [TTA 2.3, 2.5].
- If you can execute tests, run them with a coverage measuring tool and record which test exercised which item. If you cannot, trace each test through the model by hand and label the result "designed, not measured".
- Interpret the figure: 100% of one criterion does not mean the code is defect-free. Exercising a branch does not always reveal a defect, for example one that needs a specific path through the code [CTFL 4.3.2].

### 8. Close the coverage gaps

Read `references/selection-api-and-gap-closing.md` section 3.

- For every uncovered item decide: reachable (derive a new test, return to step 5), unreachable or infeasible (report as a suspected defect or dead code and exclude it with the reason), needs fault injection or a test double (specify it), out of scope by risk (record who accepted it).
- Never round up. List exclusions with reasons.
- Decide whether the criterion is strong enough for the risk. If not, move to the next stronger criterion for that unit (step 2).
- Because white-box tests cannot find omitted behaviour [FL-4.3.3], recommend black-box tests for requirements that the code does not implement.

### 9. Finish and hand off

Check the trace test basis → unit → coverage item → test case in both directions. Produce the output below. Failed tests go to **defect-reporting** with the test case, the coverage item and the oracle.

## Output format

One Markdown document per test object, in this order.

```markdown
# White-box test design — <test object> (<test level>)

## Summary
- Units: <n>; technique per unit: <technique and target>
- Test cases: <n>; execution status: executed with coverage tool | designed, not measured
- Coverage: <technique> — <exercised>/<identified> = <%> per unit
- Uncovered items: <n> (<n> reachable, <n> suspected dead code, <n> accepted by risk)
- Defects and anomalies found in the code or specification: <n>
- Status: draft; expected results verified against the oracle, not against the code

## 1. Test object and control flow model
| Unit | Description | Entry and exit points | Node convention |
|---|---|---|---|
| U-1 | ... | ... | ... |

Statements, decisions and atomic conditions (S-n, D-n, C-n), with the control flow graph or an equivalent edge list.

## 2. Technique selection
- U-1: <technique> — target <n>% — Why: <standard, strategy, coding style, defect history, risk> — Not used: <technique> (<reason>)

## 3. Coverage items
| ID | Item (statement, outcome, branch, condition pair, combination) | Unit | Source line |
|---|---|---|---|

## 4. Test cases
### TC-1 <objective: items to exercise>
- Traces: U-1 · <technique>: CI-1, CI-2 · priority <high | medium | low>
- Inputs and preconditions: ...
- Path or outcomes expected to be taken: ...
- Expected result: ... (oracle: <requirement or design reference>)

## 5. Coverage achieved
| Unit | Technique | Exercised / identified | Coverage | Not covered (item, reason, decision) |
|---|---|---|---|---|

Item → test cases: CI-1: TC-1, TC-3

## 6. Observations
- O-1 (U-n): <suspected dead code, coupled conditions, specification gap>. Effect: ...

## Assumptions & open questions
- **A-1**: <assumption>. Why: <gap>. Affects: TC-... Blocking: no
- **Q-1** (confirms A-1): <question>. Affects: TC-... Blocking: yes | no
```

## Quality checks before you finish

- [ ] Every unit has a named technique, a target and a rationale that refers to the project situation.
- [ ] The node convention is stated and every denominator follows from it.
- [ ] Every coverage item has an ID and at least one test case that exercises it, or a reason why not.
- [ ] Coverage is shown as numerator/denominator and is labelled measured or designed.
- [ ] For MC/DC, every atomic condition has an independence pair in the test set, and the number of tests is between N+1 and 2N for N independent conditions.
- [ ] For multiple condition testing, the combinations listed equal 2^N per decision, minus those removed by short-circuit evaluation, with the evaluation order stated.
- [ ] Every expected result names its oracle and none was taken from the code's own behaviour.
- [ ] Unreachable items are reported as observations, not hidden or counted as covered.
- [ ] The summary says what the coverage figure does not show, and names the black-box tests still needed.
- [ ] After the title, the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Test object, white-box versus other families | CTFL 4.1, 4.3; CTAL-TTA 2.1 | FL-4.1.1, FL-4.3.3 |
| 2 Technique selection | CTAL-TTA 2.8.1 | TTA-2.8.1 |
| 3 Control flow model, branches | CTFL 4.3.2; CTAL-TTA 2.1 | FL-4.3.2 |
| 4 Statement testing | CTAL-TTA 2.2; CTFL 4.3.1 | TTA-2.2.1, FL-4.3.1 |
| 4 Decision and branch testing | CTAL-TTA 2.3; CTFL 4.3.2 | TTA-2.3.1, FL-4.3.2 |
| 4 Modified condition/decision testing | CTAL-TTA 2.4 | TTA-2.4.1 |
| 4 Multiple condition testing | CTAL-TTA 2.5 | TTA-2.5.1 |
| 5 Inputs and expected results | CTAL-TTA 2.1 | TTA-2.2.1, TTA-2.3.1, TTA-2.4.1, TTA-2.5.1 |
| 6 API testing | CTAL-TTA 2.7 | TTA-2.7.1 |
| 7 Coverage measurement and interpretation | CTFL 4.3.1, 4.3.2; CTAL-TTA 2.3, 2.5 | FL-4.3.1, FL-4.3.2 |
| 8 Gap closing and value of white-box testing | CTFL 4.3.3; CTAL-TTA 2.8.1 | FL-4.3.3, TTA-2.8.1 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **test-design**: behaviour-based and experience-based techniques that complement structural tests; use it for the requirements the code does not implement.
- **static-analysis**: finds control flow anomalies and unreachable code without running tests; use it when step 8 suspects dead code.
- **test-driven-development**: use it when tests are written before the code instead of derived from it.
- **risk-based-testing**: supplies risk levels that set the coverage target in step 2.
- **defect-reporting**: use it for failures revealed by these tests.

## References

| File | Read when |
|---|---|
| references/coverage-technique-procedures.md | Steps 3–5 and 7: control flow model, statement, decision, MC/DC and multiple condition procedures with a worked example, coverage formulas. |
| references/selection-api-and-gap-closing.md | Steps 2, 6 and 8: technique selection factors, API testing, classification and closing of uncovered items. |
