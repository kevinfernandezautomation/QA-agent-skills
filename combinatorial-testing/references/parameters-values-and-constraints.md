# Parameters, values and constraints

Read this in Steps 2–3 of combinatorial-testing, while you decide which parameters and values enter the model and how to record constraints. Sources: ISTQB CTAL-TA v4.0 section 3.1.2 and ISTQB CTFL v4.0.1 section 4.2.1. Statements marked "(practice note)" go beyond the syllabi. The example model is neutral and is reused in `coverage-criteria-and-construction.md`.

## 1. The model

- A **parameter-value pair** is a parameter together with one of its values, for example (colour, red) [TA-3.1.2]. Every combinatorial coverage item is built from these pairs.
- Parameters are either configuration parameters (platform, browser, locale, option setting) or input data values (fields, API arguments). With configuration parameters, one test case can be run on each combination; with input values, each combination becomes part of a complete test case [TA-3.1.2].
- A parameter belongs in the model only if it can change the behaviour under test. A parameter that only changes appearance of an unrelated screen is out of scope (practice note).
- Interaction failures arise from specific combinations of parameter values [TA-3.1.2]. If the test basis gives a rule for each combination, use decision-table-testing instead.

## 2. Reducing the values

When a parameter has many values, equivalence partitioning can reduce them and the resulting set of combinations [TA-3.1.2].

1. Partition the parameter's domain so that the test object treats all values of a partition alike [FL-4.2.1]. Partitions must be non-empty and must not overlap.
2. Take one representative value per valid partition as the parameter's values. Each partition is then a value of the parameter.
3. Practice note: for a numeric parameter whose limits matter, take the boundary values of the valid partition as separate values (see boundary-value-analysis), but only for the parameters where a boundary is likely to interact with other parameters; otherwise test the boundaries separately.
4. For configuration parameters, group versions into ranges the test basis treats alike (for example "current" and "previous" major version) and say why.
5. Keep a value count per parameter. The product of these counts is the size of the full space; record it.
6. Invalid partitions do not enter the model (see section 5).

## 3. Classification tree in text form

A classification tree or a feature model records the parameters and their values [TA-3.1.2]. A nested list does this in any tool (practice note).

```
Export (test object)
- P1 Output format: P1.1 text | P1.2 table | P1.3 chart
- P2 Data source: P2.1 local file | P2.2 remote service | P2.3 cached copy
- P3 Detail level: P3.1 summary | P3.2 full
- P4 Language: P4.1 first locale | P4.2 second locale
```

- Group parameters under a common parent when they belong together (for example platform and its version); constraints between siblings are then easy to see.
- Mark the base value of each parameter with an asterisk when you use base choice.
- Size of the full space for the example: 3 × 3 × 2 × 2 = 36 combinations.

## 4. Constraints and special combinations

Constraints between parameter-value pairs, invalid or infeasible combinations, and manually added problem combinations change the final number of test cases [TA-3.1.2]. Record each with an ID, source and reason.

| Kind | Notation (practice note) | Effect |
|---|---|---|
| Forbidden pair | NOT (P1.3 AND P3.1) | the pair (P1.3, P3.1) is infeasible; remove it from the coverage items |
| Implication | P1.3 ⇒ P3.2 | same as forbidding P1.3 with every other P3 value |
| Dependency | P4 applies only if P2.2 | add a value "not applicable" to P4, allowed only when P2 is not P2.2 |
| Mutual exclusion of values across parameters | NOT (P2.3 AND P4.2) | removes that pair and every combination that contains it |
| Must-include combination | M-1: (P1.2, P2.2, P3.2, P4.2) | the combination is a test case whatever the criterion says |

Rules for the constraint list (practice note):

1. Every constraint cites its source (B-n) or its technical reason. A constraint you assume gets an A-n.
2. Check that each value of each parameter has at least one feasible partner among the values of every other parameter. A value with none can never be exercised and signals a missing or wrong constraint; record a test basis defect.
3. Check the constraints against each other. Contradictory constraints can make the feasible space empty.
4. A forbidden combination may also be a negative test: when the test basis says the combination must be rejected, test it once as a negative test, separately from the covering set (section 5).
5. Constraints on three or more values at once (NOT (P1.3 AND P2.1 AND P4.2)) remove only the combinations that contain all of them, not any pair; list the removed combinations explicitly.

Example constraint and must-include for the model above:

- C-1: the chart format is offered only with full detail: NOT (P1.3 AND P3.1). It removes 1 of the 37 pairs (see the counts in the construction reference) and 6 of the 36 combinations.
- M-1: the combination (P1.2, P2.2, P3.2, P4.2), because the test basis mentions a defect that appeared for exactly this combination.

## 5. Invalid values and negative tests (practice note)

- Do not include invalid values in the covering set: one invalid value makes the whole combination rejected, and every pair that value takes part in gets no useful coverage.
- Test each invalid value in its own test case, with all other parameters at valid (base) values, so one rejection cannot hide another.
- Report these tests under equivalence partitioning of the parameter, not under the combinatorial criterion.

## 6. Where must-include combinations come from (practice note)

- Combinations behind earlier failures, and combinations the test basis names.
- The configurations most used in production, and the default configuration.
- Combinations the risk analysis marks as high-impact (for example the strictest security setting with the most complex data source).
- Combinations demanded by a standard, contract or certification list.
- Mark each with its source. They count as test cases of the set, and the pairs they cover are removed from the uncovered list.
