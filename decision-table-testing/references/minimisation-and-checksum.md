# Minimisation and the checksum

Read this in Step 6 of decision-table-testing, when you decide whether to minimise (collapse) the table, merge rules and verify the result. Sources: ISTQB CTFL v4.0.1 section 4.2.3 and ISTQB CTAL-TA v4.0 section 3.3.1. Statements marked "(practice note)" go beyond the syllabi.

## 1. Why and when

- The number of rules of a full table is the product of the numbers of values of its conditions. It grows exponentially with the number of conditions and values, which motivates minimisation [TA-3.3.1]. A minimised table or a risk-based selection of rules are the options when exercising every rule takes too long [FL-4.2.3].
- The starting point of minimisation is an original table; it need not be the full one. The aim is a table with fewer rules that behaves the same [TA-3.3.1].
- If the risk level associated with the table is high, do not minimise; measure coverage over the feasible columns of the full table [TA-3.3.1].
- Practice note: also avoid minimising when the actions of several rules are only assumed, when the people who will execute the tests need every combination to be visible, or when the test basis is likely to change one of the merged rules.

## 2. Procedure for merging

1. Start from the table without infeasible rules. Infeasible rules should be disregarded when merging [TA-3.3.1].
2. Find rules that have the same actions, are identical in every condition but one, and between them cover all values of that one condition. Merge them into one rule and replace the differing value by – [TA-3.3.1].
3. Repeat until no pair or group of rules qualifies. The result can depend on the order of merging and is not always optimal, so look for any further merge before accepting the result [TA-3.3.1].
4. Practice notes:
    - for a condition with more than two values, merge only a group that covers every value; a subset of the values cannot be replaced by – (keep the rules apart, or write the subset explicitly, for example "mid or high", and say so);
    - never merge a rule whose actions are assumed (A-n), so that the assumption keeps its own test;
    - when different merge orders give different rule counts, keep the order with fewer rules and record that you checked.

### Worked example (merging)

The full table in `building-the-table.md` section 3 has 8 rules. The pairs that qualify:

- R3 (T, F, T) and R4 (T, F, F): same actions (A2), differ only in C3 and cover both its values → R3-4 = (T, F, –), action A2.
- R7 (F, F, T) and R8 (F, F, F): no actions in both → R7-8 = (F, F, –), no action.
- R1 and R2 differ in A3, so they stay apart; likewise R5 and R6.

Minimised table with 6 rules:

| | R1 | R2 | R3-4 | R5 | R6 | R7-8 |
|---|---|---|---|---|---|---|
| C1 | T | T | T | F | F | F |
| C2 | T | T | F | T | T | F |
| C3 | T | F | – | T | F | – |
| A1 | X | X | | | | |
| A2 | | | X | X | X | |
| A3 | X | | | X | | |

No further pair qualifies (R2 and R6 have different actions; R3-4 and R7-8 differ in C1 but also in their actions).

### Order dependence (practice note)

Boolean conditions C1–C3 with outcome X for the combinations FFF, FFT, FTT and TTT, and outcome Y for the other four (FTF, TFF, TFT, TTF).

- Order 1: merge FFF with FFT → (F, F, –) and FTT with TTT → (–, T, T). Two rules for X.
- Order 2: merge FFT with FTT → (F, –, T). FFF and TTT are left alone. Three rules for X, and no further merge qualifies, because the rules left differ from the merged rule in more than one condition.

Both results are correct, but only the first is as small as possible. Y merges into (–, T, F) and (T, F, –).

## 3. The checksum

The checksum shows overlaps and gaps in a minimised table [TA-3.3.1].

1. Score each rule of the minimised table by how many rules of the original table it stands for. A rule with a value in every condition scores 1. Each – multiplies the score by the number of values of that condition [TA-3.3.1].
2. Add the scores. The sum is the checksum of the minimised table [TA-3.3.1].
3. Compare with the checksum of the original table [TA-3.3.1]:

| Result | Meaning |
|---|---|
| Lower than the original | the minimised table is incomplete |
| Higher than the original | some rules overlap, or extra rules exist, for example for infeasible combinations |
| Equal | expected for a correct minimisation, but equal checksums alone do not guarantee that the tables are equivalent |

Practice note on the original: the checksum of a full table is its number of rules, the product of the value counts. If you removed infeasible rules before merging, compute the original checksum from the table you merged, that is the product minus the removed rules (or compare against the product and add the removed rules to the minimised checksum). State which you did.

### Worked example (checksum)

For the 6-rule table above: R1 1, R2 1, R3-4 has one – in a Boolean condition (1 × 2 = 2), R5 1, R6 1, R7-8 2. Checksum 1 + 1 + 2 + 1 + 1 + 2 = 8, equal to the 8 rules of the original full table.

### Worked example (what the checksum can and cannot show)

Conditions: C1 (T, F) and C2 (low, mid, high). Original full table, 2 × 3 = 6 rules, with these actions:

| C1 | C2 | Action |
|---|---|---|
| T | low | A1 |
| T | mid | A1 |
| T | high | A1 |
| F | low | none |
| F | mid | A2 |
| F | high | A2 |

- Correct minimisation: (T, –) → A1 scores 3 (the – multiplies by the 3 values of C2); the three F rules stay as they are and score 1 each. Checksum 3 + 1 + 1 + 1 = 6. Equal.
- Incomplete: if (F, high) is dropped by mistake, the checksum is 5, lower than 6.
- Overlap: if a stray rule (T, high) → A1 is left in next to (T, –), the checksum is 7, higher than 6.
- Equal but wrong: replacing the three F rules by (F, –) → A2 scores 3, so the checksum is 3 + 3 = 6, equal to the original, but the rule (F, low) changed from "none" to A2. The checksum cannot see this. Always also check that merged rules had identical actions.

## 4. Review criteria

Review the table, possibly with other stakeholders, against these criteria [TA-3.3.1]:

- **Consistency:** if two different rules apply to one combination of condition values, they have the same actions.
- **Feasibility:** the table contains no infeasible rules.
- **Completeness:** no feasible combination of condition values is missing.
- **Correctness:** the rules model the intended behaviour of the system.
- In addition, rules should not overlap: for any combination at most one rule applies. Overlap can occur when the source table is already minimised or when rules were merged wrongly [TA-3.3.1].
