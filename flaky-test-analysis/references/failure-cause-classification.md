# Failure cause classification and intermittent failures

Read this at Steps 3 to 5 of the workflow. It lists the cause classes with the signals and evidence that separate them, an ordered decision procedure, special cases, a repeat protocol for intermittent failures and rules for quarantining tests. Citations in square brackets name the learning objective a statement is based on. Content marked "(practice note)" goes beyond the syllabus.

## 1. Where a defect can be [TAE-7.1.3]

A failure or unexpected pass can come from the test case, the SUT, the test automation framework, the hardware or the network. Add environment data and tool setup to the list when you investigate (see Step 2). The tables below refine this into cause classes (practice note).

## 2. Cause classes, signals and evidence (practice note)

| Class | Typical signals | Evidence that confirms it | Owner and usual remedy |
|---|---|---|---|
| Product (SUT) defect | Fails the same way on every run of that build; the logged SUT state differs from the expected result; fails in several environments; SUT logs show an error at the failing step | Reproduction by a person or a second test; SUT log entries at the matching time or correlation identifier; expected result traced to a requirement or other oracle | Development; report with logs (defect-reporting) |
| Test case or script defect | Fails right after a test change; wrong expected value; wrong data assumption; an assertion that checks the wrong thing; the SUT behaves as specified | Compare with the test basis; the SUT state is correct in screenshots or logs while the test reports failure | Test automation engineer or test analyst; correct the script or the test case |
| Framework (automation solution) defect | Many unrelated tests fail at the same helper function; failure after a framework or tool upgrade; wrong status or report content; actual equals expected but the test fails | Failure disappears when the previous framework version is used; unit-level test of the helper fails | Test automation engineer; fix the library, add component tests of the framework |
| Environment | Mass failures at one time; connection or timeout errors before the behaviour is reached; failures on one machine or agent only; resource exhaustion; wrong version deployed | SUT and infrastructure logs show an outage or resource peak; same test passes on another environment | Environment owner; repair, add pre-run checks (smoke checks of connectivity) |
| Test data | Fails after data was consumed, expired or changed; collisions between parallel tests; works on fresh data only | Data state differs from the precondition; data created by another test or run | Test owner; create data in setup, isolate data per test, refresh or age data |
| Timing and synchronisation | Intermittent; passes on rerun; fails more under load or on slow machines; hard-coded waits | Failure rate changes with machine speed or load; adding a condition-based wait removes it | Test automation engineer; replace fixed waits (see improvement-and-restructuring.md) |
| Order or shared-state dependency | Passes alone and fails in the suite, or fails only after a particular test; depends on which tests ran earlier | Failure follows a test order; fails when run in parallel | Test owner; make tests independent and atomic with fixtures |
| External dependency | Fails when a third-party service is slow or unavailable; differs by time of day | Logs of the outgoing call show errors or delays | Use a test double for the dependency in the automated run, or run a separate check of the dependency |
| Unknown | Evidence insufficient | State the experiment or log needed | Keep as open question with an owner |

## 3. Decision order (practice note on top of [TAE-6.1.2])

1. Is the environment healthy for the whole run? If not, mark all affected results "environment" and stop classifying them individually.
2. Is the same failure in the history? Link it to the known cause or defect.
3. Did the test reach the behaviour under test? If it failed during setup or before the checked step, the result is inconclusive for the product.
4. Does the logged SUT state differ from a justified expected result? Then it is a product defect.
5. Does the SUT state match the expectation and the test still failed? Look for a test, framework or comparison problem.
6. Does the result change when nothing else changes? Treat it as intermittent and go to the repeat protocol.
7. Still unclear: class "unknown" plus the experiment that would decide.

## 4. Special cases

- **Actual equals expected but the test failed**: the automation probably has a defect, or a mismatch invisible to the eye (spaces, number format, time stamps). Tool-supported comparisons can ignore expected differences such as dates and times while highlighting unexpected ones [TAE-6.1.1, TAE-6.1.2].
- **Environment unavailable or partly available**: every test may fail with one cause, or tests on the missing parts fail with seemingly real defects; SUT logs show the outage [TAE-6.1.2].
- **Passed unexpectedly or unclear**: missing assertions can give inconclusive results [TAE-7.1.3].
- **Fails only when automated**: the tooling may alter the SUT's behaviour or performance (intrusiveness); developers may require manual reproduction [TAE-7.1.2].
- **Failure after a framework or tool upgrade**: run representative sample tests on the new version before rolling it out (practice note, in line with [TAE-8.1.2]).

## 5. Repeat protocol for an intermittent test (practice note)

Use it only when you can execute tests. Record every run's result, duration and log location.

| Experiment | How | What it tells you |
|---|---|---|
| A. Baseline | Rerun the test alone, unchanged, k times (start with 20) | The failure rate in isolation |
| B. In suite | Run the whole suite, or the original neighbours, k times | Whether other tests influence it |
| C. Order | Run in reversed or shuffled order | Order dependency |
| D. Parallelism | Run alone, then with the same parallel jobs as the pipeline | Data or resource collisions |
| E. Load and speed | Run on a slower or loaded machine, or limit CPU and memory | Timing sensitivity |
| F. Time and data | Run at different times, on fresh and used data | Time, date and data dependence |
| G. Logs | Compare debug logs and screenshots of passing and failing runs side by side | The first point where they diverge |
| H. Replay | Replay logged actions with the same timing and the same random values | Reproducibility [TAE-6.1.1] |

Reading results:

- Change one condition at a time; note which change moves the failure rate.
- If a test fails in none of k runs, the true failure rate is only known to be below about 3/k with 95% confidence (the rule of three). Twenty clean runs mean "below about 15%", not "fixed".
- Report the rate as failures over runs (for example 3/20), never as a verdict.

## 6. Quarantine rules (practice note)

Tests with unreliable results leave the active suite and are analysed separately, because analysing the same failures repeatedly wastes time [TAE-7.1.2].

- Quarantine means: the test is still run on a schedule, results are reported separately and do not gate the pipeline.
- Each quarantined test has an owner, a cause hypothesis, a date of entry and an exit criterion (for example "20 consecutive clean runs after the fix").
- Review the list at a fixed interval; a quarantine without review is a deleted test.
- Report the number of quarantined tests next to the pass rate; a rising number is a quality signal about the automation.
- The risk the test covered stays open while it is quarantined; state which risk, and cover it manually or with another test if it matters.
