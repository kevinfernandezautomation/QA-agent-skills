# Causal analysis methods and action selection

Read sections 1–4 at step 5 and section 5 at step 6. Causal analysis studies problems to identify their possible root causes, so that solutions remove the causes and not merely the visible symptoms; without it, improvement attempts may fail because the same or similar problems recur [CTEL-ITP 4.2]. Citations in brackets name the syllabus section a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

## 1. Vocabulary to keep apart (practice note)

| Term | Meaning in the analysis |
|---|---|
| Failure or symptom | What was observed |
| Defect | The flaw in the work product (describe the defect itself, not the symptom) |
| Error | The human or process slip that created the defect |
| Root cause | The underlying condition that made the error likely and that the organisation can change |
| Contributing factor | A condition that made the problem worse or let it escape, but alone would not have caused it |

Classical analysis has subject matter experts study a defect in detail after it has been fixed [TA-5.3.2]. Use the methods below to scale that up.

## 2. Five whys [TA-5.3.2]

Ask "why did this happen?" of each answer until you reach a cause that can be changed, usually after about five rounds (practice note).

Procedure:
1. Write the problem as a defect statement.
2. Ask why; write the answer as a cause, and write the evidence for it.
3. Repeat on the cause. Stop when the answer is a process or practice the organisation controls, or when no evidence supports a deeper answer.
4. Check the chain backwards: if the root cause had not existed, would the defect have been avoided or caught? If not, the chain is wrong or incomplete.
5. When a "why" has several answers, follow each as a branch.

Illustration (neutral): a total shown to the user differs by one unit from the sum of its lines.
- Why? Each line is rounded before summing, but the total is rounded once. Evidence: the calculation code.
- Why? The specification says amounts are rounded but not when. Evidence: the requirement text.
- Why was that not caught? The requirement review checklist has no item on rounding rules. Evidence: the checklist.
- Why does the checklist lack it? Earlier rounding defects were fixed one by one and never classified, so no feedback reached the checklist. Evidence: the defect records show three similar defects without a type.
- Root cause: no feedback loop from classified defects to checklists. Contributing factor: the specification template has no field for calculation rules.

## 3. Cause-effect (fishbone) diagram [CTEL-ITP LO-4.2.1]

An Ishikawa diagram places the problem at the head and the possible causes on branches grouped by category. Use it with a group, or alone as a structured list when no group is available.

Procedure (practice note):
1. Write the problem on the right.
2. Choose category branches that fit software: people and skills, process and method, tools and technology, requirements and information, environment, organisation and management, measurement.
3. For each branch list possible causes; for each cause ask why, and add sub-branches.
4. Mark causes supported by evidence; mark the rest hypotheses.
5. Rank the evidenced causes by likely contribution and choose which to confirm or act on.

Text form when a drawing is not possible:
```text
Problem: <defect type and effect>
- Process and method
    - <cause> (evidence | hypothesis)
        - <sub-cause>
- Requirements and information
    - ...
```

## 4. Causal analysis in the style of an inspection, standard classification and taxonomy methods

### Inspection-style causal analysis [CTEL-ITP LO-4.2.2]
A facilitated, time-boxed discussion (the method describes about two hours) held after an inspection, in a retrospective or on selected defects. The defects considered should be limited so that the time is well used [CTEL-ITP 4.2.2]. For each defect record:

| Field | Content |
|---|---|
| Defect description | The defect itself, not its symptom |
| Cause category | For example communication, oversight, education, transcription error, process |
| Cause description | The cause and any chain of events behind it |
| Process step of creation | Where it was created; not always where it was found |
| Suggested actions | Specific actions that would remove the cause |

### Standard anomaly classification [CTEL-ITP LO-4.2.3]
Classify each anomaly with a standard scheme, then count causes by category over many defects. This approach is quantitative and works for large sets; it gives you what to analyse, not yet why [TA-5.3.2].

### Defect taxonomy [TA-5.3.2]
Compare the defect types found with a taxonomy: types over-represented relative to expectation, or types the tests never found, point to process gaps and to test design weaknesses. It also supports risk-based inputs for the future test strategy when applied to defects found in dynamic testing (practice note).

### Comparing the methods [CTEL-ITP LO-4.2.4]
| Method | Best when | Data needed | Effort | Output |
|---|---|---|---|---|
| Five whys | One clear problem, evidence is available | A few defects and the process facts | Low | A cause chain |
| Cause-effect diagram | Many possible causes, a group can contribute | Group knowledge | Medium | Structured, ranked causes |
| Inspection-style analysis | Defects just found in a review or iteration; a facilitator is available | The defects and the people who made them | Medium, time-boxed | Cause categories and actions per defect |
| Standard classification | Large sets; wish to count and compare over time | Classified defects across the lifecycle | High up front, low after | Statistics by cause category |
| Taxonomy comparison | Test effectiveness and coverage by defect type | Taxonomy and classified defects | Medium | Over- and under-represented types |

Combine them: classification finds the types, Pareto picks them, then five whys or a fishbone finds the cause (practice note).

## 5. From causes to actions [CTEL-ITP LO-4.2.6, TA-5.1.1, TA-5.3.1]

### Action families (practice note)
| Family | Examples |
|---|---|
| Prevent the error | Clearer templates, checklists, standards, training, early test analysis and review of the test basis, collaborative specification, tool support |
| Detect earlier | A review step or checklist item for the phase that introduces the defect, static analysis, tests aimed at the weak areas |
| Improve detection in testing | Make the test level more focused and rigorous where detection is weak; add test design for the defect types that escaped [TA-5.3.1] |
| Contain | Monitoring, staged release, faster feedback so that a defect is removed in the phase where it was introduced [TM-2.3.1] |

### Evaluating options
| Criterion | Question |
|---|---|
| Cause fit | Does the action remove or weaken the verified root cause? |
| Share addressed | How many defects, and of what severity, does the cause explain (from the Pareto or classification counts)? |
| Cost and time | Effort to introduce; time until effect |
| Risk and side effects | What could go wrong; who is affected |
| Measurability | Which metric will show the effect (see the measurement plan) |

Recommend a selected set with reasons, and list rejected options with the reason [CTEL-ITP LO-4.2.6]. Each action needs an owner role, a due point and a metric. Avoid actions of the form "be more careful" or "test more": they are not tied to a cause and cannot be verified (practice note).
