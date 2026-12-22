# Estimation worksheets

Use this file in **Workflow Steps 1, 2 and 5–8** for the task breakdown template, the influencing-factor checklist, the defect-effort model, the reconciliation rule, the trade-off and change-impact tables, and tracking against actuals. Citations in brackets name the syllabus learning objective or section a statement is based on. Numbers in illustrations are invented. Content marked "(practice note)" goes beyond the syllabi.

Sections: 1 Task breakdown · 2 Influencing factors · 3 Defect-effort model · 4 Reconciliation · 5 Trade-offs · 6 Change impact and re-estimation · 7 Tracking and calibration

---

## 1. Task breakdown template (practice note)

Estimates of small tasks are usually more accurate than those of large ones, so break the work down [FL-5.1.4]. A breakdown structure scopes the work and helps to build a high-level schedule [CTEL-TM 6.2.1]. Walk through the activities of the test process and keep the ones in scope.

| Activity | Example tasks | Typical size driver |
|---|---|---|
| Test planning | Write and agree the test plan; set up reporting | Number of stakeholders, plan type |
| Test monitoring and control | Collect metrics, report, hold status meetings, take control actions | Duration of the project, reporting frequency |
| Test analysis | Review the test basis, derive test conditions | Number and complexity of requirements or stories |
| Test design | Select techniques, derive test cases, specify test data | Number of test conditions, risk level |
| Test implementation | Build test procedures, automate, prepare test data, set up test environment | Number of test cases, automation share, environment complexity |
| Test execution | Run tests, log results, analyse failures, report defects | Number of test cases, number of cycles, defect rate |
| Retest and regression | Confirm fixes, run regression tests | Expected defects, regression suite size |
| Test completion | Archive testware, hand over, write the completion report, lessons learned | Size of testware |
| Overhead | Meetings, training, tool administration, waiting for environments or builds | Team size, tool and environment maturity |

For each task give: ID, description, driver value, assumption, and (where used) the (a, m, b) values. Tasks that are often forgotten: environment and test data preparation, retest cycles, defect investigation, meetings, and training on new tools or domain knowledge.

## 2. Influencing factors (CTEL-TM 6.2.1)

Record each factor with evidence. "Higher effort" and "lower effort" signs are practice notes.

| Factor | Question | Sign of higher effort | Sign of lower effort |
|---|---|---|---|
| Complexity of the software | How complex are the rules, interfaces and data? | Many interacting rules or interfaces | Simple, isolated functions |
| Incoming quality of the software and documents | What is the expected defect level and how complete is the test basis? Who else tests before us? | Little prior testing, vague documents | Strong earlier testing, precise test basis |
| Change control and configuration management | Are versions and changes controlled? | Frequent uncontrolled changes | Stable, traceable builds |
| Maturity of the test process | Are procedures, templates and tools established? | Ad hoc process | Defined, repeatable process |
| Maturity of the project team | Experience with domain, product and tools | New team, new domain | Experienced team |
| Type of SDLC | Sequential, iterative, hybrid | Late, large test phases with rework | Early and continuous testing |
| Reliability of defect fixes | How often do fixes fail retest? | Many failed or reopened fixes | Fixes mostly correct |
| Support for test environments | Who provides and maintains them, with what lead time? | Shared, unstable, slow to get | Stable, on demand |
| Cost and availability of business resources | Can business experts take part when needed? | Scarce or costly business experts | Available when needed |

## 3. Defect-effort model (CTEL-TM LO-6.2.2, practice-note formulas)

Purpose: estimate how many defects will be discovered, resolved and delivered, and the testing effort that handling them causes. Size (code lines, function points, developer hours) and complexity indicate the expected number of defects. The rate per unit comes from the team's history, industry averages or comparable organisations [CTEL-TM 6.2.1].

Inputs: size S, defects per size unit d (history), share of defects that testing finds (defect detection percentage, DDP, from history), average handling time per defect, expected share of failed fixes (practice note).

Steps:
1. Expected defects present: D = S × d.
2. Found by testing: F = D × DDP, where DDP = defects found by testing / (defects found by testing + defects found afterwards).
3. Resolved: R = F × (share of found defects that will be fixed before the end of testing).
4. Delivered (still present at release): D − R.
5. Handling effort = F × (investigation + documentation + retest time per defect) × (1 + share of failed fixes).

Illustration: S = 80 function points, d = 0.8 defects per function point, so D = 64. DDP = 85 %, so F ≈ 54. If 90 % of found defects are fixed: R ≈ 49 and 15 defects are delivered. Per defect: 1.5 h investigation + 0.5 h documentation + 1.0 h retest = 3 h; with 10 % failed fixes, effort = 54 × 3 × 1.1 ≈ 178 person-hours.

Rules: show the history behind d and DDP; give a range (low and high rates); never use a rate you cannot source; report this effort as a separate line. Use the same figures during the project to judge whether discovery is better, worse or as expected [CTEL-TM 6.2.1].

## 4. Reconciliation rule (practice note)

1. Table the results per task and in total.
2. For each row compute the difference as (higher − lower) / lower.
3. For rows above about 20 %: identify the cause (scope, assumption, data, optimism) and write it down. Align the assumptions and, where possible, repeat the technique with the aligned assumptions.
4. If the difference remains, choose the value that is backed by the better evidence and say why; or carry the wider range forward.
5. Never present the average of two results as if it were a third technique.

## 5. Trade-off options (CTEL-TM LO-6.2.5, option list is a practice note)

When the estimate exceeds the time, budget or capacity, give stakeholders choices instead of a smaller number. Use historical information from past projects and the priorities stakeholders gave.

| Option | Effect on estimate | Effect on quality or risk |
|---|---|---|
| Reduce scope by risk level | Lower | Residual risk rises in the low-risk areas; list them |
| Lower thoroughness (weaker coverage criterion) | Lower | More defects may escape; name the areas |
| Add people or tools | Duration shorter, effort may rise | Ramp-up cost; limited by parallelism |
| Automate more | Higher now, lower later | Pays back over repeated runs only |
| Move the date or the release | None | None, but business impact |
| Reduce delivered features | Lower | Less to test and to ship |

## 6. Change impact and re-estimation (CTEL-TM LO-6.2.4)

For every project-wide change in scope, budget, goals or schedule fill one row:

| Change | Affected tasks | Technique re-applied | Old range | New range | Difference |
|---|---|---|---|---|---|

Keep a log of all changes so the cumulative effect stays visible (practice note). The test manager has a role in the change management process [CTEL-TM LO-6.2.6]; in practice that means making the testing impact of a change visible to those who decide, so that testing effort is not left out of a change decision (practice note).

## 7. Tracking and calibration

During the project, compare actual effort with the estimate for each finished task and for the project, identify deviations and propose measures as part of test control [CTEL-TM LO-6.2.3]. Practice note:

- Variance = (actual − estimate) / estimate. Report it per task type, because a pattern (for example always +30 % on test environment tasks) points to a wrong assumption.
- Re-estimate the remaining work when variance on finished tasks exceeds an agreed limit (for example 20 %) or a trigger from Step 8 occurs.
- At the end, store estimate versus actual per task type, the ratios (test to development effort, per level) and the defect figures. These feed the next ratios and defect models.
