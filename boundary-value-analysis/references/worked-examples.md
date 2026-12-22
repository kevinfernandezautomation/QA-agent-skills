# Worked examples and typical errors

Read this in Steps 5–9 of boundary-value-analysis, to check your coverage items, test case count and coverage figures against a worked case. Sources: ISTQB CTFL v4.0.1 section 4.2.2. All values are neutral illustrations (practice note).

## 1. Integer input, valid 1–100

Step 1. Partitions: P1 ≤ 0 (invalid), P2 1–100 (valid), P3 ≥ 101 (invalid). Boundary values: 0 (maximum of P1), 1 and 100 (minimum and maximum of P2), 101 (minimum of P3). P1 has no minimum and P3 no maximum, so they add none.

| Boundary value | Partition | 2-value items | 3-value items |
|---|---|---|---|
| 0 | P1 | 0, 1 | −1, 0, 1 |
| 1 | P2 | 1, 0 | 0, 1, 2 |
| 100 | P2 | 100, 101 | 99, 100, 101 |
| 101 | P3 | 101, 100 | 100, 101, 102 |
| Distinct items | | 0, 1, 100, 101 (4) | −1, 0, 1, 2, 99, 100, 101, 102 (8) |

Test cases for a single data element, one value each: 2-value gives 4 test cases (1 and 100 valid, 0 and 101 invalid); 3-value gives 8 (1, 2, 99 and 100 valid; −1, 0, 101 and 102 invalid). Coverage after running all of them: 4/4 or 8/8 = 100%.

### 1.1 Why 3-value BVA can find more

Take a rule "a score of at most 20 is the low band; 21 or more is the high band", with no lower limit stated. The partitions are ≤ 20 and ≥ 21, so the only boundary values are 20 and 21.

- 2-value items: 20 and 21. A faulty implementation that tests `score = 20` instead of `score ≤ 20` returns the right band for 20 and for 21, so every 2-value test passes and the defect stays hidden.
- 3-value items: 19, 20, 21, 22. The test for 19 expects the low band; the faulty code returns the high band, and the defect is found [FL-4.2.2].

If the rule had a lower boundary as well, a test at that boundary would probably have exposed this defect; the example shows why the extra neighbour matters where only one boundary exists.

## 2. Decimal value with two decimal places, valid 0.01–999.99

Step 0.01. Partitions: ≤ 0.00 (invalid), 0.01–999.99 (valid), ≥ 1000.00 (invalid). Boundary values: 0.00, 0.01, 999.99, 1000.00.

- 2-value items: those four values.
- 3-value items: −0.01, 0.00, 0.01, 0.02, 999.98, 999.99, 1000.00, 1000.01 (8).
- Check the precision: a step of 1 would give 0 and 1 and miss 0.00 versus 0.01, which is exactly where a rounding or comparison defect would sit.

## 3. Text length 1–20 characters

Step 1 character. A length cannot be negative, so the only value below 1 is 0; the partitions are length 0 (invalid, minimum and maximum both 0), 1–20 (valid), ≥ 21 (invalid). Boundary values: 0, 1, 20, 21.

- 2-value items: 0, 1, 20, 21.
- 3-value items: 0, 1, 2, 19, 20, 21, 22 (7). The neighbour −1 of 0 cannot exist and is dropped (practice note).

Variant: if the valid length is 4–20, the partition below it is lengths 0–3. Its maximum 3 is a boundary value, and so is its minimum 0, which the data type imposes (practice note). Boundary values: 0, 3, 4, 20, 21 (5); the boundary value 0 has no neighbour below it. 3-value items: 0, 1, 2, 3, 4, 5, 19, 20, 21, 22 (10).

## 4. Date window, inclusive 2025-03-01 to 2025-03-31

Step 1 day. Partitions: before 2025-03-01 (invalid; maximum 2025-02-28; no minimum), 2025-03-01 to 2025-03-31 (valid), after 2025-03-31 (invalid; minimum 2025-04-01).

- 2-value items: 2025-02-28, 2025-03-01, 2025-03-31, 2025-04-01.
- 3-value items: 2025-02-27, 2025-02-28, 2025-03-01, 2025-03-02, 2025-03-30, 2025-03-31, 2025-04-01, 2025-04-02.
- Compute neighbours with the calendar, not by subtracting one from a number: the day before 1 March is 28 February in 2025 and 29 February in a leap year. If the time zone or cut-off time matters, add it to the data element and its step.

## 5. Two data elements: deriving the minimal test cases

Quantity (integer, valid 1–10) and rate (integer, valid 5–50). 2-value BVA.

| Data element | Boundary values (= 2-value items) | Valid items | Invalid items |
|---|---|---|---|
| Quantity | 0, 1, 10, 11 | 1, 10 | 0, 11 |
| Rate | 4, 5, 50, 51 | 5, 50 | 4, 51 |

Rules applied: each invalid item gets its own test case with the other input valid; valid items share test cases; a valid item counts only in a test case where every input is valid.

| Test case | Quantity | Rate | Covers | Expected |
|---|---|---|---|---|
| TC-1 | 1 | 5 | quantity 1, rate 5 | accepted |
| TC-2 | 10 | 50 | quantity 10, rate 50 | accepted |
| TC-3 | 0 | 20 | quantity 0 | rejected (quantity) |
| TC-4 | 11 | 20 | quantity 11 | rejected (quantity) |
| TC-5 | 5 | 4 | rate 4 | rejected (rate) |
| TC-6 | 5 | 51 | rate 51 | rejected (rate) |

- Minimum number of test cases = 4 invalid items + 2 (the larger number of valid items of one element) = 6.
- Coverage: BVA 8/8 = 100%; equivalence partitioning 6/6 partitions (3 per element) = 100%. The values 20 and 5 used as the "other valid input" are mid-partition values and are not coverage items.
- With 3-value BVA the items are quantity −1, 0, 1, 2, 9, 10, 11, 12 and rate 3, 4, 5, 6, 49, 50, 51, 52. Valid items: 4 per element; invalid items: 8. Minimum: 8 + 4 = 12 test cases.
- Combining two invalid values (for example quantity 0 with rate 4) would make the test pass or fail without showing which rejection caused it; do not do it.

## 6. Typical errors (practice note)

1. Listing only the valid partition's minimum and maximum. The invalid partitions have boundary values of their own (0 and 101 in section 1).
2. Computing 3-value items for the valid partition's boundaries only (giving 0, 1, 2, 99, 100, 101). The definition applies to every identified boundary value. If your organisation deliberately restricts 3-value BVA to valid partitions, state the deviation and report coverage against the full set.
3. A step that does not match the data's precision, or a neighbour computed without checking the calendar or the unit.
4. Applying BVA to unordered values, or to a "partition" with gaps.
5. Inventing a boundary for an unbounded end instead of recording the assumption.
6. Counting a valid value as exercised in a test case that also contains an invalid input.
7. Writing the expected result from what the implementation does. Take it from the test basis.
8. Treating an unclear "from … to …" as inclusive without recording it. Record a test basis defect and design for the more plausible reading.
9. Reporting coverage without numerator and denominator, or rounding 7/8 up to 100%.
