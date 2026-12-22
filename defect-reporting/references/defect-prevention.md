# Defect prevention, phase containment and follow-up testing

Read this before cross-defect analysis, defect metrics and recommendations (workflow steps 10 and 11). Citations in parentheses name the syllabus section a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

## 1. Three prevention practices

Defect prevention aims to make defects less likely to occur or recur and to stop them propagating to later phases of the SDLC. It is the responsibility of the whole team (CTAL-TA chapter 5 introduction). Sort every recommendation into one of its three practices:

| Group | Goal | Where it is covered |
|---|---|---|
| Prevent introduction | Fewer defects are created in the first place (a quality assurance concern) | CTAL-TA chapter 5 introduction |
| Prevent escape (phase containment) | Defects are detected and removed in the phase where they were introduced | CTAL-TA 5.2 |
| Prevent recurrence | Similar defects do not appear again | CTAL-TA 5.3 |

The test analyst contributes by taking part in risk analysis, reviewing requirements, models and specifications, taking part in retrospectives, collecting and evaluating defect data, and taking part in root cause analysis. The test analyst also assesses, usually with the test manager, whether the measures had the intended effect (CTAL-TA 5.1).

## 2. Phase containment and escape analysis

Phase containment means detecting and removing a defect in the same SDLC phase in which it was introduced; cost of quality is lowest when this is achieved (CTAL-TA 5.2; CTAL-TM 2.3.1). In Agile software development the shift left approach serves the same goal (CTAL-TA 5.2; CTFL 2.1.5).

For each defect:

1. Take the phase detected (observed) and the phase introduced (hypothesis) from the classification.
2. Decide whether it escaped. An escaped defect is one that a test activity which should have found it did not detect (ISTQB Glossary). Name that activity. Mark the answer "observed" when the record shows it, for example when it was found after release, or at a later test level although an earlier test covered the same condition. Mark it "conditional" when it depends only on the hypothesised phase introduced, and state the condition (practice note).
3. Name the earliest activity that could reasonably have detected it, using the table below.
4. Turn recurring patterns, not single cases, into recommendations.

| Where the defect most likely originated | Containment activity that could have caught it | Basis |
|---|---|---|
| Requirement, user story or acceptance criteria (ambiguity, omission, inconsistency) | Review of the test basis with a suitable review technique: checklist-based, scenario-based for flows and use cases, role-based for several user types, perspective-based reading where the tester tries to draft acceptance tests from it; hand off to test-analysis | CTAL-TA 5.2.2; CTFL 2.1.5 |
| Specification that can be modelled (data domains, states, business rules) | Model the specification: data-based models reveal overlapping, empty or missing partitions and missing parameter combinations; behaviour-based models reveal missing or faulty transitions, deadlocks and missing exception handling; rule-based models such as decision tables reveal omitted, inconsistent, ambiguous or redundant rules | CTAL-TA 5.2.1 |
| Model in the test basis (state transition diagram, activity diagram, decision table) | Analyse the model itself: missing, wrong or unreachable states and actions, incorrect guard conditions, overlapping, inconsistent or missing decision table rules | CTAL-TA 5.2.1 |
| Source code | Static analysis before dynamic testing or in the automated pipeline; tests written before the code; automated component tests in continuous integration | CTFL 2.1.5 |
| Non-functional behaviour found late | Start non-functional testing at component test level where possible | CTFL 2.1.5 |
| Interfaces between components or systems | Component integration and system integration testing with interface-focused test conditions (practice note) | Practice note |
| Configuration, build or deployment | Automated checks of configuration and deployment in the pipeline (practice note) | Practice note |
| Testware (false-positive or false-negative results) | Better test data and test environments; precise, unambiguous and complete test cases with clear expected results | CTAL-TA 5.1; CTAL-TA 1.3.2 |

Checklists used in reviews should be updated with defects that were previously missed (CTAL-TA 5.2.2). Recommend such an update whenever an escaped defect belongs to a category a checklist could cover.

## 3. Analysing test results to improve defect detection

CTAL-TA 5.3.1 describes five analyses. Recommend the ones the available data supports.

| Analysis | Data needed | What it shows | Typical recommendation |
|---|---|---|---|
| Predicted versus actual defect clusters | Defects by component, with severity and density; predicted risk areas | Areas with more defects than expected | More rigorous testing where actual clusters exceed predictions; weight severe defects more than many trivial ones |
| Defect detection percentage (DDP) | Defects found by a test level and defects found later that it could have found | Effectiveness of a test level | Investigate and strengthen a test level with low DDP, especially for severe defects |
| Structural coverage | Coverage measurements (e.g. statement, branch) | Areas the tests do not exercise | Add tests in low-coverage areas, chosen by risk level |
| Test gap analysis | Recent changes and which of them were tested | Changed code that was not tested | Target testing at untested recent changes |
| Defect arrival pattern | Defects found per iteration or period | Whether detection follows the expected pattern (e.g. the Rayleigh model) | A flat, low arrival rate when more defects are expected suggests weak tests |

Two cautions from CTAL-TA 5.3.1: the number of failed tests is not the number of defects, so use the deduplicated defects; and the severity of a defect can differ from the criticality of the test that found it.

## 4. Using defect data for process improvement

Defect report data supports improvement as follows (CTAL-TM 2.3.6):

- phases of introduction, detection and removal → assess phase containment and cost of quality, and improve defect detection in each phase;
- phase of introduction → find the phases where most defects originate and target prevention there;
- root cause information → change the process so that fewer defects are introduced;
- defect location → defect cluster analysis for risk-based testing and refactoring of troublesome components;
- re-opened defects → quality of fixes;
- duplicate and rejected defect reports → quality of defect reporting;
- all of the above → proactive measures that avoid errors in the first place.

## 5. Metrics

Compute a metric only when the input contains every value it needs. Write ratios as "name = formula = inputs = value" with the counting boundaries, and counts as "name: value (what was counted)". Say when the sample is too small to support a conclusion (practice note).

| Metric | Formula | Notes |
|---|---|---|
| Defect removal efficiency (DRE) | defects removed before release ÷ total defects | The total is unknown and is estimated or replaced by the defects found up to a set time after release; DRE does not separate prevention from detection (CTAL-TA 5.1) |
| Phase containment effectiveness (PCE), per phase | defects introduced and removed in the phase ÷ all defects introduced in that phase | High PCE means fewer defects escape (CTAL-TA 5.1); needs phase introduced for each defect |
| Defect detection percentage (DDP), per test level | defects found by the test level ÷ (defects found by the test level + defects found afterwards) | Glossary formula. CTAL-TA 5.3.1 adds: count as "found afterwards" only escaped defects that this test level could have detected; set counting boundaries such as a time limit after release and exclusions; break DDP down by severity |
| Defect density | number of defects ÷ size of the work product (e.g. per component, per thousand lines of code) | Named as a defect metric in CTFL 5.3.1; the size measure must be stated (practice note) |
| Counts by severity, priority, status, component, root cause | counts or percentages | Breakdowns used for test reporting (CTFL 5.3.1; CTAL-TM 2.1.3) |
| False-positive rate, blocked or inconclusive rate, duplicate rate, re-open rate | items of that kind ÷ all items analysed | Practice note; indicators for the quality of testware, test environments, defect reports and fixes (CTAL-TM 2.3.6) |

Cost of quality relates the costs of defect prevention, detection and removal (CTAL-TA 5.1). The ISTQB Glossary counts it as the total of prevention, appraisal, internal failure and external failure costs. Mention it qualitatively unless cost data is supplied.

## 6. Writing recommendations

Each recommendation needs:

- the group (prevent introduction, prevent escape, prevent recurrence, or testware and environment; the fourth group is a practice note that separates fixes CTAL-TA 5.1 lists under preventing escape);
- the defects or observations it is based on;
- a concrete change: which activity, work product, technique, checklist, test level or test environment;
- an owner role (e.g. product owner, developer, tester, test manager, whole team);
- a measure that would show its effect and how to read it (CTAL-TA 5.1).

Limit the list to the three to five actions with the most expected value (practice note); too many changes at once are hard to manage and verify (CTAL-TM 1.5.4). Present them as input for the next retrospective, where improvements are agreed and followed up (CTFL 2.1.6).

Illustration of a well-formed recommendation (neutral): "Add the boundaries of every numeric input range to the requirements review checklist. Group: prevent escape. Based on: DR-1, DR-3 (both boundary defects found in system testing). Owner: tester and product owner. Measure: share of boundary-related defects found in review rather than in later test levels."

## 7. Confirmation and regression testing after the fix

State for each defect what should happen once a fix is delivered (CTFL 2.2.3):

- Confirmation testing: re-run all tests that failed because of the defect, and add tests for any changes made to fix it. If time is short, at least repeat the reproduction steps and check that the failure no longer occurs. Preferably the person who ran the original test performs it (CTFL 1.1.2).
- Regression testing: check that the change caused no adverse effects in the same component, other components, connected systems or the environment, and that it did not introduce or uncover defects in unchanged areas (CTFL 2.2.3; ISTQB Glossary). Base its scope on an impact analysis of the change (CTFL 2.2.3); hand the prioritisation to risk-based-testing and new test cases to test-design.
- When the failure was found outside the regression suite, recommend adding a test for it (practice note).
