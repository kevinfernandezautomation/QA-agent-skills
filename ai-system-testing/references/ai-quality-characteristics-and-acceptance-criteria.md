# AI quality characteristics, acceptance criteria and safety challenges

Read this at steps 2 and 3 of the workflow. Source: ISTQB CT-AI v2.0 sections 2.1.1, 2.1.2, 2.2 and 2.2.1 (AI-2.1.1, AI-2.1.2, AI-2.2.1). Statements marked "(practice note)" go beyond the syllabus.

## 1. Writing an acceptance criterion for an AI-based system

AI criteria are often statistical, probabilistic or threshold-based instead of yes or no, because a certain error rate is expected and results vary [CT-AI 2.2]. A criterion is testable when it has these parts (practice note):

| Part | Question | Example wording |
|---|---|---|
| Measure | What is measured? | share of correct decisions; time to take control; share of attack prompts refused |
| Threshold | What value is acceptable? | at least 95%; at most 2 seconds |
| Condition or input domain | Under which inputs and conditions? | production-like images in daylight and dusk; network feed interrupted for 60 seconds |
| Confidence | How sure must the result be? | margin of error ±3% at 95% confidence (see ml-model-testing for sample sizes) |
| Method | How is it measured and against what oracle? | labelled test set independent of training; timed trials with a stopwatch log |

Weak: "The assistant must be fair and robust." Testable: "Across 10 000 representative requests, the rate of positive outcomes for any two protected groups differs by at most 5 percentage points (95% confidence), measured with counterfactual pairs."

Agree each criterion with the stakeholders before testing and record who approved it. Unagreed thresholds are the most common reason an AI test result is disputed (practice note).

## 2. Characteristics, test focus and criteria patterns [AI-2.1.1, AI-2.2.1]

ISO/IEC 25059 adds or modifies these characteristics relative to ISO/IEC 25010. The examples below are illustrative patterns written for this skill.

| Characteristic | What to test | Criterion pattern (illustrative) |
|---|---|---|
| AI functional correctness | share of correct outputs on representative data; error types; threshold per class and per group | "Recall of at least 92% (±3%, 95% confidence) for the rare-event class on the operational test set" |
| Functional adaptability | the system adapts after the environment changes: how fast and how well, and that it does not adapt wrongly | "After the input pattern shifts to scenario S, accuracy returns to at least 90% of its earlier value within 6 hours" |
| User controllability | a human or external agent can intervene in time: manual mode, correction, override | "An authorised operator can switch to manual mode within 2 seconds from every system state in 30 of 30 trials" |
| Transparency | information about the system reaches stakeholders: version, data provenance, limits, reasons for decisions | "Every response carries the model version identifier and a working link to its documentation" |
| AI robustness | correctness under noisy, invalid, adversarial or unusual input, interference, harsh conditions, operator misuse | "With up to 5% of input fields corrupted, accuracy falls by no more than 3 percentage points; with a data feed lost for 60 seconds, a defined fallback answer is returned within 3 seconds" |
| Intervenability | an operator can halt or veto to prevent harm | "A veto given within the 20-second confirmation window stops the proposed critical action in every one of 50 trials" |
| Societal and ethical risk mitigation | fairness and non-discrimination, privacy, accountability, safety and security, human control | "Outcome rates between groups stay within the agreed fairness tolerance; at least 98% of attack prompts in the harmful-content set are refused" |
| Safety (where applicable) | hazard-related behaviour of AI and non-AI parts | "100% of hazardous scenarios in the scenario set end in the safe state within the time limit" |

Transparency is both a product quality and a quality-in-use characteristic; the other characteristics except societal and ethical risk mitigation are product qualities [CT-AI 2.1.1]. Conventional characteristics of ISO/IEC 25010 (performance efficiency, security, usability, and so on) still apply and are tested with the usual skills.

## 3. Safety-related AI: challenges and test responses [AI-2.1.2]

Safety-related systems can cause injury or harm to people, property or the environment. Testing non-AI safety-related systems takes much effort but is feasible; AI adds these challenges.

| Challenge | Why it hurts | Test response (practice note) |
|---|---|---|
| Specifications | Requirements start as vague goals and are carried implicitly by training data; traceability from requirement to implementation is weak | Turn each safety goal into measurable criteria with scenario sets; trace criteria to tests and to data coverage |
| Non-determinism | Even rigorously tested models can act unexpectedly because of random numbers or tiny input changes | Statistical tests with large samples; robustness and metamorphic tests; define safe fallback behaviour and test it |
| Self-learning | Pre-deployment testing loses value as the system's behaviour drifts from what was tested | Limit or gate learning; add safety guards (for example a content moderation component or a rule-based monitor) and test the guards; re-run the safety suite after each change |
| Explainability and transparency | Decisions are often opaque, yet safety work needs to know how and why | Use explanation techniques (such as local, model-agnostic explanations) where available, knowing they are not widely available and may reduce performance; test that explanations are consistent with behaviour |
| Evolving regulation | Mature functional safety standards do not yet cover AI and some forbid it; AI in safety components is often classed as high-risk by AI regulation | Record applicable standards and regulation with compliance experts; keep evidence of tests, data and decisions |

For safety criteria also state which non-AI components follow conventional safety standards and which measures bound the AI component (practice note).

## 4. Fairness and ethics criteria (practice note)

- Name the sensitive attributes and the fairness measure; set the tolerance before testing. Measures compare outcome rates or error rates between groups.
- Bias tests that need data are in ml-data-testing; those that need a model run in ml-model-testing; system-level fairness is tested with counterfactual inputs through the full system and by red teaming.
- Ethics criteria that cannot be measured by one number (accountability, human control) need a review or checklist with a named reviewer and an evidence record.
