---
name: flaky-test-analysis
description: Analyses failing and unstable automated tests to find out whether the cause is the product, the test script, the test automation framework, the environment or the test data, and what to do about it. Reads test and SUT logs, checks the run and tool setup, triages failures with an ordered procedure, investigates intermittent (flaky) results, verifies that the automated suite itself behaves correctly, reports results and trends to each audience, and recommends improvements such as better waits, setup and teardown, faster execution and restructuring after SUT changes. Use when asked "why are our automated tests flaky", "this test fails randomly", "why did the pipeline fail", "are these failures real", "too many false failures" or "quarantine unstable tests". Hands confirmed product defects to defect-reporting and structural redesign to test-automation-architecture.
metadata:
  title: "Automated Test Failure Analysis"
  activity: "Test automation"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CTAL-TAE v2.0"
  glossary: "ISTQB Glossary terminology"
  summary: "Finds why automated tests fail or flake, classifies causes, verifies the automation, reports results and recommends fixes."
---
# Automated Test Failure Analysis

Work out why automated tests fail or give unstable results, and separate the causes that belong to the product from those that belong to the tests, the automation framework, the environment or the data. The analysis starts from evidence (logs, history, screenshots), follows an ordered triage, verifies the automation itself, reports to the right audience and ends with improvements that can be verified.

Citations in square brackets name the learning objective whose syllabus section a statement rests on (TAE = CTAL-TAE). Statements marked "(practice note)" are practical guidance added beyond the syllabus.

## When to use

- Automated tests fail in a pipeline or nightly run and it is unclear whether the product or the tests are at fault.
- Tests pass and fail on the same code, or results differ between environments, machines or runs.
- People rerun until the build is green, ignore red results, or no longer trust the suite.
- A test automation report, failure statistics or trend analysis is needed for stakeholders.
- Fragile or slow automated tests must be improved, or automation must be adapted after a change in the system under test (SUT).

## When not to use

- The failure is understood and a product defect must be written up → use **defect-reporting**; this skill supplies the evidence.
- The question is whether or what to automate → use **test-automation-strategy**.
- The automation needs a structural redesign (layers, patterns, framework choice) → use **test-automation-architecture**.
- The need is the pipeline design or its quality gates → use **continuous-testing**.
- The cause of a confirmed product defect must be traced in depth → use **root-cause-analysis**.

## Inputs

Required: the failing or unstable results (test names, statuses, timestamps, run identifiers) of at least one run.

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Test automation logs: steps, timing, screenshots, stack traces | Steps 1, 3, 4 | Record an evidence gap and lower the confidence of every conclusion |
| SUT logs with times or correlation identifiers | Steps 1–4 | Classify as "hypothesis" and list the log needed to confirm |
| History of earlier runs of the same tests | Steps 3, 5, 7 | Treat failures as new; ask for at least ten earlier runs |
| Test code, framework and tool versions, configuration | Steps 2, 5, 6 | Mark test and framework causes as unchecked |
| Environment facts: versions, resources, outages, deployments | Steps 2, 4 | Assume the environment is unverified |
| Changes since the last good run (SUT, tests, framework, environment) | Steps 3, 4 | Ask; otherwise note that the change set is unknown |

Never stall on missing information (practice note). Record each gap as an assumption (A-n) with its impact and continue. Raise an open question (Q-n) only where the answer could change a cause class or a recommended action.

If you can execute tests (practice note): rerun the failing test alone and in the suite, repeat it, vary one condition at a time, raise log levels, and compare logs of passing and failing runs. If you can only read artefacts: work from the logs and history, label each cause "confirmed", "probable" or "hypothesis", and state the experiment that would decide it. One failing run never proves flakiness, and one passing rerun never proves a fix.

## Workflow

### 1. Scope the analysis and collect the evidence

- Name the runs, suites and tests in scope and the question to answer (for example "which of these 40 failures are product defects?").
- Collect from every available source [TAE-6.1.1]: SUT logs (UI, APIs, applications, web and database servers), logs of the test automation framework (an audit trail), build logs, deployment logs, production or performance monitoring data, screenshots and recordings.
- Check what the automation logs contain [TAE-6.1.1]: the test case under execution with start and end time; the status; significant steps with timing; counters in repeated runs; the values of any random choices; the actions needed to replay the test; screenshots; crash dumps and stack traces; logs that could be overwritten (such as cyclic buffers) stored elsewhere. Synchronise logs by timestamp so events line up.
- List evidence gaps, and report them as findings; they weaken every conclusion (practice note).

### 2. Verify the run and the environment first

- Confirm the test tools were installed, configured and versioned as intended; automated installation from a repository makes runs comparable [TAE-7.1.1].
- Confirm setup and teardown are repeatable: rebuilding the automation should behave identically across environments [TAE-7.1.1].
- Confirm connectivity to internal and external systems and that permissions for logging and reporting were right before the run [TAE-7.1.1].
- Check the SUT logs for outages or partial availability of the environment at the time of the run. When the environment is down, all tests can fail with the same cause, or some can fail with seemingly real defects [TAE-6.1.2].
- Check that framework components themselves are sound (object verification, logs and reports giving accurate status) [TAE-7.1.1].

### 3. Triage each failure in order

- Apply this sequence to each failing test [TAE-6.1.2]:
    1. Did the same failure occur in earlier runs? It may be a known defect in the SUT or in the automation. History logged by the automation helps.
    2. If it is not known, identify the test case and what it checks, for example through the identifier logged with the execution.
    3. Find the step where it failed; the automation logs this.
    4. Compare the logged SUT state with the expected result using screenshots, API and network logs or any log of the SUT state.
    5. If the state is not as expected, a product defect exists: log it with all necessary information and the logs that justify it.
- Treat data from the automation as primary and data from the SUT as secondary [TAE-6.1.2].
- Cluster failures by signature (error text, failing step, time window, environment) so that one cause with many failing tests is analysed once; count failing tests per cause (practice note).
- Use correlation or trace identifiers, logged by the automation, to follow one request through the system [TAE-6.1.2].

### 4. Classify the cause

- Assign each cluster one cause class: product (SUT) defect, test script or test case defect, test automation framework or solution defect, environment (hardware, network, availability), test data, with "unknown" allowed (practice note). Use the status vocabulary of passed, failed, automation failure (called a TAS failure in the syllabus: the defect is not in the SUT) and inconclusive; define it consistently [TAE-6.1.1].
- If actual and expected results match yet the test failed, suspect a defect in the automation or an invisible mismatch such as formatting, whitespace or timing [TAE-6.1.2].
- If a test passed unexpectedly or its outcome is unclear, check that every assertion is in place; missing assertions produce inconclusive results [TAE-7.1.3].
- For unexpected results do a root cause analysis: inspect test logs, performance data and setup and teardown, run a few tests in isolation, monitor system resources, debug if needed, and ask a test analyst, business analyst, developer or system engineer for help [TAE-7.1.3]. The defect can be in the test case, the SUT, the framework, the hardware or the network.
- Use the signal and evidence tables in references/failure-cause-classification.md; record confidence for each classification.

### 5. Investigate intermittent failures

- Intermittent failures are harder to analyse; look at the full set of possible sources before blaming one [TAE-7.1.3].
- Run the repeat protocol in references/failure-cause-classification.md (practice note): repeat the test alone, then inside the suite, then with changed order, parallelism or resource limits, and compare logs of passing and failing runs.
- Replay logged actions with the same steps and timing, and reuse logged random values, to reproduce a failure [TAE-6.1.1].
- Tests whose results are unreliable (for example because of race conditions) leave the active suite and are analysed separately; otherwise time is wasted analysing the same failures [TAE-7.1.2]. Keep a list of quarantined tests with owner, cause hypothesis and exit criterion (practice note).

### 6. Verify the automation itself

- Check suite composition [TAE-7.1.2]: every test has expected results, test data is present, versions of framework and SUT are right.
- Monitor the first use of any new framework feature closely [TAE-7.1.2].
- Check repeatability: repeated runs must give the same result [TAE-7.1.2].
- Check intrusiveness: an automation component close to or inside the SUT can change behaviour or performance and cause failures that do not happen in production; developers may ask for manual reproduction [TAE-7.1.2].
- Run static analysis over the automation code as well as the SUT: it finds defects, enforces standards and detects risks such as plaintext credentials in scripts [TAE-7.1.4].

### 7. Report to each audience

- Hand confirmed product defects, with logs and the failing step, to defect-reporting [TAE-6.1.2].
- Produce a concise test progress report after the run [TAE-6.1.3]: results, information about the SUT, documentation of the environment, which tests failed and why, execution history, and who investigates, reports and re-verifies each failure.
- Fit the content to the reader [TAE-6.1.3]: management stakeholders want trends (tests added since the last run, change in the pass-fail ratio, reliability of the automation and the SUT), operational stakeholders want product-use information, technical stakeholders want details. Publish where the readers will see it and keep history for trends such as frequent regressions and defect clusters.
- Define each metric before reporting it (see references/evidence-logging-and-reporting.md); a trend needs a stated window (practice note).

### 8. Find and prioritise improvements

- Mine the data for fragile tests: a histogram or ranking of results per test shows which tests to refactor or rethink [TAE-8.1.1].
- Treat AI-assisted locator repair and log analysis as suggestions: such tools list the locators they changed in the test report, and each change needs a review before it enters version control [TAE-8.1.1]. Use schema validation for API responses instead of many hand-written assertions [TAE-8.1.1].
- Review the areas that matter for stability [TAE-8.1.2]: scripting techniques and overlap, failure recovery of the automation and the SUT, wait mechanisms, test execution, standard verification functions, architecture and testability, framework updates, setup and teardown, documentation, features. Details are in references/improvement-and-restructuring.md.
- Rank improvements by failures removed per unit of effort (practice note) and write each as a backlog item with a verification step.

### 9. Restructure, verify and close

- Make changes in small steps; measure the effect on a limited run; then run the full regression suite and analyse any new failure to be sure the improvement did not cause it [TAE-8.1.3].
- Consolidate repeated functions, keep naming consistent, align the automation architecture with the SUT change instead of bolting on, decompose slow complex tests, and remove tests that rarely or never run [TAE-8.1.3].
- Verify the fix with data (practice note): rerun the previously unstable tests many times and compare the failure rate before and after; close the cluster only on evidence.
- Note further uses of the automation beyond testing, such as environment setup, data creation and ageing, and screenshots or videos for documentation [TAE-8.1.4].

## Output format

One markdown document per analysis.

```markdown
# Automated test failure analysis — <suite / pipeline / period>

## Summary
- Scope: <runs, tests, period>; failures analysed: <n>; clusters: <n>
- Cause split: product <n>, test <n>, automation framework <n>, environment <n>, test data <n>, unknown <n>
- Intermittent tests: <n> (quarantined: <n>)
- Top recommendations: <3 items with expected effect>
- Status: draft; causes marked "hypothesis" need the stated experiment

## 1. Evidence reviewed and gaps
## 2. Run and environment checks
## 3. Failure clusters
| Cluster | Tests | Signature | Evidence | Cause class | Confidence | Action |
|---|---|---|---|---|---|---|

## 4. Intermittent tests
| Test | Failed / runs | Conditions varied | Likely cause | Disposition |
|---|---|---|---|---|

## 5. Verification of the automation
<suite composition, repeatability, intrusiveness, static analysis findings>

## 6. Report for stakeholders
<metrics with definitions and window; trends; audience-specific notes>

## 7. Improvements
| ID | Improvement | Addresses | Effort | How to verify |
|---|---|---|---|---|

## Assumptions & open questions
- **A-1**: <assumption>. Impact: <...>
- **Q-1** (confirms A-1): <question>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] Every cluster has a cause class, evidence from logs or history, a confidence level and an action.
- [ ] No cause is labelled "flaky" without repeated runs or history; "flaky" is a symptom, and a cause class is still named.
- [ ] The environment and tool setup were checked before any failure was blamed on the product or the tests.
- [ ] Data from the automation was used as primary and SUT data as secondary; correlation was by timestamp or identifier.
- [ ] Product defects are handed over with the failing step, logs and the oracle used; none is reported from a single unverified failure.
- [ ] Unexpected passes were checked for missing assertions.
- [ ] Quarantined tests have an owner and an exit criterion; no test is silently disabled.
- [ ] Every metric has a definition, a window and an audience; counts of failures are not presented as product quality.
- [ ] Each improvement is verifiable and has a before and after measure.
- [ ] After the title line the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Evidence collection | CTAL-TAE 6.1.1 | TAE-6.1.1 |
| 2 Run and environment verification | CTAL-TAE 7.1.1, 6.1.2 | TAE-7.1.1, TAE-6.1.2 |
| 3 Failure triage | CTAL-TAE 6.1.2 | TAE-6.1.2 |
| 4 Cause classification | CTAL-TAE 6.1.1, 6.1.2, 7.1.3 | TAE-6.1.1, TAE-6.1.2, TAE-7.1.3 |
| 5 Intermittent failures | CTAL-TAE 7.1.2, 7.1.3, 6.1.1 | TAE-7.1.2, TAE-7.1.3, TAE-6.1.1 |
| 6 Verification of the automation | CTAL-TAE 7.1.2, 7.1.4 | TAE-7.1.2, TAE-7.1.4 |
| 7 Reporting | CTAL-TAE 6.1.2, 6.1.3 | TAE-6.1.2, TAE-6.1.3 |
| 8 Improvement opportunities | CTAL-TAE 8.1.1, 8.1.2 | TAE-8.1.1, TAE-8.1.2 |
| 9 Restructure, verify, close | CTAL-TAE 8.1.3, 8.1.4 | TAE-8.1.3, TAE-8.1.4 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **defect-reporting**: use it for each confirmed product defect found here; the failing step, logs and oracle feed the report.
- **root-cause-analysis**: use it to trace the cause of a confirmed defect or a recurring failure pattern in depth.
- **test-automation-architecture**: use it when the analysis shows structural causes such as missing layers, duplicated locators or no test fixtures.
- **test-monitoring-and-reporting**: use it for the wider progress and completion reports into which automation results feed.
- **continuous-testing**: use it when the issue is where tests run in the pipeline or how gates react to failures.

## References

Read a reference only at the step named.

| File | Read when |
|---|---|
| references/failure-cause-classification.md | Steps 3 to 5: cause classes with signals and evidence, decision order, special cases, repeat protocol and quarantine rules. |
| references/evidence-logging-and-reporting.md | Steps 1 and 7: what logs must contain, status definitions, correlation, report content per audience and metric definitions. |
| references/improvement-and-restructuring.md | Steps 8 and 9: wait mechanisms, setup and teardown, recovery, execution time, restructuring after SUT changes, improvement backlog. |
