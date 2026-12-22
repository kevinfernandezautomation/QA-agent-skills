# Dataset constraint catalogue and check specification

Read this at step 4 of the workflow. Source: ISTQB CT-AI v2.0 sections 5.1.5 (AI-5.1.5), 5.1.7 and 3.2.1. Statements marked "(practice note)" go beyond the syllabus.

Dataset constraint testing checks that the data obeys predefined rules, so that the data is internally consistent and has integrity. The constraints act as a logical model of the dataset. Many of them are found in database schemas; add rules from the data dictionary and from domain knowledge.

## 1. Constraint catalogue [AI-5.1.5]

| Class | Constraint | It tests that … | Parameters | Neutral example |
|---|---|---|---|---|
| Single-value | Missing | no required value or attribute is absent | required attributes, accepted null markers | every record has a value for "country" |
| Single-value | Range | a value lies in the allowed interval | minimum, maximum, step | "age" is a whole number from 0 to 120 |
| Single-value | Type | a value has the declared type | type, format | "quantity" is an integer, not text and not a decimal |
| Multi-value | Sum | the total over instances equals, exceeds or does not exceed a limit | attribute, grouping, operator, limit | the shares in each basket add up to 100 |
| Multi-value | Count | the number of non-null values (per attribute or per instance) equals, exceeds or does not exceed a limit | attribute or record group, operator, limit | each customer has at most 5 delivery addresses |
| Multi-value | Duplicate | identical or near-identical values or instances occur no more often than allowed (often zero) | attributes compared, similarity threshold, allowed count | no two records share the same transaction identifier |
| Multi-value | Useful | an attribute has repeated values; an attribute that is unique per record (an identifier or a timestamp) gives the model no pattern to learn | minimum repeat share | "postcode" repeats; "row id" does not and is excluded from features |
| Multi-value | Outlier | statistical outliers are identified | method, threshold | order amounts far outside the usual spread are listed |
| Comparison | Greater than | one attribute's value exceeds the value of another attribute in the same instance | the two attributes, operator | "end date" is later than "start date" |
| Comparison | Correlate | two attributes move together as the domain says | attributes, expected direction, strength threshold | larger "floor area" goes with higher "price" |

## 2. Constraint specification template

One row per rule (practice note). A rule that cannot be written in this form is not yet testable.

| Field | Content |
|---|---|
| ID | C-n |
| Attribute(s) | names from the data dictionary |
| Class and constraint | e.g. Single-value / Range |
| Rule text | one unambiguous sentence in terms of the data |
| Parameters | limits, type, method, threshold, with units |
| Source | schema, data dictionary, domain expert, regulation, derived by EDA |
| Datasets | D-n list; apply to every split and to operational data unless stated |
| Severity | high (training would learn a wrong pattern or break), medium, low |
| Action on violation | reject record, repair, flag for review, stop the pipeline |

## 3. Deriving the rules (practice note)

For each attribute, ask in this order and write a rule for every "yes":
1. May it be absent? If not, write Missing. State which markers count as absent (empty, "N/A", a sentinel number).
2. What type and format does it have? Write Type.
3. What interval or set of values is valid? Write Range, including units and the smallest increment of the data.
4. Must it be unique, or limited in repeats? Write Duplicate, Count or Useful.
5. Does it depend on another attribute or on other instances? Write Greater than, Correlate or Sum.
6. Would an extreme value be suspicious rather than invalid? Write Outlier and decide who reviews the hits.

The CT-AI hands-on exercise for input data testing centres on missing data, duplicates and outliers in a tabular dataset [CT-AI 5.1.7]. Start with these three whenever time is short.

## 4. Notes on duplicates and outliers (practice note)

- Exact duplicates: compare all attributes, or the key attributes. Near duplicates: compare after normalising case, spacing and formatting, or by a similarity measure for text and images. State the threshold.
- Duplicates matter most across splits: the same item in training and test data inflates test results (see the split checks in representativeness-labels-and-bias-tests.md).
- Outliers: two common detection rules are a value beyond 1.5 times the interquartile range from the quartiles, and a value more than 3 standard deviations from the mean. Choose one, state it, and have a domain expert decide whether a hit is an error, a rare but valid case (keep it, since the test set should include less common cases) or noise.
- Never delete rows silently. Log what was removed or repaired and why, so that data preparation stays reproducible.

## 5. Result record

| Rule | Dataset | Checked | Violations | Rate | Example (anonymised) | Class of cause | Verdict |
|---|---|---|---|---|---|---|---|
| C-3 | D-1 | 10 000 | 0 | 0% | none | – | pass |

Verdict: pass (no violation), fail (violation of a high-severity rule, or a rate above the agreed limit), warn (violations that do not stop training). When the checker is not executed, write "not executed" in the Checked column and leave the rest empty.

## 6. Worked example (illustrative values)

Data: a tabular dataset D-1 for predicting whether a loan is repaid, 10 000 rows. Attributes: `applicant_id`, `age`, `income`, `loan_start`, `loan_end`, `employment_years`, `defaulted` (label, yes or no).

| Rule | Class | Rule text | Result on D-1 |
|---|---|---|---|
| C-1 | Missing | `income` and `defaulted` are never empty | 212 empty `income` values (2.1%) → fail |
| C-2 | Type | `employment_years` is a number | 14 values contain text such as "ten" → fail |
| C-3 | Range | `age` between 18 and 100 | 3 values below 18 → fail (high), 0 above 100 |
| C-4 | Duplicate | `applicant_id` occurs once | 41 repeated identifiers → warn, check whether they are the same person |
| C-5 | Greater than | `loan_end` is later than `loan_start` | 9 violations → fail |
| C-6 | Useful | `applicant_id` has no repeated values | confirmed unique → exclude from features |
| C-7 | Outlier | `income` beyond 3 standard deviations | 58 hits → expert review |
| C-8 | Correlate | higher `employment_years` goes with equal or lower default rate | trend present → pass |

Interpretation: C-1, C-2, C-3 and C-5 are data defects to repair at the source or in the pipeline; C-4 and C-7 need a decision by a domain expert; C-6 is a design decision about features. Re-run all rules after the repair and compare the counts.
