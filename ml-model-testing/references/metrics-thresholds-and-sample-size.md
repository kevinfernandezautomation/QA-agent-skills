# Metrics, thresholds, sample size and reporting

Read this at steps 4 to 6 of the workflow. Source: ISTQB CT-AI v2.0 sections 3.3.1 (metric definitions), 6.1.3 (AI-6.1.3, statistical evaluation) and 4.1.2 (rationale for a statistical approach). The syllabus gives its numerical examples for illustration. Statements marked "(practice note)" go beyond the syllabus.

## 1. Confusion matrix and the four metrics [CT-AI 3.3.1]

A classifier rarely predicts everything correctly, because ML models are probabilistic and data is noisy. Count each test outcome in one of four cells. Layouts differ (predicted and actual may be swapped); the four counts are what matters.

| | Actual positive | Actual negative |
|---|---|---|
| Predicted positive | TP (true positive) | FP (false positive) |
| Predicted negative | FN (false negative) | TN (true negative) |

| Metric | Formula | Reads as |
|---|---|---|
| Accuracy | (TP + TN) ÷ (TP + TN + FP + FN) | share of all predictions that are right |
| Precision | TP ÷ (TP + FP) | how sure you can be of a positive prediction |
| Recall (sensitivity) | TP ÷ (TP + FN) | how sure you can be that no positive is missed |
| F1-score | 2 × precision × recall ÷ (precision + recall) | harmonic mean; high only if precision and recall are both high |

Express as percentages (× 100). Guard against division by zero: if a denominator is 0, the metric is undefined; report it as such.

Worked example (illustrative): 1 000 test cases, TP 80, FN 20, FP 10, TN 890.
- Accuracy = (80 + 890) ÷ 1 000 = 97.0%
- Precision = 80 ÷ 90 = 88.9%
- Recall = 80 ÷ 100 = 80.0%
- F1-score = 2 × 0.889 × 0.800 ÷ (0.889 + 0.800) = 84.2%

Accuracy looks excellent while one positive in five is missed, because positives are rare. This is why the metric must follow the risk (practice note).

## 2. Choosing metrics and thresholds (practice note)

| Situation | Primary metric | Why |
|---|---|---|
| Missing a positive is the costly error (disease screening, fraud, safety hazard detection) | Recall, with a floor on precision | misses are the harm; some false alarms are tolerable |
| A false alarm is the costly error (automatic blocking, automatic penalties) | Precision, with a floor on recall | wrong positive actions are the harm |
| Both errors matter and classes are unbalanced | F1-score, plus recall and precision shown | single number, but keep the parts visible |
| Classes balanced, both errors cost about the same | Accuracy | simple and adequate |

Threshold rules:
1. Take the threshold from the acceptance criterion, not from the result you got. Fix it before running the evaluation.
2. State the scope of each threshold: overall, per class, per subgroup. A good overall value can hide a weak subgroup.
3. For several classes, compute the metrics per class (one class versus the rest) and report both the per-class values and one average. Say whether the average weights every class equally or by size.
4. For tasks that are not classification (numeric prediction, ranking, generation), agree equivalent measures with the stakeholders and apply the same statistical reporting below.
5. A confidence threshold inside the model (the score above which it predicts positive) is a design parameter; record its value and test at that value.

## 3. Statistical acceptance criteria [AI-6.1.3]

An acceptance criterion for a probabilistic model combines a metric with a target value, the margin of error (MoE) allowed on the measured value, and the confidence level (CL) at which the MoE holds, for example "98% accuracy with a MoE of ±4% at a 95% CL". Such a criterion lets you compute the minimum number of tests.

- Fix the CL: as the number of tests grows, the MoE shrinks (a more precise result).
- Fix the MoE: as the number of tests grows, the CL rises (a more certain result).

Sample size for estimating a proportion (practice note; the syllabus states the example numbers and the use of the standard formula, not the derivation):

- Required number of test cases n = z² × p × (1 − p) ÷ MoE², where z is 1.645 for 90% CL, 1.96 for 95% CL and 2.576 for 99% CL.
- Without a prior estimate, use p = 0.5, the worst case. It guarantees the MoE whatever the true value.

| MoE (95% CL, p = 0.5) | Test cases |
|---|---|
| ±5% | 385 |
| ±4% | 601 |
| ±3% | 1 068 |
| ±2% | 2 401 |
| ±1% | 9 604 |

Syllabus example: for 98% accuracy with ±4% at 95% CL, 601 test cases are needed, and at least 589 must pass to meet the 98% target. If the observed accuracy is exactly 98% after 601 cases, the measured MoE is narrower, about ±1.1%, because variance is lower at high accuracy. Hence not every case always has to be run: sequential testing analyses results as they accumulate and stops early when the evidence supports or rejects the target [AI-6.1.3].

Reliability criteria for safety-related use (zero failures allowed):
- Syllabus example: 99% reliability with 95% confidence needs 299 test cases, all of which must pass.
- General form (practice note): n = ln(1 − CL) ÷ ln(R) rounded up, where R is the required reliability. Examples at 95% CL: R = 95% gives 59; R = 98% gives 149; R = 99% gives 299; R = 99.9% gives 2 995. One failure means the criterion is not demonstrated and the sample plan must be changed (a new, larger run, not a re-run of failing cases).

The test dataset behind these numbers must be completely independent of the training and validation datasets and a representative sample of the operational input domain [AI-6.1.3]. Test cases from one cluster (the same person, device or session) are not independent; count independent units (practice note).

## 4. Interval and verdict (practice note)

For an observed proportion p̂ from n independent test cases:
- Normal approximation: MoE = z × √(p̂ × (1 − p̂) ÷ n). Adequate when n × p̂ and n × (1 − p̂) are both at least about 10.
- Near 0% or 100%, or with small n, use the Wilson interval: centre = (p̂ + z² ÷ (2n)) ÷ (1 + z² ÷ n); half-width = z × √(p̂ × (1 − p̂) ÷ n + z² ÷ (4n²)) ÷ (1 + z² ÷ n).

Illustration: 1 000 test cases, 97.0% accuracy. Normal MoE = 1.96 × √(0.97 × 0.03 ÷ 1 000) = ±1.06%, so the interval is about 95.9% to 98.1%.

Verdict rule to fix in the test plan before running:

| Observed interval versus threshold | Verdict | Next action |
|---|---|---|
| Whole interval at or above the threshold | met, demonstrated | report |
| Whole interval below the threshold | not met | report; analyse errors |
| Threshold inside the interval | inconclusive | add test cases (sequentially) or accept the stated risk |

The syllabus example uses a simpler fixed-sample rule: the target is met when the required count of passes is reached in the planned sample (589 of 601 for 98%). Name the rule you use.

## 5. Report wording

State: the model and version; the data (source, size, independence); the metric; the value; the MoE and CL; the interval method; the threshold; the verdict. Example wording: "Measured accuracy 94% ±4% at the 95% CL, from 601 independent test cases." Add per-class and per-subgroup values, the confusion matrix, and the metric recomputed by hand from the matrix to detect defects in the framework's evaluation [CT-AI 7.1.1].

## 6. Why a statistical approach (context) [CT-AI 4.1.2]

A single wrong prediction does not show that the model is incorrect. Outputs are probabilistic, training and operation distributions differ, models can be confidently wrong, and regulated domains often require meeting safety or fairness thresholds with stated confidence. A large, representative test suite, interpreted statistically, answers these concerns.
