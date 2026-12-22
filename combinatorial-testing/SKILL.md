---
name: combinatorial-testing
description: Designs a small set of test cases that covers interactions between parameter values. Identifies parameters and values (reducing values with equivalence partitioning), records constraints and invalid combinations, chooses Each Choice, base choice or pairwise coverage with a rationale, builds and verifies a covering set, adds risk-driven combinations and reports coverage over feasible coverage items. Works for configuration parameters and input values. Use when asked for "pairwise testing", "combinatorial tests", "all-pairs", "test matrix", "configuration or compatibility combinations", "too many combinations to test", "base choice coverage", "classification tree", or to check whether a matrix covers all pairs. Not for rules that fix an outcome per combination (decision-table-testing), single ordered limits (boundary-value-analysis) or event sequences (state-transition-testing).
metadata:
  title: "Combinatorial Testing"
  activity: "Test analysis & design"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CTAL-TA v4.0; ISTQB CTFL v4.0.1"
  glossary: "ISTQB Glossary terminology"
  summary: "Cuts too many parameter combinations to a small verified set that covers each value or every pair, plus risk-driven additions."
---
# Combinatorial Testing

Cover the interactions between parameter values with far fewer test cases than all combinations. Model parameters and values, record constraints, pick a coverage criterion on purpose, build and verify a covering set, add the combinations that risk calls for, and report coverage as items covered over feasible items.

Citations in square brackets, such as [TA-3.1.2], name the learning objective of the syllabus section a statement is based on (TA = CTAL-TA v4.0, FL = CTFL v4.0.1). Statements marked "(practice note)" are practical guidance added beyond the syllabi.

## When to use

- A feature has several parameters (settings, options, platforms, browsers, locales, input fields) and failures could come from particular combinations of their values [TA-3.1.2].
- A user asks for pairwise or all-pairs tests, a test matrix, a compatibility or configuration matrix, or a way to cut "too many combinations".
- An existing matrix must be checked for missing pairs, impossible combinations or redundancy.
- Combinations of input data values for one function must be sampled systematically instead of at random.

## When not to use

- The specification states what each combination of conditions must do (business rules) → use **decision-table-testing**; there the combinations come from the rules, not from sampling.
- The problem is one ordered value and its limits → use **boundary-value-analysis**, which also provides the boundary values to use as parameter values here.
- Behaviour depends on history or event order → use **state-transition-testing**.
- The need is to select among several techniques for a whole test basis → use **test-design**.

## Inputs

Required: a **test basis** that names the parameters and their possible values: a specification, configuration list, supported-platform list, input field definitions or an API schema.

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Parameter values and their meaning | Step 2 | Derive values from the test basis; for a free-form value use equivalence partitions |
| Constraints and impossible combinations | Step 3 | Assume none, ask, and record the risk of generating unusable tests |
| Importance of values (defaults, most used) | Step 4 | Use the specified default or the most common value as base value |
| Risk level or known problem combinations | Steps 4, 7 | Assume medium (pairwise); assume high where a wrong combination causes loss, harm or non-compliance |
| Expected result per combination | Step 8 | Use the general oracle of the feature (it works, or the specified outcome), and say so |
| Existing test matrix | Step 9 | Design from scratch |
| Ability to execute tests, or to run code | Steps 6, 9 | Assume design by hand and say so; hand verification then needs extra care |

Never stall on missing information (practice note). Record each gap as an assumption (A-n) with its impact. Raise an open question (Q-n) only when the answer could change a value, a constraint, a criterion or an expected result, and name the assumption it would confirm.

## Workflow

### 1. Fix the scope and the approach

- Name the test object and level. Split the test basis into elements B-1, B-2, … with their sources.
- Pick the approach. Combinations of **configuration parameters**: each configuration can be exercised by the same test case. Combinations of **input data values**: each combination becomes part of a complete test case [TA-3.1.2].
- Confirm that interaction failures are plausible. Most failures need one parameter value or the interaction of few parameters, and a limited study cited by the syllabus attributes about 97% of failures to one or two interacting conditions [TA-3.1.2]. This is the reason for pairwise testing.

### 2. Identify the parameters and their values

- List every parameter (P1, P2, …) with its source. Do not add a parameter that cannot influence the result.
- For parameters with many values, apply equivalence partitioning first and use one representative value per valid partition [FL-4.2.1, TA-3.1.2]. Add boundary values only for parameters where a boundary matters (see boundary-value-analysis) (practice note).
- A classification tree or a feature model helps to record parameters and values [TA-3.1.2]. Use the text form in `references/parameters-values-and-constraints.md`.
- Keep invalid values out of the combinations. Test each invalid value separately, one per test case, with all other parameters valid (practice note).
- Give each value an ID (P1.1, P1.2, …) and mark one as the base value if you may use base choice.

### 3. Record constraints and special combinations

- Constraints between parameter-value pairs, impossible or invalid combinations, and combinations known to be problematic all change the final test set [TA-3.1.2]. List each with its source (B-n) and the reason.
- Express each constraint as a forbidden combination or an implication, in the notation of the reference file. Check that the constraints do not leave any value without a feasible partner; a value that can never occur is a test basis defect (practice note).
- Mark the combinations that must be tested whatever the criterion says (must-include).

### 4. Choose the coverage criterion and justify it

| Criterion | Coverage items | Test cases needed |
|---|---|---|
| Each Choice | every parameter-value pair at least once; ignores combinations [FL-4.2.1] | at least the largest number of values of one parameter |
| Base choice | the base combination, then for each parameter the base combination with that parameter's base value replaced by each non-base value [TA-3.1.2] | 1 + Σ(nᵢ − 1) (derived) |
| Pairwise | pairs of parameter-value pairs for any two parameters [TA-3.1.2] | at least the product of the two largest nᵢ; finding the minimum is generally hard [TA-3.1.2] |
| Stronger (n-wise, all combinations) | tuples of n parameters; the full product | larger; see the reference |

- Weigh coverage strength against effort. Practice note: pairwise as the default for interaction risk; Each Choice for low risk or independent parameters; base choice where some values clearly matter more and failure localisation matters; 3-wise or all combinations for high risk or a small parameter space. Follow any criterion that a standard or contract mandates. Other criteria exist, such as diff-pair-t and n-wise [TA-3.1.2].
- Compute the size of the space: all combinations = product of the nᵢ. Record it, the number of coverage items for the chosen criterion, and the expected number of test cases.

### 5. Enumerate the coverage items

- List the coverage items of the chosen criterion: parameter-value pairs for Each Choice, base items for base choice, value pairs for pairwise. For pairwise, a count per parameter pair plus a machine or hand check of coverage is enough; do not hand-write thousands of pairs.
- Remove the items that constraints make infeasible, and keep a list of them with the constraint that forbids each. Coverage is measured against the feasible items.
- Pairwise count = Σ over pairs of parameters (nᵢ × nⱼ), minus infeasible pairs (derived from the definition).

### 6. Build the covering set

- Start with must-include combinations; mark the items they cover.
- Add test cases until every feasible item is covered, taking at each step the combination that covers the most uncovered items and satisfies the constraints. Procedures for each criterion, with a worked example, are in `references/coverage-criteria-and-construction.md`.
- A tool may generate the set. Then check the result against your coverage items yourself, and check that the model shows all test conditions that matter, because a generator tests only what the model contains (practice note; see [TA-3.5.2] on the risks of automating test design). If you can execute code, verify by program: recompute which items the final set covers.
- Finding a minimal set is generally difficult [TA-3.1.2]; accept a near-minimal set and say so (practice note).

### 7. Add risk-driven combinations

- Add by hand the combinations known to be problematic and the combinations the risk analysis asks for [TA-3.1.2]: a higher-strength subset (for example 3-wise for the three riskiest parameters), the configurations that most users have, and combinations behind earlier defects.
- Add the separate negative tests for invalid values from Step 2.
- Mark each added test case with its origin (generated, must-include, risk-driven) so the reduction can be explained.

### 8. Fix concrete values and expected results

- Configuration approach: write the functional test case once, list the configurations it runs on, and state that the expected result is the same on each unless the test basis says otherwise.
- Input-value approach: write each combination as a complete test case with concrete data (synthetic), preconditions and expected result. Name the oracle (B-n) for every expected result.
- Where no cost-effective oracle gives a result per combination, use a property that must hold (for example "no error and a result within the permitted range") and say that this is weaker than an exact result (practice note).
- Tag unspecified results "ASSUMED (A-n)".

### 9. Measure coverage, trace it and, where possible, execute

- Coverage = feasible coverage items covered ÷ feasible coverage items identified. Show numerator, denominator, the criterion and the excluded infeasible items [TA-3.1.2] (practice note: the general coverage definition applied to these items).
- Trace each item to the test cases that cover it, or give the pair-by-pair check. Report added test cases separately from the generated set.
- If you can execute tests and a combination fails, isolate the cause (practice note): a failing value pair is a candidate if it appears in the failing test case and in no passing one. Re-run with single values changed to confirm, and hand the result to **defect-reporting**.
- If you can only design, state "designed, not executed".

## Output format

```markdown
# Combinatorial testing — <test object> (<test level>)

## Summary
- Test basis: <B-IDs, source, version>; approach: configuration parameters / input data values
- Parameters: <n>; values: <n>; all combinations: <n>; feasible: <n>
- Criterion: <Each Choice / base choice / pairwise / ...> — reason: <risk, defect type, mandate>
- Coverage items: <n> (<n> infeasible excluded); test cases: <n> (<n> generated, <n> must-include or risk-driven, <n> negative)
- Coverage: <covered>/<feasible> = <%>
- Test basis defects: <n>; assumptions: <n>; open questions: <n> (<n> blocking)
- Execution status: designed only / executed (<n> passed, <n> failed, <n> not run)

## 1. Parameters and values
| ID | Parameter | Values (ID: value, partition) | Base value | Source |
|---|---|---|---|---|

## 2. Constraints and special combinations
| ID | Constraint or combination | Kind (forbidden, implication, must-include) | Source |
|---|---|---|---|

## 3. Coverage items
Criterion, counts per parameter pair, list of infeasible items with the constraint that excludes each.

## 4. Test cases
| Test case | P1 | P2 | P3 | Origin | Expected result (oracle) |
|---|---|---|---|---|---|
| TC-1 | P1.2 | P2.1 | P3.2 | generated | ... (B-n) |

## 5. Coverage achieved
| Criterion | Covered / feasible | Coverage | Not covered (reason) |
|---|---|---|---|

Check method: <hand matrix / program / tool report>

## 6. Test basis defects found
- D-1 (B-n): <missing constraint, value that can never occur, unspecified result>. Effect on the tests: ...

## Assumptions & open questions
- **A-1**: <assumption>. Why: <gap>. Affects: TC-... Blocking: no
- **Q-1** (confirms A-1): <question>. Affects: ... Blocking: yes / no
```

Show the covering set in one table with one row per test case and one column per parameter, using value IDs, with a legend for the IDs.

## Quality checks before you finish

- [ ] Each parameter can influence the result, each value comes from the test basis or from a stated partition, and invalid values are kept out of the combinations.
- [ ] Every constraint, impossible combination and must-include combination is listed with its source.
- [ ] The criterion is named with a reason, and the number of all combinations, coverage items and test cases is stated.
- [ ] Coverage is numerator/denominator over feasible items; infeasible items are listed with the constraint that excludes them.
- [ ] No test case violates a constraint; no invalid value is combined with another invalid value.
- [ ] Coverage was checked independently of the way the set was built (matrix, program or tool report), not assumed.
- [ ] Risk-driven additions are marked with their origin.
- [ ] Every expected result names an oracle or states the weaker property used; assumed results are tagged.
- [ ] The Summary states the execution status; no real personal data appears.

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Scope and approach | CTAL-TA 3.1.2 | TA-3.1.2 |
| 2 Parameters and values | CTAL-TA 3.1.2; CTFL 4.2.1 | TA-3.1.2, FL-4.2.1 |
| 3 Constraints and special combinations | CTAL-TA 3.1.2 | TA-3.1.2 |
| 4 Choice of criterion | CTAL-TA 3.1.2; CTFL 4.2.1 | TA-3.1.2, FL-4.2.1 |
| 5 Coverage items | CTAL-TA 3.1.2 | TA-3.1.2 |
| 6 Covering set, tools | CTAL-TA 3.1.2, 3.5.2 | TA-3.1.2, TA-3.5.2 |
| 7 Risk-driven combinations | CTAL-TA 3.1.2 | TA-3.1.2 |
| 8 Concrete values and expected results | CTAL-TA 3.1.2 | TA-3.1.2 |
| 9 Coverage and execution | CTAL-TA 3.1.2 | TA-3.1.2 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **test-design**: use it to select techniques for a whole test basis; it calls on combinatorial testing for interacting parameters.
- **boundary-value-analysis**: use it to reduce a parameter's values to partition representatives and boundary values before combining.
- **decision-table-testing**: use it when rules define the outcome per combination of conditions.
- **risk-based-testing**: supplies the risk levels that set the criterion strength and the risk-driven additions.

## References

| File | Read when |
|---|---|
| references/parameters-values-and-constraints.md | Steps 2–3: reducing values, writing a classification tree in text, notation for constraints and handling invalid values. |
| references/coverage-criteria-and-construction.md | Steps 4–9: counting formulas, building Each Choice, base choice and pairwise sets by hand, stronger criteria, verification and a worked example with a constraint. |
