# Improvement and restructuring

Read this at Steps 8 and 9 of the workflow. It lists the improvement areas of a deployed test automation solution (TAS), the wait mechanisms, how to restructure testware after changes in the SUT, and a backlog template. Citations in square brackets name the learning objective a statement is based on. Content marked "(practice note)" goes beyond the syllabus.

## 1. Improvement areas [TAE-8.1.2]

Improvements aim at higher efficiency (less manual intervention), better ease of use, more capability and better support for testing. What to improve is decided by which features add the most value to the project. Areas: scripting, test execution, verification, architecture, framework, setup and teardown, documentation, TAS features, updates and upgrades.

| Area | What to look for | Improvement |
|---|---|---|
| Scripting technique | Linear scripts with high upkeep | Move to data-driven or keyword-driven techniques for new tests, and retrofit the tests that need the most maintenance |
| Overlap | Similar action sequences repeated across tests | Turn them into library functions; parameterise steps that are similar but not identical |
| Failure recovery | One failure stops the whole suite | The automation recovers and continues with the next possible test; for SUT failures perform recovery actions where feasible (for example restart) |
| Wait mechanisms | Fixed delays | See section 2 |
| Test execution | Suite too long for the window | Run on several environments concurrently; split the suite into parts that each fit a period (for example a night); remove duplicated coverage; run batch jobs in parallel; schedule pipelines for regular times |
| Verification | Each test builds its own checks | Adopt standard verification methods; parameterise for similar objects |
| Architecture | Poor testability of the SUT or the TAS | Change the architecture early; adding testing interfaces late is expensive; refactor the TAS when the SUT gains such interfaces |
| Framework | New major versions of shared core libraries | Pilot and impact analysis, then an adoption plan: all teams at once, or each team on its own schedule |
| Setup and teardown | Repeated actions before and after each test | Move them into setup and teardown methods; service calls can create preconditions for UI tests (user registration, cleanup, profile setup) |
| Documentation | Missing code documentation, user guide, unreadable reports | Document what the code does and how to use it; keep reports and logs understandable |
| Features | Reporting, logging, integrations wanted "just in case" | Add only features that will be used; unused features raise complexity and lower reliability |
| Updates and upgrades | New tool versions can break existing tests | Run representative sample tests (different SUTs, test types, environments) on the new version before roll-out |

## 2. Wait mechanisms [TAE-8.1.2]

| Mechanism | Properties | Rule |
|---|---|---|
| Hard-coded wait (fixed number of milliseconds) | Cannot match unpredictable response times; a common root cause of automation defects | Remove from the active suite unless the delay itself is the thing under test |
| Polling for a state change or action | Waits only as long as needed; keeps waiting when the process is slow | Always add a timeout, otherwise the test may wait forever if there is a defect |
| Subscription to the SUT's event mechanism | More reliable than the other two | Needs scripting language and SUT support for events; add a timeout as well |

Check the wait type in every test that failed intermittently (practice note).

## 3. Using data to improve tests [TAE-8.1.1]

- A test histogram (results and test data per test over time, available in many pipeline and reporting tools) shows trends in test data, exception logs, error messages and screenshots, and helps pick fragile tests to refactor or re-think.
- Locator values in UI tests can be treated as inputs to analysis. Tools using machine learning and image recognition can detect a changed locator, repair the test and list the changed locators in the report, which speeds up the follow-up in version control and maintenance. Review each repair (practice note).
- Schema validation checks API responses and database rules against a definition: mandatory elements present, types correct. It replaces many individual assertions, shortens test code and improves the detection of backend defects. If the schema breaks, the validation output helps find the cause.

## 4. Restructuring testware after SUT changes [TAE-8.1.3]

Any change, however small, can affect the reliability and performance of the TAS.

1. Identify changes in the test environment components: do they require changes to testware, to function libraries or to the operating system?
2. Change incrementally, with a minimum-viable-product mindset, so the effect can be measured on a limited run of scripts.
3. When no side effect shows, implement the change fully.
4. Finish with a full regression run of the automated scripts. Analyse any failure (reports, logs, test data) to make sure the change did not cause it.
5. Move new techniques (optimised functions, newer system libraries) into the core function libraries used by current and future projects.
6. Consolidate several functions that act on the same type of control into fewer, parameterised ones to cut upkeep.
7. Refactor the architecture to carry the SUT change; do not bolt on features. Analyse and change the architecture so that compatible components exist for the next test scripts.
8. Keep naming conventions consistent with the standards already set.
9. Assess existing scripts for revision or removal: split complex, slow tests into smaller ones; eliminate those that run rarely or never to reduce complexity and clarify what must be maintained.

## 5. Other uses of automation tools [TAE-8.1.4]

- Environment setup and control: scripts that create test data or users in a new environment (for example calling a service that registers users), set up infrastructure, and clean up logs and other testware afterwards.
- Data ageing: adjusting date fields in a database so that data stays current.
- Screenshots and videos: UI automation tools can create them under chosen conditions, for release documentation or marketing material.

## 6. Improvement backlog template (practice note)

| ID | Problem and evidence | Improvement | Failures expected to disappear | Effort | Verification |
|---|---|---|---|---|---|
| I-1 | Cluster C2: 14 tests fail intermittently at the same step; fixed wait before a result appears | Replace the wait with polling plus timeout in the shared step | 14 tests, about 3 of 20 runs | Small | Run the 14 tests 30 times; failure rate target 0 of 30 |
| I-2 | Cluster C5: suite exceeds the night window by 40 minutes | Split into two parallel jobs; remove duplicated steps | Time-outs | Medium | Total time under the window on 5 consecutive nights |

Rank by failures removed per unit of effort; do the small, high-yield items first (practice note).

## 7. Verification of an improvement (practice note)

- Before: record the failure rate, duration and number of affected tests.
- After: rerun the same tests at least as many times as before, in the same conditions (including parallelism and environment).
- A cluster is closed when the after-measure meets the target for the agreed number of runs; otherwise reopen it with the new evidence.
