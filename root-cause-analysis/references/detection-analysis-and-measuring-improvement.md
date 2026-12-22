# Detection analysis and measuring improvement

Read section 1 at step 3 and section 2 at step 7. Citations in brackets name the syllabus section a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

## 1. Analysing test results and defect data

Goal: find where detection is weak and where defects originate, so that test analysis, test design and the development process can be improved [TA-5.3.1, TM-2.3.6].

### Defect detection percentage (DDP)
- DDP of a test level = defects detected by that level ÷ (defects detected by it + defects that escaped it and were found later) × 100%. Escaped defects include those found in later levels and in production [TA-5.3.1].
- Split DDP by severity: the priority of reducing escaped defects usually depends on their severity [TA-5.3.1].
- A low DDP means detection is ineffective. Analyse the reasons and propose measures that make the test level more focused and rigorous [TA-5.3.1].
- Practice notes: fix the observation window (for example "up to three months after release"), since escapes keep arriving; compare like with like (same product area and release size); report counts beside the percentage.

Illustration (illustrative numbers): system testing found 40 defects; 10 more escaped to acceptance testing and production. DDP = 40 ÷ 50 = 80%. Split by severity: high severity 5 found, 3 escaped, DDP 62.5%; low severity 35 found, 7 escaped, DDP 83%. The weak spot is high severity.

### Phase containment (practice note on the formula)
- The cost of quality is lowest when each defect is removed in the same phase that introduced it [TM-2.3.1].
- Phase containment effectiveness of a phase = defects found in the phase that introduced them ÷ all defects introduced in that phase.
- A matrix with phase introduced as rows and phase detected as columns shows where defects leak. Defects far below the diagonal (found much later) cost the most.

### Defect arrival patterns [TA-5.3.1]
- Compare the number or density of defects found in successive periods (iterations, weeks) with a theoretical pattern, such as the Rayleigh model.
- If detection stays constant and low when the pattern says it should rise, the tests may be too weak to find more defects [TA-5.3.1].
- Practice note: an early drop to few defects can also mean testing stopped, not that quality is good; check test execution volumes first.

### Other analyses
| Analysis | What to look at | Source |
|---|---|---|
| Structural coverage analysis | How much of the code or model the tests exercised, especially in areas where defects escaped | [TA-5.3.1] |
| Defect clusters | Defect location data per component to see risk concentrations and candidates for refactoring | [TM-2.3.6] |
| Phase where most defects are introduced | Targets defect prevention | [TM-2.3.6] |
| Re-opened defects | Quality of the fixes | [TM-2.3.6] |
| Duplicate and rejected defects | Quality of defect reports and of the tests that produced them | [TM-2.3.6] |
| Test-to-defect relation | Several tests can detect the same defect and one test several defects; resolve through debugging results before counting; a critical test may fail on a cosmetic defect | [TA-5.3.1] |

## 2. Measuring the effect of actions

### Goal-Question-Metric (GQM) [CTEL-ITP LO-4.3.1, CTEL-ITP LO-4.3.2, CTEL-ITP LO-4.3.3]
GQM works top down: start from a goal, ask the questions that show whether the goal is reached, then define the metrics that answer those questions. Metrics not tied to a question are not collected (practice note).

Procedure:
1. State the improvement goal in terms of purpose, issue, object and viewpoint (practice note).
2. Write 3 to 5 questions whose answers show progress.
3. For each question define metrics: name, formula, unit, source, who collects, how often.
4. Set the baseline from existing data and a target with a date.
5. Review the set: can each metric be collected reliably, and could any be gamed?

Example (illustrative):

| Goal | Question | Metric | Baseline | Target |
|---|---|---|---|---|
| Reduce escaped high-severity input-validation defects | How many escape to acceptance testing or production? | Escaped input-validation defects of high severity per release | 6 | 2 within two releases |
| | Are they caught earlier now? | Share of input-validation defects found in review or component testing | 20% | 50% |
| | Is system testing detecting more of them? | DDP for system testing, high severity | 62% | 80% |
| | Did the checklist change get used? | Reviews using the updated checklist ÷ reviews held | 0% | 90% |

### Categories of metrics and indicators [CTEL-ITP LO-4.4.1, CTEL-ITP LO-4.4.2]
| Category | Examples (practice note) | Use |
|---|---|---|
| Product quality | Escaped defects, defect density by component | Result of the improvement |
| Test effectiveness | DDP per level and severity, coverage | Whether detection improved |
| Process | Phase containment, re-open rate, duplicate and rejected rate | Whether prevention and report quality improved |
| Efficiency | Effort per defect found, time to fix | Cost side of the action |
| Adoption | Share of work using the new practice | Leading indicator, shows early whether the action is applied |

Combine a lagging metric (escaped defects) with a leading indicator (adoption) so that a trend appears before the results do. Choose indicators that fit the improvement situation and the audience [CTEL-ITP LO-4.4.2].

### Data collection [CTEL-ITP LO-4.3.4]
Steps (practice note): define the data and procedure; train those who record; collect; validate for completeness and consistency; store. Challenges: inconsistent classification, extra effort for the people recording, missing or late data, metrics changing meaning between periods, privacy of people-related data (collect process data, not individual performance).

### Interpretation [CTEL-ITP LO-4.3.5]
Compare against baseline and target; read the numbers together with their context, and answer each GQM question in words; decide whether the goal is reached, partly reached or not. Cautions (practice note):
- Small counts fluctuate; do not conclude from one period.
- A release with a different size or risk is not comparable without normalising.
- A better reporting culture raises counts before it lowers them.
- Results lag the action: set the window long enough.
- Several changes at once cannot be separated; record what else changed.
