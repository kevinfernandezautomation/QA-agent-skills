---
name: boundary-value-analysis
description: Applies equivalence partitioning and boundary value analysis (BVA) to ordered data such as input fields, ranges, thresholds, lengths, quantities, dates, times and output limits. Identifies valid and invalid partitions, fixes the step between neighbouring values, lists every boundary value, applies 2-value or 3-value BVA exactly as the ISTQB syllabus defines them, derives a minimal set of test cases with expected results, and reports coverage as exercised over identified coverage items. Use when asked for "boundary values", "edge cases", "min and max tests", "off-by-one tests", "equivalence classes", "valid and invalid ranges", "2-value or 3-value BVA", "limit tests", or to check whether existing tests hit the right limits. Not for combinations of rules, sequences of events or parameter combinations, which have their own skills.
metadata:
  title: "Boundary Value Analysis"
  activity: "Test analysis & design"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CTFL v4.0.1; ISTQB CTAL-TA v4.0"
  glossary: "ISTQB Glossary terminology"
  summary: "Finds the partitions and boundaries of ordered data and derives minimal 2-value or 3-value boundary tests with stated coverage."
---
# Boundary Value Analysis

Turn ordered data (a range, threshold, length, quantity, date or output limit) into a small set of boundary test cases. Partition the data, find every boundary value, apply 2-value or 3-value BVA exactly as the ISTQB syllabus defines it, give each test case an expected result from the test basis, and report the coverage reached.

Citations in square brackets, such as [FL-4.2.2], name the learning objective of the syllabus section a statement is based on (FL = CTFL v4.0.1, TA = CTAL-TA v4.0). Statements marked "(practice note)" are practical guidance added beyond the syllabi.

## When to use

- A requirement, field specification, API schema, business rule or code states limits, ranges, thresholds, sizes, lengths, dates or times, and tests for them are needed.
- A user asks for boundary values, edge cases, minimum and maximum tests, off-by-one tests, equivalence classes or valid and invalid ranges.
- Existing tests must be checked for wrong, missing or redundant boundary values.
- An output (a total, a grade, a rate band, a message threshold) changes at defined values and the inputs that reach each side must be found.

## When not to use

- The outcome depends on a combination of conditions (eligibility, pricing or validation rules) → use **decision-table-testing**. Use this skill only for the numeric thresholds inside such rules.
- The outcome depends on history, mode or lifecycle status, or on a sequence of events → use **state-transition-testing**.
- Several parameters or options interact and the combinations must be limited → use **combinatorial-testing**.
- The partitions are unordered (named options, categories) → equivalence partitioning alone applies; BVA does not [FL-4.2.2].
- The need is to choose between several techniques for a whole test basis → use **test-design**.

## Inputs

Required: a **test basis** that states the limits or the processing of the data, as a requirement, specification, schema, user story with acceptance criteria, field definition or model. If it is source code only, treat the code as a hint for test ideas and not as the oracle.

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Data type, unit, precision, stated limits | Steps 2, 5 | Infer from the wording or the data type; assume the step and record it |
| Which values are processed and which are rejected | Step 3 | Treat values the test basis does not define as invalid and record it |
| Risk level of the data (e.g. from risk-based-testing) | Step 4 | Assume medium; assume high where a wrong boundary causes financial loss, harm or legal non-compliance |
| Mandated variant or coverage target | Step 4 | Target 100% of the coverage items of the chosen variant |
| Existing test cases | Step 8 | Design from scratch |
| Ability to execute tests (code, test runner, running system) | Step 9 | Assume design only and say so in the Summary |

Never stall on missing information (practice note). Record each gap as an assumption (A-n) with its impact and go on with the most plausible reading. Raise an open question (Q-n) only when the answer could change a boundary value, an expected result or a coverage count, and name the assumption it would confirm.

## Workflow

### 1. Fix the scope and number the test basis elements

- Name the test object and the test level. Split the test basis into elements B-1, B-2, … with a pointer to the source (section, field, endpoint, line).
- Keep the elements that define or limit ordered data. Pass rule combinations, event sequences and parameter interactions to the skills named in "When not to use".
- Expected results come from the test basis, never from running or reading the implementation (practice note).

### 2. List the data elements and fix type, precision and step

- A data element can be an input, an output, a configuration item, an internal value, a time-related value or an interface parameter [FL-4.2.1]. List each with ID (DE-n), source (B-n), type, unit, precision and stated limits.
- Fix the **step** of each element before computing any neighbour: the smallest increment the data can take at its precision (1 for integers, 0.01 for two decimals, one character for a length, one resolution unit for time). `references/partitioning-and-step-rules.md` section 2 has the table (practice note). If neither the test basis nor the type gives the step, assume one and record it.
- For a derived value (computed from other inputs), partition the derived value and find source inputs that produce each boundary. If the partitions are conditions over several interacting variables, switch to domain testing in `references/domain-testing-extension.md` [TA-3.1.1].

### 3. Partition each data element (equivalence partitioning)

- Divide the data into partitions whose members the test object is expected to process in the same way. Partitions must be non-empty and must not overlap [FL-4.2.1].
- Include the invalid partitions. State which meaning of valid you use: values that should be processed, or values whose processing the specification defines [FL-4.2.1].
- Give a range its own sub-partitions where the test basis processes parts of it differently (different rate, result or message).
- Check that the partitions cover the whole domain the interface can deliver, including empty, wrong-type and over-long values (practice note).
- Apply the BVA gate: the partition must be ordered, and if two values belong to it, every value between them must too [FL-4.2.2]. Split a partition with gaps; keep unordered data under equivalence partitioning only.
- Give each partition an ID (P-n). The partitions are the coverage items of equivalence partitioning.

### 4. Choose 2-value or 3-value BVA and justify it

- **2-value BVA:** each boundary value yields two coverage items, the value itself and its closest neighbour in the adjacent partition. The coverage items are exactly the identified boundary values [FL-4.2.2].
- **3-value BVA:** each boundary value yields three coverage items, the value and both its neighbours. Some coverage items are therefore not boundary values. It is more rigorous and can find defects that 2-value BVA overlooks [FL-4.2.2].
- Choose by risk and by the defects you fear (practice note): 3-value for high risk or where a mistaken comparison operator would be costly; 2-value otherwise; equivalence partitioning alone only for low risk and low-impact data. Follow any variant a standard or contract mandates.
- Record variant and reason per data element. BVA targets boundaries placed too high, too low or omitted [FL-4.2.2].

### 5. Identify the boundary values and list the coverage items

1. For every partition, valid or invalid, take its minimum and its maximum as boundary values [FL-4.2.2]. A one-value partition has one boundary value.
2. An end with no stated limit has no boundary value. If the data type, storage or interface imposes a limit, use it and name the source; else record an assumption (practice note).
3. Compute neighbours as boundary value ± step. For 2-value BVA take the neighbour in the adjacent partition; for 3-value BVA take both.
4. Drop a neighbour that cannot exist (for example a length below 0), say so, and leave it out of the count (practice note).
5. List each distinct value once, as a coverage item CI-n with its partition and valid or invalid status.
6. Recompute every neighbour once more; arithmetic slips here are the most common error.

### 6. Determine the expected results

- Name the test oracle for each coverage item: the B-n that defines the processing of that value (practice note).
- Make the expected result observable: accepted or rejected, resulting output value, message or code, data changes. For an invalid value, give the specified rejection behaviour.
- For an output boundary, find inputs that produce the value on each side. If no input can, mark the item infeasible with the reason.
- Where the test basis does not decide, write the most plausible result, tag it "ASSUMED (A-n)" and raise a question.

### 7. Derive the minimal set of test cases

- One invalid coverage item per test case, with every other data element held at a valid value, so that one rejection cannot hide another (practice note).
- Valid coverage items of different data elements may share a test case (Each Choice coverage) [FL-4.2.1]. Count a valid item as exercised only in a test case whose inputs are all valid, because a rejected input may stop the rest from being processed (practice note).
- Minimum number of test cases for several elements (derived): the number of invalid items, plus the largest number of valid items of any one element.
- Boundary values lie inside their partitions, so BVA tests also exercise those partitions. Add a representative value only for a partition that has no boundary value (practice note).
- Title each test case with its objective. Give concrete inputs, preconditions, expected result and oracle. Specify test data; use synthetic data.

### 8. Measure coverage and trace it

- Equivalence partitioning coverage = partitions exercised ÷ partitions identified [FL-4.2.1].
- 2-value BVA coverage = boundary values exercised ÷ boundary values identified [FL-4.2.2].
- 3-value BVA coverage = distinct boundary values and neighbours exercised ÷ those identified [FL-4.2.2].
- Show numerator and denominator. Trace each coverage item to the test cases that exercise it. List uncovered items with the reason (infeasible, out of scope, blocked by a question); never round up.

### 9. Review for typical errors and, where possible, execute

- Check against the typical errors in `references/worked-examples.md` section 6: boundary values of invalid partitions forgotten, 3-value items computed for the valid partition only, wrong step, BVA on unordered data, two invalid values in one test case.
- If you can execute tests: run each test case against the test object and compare actual with expected. On a mismatch first re-check the oracle in the test basis, then hand the failure to **defect-reporting**. Report passed, failed and not run counts.
- If you can only design: state "designed, not executed" and give the test data in a form others can run (table of inputs and expected results).
- Reading the implementation is allowed only to find extra test ideas (for example a comparison that looks like it uses the wrong operator); it never sets an expected result (practice note).

## Output format

```markdown
# Boundary value analysis — <test object> (<test level>)

## Summary
- Test basis: <B-IDs, source, version>
- Data elements: <n>; partitions: <n> (<n> valid, <n> invalid); boundary values: <n>
- Variant: <2-value / 3-value / per element> — reason: <...>
- Test cases: <n> (<n> valid-only, <n> with one invalid value)
- Coverage: EP <x>/<y> = <%>; BVA (<variant>) <x>/<y> = <%>
- Test basis defects: <n>; assumptions: <n>; open questions: <n> (<n> blocking)
- Execution status: designed only / executed (<n> passed, <n> failed, <n> not run)

## 1. Test basis elements and data elements
| ID | Data element | Source | Type, unit, precision | Step | Stated limits |
|---|---|---|---|---|---|

## 2. Partitions
| ID | Data element | Definition | Valid or invalid | Ordered, gap-free |
|---|---|---|---|---|

## 3. Boundary values and coverage items
| CI | Value | Role (boundary of P-n / neighbour of CI-n) | Partition | Valid or invalid | Expected result (oracle) |
|---|---|---|---|---|---|

## 4. Test cases
### TC-1 <title that states the objective>
- Covers: CI-..., P-... · priority <high / medium / low>
- Inputs: <data element = value, ...> · Preconditions: ...
- Expected result: ... (test oracle: B-n)

## 5. Coverage achieved
| Criterion | Exercised / identified | Coverage | Not covered (reason) |
|---|---|---|---|

Coverage item → test cases:
- CI-1: TC-1, TC-4

## 6. Test basis defects found
- D-1 (B-n): <missing limit, contradictory limit, unclear inclusive or exclusive bound>. Effect on the tests: ...

## Assumptions & open questions
- **A-1**: <assumption>. Why: <gap>. Affects: TC-... Blocking: no
- **Q-1** (confirms A-1): <question>. Affects: TC-... Blocking: yes / no
```

Keep table cells to short values; put multi-part expected results and rationale in lists. Where the test basis states a limit without saying whether it is inclusive, list it as a test basis defect (section 6) and design for the more plausible reading.

## Quality checks before you finish

- [ ] Every data element has type, precision and a stated step.
- [ ] Partitions are non-empty, do not overlap, include the invalid ones, and the meaning of valid is stated.
- [ ] BVA is applied only to ordered, gap-free partitions; unordered data is left to equivalence partitioning.
- [ ] The variant (2-value or 3-value) is named, with a reason, and the coverage items match its definition.
- [ ] Boundary values are listed for every partition, valid and invalid; every neighbour was recomputed as boundary value ± step.
- [ ] No test case holds two invalid values; every other input in an invalid test case is valid.
- [ ] Every expected result names an oracle; unspecified ones are tagged ASSUMED (A-n).
- [ ] Coverage is given as numerator/denominator for equivalence partitioning and BVA; uncovered items are listed with reasons.
- [ ] Unclear inclusive or exclusive limits, missing limits and contradictions are listed as test basis defects, not silently resolved.
- [ ] The Summary states whether the tests were executed; the output holds no real personal data.

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Scope and test basis | CTFL 4.1 | FL-4.1.1 |
| 2 Data elements and step | CTFL 4.2.1; CTAL-TA 3.1.1 | FL-4.2.1, TA-3.1.1 |
| 3 Equivalence partitioning | CTFL 4.2.1 | FL-4.2.1 |
| 4 Choice of 2-value or 3-value BVA | CTFL 4.2.2 | FL-4.2.2 |
| 5 Boundary values and coverage items | CTFL 4.2.2 | FL-4.2.2 |
| 6 Expected results (practice note) | — | — |
| 7 Test case derivation, Each Choice coverage | CTFL 4.2.1, 4.2.2 | FL-4.2.1, FL-4.2.2 |
| 8 Coverage measurement | CTFL 4.2.1, 4.2.2 | FL-4.2.1, FL-4.2.2 |
| 9 Review for typical BVA defects, execution | CTFL 4.2.2 | FL-4.2.2 |
| References: multi-variable partitions | CTAL-TA 3.1, 3.1.1 | TA-3.1.1 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **test-design**: use it to pick techniques for a whole test basis; it calls on boundary value analysis for ordered data.
- **decision-table-testing**: use it when the outcome depends on a combination of conditions; apply this skill to the numeric conditions inside.
- **state-transition-testing**: use it when behaviour depends on state or event order; apply this skill to numeric guard conditions.
- **combinatorial-testing**: use it when several parameters interact; reduce each parameter's values with this skill first.
- **risk-based-testing**: supplies the risk level that decides between 2-value and 3-value BVA.

## References

| File | Read when |
|---|---|
| references/partitioning-and-step-rules.md | Steps 2–5: partition rules, step per data type, unbounded ends, gaps, outputs, derived values and special values. |
| references/worked-examples.md | Steps 5–9: worked 2-value and 3-value examples for integers, decimals, lengths and dates, a multi-input derivation and the list of typical errors. |
| references/domain-testing-extension.md | Step 2 or 3, when partitions are defined by conditions over one or more interacting variables. |
