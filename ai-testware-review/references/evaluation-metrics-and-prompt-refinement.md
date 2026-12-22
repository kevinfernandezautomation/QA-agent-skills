# Evaluation metrics and prompt refinement

Read at workflow step 10 to compute the metrics, and at step 13 to turn findings into prompt, context and generator refinements.

Sources: ISTQB CT-GenAI v1.1 sections 1.1.3, 2.1.1–2.1.3, 2.2.5, 2.3.1, 2.3.2, 3.1.3, 3.1.4, 4.1.2, 4.2.1, 5.1.3, 5.2.2. Content marked "(practice note)" goes beyond the syllabus.

## 1. Metrics (CT-GenAI 2.3.1)

The syllabus lists general metrics for GenAI results on test tasks and allows task-specific ones. Evaluate them by manual review or automatically against a predefined reference. The "review measurement" column is a practice note that makes each metric computable during a review without contradicting its syllabus meaning.

| Metric | Meaning (paraphrased) | Syllabus example (paraphrased) | Review measurement (practice note) |
|---|---|---|---|
| Accuracy | Overall correctness of the output against expert-written tests, requirements or other standards | How far the generated test cases cover all specified requirements | Report both: (a) items judged correct against the test basis or reference set ÷ items reviewed; (b) requirements covered ÷ requirements in scope, i.e. backward traceability. |
| Precision | Correctness of the output with respect to a specific objective | How far the generated test cases correctly identify anomalies | Items both correct and relevant to the stated test objective ÷ items generated. For anomaly-finding tasks (test basis review, test report analysis): genuine anomalies ÷ anomalies flagged. Invented or irrelevant items lower precision. |
| Recall | Ability to find all relevant instances | How far the generated test cases cover the valid and invalid equivalence partitions of a data class | Coverage items exercised with a correct expected result ÷ coverage items you identified for the technique. For anomaly-finding tasks: genuine anomalies found ÷ genuine anomalies known. |
| Relevance and contextual fit | Whether the output is applicable and appropriate in the given context | How consistent the test cases are with the test basis and whether they include domain-specific requirements | Items that are traced and fit the context (test level, environment, conventions) ÷ items reviewed. |
| Diversity | Breadth of inputs and scenarios without repetition | How far the test cases cover different user behaviours and explore edge cases | Distinct coverage items or scenarios ÷ items (duplication ratio), plus counts per class: valid/invalid, positive/negative, functional/non-functional, data variety. Low diversity is evidence for BIA. |
| Execution success rate | Share of generated artefacts that run successfully as-is in the test environment | How many generated scripts run without syntax or output-format problems | Scripts that ran without script-caused errors ÷ scripts attempted. A script that runs and correctly reports a failure of the test object counts as a success. "Not measured" if no environment. |
| Time efficiency | Time saved compared with manual effort | Generation time versus the time a person needs for equivalent tests | Only with recorded data: (manual baseline − (generation + review + correction time)) ÷ manual baseline. Include review and correction time, or the saving is overstated. |

Terms used in the review measurements (practice note):
- **Correct item**: its inputs, steps and expected result agree with the test basis or reference set. A test data set is correct when its values conform to the test basis and to their labels and it holds nothing the test objective does not need.
- **Relevant item**: traced and fitting the context, whether or not it is correct. A traced item with a wrong expected result is relevant but not correct.
- Without a reference set, accuracy (a) and precision can give the same value. Report both and say so.

Glossary note: the ISTQB Glossary defines accuracy, precision and recall as ML functional performance metrics for classifiers (share of all predictions that are correct; share of predicted positives that are correct; share of actual positives that are found). CT-GenAI 2.3.1 applies the names to GenAI output, and the review measurements above keep those ratio shapes.

Task-specific metrics that suit this review (practice note): forward traceability (items traced ÷ items), hallucination rate (items with a HAL finding ÷ items), technique conformance (correct coverage items ÷ coverage items claimed), and findings per category.

**Statistical relevance.** Because of non-determinism, the syllabus requires metrics based on statistically relevant data (2.3.1). Metrics from one output describe that output only. To judge a prompt, model or agent, run the same input several times and report the mean and range (practice note: start with at least five runs and add more if the values spread widely). Compare alternatives on the same inputs.

## 2. Reviewing the generator's prompt (CT-GenAI 2.1.1, 2.1.3, 3.1.3)

A structured prompt for a test task typically has six components. When the prompt is available, check each one: the syllabus links hallucinations, reasoning errors and biases mainly to poorly designed prompts and missing context (3.1.3), so a weak component is a likely root cause of a finding pattern. The middle column is a practice note that applies each component to a test task.

| Component | What it should hold for a test task | Typical findings when weak |
|---|---|---|
| Role | The perspective to adopt, e.g. tester, test manager, test automation engineer | Wrong level of detail, wrong conventions (GEN) |
| Context | The test object, the functionality under test, the test level and relevant background | Irrelevant tests, generic assumptions (HAL, BIA) |
| Instruction | A clear, imperative, concise task description with its requirements, e.g. the test technique and coverage criterion to apply | Wrong technique, partial coverage (REA, COV) |
| Input data | The test basis with IDs, acceptance criteria, screenshots, code, existing tests, examples | Invented details (HAL) |
| Constraints | How to apply the instruction to the input: stay within the test basis, data rules, allowed libraries and hosts | Scope creep, personal data, unsafe code (HAL, PRV, SEC) |
| Output format | The structure of the answer, e.g. a table or schema with trace, technique and coverage-item fields | Unverifiable or inconsistent output (GEN, HAL) |

Stable parts such as role, context and constraints can go in the system prompt, which stays constant for the whole interaction; the specific task, its input and its output format go in each user prompt (2.1.3).

## 3. From findings to refinements

Group findings by root cause and pick the matching refinement. The "Basis" column names the syllabus mitigation each refinement applies; the pattern-to-refinement mapping and the quoted constraint texts are practice notes.

| Finding pattern | Likely root cause | Refinement | Basis |
|---|---|---|---|
| Tests for requirements that do not exist; invented fields, messages or limits (HAL) | Incomplete context; no constraint to stay within the test basis | Supply the complete test basis with IDs. Constraint: "Every item must cite the ID of the test basis element it covers. If information is missing, list it under Open questions; do not assume it." Output format with a mandatory trace column. | 3.1.3 complete context; 2.1.1 |
| Invented functions, locators, keywords or endpoints (HAL) | Framework, keyword library or API specification not supplied | Add them as input data; give a few correct examples (few-shot); retrieve them from the repository with retrieval-augmented generation. | 2.1.2; 2.2.3; 4.1.2 |
| Wrong expected results or wrong decision logic (REA) | Complex logic requested in one step | Prompt chaining: first extract the rules into a decision table, verify it, then derive test cases from the verified table. | 3.1.3 manageable segments; 2.1.2; 2.2.5 |
| Prioritisation, scheduling or estimation errors (REA) | Multi-criteria reasoning | Supply dependencies, risk levels and resource windows as a structured table; chain the steps (dependencies first, then order) with verification in between; consider a reasoning LLM for this task. | 3.1.3; 1.1.3; 5.1.3 |
| Missing invalid partitions, boundaries or negative tests (COV, BIA) | Instruction does not name the technique and coverage criterion | Instruction: "Apply <technique>; target 100 % <coverage criterion>, invalid partitions included." Output format: list the coverage items and the test case covering each. | 2.1.1; 2.2.1 |
| Required test types missing, e.g. non-functional (BIA) | Test strategy not in the context | Add the required test types to the context; constraint naming the minimum per type. | 3.1.2; 3.1.3 complete context |
| Homogeneous test data (BIA) | No distribution constraint | Constraint on distribution across partitions, languages, character sets, formats and regions; few-shot examples with varied data. | 3.1.3; 2.1.2 |
| Personal data, secrets, unsafe code (PRV, SEC) | See `privacy-security-checks.md` section 4 | See that table. | 3.2.3 |
| Different results between runs (NDT) | Sampling randomness | Lower the temperature and fix the seed where supported; automate parts of the output verification. A lower temperature also reduces creativity and diversity, so re-check the diversity metric afterwards. Practice notes: a fixed output schema; baseline the accepted output instead of regenerating it (CTFL 5.4). | 3.1.4 |
| Ambiguous or unparseable output (GEN, HAL) | Free-form output | Use clear, structured input and output formats (table or schema). | 3.1.3 clear data formats |
| Wrong terminology or conventions (GEN) | Role and context lack the standards | Add the glossary and conventions; adjust wording and terminology; add examples. | 2.3.2; 2.1.2 |
| Same failures persist after prompt changes | Model not suited to the task | Compare outputs across models and select a model suited to the task; consider fine-tuning for organisation-specific formats and terminology. | 3.1.3; 5.1.3; 4.2.1 |
| Output ignores the organisation's own documents | Context not retrieved | Retrieval-augmented generation over the relevant repositories. | 4.1.2 |

Choosing the prompting technique (2.2.5): prompt chaining for complex tasks that need precision and verification at every step; few-shot prompting for repetitive or format-constrained output (Gherkin scenarios, keyword-driven scripts, report templates); meta prompting to draft prompts for new or changing tasks. The techniques can be combined.

## 4. Verifying a refinement (CT-GenAI 2.3.2)

Syllabus techniques: iterative prompt modification, A/B testing of prompt versions against predefined metrics, output analysis to understand error types, integrating testers' feedback (e.g. on level of detail), and adjusting prompt length and specificity (more context sometimes helps; a shorter prompt sometimes generalises better).

Procedure (practice note):
1. Keep the input set (test basis) and the metrics fixed.
2. Run the original and the refined prompt the same number of times.
3. Review all outputs with this skill at the same depth.
4. Compare metric means and ranges and the finding counts per category. Adopt the refinement only if it improves the targeted metric without degrading another.
5. Store the adopted prompt in the team's prompt library so others can reuse it (2.3.2; 5.2.2 prompt pattern libraries).

Refinement record:

| Field | Value |
|---|---|
| Refinement ID | |
| Finding IDs and root cause | |
| Component, technique or setting changed | |
| Text before | |
| Text after | |
| Metrics before (mean, range, number of runs) | |
| Metrics after (mean, range, number of runs) | |
| Decision | adopt / reject / iterate |
