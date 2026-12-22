---
name: ml-model-testing
description: Tests a trained machine learning model. Reviews the model documentation, selects model tests from the model risks, chooses ML functional performance metrics and thresholds from a confusion matrix (accuracy, precision, recall, F1-score), sizes an independent test dataset from a margin of error and confidence level, evaluates and reports results with statistical confidence, analyses errors and checks for overfitting and underfitting. Also designs metamorphic, adversarial, back-to-back, A/B, drift and deployment tests (rollback, canary, shadow, model conversion). Use when asked to "evaluate this model", "which metric should we use", "is 95 percent accuracy good enough", "how many test samples do we need", "is the model overfitting", "test for model drift", "adversarial test the model" or "compare the new model with the old one". Does not test the training data; that is ml-data-testing.
metadata:
  summary: "Tests a trained ML model: metrics and thresholds, sample size, statistical evaluation, overfitting, robustness, drift and deployment."
  title: "ML Model Testing"
  activity: "AI & testing"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CT-AI v2.0"
  glossary: "ISTQB Glossary terminology"
---
# ML Model Testing

Test the machine learning (ML) model that the ML workflow produces. ML model testing deals with functional risks such as bias, overfitting and adversarial vulnerability, non-functional risks such as lack of AI robustness and weak performance efficiency, and deployment risks [CT-AI 6.1]. Because ML models are probabilistic, a single passed or failed test says little. This skill measures ML functional performance against acceptance criteria stated in statistical terms and reports it with its uncertainty.

Citations in square brackets name a learning objective (for example [AI-6.1.3]) or a syllabus section (for example [CT-AI 3.3.1]). Statements marked "(practice note)" are practical guidance added beyond the syllabus.

## When to use

- A user asks to evaluate, validate or accept a trained ML model, or to decide whether its accuracy, precision or recall is good enough.
- A user asks which ML functional performance metric to use, what threshold to set, or how many test samples are needed.
- Overfitting, underfitting, adversarial examples, model drift or the test oracle problem for a model must be addressed.
- A new model version must be compared with the current one, or a model update must be checked for regressions before and during deployment.
- A model's documentation must be reviewed for testability and completeness.

## When not to use

- The quality of the training, validation or test data is the question (constraints, labels, representativeness, bias in the data) → use **ml-data-testing**.
- The test approach for the whole AI-based system is needed (quality characteristics, test levels, oracle strategy, adaptive systems, generative AI, red teaming) → use **ai-system-testing**.
- Latency, throughput or resource use under load is the main concern → use **performance-testing**.
- Output of a generative AI used as testware must be checked → use **ai-testware-review**.
- A test has failed and the defect must be written up → use **defect-reporting**.

## Inputs

Required: the model under test (or its predictions with the true labels) and its acceptance criteria or intended use.

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Model, version, ML task, whether it is locked after deployment | Step 1 | Name it from the context; assume locked, so any retraining is a new version |
| Acceptance criteria: metric, target, margin of error (MoE), confidence level (CL) | Steps 1, 4, 5 | Propose a MoE and CL (for example ±4% at 95% CL), mark the criterion ASSUMED and raise a question |
| Model documentation | Step 2 | Treat every missing item of the checklist as a finding |
| Test dataset with ground truth, independent of training and validation data | Steps 5, 6 | Design the dataset requirements and sample size; mark results "not executed" |
| Intended operational input domain and risk level | Steps 3, 5 | Assume medium risk; assume high where an error could harm people, money or legal standing |
| Previous model version or baseline | Steps 8, 9 | Skip back-to-back and A/B tests and say so |
| Ability to run the model or an evaluation tool | Steps 6 to 8 | Design only: describe each test with expected relations and sizes; no results |

Never stall on missing information (practice note). Record each gap as an assumption (A-n) and continue; raise an open question (Q-n) only when the answer could change a threshold, a sample size or the verdict.

## Workflow

### 1. Fix the model under test and its acceptance criteria [AI-6.1.3]

- Record the model, version, ML task, framework, and whether it is locked or keeps learning. The syllabus metrics are defined for classification; for other tasks agree equivalent measures with the stakeholders and say so (practice note).
- Write each acceptance criterion in statistical terms: the metric, the target value, the MoE and the CL, for example "98% accuracy with a MoE of ±4% at a 95% CL". A bare target such as "95% accuracy" is not yet testable: complete it, or record an assumption [AI-6.1.3].
- State the operational input domain the criteria apply to.

### 2. Review the model documentation [AI-6.1.2]

Documentation is the main way to understand a black-box model that is updated often. Review it against the checklist in references/model-documentation-and-deployment-checks.md section 1: general, design, usage, datasets, testing, functional, non-functional and operational information. The review aims to find missing, wrong and inconsistent information, to provide enough information for testing and deployment, to improve clarity and maintainability, and to confirm that regulatory requirements are met. Record gaps that block later steps (for example a missing threshold or an unknown validation dataset) as findings.

### 3. Select the model tests from the risks [AI-6.1.1, AI-7.1.1]

Map each model risk in scope to a test approach, assign a risk level and test high risks first.

| Model risk | Test approach | Step |
|---|---|---|
| Failure to reach the required ML functional performance (for example accuracy, recall) | ML functional performance testing | 4 to 6 |
| Overfitted or underfitted model | Testing for overfitting and underfitting | 7 |
| Functional incorrectness; test oracle problem | Metamorphic testing; back-to-back testing; A/B testing | 8, 9 |
| Adversarial examples; lack of AI robustness to unexpected inputs | Adversarial testing; fuzz testing | 8 |
| Model updates introduce defects or reduce performance | Back-to-back testing; A/B testing; regression testing | 8, 9 |
| Unacceptable data drift or concept drift | Drift testing | 9 |
| Biased or unfair model | Testing for bias (see ml-data-testing) | – |
| Unethical model, harmful outputs, privacy, security or safety vulnerabilities | Ethical system testing; red teaming (see ai-system-testing) | – |
| Model causes side effects; reward hacking | Side-effects testing; reward hacking testing | plan only |
| Model API defect; deployment fails or regresses | API testing; smoke testing; regression testing; deployment testing | 9 |
| Poor model documentation | Model documentation review | 2 |
| Defective evaluation by the ML development framework; defective algorithm implementation | Review of evaluation code, cross-check of results against manual benchmarks, ML functional performance testing, back-to-back testing | 6 |

### 4. Choose metrics and thresholds [AI-6.1.3]

- Define the positive class and build the confusion matrix from true positives (TP), true negatives (TN), false positives (FP) and false negatives (FN) [CT-AI 3.3.1].
- Use the syllabus definitions: accuracy = (TP + TN) ÷ (TP + TN + FP + FN); precision = TP ÷ (TP + FP); recall = TP ÷ (TP + FN); F1-score = 2 × precision × recall ÷ (precision + recall), the harmonic mean of precision and recall.
- Choose the metric from the cost of each error type (practice note): recall when missing a positive is the costly error; precision when a false alarm is costly; F1-score when both matter; accuracy only when classes are balanced and both errors cost about the same.
- Set one threshold per chosen metric, taken from the acceptance criterion, and name the data it applies to (all data, each class, each relevant subgroup). Read references/metrics-thresholds-and-sample-size.md sections 1 and 2.

### 5. Build and size the independent test dataset [AI-6.1.3, AI-6.1.8]

- The test dataset must be completely independent of the training and validation datasets and must be a representative sample of the operational input domain. Include some less common examples that training is unlikely to have contained [AI-6.1.3, AI-6.1.8]. Check it with ml-data-testing (constraints, duplicates against training data, representativeness).
- Derive the minimum number of test cases from the MoE and CL. The syllabus example: ±4% MoE at 95% CL needs 601 test cases for any true accuracy, so a 98% target is met when at least 589 of them pass; a stricter safety criterion of 99% reliability at 95% confidence needs 299 test cases, all of which must pass. Formulas are in references/metrics-thresholds-and-sample-size.md section 3 (the syllabus gives the numbers for illustration).
- Plan sequential testing if early stopping is wanted: results are analysed as they accumulate and testing stops once the evidence supports or rejects the target [AI-6.1.3].
- More tests with a fixed CL narrow the MoE (more precise); more tests with a fixed MoE raise the CL (more certain) [AI-6.1.3].

### 6. Evaluate, analyse errors and report with confidence [AI-6.1.3]

- Run the test dataset through the model in an ML development framework that supports statistical analysis, and build the confusion matrix. Check the framework's evaluation code or recompute the metrics by hand from the matrix: defective evaluation is a listed development risk [AI-7.1.1].
- Report the aggregated result with its uncertainty, not as a plain pass ratio, for example "94% accuracy ±4% at 95% CL" [AI-6.1.3]. Show the interval method.
- Decide against the threshold with the rule stated in the plan (practice note): met when the lower bound of the interval reaches the threshold; not met when the upper bound is below it; otherwise inconclusive, so add test cases.
- Analyse errors (practice note): list false positives and false negatives; split the metrics by class, subgroup and data source; look for clusters of errors that point to data defects, hand those to ml-data-testing, and raise defects through defect-reporting.
- Repeat runs when the model or the environment is non-deterministic and report the spread (practice note).

### 7. Test for overfitting and underfitting [AI-6.1.8]

Do this during training, evaluation and tuning. Read references/model-test-techniques.md section 1.

- Overfitting: the model learned noise and generalises poorly. Evaluate on a separate dataset not used in training, including less common examples. Suspect overfitting when performance on it is significantly worse than on the validation dataset.
- Underfitting: the model is too simple, or lacks features that carry an important relation. Suspect it when the metrics are consistently low on both training and validation data, or when learning curves show training and validation errors that stay high and close together without improving.

### 8. Test robustness and the oracle problem [AI-6.1.5, AI-6.1.4, AI-6.1.10]

Apply the techniques the risks of step 3 call for; procedures are in references/model-test-techniques.md sections 2 to 4.

- **Metamorphic testing**: derive follow-up test cases from source test cases that passed, using metamorphic relations (MRs) taken from domain properties, such as consistency, monotonicity and invariance. Use it where an affordable oracle is missing, and combine it with other techniques [AI-6.1.5].
- **Adversarial testing**: deliberately perturb legitimate inputs, often imperceptibly, to cause wrong predictions. Black-box approaches use an equivalent model and rely on transferability, or brute force; white-box approaches use the model internals [AI-6.1.4].
- **Back-to-back testing**: compare the model with an alternative version (a pseudo-oracle), ideally independently built, on the same inputs. Only test inputs are needed [AI-6.1.10].

### 9. Compare versions, plan drift and deployment tests [AI-6.1.9, AI-6.1.7, AI-7.1.2]

- **A/B testing**: run two variants on the same inputs and decide which is better using agreed ML functional performance metrics and a statistical technique. Use it for every model update and for self-learning changes [AI-6.1.9]. It compares performance; back-to-back testing looks for defects [AI-6.1.10].
- **Drift testing** of the operational model: data drift (input statistics change) and concept drift (the input-output relation changes). Dynamic drift testing compares model output with current ground truth from direct or indirect user feedback against a threshold; static drift testing compares input and predicted-output distributions, for example with a Kolmogorov–Smirnov test [AI-6.1.7].
- **Deployment testing**: installability, rollback (before deployment), canary, shadow, model conversion, cross-device and API testing [AI-7.1.2]. See references/model-documentation-and-deployment-checks.md section 2.

### 10. Report fitness and open risks

Give a verdict per acceptance criterion (met, not met, inconclusive, not executed), the evidence, and the residual risks per step 3. State what the result does not show: other input domains, subgroups not sampled, drift after release (practice note).

## Output format

One Markdown document per model version. Keep empty sections as "None" or "Not applicable (reason)".

```markdown
# ML model test report — <model, version>

## Summary
- Model, task, locked or adaptive: ...
- Acceptance criteria: <n> met, <n> not met, <n> inconclusive, <n> not executed
- Test dataset: <n> test cases; independent of training and validation data: yes / no / unknown
- Key result: <metric> = <value> ±<MoE> at <CL>
- Risks: <n> planned, <n> tested; residual risks: <short list>
- Status: AI-generated draft; verify with ai-testware-review before use

## 1. Model and acceptance criteria
| ID | Metric | Target | MoE | CL | Applies to |
|---|---|---|---|---|---|

## 2. Documentation review
- <missing, wrong or inconsistent items by checklist category>

## 3. Risk-to-test plan
| Risk | Model risk | Level | Test approach | Executed |
|---|---|---|---|---|

## 4. Test dataset and sample size
- Source, independence evidence, representativeness, sample size and how it was derived

## 5. Results
- Confusion matrix (TP, TN, FP, FN) per class
| Metric | Value | Interval | Threshold | Verdict |
|---|---|---|---|---|
- Error analysis: <patterns by class, subgroup, data source>

## 6. Overfitting and underfitting
- Training, validation and test results side by side; learning-curve observation; verdict

## 7. Robustness, comparison and drift
- Metamorphic relations and violations; adversarial test approach and findings; back-to-back and A/B results; drift test design and thresholds

## 8. Deployment tests
- Installability, rollback, canary, shadow, conversion, cross-device, API: planned / executed / result

## 9. Findings
- F-1 (R-n, severity): <finding>. Evidence: ... Action: ...

## Assumptions & open questions
- **A-1**: <assumption>. Affects: <steps>
- **Q-1**: <question>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] Every acceptance criterion names a metric, a target, a MoE and a CL, or is marked ASSUMED.
- [ ] Metrics were computed from a confusion matrix whose positive class is defined, and were recomputed independently at least once.
- [ ] The test dataset is stated to be independent of training and validation data, and the evidence is given.
- [ ] The sample size is derived from the MoE and CL, with the formula or the syllabus example it follows.
- [ ] Results are reported with an interval, never as a bare pass ratio.
- [ ] Overfitting is judged from a dataset not used in training; underfitting from training and validation metrics or learning curves.
- [ ] Each metamorphic relation has a source of justification and a stated expected relation (same or different outcome); source test cases are ones that passed.
- [ ] A/B and back-to-back results are not mixed up: metrics and statistics for A/B, defect detection for back-to-back.
- [ ] Every planned test either has a result or is marked "not executed" with the reason.
- [ ] After the title line, the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Model and acceptance criteria | CT-AI 6.1.3 | AI-6.1.3 |
| 2 Documentation review | CT-AI 6.1.2 | AI-6.1.2 |
| 3 Risk-based test selection | CT-AI 6.1, 6.1.1, 7.1.1 | AI-6.1.1, AI-7.1.1 |
| 4 Metrics and thresholds | CT-AI 3.3.1, 6.1.3 | AI-6.1.3 |
| 5 Test dataset and sample size | CT-AI 6.1.3, 6.1.8 | AI-6.1.3, AI-6.1.8 |
| 6 Evaluate, analyse, report | CT-AI 6.1.3, 7.1.1 | AI-6.1.3, AI-7.1.1 |
| 7 Overfitting and underfitting | CT-AI 6.1.8 | AI-6.1.8 |
| 8 Metamorphic, adversarial, back-to-back | CT-AI 6.1.4, 6.1.5, 6.1.10 | AI-6.1.4, AI-6.1.5, AI-6.1.10 |
| 9 A/B, drift, deployment | CT-AI 6.1.9, 6.1.7, 7.1.2 | AI-6.1.9, AI-6.1.7, AI-7.1.2 |
| 10 Report | CT-AI 6.1.3 | AI-6.1.3 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **ml-data-testing**: use it before this skill, or alongside it, to test the training, validation and test data, and for the bias tests that need data and a model together.
- **ai-system-testing**: use it for the complete AI-based system: quality characteristics, test oracle strategy, adaptive and generative systems, red teaming.
- **performance-testing**: use it when inference latency, throughput or resource use must be tested under load.
- **defect-reporting**: use it to report model defects such as violated metamorphic relations or a failed rollback.
- **ai-testware-review**: independent check of AI-generated test cases or reports produced while following this skill.

## References

Read a reference only at the step named.

| File | Read when |
|---|---|
| references/metrics-thresholds-and-sample-size.md | Steps 4 to 6: confusion matrix and metric formulas, worked example, metric choice, MoE, CL, sample size and interval reporting. |
| references/model-test-techniques.md | Steps 7 to 9: overfitting and underfitting evidence, metamorphic, adversarial, back-to-back, A/B and drift procedures. |
| references/model-documentation-and-deployment-checks.md | Steps 2 and 9: model documentation checklist, deployment test types, ML development risks. |
