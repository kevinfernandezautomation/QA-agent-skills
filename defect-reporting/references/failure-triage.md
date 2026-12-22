# Failure triage: genuine failure or not?

Read this before deciding the disposition of observations (workflow steps 3 and 4). It explains the terms, gives an ordered decision procedure, and lists the checks for automated results, intermittent failures, user reports and static testing findings. Citations in parentheses name the syllabus section a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

## 1. Terms you must keep apart

| Term | Meaning (ISTQB) | How to apply it |
|---|---|---|
| Error (mistake) | A human action that leads to a defect (ISTQB Glossary; CTFL 1.2.3) | Never observed directly in test results. Mention it only in the root-cause hypothesis |
| Defect (fault, bug) | A flaw or shortcoming in a work product: it fails to meet its requirements or specifications, or it impairs the use the work product is intended for (ISTQB Glossary). Defects can be found in source code, in documents such as requirements and test scripts, and in supporting work products such as build files (CTFL 1.2.3) | The subject of a defect report. A defect in testware is still a defect, but not a defect of the test object |
| Failure | An event during execution in which a component or system fails to meet its requirements within specified limits (ISTQB Glossary): it fails to do what it should or does something it should not. Usually caused by executing a defect; can also be caused by environmental conditions (CTFL 1.2.3) | The evidence in a defect report. Not every defect causes a failure, and some only under specific conditions |
| Environmental condition | A cause of failure other than a human error and the defect it produced, e.g. radiation or electromagnetic fields causing defects in firmware (CTFL 1.2.3) | Rare in test environments (practice note). Do not confuse with a misconfigured test environment, which is a test environment issue |
| Root cause | A fundamental reason why a problem occurred, e.g. a situation that leads to an error (CTFL 1.2.3). The ISTQB Glossary defines it as a source of a defect whose removal reduces or eliminates that type of defect | Always a hypothesis until root cause analysis confirms it |
| Anomaly | A condition that deviates from expectation (ISTQB Glossary); in dynamic testing, a discrepancy between actual and expected results (CTAL-TM 2.3.1). Analysis decides whether it is a defect or something else (CTFL 5.5) | Use this word for every observation until it has a disposition |
| False-positive result | A test result that reports a defect which does not in fact exist in the test object (ISTQB Glossary) | Disposition "False-positive result". Use it only when the test reached the behaviour and the behaviour was correct |
| Blocked or inconclusive result | A test that could not check the behaviour under test, for example because the test environment was unavailable, setup failed or an assertion is missing (practice note; blocked and inconclusive statuses: CTAL-TM 2.1.3; CTAL-TAE 6.1.1, 7.1.3) | Disposition "Blocked or inconclusive". It says nothing about the test object: the behaviour stays unverified until a re-run |
| False-negative result | A test result that misses a defect that is present in the test object (ISTQB Glossary; CTAL-TM 2.3.1) | Suspect it when a test passes although the behaviour looks wrong or assertions are missing |
| Test oracle | A source for determining the expected result (ISTQB Glossary), such as a requirement, a specification or a test case's expected result | Cite it for every expected result. If it is only a test case, say that it was not checked against the test basis |
| Change request | A possible outcome of analysing an anomaly (CTFL 5.5); here, a request to change behaviour that is correct according to the test basis (practice note) | Disposition "Change request" |

Minimal illustration of the chain: a requirement says an input field accepts integers from 1 to 100. A developer misreads the upper limit (error) and codes the check as "less than 100" (defect). Entering 100 is rejected (failure). A candidate root cause could be an ambiguous requirement or a missing review step; it stays a hypothesis until analysed.

## 2. Decision procedure

Ask the questions in this order for each observation. Record the answer and the evidence for every question you rely on.

1. **Is there a test oracle?** Identify the expected result and its source. A test case's expected result counts. If it is the only source, record that the test basis was not seen and cap confidence at medium unless an independent source agrees. If no oracle exists, or part of the expected result has to be assumed, use the most plausible stakeholder expectation for that part. Label it "assumed oracle" and cap confidence at medium. If even that is unclear, the disposition is "Needs investigation" or, when the test basis is silent or contradictory, "Test basis defect".
2. **Is the failure planned?** Tests written before the functionality exists (test-first approaches) are expected to fail until the work is complete; such failures are typically not tracked through defect reports (CTAL-TM 2.3.1). A failing test linked to an open, known defect is "Duplicate or known defect".
3. **Was the test valid?** Run the validity checks in section 3. If one of them explains the failure and the test object is not required to handle that condition, the disposition depends on how far the test got. If the test reached the behaviour and the behaviour was correct, it is "False-positive result". If the problem stopped the test before it checked the behaviour, it is "Blocked or inconclusive".
4. **Does the actual result contradict the test basis?** If yes, the disposition is "Defect".
5. **Does the actual result match the test basis?** If the test basis is wrong, ambiguous or contradicts another source, the disposition is "Test basis defect". If the test basis is correct and someone simply wants other behaviour, it is "Change request".
6. **Is it the same defect as another observation or an existing report?** Group it with the other observation, and keep the disposition "Defect". If it matches a report that existed before this analysis, use "Duplicate or known defect" (section 6).
7. **Still undecided?** Use "Needs investigation" and list exactly what information would settle it.

Precedence rule: when a validity problem triggered the failure but the test object is required to cope with it (for example to reject invalid data with a clear message, or to survive an unavailable dependency), the disposition is "Defect", not "False-positive result" (practice note).

If you do not know whether such a requirement exists, apply the rule for that case in SKILL.md step 3; do not guess.

## 3. Validity checks

The causes below are the usual non-product reasons for an anomaly (CTAL-TA 1.2.4; CTAL-TAE 6.1.2, 7.1.3). Check them before concluding that the test object is at fault.

| Area | What to check | Typical signals of a non-product cause |
|---|---|---|
| Test environment | Availability, versions and configuration of the test object and its dependencies; resource limits; network; outages at the time of the run; which side failed (test object, dependency or test harness) | Many unrelated tests fail at the same moment with the same infrastructure error; timeouts or connection errors before the test reaches the behaviour under test; system logs show an outage during the run |
| Test data | Existence, state and validity of the data the test needs; data consumed or changed by earlier tests; expired or time-dependent data | Failure disappears with fresh data; "not found" or "already exists" errors on setup records |
| Preconditions, setup and teardown | Required state reached before the test step; cleanup from previous tests | Failure in a setup step; result depends on the order in which tests run |
| Test script or automation code | Locators, waits and synchronisation, assertions, comparison logic, recent changes to the test code | Actual and expected values appear identical but the test fails (likely defect in the test automation, or an invisible difference such as whitespace or encoding); failure starts right after a test code change |
| Expected result | Expected result in the test case against the current test basis | Test case still reflects an older version of the requirement |
| Interpretation of the specification | Whether the tester's reading of the test basis is the only reasonable one | Two plausible readings exist: disposition "Test basis defect", not "Defect" |
| Test tooling and pipeline | Runner, agents, test harness, reporting tools | Test reported as failed without any assertion output; tool crash |

If you can, re-execute the failed test in isolation or manually and record the result (CTAL-TA 1.2.4; CTAL-TAE 7.1.3). Record test environment problems and testware defects with their cause: they are input for improving test data, test environments and test cases (CTAL-TA 5.1).

## 4. Automated test and CI/CD results

Work through each failure in this order (paraphrasing CTAL-TAE 6.1.2):

1. Check whether the same failure appeared in earlier runs. It may be a known defect in the test object or in the test automation.
2. Identify the test case and what it verifies, using its identifier in the result or the test management system.
3. Locate the test step where the failure occurred.
4. Compare the recorded state of the test object (logs, screenshots, API or network traces) with the expected result.
5. Only when the state of the test object differs from the expected result, write a defect report and attach the logs that justify it.

Use correlation or trace identifiers, where the logs contain them, to follow one request through the components involved (CTAL-TAE 6.1.2). Treat the results of the test automation as primary data and data from the test object as secondary (CTAL-TAE 6.1.2).

Analyse unexpected passes as well as unexpected failures. Check that every test has the assertions it needs; a missing assertion makes the result inconclusive (CTAL-TAE 7.1.3).

When a dependency was unavailable during the run, list the tests that need it. A failed test among them is usually "Blocked or inconclusive", but apply the precedence rule in section 2 first. A test among them that passed anyway may not have checked anything, so suspect a false-negative result (practice note).

## 5. Intermittent failures

An intermittent failure may come from the test case, the test object, the test automation framework, hardware or the network (CTAL-TAE 7.1.3). Do not assume it is a false-positive result.

1. Re-run the test several times in isolation and in its normal suite; record "failed n of m runs" and the conditions of each run (practice note).
2. Compare failing and passing runs: timing, order of tests, data, parallelism, load, resource usage, environment node.
3. If failures correlate with concurrency, timing or resource exhaustion in the test object, treat it as a candidate defect of the test object (such defects often fail only under specific conditions, CTFL 1.2.3).
4. If failures correlate with test code (fixed waits, shared state between tests, order dependence) or with an environment node, record a testware or environment issue with that evidence.
5. If nothing correlates, use "Needs investigation" and list the data to collect (practice note). Never drop the observation. Tests that do not give a reliable result may be moved out of the active automated suite and analysed separately to find the root cause (CTAL-TAE 7.1.2); keep the observation recorded with that status.

## 6. Deduplication

- The relation between failed tests and defects is many-to-many: count and report defects, not test failures (CTAL-TA 5.3.1).
- Group by failure signature (practice note): same error type and message at the same location; same failing operation, function or interface; same first failing version or change; same triggering data or condition.
- Treat differing symptoms in one area as separate defects unless evidence ties them to one defect; link them as "possibly related".
- When one observation reveals two independent deviations, split it into two defects.
- Grouped observations keep the disposition "Defect"; see SKILL.md step 4 for when "Duplicate or known defect" applies instead.
- Merge new evidence into an existing report rather than creating a new one. Propose re-opening a closed report when the failure returns after a confirmed fix (practice note; Re-opened is a common additional defect state, CTAL-TM 2.3.1).
- CTAL-TM 2.3.1 recommends representing duplicates and false-positive results by a separate defect state, or by Rejected with the reason recorded, because they help later analyses aimed at improving the test process. Keep them visible in your output for that reason.

## 7. User reports and production observations

1. Extract the claim: what the user did, what happened, what they expected, when, where, with which version and configuration.
2. Separate the user's expectation from the test basis. If they differ and the test basis is correct, the disposition is "Change request". If the behaviour misled the user, consider a defect in interaction capability (usability) or in user documentation; documentation is a work product that can contain defects (CTFL 1.2.3).
3. Try to reproduce in a test environment. If the claim matches the failure signature of a failure seen in another observation, group it with that observation and say that the match is by signature only (practice note). Otherwise, if you cannot reproduce it, use "Needs investigation" and list the details to request from the reporter.
4. Note frequency and the number of users affected only when the evidence states them.
5. Copy the reporter's words as evidence, but leave out or mask their identity and other personal data (practice note).

## 8. Static testing findings

Reviews and static analysis find defects directly, without a failure (CTFL 1.1.2). Handle them in the same way as other defects (CTFL 5.5): report the location in the work product, what is wrong and why (with the rule, standard or test basis element broken), and leave out reproduction steps. Hand the review of a test basis itself to test-analysis.
