---
name: decision-table-testing
description: Models rule-based requirements as a decision table and derives tests from it. Identifies conditions, condition values and actions, builds the full table, removes infeasible rules, exposes missing and contradictory rules in the test basis, optionally minimises (collapses) the table and checks it with the checksum, derives one test case per feasible column and reports decision table coverage. Use when asked for a "decision table", "business rule tests", "rule combinations", "which combinations of conditions", "collapsed or minimised table", "eligibility, pricing or validation rule tests", "missing or conflicting rules", or to check that a rule set is complete and consistent. Not for ordered thresholds on one value (boundary-value-analysis), event sequences or modes (state-transition-testing) or free parameter combinations without rules (combinatorial-testing).
metadata:
  title: "Decision Table Testing"
  activity: "Test analysis & design"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CTFL v4.0.1; ISTQB CTAL-TA v4.0"
  glossary: "ISTQB Glossary terminology"
  summary: "Turns business rules into a decision table, spots missing or conflicting rules and derives one test per feasible column."
---
# Decision Table Testing

Model how combinations of conditions lead to actions, find the gaps and contradictions in the rules, and derive one test case for every feasible rule. Build the full table first, minimise it only when the risk level allows, and report coverage as feasible columns exercised over feasible columns identified.

Citations in square brackets, such as [FL-4.2.3], name the learning objective of the syllabus section a statement is based on (FL = CTFL v4.0.1, TA = CTAL-TA v4.0). Statements marked "(practice note)" are practical guidance added beyond the syllabi.

## When to use

- A requirement, policy or specification says what happens for different combinations of conditions: eligibility, pricing and discount rules, validation logic, access rules, routing or approval rules.
- A user asks for a decision table, rule-based tests, "all combinations of these conditions", a collapsed or minimised table, or tests for business rules.
- A rule set must be checked for missing, overlapping or contradictory rules before or while tests are designed.
- An existing decision table exists in the test basis and tests must be derived from it or its coverage measured.

## When not to use

- The outcome depends on one ordered value crossing a limit → use **boundary-value-analysis**. Use this skill when that threshold is only one condition among several, and cover the threshold's boundaries with the other skill.
- The outcome depends on history, mode or the order of events → use **state-transition-testing**.
- Parameters or options interact but no rules say what each combination does (configuration, compatibility) → use **combinatorial-testing**.
- The need is to choose between techniques for a whole test basis → use **test-design**.

## Inputs

Required: a **test basis** that states rules, as requirements, policies, user stories with acceptance criteria, business rule tables, flow charts or an existing decision table.

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Existing decision table or rule list | Step 3 | Build the table from the prose rules |
| Which combinations of conditions can never occur | Step 5 | Treat a combination as infeasible only when the test basis or common sense makes it impossible; record the reason |
| Risk level of the rule set (e.g. from risk-based-testing) | Step 6 | Assume medium; assume high where a wrong rule causes financial loss, harm or legal non-compliance |
| Required coverage or exit criteria | Steps 6, 9 | Target 100% of the feasible columns of the table chosen in Step 6 |
| Existing test cases | Step 9 | Design from scratch |
| Ability to execute tests | Step 9 | Assume design only and say so in the Summary |

Never stall on missing information (practice note). Record each gap as an assumption (A-n) with its impact. Raise an open question (Q-n) only when the answer could change a rule's action, a test case or a coverage count, and name the assumption it would confirm.

## Workflow

### 1. Fix the scope and number the test basis elements

- Name the test object and level. Split the test basis into rule statements B-1, B-2, … with a pointer to the source. Words such as "if", "unless", "only when", "otherwise" and "except" mark rule statements.
- Confirm the behaviour is rule-based: the same combination of conditions gives the same outcome whatever happened before. If history matters, move to state-transition-testing.
- Expected results come from the test basis only (practice note).

### 2. Identify the conditions, their values and the actions

- Conditions and the resulting actions form the rows of the table [FL-4.2.3]. Give each a short code (C1, A1) and a legend.
- A **limited-entry** table uses Boolean values only. An **extended-entry** table lets some conditions or actions take several values, such as ranges, partitions or discrete values [FL-4.2.3]. Use extended-entry when a condition has more than two meaningful values; each value is a separate rule dimension.
- Turn a numeric condition into partitions (for example below, at or above the threshold). Keep invalid input out of the rules; test it as invalid partitions (practice note).
- Actions are every observable outcome: outputs, messages, state or data changes, rejections. Include "no action" as an outcome of its own where the test basis states it.
- Check that conditions are independent. Two names for one fact, or conditions that restate each other, create phantom rules.

### 3. Build the full decision table

- The full table has one rule (column) for every combination of condition values. The number of rules is the product of the number of values of each condition [TA-3.3.1]: 2ⁿ for n Boolean conditions.
- Enumerate systematically (the first condition changes slowest) and check the column count against the product before going on. If a table already exists in the test basis, analyse it against the same count [TA-3.3.1].
- Use T (satisfied), F (not satisfied), – (irrelevant for the outcome) and N/A (infeasible within a rule) for conditions; X for an action that occurs and blank for one that does not [FL-4.2.3]. Say if you use another notation.

### 4. Fill in the actions and expose gaps and contradictions

- For each rule, set the actions from the test basis and note the B-n that decides them.
- A rule whose action no B-n decides is a **gap**. Two statements that give one combination different actions are a **contradiction**. Decision tables help find both [FL-4.2.3].
- Record each as a test basis defect (D-n). Write the most plausible action tagged "ASSUMED (A-n)", raise a question, and do not silently choose (practice note).
- Patterns to look for are in `references/building-the-table.md` section 4.

### 5. Mark and remove infeasible rules

- A rule is infeasible when its combination of condition values can never occur. Delete such columns or mark them N/A, and give each a one-line reason [FL-4.2.3].
- Record how many rules you removed; the checksum in Step 6 needs it (practice note).
- Review the table with these criteria: consistency, feasibility, completeness and correctness; rules should also not overlap [TA-3.3.1].

### 6. Decide whether to minimise, and verify the result

- If the risk level of the table is high, do not minimise. Use the feasible columns of the full table as the coverage items [TA-3.3.1].
- Otherwise a minimised (collapsed) table may be used, which merges rules whose condition does not affect the outcome. Merge rules that have the same actions, differ in exactly one condition and together cover all of its values; replace that condition by – [TA-3.3.1]. Repeat until nothing more can merge; the result can depend on the order of merging, so look for further merges [TA-3.3.1]. Leave infeasible rules out of merging.
- Never merge a rule whose action is assumed, so that the assumption keeps its own test (practice note).
- Verify with the checksum: score 1 for a rule with no –, and multiply by the number of values of the condition for each –; add the scores. Lower than the original means the table is incomplete; higher means rules overlap or extra rules exist; equal is expected but does not prove equivalence [TA-3.3.1]. See `references/minimisation-and-checksum.md`.

### 7. Identify the coverage items

- The coverage items are the columns of the chosen table that hold feasible combinations of conditions [FL-4.2.3]. Give each an ID (CI-n, one per rule R-n).
- Full table: all feasible columns. Minimised table: its columns. When there are too many rules and you may not minimise, select rules by risk and list every rule left out with the reason (practice note) [FL-4.2.3].

### 8. Derive the test cases

- One test case per coverage item. Set every condition to the value of the rule, and verify every action: those that must occur and those that must not.
- A – stands for at least two values, so choose a concrete value for each – in the test case and state it [TA-3.3.1]. Practice note: choose the value most likely to expose a defect, or vary the choice between test cases.
- Implement each condition as concrete test data and each action as an observable check [TA-3.3.1]. Name the oracle (B-n) for every expected result.
- Put the numeric value of a threshold condition at a value from the boundary-value-analysis result where possible, so one test case serves both coverage items. Name both in the title (practice note).
- Specify test data requirements and use synthetic data. See `references/test-derivation-and-coverage.md`.

### 9. Measure coverage, trace it and, where possible, execute

- Decision table coverage = feasible columns exercised ÷ feasible columns identified [FL-4.2.3, TA-3.3.1]. Show numerator and denominator, the table used (full or minimised) and the excluded rules with reasons.
- Trace each coverage item to its test case and back to the B-n.
- If you can execute tests, run them and compare actual with expected; check the oracle first on a mismatch, then hand the failure to **defect-reporting**. If you can only design, state "designed, not executed".

## Output format

```markdown
# Decision table testing — <test object> (<test level>)

## Summary
- Test basis: <B-IDs, source, version>
- Conditions: <n> (<n> Boolean, <n> multi-valued); actions: <n>
- Full table: <n> rules (product of values); infeasible: <n>; feasible: <n>
- Table used for coverage: full / minimised (<n> columns, checksum <n>) — reason: <risk level>
- Test cases: <n>; coverage: <exercised>/<feasible> = <%>
- Test basis defects: <n> gaps, <n> contradictions; assumptions: <n>; open questions: <n> (<n> blocking)
- Execution status: designed only / executed (<n> passed, <n> failed, <n> not run)

## 1. Test basis elements, conditions and actions
Legend: C1 = ..., A1 = ...

## 2. Decision tables
### Full table
| | R1 | R2 | R3 | R4 |
|---|---|---|---|---|
| C1 | T | T | F | F |
| A1 | X | | | |

Infeasible rules: <rule, reason>
### Minimised table (if used)
<table; checksum calculation compared with the original>

## 3. Test cases
### TC-1 <title that states the objective>
- Covers: CI-1 (R1) · priority <high / medium / low>
- Inputs: C1 = ..., C2 = ... (value chosen for –: ...)
- Expected result: A1 occurs; A2 does not (test oracle: B-n)

## 4. Coverage achieved
| Table | Exercised / feasible | Coverage | Not covered (reason) |
|---|---|---|---|

Coverage item → test case:
- CI-1: TC-1

## 5. Test basis defects found
- D-1 (B-n): <gap or contradiction, rule affected>. Effect on the tests: ...

## Assumptions & open questions
- **A-1**: <assumption>. Why: <gap>. Affects: R..., TC-... Blocking: no
- **Q-1** (confirms A-1): <question>. Affects: ... Blocking: yes / no
```

Keep table cells to codes and values; put descriptions and oracles in lists. A transposed table (one row per rule) is acceptable for many rules or a spreadsheet; say that it is transposed.

## Quality checks before you finish

- [ ] Conditions are independent, every condition has its values listed, and the legend explains each code.
- [ ] The number of rules in the full table equals the product of the number of values of the conditions.
- [ ] Infeasible rules are marked with a reason; no feasible combination is missing and no two rules overlap.
- [ ] Every gap and contradiction is a test basis defect with an assumption or question; none was resolved silently.
- [ ] Minimisation was skipped for a high-risk table; a minimised table merges only rules with identical, non-assumed actions, and its checksum is compared with the original.
- [ ] Each coverage item has exactly one test case (or a stated reason for sharing), each – is replaced by a stated concrete value, and each test case checks actions that must not occur.
- [ ] Coverage is numerator/denominator against feasible columns; excluded rules are listed.
- [ ] Every expected result names its oracle; the Summary states whether tests were executed; no real personal data appears.

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Scope and rule statements | CTFL 4.2.3 | FL-4.2.3 |
| 2 Conditions, values and actions | CTFL 4.2.1, 4.2.3 | FL-4.2.1, FL-4.2.3 |
| 3 Full decision table | CTFL 4.2.3; CTAL-TA 3.3.1 | FL-4.2.3, TA-3.3.1 |
| 4 Gaps and contradictions | CTFL 4.2.3 | FL-4.2.3 |
| 5 Infeasible rules and review | CTFL 4.2.3; CTAL-TA 3.3.1 | FL-4.2.3, TA-3.3.1 |
| 6 Minimisation and checksum | CTFL 4.2.3; CTAL-TA 3.3.1 | FL-4.2.3, TA-3.3.1 |
| 7 Coverage items | CTFL 4.2.3 | FL-4.2.3 |
| 8 Test case derivation | CTAL-TA 3.3.1; CTFL 4.2.2 | TA-3.3.1, FL-4.2.2 |
| 9 Coverage and execution | CTFL 4.2.3; CTAL-TA 3.3.1 | FL-4.2.3, TA-3.3.1 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **test-design**: use it to select techniques for a whole test basis; it calls on decision table testing for rule-based behaviour.
- **boundary-value-analysis**: use it for the numeric thresholds that appear as conditions in the table.
- **state-transition-testing**: use it when the outcome depends on the current state as well as on conditions.
- **combinatorial-testing**: use it when parameters interact but no rules define the outcome per combination.
- **risk-based-testing**: supplies the risk level that decides whether the table may be minimised.

## References

| File | Read when |
|---|---|
| references/building-the-table.md | Steps 2–5: extracting conditions and actions from prose, enumerating the full table, defect patterns, infeasible rules and a worked example. |
| references/minimisation-and-checksum.md | Step 6: merging rules, order effects, the checksum with worked examples, and the review criteria. |
| references/test-derivation-and-coverage.md | Steps 7–9: turning columns into test cases, concrete values for –, extended-entry tables, risk-based selection and coverage reporting. |
