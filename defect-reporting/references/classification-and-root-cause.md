# Defect classification and root-cause hypotheses

Read this before classifying defects and writing root-cause hypotheses (workflow steps 8 and 9). Citations in parentheses name the syllabus section a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

## 1. Why classify

Each defect says a lot about how the product was developed and about the system under test. Classifying defects turns that information into process measurements, shows what kinds of errors are being made, and links defect statistics to qualitative root cause analysis (CTAL-TA 5.3.2). Planning preventive action for every single defect is rarely feasible, so one approach is to classify defects first and then perform root cause analysis for the defect types that occur (CTAL-TA 5.3.2). This only works when defects are classified the same way across the whole SDLC, from early testing to production (CTAL-TA 5.3.2).

## 2. Choose the scheme

Use the organisation's scheme when one is given. Schemes named in CTAL-TA 5.3.2:

- orthogonal defect classification (ODC), which assigns mutually exclusive attributes, some when the defect is reported and some when it is fixed;
- IEEE 1044, a standard set of attributes for classifying failures and defects;
- severity-based classification (e.g. critical, major, minor, trivial);
- defect taxonomy models from the literature.

Defects can also be mapped to quality characteristics of a quality model such as ISO/IEC 25010 or FURPS (CTAL-TA 5.3.2).

Do not mix schemes in one output. Do not reproduce the attribute values of a published scheme from memory unless the team has supplied them; if you use a published scheme, name its version and mark uncertain values for review (practice note).

## 3. Default attribute set

When no scheme is given, use these attributes. They follow the information groups in CTAL-TM 2.3.5; the value lists are a practice note. Mark each value "observed" (stated in the input), "proposed" (your judgement) or "assumed (A-n)" (a fact the input does not state that you had to fill in) (practice note).

| Attribute | Values | Typically |
|---|---|---|
| Location | Component, subsystem, interface or work product section where the failure shows | Observed |
| Test item and release | Test item and version in which the anomaly was observed | Observed |
| Work product containing the defect | Requirement or user story; design or model; source code; configuration; build or deployment script; data or data migration; user documentation; third-party component | Proposed |
| Defect type (practice note) | Functional logic or calculation; input or data validation; data handling or persistence; interface or integration; state or sequence handling; timing or concurrency; resource usage or performance; error and exception handling; security control; user interface or interaction; configuration or deployment; documentation | Proposed |
| Quality characteristic affected | Functional suitability; performance efficiency; compatibility; usability (interaction capability); reliability; security; maintainability; portability (flexibility); safety (CTFL 2.2.2) | Observed or proposed |
| Phase or test level detected | SDLC phase and test level or activity that found it (review, static analysis, component, integration, system, acceptance testing, production) | Observed; mark the test level "assumed" when you inferred it |
| Phase introduced | SDLC phase in which the defect was most likely introduced | Proposed (hypothesis) |
| Root cause category | See section 5; fill after analysis | Proposed |

The phases of introduction, detection and removal are what make phase containment and cost of quality analysis possible later (CTAL-TM 2.3.5, 2.3.6). Always fill phase detected. If the input names only the run or pipeline stage, give that as observed, and give the test level as `unknown – needed` or "assumed (A-n)". Give phase introduced as a hypothesis.

## 4. Root-cause hypothesis

A root cause is a fundamental reason why a problem occurred, for example a situation that leads to an error; removing it is expected to prevent similar defects or make them less frequent (CTFL 1.2.3). Root cause analysis aims at the underlying cause rather than the symptom, and its main goal is to prevent recurrence (CTAL-TA 5.3.2). Classical root cause analysis has subject matter experts study a defect in detail after it is resolved (CTAL-TA 5.3.2). Before that, you can only offer a hypothesis.

Write it in this structure. The SKILL.md output template uses the same labels:

```text
Root-cause hypothesis (unconfirmed)
- Failure (observed): <what was seen>
- Suspected defect: <work product and what is wrong in it>
- Probable error: <the kind of human mistake that would produce that defect>
- Candidate root cause: <situation or process condition that made the error likely>; contributing factors: <optional>
- Evidence for: <...>
- Evidence against / alternatives: <...>
- Confidence: high | medium | low (per level when it differs, e.g. location high, cause low)
- To confirm: <diagnosis, change history, review of the test basis, analysis after the fix>
```

Rules:

- Stay at the level the evidence supports. If you can only say which component fails, say that and leave the rest as alternatives.
- Give at least one alternative explanation when confidence is not high.
- Never name or blame a person. Root causes are situations, processes, knowledge gaps or conditions (practice note; blame-free discussion is also expected in retrospectives, CTAL-TM 1.5.4).
- Consider environmental conditions as a possible cause of a failure in operation (CTFL 1.2.3).

## 5. Techniques

CTAL-TA 5.3.2 gives five whys, cause-effect diagrams, Pareto analysis and defect taxonomies as examples of root cause analysis techniques. CTAL-TM 1.5.3 describes a procedure for a set of defects: select the defects, identify clusters, and use cause-effect (Ishikawa, fishbone) diagrams to find the root causes of the important clusters, then derive improvements.

Five whys (single defect):

1. Start from the failure.
2. Ask why it occurred; answer with evidence or mark the answer as assumed.
3. Ask "why?" again about each answer. The technique repeats the question five times, each time about the previous answer (ISTQB Glossary).
4. Stop earlier only when you reach a cause the team can change or when the evidence runs out, and say so (practice note). Stop at a process, situation or knowledge gap, not at a person.

Cause-effect categories (practice note). Start from the reasons humans make errors given in CTFL 1.2.3 (time pressure; complexity of work products, processes, infrastructure or interactions; fatigue; insufficient training) and add:

- test basis: missing, ambiguous, inconsistent or changed requirements;
- design and technology: complexity, unfamiliar technology, hidden dependencies;
- process: missing or ineffective reviews, static analysis or tests at the right level;
- communication: information not shared between roles or teams;
- tools and infrastructure: build, configuration and environment differences;
- knowledge: domain or technical knowledge gaps.

Pareto analysis (set of defects): count defects per category (component, defect type, root cause category), sort in descending order, and point out the few categories that account for most defects. Defects tend to cluster in a small number of components (CTFL 1.3, principle 4). Weight by severity: a small cluster of critical defects can matter more than a large cluster of trivial ones (CTAL-TA 5.3.1).

## 6. Classification checklist

- [ ] One scheme for all reports, named in the output.
- [ ] Every attribute marked observed or proposed.
- [ ] Phase detected filled for every defect; phase introduced given as a hypothesis.
- [ ] Root-cause hypothesis labelled unconfirmed, with evidence, alternatives, confidence and a way to confirm it.
- [ ] No individual named or blamed.
