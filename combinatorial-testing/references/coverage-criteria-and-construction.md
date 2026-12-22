# Coverage criteria and how to build the set

Read this in Steps 4–9 of combinatorial-testing, when you count coverage items, build a covering set by hand or check a generated one, and report coverage. Sources: ISTQB CTAL-TA v4.0 section 3.1.2 and ISTQB CTFL v4.0.1 section 4.2.1. Statements marked "(practice note)" go beyond the syllabi. Notation: parameter i has nᵢ values.

## 1. Criteria and counts

| Criterion | Coverage items | Number of items | Test cases |
|---|---|---|---|
| Each Choice | each value of each parameter, at least once; combinations are ignored [FL-4.2.1] | Σ nᵢ | at least max nᵢ |
| Base choice | one base value per parameter; the base item is the combination of base values; each further item replaces one parameter's base value by one non-base value [TA-3.1.2] | 1 + Σ (nᵢ − 1) | one per item, so the same number |
| Pairwise | pairs of parameter-value pairs for any two parameters [TA-3.1.2] | Σ over parameter pairs (nᵢ × nⱼ), minus infeasible pairs | at least the product of the two largest nᵢ; the true minimum is generally hard to find [TA-3.1.2] |
| n-wise (practice note) | n-tuples of parameter-value pairs for any n parameters | Σ over n-subsets of the product of their nᵢ | grows quickly with n |
| All combinations | the full product | Π nᵢ | up to the product |

- Other criteria such as diff-pair-t and n-wise are described in the literature the syllabus cites [TA-3.1.2]. Use them only when risk or a standard calls for them.
- Counts are derived from the definitions (practice note). Subtract items made infeasible by constraints before you set the denominator.
- Each Choice does not consider combinations of values, so it cannot find interaction failures [FL-4.2.1].
- Base choice varies one parameter at a time from a trusted base, which makes failures easy to localise, but it finds only interactions that involve the base combination (practice note).

Counts for the model in `parameters-values-and-constraints.md` (n = 3, 3, 2, 2; constraint C-1):

| Quantity | Value |
|---|---|
| All combinations | 36; feasible 30 |
| Each Choice items / minimum tests | 10 / 3 |
| Base choice items (= tests) | 1 + 2 + 2 + 1 + 1 = 7 |
| Pairwise items | 9 + 6 + 6 + 6 + 6 + 4 = 37; feasible 36 (the pair P1.3, P3.1 is excluded) |
| Pairwise lower bound | 3 × 3 = 9 tests |
| 3-wise feasible items | 55 |

## 2. Building an Each Choice set

1. Take the parameter with most values; it sets the minimum number of tests (max nᵢ).
2. In test k, use the k-th value of each parameter; when a parameter has fewer values, repeat a value (preferably its base value) or continue from the start.
3. Check every test against the constraints and swap values where one is violated.
4. Example: (P1.1, P2.1, P3.1, P4.1), (P1.2, P2.2, P3.2, P4.2), (P1.3, P2.3, P3.2, P4.1) covers all 10 values in 3 tests and respects C-1.

## 3. Building a base choice set

1. Choose the base value of each parameter: the default, the most used or the most important value, with a reason [TA-3.1.2].
2. Test 1 is the base combination. For each parameter and each non-base value, make a test equal to the base combination with that one value replaced [TA-3.1.2].
3. Drop or repair items that violate a constraint, and say so.
4. Example: base (P1.2, P2.1, P3.2, P4.1) gives the 7 tests: the base, P1.1 and P1.3 in place of P1.2, P2.2 and P2.3 in place of P2.1, P3.1 in place of P3.2, P4.2 in place of P4.1. All are feasible.

## 4. Building a pairwise set by hand (practice note)

1. List all feasible pairs, grouped by parameter pair, and mark them uncovered.
2. Add the must-include combinations and mark the pairs they cover.
3. Create the next test case parameter by parameter. Start with the parameter that has most uncovered pairs. Choose the value that covers the most uncovered pairs together with the values already chosen, subject to constraints. Repeat for the next parameter.
4. Where no choice adds coverage, fill the value with a base value or a value that will be needed later.
5. Add the test case, mark its pairs covered, and repeat until nothing is uncovered.
6. If the set is much larger than the lower bound (the product of the two largest nᵢ), try again with a different starting parameter or order; stop when the gain is small.
7. Verify independently (section 6).

### 4.1 Small worked example

Parameters A (a1, a2, a3), B (b1, b2), C (c1, c2). Pairs: A×B 6, A×C 6, B×C 4, so 16 pairs and a lower bound of 3 × 2 = 6 tests.

| Test | A | B | C | New pairs |
|---|---|---|---|---|
| 1 | a1 | b1 | c1 | 3 |
| 2 | a1 | b2 | c2 | 3 |
| 3 | a2 | b1 | c2 | 3 |
| 4 | a2 | b2 | c1 | 3 |
| 5 | a3 | b1 | c1 | 2 |
| 6 | a3 | b2 | c2 | 2 |

All 16 pairs are covered in 6 tests, which meets the lower bound.

With the constraint NOT (b2 AND c2) the pair (b2, c2) goes, leaving 15 pairs. Because c2 now needs b1, each A value needs the tests (a, b1, c2) and (a, b2, c1) to cover its pairs with B and C, giving 6 tests, but the pair (b1, c1) is then uncovered, so a 7th test such as (a1, b1, c1) is needed. A constraint can therefore raise the minimum above the lower bound.

### 4.2 Worked example with a constraint and a must-include test

The 4-parameter model, with constraint C-1 and must-include M-1. 36 feasible pairs, lower bound 9 tests. Nine tests suffice:

| Test | P1 | P2 | P3 | P4 | Origin | New pairs |
|---|---|---|---|---|---|---|
| TC-1 | P1.2 | P2.2 | P3.2 | P4.2 | must-include M-1 | 6 |
| TC-2 | P1.1 | P2.3 | P3.2 | P4.1 | generated | 6 |
| TC-3 | P1.2 | P2.1 | P3.1 | P4.1 | generated | 6 |
| TC-4 | P1.1 | P2.1 | P3.1 | P4.2 | generated | 5 |
| TC-5 | P1.3 | P2.3 | P3.2 | P4.2 | generated | 4 |
| TC-6 | P1.3 | P2.2 | P3.2 | P4.1 | generated | 3 |
| TC-7 | P1.1 | P2.2 | P3.1 | P4.1 | generated | 2 |
| TC-8 | P1.3 | P2.1 | P3.2 | P4.1 | generated | 2 |
| TC-9 | P1.2 | P2.3 | P3.1 | P4.1 | generated | 2 |

Cumulative covered pairs: 6, 12, 18, 23, 27, 30, 32, 34, 36. No test has P1.3 together with P3.1. Per parameter pair: P1×P2 9/9, P1×P3 5/5, P1×P4 6/6, P2×P3 6/6, P2×P4 6/6, P3×P4 4/4, so 36/36 = 100%. Of the 30 feasible full combinations, 9 are tested, 30%.

## 5. Stronger criteria (practice note)

- Use 3-wise or all combinations for the riskiest subset of parameters, not for all parameters. Build them like the pairwise set, with triples as items.
- All combinations is practical when the product is small (for example up to a few dozen) or the risk is high and tests are cheap to run.
- Combine strengths: pairwise for all parameters and 3-wise for the three riskiest. Report each criterion's coverage separately.

## 6. Verifying the set

- Do not trust the construction: recompute coverage from the final test cases. By hand, build one pair matrix per parameter pair (rows are values of one parameter, columns values of the other) and tick every test; every feasible cell must be ticked. With code, enumerate the pairs of each test and compare with the set of feasible pairs.
- Check every test against every constraint.
- If a tool generated the set, compare the tool's own coverage report with your independent check, and review the model the tool received for parameters or constraints it lacks. Test automation of the design is only as complete as its model [TA-3.5.2].
- List each pair covered more than once only if you need to reduce the set; some redundancy is normal.

## 7. Reporting

| Criterion | Covered / feasible | Coverage | Not covered (reason) |
|---|---|---|---|
| Pairwise | 36/36 | 100% | none; 1 infeasible pair (P1.3, P3.1) excluded by C-1 |
| 3-wise on P1, P2, P3, by the 9 tests above | 9/15 | 60% | 6 triples not exercised: add up to 6 risk-driven tests if this subset is high risk |

- State the criterion, numerator, denominator and the excluded items with their constraints.
- Report the all-combination coverage (tested ÷ feasible combinations) only as information; it is not a criterion here.
- Identify test cases by origin (generated, must-include, risk-driven, negative) so a reviewer can see why each exists.
