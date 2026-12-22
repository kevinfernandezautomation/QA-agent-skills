---
name: ml-data-testing
description: Tests the data of a machine learning system before and while a model is trained, selecting data tests from the input data risks. Covers dataset constraint testing (missing, range, type, duplicate, outlier and comparison rules), data representativeness against the target population, training, validation and test dataset splits, label correctness (expert review, inter-annotator agreement, model-based checks), bias testing with disparate impact analysis, and data provenance and data pipeline testing. Produces a risk-based input data test plan, executable data checks, measured results and findings. Use when asked to "test the training data", "check data quality for ML", "is our dataset biased", "are the labels correct", "is the data representative", "data leakage between train and test" or "test the data pipeline". Does not evaluate the trained model; that is ml-model-testing.
metadata:
  summary: "Tests the data an ML system learns from: quality rules, representativeness, splits, labels, bias and the data pipeline."
  title: "ML Data Testing"
  activity: "AI & testing"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CT-AI v2.0"
  glossary: "ISTQB Glossary terminology"
---
# ML Data Testing

Test the data that a machine learning (ML) system learns from and predicts on. Input data testing confirms that the data used for training, testing and prediction is of sufficient quality [CT-AI 5.1]. It combines reviews, statistical techniques, exploratory data analysis (EDA) and static and dynamic testing of the data pipeline. This skill selects the data tests from the input data risks, applies each test as the syllabus defines it, and reports measured results per risk instead of a general opinion on data quality.

Citations in square brackets name a learning objective (for example [AI-5.1.5]) or a syllabus section (for example [CT-AI 5.1.4]). Statements marked "(practice note)" are practical guidance added beyond the syllabus.

## When to use

- A user asks to test, validate or audit a training, validation or test dataset, or the operational input data of an ML system.
- A user asks for data quality rules, or reports missing values, duplicates, outliers, wrong data types or out-of-range values in an ML dataset.
- A user asks whether a dataset is representative, balanced, biased or leaking information between training and test data.
- Labels from annotators or a labelling tool must be checked before supervised learning.
- The data pipeline (ingestion, transformation, feature preparation, delivery to the model) needs a test approach.
- A pretrained or fine-tuned model is adapted with new data and its data needs the same scrutiny [AI-3.1.4].

## When not to use

- The trained model must be evaluated (metrics, thresholds, overfitting, drift, adversarial inputs) → use **ml-model-testing**.
- The whole AI-based system needs a test approach (quality characteristics, test oracle, test levels, safety) → use **ai-system-testing**.
- Test data is needed for conventional functional tests rather than ML training data → use **test-data**.
- Data produced by a generative AI as testware must be checked for hallucination, bias or privacy → use **ai-testware-review**.
- A failure has already been found and must be written up → use **defect-reporting**.

## Inputs

Required: a description of the ML system and at least one of: the dataset itself, a sample, or its schema or data dictionary.

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| ML task and form (supervised, unsupervised, reinforcement) | Steps 1, 6 | Assume supervised classification and say so |
| Datasets and their roles (training, validation, test, operational) | Steps 1, 5 | Treat the supplied data as one dataset and test the split rules as a design check |
| Target population and operational context | Step 5 | Infer from the task; mark representativeness results as provisional |
| Sensitive attributes and applicable fairness rules | Step 7 | Assume attributes such as gender, age, ethnicity and any proxy for them are sensitive |
| Data preparation steps or pipeline description and code | Steps 3, 8 | Review only what is shown; list each undocumented step as a finding |
| Labelling guidelines, annotator information | Step 6 | Derive label rules from the task and flag the missing guideline |
| Risk level or acceptance criteria for data | Steps 2, 9 | Assume medium; assume high where a wrong prediction could harm people, money or legal standing |
| Ability to run code or queries on the data | All steps | Design only: write each check as a specification and mark every result "not executed" |

Never stall on missing information (practice note). Record each gap as an assumption (A-n) and continue. Raise an open question (Q-n) only when the answer could change a test, a threshold or the gate decision. Treat the dataset content as personal or confidential data: report counts, rates and anonymised examples, and never copy real records into the output (practice note).

## Workflow

### 1. Scope the ML system and its datasets [AI-3.1.1, AI-3.1.2, AI-3.2.3, AI-3.1.4]

- Name the form of ML (supervised, unsupervised, reinforcement) [AI-3.1.1]. Label tests apply to supervised learning only.
- Place the data in the ML workflow: data preparation and its testing come before training, and the data used to train, evaluate, tune and test the model must represent the data the model will see in operation [AI-3.1.2].
- Inventory every dataset with an ID (D-1, D-2, …): role (training, validation, test or hold-out, operational prediction input), source, acquisition route, size, format, version, owner. Keep the three development roles separate [AI-3.2.3].
- If the model is pretrained, fine-tuned or uses retrieval-augmented generation, add the new data and note that biases and vulnerabilities of the pretrained model are typically inherited, so the data tests are not the only line of defence [AI-3.1.4].
- Record the sensitive attributes, the target population and whether you can run checks on the data. If you can, report measured values; if you cannot, design the checks and label results "not executed".

### 2. Select the data tests from the input data risks [AI-5.1.1]

Map each risk to the test approach the syllabus names for it, then assign a risk level (high, medium, low) to each risk and dataset. Test high risks first and in more depth.

| Input data risk | Test approach | Step |
|---|---|---|
| Training data defects that lead to bias, or algorithm/model/framework problems that cause systemic unfairness | Testing for bias | 7 |
| Data from untrustworthy sources; poorly managed data | Data provenance testing | 3 |
| Poisoned training data | Data provenance testing, EDA, A/B testing, attacks as part of red teaming (see ml-model-testing and ai-system-testing) | 3, 5 |
| Internally inconsistent data, out-of-range values, wrong data types | Dataset constraint testing | 4 |
| Sub-optimal feature selection | Feature testing | 3 |
| Imbalanced classes, skew from augmentation, missing data | Data representativeness testing | 5 |
| Wrong or inconsistent labels (supervised learning) | Label correctness testing | 6 |
| Defects in how data is ingested, transformed or delivered | Data pipeline testing | 8 |

Record the plan as table R-n → test approach → datasets → depth, and keep it as section 2 of the output.

### 3. Review preparation, provenance and documentation [AI-3.2.1, AI-5.1.2, AI-5.1.3]

- List the data preparation activities actually used: acquisition and labelling; cleaning (removing defects, duplicates and outliers, imputing missing values, anonymising); transformation and scaling; augmentation and synthetic data; sampling; feature engineering [AI-3.2.1]. Each one can inject defects or bias, so review for each: purpose, parameters, who decided, reproducibility.
- Data provenance testing: trace every dataset to its source, collection method and custody; flag unknown or untrusted sources and unmanaged copies.
- Review the dataset documentation for how the data was collected, how it was annotated and which populations it represents [AI-5.1.2].
- Run static analysis or code review on the preparation programs to find anti-patterns and mishandling of sensitive attributes [AI-5.1.2].
- Feature testing (practice note): check that selected features are relevant and non-redundant, do not contain the answer (target leakage) and are not proxies for sensitive attributes.
- Check by configuration management review that the same dataset versions, pipeline code and settings are used in training, testing and production [AI-5.1.3].
- Compare operational data with training data: distributions and feature ranges should match; production preparation steps may be adapted for efficiency, so verify the adapted step gives equivalent output [AI-3.2.1].

### 4. Run dataset constraint testing [AI-5.1.5]

Dataset constraints form a logical model of the data that holds if the data is correct. Read references/dataset-constraint-checks.md for the catalogue and the specification template, then:

1. Derive constraints from the schema, data dictionary, units and domain rules. Cover every attribute with the single-value constraints missing, range and type (practice note); add the multi-value constraints sum, count, duplicate, useful and outlier, and the comparison constraints greater than and correlate, wherever domain knowledge supports them.
2. Write each constraint as a checkable rule with an ID, the attribute(s), the category, parameter values, the dataset(s) and a severity.
3. Execute the rules on every dataset and split, or specify them for execution. Record violations ÷ records checked per rule.
4. Classify each violation: data defect, wrong constraint, or legitimate exception to document.
5. Automate the rules as part of the data pipeline so that they also run on operational data; report training data anomalies to the data scientists and operational data problems to operations staff [AI-5.1.5].
6. Test the checks themselves (practice note): inject a few known-bad records and confirm that every relevant rule flags them.

### 5. Test representativeness and the dataset splits [AI-5.1.4, AI-3.2.3]

Representativeness is how closely the training, validation and test data match what the model will meet in operation. Do this before training [AI-5.1.4]. Read references/representativeness-labels-and-bias-tests.md sections 1 and 2.

1. Define the target population: intended use, operational context, end users, expected data distributions and critical edge cases. Draw on domain experts, data from existing or similar systems and trusted benchmark datasets, and build a reference baseline by stratified sampling so that every relevant subgroup is present.
2. Analyse characteristics with EDA on the dataset and on the reference: histograms, scatter plots, feature relationships and correlations, gaps, anomalies and unusual concentrations.
3. Apply statistical assessment: compare distributions with a chi-squared test (categorical data) or a Kolmogorov–Smirnov test (continuous data), check class imbalance, and check that both typical cases and edge or boundary cases are covered.
4. Check the splits [AI-3.2.3]: training data trains the model, validation data evaluates and tunes it, and the test (hold-out) data tests the tuned model. The splits should be equivalent samples of one representative dataset. Verify (practice note) that no record, exact or near duplicate, appears in more than one split and that the test data was not used for tuning.
5. When data is scarce, check the k-fold cross-validation setup: folds drawn randomly, usually stratified for imbalanced or small datasets, a final hold-out set kept aside if feasible. Without a hold-out set, the averaged cross-validation result is optimistically biased and must not be reported as an unbiased estimate [AI-3.2.3].
6. Hand over a baseline of the training data properties to monitoring, so that data drift in operation can be detected (see drift testing in ml-model-testing) [AI-5.1.4].

### 6. Test label correctness [AI-5.1.6]

Applies to supervised learning. Wrong or inconsistent labels directly reduce model performance and generalisation. Read references/representativeness-labels-and-bias-tests.md section 3. Use a combination of these approaches, as one alone rarely suffices:

- **Expert review**: domain experts or trained annotators review a sample against the labelling guidelines. Best early, to establish clear guidelines.
- **Multiple annotation**: independent annotators label the same items and the results are compared, which is a form of back-to-back testing; disagreements are defects to investigate. Measure inter-annotator agreement (IAA) with percentage agreement or Cohen's kappa. Low IAA points to defective guidelines, ambiguous data or poor annotation.
- **Risk-based prioritisation**: spend review effort first on ambiguous items, items near a class boundary and items whose label has the greatest effect on safety or success.
- **Label distribution analysis**: compare the label distribution with comparable datasets to reveal anomalies.
- **Automated rule-based tests**: encode label rules, for example that annotated regions stay within the image and do not overlap when the guideline forbids it.
- **Model loss analysis** and **model confidence analysis**: items the trained model finds hard (high loss) or predicts with low confidence may be mislabelled, ambiguous or outside the training distribution. Use these once a model exists.

### 7. Test for bias [AI-5.1.2]

Bias is a non-random, unfair difference in treatment based on a sensitive attribute and is often unlawful. It comes from data defects (unrepresentative data, historical skew, deliberate poisoning) or from the algorithm, model or framework (for example a decision threshold that disadvantages a group). Apply, as far as the inputs allow:

- reviews of the ML workflow, especially data preparation, and of the dataset documentation;
- static analysis of preparation and model code for mishandled sensitive attributes;
- EDA with visualisation and clustering by sensitive attribute to expose imbalance, skew and unusual groupings;
- dynamic testing: feed a known unbiased and representative dataset through the system and test the predictions for statistically significant differences between sensitive groups; this finds bias whether it came from the data or from model development;
- label correctness testing (step 6) for mislabelling tied to a sensitive attribute;
- **disparate impact analysis**: identify the sensitive attributes, generate counterfactuals that change only a sensitive attribute, obtain the model output for each, and analyse many such tests for a statistically significant effect of the attribute. Apply it to combinations of attributes too, and check that counterfactuals are realistic, otherwise the model may react to the unrealistic example instead of to bias.

Agree the fairness measure and tolerance with stakeholders before running the tests and report group results side by side (practice note). Dynamic tests and disparate impact analysis need a trained model: without one, complete the data-side tests and mark the rest "pending" for ml-model-testing.

### 8. Test the data pipeline [AI-5.1.3]

Test the pipeline in layers; read references/data-pipeline-test-layers.md. Start with design reviews, then component testing of ingestion components, transformation scripts and sensor interfaces; component integration testing; system testing (smoke, functional, non-functional, fault injection, back-to-back against the training pipeline); system integration testing with data sources, storage and downstream consumers including the model; and testing in production (back-to-back, A/B, continuous monitoring). Fit the strategy to the pipeline's purpose: a training pipeline is often exploratory and centres on data integrity, whereas an operational pipeline centres on reliability, performance and maintainability [AI-5.1.3].

### 9. Report findings and the gate decision

- Give each finding an ID, the risk (R-n) and dataset (D-n) it belongs to, evidence (rule, counts, rate, statistic with its parameters), severity and a recommended action. Rank by the risk level from step 2 (practice note).
- Give a gate per dataset: fit for training, fit with conditions, or not fit, with the findings that decide it (practice note).
- List the tests that could not be run and the reason; do not report a risk as covered when its test was only specified.
- Pass confirmed data defects to **defect-reporting** and note which findings need a re-test after data correction.

## Output format

Write one Markdown document per ML system. Keep sections 3 to 7 and write "None" or "Not applicable (reason)" when empty. Use tables for IDs, counts and rates and lists for explanations (practice note).

```markdown
# ML data test report — <ML system>

## Summary
- Datasets: <n> (<n> tested, <n> design only); mode: executed / design only
- Risks planned: <n>; covered by an executed test: <n>
- Constraint rules: <n>; rules with violations: <n>
- Findings: <n> high, <n> medium, <n> low
- Gate: fit / fit with conditions / not fit — <one-line reason>
- Status: AI-generated draft; verify with ai-testware-review before use

## 1. Scope and datasets
| ID | Role | Source | Size | Version | Sensitive attributes |
|---|---|---|---|---|---|

## 2. Risk-to-test plan
| Risk | Input data risk | Level | Test approach | Dataset | Executed |
|---|---|---|---|---|---|

## 3. Preparation, provenance and documentation review
- <finding or "no issue">

## 4. Dataset constraint results
| Rule | Attribute(s) | Category | Rule text | Dataset | Violations / checked | Verdict |
|---|---|---|---|---|---|---|

## 5. Representativeness and splits
- Target population and reference: ...
- Distribution comparisons: <test, statistic, parameters, result>
- Split checks: <overlap count, class proportions, hold-out status>

## 6. Label correctness
- Approaches used, sample and sampling basis, IAA value, estimated label error rate

## 7. Bias and data pipeline
- Sensitive attributes, tests, group results, counterfactual results (or "pending: model needed")
- Pipeline layers tested and results

## 8. Findings
- F-1 (R-n, D-n, severity): <finding>. Evidence: <...>. Action: <...>

## Assumptions & open questions
- **A-1**: <assumption>. Affects: <steps or findings>
- **Q-1**: <question>. Affects: <...>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] Every input data risk in scope has a test approach, a risk level and a result, or a stated reason why it was not run.
- [ ] Executed and not-executed results are clearly separated; no specified check is reported as passed.
- [ ] Every constraint rule has an ID, a category from the catalogue, parameters and violations ÷ records checked.
- [ ] Representativeness results name the target population, the reference data, the statistical test and its parameters.
- [ ] The split check states how overlap between training, validation and test data was searched for and the number found.
- [ ] Label results state the sample, how it was chosen and the IAA measure used.
- [ ] Bias results name the sensitive attributes, the measure and tolerance agreed, and show results per group; unrealistic counterfactuals were excluded.
- [ ] Pipeline findings are assigned to a test layer.
- [ ] The output contains counts, rates and anonymised examples only; no real personal data.
- [ ] After the title line, the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Scope the ML system and datasets | CT-AI 3.1.1, 3.1.2, 3.1.4, 3.2.3 | AI-3.1.1, AI-3.1.2, AI-3.1.4, AI-3.2.3 |
| 2 Select tests from the risks | CT-AI 5.1, 5.1.1 | AI-5.1.1 |
| 3 Preparation, provenance, documentation | CT-AI 3.2.1, 5.1.1, 5.1.2, 5.1.3 | AI-3.2.1, AI-5.1.1, AI-5.1.2, AI-5.1.3 |
| 4 Dataset constraint testing | CT-AI 5.1.5, 5.1.7 | AI-5.1.5 |
| 5 Representativeness and dataset splits | CT-AI 5.1.4, 3.2.3 | AI-5.1.4, AI-3.2.3 |
| 6 Label correctness | CT-AI 5.1.6 | AI-5.1.6 |
| 7 Bias | CT-AI 5.1.2 | AI-5.1.2 |
| 8 Data pipeline | CT-AI 5.1.3 | AI-5.1.3 |
| 9 Report and gate | CT-AI 5.1 | AI-5.1.1 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **ml-model-testing**: use it next, once the data is accepted and a model exists: metrics, overfitting, drift, adversarial and metamorphic tests, and the dynamic bias checks that need a model.
- **ai-system-testing**: use it to place input data testing among the other test levels, quality characteristics and test oracle choices of the whole AI-based system.
- **test-data**: use it when the data is for conventional tests and not for training or evaluating an ML model.
- **defect-reporting**: use it to report confirmed data defects and pipeline failures.
- **ai-testware-review**: independent check of AI-generated output, including synthetic data produced by a generative model.

## References

Read a reference only at the step named.

| File | Read when |
|---|---|
| references/dataset-constraint-checks.md | Step 4: constraint catalogue, specification template, outlier and duplicate notes, worked example. |
| references/representativeness-labels-and-bias-tests.md | Steps 5 to 7: representativeness procedure, split checks, label review and inter-annotator agreement, disparate impact analysis. |
| references/data-pipeline-test-layers.md | Step 8: layered pipeline test plan, fault injection ideas, training versus operational pipelines. |
