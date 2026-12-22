# GenAI risk checklists for AI-generated testware

Read section 1 at workflow step 4 and use it to classify findings; at steps 5–8, read the section(s) in part 2 that match the testware types under review. Checklist items are phrased as questions that can each be checked separately (the checklist style CTFL 4.4.3 describes). A "no" or "unclear" answer becomes a finding with the category shown in brackets; record the evidence that led to the answer.

Sources: ISTQB CT-GenAI v1.1 sections 1.1.2, 2.2, 3.1, Appendix D; ISTQB CTFL v4.0.1 sections 1.4, 1.5.3, 4.4.3, 4.5, 5.1, 5.3, 5.5. Content marked "(practice note)" goes beyond the syllabi.

## 1. Categories

| Code | Category | Meaning (paraphrased from the syllabus) | Detection approaches (CT-GenAI 3.1.2) | Typical signals in testware |
|---|---|---|---|---|
| HAL | Hallucination | Output that is factually wrong, fabricated or irrelevant to the task (CT-GenAI 3.1.1; Appendix D: wrong information produced by an LLM). In testing it shows up as fictitious or irrelevant test cases, wrong or non-working test scripts, and tests for acceptance criteria that do not exist. | Cross-verification against the test basis, documentation and known system behaviour; consultation of domain experts; consistency checks. | Requirement IDs, fields, limits, error messages, endpoints, UI elements, keywords or library functions that appear nowhere in the inputs; expected results the test basis does not state; scripts that fail because something they call does not exist. |
| REA | Reasoning error | The model misreads a logical structure (cause and effect, conditions, multi-step procedures) and reaches a wrong conclusion; it matches patterns rather than reasoning (CT-GenAI 3.1.1). Tasks such as test planning and test case prioritisation are prone to it. | Logical validation of the flow and coherence of the output during review; output testing, i.e. executing the generated testware against the test object. | Expected result contradicts the rule it cites; wrong combination of conditions; boundary value on the wrong side; priority order that breaks a dependency; wrong counts, sums or coverage percentages; steps in an order that cannot work. |
| BIA | Bias | A skew inherited from training data that makes output favour certain information, approaches or assumptions (CT-GenAI 3.1.1), e.g. under-representing non-English perspectives. | Check that the testware fairly represents the defined test strategy and coverage requirements; look for under-represented test types such as non-functional tests (3.1.2). | Happy paths only; few or no invalid partitions; no non-functional tests although the strategy requires them; test data from one language, region or format only; stereotyped synthetic personas. |
| NDT | Non-determinism hazard | The same input can yield different output because inference samples probabilistically (CT-GenAI 1.1.2, 3.1.4); long outputs vary more, and a defect fixed in one output may reappear in another conversation (3.1). | Compare runs; check recorded settings; prefer automated verification of the output (3.1.4). | No record of prompt, model version, temperature or seed; results that differ between runs; tests that call an LLM at execution time; unlogged self-healing. |
| PRV / SEC | Data privacy / security | See `privacy-security-checks.md` (CT-GenAI 3.2). | | |
| COV | Coverage gap (practice note) | An in-scope test basis element or coverage item is not exercised, with no systematic pattern. A systematic pattern of gaps is BIA. | Backward traceability; recomputed coverage. | Requirement with no test; missing partition or boundary; missing decision table column or transition. |
| GEN | General testware defect (practice note) | A testware defect that any author could make and that is not specific to GenAI. | Normal review. | Vague expected result ("works correctly"), missing precondition, unclear step, hard waits, naming inconsistent with standards. |

Choosing between HAL and REA (practice note): if the information is absent from the inputs, it is HAL; if the information is present but was combined or applied wrongly, it is REA.

Choosing between BIA and an open question (practice note): an under-represented test type or user context is BIA only when the test basis or test strategy requires it. A concern stated only by the requester is an open question about the test basis (SKILL.md step 1).

## 2. Checklists by testware type

### 2.1 Test conditions and acceptance criteria (CT-GenAI 2.2.1; CTFL 4.5.2)

- [HAL] Does every test condition or acceptance criterion trace to a statement in the test basis, with no added rule, limit, message or behaviour?
- [HAL] When the input was multimodal (e.g. a wireframe), does every UI element mentioned actually appear in it? (practice note)
- [GEN] Is each criterion testable: defined conditions and an observable, decidable outcome?
- [REA] Is the set free of contradictions, both internally and with the test basis?
- [BIA] Are positive and negative scenarios both described (CTFL 4.5.2)?
- [BIA] Are the non-functional characteristics named in the test basis represented?
- [GEN] Is one format (scenario-oriented Given/When/Then, or rule-oriented lists or tables) used consistently and unambiguously (CTFL 4.5.2)?
- [HAL] If conditions are prioritised by risk, do the risk likelihood and risk impact values come from supplied information rather than being invented (CT-GenAI 2.2.1)?
- [REA] Is any claimed coverage analysis (requirement to test condition) correct when you rebuild the mapping yourself?
- [HAL] Are "defects in the test basis" reported by the generator real? Confirm each against the text; hand confirmed ones to test-analysis.

### 2.2 Test cases, including Gherkin scenarios (CT-GenAI 2.2.2; CTFL 1.4.1, 4.5.3)

- [HAL] Does each test case reference existing test condition or requirement IDs?
- [HAL] Does the test case stay within the scope of its story or requirement (CTFL 4.5.3)?
- [REA] Does the expected result equal the one you re-derive from the test basis?
- [GEN] Is the expected result concrete and observable, so that pass or fail can be decided?
- [GEN] Are preconditions, inputs or steps, and expected results all present?
- [REA] Can the steps be executed in the given order, and does the test data really belong to the partition, boundary or rule the test case claims to cover?
- [GEN] Does each test case cover different characteristics from the others, unless the repetition is intentional (CTFL 4.5.3)?
- [BIA] Are negative test cases and the required non-functional test cases present, not only positive ones (CTFL 4.5.3)?
- [REA] Is the claimed test technique applied correctly? See `technique-conformance-checks.md`.
- [GEN] In Gherkin, does Given hold only preconditions, When a single triggering action or event, and Then only observable outcomes; does each example row of a scenario outline map to a distinct coverage item? (practice note)

### 2.3 Automated and keyword-driven test scripts (CT-GenAI 2.2.2, 2.2.3)

- [HAL] Does every function, method, keyword, locator, endpoint, fixture, configuration key and library exist in the supplied framework, keyword library, page model or API specification?
- [HAL] Does every imported package exist under exactly that name and appear on the approved list? (see `privacy-security-checks.md`)
- [REA] Does the script implement its source test case step by step, with the same data and expected results and nothing dropped?
- [REA] Does each test assert the expected result of its source test case? Flag tests with no assertion, assertions that are always true, and exception handling that turns failures into passes. (practice note)
- [REA] Are setup and teardown in the right order, and are tests independent of execution order unless that order is documented? (practice note)
- [GEN] Are fixed waits or timing assumptions avoided? (practice note)
- [NDT] If the script calls an LLM at run time or heals itself, are adaptations logged, bounded and backed by a deterministic check (CT-GenAI 2.2.3; practice note)?
- [SEC] Is the script free of hard-coded secrets, unapproved hosts, shell execution and disabled security checks? (see `privacy-security-checks.md`)
- [GEN] Does the script follow the project's automation conventions and keyword naming? (practice note)
- Measure: does the script run as-is in the test environment (execution success rate, CT-GenAI 2.3.1)?

### 2.4 Synthetic test data (CT-GenAI 2.2.2, 3.2.3)

- [PRV] Is the data synthetic or properly anonymised, with no real personal or confidential records? (see `privacy-security-checks.md`)
- [REA] Do values conform to the formats and constraints in the test basis (length, range, pattern, check digits, referential integrity), except records deliberately built for invalid partitions and labelled as such? A format or constraint that appears nowhere in the test basis is HAL.
- [REA] Does each record's label (partition, boundary, rule, scenario) match its actual values?
- [REA] Are cross-field relations consistent (e.g. date order, totals equal to the sum of their parts)?
- [BIA] Is the data spread across all partitions, including extreme values and varied conditions (CT-GenAI 2.2.2), and across languages, character sets, regions and formats relevant to the test object?
- [GEN] Does the volume match the test data requirements (e.g. for performance testing)?
- [NDT] If the data is regenerated per run, are expected results that depend on it stable? Otherwise baseline the data or fix the seed.

### 2.5 Prioritisations, execution schedules and estimates (CT-GenAI 2.2.2, 3.1.1; CTFL 5.1.4, 5.1.5)

These are reasoning-heavy tasks; review them at Deep depth.

- [REA] Is the stated prioritisation strategy (risk-based, coverage-based or requirements-based) applied consistently (CTFL 5.1.5)?
- [REA] Is every dependency respected: when a higher-priority test case depends on a lower-priority one, the lower-priority one runs first (CTFL 5.1.5)?
- [REA] Are availability windows for tools, environments and people respected (CTFL 5.1.5)?
- [HAL] Do risk levels and requirement priorities come from the supplied risk analysis or stakeholders rather than being invented?
- [REA] Does the estimate match a recomputation with the stated estimation technique and inputs (CTFL 5.1.4)?

### 2.6 Test reports and test monitoring metrics (CT-GenAI 2.2.3, 2.2.4; CTFL 5.3.1, 5.3.2)

- [HAL] Can every number, defect ID and trend be traced to the source data (test logs, test management data)?
- [REA] Are aggregations, percentages and trends correct when recomputed, and do the conclusions follow from them (e.g. "on schedule" agrees with the progress figures)?
- [REA] Are defect clusters based on shared characteristics rather than similar wording? (practice note)
- [GEN] Does a test progress report include the testing period, progress and notable deviations, impediments and workarounds, metrics, new or changed risks, and the plan for the next period (CTFL 5.3.2)?
- [GEN] Does a test completion report include a test summary, an evaluation against test objectives and exit criteria, deviations from the plan, impediments, metrics, unmitigated risks and unfixed defects, and lessons learned (CTFL 5.3.2)?
- [BIA] Are failures, impediments and residual risks reported as prominently as successes? (practice note)
- [HAL] Are predictions labelled as predictions, with the data they rest on? (practice note)

### 2.7 Defect reports (CT-GenAI 2.2.3; CTFL 5.5)

- [HAL] Do the reproduction steps, environment details, logs and screenshots come from the observed test run, with nothing reconstructed?
- [REA] Is the expected result taken from the test oracle, the actual result from the logs, and do they differ as described?
- [REA] Does the stated severity match how strongly the defect affects stakeholders or requirements, and is the priority to fix stated separately rather than copied from the severity (CTFL 5.5)?
- [PRV] Are attached logs and screenshots free of sensitive data?
- For a full content review of the report, hand off to defect-reporting.

### 2.8 Claims the generator makes about its own output (practice note)

- Treat statements such as "all requirements are covered", "100 % boundary value coverage" or "all tests pass" as claims to verify, never as evidence.
- A self-check by the same generator in the same context is not an independent review (CTFL 1.5.3).
