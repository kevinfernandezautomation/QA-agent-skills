# Selecting, prioritising and skipping regression tests

Read at Steps 5, 6 and 7 of the workflow. Citations: [FL-2.2.3] confirmation and regression testing, [FL-5.1.5] test case prioritization, [FL-5.2.3] and [FL-5.2.4] product risk, [TA-1.2.3] test implementation, [CTAL-TM 1.3.4] and [CTAL-TM 1.3.6] risk-based testing. Statements marked "(practice note)" go beyond the syllabi.

## 1. Confirmation tests

Confirmation testing confirms that the original defect has been fixed [FL-2.2.3]. Depending on risk, test the fixed version in one or more of these ways:
- re-execute the tests that failed because of the defect;
- add new tests when changes were needed to fix the defect, for example when the defect was missing behaviour;
- under tight time or money, at least repeat the steps that reproduced the failure and check that it no longer occurs.

Record which of these three applies to each fix and why (practice note: higher risk, fuller confirmation).

## 2. Selection approaches (practice note)

The syllabus asks for an impact analysis and a risk-based scope; it does not name selection algorithms. These are common approaches. Name the one you used.

| Approach | How | Use when | Weakness |
|---|---|---|---|
| Re-run everything | Run the whole suite | Suite is small or fast, the change is large or the system is critical | Cost grows with every release |
| Impact-based | Select the tests that trace to impacted items | Reliable traceability and a sound impact list | Misses regressions the impact list did not predict |
| Risk-based | Select by risk level of the impacted items, dropping low-risk ones | Time is limited | Depends on the quality of the risk levels |
| Change-history-based | Add the tests of areas that regressed or changed together before | Defect history exists | Needs reliable history |
| Smoke or sanity set | A small fixed set of tests across the core flows | Always, as a safety net | Shallow by design |

A practical combination: all confirmation tests, then impact-based tests for impacted items of high and medium risk, then the smoke set, then low-risk items if time allows.

## 3. Selecting by traceability

1. For each impacted item (IMP-n), list the test conditions or coverage items that concern it.
2. List the existing tests that exercise those conditions or items, at every test level that matters [FL-2.2.3].
3. For each such test, check it is still valid for the changed behaviour: an expected result that the change legitimately altered is a test to update, not a regression; mark it "update expected result, then run" (practice note).
4. If no test exists, record a gap with the impacted item and a suggested technique; do not select a loosely related test to hide the gap.
5. If several tests cover the same item, choose by the strongest one: highest risk coverage, lowest cost, most reliable (practice note).

Selection is explainable when each selected test shows the impacted items it covers, and each impacted item shows its tests or its gap.

## 4. Prioritisation strategies

The most commonly used strategies are [FL-5.1.5]:

| Strategy | Order of execution | Detail |
|---|---|---|
| Risk-based | Tests covering the most important risks first | Uses the results of product risk analysis [FL-5.2.3] |
| Coverage-based | Tests achieving the highest coverage first | Total coverage orders all tests by their own coverage; additional coverage picks the highest first and then, at each next step, the test adding the most coverage not yet reached |
| Requirements-based | Tests tracing to the most important requirements first | Requirement priorities are set by stakeholders |

Ideally tests run in priority order, but dependencies among tests or features can prevent it [FL-5.1.5]. Tests related to each other (new features, regression) can be executed together in one run [TA-1.2.3].

### Worked example of additional coverage prioritisation (neutral)

Coverage items: C1 to C8. Tests cover: T1 {C1, C2, C3, C4}; T2 {C3, C4, C5}; T3 {C6, C7}; T4 {C1, C2}.
- Pick T1 first (4 items, the most).
- Next, pick the test with the most items not yet covered: T2 adds {C5} = 1; T3 adds {C6, C7} = 2; T4 adds 0. Pick T3.
- Next: T2 adds {C5} = 1. Pick T2. T4 adds nothing and runs last, or is a candidate for removal.
- Order: T1, T3, T2, T4. Coverage after each step: 4/8, 6/8, 7/8, 7/8 (C8 is covered by no test: a gap).

Using total coverage instead would give T1 (4), T2 (3), T3 (2), T4 (2): T2 runs second though it adds little.

### Practice notes on ordering

- Combine strategies explicitly: for example risk first, additional coverage within the same risk level, requirements priority to break ties.
- Put cheap, fast and reliable tests early; put long or flaky tests where their failure costs least.
- Stop rules: define exit criteria for the regression run in advance (for example no open critical failures, all "must run" tests executed) [FL-5.1.3].

## 5. Decide what to skip

Skipped tests should carry a lower risk level than the tests that are run; this is also a test of whether risk-based testing has worked [CTAL-TM 1.3.6]. The risk level influences the extent of regression testing [CTAL-TM 1.3.4], and regression testing is one of the measures taken in response to analysed product risks [FL-5.2.4].

Tier the selected and skipped tests (practice note):

| Tier | Contents | Rule |
|---|---|---|
| Must run | Confirmation tests, tests of high-risk impacted items, the smoke set | Never skipped without a stakeholder decision |
| Should run | Medium-risk impacted items | Run if time allows; skipping needs a recorded reason |
| Can defer | Low-risk impacted items and unaffected areas | Deferred to the next full regression, with a date |
| Retire | Obsolete or redundant tests | Handled in suite maintenance |

For each skipped test or area, write a residual risk statement:

> Not run: <test or area>. Reason: <reason>. Risk level: <low / medium / high>. If a regression exists here, <consequence>. Mitigation: <monitoring, next cycle, manual spot check>. Accepted by: <role>.

Never write "no risk". Write what is not known (practice note).

## 6. Selection record

| Test | Level | Impacted items | Risk level | Tier | Order | Automated | Reason for selection |
|---|---|---|---|---|---|---|---|
| T-12 | system | IMP-1, IMP-4 | high | must run | 3 | yes | Covers the changed calculation and the report that reads it |

## 7. When you cannot run the tests

- Deliver the table above and the skip list; set the result column to "not run".
- Say what could not be checked: missing traceability, missing history, unknown dependencies.
- Offer what a reviewer can check quickly: that every impacted item has a test or a gap, and that every skip has an owner for the risk.
