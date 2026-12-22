# Data requirements and sources

Read at Steps 2 and 4 of the workflow. Citations: [TA-1.3.5] test data requirements, [TA-1.3.1] high-level and low-level test cases, [TA-1.3.4] test oracle, [FT-4.3] data privacy and protection, plus the technique objectives named below. Statements marked "(practice note)" go beyond the syllabi. All values below are artificial illustrations.

## 1. Requirement attributes

Fill one row per data group. The aspects follow the syllabus list of test data requirements [TA-1.3.5]; the "Questions" column is a practice note.

| Attribute | What to state | Questions |
|---|---|---|
| Purpose | Preconditions and expected results that depend on data; system state and configuration (for example system date and time); user permissions; relations between products, departments, categories | What must exist before the test starts? Which values decide the expected result? |
| Coverage criteria | Valid and invalid values that satisfy the coverage criteria of the technique, including data for negative tests | Which coverage items need which values? |
| Format | Structured formats where data is managed systematically, for example CSV, JSON, XML or a database | Who or what consumes the data: a person, a script, an interface? |
| Dependencies | Data that can only be created through a series of steps | In what order must records be made? |
| Similarity with production | How closely the data must resemble real data | Does the test depend on real-world messiness, volume or distribution? |
| Confidentiality | Sensitivity and the protection needed | Is any element personal, financial or secret? |
| Availability | Where the data comes from; whether a missing service must be simulated | Is the source reachable in the test environment? |
| Time sensitivity and aging | Dates, expiry, sequences; behaviour with outdated data | Which values go stale, and when? |
| Traceability | Link to test cases and test basis | Which tests break if this data changes? |
| Maintainability | Separation of data from test logic; no hard-coded values | Can the data be changed without editing test steps? |
| Volume and uniqueness (practice note) | How many records; which values must be unique or single-use | How much is consumed per run? |

## 2. Deriving concrete values from the technique

High-level test cases give data classes; low-level test cases need concrete values [TA-1.3.1]. Take the values from the coverage items; do not invent them.

| Technique | Data it asks for | Illustration (age field accepting 18 to 65, whole numbers) |
|---|---|---|
| Equivalence partitioning [FL-4.2.1] | One representative value per partition, valid and invalid | 10 (below), 40 (valid), 80 (above) |
| Boundary value analysis [FL-4.2.2] | The boundary values and neighbours, per the 2-value or 3-value rule chosen | 17, 18, 65, 66 (2-value) |
| Domain testing [TA-3.1.1] | On, off, in and out points for each border | As defined by the border expression |
| Combinatorial testing [TA-3.1.2] | One value per parameter in each combination, after equivalence partitioning has reduced the values | Pairs of (account type, channel, currency) |
| Decision table, state transition (see test-design) | Data that sets every condition, and the start state for each sequence | A customer record in the state "suspended" |
| Random inputs [TA-3.1.3] | A defined generator, distribution and seed, and a way to determine the expected result | Values drawn from a stated range with a recorded seed |

Also state:
- the data for the expected result, so that the oracle can decide pass or fail [TA-1.3.4];
- data that is neutral and valid for every field the test does not target, so an invalid value is not masked by another one (practice note);
- negative data: wrong type, wrong format, missing, too long, special characters, duplicates (practice note).

## 3. Source selection

Compare the options on the aspects the syllabus gives: similarity with production, variability, confidentiality, availability [TA-1.3.5, FT-4.3].

| Source | Strength | Weakness | Use when |
|---|---|---|---|
| Hand-made synthetic | Full control; exact values for boundaries and rare cases; no privacy risk | Effort; may not look like real data | Small sets, technique-derived values, negative tests |
| Generated synthetic | Volume and controlled variability; repeatable with a seed | Only as realistic as the model; may miss real-world defects [TA-1.3.5] | Large volumes, performance, stress, random inputs |
| Production copy, masked or anonymised | Realistic structure, distribution and outliers | Privacy risk if masking is weak; masking can break relations and formats | Realism matters and strict controls exist [FT-4.3] |
| Production copy, pseudonymised | Keeps referential integrity; identifiers replaced [TA-1.3.5] | Re-identification risk remains; the mapping needs protection | Data relations must stay intact |
| Subset of a masked copy | Smaller, faster, still realistic | May lose rare combinations | Limited storage or time |
| Data from another test level or earlier run | Cheap | Unknown state, hidden dependencies | Only with a stated state and a reset |
| Simulated services or sources | Data for unavailable or restricted external systems [TA-1.3.5] | Simulation can differ from the real service | Dependencies outside the test environment |
| Raw production data | Maximum realism | Highest privacy and security risk | Avoid; only under strict controls with strong masking or anonymisation [FT-4.3] |

Decision guide (practice note):
1. Can the tests be satisfied with hand-made or generated synthetic data? Use it.
2. Does the test need realism that synthetic data cannot give (messy values, real distributions, volumes)? Consider a masked or anonymised copy, with the protection in references/data-protection.md.
3. Does the data refer to another system that is unavailable? Simulate the service or provide fixed responses.
4. Is the data legally or contractually off limits? Use synthetic data, whatever the effort.

Personas help synthetic data reflect different users and their behaviour [TA-1.3.5]: define a few named profiles (for example "new customer with one account", "long-standing customer with many closed accounts") and derive records from them.

## 4. Data set specification template

```markdown
### DS-<n> <name>
- Purpose: <preconditions and expected-result data it supports>
- Used by: <test cases, test conditions>; coverage items: <CI-IDs>
- Contents: <entities, record counts, field rules; valid and invalid values and why>
- Source and method: <synthetic by hand / generated with <rule and seed> / masked copy of <class of data>>
- Sensitivity class and protection: <class; rules from the protection table>
- Format and location: <CSV / JSON / XML / database table; where it is stored; version>
- Dependencies and order: <what must exist first>
- Time sensitivity: <fixed dates or relative offsets; expiry>
- Setup / reset / refresh: <see plan>
- Validation checks: <counts, uniqueness, references, boundaries present, no real personal data>
- State: specified / created / verified
```

## 5. Rules for illustrations in outputs (practice note)

- Use obviously artificial values: names such as "Test User 001", email addresses at a reserved example domain, account numbers from a documented fictitious range, and card or document numbers that are known to be invalid.
- Never reproduce a real person's data, even from a pasted sample; replace it and mention that it was replaced.
