# Prompt patterns per test activity

Read this at step 6 of the workflow. Source: ISTQB CT-GenAI v1.1 sections 2.2, 2.2.1, 2.2.2, 2.2.3, 2.2.4 and 2.2.5 (GENAI-2.2.1, GENAI-2.2.2, GENAI-2.2.3, GENAI-2.2.4). The skeletons are illustrations written for this skill (practice note); replace the placeholders written in capitals. In every pattern: name the test basis elements by ID, require citing them, and have a person verify intermediate results.

## 1. Test analysis [GENAI-2.2.1]

Tasks GenAI can support: find potential defects in the test basis (ambiguity, inconsistency, incompleteness); generate test conditions from requirements or user stories; prioritise test conditions by risk using the given likelihood and impact; support coverage analysis by mapping test basis elements to test conditions; suggest test techniques that suit the type of requirement. Typical inputs are requirements, user stories, specifications and wireframes (images can be part of the input). Typical outputs are prioritised test conditions, for example acceptance criteria.

Pattern A: chain for acceptance criteria (verify between steps).

```text
Step 1 (ambiguities): Role: test analyst. Review USER_STORY and WIREFRAME. List ambiguous terms and
  missing information, each with a quote and ID. Do not propose fixes yet.
  -> person confirms or corrects the list.
Step 2 (testability): Using the confirmed list, state for each acceptance criterion in ACCEPTANCE_CRITERIA
  whether a test can decide pass or fail. For those that cannot, say what is missing.
  -> person confirms.
Step 3 (completeness): Compare the criteria with the story and the field rules in CONSTRAINTS_TEXT. List
  uncovered behaviours. Then propose revised criteria in the form FORMAT.
```

Pattern B: test conditions with technique and priority.

```text
Role: test analyst. Context: TEST_OBJECT, test level TEST_LEVEL.
Instruction: For each element of INPUT_BASIS, list test conditions (one per testable aspect), name the
test technique that suits it, and assign a priority from the risk table RISK_TABLE.
Constraints: Only use RISK_TABLE for priorities. If an element has no risk entry, write "no risk data".
Output format: table with columns condition ID, condition, source ID, technique, priority, reason.
Then a coverage table: source ID -> condition IDs; list uncovered source IDs.
```

Verify: every source element appears; no condition cites a non-existent ID; priorities follow the table; techniques suit the data (test-design).

## 2. Test design and test implementation [GENAI-2.2.2]

Tasks: generate test cases with preconditions, inputs, expected results and coverage; synthesise privacy-preserving test data that resembles production data and covers extremes; generate manual procedures and automated scripts from structured test cases; schedule and prioritise test execution using dependencies, risk and resources.

Pattern C: chain for functional test cases.

```text
Step 1: Generate test cases for ACCEPTANCE_CRITERIA. Apply TECHNIQUE with coverage criterion CRITERION.
  Use output format TC_FORMAT. Expected results must come from the criteria; if one cannot be derived, write ASSUMED.
Step 2 (coverage check): Produce a table: criterion ID -> test case IDs. List criteria without a test case.
Step 3 (end-to-end): Using the verified cases, draft a prompt that would generate end-to-end test procedures
  for the whole flow. (Meta prompting: review and refine the drafted prompt before running it.)
```

Pattern D: few-shot scenarios in a given-when-then style.

```text
Role: test analyst. Task: write given-when-then scenarios for the story, one per test condition.
Examples (select 2 to 4): [story, test conditions, scenarios] x N
New input: [story]
Constraints: same layout as the examples; one behaviour per scenario; no data that the story does not support.
```

Pattern E: synthetic test data.

```text
Generate ROW_COUNT rows of synthetic test data for FIELD_RULES. Include every valid partition, every
invalid partition and the boundary values of RANGE_FIELDS. Use clearly artificial names and identifiers.
Do not reproduce any real person. Output as CSV with a header row and a comment column stating the
partition or boundary each row covers.
```

Pattern F: prioritisation chain: first extract dependencies between test cases and confirm them; then apply the prioritisation strategy (risk-based, coverage-based or requirements-based) with given risk levels; output an ordered list with reasons. Multi-criteria reasoning is error-prone, so verify the order by hand [CT-GenAI 2.2.2].

Pattern G: script generation. Supply the structured test cases, the project's automation framework conventions and the keyword or function library as input data; ask for scripts that use only listed keywords or functions; forbid invented locators and endpoints; require a list of anything that could not be implemented. Execute the scripts and measure the execution success rate.

## 3. Automated regression testing [GENAI-2.2.3]

Tasks: implement scripts for keyword-driven automation, mapping keywords to test cases; analyse code changes to find high-risk areas for targeted regression testing (impact analysis); adapt scripts to small user interface or interface specification changes (self-healing, adaptive tests); generate test reports with trends and insights; compile defect reports and support root cause analysis from logs, screenshots and environment data. GUI tests suffer from interface changes such as dynamic locators; API tests from changing request and response formats, endpoints and authentication. Output must be checked in proportion to risk.

Pattern H: keyword-driven scripts, few-shot.

```text
Context: keyword library documentation KEYWORD_DOC. Examples: [test case -> keyword script] x N.
Instruction: Convert TEST_CASES into scripts using only keywords from KEYWORD_DOC.
Constraints: one script per test case; list any step with no suitable keyword; do not invent keywords.
```

Pattern I: adapting a failing script.

```text
Input: the failing script, the failure log, the diff of the interface (GUI or API specification) between
versions. Task: propose the smallest change to the script that matches the new interface. State the
cause in one sentence and the confidence. Do not change the verification steps or expected results.
```

Verify that adapted scripts still check the same expected results; a "healed" test that now checks less is a defect (practice note).

Pattern J: regression report analysis chain: (1) compare results with the test specification; (2) cluster similar failures; (3) update a known-anomalies list; (4) cross-check the findings against the raw log. All four stay in one conversation so each step uses the previous result.

## 4. Test monitoring and control [GENAI-2.2.4]

Tasks: analyse metrics and trends, predict risks and flag deviations from plan; give insights to reprioritise tests, change schedules and reallocate resources; draft test completion reports with successes and lessons learned; create summaries and dashboard content for stakeholders. Input is often large and partly unstructured data from test management tools.

Pattern K: metrics summary.

```text
Role: test manager. Input: EXPORT (test execution results, defects, coverage per test condition),
PLAN (planned counts per day). Task: calculate progress, pass rate, defect trend and coverage; show each
formula and the numbers used; list deviations from PLAN with a possible cause; propose control actions
ranked by risk. Output: table of metrics, then a half-page summary for non-technical stakeholders.
Constraints: use only the numbers in EXPORT and PLAN; mark any metric that cannot be computed.
```

Verify by recomputing at least the key figures from the export; check that the story told by the summary matches the numbers.
