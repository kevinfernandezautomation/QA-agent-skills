# Usability review and heuristic evaluation

Use at Steps 3 to 6 of the usability-testing workflow when the method is a review. Sources: CT-UT 4.1 to 4.2.3 and 5.5. Items marked "(practice note)" go beyond the syllabus.

## 1. What a usability review is [CT-UT 4.1, UTFL-4.1.1]

A usability review rests on the judgment of one or several reviewers who inspect or try out the product, looking for potential usability problems and departures from established criteria. Reviewers can be usability experts, other usability professionals, subject matter experts, designers, acceptance testers, customer representatives or potential users. The basis can be usability requirements, applicable user interface guidelines, usability standards, or experience of problems users met earlier. A review works better when the interface can be seen: use screenshots or a prototype rather than prose.

## 2. Six steps [CT-UT 4.1.1]

| Step | Do |
|---|---|
| 1 Prepare | Set goals with stakeholders; select the method (informal, expert, heuristic evaluation); select the reviewers |
| 2 Present (optional) | The author may show the product to supply information only; avoid biasing the reviewers before they judge it |
| 3 Evaluate alone | Each reviewer starts from: who uses it, why, with what goals, and what the users' viewpoint is (for instance domain aspects over technical ones); then uses the product with these in mind and writes findings down |
| 4 Reach consensus | If several reviewers took part, they meet and agree on positive and negative aspects. This removes findings peculiar to one reviewer; only consensus findings enter the report |
| 5 Present | Reviewers present the majority-supported findings to the author and interested stakeholders (may be combined with step 4) |
| 6 Report | One reviewer writes the report; its contents resemble those of a usability test report |

Consensus is the quality gate. A single-reviewer review (including an AI-produced one) has no consensus: label its findings "unconfirmed" and recommend confirmation by a second reviewer or by user testing (practice note).

## 3. Types of review [UTFL-4.2.1, CT-UT 4.2]

| Type | Who | Basis | Notes |
|---|---|---|---|
| Informal usability review | Anyone; some usability or domain experience helps | Opinion, personal experience, common sense | A usability professional with one or two years of experience can give a valuable review |
| Expert usability review | Recognised experts in usability or the subject matter | Extensive experience, mainly from usability tests; introspection while doing the tasks | Often combined with heuristic evaluation: start with the expert review, then go back through the heuristics to reduce the chance of missing something |
| Heuristic evaluation | Preferably experts | A small list of recognised heuristics | The heuristics drive the evaluation |

## 4. Heuristic evaluation [CT-UT 4.2.3, UTFL-4.2.2]

A heuristic is a generally recognised rule of thumb that helps to achieve usability. Criteria for a set: generally recognised as valuable, and comprehensible to every reviewer. Sets usually hold about ten. The syllabus presents one widely recognised set of ten; this file lists its headings with check questions written for this skill (practice note on the questions).

| # | Heuristic | Check questions |
|---|---|---|
| 1 | Visibility of system status | After each action, does the user see what is going on, in reasonable time? Are progress, saving and errors acknowledged? |
| 2 | Match between the system and the real world | Are words, concepts and order familiar to the user rather than technical? Do conventions of the real world apply? |
| 3 | User control and freedom | Can users leave an unwanted state easily? Are undo and redo supported? |
| 4 | Consistency and standards | Does the same wording or action always mean the same? Are platform conventions followed? |
| 5 | Error prevention | Does the design avoid error-prone situations or ask for confirmation before commitment? |
| 6 | Recognition rather than recall | Are objects, actions and options visible so users need not remember information between screens? Is help reachable where needed? |
| 7 | Flexibility and efficiency of use | Are there accelerators for experts that novices do not need? Can frequent actions be tailored? |
| 8 | Aesthetic and minimalist design | Is irrelevant or rarely needed information kept out of dialogues, so the relevant stays visible? |
| 9 | Help users recognise, diagnose and recover from errors | Are messages in plain language, precise about the problem, and constructive about the solution? |
| 10 | Help and documentation | Is help searchable, task-focused, concrete in steps and brief? Is it needed less than it exists? |

### Rules for correct use

- Reviewers must understand the heuristics before starting, and must not make up their own set, which may not be recognised or comprehensible.
- Let the heuristics drive the evaluation. Do not find problems by intuition first and attach a heuristic afterwards. Report as heuristic evaluation findings only those directly attributable to a heuristic. Findings without a heuristic may be valuable, especially from an expert, but they belong to an informal or expert review.
- Risks: a short list cannot represent complex usability issues; heuristics ignore the context of use; incorrect use is easy.

## 5. Other risks of reviews [CT-UT 4.1.2]

| Risk | Counter-measure |
|---|---|
| Opinion clashes without data | Tie each finding to a heuristic, requirement, guideline or observed evidence |
| No candid discussion among reviewers, so one reviewer's wrong finding is accepted | Hold the consensus meeting; accept good single-reviewer findings and reject doubtful ones |
| Reviewers unfamiliar with the product and its constraints | Brief them on users, tasks and constraints |
| Reviewers not respected by their peers, so good findings are dismissed | Choose credible reviewers; present evidence |
| Focus on minor interface-guideline and graphic details | Review key tasks first for effectiveness and efficiency problems |

## 6. Recording a finding

Use one record per finding (practice note on the field names; the classification and severity values come from CT-UT 5.6.2):

| Field | Content |
|---|---|
| ID | F-n |
| Where | Screen, step or task |
| Basis | Heuristic number, guideline, requirement or observation |
| Description | What happens and why it hinders effectiveness, efficiency or satisfaction; give at least two examples for a general statement |
| Classification | Usability problem, positive finding, good idea, functional problem (defect) |
| Severity | Minor, major, critical, catastrophic (usability problems only) |
| Frequency, impact, persistence | How often; how badly it hurts; how fast users learn to avoid it |
| Recommendation | Suggested improvement (optional) |
| Confidence | Consensus of n reviewers, observed with n users, or single-reviewer (unconfirmed) |

## 7. Applying a heuristic evaluation to a design or code-level artefact (practice note)

- With only a specification or prototype, evaluate the dialogue flow, labels, messages and states described; say that real rendering and behaviour were not seen.
- With source or markup only, checks on feedback, labels, error messages, confirmation steps and help text are possible; layout, readability and timing are not.
- Walk the top tasks end to end and note the heuristic that each step satisfies or breaks, including empty, error and loading states.
