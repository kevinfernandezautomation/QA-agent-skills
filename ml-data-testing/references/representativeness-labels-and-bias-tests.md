# Representativeness, dataset splits, label correctness and bias tests

Read this at steps 5 to 7 of the workflow. Source: ISTQB CT-AI v2.0 sections 3.2.3, 5.1.2, 5.1.4 and 5.1.6 (AI-3.2.3, AI-5.1.2, AI-5.1.4, AI-5.1.6). Statements marked "(practice note)" go beyond the syllabus.

## 1. Representativeness procedure [AI-5.1.4]

Run before training. The aim is to show how closely each dataset matches the data the model will meet in operation.

| Step | Do | Output |
|---|---|---|
| Define the population | Write down the intended use, context, end users and expected distributions. Collect reference data from domain experts, existing or similar systems and trusted benchmark datasets. Use stratified sampling so that every relevant subgroup appears in the reference. | Population description, subgroup list, reference dataset |
| Analyse characteristics | Apply EDA to the dataset and to the reference: histograms, scatter plots, relationships and correlations between features, gaps, anomalies, unusual concentrations. | EDA notes, plots |
| Assess statistically | Compare distributions with a chi-squared test (categorical) or a Kolmogorov–Smirnov test (continuous). Check class imbalance. Check that typical cases and edge or boundary cases are present. | Test results, coverage matrix |

Subgroup coverage matrix (practice note):

| Subgroup or scenario | Share in reference | Share in dataset | Records in dataset | Verdict |
|---|---|---|---|---|
| e.g. age band 18–25 | 14% | 3% | 300 | under-represented |

Practice notes for the statistics:
- Fix the significance level and the test before looking at results. State the test, its statistic, the degrees of freedom or sample sizes, and the p-value.
- With very large samples, tiny and harmless differences become significant; report an effect size (for example the largest share difference) next to the p-value, and let a domain expert judge relevance.
- Assess representativeness per split, because a good overall mix can hide a test set that lacks rare classes.
- After deployment, keep comparing the incoming data with the training baseline; a significant change is a sign of data drift (see ml-model-testing).

## 2. Dataset split checks [AI-3.2.3]

The three roles: training data trains the model, validation data evaluates and tunes it, and the test (hold-out) data tests the tuned model. They are meant to be equivalent samples of one representative dataset.

| Check | How to check | Fail when |
|---|---|---|
| Role separation | Read the training and tuning code or log: which data is used where | test data used in training or tuning |
| Overlap | Match records across splits on the key, then on normalised content (practice note) | any exact or near duplicate in two splits |
| Equivalence | Compare class proportions and key feature distributions between splits (section 1 tests) | clear differences without a reason, such as a deliberate time-based split |
| Size | Compare sizes with the factors that drive them: model complexity, algorithm, resources, desired confidence | test set too small for the confidence the acceptance criteria demand (see ml-model-testing for sample size) |
| Scarce data | Check k-fold setup: k chosen (commonly 5 or 10), random or stratified assignment, hyperparameters tuned by cross-validation, final model assessed once on a hold-out set | no hold-out set, yet the cross-validation average is reported as an unbiased result |
| Leakage (practice note) | Check that scaling and imputation statistics are computed on training data only; that grouped records (the same person or device) stay in one split; that time-ordered data is split by time | information from validation or test data reaches training |

Other resampling methods for scarce data are leave-one-out cross-validation and bootstrap techniques [CT-AI 3.2.3].

## 3. Label correctness [AI-5.1.6]

| Approach | Procedure | Evidence it produces |
|---|---|---|
| Expert review | Draw a sample (see below); an expert or trained annotator compares each label with the guideline and the item | error rate in the sample, list of confusing cases, guideline gaps |
| Multiple annotation | At least two annotators label the same sample independently; compare | disagreements to resolve, IAA value |
| Risk-based prioritisation | Rank items by likelihood of mislabel (ambiguous, near a class boundary) and by impact (safety, success) | review order, deeper review of top ranks |
| Distribution analysis | Compare the label distribution with comparable datasets | anomalies in class shares |
| Rule-based tests | Encode label rules (consistency, geometry, allowed combinations) and run on all labels | violations per rule |
| Model loss analysis | After training, list items with the highest loss | candidates for relabelling |
| Model confidence analysis | List items predicted with low confidence | candidates that are ambiguous, mislabelled or out of distribution |

Order in practice: expert review early to set clear guidelines, then multiple annotation to refine the process, then model-based approaches as the model matures [CT-AI 5.1.6].

Inter-annotator agreement for two annotators and a yes/no label:
- Percentage agreement = items with the same label ÷ items labelled.
- Cohen's kappa = (po − pe) ÷ (1 − pe), where po is the observed agreement and pe the agreement expected by chance from each annotator's label shares (practice note).
- Illustration: 100 items; both say yes on 40, both say no on 45, the first says yes and the second no on 10, the reverse on 5. po = 0.85. Annotator A says yes 50% of the time and B 45%; pe = 0.5 × 0.45 + 0.5 × 0.55 = 0.50. Kappa = (0.85 − 0.50) ÷ 0.50 = 0.70.
- Decide the acceptable IAA before measuring (practice note); a low value means: check the guidelines, the ambiguity of the data, and annotator training before blaming individuals.

Sampling (practice note): for an estimate of the label error rate, draw a random sample sized by the margin of error wanted (the formula is in ml-model-testing, metrics-thresholds-and-sample-size.md), plus a separate risk-based sample for the items with the highest impact. Report both and do not mix them in one rate.

## 4. Bias tests [AI-5.1.2]

Bias sources: data bias (unrepresentative data, historical skew, poisoning) and algorithmic bias (defects in the algorithm, model or framework, such as a threshold that disadvantages a group).

### Disparate impact analysis

| Step | Do |
|---|---|
| 1 | Identify the sensitive attributes for the model (and combinations of them, to find hidden bias). |
| 2 | Take representative source inputs. Generate counterfactuals: copies in which only a sensitive attribute is changed. Check that each counterfactual is realistic. |
| 3 | Present sources and counterfactuals to the model and record the outputs. |
| 4 | Analyse many such pairs for a statistically significant effect of the attribute on the result. A significant effect signals bias. |

Counterfactual log (practice note):

| Pair | Attribute changed | From → to | Other attributes held | Output source | Output counterfactual | Changed? |
|---|---|---|---|---|---|---|
| P-1 | age band | 30–39 → 60–69 | all | approve | refuse | yes |

Practice notes:
- Group outcome table: for each group, count of cases, share of positive outcomes, error rates (false positive and false negative shares). Compare groups with the measure agreed in advance, for example the ratio of positive-outcome shares between two groups, and a statistical test of the difference.
- Counterfactuals that change one attribute can contradict others (an impossible age for a job title). Remove these, or the model may react to the unrealistic input and not to bias.
- A proxy attribute (for example a postal area standing for ethnicity) can carry bias even when the sensitive attribute is removed; include proxies in the counterfactual changes.
- Dynamic bias testing with a known unbiased, representative dataset finds bias whether it came from the data or from the model, but cannot say which; follow up with EDA, label correctness tests and reviews to locate the cause.
