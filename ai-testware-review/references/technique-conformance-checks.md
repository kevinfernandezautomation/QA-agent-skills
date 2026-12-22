# Technique conformance checks

Read at workflow step 5 whenever the generated testware applies, claims or should apply a test technique, a coverage criterion, an acceptance criteria format or a test case prioritisation. Each section gives the syllabus rules (paraphrased from ISTQB CTFL v4.0.1) and then the checks to run. Content marked "(practice note)" goes beyond the syllabus.

## 0. General rules

- Derive the coverage items yourself from the test basis alone, without using the generator's list, test names or values as a template, then compare. You will already have seen the testware during the inventory; write your list down before mapping the testware to it. This keeps the generator's framing from steering you (practice note).
- Classify differences: a missing coverage item is COV, or BIA if the gaps follow a pattern; an item that is not a coverage item for the technique is REA when the technique was misapplied and HAL when it rests on a rule absent from the test basis; a mislabelled item is REA.
- Coverage for every technique below is (coverage items exercised by at least one test case) ÷ (coverage items identified), expressed as a percentage; for all transitions coverage, invalid transitions count when attempted. Recompute it; never copy it.
- A coverage item exercised by a test with a wrong expected result counts for coverage, because it is exercised, but not for recall, because it is not correctly covered. Report it as "exercised with wrong expected result" (practice note).
- Your set of coverage items may legitimately differ from the generator's (e.g. CTFL 4.2.1 notes that teams define valid and invalid values differently). Then record both sets and raise a question instead of silently using yours, because the denominator changes.
- A coverage percentage claimed without its list of coverage items is unverified.
- Finding pattern (practice note): "<technique>: coverage item <id/value> <missing | wrong | extra>; per CTFL rule expected <x>, found <y>; recomputed coverage <a>/<b>."

## 1. Equivalence partitioning (CTFL 4.2.1)

Syllabus rules:
- A partition groups values that the test object is expected to process the same way; one test per partition is therefore enough.
- Partitions can be identified for any data element: inputs, outputs, configuration items, internal values, time-related values, interface parameters.
- Partitions must not overlap and must not be empty.
- Coverage items are the partitions, invalid ones included; 100 % coverage means each identified partition is exercised at least once.
- With several sets of partitions (several parameters), the simplest criterion is Each Choice coverage: each partition of each set exercised at least once, without regard to combinations.

Checks:
- [REA] Are partitions disjoint and non-empty, and does each test value really belong to the partition it claims?
- [COV/BIA] Are the invalid partitions covered?
- [COV] Are partitions identified for outputs, configuration items or time-related values where the test basis defines distinct processing for them?
- [REA] Is a claimed Each Choice coverage counted correctly?
- [GEN] Are there several tests for one partition with no added purpose? (Minor; practice note)
- [GEN] Does any test case combine several invalid values, so that a rejection cannot be attributed to one of them? Recommend one invalid partition per test case where the result would otherwise be ambiguous. (practice note)

## 2. Boundary value analysis (CTFL 4.2.2)

Syllabus rules:
- Applies only to ordered partitions. The minimum and maximum of a partition are its boundary values.
- **2-value BVA**: each boundary value gives two coverage items, the boundary value itself and its closest neighbour in the adjacent partition.
- **3-value BVA**: each boundary value gives three coverage items, the boundary value and both of its neighbours, so some coverage items are not boundary values.
- 3-value BVA is more rigorous and can detect defects that 2-value BVA misses.

Minimal illustration: an input field accepts integers from 1 to 100. Partitions: 0 and below (invalid), 1–100 (valid), 101 and above (invalid). Boundary values (minimum and maximum of each partition, where they exist): 0, 1, 100, 101.

| Boundary value | 2-value coverage items | 3-value coverage items |
|---|---|---|
| 0 | 0, 1 | −1, 0, 1 |
| 1 | 1, 0 | 0, 1, 2 |
| 100 | 100, 101 | 99, 100, 101 |
| 101 | 101, 100 | 100, 101, 102 |
| Distinct coverage items | 0, 1, 100, 101 (4) | −1, 0, 1, 2, 99, 100, 101, 102 (8) |

The 3-value definition applies to every identified boundary value, including those of invalid partitions. A frequent error is expanding only the valid partition's boundary values (giving 0, 1, 2, 99, 100, 101); if the generator deliberately used a smaller set of boundary values, it must say so, and the coverage denominator must match that set (practice note).

Limit of the value domain (practice note): when a partition's minimum or maximum is also the smallest or largest value that can exist (e.g. a length or count of 0), it is still a boundary value, but it has no neighbour outside the domain. It therefore gives one 2-value coverage item, and its 3-value items are itself and its one neighbour. Whether to identify it is the tester's choice (CTFL 4.2.1 notes that teams define valid and invalid values differently): state the choice and keep the denominator consistent. If such a value falls into several invalid partitions at once (e.g. an empty input), test it anyway and note that the rejection cannot be attributed to one rule.

Checks:
- [REA] Was BVA applied to an unordered partition?
- [REA] Is each neighbour the closest value at the precision the test basis defines (e.g. a step of 0.01 for two decimal places)? (practice note)
- [REA] Are 2-value and 3-value coverage items mixed, or is the variant mislabelled?
- [COV] Are boundaries missing, e.g. only the lower boundary or only the valid partition's boundaries?
- [HAL] Are any limits used that the test basis does not define?
- [REA] Does the claimed coverage percentage match the identified coverage items?

## 3. Decision table testing (CTFL 4.2.3)

Syllabus rules:
- Conditions and actions form the rows; each column is a decision rule, i.e. a unique combination of conditions with its actions.
- Limited-entry tables use true/false values; extended-entry tables allow several values (ranges, partitions, discrete values).
- Notation: T (condition satisfied), F (not satisfied), "–" (value irrelevant to the outcome), N/A (combination infeasible); X (action occurs), blank (action does not occur). Other notations are allowed.
- A full table has a column for every combination of conditions. It can be simplified by deleting infeasible columns and minimised by merging columns whose differing conditions do not affect the outcome.
- Coverage items are the columns with feasible combinations; 100 % coverage exercises all of them.

Checks:
- [REA] Does the full table have the right number of combinations (the product of the number of values per condition, 2^n for n Boolean conditions)?
- [REA] Is every column marked infeasible really infeasible, with a reason from the test basis, and is every infeasible combination excluded from the tests?
- [REA] For each merged column with "–", does the ignored condition truly not affect the outcome? Check against the rule text.
- [REA] Does each column's action match the one you re-derive from the business rule?
- [COV] Is every feasible column exercised by at least one test case?
- [HAL] Are there conditions or actions that the test basis does not contain? Gaps the generator "filled" with its own assumptions are HAL, or a question for test-analysis.

## 4. State transition testing (CTFL 4.2.4)

Syllabus rules:
- A state diagram shows states and valid transitions; a transition is labelled "event [guard condition] / action".
- A state table has states as rows and events (with guards) as columns; cells hold the target state and actions; empty cells are invalid transitions.
- A test case is a sequence of events causing a sequence of state changes; one test case usually covers several transitions.
- **All states coverage**: coverage items are the states.
- **Valid transitions coverage** (0-switch coverage): coverage items are the single valid transitions.
- **All transitions coverage**: coverage items are all transitions in the state table, valid and invalid; invalid ones are attempted. Test only one invalid transition per test case to avoid defect masking.
- 100 % valid transitions coverage implies 100 % all states coverage; 100 % all transitions coverage implies both, and the syllabus says it should be the minimum for mission- and safety-critical software.

Checks:
- [HAL] Are all states, events, guards and transitions present in the test basis model?
- [REA] Can each event sequence actually occur (correct start state, guard satisfiable)?
- [REA] Are the expected target states and actions right?
- [REA] Are invalid transitions counted towards valid transitions coverage?
- [GEN] Does any test case attempt more than one invalid transition, risking defect masking?
- [COV] Are transitions or states missing for the coverage criterion claimed?

## 5. Statement and branch coverage (CTFL 4.3.1, 4.3.2)

Syllabus rules:
- Coverage items are executable statements (statement testing) or branches, both conditional and unconditional (branch testing).
- Branch coverage subsumes statement coverage; the reverse does not hold.

Checks:
- [HAL] Is a code coverage figure stated without a measurement by a coverage tool? Treat it as unverified; require measured coverage (practice note).
- [REA] Does the output claim that full statement coverage implies full branch coverage?
- [REA] Do the inputs of a test meant to reach a branch actually drive execution there? Confirm by execution with coverage measurement where possible.

## 6. Acceptance criteria and ATDD test cases (CTFL 4.5.2, 4.5.3)

Syllabus rules:
- Common formats: scenario-oriented (Given/When/Then) and rule-oriented (verification lists, input-output tables); custom formats are acceptable if well-defined and unambiguous.
- ATDD test cases usually start with positive cases, then negative cases, then non-functional quality characteristics. They state preconditions, inputs and postconditions in natural language.
- The test cases cover all characteristics of the user story without going beyond it, and no two describe the same characteristics.

Checks:
- [COV] Does every acceptance criterion have at least one test case, and does every test case map to at least one acceptance criterion?
- Run the item-level questions in `genai-risk-checklists.md` sections 2.1 and 2.2.

## 7. Test case prioritisation (CTFL 5.1.5)

Syllabus rules:
- Strategies: risk-based (order by the results of risk analysis), coverage-based (highest coverage first, or highest additional coverage at each step), requirements-based (order by stakeholder-defined requirement priorities).
- Dependencies override priority: when a higher-priority test case depends on a lower-priority one, the lower-priority one runs first.
- The availability of tools, environments and people also constrains the order.

Checks:
- [REA] Re-derive the order with the stated strategy and inputs. Is every difference from the generator's order explained by a dependency or a resource constraint?
- [REA] For additional-coverage prioritisation, recompute the choice step by step.
- [HAL] Are the priorities, risk levels and coverage figures used as inputs actually supplied, not invented?

Minimal illustration: test case T2 has high priority and needs data created by T5, which has low priority. T5 must run before T2.
