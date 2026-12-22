# Data-based test techniques

Read this before you enumerate partitions, boundary values, domain points, parameter combinations or random inputs. Sources: ISTQB CTFL v4.0.1 sections 4.2.1–4.2.2 and ISTQB CTAL-TA v4.0 section 3.1. Statements marked "(practice note)" are additions beyond the syllabi. Illustrations are deliberately neutral and minimal.

Data-based test techniques check that the test item handles each area of its input domain correctly (CTAL-TA 3.1). EP and BVA come from CTFL; domain testing, combinatorial testing and random testing come from CTAL-TA.

## 1. Equivalence partitioning (EP) — CTFL 4.2.1, FL-4.2.1

**Principle.** All values in one equivalence partition are expected to be processed in the same way. A defect revealed by one value of a partition should therefore be revealed by any other value of it, so one test per partition is enough.

**Procedure**

1. List the data elements of the test condition. EP applies to any data element: inputs, outputs, internal values, configuration items, interface parameters and time-related values.
2. Split the domain of each data element into partitions so that every value of a partition is expected to be processed identically. A partition can be discrete or continuous, finite or infinite, ordered or unordered.
3. Enforce the two syllabus rules: no partition is empty, and no value belongs to two partitions.
4. Practice note: check that the partitions together cover the whole domain the interface can deliver, including missing or empty values, values of the wrong type or format and over-long values.
5. Label each partition valid or invalid and state which definition you use. The syllabus accepts either reading: valid values are those the test object should process (invalid: should ignore or reject), or valid values are those whose processing the specification defines (invalid: processing not defined).
6. Give each partition an ID. The partitions are the coverage items.

**Coverage.** EP coverage = partitions exercised by at least one test case ÷ partitions identified (valid and invalid) × 100%.

**Several data elements — Each Choice coverage.** When the test item has several sets of partitions (for example several input parameters), one test case exercises one partition from each set. Each Choice coverage requires every partition of every set to be exercised at least once. It ignores combinations of partitions; use combinatorial testing (section 4) or decision tables when combinations matter.

**Practice notes**

- Combine valid partitions of different data elements freely in one test case. Give each invalid partition its own test case and keep all other data elements valid, so one rejection cannot hide another.
- Count a valid partition as exercised only by a test case in which all inputs are valid, because a rejected input may stop the other values from being processed.
- Under these two rules, the minimum number of test cases for Each Choice coverage is the largest number of valid partitions of any one data element, plus one test case per invalid partition.
- Output partitions: choose inputs that drive the output into each output partition.
- Derived values (computed from other inputs, e.g. a sum, difference or ratio): partition the derived value, then choose source input values that produce each representative and boundary value, and list them as test data. When the test basis states the partitions as expressions over the source variables, or a defect could lie in which variables the computation uses, apply domain testing (section 3) to the source variables.
- If a valid range is processed differently in sub-ranges (different results, rates, messages), each sub-range is its own partition.
- Do not invent partitions for values the interface cannot produce; if unsure, record an assumption.

**Partition table template** (one table per data element; state its name, type, unit and step above the table)

| Coverage item | Partition (exact definition) | Valid or invalid | Representative value → expected processing (B-n) |
|---|---|---|---|
| CI-1 | ... | ... | ... |

## 2. Boundary value analysis (BVA) — CTFL 4.2.2, FL-4.2.2

**Applicability.** BVA exercises the boundaries of equivalence partitions. It applies only to ordered partitions in which every value lying between two members of a partition is itself a member. Unordered partitions (for example a set of named options) get EP only.

- Practice note: if one logical partition has gaps (for example values 1–10 and 20–30 processed alike), split it into gap-free partitions before applying BVA.

**Boundary values** are the minimum and the maximum value of each partition, for valid and invalid partitions alike. BVA targets defects where an implemented boundary sits above or below its intended position, or is missing.

**Step (practice note).** A neighbour is the closest value at the precision of the data: 1 for integers, 0.01 for values with two decimal places, one character for a length, one unit of the stated resolution for dates and times. Take the step from the test basis or the data type. If neither gives it, assume the step that best fits the wording and record the assumption.

### 2.1 2-value BVA

- Coverage items: for each boundary value, the boundary value itself and its closest neighbour belonging to the adjacent partition.
- That neighbour is the boundary value of the adjacent partition, so the set of coverage items equals the set of all identified boundary values.
- Coverage = boundary values exercised ÷ boundary values identified × 100%.

### 2.2 3-value BVA

- Coverage items: for each boundary value, the boundary value itself and both of its neighbours (one step below and one step above). Some coverage items are therefore not boundary values.
- Count each distinct value once (practice note: the syllabus measures coverage over the identified boundary values and neighbours as one set).
- Coverage = distinct boundary values and neighbours exercised ÷ distinct boundary values and neighbours identified × 100%.
- 3-value BVA is more rigorous and can reveal defects that 2-value BVA misses. Illustration (the CTFL 4.2.2 example): a decision intended as `x ≤ 10` but implemented as `x = 10` gives correct results for both 2-value items (10 and 11) but a wrong result for 9, which only 3-value BVA requires.

### 2.3 Procedure

1. Confirm the EP partitions are ordered and gap-free. Fix and state the step.
2. List the boundary values: the minimum and maximum of every partition, where they exist.
3. Unbounded ends (practice note): an end with no stated limit has no boundary value. If the data type, storage or interface imposes a limit (maximum length, largest representable number, earliest allowed date), treat that limit as a boundary value and cite its source; otherwise record an assumption and an open question.
4. Build the coverage items for the selected variant (2.1 or 2.2) and remove duplicates.
5. Practice note: if a neighbour cannot exist in the domain (for example a negative length), drop it, say so, and leave it out of the denominator.
6. Each BVA value also belongs to a partition, so BVA test cases also exercise EP coverage items. Practice note: record both in the coverage table.
7. Several data elements (practice note): vary one data element's boundary values at a time and hold the others at valid values. If partitions are defined by expressions over several variables, use domain testing (section 3) instead.

### 2.4 Illustrations

Integer input; valid 1–100; partitions P1 ≤ 0 (invalid), P2 1–100 (valid), P3 ≥ 101 (invalid); step 1; no type limits considered.

| Boundary value | Partition | 2-value coverage items | 3-value coverage items |
|---|---|---|---|
| 0 | P1 maximum | 0, 1 | −1, 0, 1 |
| 1 | P2 minimum | 1, 0 | 0, 1, 2 |
| 100 | P2 maximum | 100, 101 | 99, 100, 101 |
| 101 | P3 minimum | 101, 100 | 100, 101, 102 |
| Distinct coverage items | | 0, 1, 100, 101 (4) | −1, 0, 1, 2, 99, 100, 101, 102 (8) |

- Decimal value with two decimal places; valid 0.01–999.99; step 0.01; partitions ≤ 0.00 (invalid), 0.01–999.99 (valid), ≥ 1000.00 (invalid). Boundary values: 0.00, 0.01, 999.99, 1000.00. 2-value items: those four values. 3-value items: −0.01, 0.00, 0.01, 0.02, 999.98, 999.99, 1000.00, 1000.01.
- Text whose length must be 1–20 characters; step 1 character. Partitions: length 0 (invalid; its minimum and maximum are both 0), 1–20 (valid), ≥ 21 (invalid). Boundary values: 0, 1, 20, 21. 3-value items: 0, 1, 2, 19, 20, 21, 22 — the neighbour −1 of 0 cannot exist and is dropped (practice note).

### 2.5 Frequent errors to check against (practice note)

- Listing only the valid partition's minimum and maximum (1 and 100) as 2-value items and forgetting the adjacent boundary values of the invalid partitions (0 and 101).
- Computing 3-value items for the valid partition's boundary values only (giving 0, 1, 2, 99, 100, 101). The definition applies to every identified boundary value, including those of invalid partitions. If an organisation deliberately restricts 3-value BVA to the valid partition, state that as a deviation and report coverage against the full set.
- Using a step that does not match the precision of the data.
- Applying BVA to unordered values.

## 3. Domain testing — CTAL-TA 3.1.1, TA-3.1.1

Domain testing extends EP and BVA to partitions over one or more interacting variables, where each partition is defined by atomic conditions combined with Boolean operators (AND, OR, NOT). It targets defects in how partitions are implemented, such as a wrong relational operator or a wrong constant.

**Borders.** Each atomic condition defines one border of the partition.

- Closed border: relational operator ≤, ≥ or =.
- Open border: relational operator <, > or ≠.

**Point types** (each type is relative to one border, so a point may be ON for one border and IN for another; distances use the given precision):

| Point | Closed border | Open border |
|---|---|---|
| ON | lies on the border | lies inside the partition, closest to the border |
| OFF | lies outside the partition, closest to the border | lies on the border |
| IN | inside the partition and not an ON point | same |
| OUT | outside the partition and not an OFF point | same |

**Coverage criteria**

| Border operator | Simplified domain coverage | Reliable domain coverage |
|---|---|---|
| <, ≤, >, ≥ | 1 ON + 1 OFF | 1 ON + 1 OFF + 1 IN + 1 OUT |
| = | 1 ON + 2 OFF, on different sides of the border | same as simplified |
| ≠ | 1 OFF + 2 ON, on different sides of the border | same as simplified |

- Each OFF point must be as close as the precision allows to its corresponding ON point.
- The number of coverage items grows linearly with the number of borders. Reduce it by sharing points: one IN point can serve all borders of a partition, and the ON/OFF pair of a border can serve as the OFF/ON pair of the adjacent partition's border.
- Reliable domain coverage needs slightly more coverage items than simplified domain coverage but detects considerably more domain defects. Practice note: prefer it at higher risk levels.
- Coverage = required points exercised ÷ required points × 100% (practice note: the general coverage definition applied to these coverage items).

**Procedure**

1. Write each partition as a Boolean expression of atomic conditions; list its borders and classify each as open or closed.
2. Fix the precision of every variable involved.
3. For each border, choose the points the selected criterion requires; then share points where the rules above allow.
4. Determine the expected result of each point from the test oracle (inside or outside the partition, and what processing follows).

**Illustrations**

- One variable, integer x, partition 1 ≤ x ≤ 100: borders x ≥ 1 (closed) and x ≤ 100 (closed). Simplified: ON 1 / OFF 0 and ON 100 / OFF 101 — the same values as 2-value BVA. Reliable adds one shared IN point (e.g. 50) and one OUT point per border (e.g. −20 beyond x ≥ 1 and 150 beyond x ≤ 100).
- Open border, integer x, partition x > 0: ON = 1 (inside, closest to the border), OFF = 0 (on the border).
- Two integer variables, partition a + b ≤ 10 (closed): ON (4, 6); OFF (4, 7), the closest outside point to that ON point; IN (2, 3); OUT (9, 9).

## 4. Combinatorial testing — CTAL-TA 3.1.2, TA-3.1.2

Combinatorial testing targets interaction failures: failures triggered by specific combinations of parameter values. Most failures need only one parameter value, or an interaction among a few parameters, to be triggered; this is why pairwise testing is effective.

**Model**

- A parameter-value pair is a parameter together with one of its values, e.g. (P1, v2).
- Two uses: combinations of configuration parameters (the same test case is run on each configuration), or combinations of input values (each combination becomes part of a complete test case).
- Reduce many values with EP first: use one value per partition. Capture parameters and values in a classification tree or feature model if helpful.
- Record constraints between values, invalid or infeasible combinations, and combinations known to be problematic, which you add manually.
- Practice note: keep invalid partitions out of the combinatorial model and test them separately, one invalid value per test case (section 1).

**Coverage criteria**

- Base choice coverage: choose a base value for each parameter (the value considered most important; base choice assumes some values matter more than others). The base coverage item is the combination of all base values. Each further coverage item takes the base combination and replaces the base value of one parameter with one of its non-base values. Number of coverage items = 1 + Σ(nᵢ − 1), where nᵢ is the number of values of parameter i (derived from the definition).
- Pairwise coverage: the coverage items are all pairs of parameter-value pairs for any two different parameters. Number of coverage items = Σ over all parameter pairs (nᵢ × nⱼ), minus infeasible pairs (derived from the definition). Any test suite needs at least as many test cases as the product of the two largest nᵢ (practice note). Finding a minimal pairwise test suite is generally hard; a generator tool may be used.
- Stronger criteria (n-wise, all combinations) are indicated when the risk level is higher; always weigh coverage strength against test effort (CTAL-TA 3.5.1).

**Coverage** (practice note) = coverage items exercised ÷ feasible coverage items × 100%. List excluded infeasible items separately.

**If a tool generated the combinations** (CTAL-TA 3.5.2): verify the generated suite against the coverage items yourself, and check for test conditions the model does not represent.

**Illustration.** Three parameters with 3, 2 and 2 values. Base choice: 1 + 2 + 1 + 1 = 5 coverage items. Pairwise: 3×2 + 3×2 + 2×2 = 16 pairs; at least 3×2 = 6 test cases are needed.

## 5. Random testing — CTAL-TA 3.1.3, TA-3.1.3

- Select test inputs randomly from the input domain according to a stated probability distribution: an operational profile for validation, a usage-agnostic distribution for verification to avoid bias.
- Unguided random testing keeps the distribution fixed; guided random testing (e.g. adaptive random testing) adjusts it based on the values already selected so that the domain is covered more evenly.
- Expected results most often need an automated test oracle (see test-case-specification.md). Practice note: metamorphic relations or property checks are common choices.
- There are no recognised coverage criteria, so exit criteria can only use the number of tests, testing time or similar measures. Report the distribution, the number of tests, the oracle and the stop rule. Practice note: record the random seed so failures can be reproduced.
- Strengths: large volumes of test data at low cost, useful with limited domain knowledge, avoids tester bias, gives probabilistic insight into reliability.
- Limitations: ignores data semantics, can miss meaning-dependent defects, generates redundant tests, depends on an automated test oracle, and random outputs can make test results inconsistent. Use it to complement, not replace, EP, BVA and domain testing where a specification exists (practice note).
