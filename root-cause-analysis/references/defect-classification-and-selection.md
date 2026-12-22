# Defect classification and selecting defects

Read sections 1–2 at step 2 and section 3 at step 4. Citations in brackets name the syllabus section a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

## 1. Why classify first

Each defect carries information about the development process and the system under test. Classification extracts that information and turns it into a process measurement, which shows the kinds of errors being made and bridges the gap between defect statistics and qualitative root cause analysis [TA-5.3.2]. Preparing preventive actions for every single defect would be slow and inefficient, so classify the defects and perform the analysis on the types that occur [TA-5.3.2].

For classification to support analysis, apply it uniformly across the whole lifecycle, from early testing to production. Helping the organisation standardise its classification improves communication about defects and eases root cause analysis [TA-5.3.2].

## 2. Schemes and attributes

### Schemes named in the syllabi [TA-5.3.2, CTEL-ITP LO-4.2.3]
| Scheme | What it gives |
|---|---|
| Orthogonal defect classification | Mutually exclusive attributes per defect, some recorded when the defect is reported and some when it is fixed |
| IEEE 1044 | A standard core set of attributes for classifying failures and defects; standard anomaly classification lets causes be counted and compared |
| Severity-based classification | Defects grouped by severity, for example critical, major, minor, trivial |
| Defect taxonomy models | Published or in-house category trees for defect types |
| Quality models | Defects mapped to quality characteristics, for example ISO/IEC 25010 or the FURPS model |

Use the organisation's scheme when one exists. Do not recreate a published scheme's value lists from memory; name the scheme and version and ask for the list. If none is available, use the default set below (practice note).

### Default attribute set (practice note: value lists)
The information groups follow what defect management should gather [TM-2.3.5]. Mark each value observed, proposed or assumed (A-n).

| Attribute | Example values |
|---|---|
| Location | Component, interface or work product section |
| Work product containing the defect | Requirement, design or model, code, configuration, data, documentation, test work product |
| Defect type | Logic or calculation; input validation; data handling; interface or integration; state or sequence; timing or concurrency; resource use; error handling; security control; user interaction; configuration; documentation |
| Phase introduced | The activity in which the defect entered: requirements, design, implementation, integration, deployment, test work products |
| Phase or test level detected | Review, static analysis, component, integration, system, acceptance testing, production |
| Severity | The organisation's scale |
| Quality characteristic | From the quality model in use |
| Trigger (what exposed it) | Test technique, review type, user action, monitoring |
| Fix information | Change size, location of the fix, whether the defect was re-opened |

### Classification rules (practice note)
1. Classify the defect, not the failure: the defect is the flaw in the work product, the failure is what was observed.
2. Use one value per attribute; if two values fit, write the rule that decides, and apply it to every defect.
3. Phase introduced is a hypothesis unless the fix or the change history shows it; mark it so.
4. Keep an "unknown" value and count it; a high share of unknown values is a finding about data quality.
5. Classify a sample twice, ideally by two people or two passes, and compare; disagreement signals unclear category definitions.
6. Do not change the scheme in the middle of an analysis; if you must, reclassify everything.

## 3. Selecting defects for causal analysis [CTEL-ITP LO-4.2.7]

When there are many defects, select with one or a combination of these approaches [CTEL-ITP 4.2.4]:

| Approach | How to apply it |
|---|---|
| Pareto analysis | Count defects per category and sort in descending order. Analyse the defects in the few largest categories; a small share of the defects is taken as representative of all |
| Statistical outliers | Compute a metric per unit (defects per module, per iteration, per size) and flag values far from the average, for example beyond three standard deviations |
| Project retrospectives | Take the defects the team names as having gone wrong or well recently |
| Severity categories | Take all defects above a chosen severity |

Combine them on purpose, for example severity to define the pool and Pareto to choose categories inside it. Choose a number and severity of defects that keeps the return on the time invested high [CTEL-ITP 4.2.2].

### Pareto worked example (illustrative numbers)
| Category | Defects | Share | Cumulative |
|---|---|---|---|
| Input validation | 40 | 40% | 40% |
| State handling | 25 | 25% | 65% |
| Interface mismatch | 15 | 15% | 80% |
| Error handling | 10 | 10% | 90% |
| Other (two categories) | 10 | 10% | 100% |

The first three categories cover 80% of the defects, so analyse them. Check that the three are also not trivial in severity; a high count of cosmetic defects is a poor target (practice note).

### Outlier worked example (practice note)
Per-module defect counts: mean 6, standard deviation 3, so the three-sigma limit is 15. A module with 21 defects is an outlier and is analysed on its own. With fewer than about ten units the rule rarely triggers; fall back to ranking and Pareto.

### Selection record
```text
Pool:           <defects considered, source, period>
Rule(s):        <approach and thresholds>
Selected:       <IDs or categories, count, share of pool>
Left out:       <what and why>
Expected gain:  <share of total defects or of high-severity defects covered>
```
