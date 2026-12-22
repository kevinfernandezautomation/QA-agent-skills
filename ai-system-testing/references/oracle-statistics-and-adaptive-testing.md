# Test oracles, statistical planning and locked versus adaptive systems

Read this at steps 5 and 6 of the workflow. Source: ISTQB CT-AI v2.0 sections 4.1, 4.1.1, 4.1.2 and 4.1.3 (AI-4.1.1, AI-4.1.2, AI-4.1.3). Statements marked "(practice note)" go beyond the syllabus.

## 1. Oracle strategy selection [AI-4.1.3]

The test oracle problem is how to decide whether an output is correct for an input. With AI it grows for these reasons: probabilistic and non-deterministic outputs, incomplete or evolving specifications, tasks too complex for manual verification, subjective correctness, and self-learning that changes what is correct so that earlier expected results become invalid.

| Situation | Strategy | How to apply | Typical weakness (practice note) |
|---|---|---|---|
| Correct answer is a value that may vary slightly | Output boundaries | Agree ranges, distributions, limits or tolerances (for example a vehicle must stop within a maximum distance) | tolerance chosen without evidence |
| Result depends on conditions | Environmental boundaries | Fix and record the conditions: lighting, temperature, network latency, load | conditions not representative of operation |
| Correctness is a matter of domain judgement | Expert consultation | One or several experts define or judge results; use a rating guide | experts disagree or err; costly; see agreement measures below |
| No expected output, but a property or relation must hold | Metamorphic testing | Define relations between outputs of related inputs | wrong or incomplete relations give false confidence |
| A trusted second version or implementation exists | Back-to-back testing | Compare outputs on the same inputs | both may share a defect; independence needed |
| Two variants must be ranked | A/B testing | Compare agreed metrics statistically over many runs | gives no test design; needs agreed criteria |
| Labelled data exists but not for the test inputs | Proxy oracle | A secondary model or system, possibly an AI, judges the outputs; for example a model trained on labelled data predicts the labels of unlabelled test inputs | proxy may repeat the same errors or biases |
| Requirements are vague | Ground truth and statistical evaluation | Define a ground truth set with experts; assess statistically | ground truth itself needs quality control |

Procedure per test condition (practice note):
1. Write the pass rule in terms of the chosen strategy ("within tolerance", "relation holds", "agrees with expert panel majority", "judge model score at least 4 of 5").
2. Name the weakness and add a control: a second expert, an independent proxy, a sample check by a person, a tolerance review.
3. Measure the oracle: for expert panels or judge models, compare their verdicts with each other on a shared sample and report agreement (percentage agreement or Cohen's kappa, see ml-data-testing, references/representativeness-labels-and-bias-tests.md section 3).
4. Re-validate expected results whenever a self-learning system or its environment changes.
5. Never use the system's own output as its expected result.

Procedures for metamorphic, back-to-back and A/B testing are in ml-model-testing (references/model-test-techniques.md). For deriving metamorphic test cases in conventional software see test-design.

## 2. Statistical approach [AI-4.1.2]

Reasons a statistical approach is needed:
- Non-determinism: the same input may not give the same output (stochastic elements, or probabilistic mappings learned from data). One wrong classification is not a verdict on overall correctness; the test suite must be large enough for significant results.
- Distributional performance: models are trained on one data distribution that differs from operation, so test a statistically meaningful sample of scenarios from the operational distributions.
- Uncertainty and bias: systems can be confidently wrong and biased; statistics quantify accuracy, fairness and robustness through confidence intervals, hypothesis tests and error analysis.
- Regulation and safety: some domains require showing safety or fairness thresholds with high confidence for a broad range of scenarios, not for chosen examples.

Statistical test plan (practice note):

| Item | Decision |
|---|---|
| Population | the operational input distribution, with its subgroups and rare cases |
| Unit | one independent input or scenario (sessions of one user are not independent) |
| Metric and threshold | from the acceptance criterion |
| Sample size and repeats | from margin of error and confidence (ml-model-testing); for stochastic systems run each input k times and report the pass share per input and overall |
| Fixed factors | seeds, model parameters, environment conditions, prompt templates |
| Reported result | value, interval, number of runs, spread between runs |
| Decision rule | met, not met, inconclusive, decided before the run |

Non-determinism versus flakiness (practice note): variation caused by the AI itself is expected and handled by thresholds and repeats; variation caused by the test environment (timing, shared state) is a test defect to remove first.

## 3. Locked versus adaptive systems [AI-4.1.1]

| Aspect | Locked | Adaptive |
|---|---|---|
| Behaviour after release | fixed until retrained or replaced | changes in operation (reward function, new environment, continuing learning) |
| Expected results | stable, largely deterministic | may become invalid as behaviour changes |
| After an update | treat as a new system; run a fresh round of testing | each self-made change is a potential new version |
| Residual non-determinism | possible through floating-point precision and parallel or accelerator hardware | high, by design |
| Main test approach | functional performance testing, regression, statistical evaluation | pre-release simulation of change, testing the learning mechanism, controlled adaptation scenarios, a core automated suite run after significant change, threshold monitoring, before-and-after comparison with revert |
| Limit | none specific | new behaviour that cannot be predicted cannot be tested for in advance, and the system may change during or because of testing |

Between the two are systems deployed locked but updated periodically, as many generative chat systems are [CT-AI 4.1.1].

Adaptive-system test kit (practice note):
- Scenario library of environment changes (new input patterns, drifting conditions, adverse feedback) with the adaptation expected within limits.
- Core suite: a small automated set covering essential and safety functions, run after each adaptation or on a schedule.
- Guard thresholds: performance floor and behaviour limits; breaching one triggers revert, freeze of learning, or alert.
- Change log: state before and after each adaptation, with the test results, so a revert is possible.
- Explicit tests of the guards themselves, since they are the last line of defence.
