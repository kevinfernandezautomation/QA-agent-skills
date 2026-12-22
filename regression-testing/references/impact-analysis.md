# Impact analysis for a change

Read at Steps 1, 2 and 4 of the workflow. Citations: [FL-2.2.3] confirmation and regression testing, [FL-2.3.1] maintenance testing and its triggers, [TA-1.2.1] test analysis. Statements marked "(practice note)" go beyond the syllabi.

## 1. Purpose

Impact analysis shows which parts of the software could be affected by a change [FL-2.2.3]. It can be done before the change is made, to help decide whether the change should be made at all, based on the possible consequences in other areas of the system [FL-2.3.1]. In incremental and iterative development it sets the scope of regression testing [TA-1.2.1].

## 2. Classify the change

| Trigger | Typical examples | What the test scope must add |
|---|---|---|
| Modification: planned enhancement (release-based) | New feature, changed rule, changed screen or interface | Tests of the new behaviour, plus regression of what it touches |
| Modification: corrective change or hot fix | Defect fix, emergency patch | Confirmation tests, plus regression of the fixed area; a hot fix has little time, so select carefully |
| Upgrade or migration of the operational environment | New platform, operating system, database, browser or library version | Tests of the changed software in the new environment, and data conversion tests where data is moved from another application |
| Retirement of the system | Decommissioning | Tests of data migration and archiving, and of the systems that depended on the retired one |

The maintenance category (corrective, adaptive to environment changes, or improving performance or maintainability) and the planned or unplanned nature of the release are recorded with the trigger [FL-2.3.1].

The scope of maintenance testing depends on three things; write down each one [FL-2.3.1]:
1. The degree of risk of the change.
2. The size of the existing system.
3. The size of the change.

## 3. Dimensions to follow from the change (practice note)

Walk through each dimension for every changed item. The syllabus says adverse consequences can reach the same component, other components of the system, or other connected systems, and can also relate to the environment [FL-2.2.3]; the list below makes that concrete.

| Dimension | Questions |
|---|---|
| Same component | Which other functions, classes, screens or rules in the same component use the changed item? Which shared helpers or constants changed? |
| Other components | Which callers and callees use the changed interface, data structure, message or database object? Which other features reuse the changed library or component? |
| Data | Does the change alter a data format, a stored value, a default, a migration, a calculation or a retention rule? Which reports, exports and downstream consumers read that data? |
| Interfaces and connected systems | Did a contract change (fields, types, order, error behaviour, timing)? Which external systems send or receive the affected messages? |
| Configuration | Which settings, feature flags, permissions or locale options interact with the change? |
| Environment | Did the platform, runtime, library, device, browser or infrastructure change? Which tests depend on the environment, test data or test tools? |
| Business rules and user flows | Which journeys pass through the changed rule? Which regulations or contracts refer to it? |
| Non-functional | Could the change affect performance, security, usability, reliability or compatibility of areas near it? |

## 4. Sources of dependency information (practice note)

Use whatever is available, and state which was used:
- The change record, diff or release notes; the defect fix list.
- Traceability between requirements, test conditions and tests (a trace from the changed requirement leads to its tests, and from shared requirements to neighbours).
- Design documents, interface contracts, data models, call and dependency graphs, build dependencies.
- The change and defect history of the area: modules that changed together before, or that produced regressions before.
- Knowledge of developers and operators; ask for it when it is the only source.

If the dependency information is not available, widen the possible impact (treat shared data and interfaces as affected) and mark the confidence as "possible".

## 5. Impact record

| ID | Impacted item | Link to the change | Kind of link | Confidence | Risk level | Source |
|---|---|---|---|---|---|---|
| IMP-1 | Invoice total calculation | Uses the changed rounding function | code | certain | high | dependency list |
| IMP-2 | Monthly report | Reads the changed field | data | probable | medium | data model |
| IMP-3 | Mobile client | May rely on old field order | interface | possible | medium | no contract found |

Confidence values (practice note):
- certain: the item calls, uses or contains the changed element, shown by a source.
- probable: a plausible link, supported by design knowledge or history, not shown directly.
- possible: a link cannot be excluded because information is missing.

The risk level comes from likelihood and impact [FL-5.2.1]. Raise the likelihood for a large or complex change, a change in code with a defect history, or a change made under time pressure; raise the impact for money, safety, security, legal exposure and customer-facing flows (practice note).

## 6. Rules for the result

- Every impacted item feeds a selection decision in Step 5 and, if it is skipped, a line in Step 7.
- An item missing from the list means "not expected to be affected, given the information used". Never write "unaffected" or "no regression risk".
- Re-run the analysis when the change grows, when a fix is added, or when a regression failure reveals a link that was not on the list; treat such a failure as a defect in the impact analysis and record the missing link type (practice note).
