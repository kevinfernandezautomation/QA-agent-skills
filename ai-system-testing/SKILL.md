---
name: ai-system-testing
description: Plans and designs tests for an AI-based system as a whole. Classifies the system (locked, adaptive, generative; safety-related or not), turns the AI-specific quality characteristics of ISO/IEC 25059 (functional correctness, adaptability, controllability, transparency, AI robustness, intervenability, societal and ethical risk) into measurable acceptance criteria, assesses risks, selects test levels for ML components, and chooses oracle strategies and statistical methods for missing oracles and non-determinism (output boundaries, expert judgement, metamorphic, back-to-back and A/B testing, proxy oracles). Covers adaptive systems, generative AI testing and red teaming. Use when asked to "test an AI system", "how do we test a chatbot or ML feature", "acceptance criteria for AI", "no expected result", "non-deterministic outputs", "red team the assistant" or "test approach for an AI product".
metadata:
  summary: "Plans tests for an AI-based system: quality characteristics, risks, test levels, oracles, statistics, generative AI and red teaming."
  title: "AI System Testing"
  activity: "AI & testing"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CT-AI v2.0"
  glossary: "ISTQB Glossary terminology"
---
# AI System Testing

Plan and design the testing of an AI-based system. AI-based systems differ from conventional software in four ways that shape testing: their behaviour comes from data and is often probabilistic, their expected results are hard to define (the test oracle problem), some of them keep changing after release, and they bring quality characteristics such as AI robustness and transparency. This skill turns those facts into acceptance criteria, risks, test levels, oracle strategies, statistical methods and, for generative AI, black-box evaluation and red teaming.

Citations in square brackets name a learning objective (for example [AI-4.1.3]) or a syllabus section (for example [CT-AI 2.1.1]). Statements marked "(practice note)" are practical guidance added beyond the syllabus.

## When to use

- A user asks how to test a system that contains machine learning, a generative AI model, a chatbot or an AI service.
- Acceptance criteria are needed for AI behaviour such as accuracy, robustness, transparency, human control or fairness.
- Expected results are unknown, subjective or vary from run to run, and a pass criterion must still be defined.
- The system adapts or learns after release, or a deployed model is updated periodically.
- A safety-related or regulated AI-based system needs a test approach, or a generative AI system needs a red teaming exercise.

## When not to use

- The question is only about the data an ML model learns from → use **ml-data-testing**.
- The question is only about a trained model's metrics, thresholds, overfitting or drift → use **ml-model-testing**.
- AI-generated test cases, scripts or reports need to be checked → use **ai-testware-review**; if you need to write the prompts that produce them → use **prompt-engineering-for-testing**.
- The project-wide risk analysis and prioritisation across the release is the main need → use **risk-based-testing** and bring its levels here.
- Conventional test cases for the non-AI parts → use **test-design**.

## Inputs

Required: a description of the AI-based system and its purpose.

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Architecture: AI components, non-AI components, interfaces, AI-as-a-service use | Steps 1, 4 | Assume one ML or generative component behind a conventional application |
| Whether behaviour is fixed after release (locked) or changes (adaptive); update policy | Steps 1, 6 | Assume locked, with periodic updates, each treated as a new system |
| Requirements, user expectations, stakeholder concerns, regulations | Steps 2, 3 | Derive criteria from the purpose; mark them ASSUMED and raise a question |
| Safety impact: can failure harm people, property or the environment | Step 3 | Assume not safety-related only if nothing in the context suggests harm; say so |
| Existing evidence: model metrics, data tests, earlier incidents | Steps 3, 8 | None; plan all tests |
| Ability to run the system and send inputs | Steps 5 to 7 | Design only: write conditions, oracles and charters; report nothing as executed |

Never stall on missing information (practice note). Record each gap as an assumption (A-n) and continue. Raise an open question (Q-n) only when the answer could change a criterion, a risk level or a test level.

## Workflow

### 1. Describe and classify the system [AI-4.1.1, AI-4.3.1, AI-2.1.2]

- List the components: ML models, generative models, rule-based or conventional parts (user interface, data pipeline, communication), and any AI used as a service.
- Place the system on the locked-to-adaptive continuum. A locked system keeps its behaviour after release (for example a deep network whose parameters change only on retraining); an adaptive system changes its behaviour in operation, for instance through a reward function or a new environment; many generative chat systems run locked but are updated periodically, so they sit between the two [AI-4.1.1].
- Note the testability consequence. A locked system is largely deterministic and expected results stay stable, but an updated locked system counts as a new system and needs a fresh round of testing; even locked large networks can behave non-deterministically through floating-point limits and parallel hardware. An adaptive system is harder: it may change during or because of testing, and behaviour that nobody predicted cannot be tested for in advance [AI-4.1.1].
- Decide whether the system is safety-related, meaning that failure can injure people or damage property or the environment [AI-2.1.2].

### 2. Define the AI quality characteristics and acceptance criteria [AI-2.1.1, AI-2.2.1]

ISO/IEC 25059 extends the ISO/IEC 25010 quality model for AI-based systems from the viewpoints of product quality and quality in use. The characteristics it adds or changes determine test objectives, acceptance criteria and how results are read [AI-2.1.1]:

| Characteristic | Concerns | Test focus |
|---|---|---|
| AI functional correctness | correct results despite an expected error rate; acceptable limits for wrong results | metrics against thresholds on representative data (ml-model-testing) |
| Functional adaptability | adapting autonomously to a changing environment after release | simulated environment changes, time and quality of adaptation |
| User controllability | a person or external agent can intervene in time | override and takeover tests, time to take control |
| Transparency | stakeholders receive suitable information about the system | documentation, version and provenance information, explanations |
| AI robustness | correctness maintained despite biased, adversarial or invalid inputs, interference, harsh conditions, operator misuse | adversarial, fuzz and fault tests, degraded-mode tests |
| Intervenability | an operator can step in to prevent harm | stop and veto tests, time to halt |
| Societal and ethical risk mitigation | fairness, non-discrimination, privacy, safety, security, accountability, human control and similar | bias tests, red teaming, privacy and compliance checks |

For each characteristic in scope write acceptance criteria that can be measured. AI criteria are often statistical, probabilistic or threshold-based rather than yes or no [CT-AI 2.2]. Use the pattern in references/ai-quality-characteristics-and-acceptance-criteria.md: measure, threshold, condition or input domain, confidence, and measurement method. Include safety criteria where relevant [AI-2.2.1].

### 3. Assess risks, including safety [AI-4.3.2, AI-2.1.2]

- Apply risk-based testing as for any system; regulatory frameworks mostly expect a risk-based approach. There is no standard classification of ML risks. Two usable ones: by the ML workflow, into development risks (algorithm, model building, framework), input data risks and model risks; or by the ISO/IEC 25059 characteristics [AI-4.3.2].
- Note the forms of testing designed for ML risks: data pipeline testing, adversarial testing and review of algorithm or model suitability [CT-AI 4.3.2].
- For safety-related systems consider the five extra challenges and plan a response to each [AI-2.1.2]: vague specifications and weak traceability, non-determinism, self-learning that moves behaviour away from what was tested (safety guards can limit it), limited explainability, and regulation that is still evolving. See references/ai-quality-characteristics-and-acceptance-criteria.md section 3.
- Give each risk an ID (R-n), a level, and the characteristic it threatens. Take levels from **risk-based-testing** if available.

### 4. Choose the test levels [AI-4.3.1]

Two levels are specific to ML: input data testing and ML model testing. Conventional levels still apply to the rest [AI-4.3.1]:

| Level | Focus for an AI-based system | Where to go |
|---|---|---|
| Input data testing | training data and production data used for prediction | ml-data-testing |
| ML model testing | the model produced by the ML workflow | ml-model-testing |
| Component | non-AI components such as user interface, data pipeline and communication | test-design |
| Component integration | inputs from the pipeline reach the model as expected; predictions reach other components and are used correctly; API testing when AI is an external service | test-design |
| System | confirmation that ML performance seen in model testing is not harmed once the model sits in the complete system, notably after a deliberate model change such as compression; non-functional tests such as time to deliver a prediction | this skill |
| System integration | interfaces and data exchange with external systems in an operation-like environment | test-design |
| Acceptance | for AI as a service: suitability for the intended system and achievement of ML performance criteria | this skill, acceptance-testing |

Assign each risk from step 3 to the level that can best detect it.

### 5. Solve the test oracle problem [AI-4.1.3]

Expected results are hard to define because outputs are probabilistic, requirements are incomplete or evolving, tasks are too complex for manual checking, correctness can be subjective, and self-learning systems change what "correct" means so that earlier expected results go stale. For each test condition choose one or more oracle strategies [AI-4.1.3]; references/oracle-statistics-and-adaptive-testing.md section 1 gives selection rules:

- **Output boundaries**: agreed ranges, distributions, limits and tolerances.
- **Environmental boundaries**: fixed, specified test environment conditions (lighting, temperature, network latency) so that results are repeatable.
- **Expert consultation**: domain experts define or judge results; they may differ or err.
- **Specialised testing**: A/B, back-to-back and metamorphic testing check relations or compare behaviour without an expected output for every case (procedures in ml-model-testing).
- **Proxy oracles**: a secondary system or model, possibly another AI, judges results where expected values are unavailable.
- Where requirements are vague, define a ground truth to assess against, and use statistical evaluation [CT-AI 4.1].

Record for each oracle its weakness (shared bias with the system under test, expert disagreement, tolerance too loose) and a mitigation.

### 6. Apply a statistical approach and plan for adaptive behaviour [AI-4.1.2, AI-4.1.1]

- Use statistics because outputs can differ for the same input, a single wrong answer says little about overall correctness, operational data differs from training data, systems can be confidently wrong or biased, and regulated domains need thresholds met with stated confidence [AI-4.1.2]. State sample sizes, number of repeated runs, the distribution or interval reported and the confidence level; the formulas are in the sample size reference of ml-model-testing.
- Control what can be controlled (practice note): fix random seeds and model parameters where the system allows, and fix the environment, then still report variation.
- For adaptive systems [AI-4.1.1]: test before release by simulating environment changes, testing the learning mechanism and testing adaptation in controlled scenarios; keep an automated suite for core functionality and run it whenever the system changes significantly, to confirm adaptations are safe; check that performance has not dropped below a threshold, after significant changes or as ongoing monitoring; compare behaviour before and after each self-made change and revert if it worsened (A/B comparison).

### 7. Design generative AI tests and red teaming [AI-4.2.1, AI-4.2.2]

Read references/genai-testing-and-red-teaming.md.

- **Generative AI** [AI-4.2.1]: assess correctness, coherence and creativity of outputs (text, images, audio, video) against functional and non-functional requirements, mainly by black-box prompting. Manage the input explosion: system prompt, user prompt with large and diverse content, API access, parameters such as temperature and maximum tokens, and the context window all affect output. Decide pass or fail by manual review against qualitative criteria, or by a second AI system with care, since it may repeat the same biases. Add resource measures (processor and memory use, bandwidth, response time) and benchmark suites for repeatable comparison.
- **Red teaming** [AI-4.2.2]: a systematic, often black-box fault attack to find harmful capabilities, such as privacy violations, hateful content or dangerous guidance. Apply it to the end-to-end system or the model. Do it after initial internal quality assessment and before release. Steps: assemble a diverse team; give access in a safe test environment; prompt through open exploration or checklists, often in multi-turn dialogues; analyse the failures to understand the threats; turn them into datasets for mitigation. Extend coverage with crowd-sourced prompts, automated attack-prompt generation checked by another model, or a hybrid. Feed findings to blue teaming, the ongoing defensive monitoring and filtering of inputs.

### 8. Assemble the test approach and traceability

- Build the matrix: risk → characteristic → acceptance criterion → test level → technique → oracle → statistical rule → status.
- Check both directions: each high risk has at least one planned test; each test traces to a risk or criterion.
- Mark what is delegated to ml-data-testing and ml-model-testing, and what is out of scope with the reason.
- When tests can be run, run the system-level and red teaming tests you designed and record evidence; otherwise state that nothing was executed.

## Output format

One Markdown document per AI-based system. Keep empty sections as "None" or "Not applicable (reason)".

```markdown
# AI system test approach — <system>

## Summary
- System class: locked / adaptive / generative; safety-related: yes / no
- Characteristics in scope: <list>; acceptance criteria: <n> (<n> ASSUMED)
- Risks: <n> (<n> high); test levels used: <list>
- Oracle strategies: <list>; statistical rules defined: yes / no
- Red teaming: planned / executed / not applicable
- Status: AI-generated draft; verify with ai-testware-review before use

## 1. System profile
- Components, AI-as-a-service use, locked or adaptive, update policy, safety impact

## 2. Quality characteristics and acceptance criteria
| ID | Characteristic | Criterion (measure, threshold, condition, confidence) | Measurement method | Source |
|---|---|---|---|---|

## 3. Risks
| ID | Risk | Characteristic | Level | Safety-related |
|---|---|---|---|---|

## 4. Test levels and delegation
| Level | Risks addressed | Skill or owner |
|---|---|---|

## 5. Oracle and statistical strategy
| Test condition | Oracle strategy | Oracle weakness and mitigation | Runs or sample size | Pass rule |
|---|---|---|---|---|

## 6. Adaptive and generative AI testing
- Adaptive: scenarios, core suite, degradation threshold, revert rule
- Generative: input factors varied, evaluation criteria, judge, benchmarks
- Red team charter: scope, harm categories, team, environment, session plan

## 7. Traceability matrix
| Risk | Criterion | Level | Technique | Oracle | Status |
|---|---|---|---|---|---|

## Assumptions & open questions
- **A-1**: <assumption>. Affects: <ID>
- **Q-1**: <question>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] The system is classified as locked, adaptive or in between, with the testing consequence stated.
- [ ] Every acceptance criterion is measurable, with a measure, a threshold, an input domain and (for statistical criteria) a confidence level, or is marked ASSUMED.
- [ ] Each AI quality characteristic in scope has at least one criterion and one risk or a stated reason for exclusion.
- [ ] Safety-related systems have a response to each of the five safety challenges.
- [ ] Each ML-specific risk maps to input data testing, ML model testing or a stated alternative; conventional levels are covered for non-AI parts.
- [ ] Every test condition has an oracle strategy with its weakness named; no expected result was taken from the system's own output.
- [ ] Sample sizes or repeated runs and the reported interval are stated for every statistical pass rule.
- [ ] Generative AI tests vary the input factors (prompts, parameters, context) and state how a judge model's bias is handled.
- [ ] The red team charter names scope, harm categories, environment, team diversity and how findings become mitigations.
- [ ] After the title line, the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Classify the system | CT-AI 4.1.1, 4.3.1, 2.1.2 | AI-4.1.1, AI-4.3.1, AI-2.1.2 |
| 2 Quality characteristics, acceptance criteria | CT-AI 2.1.1, 2.2, 2.2.1 | AI-2.1.1, AI-2.2.1 |
| 3 Risks and safety | CT-AI 4.3.2, 2.1.2 | AI-4.3.2, AI-2.1.2 |
| 4 Test levels | CT-AI 4.3, 4.3.1 | AI-4.3.1 |
| 5 Test oracle problem | CT-AI 4.1, 4.1.3 | AI-4.1.3 |
| 6 Statistical approach, adaptive systems | CT-AI 4.1.2, 4.1.1 | AI-4.1.2, AI-4.1.1 |
| 7 Generative AI and red teaming | CT-AI 4.2, 4.2.1, 4.2.2 | AI-4.2.1, AI-4.2.2 |
| 8 Test approach and traceability | CT-AI 4.3.2 | AI-4.3.2 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **ml-data-testing**: the input data test level: quality rules, representativeness, labels, bias and pipeline.
- **ml-model-testing**: the ML model test level: metrics, sample size, overfitting, metamorphic, adversarial, back-to-back, A/B and drift procedures.
- **risk-based-testing**: supplies product risk levels and priorities that drive step 3 and the depth of testing.
- **test-design**: derives conventional test cases for the non-AI components and for metamorphic relations in classic software.
- **ai-testware-review**: checks AI-generated testware, including test cases produced while following this skill.

## References

Read a reference only at the step named.

| File | Read when |
|---|---|
| references/ai-quality-characteristics-and-acceptance-criteria.md | Steps 2 and 3: criteria patterns and examples per characteristic, safety challenges and test responses. |
| references/oracle-statistics-and-adaptive-testing.md | Steps 5 and 6: oracle selection rules, statistical planning, locked versus adaptive testing. |
| references/genai-testing-and-red-teaming.md | Step 7: generative AI test design, red team charter, attack catalogue and session log. |
