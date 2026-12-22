---
name: root-cause-analysis
description: Classifies defects uniformly, finds patterns, selects the defects worth analysing and applies structured causal analysis (five whys, cause-effect diagrams, inspection-style cause records, taxonomy-based analysis) to identify root causes rather than symptoms. Recommends preventive and detection-improving actions, derives measures with the Goal-Question-Metric approach and tracks whether the actions worked. Covers defect detection percentage, phase containment, defect clusters, arrival patterns and Pareto selection. Use when asked to "do a root cause analysis", "why do these defects keep happening", "classify our defects", "analyse the escaped defects", "run a retrospective on defects", "five whys", "fishbone diagram", "how do we prevent this defect type", "improve defect detection" or "measure the effect of our improvement".
metadata:
  title: "Root Cause Analysis"
  activity: "Reviews & defects"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CTAL-TA v4.0; ISTQB CTEL-ITP v1.0 (2011); ISTQB CTAL-TM v3.0"
  glossary: "ISTQB Glossary terminology"
  summary: "Classifies defects, finds root causes with structured causal analysis and proposes prevention actions with measures of their effect."
---
# Root Cause Analysis

Find why defects occur, not only what they are, and recommend actions that stop them from recurring. Root cause analysis identifies the underlying causes of defects rather than their symptoms, and its primary aim is to prevent recurrence [TA-5.3.2]. Because there are usually too many defects to analyse one by one, classify them first and analyse the defect types that occur most or matter most [TA-5.3.2].

Citations in brackets name the learning objective or syllabus section a statement is based on, for example [TA-5.3.2] or [CTEL-ITP LO-4.2.7]. Statements marked "(practice note)" are practical guidance added beyond the syllabi.

## When to use

- A user asks why defects keep occurring, which defects escaped and why, or how to prevent a defect type.
- A set of defect reports must be classified and analysed for patterns, clusters, phase of introduction or weak detection.
- A retrospective, release review or inspection needs causal analysis of selected defects.
- Improvement actions for development or testing need to be chosen, and their effect measured.
- Test results suggest that defect detection is ineffective and the reasons are unclear [TA-5.3.1].

## When not to use

- A single failure must be turned into a complete defect report, with a root-cause hypothesis → **defect-reporting**.
- Reviewing a work product to find its defects → **work-product-review**; this skill starts from the defects that reviews, tests and production produced.
- Producing test progress or completion reports → **test-monitoring-and-reporting**.
- Investigating unstable automated tests → **flaky-test-analysis**.
- Setting test priorities from product risk → **risk-based-testing**; its inputs can include the defect clusters found here.

## Inputs

Required: defect data for a defined scope (an export or pasted list of defect reports, review logs or incident records).

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Fields per defect: description, location, severity, status, detection phase or test level, version, fix information | Steps 1–3 | Classify from the description; mark each such value "proposed" and note the data gap |
| Existing classification scheme or taxonomy | Step 2 | Use the default attribute set in `references/defect-classification-and-selection.md` |
| Phase or activity in which each defect was introduced | Steps 3, 5 | Infer from the fix and mark as hypothesis |
| Test results by level, number of tests, coverage data | Step 3 | Analyse defect data only |
| Process descriptions (development and test process, review practices, checklists) | Steps 5–6 | Ask for them as open questions; state the cause hypotheses as unconfirmed |
| Improvement goal and stakeholders | Steps 6–7 | Propose a goal and ask for confirmation |
| Earlier analyses and open actions | Steps 6, 8 | Treat as a first analysis; no baseline |

Never stall. Record each gap as an assumption (A-n) with its impact and continue; raise a question (Q-n) only where the answer could change a cause, an action or a measure. Say clearly when the sample is small: counts from a few defects are anecdotes, not statistics (practice note).

What you can do: an AI agent can classify, count, rank and draft causal analyses from the data and documents given. It cannot interview the people involved; causes that rest on process knowledge you do not have stay hypotheses with the question that would confirm them. Never name individuals as causes; analyse the process (practice note).

## Workflow

### 1. Define the question and gather the defect data

- State the purpose and scope: product, releases or period, test levels, defect sources (reviews, testing, production) and the decision the analysis supports.
- Collect the detailed defect data needed for classification and statistical analysis [TA-5.1.1]. Check completeness and consistency: missing detection phase, free-text locations, duplicates, rejected reports.
- Record the data quality limits and the number of defects analysed out of the total.

### 2. Classify the defects uniformly

Read `references/defect-classification-and-selection.md` sections 1–2.

- Use one scheme for all defects, applied the same way from early testing to production, so counts are comparable [TA-5.3.2]. Candidates are orthogonal defect classification, IEEE 1044, severity-based classification, defect taxonomies and mapping to a quality model [TA-5.3.2, CTEL-ITP LO-4.2.3].
- Record at least: location, defect type, work product containing the defect, phase introduced, phase or test level detected, severity, quality characteristic and fix information [TM-2.3.5].
- Mark every attribute as observed, proposed or assumed. Classification turns single defects into process measurements [TA-5.3.2].

### 3. Analyse patterns and detection effectiveness

Read `references/detection-analysis-and-measuring-improvement.md` section 1.

- Count by type, location, phase introduced and phase detected. Find the phase that introduces most defects and the areas with defect clusters [TM-2.3.6].
- Compute defect detection percentage per test level, split by severity, and look at defect arrival patterns over time and at structural coverage of the areas where defects escaped [TA-5.3.1].
- Check re-opened defects (quality of fixes) and duplicate and rejected defects (quality of defect reports) [TM-2.3.6].
- Remember that tests and defects are related many-to-many and that a critical test can fail on a cosmetic defect [TA-5.3.1]. Count defects, not failed tests.
- Output a list of patterns and detection weaknesses, each with its numbers.

### 4. Select the defects for causal analysis

Read `references/defect-classification-and-selection.md` section 3.

- Select with a structured approach, alone or combined: Pareto analysis, statistical outliers, project retrospectives and severity categories [CTEL-ITP LO-4.2.7].
- Choose so that the number and severity of the defects considered make the time invested worthwhile [CTEL-ITP 4.2.2].
- Record the selection rule, the selected defects or types, and what was left out.

### 5. Apply a causal analysis method

Read `references/causal-analysis-methods.md`.

- Pick the method that fits the problem: cause-effect (fishbone) diagram, causal analysis in the style of an inspection process, standard anomaly classification, five whys, or a defect taxonomy [CTEL-ITP LO-4.2.1, CTEL-ITP LO-4.2.2, CTEL-ITP LO-4.2.3, CTEL-ITP LO-4.2.4, TA-5.3.2].
- For each selected problem: state the defect itself, the cause chain, the process step where it was introduced (not always where it was detected), the evidence for each link, the root cause and any contributing factors [CTEL-ITP LO-4.2.5, CTEL-ITP 4.2.2].
- Stop at a cause that the organisation can change. A chain that ends at "oversight" or a person's name has stopped too early (practice note).
- Mark each root cause confirmed, probable or hypothesis, with the question or data that would settle it.

### 6. Recommend actions

Read `references/causal-analysis-methods.md` section 5.

- Propose actions that address a stated root cause: eliminate the cause, detect the defect earlier, or contain its effects. Include actions on how the test analyst or tester works, such as better test design for the weak areas [TA-5.3.1, TA-5.1.1].
- Evaluate the options on the share and severity of the defects addressed, cost, time to effect, risk and measurability, and recommend a selection with reasons [CTEL-ITP LO-4.2.6].
- Give each action an owner role, a due point and a link to the cause it addresses. Prefer a few well-chosen actions to a long list (practice note).

### 7. Define how the effect will be measured

Read `references/detection-analysis-and-measuring-improvement.md` section 2.

- Derive the measures from the improvement goal with the Goal-Question-Metric approach: goal, the questions that show whether it is reached, the metrics that answer them [CTEL-ITP LO-4.3.1, CTEL-ITP LO-4.3.2, CTEL-ITP LO-4.3.3].
- Choose metrics of the right categories and indicators that show the trend [CTEL-ITP LO-4.4.1, CTEL-ITP LO-4.4.2]. Fix the baseline, the target, the observation window and the data source before the action starts.
- Plan data collection and interpretation, and name the challenges [CTEL-ITP LO-4.3.4, CTEL-ITP LO-4.3.5].

### 8. Report and follow up

- Present patterns, root causes, actions and measures in the output below, for the audience that can act on them.
- Use defect report statistics to define process improvement: where most defects are introduced, root cause information, clusters, re-opened defects, duplicate and rejected reports [TM-2.3.6].
- Schedule the follow-up: re-measure at the agreed time, compare with the baseline, and re-run the analysis if the pattern persists. Share the findings with developers, analysts and testers (practice note).

## Output format

```markdown
# Root cause analysis — <scope>

## Summary
- Scope and period: <...>; defects analysed: <n> of <N>
- Main patterns: <up to three, with numbers>
- Root causes: <n> (<n> confirmed, <n> probable, <n> hypothesis)
- Recommended actions: <n>; first measure review date: <date or release>
- Status: AI-prepared draft; causes marked probable or hypothesis need confirmation by the people involved

## 1. Scope, data and data quality
<sources, fields, gaps, sample size and its limits>

## 2. Classification
<scheme, attributes used, counts by attribute value>

## 3. Patterns and detection effectiveness
| Pattern or measure | Numbers | Reading |
|---|---|---|

## 4. Defect selection
<rule used, selected defects or types, excluded and why>

## 5. Causal analysis
### RC-1 <problem statement>
- Defects covered: <IDs>; method: <method>
- Cause chain: <cause 1> ← <cause 2> ← <root cause>
- Introduced in: <process step>; detected in: <phase>
- Evidence: <...>; confidence: confirmed | probable | hypothesis

## 6. Recommended actions
| ID | Action | Addresses | Type (prevent, detect, contain) | Owner role | Effect expected | Cost and time |
|---|---|---|---|---|---|---|

## 7. Measurement plan
| Goal | Question | Metric | Baseline | Target | Window and data source |
|---|---|---|---|---|---|

## Assumptions & open questions
- **A-1**: <assumption>. Why: <gap>. Affects: RC-... Blocking: no
- **Q-1** (confirms A-1): <question>. Affects: RC-... Blocking: yes | no
```

## Quality checks before you finish

- [ ] One classification scheme is used throughout; each attribute value is marked observed, proposed or assumed.
- [ ] The sample size and data gaps are stated, and no pattern is claimed from too few defects.
- [ ] The selection rule for causal analysis is stated and combines its criteria on purpose.
- [ ] Every root cause has a cause chain, evidence, the process step where the defect was introduced and a confidence level.
- [ ] No cause names a person; chains end at a process, practice or condition the organisation can change.
- [ ] Every action links to a root cause and has an owner role, a type and a way to measure its effect.
- [ ] The measurement plan has a goal, questions, metrics, a baseline and a target, and a window.
- [ ] Detection percentages state the observation window and are split by severity.
- [ ] After the title, the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Scope and defect data | CTAL-TA 5.1; CTAL-TM 2.3 | TA-5.1.1, TM-2.3.5 |
| 2 Uniform classification | CTAL-TA 5.3.2; CTEL-ITP 4.2 | TA-5.3.2, TM-2.3.5, CTEL-ITP LO-4.2.3 |
| 3 Patterns and detection analysis | CTAL-TA 5.3.1; CTAL-TM 2.3.6 | TA-5.3.1, TM-2.3.6 |
| 4 Selecting defects | CTEL-ITP 4.2.4 | CTEL-ITP LO-4.2.7 |
| 5 Causal analysis methods | CTAL-TA 5.3.2; CTEL-ITP 4.2 | TA-5.3.2, CTEL-ITP LO-4.2.1, CTEL-ITP LO-4.2.2, CTEL-ITP LO-4.2.4, CTEL-ITP LO-4.2.5 |
| 6 Actions | CTAL-TA 5.1, 5.3.1; CTEL-ITP 4.2 | TA-5.1.1, TA-5.3.1, CTEL-ITP LO-4.2.6 |
| 7 Measuring effect | CTEL-ITP 4.3, 4.4 | CTEL-ITP LO-4.3.1, CTEL-ITP LO-4.3.2, CTEL-ITP LO-4.3.3, CTEL-ITP LO-4.3.4, CTEL-ITP LO-4.3.5, CTEL-ITP LO-4.4.1, CTEL-ITP LO-4.4.2 |
| 8 Reporting and follow-up | CTAL-TM 2.3.6 | TM-2.3.6 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **defect-reporting**: report individual failures and form a first root-cause hypothesis; this skill takes over when many defects must be analysed together.
- **work-product-review**: reviews are a source of early defects and a prevention practice; feed review findings here and take checklist updates back.
- **test-monitoring-and-reporting**: use it for ongoing progress and quality reporting that reuses the detection measures defined here.
- **risk-based-testing**: defect clusters and escape patterns found here refine the product risk analysis.
- **flaky-test-analysis**: use it when the pattern is unstable automated tests, not product defects.

## References

| File | Read when |
|---|---|
| references/defect-classification-and-selection.md | Steps 2 and 4: classification schemes and default attributes, uniform classification rules, selecting defects with Pareto, outliers, retrospectives and severity. |
| references/causal-analysis-methods.md | Steps 5 and 6: five whys, cause-effect diagrams, inspection-style causal records, standard classification and taxonomy methods, comparing them, evaluating actions. |
| references/detection-analysis-and-measuring-improvement.md | Steps 3 and 7: detection percentage, phase containment, arrival patterns, clusters, Goal-Question-Metric, data collection and interpretation. |
