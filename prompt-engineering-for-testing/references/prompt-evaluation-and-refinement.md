# Prompt evaluation, refinement, library and operation

Read this at steps 7 to 9 of the workflow. Source: ISTQB CT-GenAI v1.1 sections 2.3, 2.3.1, 2.3.2, 4.1.2, 4.1.3, 4.2.1 and 4.2.2 (GENAI-2.3.1, GENAI-2.3.2, GENAI-4.1.2, GENAI-4.1.3, GENAI-4.2.1, GENAI-4.2.2). Statements marked "(practice note)" go beyond the syllabus. This file scores prompt versions; the review of each individual output (hallucination, reasoning error, bias, privacy, security) and the full mapping from findings to fixes are in ai-testware-review.

## 1. Metrics for evaluating results on a test task [GENAI-2.3.1]

The syllabus lists general metrics and allows task-specific ones. Evaluate by manual review or automatically against a predefined reference. Because GenAI is non-deterministic, base the metrics on statistically relevant data, meaning enough runs and inputs.

| Metric | The question it answers | Measuring it for a prompt version (practice note) |
|---|---|---|
| Accuracy | Is the output correct against expert-written tests, requirements or other standards? (e.g. coverage of the specified requirements) | correct items ÷ items reviewed; and requirements covered ÷ requirements in scope |
| Precision | Is the output correct with respect to a specific objective? (e.g. correctly identified anomalies) | genuine anomalies or valid items ÷ items produced |
| Recall | Does the output find all relevant instances? (e.g. coverage of valid and invalid partitions) | reference items found ÷ reference items |
| Relevance and contextual fit | Does it suit the context and agree with the test basis and domain rules? | items that trace to the test basis and fit conventions ÷ items |
| Diversity | Is there a wide range of inputs and scenarios without repetition? | distinct coverage items ÷ items; counts of edge, invalid and negative cases |
| Execution success rate | Can the artefact run as is in the test environment? | artefacts that run without syntax or format errors ÷ artefacts attempted |
| Time efficiency | How much time is saved compared with manual work? | (manual time − (prompting + review + correction time)) ÷ manual time |

Choose the few metrics that matter for the task (practice note): analysis prompts usually need precision and recall of the findings; design prompts need accuracy, recall of coverage items and diversity; script prompts need execution success rate; reporting prompts need accuracy of the numbers. Fix the target values before evaluating.

## 2. Evaluation set and run protocol (practice note)

| Item | Guidance |
|---|---|
| Inputs | 5 to 10 representative test basis items: typical, boundary or edge, long, ambiguous, and incomplete or contradictory ones. Use anonymised or synthetic material |
| Reference | for each input an expert-written or expert-approved expected output (test conditions, test cases, findings), with IDs |
| Hold-out | keep two or three inputs out of the refinement loop and use them only to confirm a final version, so the prompt is not tuned to the evaluation inputs alone |
| Runs | at least five runs per input and version, with the same model settings; record temperature and other settings |
| Scoring | apply the metric rules of section 1 to every output; automate where possible (format check, coverage table check, script execution) |
| Report | mean and range per metric, number of runs and inputs, and the failure patterns seen |

Judging only one output of one run describes that output, not the prompt.

## 3. Techniques for evaluating and refining prompts [GENAI-2.3.2]

| Technique | How to apply |
|---|---|
| Iterative prompt modification | start with a base prompt; change it according to real results, adding context or adjusting wording and terminology to improve specificity and relevance |
| A/B testing of prompts | create several versions; run all of them on the same inputs and judge them on predefined metrics; pick the structure or phrasing that gives the best results |
| Output analysis | inspect outputs for inaccuracies and inconsistencies with the test basis; classify the error types and change the prompt to prevent them |
| Integrating feedback | collect testers' views on usefulness, clarity and level of detail of the output; feed them into the next version |
| Adjusting length and specificity | try longer and shorter versions; extra context can help, and a shorter prompt can generalise better |

A/B comparison of two prompt versions (practice note):
1. Same inputs, same settings, same number of runs per version.
2. Compare per metric the means and ranges. If ranges overlap heavily, the difference is not shown; add runs or inputs.
3. Check that the better version did not lose on another metric that matters.
4. Decide: adopt, reject, or iterate. Record the decision.

Typical moves (practice note; full mapping in ai-testware-review):

| Symptom | Likely prompt change |
|---|---|
| Invented details | add the complete test basis; constrain to it; require an Open questions section; require source IDs |
| Missing cases or partitions | name the technique and coverage criterion; require a coverage table; chain a completeness check |
| Inconsistent layout between runs | add examples (few-shot); specify the output format as a table or schema |
| Wrong reasoning on a complex task | split into verified steps (chaining); give intermediate results as input |
| Wrong terminology | add glossary and examples; state the standard used |
| Uneven results across runs | simplify the task, fix settings that control variation, automate output checks |

## 4. Records (practice note)

Refinement log:

| Version | Change (one thing) | Reason or symptom | Metrics before → after (mean, range) | Decision |
|---|---|---|---|---|
| v2 | added output table with source IDs | outputs had no traceability | accuracy 0.62 → 0.78; recall unchanged | adopt |

Prompt library entry:

| Field | Content |
|---|---|
| Name and purpose | the test task and work product |
| Version and date | v-number |
| Technique | chaining, few-shot, meta, or a combination |
| Prompt text | system prompt and user prompt template with placeholders |
| Inputs required | what the user must supply and its quality needs |
| Evaluation evidence | set, metrics, runs, results |
| Known limits | failure patterns, tasks not suited |
| Verification required | what a person must check before use |
| Owner and review date | who maintains it |

Sharing prompts and results across the team standardises quality, avoids repeated mistakes and builds a learning culture [CT-GenAI 2.3.2].

## 5. Operation notes [GENAI-4.1.2, GENAI-4.1.3, GENAI-4.2.1, GENAI-4.2.2]

- Retrieval: if the prompt relies on retrieved material, test retrieval too: does the right chunk come back for each evaluation input, and does the answer use it? Compare answers with and without retrieval to see the effect [GENAI-4.1.2].
- Agents: agents are driven by prompts and tools and carry the same risks of wrong or biased results. Use semi-autonomous operation for critical tasks and automated checks of their results [GENAI-4.1.3].
- Fine-tuning: when the organisation needs its own output format or vocabulary that prompts cannot achieve, a language model can be further trained on a targeted dataset of its own user stories and test cases. It needs quality training data, care against overfitting, and computing resources [GENAI-4.2.1].
- LLMOps: the way GenAI is used (chatbot, test tool with GenAI, in-house tool) changes data privacy, security and cost concerns; prompts, models and settings are part of what must be managed in operation [GENAI-4.2.2]. Version prompts, re-run the evaluation set when the model or settings change, and retire prompts that no longer reach their targets (practice note).
