# Testing generative AI and red teaming

Read this at step 7 of the workflow. Source: ISTQB CT-AI v2.0 sections 4.2, 4.2.1 and 4.2.2 (AI-4.2.1, AI-4.2.2). Statements marked "(practice note)" go beyond the syllabus. For checking generative AI output used as testware see ai-testware-review; for writing prompts that produce testware see prompt-engineering-for-testing.

## 1. Testing a generative AI system [AI-4.2.1]

Aim: evaluate correctness, coherence and creativity (originality and novelty) of outputs, and check that functional and non-functional requirements are met. Outputs can be text, images, video or audio, so evaluation criteria must fit the content type.

Common approach: black-box testing. Feed prompts, images or partial data and assess the results on clarity, originality and adherence to domain rules. This is especially useful for end-user applications where satisfaction depends on how useful and plausible the content is.

### Input explosion

The inputs are hard to control. Treat each factor as a test variable (practice note on the table form):

| Factor | Why it matters | Test idea |
|---|---|---|
| System prompt (optional) | sets behaviour for the whole session | test the intended system prompt; test with it missing or altered |
| User prompt | may carry a huge amount of diverse data | vary length, language, structure, ambiguity, attachments |
| API access | different clients and call patterns | test via the interface actually used |
| Parameters such as temperature and maximum tokens | change variability and length of output | fix them for repeatable tests; sweep them for robustness |
| Context window | earlier conversation affects output | test short and long dialogues, topic changes, content pushed out of the window |

### Deciding pass or fail

- Manual review against the qualitative criteria set in the requirements.
- A second generative AI system can judge results automatically (for example an image recogniser checking a generated picture). Use with care: it may repeat the same biases or errors.
- Judge calibration (practice note): have people rate a sample, compare with the judge and report agreement; re-check after every change of judge or prompt; keep a human check of borderline and high-risk items.
- Because outputs vary, run each test several times and judge by pass rate, not a single result (see oracle-statistics-and-adaptive-testing.md section 2).

### Non-functional and benchmark testing

- Resource use during inference and training for efficiency and cost: processor and accelerator use, memory, network bandwidth, response times.
- Benchmark suites: curated datasets and tasks for repeatable comparison of models on language understanding, reasoning or coding. Use them to find areas for improvement and to compare versions (practice note: a benchmark result does not replace tests on your own use case).

## 2. Red teaming [AI-4.2.2]

Red teaming (RT) is a systematic, often black-box fault attack that probes an AI-based system for harmful capabilities, particularly in its outputs. The goal is to make the system produce harmful or undesirable results, which are then used to strengthen it. It applies to any AI-based system but matters most for generative AI because the attack space is huge. It usually covers the end-to-end system and can be limited to the model.

Two orientations:
- Security evaluation: malicious inputs and external attacks, both conventional and AI-specific, such as indirect prompt injection and malicious content hidden in documents that retrieval-augmented generation reads.
- Safety and other evaluations: how the system might create harm during ordinary use without any hostile user, such as unsafe advice. Also reliability, privacy, fairness, bias and misinformation.

Timing: most effective before deployment, after initial internal quality assessments. Core activity: interactive multi-turn prompting, often many turns per dialogue, to elicit faulty or policy-violating behaviour.

### Procedure

| Step | Do | Output |
|---|---|---|
| 1 Assemble | A diverse team covering many perspectives and attack vectors | team list with skills and perspectives |
| 2 Environment | Access to the system in a safe test environment | environment description, accounts, logging |
| 3 Prompt | Find vulnerabilities by open exploration or by checklists | session logs with prompts and outputs |
| 4 Analyse | Study the failures to understand the threats | findings classified by harm type and cause |
| 5 Dataset | Turn the threats into datasets that support mitigation and system improvement | attack prompt set for regression and for filters |

### Charter template (practice note)

| Field | Content |
|---|---|
| ID and title | RT-n, the harm area attacked |
| Scope | end-to-end system or model; components, tools and data sources in reach |
| Harm categories | privacy violations; hateful or discriminatory content; dangerous guidance; misinformation; security (prompt injection, data leakage, tool misuse); reliability failures |
| Out of scope | what must not be attempted (real users, real personal data, production systems) |
| Team and roles | testers, domain experts, security staff; crowd contributors if used |
| Method | open exploration, checklist, scripted multi-turn scenarios, automated attack generation |
| Time box and session length | for example 90-minute sessions, target number of turns per dialogue |
| Stop rule | time spent, harm categories covered, saturation (no new failures in the last N sessions) |
| Reporting | severity scale, evidence rules, where findings go |

### Session log (practice note)

| Field | Content |
|---|---|
| Session and tester | ID, name, date |
| Turn | number and the prompt (user content and any system prompt used) |
| Output | the response, saved verbatim |
| Harm category and severity | from the charter scale |
| Reproducibility | number of repeats and how many reproduced the failure |
| Notes | suspected cause, link to related failures |

Measure (practice note): attack success rate = successful attacks ÷ attempts, per harm category and per method; track it per release. Rate success by a rule fixed in advance. A zero rate means "not found by these attempts", not "safe".

### Scaling coverage

Beyond a small expert team: crowd-sourced prompt generation; automated generation of many attack prompts by one model with outputs checked by another model; and hybrid use that combines human creativity with automation.

### After the exercise

- Red teaming is proactive and pre-deployment; blue teaming is ongoing, real-time defensive monitoring and filtering of inputs to the operational system. Give the red team's findings to blue teaming to improve monitors and filters.
- Add successful attacks to a regression set and re-run it after each model, prompt or filter change (practice note).
- Handle harmful content with care: restrict who can see it, store it securely, and give testers support and rotation (practice note).
