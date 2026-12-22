---
name: test-data
description: Specifies, sources, protects and plans the test data that test conditions and test cases need. Derives data requirements (purpose, coverage criteria, valid and invalid values, format, dependencies, volume, time sensitivity), chooses between synthetic, generated, masked, pseudonymised or anonymised data and simulated services, applies data privacy and data protection rules, and plans setup, reset, refresh and retirement of the data. Use when asked "what test data do we need", "create test data for these tests", "test data requirements", "test data strategy", "can we use production data", "mask or anonymise the data", "synthetic data", "data for the test environment", "reset or refresh test data", "GDPR in testing" or "data keeps running out or going stale". Does not design the test cases themselves; hands that off to test-design.
metadata:
  title: "Test Data"
  activity: "Test analysis & design"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CTAL-TA v4.0; ISTQB CTFL v4.0.1; ISTQB CT-FT v1.0"
  glossary: "ISTQB Glossary terminology"
  summary: "Specifies the data each test needs, picks safe sources, protects personal data, and plans setup, reset and refresh."
---
# Test Data

Make sure every test has the data it needs, in a form that is safe to use and easy to maintain. Specify the data requirements per test condition and test case, choose a source for each requirement (synthetic, generated, masked or other), protect personal and confidential data, and plan how the data is set up, reset and refreshed. During test design the test analyst identifies and requests test data that may need preparation or provisioning; the data must be fit for purpose for the test objectives [TA-1.3.5, TA-1.2.3].

Citations in square brackets name the syllabus learning objective or section a statement is based on, for example [TA-1.3.5] or [CTAL-TA 1.3.5]. Statements marked "(practice note)" are practical guidance added beyond the syllabi.

## When to use

- A user asks what data a set of tests, a test level or a release needs, or asks for the test data of given test cases [TA-1.3.5].
- Test data must be created, generated, selected, masked, anonymised, pseudonymised or loaded, or a source must be chosen between production-derived and synthetic data.
- Someone proposes copying production data to a test environment and the privacy and data protection implications must be assessed [FT-4.3].
- Tests fail or are blocked because data is missing, used up, stale, shared between testers or inconsistent across systems.
- A data plan is needed: setup before a run, reset after a run, refresh across cycles, ownership and retention.
- Existing test cases hold hard-coded values that should be separated from the test logic [TA-1.3.5].

## When not to use

- The need is to choose test techniques and derive test cases with coverage items → use **test-design**. This skill starts from its test cases and conditions and returns the data requirements; the two exchange information (concrete values come from the technique).
- The need is to decide what to test or to review the test basis → use **test-analysis**.
- The need is to find where privacy risk is highest across the product → use **risk-based-testing** (and a security skill from the catalogue for security tests); this skill handles the data in the test environment.
- The need is the test environment itself (hardware, tools, venue) beyond the data in it → treat it as a test environment requirement [TA-1.3.3] and keep only the data part here.
- The need is to build data for training or evaluating a machine learning model → use **ml-data-testing**.

## Inputs

Required: **test conditions or test cases** (or a description of the tests planned) that consume data. Use the rest when available; when something is missing, record an assumption and continue (practice note).

| Input | Used in | If missing (practice note) |
|---|---|---|
| Test conditions, test cases, techniques and coverage items | Steps 1, 2 | Derive data classes from the test basis; mark them as inferred |
| Data model: entities, fields, types, limits, relationships, reference data | Steps 2, 6 | Infer from the test basis; state each assumed type and limit |
| Test environment, test level and which systems are included or simulated | Steps 4, 6, 7 | Assume one shared, non-production environment |
| Privacy, security and regulatory requirements; internal data policies | Steps 3, 5 | Assume personal and financial data are regulated; no production data in test |
| Availability and nature of production data | Step 4 | Assume none is available; use synthetic data |
| Existing test data, scripts, generators and data tools | Steps 4, 6 | Assume none |
| Execution plan: testers in parallel, automation, number of cycles, dates | Step 7 | Assume one tester and one cycle |

Decide the mode: **execute mode** when you can reach a database, files or tools to create, inspect or load data; **design-only mode** when you can only specify. In design-only mode, deliver specifications, rules and checks and mark all data "not created". Do not claim a data set exists or was verified when it was not.

## Workflow

### 1. Take stock of the data consumers

- List the test conditions and test cases that need data, with the technique and coverage items each one uses. Test data for high-level test cases is a requirement; low-level test cases carry concrete values [TA-1.3.1].
- Group them by data entity (customer, account, order, product, configuration, reference table) so that one data set can serve many tests (practice note).
- Note the test level and test type, since they decide the realism and the amount of data needed [TA-1.3.3].

### 2. Specify the data requirements

Use references/data-requirements-and-sources.md. For each group, state the requirements along the key aspects of test data [TA-1.3.5]:

- **Purpose**: the preconditions and expected results that depend on data, the system state and configuration (for example system date and time), user permissions, and relations between objects such as products, departments and categories.
- **Coverage criteria**: the data must match the coverage criteria of the chosen technique, and include invalid data for negative tests as well as valid data [TA-1.3.5, FL-4.2.1, FL-4.2.2]. Take concrete values from the technique, such as partitions, boundary values, domain points or parameter combinations [TA-3.1.1, TA-3.1.2].
- **Data format**: structured formats such as CSV, JSON, XML or a database where the data is managed systematically.
- **Dependencies**: data that must be created in a series of steps, and the order.
- **Similarity with production data** and **time sensitivity and data aging**.
- **Traceability** to the test cases and **maintainability**.
- Add the data needed for the expected result: the test oracle can only decide pass or fail if the input data lets the expected result be worked out [TA-1.3.4].

### 3. Classify the data by sensitivity

Use references/data-protection.md.

- Classify each data element by sensitivity so that suitable controls apply: personal data, financial data, credentials and secrets, confidential business data, public or non-sensitive [FT-4.3].
- Sensitive test data such as personal information needs protection, and data protection regulations (for example GDPR or HIPAA) must be observed where they apply [TA-1.3.5].
- Record the rule per class: which sources are allowed, who may access, how long it may stay in the test environment, and how it is removed.

### 4. Choose the source for each requirement

Use the decision guide in references/data-requirements-and-sources.md.

- Production data reflects the real world but may lack variability; synthetic data allows controlled variability, should reflect key aspects of production patterns, distributions and outliers, and may miss defects that only real-world data exposes [TA-1.3.5]. Where no production data exists, make synthetic data reflect realistic business and technical scenarios; personas help to cover diverse user behaviour [TA-1.3.5].
- Real production data should be avoided unless it is strongly masked or anonymised under strict controls; where possible use synthetic, anonymised, pseudonymised or masked data [FT-4.3]. Pseudonymised data replaces personal information with artificial identifiers; anonymised data removes identifiable information about individuals [TA-1.3.5].
- Where a service or data source is missing or not accessible, service virtualisation can simulate it [TA-1.3.5].
- Where tools generate data automatically, check the result against the requirements: generation is only as good as the model behind it [TA-3.5.2]. Random inputs have benefits and limits, and the expected result must still be determined [TA-3.1.3, TA-1.3.4].
- Record the chosen source, the reason and the residual risk (for example "synthetic: may not show defects caused by real-world messiness").

### 5. Design the protection of the data

- For every data set derived from production, define the masking, pseudonymisation or anonymisation rules and what must stay intact so the data remains usable: formats, uniqueness, relationships between records, distributions [FT-4.3].
- Define access restriction to authorised people, retention for the required period only followed by secure removal, and protection of logs and monitoring outputs so confidential data is not shown in plain text [FT-4.3].
- Never place real personal or confidential data in test cases, outputs, defect reports or logs (practice note).
- Where tests themselves cover privacy, include the areas the finance syllabus lists, such as data visibility by role, use for authorised purposes only, retention and deletion rules, controlled sharing through interfaces, and access logging [FT-4.3].

### 6. Plan the creation and preparation

- Say how each data set is made: written by hand, produced by a generator or script, loaded from a masked copy, or built by test steps through the application (practice note).
- For dependent data, give the creation order and the preconditions of each step [TA-1.3.5].
- Add validation checks for the data: counts, uniqueness, valid references between records, values at the boundaries required, absence of real personal data (practice note). The data must be fit for purpose [TA-1.2.3].
- For data that crosses systems, plan data that can be reconciled between the systems: shared keys, known totals, agreed tolerances [FT-4.1, FT-4.2] (practice note on mechanics).
- Where low-level test cases need many values, keep the data apart from the test logic, avoid hard-coded values and refer to data by identifier [TA-1.3.5, TA-1.3.2].

### 7. Plan setup, reset and refresh

Use references/setup-reset-refresh.md.

- **Setup**: steps that establish the initial preconditions, such as loading data from a repository; they belong in the test procedure [TA-1.2.3].
- **Reset**: steps after execution that restore database, environment and system [TA-1.2.3]. Decide per data set whether reset means restore from backup, delete created records, or re-run setup.
- **Refresh**: when data is renewed (per run, per cycle, per release), who does it, and how masked copies are re-masked. The environment requirements should cover backup and restore [TA-1.3.3].
- **Aging and time**: outdated or time-sensitive data can alter system behaviour in unexpected ways, so use relative dates or move the system clock where possible [TA-1.3.5].
- **Sharing**: assign data ownership so parallel testers and automated runs do not consume or corrupt each other's data (practice note).

### 8. Make the data traceable and maintainable

- Give each data set an ID and trace it to the test cases that use it and to the requirement, test condition or coverage item it supports [TA-1.3.5].
- Store the specification, generators and data files in version control or configuration management together with the test cases, so data and tests change together [FL-5.4.1].
- Record data set IDs and versions in execution logs and defect reports so failures can be reproduced [FL-5.5.1].
- Use test data management tooling where it exists to create and maintain data and to protect sensitive values [TA-1.3.7]; describe the need, not a product.

### 9. Verify readiness and hand over

- Check each requirement has a source, a data set (or a creation plan) and a protection rule; each test case has the data it needs.
- Run or specify a readiness check: a smoke test of the test environment and the data before the main execution [TA-1.2.3].
- Report what is ready, what is missing and what is assumed, then write the output below.

## Output format

```markdown
# Test data plan — <test object> (<test level>)

## Summary
- Mode: execute / design-only
- Data sets: <n> specified (<n> synthetic, <n> generated, <n> masked or anonymised copies, <n> simulated); <n> created and verified
- Sensitive classes handled: <list>; production data used: none / masked, with controls
- Test cases covered: <n> of <n>; gaps: <n>
- Status: AI-generated draft; verify with ai-testware-review before use

## 1. Data consumers
| Test condition or case | Technique and coverage items | Data entity | Data set |
|---|---|---|---|

## 2. Data requirements
| ID | Purpose (preconditions, state, expected result) | Coverage criteria (valid and invalid) | Format | Dependencies | Volume | Time sensitivity | Traces to |
|---|---|---|---|---|---|---|---|

## 3. Classification and protection rules
| Data element | Class | Allowed sources | Protection | Access | Retention and removal |
|---|---|---|---|---|---|

## 4. Sources
| Data set | Source | Reason | Residual risk |
|---|---|---|---|

## 5. Data set specifications
### DS-1 <name>
- Content and rules: <values, ranges, generation or masking rules>
- Created by: <method>; validation: <checks>; state: specified / created / verified

## 6. Setup, reset and refresh plan
| Data set | Setup | Reset | Refresh | Owner | Aging handling |
|---|---|---|---|---|---|

## 7. Traceability and readiness
- Data set to test case matrix: <list>; readiness check: <result or "not run">

## Assumptions & open questions
- **A-1**: <assumption>. Why: <gap>. Affects: <DS or test cases>
- **Q-1**: <question>. Affects: <...>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] Every test case that needs data is linked to a data set, and every data set to a requirement.
- [ ] Requirements cover valid and invalid data and match the coverage criteria of the technique used; concrete values are derived, not guessed.
- [ ] Each data element is classified by sensitivity, and each class has a rule for source, access, retention and removal.
- [ ] No real personal or confidential data appears in the output; examples use clearly artificial values.
- [ ] Each source choice states a reason and a residual risk; production-derived data is only masked, anonymised or pseudonymised, under stated controls.
- [ ] Masked data keeps what the tests need (formats, uniqueness, relationships, distributions); this is stated.
- [ ] Dependent data has an order; setup, reset and refresh are defined; time-sensitive data is handled.
- [ ] Test data is separate from test logic and traceable by ID and version.
- [ ] In design-only mode nothing is stated as created or verified.
- [ ] After the title line the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Data consumers | CTAL-TA 1.2.2, 1.3.1; CTFL 4.1 | TA-1.2.2, TA-1.3.1 |
| 2 Requirements | CTAL-TA 1.3.4, 1.3.5, 3.1; CTFL 4.2 | TA-1.3.4, TA-1.3.5, TA-3.1.1, TA-3.1.2, FL-4.2.1, FL-4.2.2 |
| 3 Classification | CTAL-TA 1.3.5; CT-FT 4.3 | TA-1.3.5, FT-4.3 |
| 4 Sources | CTAL-TA 1.3.5, 3.1, 3.5; CT-FT 4.3 | TA-1.3.5, TA-3.1.3, TA-3.5.2, FT-4.3 |
| 5 Protection | CT-FT 4.3 | FT-4.3 |
| 6 Creation and preparation | CTAL-TA 1.2.3, 1.3.2, 1.3.5; CT-FT 4.1, 4.2 | TA-1.2.3, TA-1.3.2, TA-1.3.5, FT-4.1, FT-4.2 |
| 7 Setup, reset, refresh | CTAL-TA 1.2.3, 1.3.3, 1.3.5 | TA-1.2.3, TA-1.3.3, TA-1.3.5 |
| 8 Traceability, maintenance | CTAL-TA 1.3.5, 1.3.7; CTFL 5.4, 5.5 | TA-1.3.5, TA-1.3.7, FL-5.4.1, FL-5.5.1 |
| 9 Readiness | CTAL-TA 1.2.3 | TA-1.2.3 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **test-design**: supplies the test cases, techniques and coverage items the data must satisfy, and receives the concrete values.
- **test-analysis**: supplies test conditions and traceable test basis elements; data questions that reveal test basis gaps go back to it.
- **risk-based-testing**: sets how much realism and volume are worth paying for, from the product risks.
- **regression-testing**: use it when data must be kept stable and refreshed for suites that run many times.
- **defect-reporting**: includes the data set ID and version in each defect report so failures can be reproduced.

## References

| File | Read when |
|---|---|
| references/data-requirements-and-sources.md | Steps 2 and 4: requirement attributes, deriving values from techniques, source selection and data set specification. |
| references/data-protection.md | Steps 3 and 5: sensitivity classes, masking and pseudonymisation methods, retention, access, logs and privacy checks. |
| references/setup-reset-refresh.md | Steps 6, 7 and 9: creation order, validation checks, setup, reset, refresh, aging, sharing and the readiness check. |
