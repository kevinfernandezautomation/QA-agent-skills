# Test case specification, test oracles, test data and coverage reporting

Read this during Steps 5–9 of the workflow. Sources: ISTQB CTFL v4.0.1 sections 1.4.3, 1.4.4, 4.5.3 and 5.1.5; ISTQB CTAL-TA v4.0 sections 1.2.2 and 1.3.1–1.3.5. Statements marked "(practice note)" are additions beyond the syllabi.

## 1. High-level and low-level test cases — CTAL-TA 1.3.1, TA-1.3.1

| Aspect | High-level (abstract, logical) test case | Low-level (concrete, physical) test case |
|---|---|---|
| States | which test conditions are covered, in abstract terms | concrete preconditions, input data, actions, expected results and postconditions |
| Good for | checking that all relevant test conditions are covered; guiding charters | repeatable execution and automation |
| Expected result | abstract (e.g. "request rejected with a validation error") | concrete (e.g. "error code E-03 returned; record count unchanged") |

- Design high-level test cases first; refine each into one or more low-level test cases. Moving to low-level is a step from conceptual to technical, not just filling in values, and is often deferred to test implementation when specific test data is needed.
- Many real test cases are hybrids: concrete in some aspects, abstract in others, as a trade-off between maintainability and comprehensibility.
- Practice note: BVA values and domain points are concrete by definition, and EP needs only one representative value per partition, so write those test cases low-level unless data setup is unknown; then state exactly what is missing. Decision table columns and state transition sequences still need concrete data chosen for each condition, "–" and guard condition.

## 2. Test case fields (practice note)

Use these fields; they make the CTAL-TA 1.3.2 "completeness" criterion checkable. The test case block in the SKILL.md output format is a compact, labelled-list form of these fields. When the user's tool needs a specific format (spreadsheet columns, a test management import), give one row per test case with these fields as columns, using the names and order that tool expects.

| Field | Content |
|---|---|
| ID | TC-n, stable across revisions |
| Title | the test objective in one line, e.g. "Rejects value one step above the upper limit" |
| Test condition / test basis element | CON-n / B-n |
| Technique and coverage items | e.g. "BVA 3-value: CI-7" |
| Priority | from risk level or requirement priority |
| Preconditions | state of the test object and environment before the test |
| Test data | concrete values or a reference to a test data requirement |
| Steps / inputs | numbered actions or the input set |
| Expected result | observable outcome per step or at the end; include what must not happen |
| Test oracle | B-n, model, pseudo-oracle, property, MR or human oracle |
| Postconditions | expected state after the test, cleanup if relevant |
| Assumptions | A-n references, if any |

Test cases must have clear pass/fail criteria, stay tool- and technology-agnostic, and be understandable by other testers, developers and auditors, who may execute, automate or approve them without the author (CTAL-TA 1.2.2).

## 3. Quality criteria for test cases — CTAL-TA 1.3.2, TA-1.3.2

Check every test case against each criterion:

| Criterion | Self-check question |
|---|---|
| Correctness | Does it verify its test condition accurately, with the right expected result? |
| Feasibility | Can it actually be executed (data, environment, access)? |
| Necessity | Does it have a clear test objective in its title, and is it not a duplicate or something that should not be tested? |
| Understandability | Can someone other than the author review, change and execute it, without needless explanation? Is any complex test case split? |
| Traceability | Does it trace to its test condition, requirement and risk? |
| Consistency | Are language, format and structure the same as in the other test cases (shared terms, glossary)? |
| Precision | Is there exactly one interpretation? No vague words such as "suitable", "as needed", "several". |
| Completeness | Are all attributes present, including test data and a clear expected result? |
| Conciseness | Is its granularity right: focused on few coverage items, so failures are easy to locate and do not block other tests? |

Agree the format and level of detail with the team; it depends on the project and product context.

## 4. Test oracles — CTAL-TA 1.3.4, TA-1.3.4

A test oracle is a source to determine an expected result; dynamic testing needs one for every test case.

**Sources, in order of preference (practice note on the order)**

1. The test basis, ideally a precise textual or formal specification (cite the B-ID).
2. A model that formalises the oracle (model-based testing), from which expected outputs can be generated.
3. A pseudo-oracle: an independently developed system that satisfies the same specification (e.g. a legacy system or a simplified version). Costly to build for complex test objects, typical for critical systems.
4. Property-based checks: specified properties relating each input to its expected result; well suited to automation, but only as good as the properties.
5. Metamorphic relations between source and follow-up test cases (see rule-and-behavior-based-techniques.md).
6. A human oracle: someone with knowledge of the test object. Can be costly and scarce, but preferred in some approaches such as exploratory testing.

Assertions in test code or in the test object implement automated test oracles; assertions inside the test object usually check only what the task needs to continue.

**The test oracle problem** is the difficulty of deciding whether a test passed or failed for given inputs and state. It arises when no cost-effective oracle is available, because of complex data, non-deterministic behaviour (as in AI-based systems), probabilistic behaviour, or missing or ambiguous requirements. Then name the problem, apply one of the solutions above, and record the residual uncertainty as an assumption.

Automating the test oracle can be necessary for cost reasons, e.g. when inputs are generated automatically or human oracles are too expensive (CTAL-TA 1.3.4).

**Rules for agents (practice note)**

- Never use the implementation under test as the oracle for itself (running it, or reading its code, to obtain expected results).
- When you infer an expected result that the test basis does not state, tag it "ASSUMED (A-n)".

## 5. Test data requirements — CTAL-TA 1.3.5, TA-1.3.5

Identify and specify the test data that must be prepared or provisioned. For each requirement, address:

| Aspect | What to specify |
|---|---|
| Similarity with production | production-like or synthetic; synthetic data should reflect production patterns, distributions and outliers; personas help create realistic, diverse data |
| Confidentiality | no real personal data; use pseudonymised or anonymised data and respect applicable data protection regulations |
| Purpose | data that sets preconditions and expected results, including system state, configuration (e.g. system date and time), user permissions and relations between data |
| Coverage criteria | data aligned with the chosen technique's coverage items, including invalid data for negative tests |
| Data format | structured formats where data is managed systematically (e.g. CSV, JSON, XML, database) |
| Traceability | link data to test cases so changes stay maintainable |
| Maintainability | separate test data from test logic; avoid hard-coding test data in low-level test cases (practice note: keep the designed values in the test case specification and let test scripts read them from a data set) |
| Dependencies | steps needed to create dependent data |
| Availability | how missing data or unavailable services are supplied (e.g. service virtualisation) |
| Time sensitivity and data aging | dates or data that expire or change behaviour over time |

## 6. Test environment requirements — CTAL-TA 1.3.3, TA-1.3.3

Specify only what the test cases need to meet their preconditions. Consider test levels and test types (flexibility versus similarity to production) and whether components or systems are available, or must be replaced by test doubles such as stubs or exercised through drivers. Item categories include hardware, middleware, software, virtualised services, network, interfaces, tools, security, configuration and venue.

Record each environment item with these fields, as a list item or, when the values are short, as a table row (practice note):

- ENV-1 — <description>. Responsibility: <who provides it>. Period needed: <when, how long>. Fidelity to production: <same / differs in …>.

Also cover overarching needs where relevant: setup, backup and restore, security, ability to change the environment, roles and authorisation.

## 7. Avoiding redundancy (practice note)

Built on the "necessity" and "conciseness" criteria (CTAL-TA 1.3.2) and on additional-coverage ordering (CTFL 5.1.5).

1. Trace each coverage item of every technique used to the test cases that exercise it ("CI-n: TC-a, TC-b"). This is the coverage item × test case matrix; write it as a matrix (one row per coverage item, one column per test case, cells marking which test case exercises which item) or as this list, whichever suits the suite size and the reader's tool. Put it in section 5 of the output.
2. A test case is redundant when every coverage item it exercises is also exercised by other test cases and it serves no separate test condition. Merge it into another test case or remove it.
3. To find a small suite, repeatedly pick the test case that adds the most not-yet-covered coverage items, until all items are covered; then check each remaining test case for redundancy again.
4. Never merge in a way that breaks the single-invalid rule (one invalid value, partition or transition per test case) or that gives a test case two unrelated test objectives.
5. Keep deliberate overlaps only with a stated reason (e.g. high risk level).
6. For a user story, test cases cover all of its characteristics and do not go beyond it, and no two test cases describe the same characteristic (CTFL 4.5.3).

## 8. Prioritisation — CTFL 5.1.5, FL-5.1.5

- Risk-based: test cases covering the most important risks first.
- Coverage-based: test cases achieving the highest coverage first; in the additional-coverage variant, each next test case is the one adding the most coverage.
- Requirements-based: ordered by the stakeholder priority of the requirements they trace to.
- Dependencies override priority: a high-priority test case that depends on a lower-priority one runs after it. Resource availability (tools, environments, people) can also constrain the order.
- Practice note: when most test cases share one priority (for example because every risk level is assumed), order them within it by additional coverage, respect dependencies, and state the resulting order.

## 9. Coverage reporting rules

- Report coverage per technique and per test condition: criterion, exercised ÷ identified, percentage (CTFL 4.2, 4.3).
- Do not add up coverage across different techniques; their coverage items differ (practice note).
- Techniques with no recognised coverage measure (random, metamorphic, error guessing, exploratory, checklist-based): report counts, such as error list items attacked ÷ items listed, without a percentage, and word them identically in the Summary and section 5 (practice note).
- List uncovered items with reasons; list infeasible items separately from items not yet covered (practice note).
- Traceability between test basis, test conditions, test cases (and later test results and defects) is what makes coverage verifiable, supports impact analysis of changes and audits, and makes progress reports understandable (CTFL 1.4.4).
- Use the exit criteria from test planning to decide when enough test cases have been designed; residual risk levels and project constraints can also end test design (CTAL-TA 1.2.2).
