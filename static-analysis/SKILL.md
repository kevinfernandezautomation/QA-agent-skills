---
name: static-analysis
description: Finds defects in source code, pseudo-code and architecture designs with ISTQB static and dynamic analysis. Performs control flow analysis and cyclomatic complexity measurement, data flow analysis for variable lifecycle anomalies, maintainability analysis (duplication, coupling, cohesion), code and architecture review against checklists, and dynamic analysis for memory leaks, wild pointers and performance bottlenecks. Triages tool findings into confirmed defects, false positives and accepted risks, rates them by risk and reports them with recommended actions. Use when asked to "run static analysis", "review this code", "check for unreachable code", "calculate cyclomatic complexity", "find data flow anomalies", "is this code maintainable", "look for memory leaks", "triage these analyzer warnings" or "review this architecture".
metadata:
  title: "Static & Dynamic Analysis"
  activity: "Reviews & defects"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CTAL-TTA v4.0"
  glossary: "ISTQB Glossary terminology"
  summary: "Finds code and design defects with static and dynamic analysis, then triages the findings and reports them with risk."
---
# Static & Dynamic Analysis

Find defects and maintainability problems in code and designs by analysing them, without executing them (static analysis) or while they execute (dynamic analysis), then triage the findings and report them with risk. Static analysis examines control flow, data flow and structure, usually with a tool; dynamic analysis finds failures whose symptoms only show when the code runs, such as memory leaks [TTA 3.1].

Citations in brackets name the learning objective or syllabus section a statement is based on, for example [TTA-3.2.1] or [CTAL-TTA 5.2.2]. Statements marked "(practice note)" are practical guidance added beyond the syllabi.

## When to use

- A user supplies source code, pseudo-code or an architecture design and asks for a technical review, a defect hunt or a maintainability assessment.
- Analyzer, linter or compiler output must be interpreted and triaged.
- A user asks for cyclomatic complexity, unreachable code, uncalled functions, variables used before definition, duplicated code or coupling and cohesion indicators.
- Intermittent failures, growing memory use, resource leaks, corrupted pointers or performance bottlenecks need a dynamic analysis approach.
- A risk-based reason exists to examine code structure before or alongside dynamic testing.

## When not to use

- Designing test cases from the code structure to reach a coverage level → **white-box-testing**.
- Organising a formal review or inspection of any work product with roles, a meeting and exit criteria → **work-product-review**.
- Reviewing requirements or user stories to find their defects → **test-analysis**.
- Turning a confirmed finding into a complete defect report → **defect-reporting**.
- Planning and executing load, stress or endurance tests → **performance-testing**; use this skill only for profiler-based analysis of an existing build.

## Inputs

Required: the object to analyse (source files, pseudo-code, a design document or a running build).

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Language, runtime and build environment | Steps 1, 6 | Infer from the files; list the inference |
| Coding standard and thresholds (complexity, size, duplication) | Steps 2, 4, 5 | Use general good practice and mark thresholds as provisional |
| Tool output (analyzer reports, profiler traces, leak reports) | Steps 2–7 | Analyse manually; label results "manual, not tool-confirmed" |
| Ability to run tools or the code | Steps 2, 6 | Design only: write the dynamic analysis plan and mark it "planned, not executed" |
| Risk information (criticality of the code, security or safety relevance) | Step 7 | Assume medium; assume high for code that handles money, personal data, security or safety functions |
| Existing review checklist | Step 5 | Use `references/code-and-architecture-review-checklists.md` |
| Time available for preparation | Step 1 | Review a prioritised subset and list what was not examined |

Never stall on missing information. Record an assumption (A-n) with its impact and continue; raise a question (Q-n) only where the answer could change a finding's status or risk rating.

## Workflow

### 1. Set the goal, scope and preparation

- State the analysis goal, the objects in scope (U-1, U-2, …: files, modules, a design) and what is excluded.
- Prepare before analysing: understand what the object is meant to do, what neighbouring components it interacts with, and which checklist and standard apply. Reviewing without preparation turns into editing, not review [TTA-5.1.1, CTAL-TTA 5.1].
- Decide the split between static and dynamic analysis: static analysis finds anomalies without running the code, dynamic analysis finds failures visible only at run time [TTA 3.1, TTA-3.3.1].
- Check whether the code can be run and which tools are available; choose manual or tool-supported analysis for each later step.

### 2. Control flow analysis and complexity

Read `references/control-and-data-flow-analysis.md` section 1.

- Build the control flow graph of each unit and look for anomalies: loops with several entry points or no termination, ambiguous call targets, wrong sequencing of operations, unreachable code, uncalled functions [TTA-3.2.1].
- Measure cyclomatic complexity per unit: edges − nodes + 2 × connected components [TTA-3.2.1]. Show the counts. Compare with the project threshold and list the units above it.

### 3. Data flow analysis

Read `references/control-and-data-flow-analysis.md` section 2.

- Follow every variable along the control flow paths through its life: declared, defined, used, destroyed. Anomalies are actions in a wrong order, for example use before definition, or definition overwritten without use [TTA-3.2.2].
- Record each anomaly with the path on which it occurs and whether the path is feasible. Tools cannot always decide path feasibility, and arrays, records and dynamically allocated data are hard for them [TTA 3.2.2]; mark such findings "needs confirmation".

### 4. Maintainability analysis

- Look for repeated code that is a candidate for a shared component, noting where call overhead matters, as in real-time systems [TTA-3.2.3].
- Judge modularity with coupling (how much components rely on each other at run time; lower is better) and cohesion (how self-contained and single-purpose a component is; higher is better) [TTA 3.2.3]. In object-oriented code look for derived classes with too much or too little visibility into parent classes [TTA 3.2.3].
- Poorly written, uncommented and unstructured code costs more effort to analyse and change and is likely to receive new defects when modified [TTA 3.2.3]. State the maintainability risk and a concrete improvement per finding, such as extract, merge, split, rename, remove dead code.
- The same analysis applies to architecture and web sites [TTA 3.2.3]; apply it to the design level as far as the input allows.

### 5. Review code and design against a checklist

Read `references/code-and-architecture-review-checklists.md`.

- Apply the checklist to the code or pseudo-code, one category at a time, and answer each item yes, no or not applicable with a location [TTA-5.2.2]. Checklists are not exhaustive: also report anomalies they do not list.
- For an architectural design, apply the architecture checklist and note which quality characteristics and interfaces are affected [TTA-5.2.1].
- Check consistency with other work products and neighbouring components, not only the object itself [CTAL-TTA 5.1].

### 6. Dynamic analysis

Read `references/dynamic-analysis-and-triage.md` section 1.

- Define the objective first: prevent failures by finding leaks and wild pointers, analyse failures that are hard to reproduce, evaluate network behaviour, or locate performance bottlenecks with a profiler [TTA-3.3.1].
- Determine when to start and stop the analysis and what indicators to watch (for example a steady growth in memory use), then analyse the results [TTA-3.3.1]. Start early; these failures are among the most expensive to find and fix [TTA 3.3.1].
- If you can run the code, execute it under the monitoring tool and record the scenario, the duration and the observations. If you cannot, write the plan and mark every result "planned, not executed".

### 7. Triage and rate the findings

Read `references/dynamic-analysis-and-triage.md` section 2.

- Give every finding an ID and a status: confirmed, suspected (needs confirmation), false positive (with the reason), accepted risk, or duplicate.
- Rate each confirmed or suspected finding by risk: likelihood that it causes a failure, impact of that failure, and how well testing would detect it (practice note). Use a risk rating that the project already uses where one exists.
- Group findings by root pattern (the same duplicated block, the same missing check) so that one fix and one report can cover them (practice note).

### 8. Report and hand off

- List findings in priority order with evidence (location, path, tool message), risk and recommended action.
- State test implications: complex or defect-dense units that deserve stronger coverage (**white-box-testing**), dynamic tests to add, and findings that need the author's answer.
- Send confirmed findings that must be tracked to **defect-reporting**. Say what was not analysed and why.

## Output format

```markdown
# Static and dynamic analysis — <object>

## Summary
- Scope: <units analysed>; method: tool-supported | manual; dynamic analysis: executed | planned, not executed
- Findings: <n> total — <n> confirmed, <n> suspected, <n> false positive, <n> accepted risk
- Highest risks: <top three, one line each>
- Complexity: <n> units above the threshold <value> (<provisional | project>)
- Status: draft; findings marked suspected need confirmation by the author

## 1. Scope and method
<units, exclusions, standards, tools, thresholds, preparation done>

## 2. Findings
| ID | Type | Location | Description and evidence | Status | Risk | Recommended action |
|---|---|---|---|---|---|---|
| F-1 | control flow, data flow, maintainability, checklist, dynamic | file:line | ... | confirmed, suspected, false positive, accepted | high, medium, low | ... |

## 3. Metrics
| Unit | Edges | Nodes | Components | Cyclomatic complexity | Duplication | Remarks |
|---|---|---|---|---|---|---|

## 4. Dynamic analysis
<objective, scenario, start and stop, indicators, results; or the plan and "not executed">

## 5. Checklist results
<category by category: items answered no or not applicable with reason>

## 6. Test implications
<units that need stronger coverage, tests to add, hand-offs>

## Assumptions & open questions
- **A-1**: <assumption>. Why: <gap>. Affects: F-... Blocking: no
- **Q-1** (confirms A-1): <question>. Affects: F-... Blocking: yes | no
```

## Quality checks before you finish

- [ ] Every finding has a location, evidence, a status and a recommended action; no finding is a bare tool message.
- [ ] Complexity values show edges, nodes and components, and the threshold is named as project or provisional.
- [ ] Data flow findings state the path and whether it is feasible; unconfirmed ones are marked.
- [ ] False positives carry a reason; nothing is deleted silently.
- [ ] Risk ratings are given for confirmed and suspected findings and rest on likelihood and impact.
- [ ] Checklist items answered no have a location; items that do not apply are marked, not skipped.
- [ ] Dynamic analysis has an objective, start and stop criteria and indicators; results are labelled executed or planned.
- [ ] The summary states what was not analysed.
- [ ] After the title, the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Scope and preparation | CTAL-TTA 3.1, 5.1 | TTA-5.1.1 |
| 2 Control flow analysis, complexity | CTAL-TTA 3.2.1 | TTA-3.2.1 |
| 3 Data flow analysis | CTAL-TTA 3.2.2 | TTA-3.2.2 |
| 4 Maintainability | CTAL-TTA 3.2.3 | TTA-3.2.3 |
| 5 Architecture and code review against checklists | CTAL-TTA 5.2, 5.2.2 | TTA-5.2.1, TTA-5.2.2 |
| 6 Dynamic analysis | CTAL-TTA 3.3.1–3.3.4 | TTA-3.3.1 |
| 7–8 Triage, risk, reporting | CTAL-TTA 3.2.2, 5.1 | TTA-3.2.2, TTA-5.1.1 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **white-box-testing**: use it to derive tests for complex units and for paths that analysis flagged as unreachable or doubtful.
- **work-product-review**: use it when the code or design needs a planned review with roles, a meeting and exit criteria.
- **defect-reporting**: use it to turn confirmed findings into tracked defect reports.
- **risk-based-testing**: supplies the risk levels used to rate findings and set analysis depth.
- **performance-testing**: use it for load-based performance tests; this skill only covers profiler-style analysis.

## References

| File | Read when |
|---|---|
| references/control-and-data-flow-analysis.md | Steps 2–3: building the control flow graph, computing complexity, finding control flow and data flow anomalies, with worked examples. |
| references/code-and-architecture-review-checklists.md | Step 5: checklist categories for code or pseudo-code and a starter list for architecture designs. |
| references/dynamic-analysis-and-triage.md | Steps 6–7: dynamic analysis objectives, leak, pointer and profiling procedures, and the triage and risk rating of findings. |
