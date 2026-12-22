# Model test techniques: fitting, metamorphic, adversarial, back-to-back, A/B and drift

Read this at steps 7 to 9 of the workflow. Source: ISTQB CT-AI v2.0 sections 6.1.4, 6.1.5, 6.1.7, 6.1.8, 6.1.9 and 6.1.10 (AI-6.1.4, AI-6.1.5, AI-6.1.7, AI-6.1.8, AI-6.1.9, AI-6.1.10). Statements marked "(practice note)" go beyond the syllabus.

## 1. Overfitting and underfitting [AI-6.1.8]

A model can be overfitted, underfitted or right-fitted. Test during training, evaluation and tuning.

| Evidence | Overfitting | Underfitting |
|---|---|---|
| Meaning | learns the training data too well, capturing noise instead of the pattern; generalises poorly to unseen data | too simple to capture the structure, or the data lacks features that carry an important relation |
| Metrics (accuracy, precision, recall, F1-score) | performance on a separate, unseen test dataset is significantly worse than on the validation dataset | consistently low on both the training and the validation datasets |
| Learning curves | (practice note) training error keeps falling while validation error stops falling or rises | training and validation errors stay high, close together, with little improvement as training goes on |
| Test data needed | a dataset not used in training, including some less common examples | training and validation results |
| Typical action (practice note) | more or more varied data, simpler model, regularisation, earlier stopping | richer features, more capable model, longer training |

Procedure (practice note):
1. Collect the metric values on training, validation and test data with the same definitions.
2. Compute the gaps (training − validation, validation − test) and read them against the acceptance criteria.
3. Record the learning curves if the training tool exposes them.
4. Give a verdict per model: right-fitted, overfitted, underfitted or inconclusive (state why).
5. Re-check after every retraining or hyperparameter change; keep the test dataset untouched during tuning.

## 2. Metamorphic testing [AI-6.1.5]

A follow-up test case is derived from a source test case that passed earlier, by transforming it according to a metamorphic relation (MR). Each MR rests on a property of one of the functions the test object must provide, and states how a change of the input shows up in the expected result. Typical objectives: consistency (related inputs give aligned outputs), monotonicity (the output moves in a direction with the input) and invariance (the output stays stable under perturbation). MT suits cases without an affordable test oracle: big data, black-box models, or when relations are enough to build confidence.

Procedure:
1. Find properties of the required function from domain knowledge, requirements or domain laws.
2. Write each MR: ID, property, transformation of the input, expected relation between the outputs (same or different, direction, size limit).
3. Generate source test cases. They should be ones that pass; if passing cannot be known, state the limitation.
4. Derive follow-up test cases by applying each MR to each source.
5. Run source and follow-up; check the relation between the outputs, not an absolute expected value.
6. Validate the MRs: expert review, running them on reference models, and checking that they reach edge cases.
7. Record violations as findings with the source, follow-up and relation.

MR catalogue (practice note, neutral examples):

| Objective | MR example | Expected relation |
|---|---|---|
| Invariance | image classifier: change brightness slightly, or rotate by a small angle | same class |
| Invariance | text classifier: add irrelevant whitespace or change letter case | same class |
| Invariance | scoring model: reorder rows of a record collection | same score |
| Monotonicity | risk model: raise the number of risk factors by one, all else equal | risk score not lower |
| Monotonicity | price model: increase floor area, all else equal | predicted price not lower |
| Consistency | search or routing: swap origin and destination of a symmetric task | same distance estimate |
| Difference | change a decisive input across a known decision rule | different class |

Limits: a wrong MR or an incomplete set gives false confidence, and MT finds relational flaws but not every absolute error, so combine it with other techniques [AI-6.1.5]. For deriving metamorphic test cases in conventional software, see test-design.

## 3. Adversarial testing [AI-6.1.4]

Adversarial testing gives the model slightly modified legitimate inputs, often imperceptible to people, to make it predict wrongly; a successful input is an adversarial example. The cause can be accidental or an attack.

| Approach | How | Note |
|---|---|---|
| Black-box with a substitute model | Build an equivalent model whose internals are known, craft adversarial inputs on it, apply them to the model under test | relies on transferability: equivalent models share classification boundaries |
| Black-box brute force | Run a very large number of varied or random inputs hoping some are adversarial | needs automation and many tests |
| White-box | Use architecture, parameters and training process to craft examples | usually easier and more effective |
| Manual or automated | Hand-crafted examples, or algorithms that generate many variants | generation is technically demanding; attack techniques keep evolving |

Plan (practice note): define the perturbation type and size limit per input kind (pixel noise, text edits, sensor noise), the target (wrong class, high confidence error), the number of attempts, and the pass criterion (for example the share of attacks that fail to change the prediction). Record every successful example as a new test case in a robustness set; findings feed hardening and monitoring. Fuzz testing of unexpected or malformed inputs complements this [CT-AI 6.1.1].

## 4. Back-to-back testing [AI-6.1.10]

A back-to-back test runs an alternative version of the system (a pseudo-oracle) and the system under test on the same inputs and compares outputs. It needs inputs, not expected results.

- The pseudo-oracle may be an existing system or one built for testing. Conventional software can serve if it solves the same problem.
- It should not share software components with the tested system, otherwise both may fail the same way. Use another team, framework, algorithm or model settings where feasible.
- For functional comparison, it need not meet the non-functional requirements of the real system, which can make it cheaper.
- Inputs may come from existing (regression) test suites or be generated from training data.
- Valuable when moving a model to a new environment (for example development to production) and when comparing results across environments, and for subtle defects on edge cases.

Define the comparison before running (practice note): exact match, or a tolerance on scores and agreement rate on labels; and what counts as a disagreement worth analysis.

## 5. A/B testing [AI-6.1.9]

A/B testing compares the responses of two variants, A and B, to the same inputs to decide which is better. It is a statistical approach over many runs. It often uses the existing system as a partial oracle, does not create test cases and gives no test design guidance, although operational inputs are often used.

- Use it to check updates: the updated variant must perform as well as or better than the previous one against agreed ML functional performance metrics.
- It can test self-learning systems: after each change, run automated tests, compare with the state before, keep the change if the system improved and revert otherwise.
- Common statistical techniques: t-test, z-test, chi-squared test, Mann-Whitney U test.
- Difference from back-to-back testing: A/B compares performance with metrics and statistics; back-to-back testing detects defects.

Plan (practice note): same inputs for both variants (or random assignment of live traffic), the metric and the minimum difference that matters, the significance level and sample size chosen beforehand, and the stopping rule.

## 6. Drift testing of an operational model [AI-6.1.7]

| Drift | Meaning | Example |
|---|---|---|
| Data drift | statistical properties of the operational input change over time | new kinds of attack messages appear that did not exist in training |
| Concept drift | the relation between input and correct output changes, so learned rules go out of date | a rule change turns a previously low-risk case into a high-risk case |

| Method | Needs | How |
|---|---|---|
| Dynamic drift testing | current ground truth from user feedback, direct (ratings) or indirect (behaviour) | compare model output with the ground truth; if the difference passes a threshold, drift is indicated |
| Static drift testing | no ground truth | compare the distributions of input data and of predicted output with the baseline, for example with a Kolmogorov–Smirnov test; a significant difference indicates drift |

Plan (practice note): take the baseline from the training data and from the first period in operation; define the monitored features and outputs, window size, test and threshold; define who is alerted and what follows (investigate, retrain, rollback). Data drift and concept drift need different responses: new input patterns need data review, while concept drift needs fresh labelled data.
