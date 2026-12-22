# Assessment and improvement of the test approach

Use this file in **Workflow Step 8** to check that testing matches business and technical needs, to run a baseline assessment, to organise test-specific retrospectives and experiments, and to choose improvement measures from metrics. Citations in brackets name the syllabus learning objective or section a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

Sections: 1 Validating alignment · 2 Baseline assessment · 3 Lightweight improvement practices · 4 Test-specific retrospective · 5 Experiment template · 6 Choosing improvements from metrics · 7 Prioritising and change

---

## 1. Validating alignment with business and technical needs (ATLAS-4.1.3)

An organisational test strategy is implemented well when it helps the organisation deliver on its business and technical strategies. In a value-driven organisation, quality and testing are embedded, so the assessment looks at product development as a whole and not only at testing.

Assessment techniques (practice note): self-assessment questionnaires and checklists answered by the team; review of recent incidents and escaped defects against the strategy; interviews with product owners, operations and customers about what testing gave them; value stream mapping from idea to production, marking waiting and rework around testing; comparison of measured results with the goals written in the strategy.

Record per goal: the business or technical goal, the evidence that testing helps or hinders it, the gap, and the follow-up.

## 2. Baseline assessment (CTAL-AT 3.4.2)

Structured agile test assessments identify the gaps in the current approach. Self-assessments or checklists prompt reflection on collaboration, feedback loops and continuous integration. Improvement then follows a gradual, iterative path.

Sample questions (practice note); score each dimension 0 (absent), 1 (partly), 2 (in place) and record the evidence:

| Dimension | Question |
|---|---|
| Collaboration | Do testers, developers and the product owner define acceptance criteria and examples together before work starts? |
| Collaboration | Do team members other than testers test, and do testers help others to test? |
| Feedback loops | How long from a change to the first test result? From a change to the result of the slowest relevant test? |
| Feedback loops | Is production behaviour (failures, usage) fed back to the team within days? |
| Continuous integration | Do automated tests run on every integration, and are failures acted on the same day? |
| Test approach | Is each quadrant covered deliberately, and are the gaps known? |
| Risk | Are product risks discussed at refinement and does the discussion change what is tested? |
| Learning | Are there regular test-specific retrospectives, and do they lead to changes? |
| Metrics | Are metrics used by the team to learn, and are they defined and visible? |

Use the scores to find two or three dimensions to improve first, not to rate the team (practice note).

## 3. Lightweight improvement practices (CTAL-AT 3.4.2)

- **Focused retrospectives:** lightweight, collaborative, test-specific retrospectives identify testing challenges and opportunities. Start from where the team stands today; changes are not imposed from outside. They differ from general retrospectives by focusing on the effectiveness of testing practices and their fit with business and technical needs, and they build shared ownership of quality goals.
- **Small experiments:** adopt practices such as session-based test management to explore process changes step by step. Discuss results openly and use retrospectives to adjust the strategy.
- **Stronger CI/CD feedback loops:** test-first approaches and pair testing give early, actionable feedback. Exploratory testing is used to uncover unknown risks and test gaps, not only defects, which supports adaptive refinement of the test process.
- **Metrics with care:** monitor the health of test automation, defect trends and coverage across the pipeline, but do not benchmark teams against each other. Use metrics that help a team understand its own effectiveness and make its work visible.
- **Support from models:** value stream mapping, the PDCA cycle and causal loop diagrams can help (ISTQB-ATLAS is the source named by the syllabus).
- **People:** improvements must account for sociotechnical factors such as culture and communication. Address resistance to change through inclusive conversations and change facilitation.
- **Mindset:** improvement rests on critical thinking, continuous learning and whole-team collaboration. Fixed models or processes are adapted carefully to the context, and each improvement is a hypothesis tested by action, learning and adaptation.

## 4. Test-specific retrospective format (practice note)

Duration 45–60 minutes, once per iteration or per release.

1. Set the stage (5 min): purpose, rules, the data brought (metrics trend, escaped defects, flaky tests, cycle times).
2. Gather observations (15 min): what helped testing, what hindered it, what surprised us. Everyone writes before anyone discusses.
3. Find causes (15 min): pick the two or three biggest hindrances; ask "why" until a cause the team can influence is reached.
4. Decide experiments (10 min): one or two experiments, each written as a hypothesis (section 5).
5. Close (5 min): owners, review date, how it will be measured.

At the next retrospective, begin with the results of the last experiments.

## 5. Experiment template (practice note)

```markdown
- Hypothesis: If we <change>, then <expected result>, as shown by <measure>.
- Reason: <observation or cause from the retrospective or assessment>
- Change: <what exactly will be different, for whom, for how long>
- Measure: <metric, current value, target, data source>
- Duration and review date: <e.g. 3 iterations; review at the retrospective on ...>
- Success / stop criteria: <what result keeps it, what result stops it>
- Risks and side effects: <...>
- Owner: <...>
- Result (filled at review): <value, learning, decision: adopt / adjust / drop>
```

## 6. Choosing improvement measures from metrics (AT-3.4.1; rows are practice notes)

Start from the observation, find the likely causes, and select the measure that addresses the cause. Several causes are possible; confirm before acting.

| Observation in the metrics | Possible causes | Candidate improvement measures |
|---|---|---|
| Escaped defects rising | Weak acceptance criteria; too little exploratory testing; gaps in Q2/Q3 | Example mapping before development; exploratory sessions with charters; test-first for new behaviour |
| Many failures of automated tests without product defects | Unstable environments or data; poorly designed tests | Stabilise environments; isolate test data; repair or remove the worst tests; track flakiness |
| Long time from change to test result | Large manual or slow suites; too many top-level tests | Move checks lower in the pyramid; parallelise; split the suite into fast and slow stages |
| Defects found late in the iteration | Testing starts after development | Pair testing; test as soon as a story part works; smaller stories |
| High rework from unclear stories | Weak Definition of Ready | Add testable acceptance criteria to the Definition of Ready; refinement with a quality assistant |
| Coverage low in high-risk areas | Risk not used to steer testing | Risk discussion at refinement; targeted tests for the risky areas |
| Regression defects recurring | Regression approach does not match change pattern | Revisit the regression approach; add tests for the recurring areas |
| Teams optimise a metric | Metric used for comparison or reward | Stop comparing teams; refocus on the team's own learning |

## 7. Prioritising and change (practice note)

- Rank candidates by expected benefit against effort and by how much the team can influence them; run at most one or two experiments at a time.
- Make improvement work visible in the backlog, so that it competes openly with product work.
- Involve the people affected from the start; explain the reason, the measure and the review date.
- Review the strategy itself whenever experiments change a practice, so that the strategy describes what the team actually does.
