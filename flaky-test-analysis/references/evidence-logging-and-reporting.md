# Evidence, logging and reporting

Read this at Steps 1 and 7 of the workflow. It lists the evidence sources, what test and SUT logs must contain, the status vocabulary, how to correlate logs, what a test progress report holds for each audience, and how to define metrics. Citations in square brackets name the learning objective a statement is based on. Content marked "(practice note)" goes beyond the syllabus.

## 1. Evidence sources [TAE-6.1.1]

| Source | Examples |
|---|---|
| SUT logs | Web or mobile UI, APIs, applications, web servers, database servers |
| Framework logs | An audit trail of what the automation did |
| Build and deployment logs | Which version was built and deployed, with which result |
| Production or performance data | Monitoring in production for trends; logs of load, stress and spike tests in a performance environment |
| Screenshots and recordings | Native to the tool or from other tools |

The test automation solution has automated testware at its core, so it can be extended to record information about its own use. An addition to the underlying testware (such as recording the start and end time) benefits every test script above it [TAE-6.1.1].

## 2. What the automation log should contain [TAE-6.1.1]

- The test case being executed, with start and end time.
- The execution status: passed, failed or automation failure; inconclusive is also possible. An automation failure is a failure whose defect is not in the SUT. Define the statuses clearly and consistently across the organisation.
- Low-level detail of significant steps, with timing.
- Dynamic information about the SUT found by the test with the help of other tools, such as memory leaks. Actual results and failures belong with the suite that was running.
- A counter in reliability or stress tests that repeat many cycles.
- Random values or random choices used by a test.
- All actions performed, in a form that allows replay with the same steps and timing, to reproduce a failure and capture more information. The SUT can log the same action information to help reproduce failures found by customers.
- Screenshots saved during execution for root cause analysis.
- On failure, everything needed to analyse the defect and to continue testing: crash dumps, stack traces, and any logs that could be overwritten (for example cyclic buffers on the SUT).
- Colour can distinguish kinds of information (failures versus progress), which helps readers.

## 3. What the SUT log should contain [TAE-6.1.1]

- For a defect: date and time stamps, source location and error messages.
- At start-up: configuration information such as software and firmware versions, SUT configuration and operating system configuration.
- Searchability, so that a failure seen in the automation log can be found in the SUT log and the other way round.
- Time stamps that let logs from different sources be synchronised, which makes correlation of events at the time of a failure possible.

## 4. Correlation [TAE-6.1.2]

If the SUT writes audit logs of interactions (UI sessions or API calls), each interaction usually carries a unique identifier passed on to every subsequent call and integration. This correlation or trace identifier lets the behaviour of the system be traced back from one request; have the automation log it with each step.

## 5. Log levels (practice note)

Use a small, documented set of levels so that analysis can raise detail when needed: fatal, error, warning, info, debug, trace. Raise to debug or trace when you investigate an intermittent test, then lower again to keep logs readable.

## 6. Test progress report [TAE-6.1.3]

Logs describe steps in detail but cannot give an overview; a concise report is produced and published after each suite execution, ideally by a report generator.

Content:

| Section | Content |
|---|---|
| Results | Which tests passed, failed or were inconclusive; the reasons for failures |
| SUT information | Version and build under test |
| Environment | Documentation of the test environment in which tests ran |
| History | Execution history per test; who created or last updated each test, as that person usually investigates failures |
| Follow-up | The person responsible investigates the cause, reports the defect, follows up on the fix and verifies the fix |
| Automation health | Report is also used to diagnose failures of automation components |

Publishing: upload to a site (cloud or on premises), send to a mailing list, or push to a test management tool; subscription by email or chat message helps ensure it is read. Keep a history of reports so that tests or suites with frequent regressions can be spotted.

Audiences [TAE-6.1.3]:

| Audience | Typical roles | Interest |
|---|---|---|
| Management | Architect, delivery or program manager, test manager | Trends: tests added since the last run, change in pass-fail ratio, reliability of the automation and the SUT |
| Operational | Product owner, business representative, business analyst | Product-use related metrics |
| Technical | Team leader, scrum master, administrators, test leader, test automation engineer, tester, developer | Lower-level detail |

Dashboards aggregate data from pipeline logs, project tools and code repositories and show trends: defect clusters, defects spreading to certain environments, SUT performance degradation, build reliability. Some tools use machine learning to analyse logs, which can cut time spent finding broken locators, deciding whether a failure is in the SUT or the automation, and grouping common defects [TAE-6.1.3]. Review their groupings before relying on them (practice note).

## 7. Metrics and their definitions (practice note)

State the formula, the window and the population every time.

| Metric | Definition | Use and caution |
|---|---|---|
| Pass rate | Passed ÷ executed, per run | Excludes inconclusive results; report those separately |
| Failure rate of a test | Failed runs ÷ executed runs of that test over a window | Identifies fragile tests; needs at least ten runs |
| Flip rate | Status changes between consecutive runs on unchanged code ÷ (runs − 1) | High flip rate with low failure rate marks flaky tests |
| Rerun-to-green share | Failures that pass on an immediate rerun without change ÷ all failures | Direct measure of unreliable results |
| Failures per cause | Failing tests grouped by cause class and cluster | Shows whether one defect explains many failures |
| Inconclusive share | Inconclusive ÷ executed | Rising value points to missing assertions or environment problems |
| Quarantined tests | Count and age | Growth signals loss of confidence in the suite |
| Execution time | Total and per test, including build and setup time | Trend toward the limit of the available time window |
| Tests added | Change in number of automated tests since the last run [TAE-6.1.3] | Progress only; says nothing about coverage |

Do not present failure counts as product quality: a single product defect can fail many tests, and an environment outage can fail all of them.
