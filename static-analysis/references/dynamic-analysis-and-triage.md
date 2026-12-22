# Dynamic analysis, triage and risk rating

Read section 1 at step 6 and section 2 at step 7. Citations in brackets name the syllabus section a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

## 1. Dynamic analysis

Dynamic analysis detects failures whose symptoms are only visible while the code executes. Static analysis may find code that allocates memory and never frees it, but the leak itself is obvious only at run time [TTA 3.3.1]. It may use tools or a person watching indicators such as a fast rise in memory use [TTA 3.1]. It can be done at any test level and needs technical and system skills to specify objectives, decide when to start and stop, and analyse the results [TTA-3.3.1].

### Objective
Pick one or more [TTA-3.3.1]:
- prevent failures by detecting memory leaks and wild pointers;
- analyse failures that cannot easily be reproduced;
- evaluate network behaviour;
- improve performance with a code profiler, using what it shows about run-time behaviour.

Start early: failures of this kind can degrade performance gradually or crash the system and are often the most expensive to find and correct [TTA 3.3.1].

### Plan template (use it also when you cannot execute)
```text
Objective:        <which failure type, which component>
Scenario:         <workload or use case run during the analysis, with duration>
Instrumentation:  <tool or manual observation; what is monitored>
Start / stop:     <when monitoring begins and ends; the stop criterion>
Indicators:       <what counts as a symptom: growth trend, invalid access report, call counts>
Baseline:         <value without the suspected problem, if known>
Result:           <executed observations | "planned, not executed">
```

### Memory leaks [TTA 3.3.2]
- A leak is memory that a program allocated and did not release, so it is no longer available. Problems appear after some time, once enough memory has leaked [TTA 3.3.2].
- Procedure (practice note): run a repeatable scenario several times in the same process; record memory in use after each round; a steady rise that does not level off is a leak candidate; use the tool's allocation report to find the allocation site; confirm by fixing or by checking the release path.
- Environments with automatic memory reclamation make leaks harder to isolate, because the cause may be objects that stay referenced [TTA 3.3.2].
- Static review cross-check: every allocation in the checklist has a release on every path.

### Wild pointers (practice note on details)
- A wild pointer refers to an object that was released, was never allocated, or lies outside the intended memory. Effects range from wrong data to corruption of other areas and crashes, and are often intermittent [TTA 3.3.1].
- Procedure: run the scenarios under a tool that checks memory accesses; list each invalid access with the access site and the allocation or release site; look for the code path that leaves the pointer in use after release.

### Performance efficiency analysis [TTA 3.3.4]
- Profilers show where time and resources go and how often components are called; the developer can use the numbers to tune the system [TTA 3.3.4].
- Procedure (practice note): record call counts and time per component for a defined scenario; rank by share of total; report the top bottlenecks with the evidence and note that the profiler itself can alter timing.

## 2. Triage and risk rating

### Statuses
| Status | Meaning | Required evidence |
|---|---|---|
| Confirmed | The anomaly exists and the path or run is feasible | Location, path or reproducing scenario, tool message |
| Suspected | Plausible, not yet shown feasible | What would confirm it, and who can answer |
| False positive | The tool or reader was wrong | The reason: unreachable path, guarded elsewhere, tool limitation |
| Accepted risk | Real but deliberately left | Who accepted, on what basis, until when |
| Duplicate | Same cause as another finding | The ID it duplicates |

Tools report potential anomalies that cannot occur in practice, since they cannot always decide whether a path is feasible [TTA 3.2.2]. Treat every unconfirmed tool finding as suspected, not as a defect.

### Risk rating (practice note)
Rate each confirmed or suspected finding on three questions and combine them with the project's rating scheme:
1. Likelihood: how likely is the anomaly to lead to a failure (feasible path, frequent path, uncontrolled input)?
2. Impact: what happens when it fails (data loss, security exposure, safety effect, availability, cosmetic)?
3. Detectability by testing: would dynamic tests find it before release? Low detectability raises the priority of fixing or analysing it.

| Likelihood and impact | High impact | Low impact |
|---|---|---|
| High likelihood | High | Medium |
| Low likelihood | Medium | Low |

Raise the rating by one level for code in security-, safety- or money-handling areas and for leak or pointer findings in long-running processes. Lower it for code that is unreachable in production configurations; say why.

### Grouping and reporting
- Merge findings with the same root pattern into one item with a list of locations.
- Order by rating, then by fix cost.
- Findings that need a decision from the author go in the open questions with the finding ID.
- Only confirmed findings go to **defect-reporting** as defects; suspected findings go with the question that would confirm them.
