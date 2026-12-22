---
name: gambling-system-testing
description: Plans and designs tests for gambling and wagering systems - casino games on slot machines and video lottery terminals, lotteries, sports wagering and online or mobile gambling. Separates functional tests against the game design from compliance tests against jurisdictional specifications, and covers the win selection process, math testing of pay tables, random number generator results and return to player against the PAR sheet, progressive jackpots, metering, game history, player privacy and geolocation, plus the platform, casino system, protocol, hardware, jackpot controller and online layers. Plans the path through pre-compliance and independent test lab certification. Use when asked to "test a slot game", "gambling test plan", "verify RTP", "RNG testing", "check the PAR sheet", "jurisdiction compliance checklist", "lottery system testing", "online casino testing" or "jackpot controller tests".
metadata:
  title: "Gambling Systems Testing"
  activity: "Industry & platform"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CT-GT v1.0 (2019)"
  glossary: "ISTQB Glossary terminology"
  summary: "Designs functional, math and jurisdictional compliance tests for casino, lottery, sports and online gambling systems."
---
# Gambling Systems Testing

Plan and design the testing of a gambling or wagering product so that two questions are answered separately: does it work as its game design says, and does it satisfy the rules of every jurisdiction where it will run? The skill turns a product description into a map of the ecosystem, a test basis for each question, functional, math and compliance test conditions, tests for the surrounding system layers, and the measures that show how well the certification path is going. It supports testers and does not give legal advice or certify anything.

Citations in square brackets name a learning objective (for example [GTFL-3.2.1]) or a syllabus section (for example [§3.1]). Statements marked "(practice note)" are practical guidance added beyond the syllabus.

## When to use

- A user asks how to test a slot machine game, video lottery terminal game, electronic table game, lottery system, sports wagering system or online or mobile gambling product.
- A functional test plan, a pre-compliance plan or a compliance checklist for a jurisdiction is needed.
- Return to player, pay tables, hit frequency, the PAR sheet or random number generator output must be checked.
- Platform, casino management system, protocol, hardware, progressive jackpot controller or remote system tests must be planned.
- A team wants to track first pass percentage, resubmissions or revocations.

## When not to use

- Video games without real-money outcomes, including loot-box style purchases in a normal game → **game-testing**.
- Detailed test case derivation for a single technique (boundary values for wagers, decision tables for win evaluation) → **test-design**.
- Deep security testing of payment or network components → **security-test-design**; transaction accuracy in money systems in general → **financial-systems-testing**.
- Load and scalability test design → **performance-testing**.
- Interpreting laws or deciding what a jurisdiction requires: use the supplied specifications; legal questions go to the compliance officer or the lab.

## Inputs

Required: a description of the product (game, platform, system or service) and where it will be offered.

| Input | Used in | If missing: record an assumption and continue (practice note) |
|---|---|---|
| Game design documents, rules, help and pay screens | Steps 4, 5 | Derive test conditions from the description, mark expected results "to confirm" |
| PAR sheet, pay tables, reel strips or outcome tables | Step 5 | Make the math conditions parametric and list the sheet as a blocking question |
| Target jurisdictions, their specifications, lab standards, protocol checklists | Steps 2, 6, 7 | Name the jurisdictions as unknown; write conditions with a placeholder "limit per jurisdiction"; never fill a legal value from memory |
| Ecosystem description (machines, controllers, servers, protocols, online channels) | Steps 1, 7, 8 | Draw the usual ecosystem for the product type and mark it assumed |
| Build, logs, simulation output | Steps 4, 5 | Design only |
| Certification history (submissions, results) | Step 9 | Treat all metrics as not yet available |

Execution mode (practice note). If you can run the game, a simulator or scripts on logs, compute RTP, hit frequency and money invariants, report sample sizes and compare with the PAR sheet; label results "observed". If you can only design, produce conditions and expected results from the documents. Never claim a regulatory or lab approval, and never quote a jurisdiction's limits that you were not given.

## Workflow

### 1. Identify the product type and map the ecosystem

- Classify the product: casino table game (electronic version), electronic gaming machine (slot machine or video lottery terminal), random number ticket game, lottery (traditional or instant), race and sports wagering, online or mobile [GTFL-1.2.1, GTFL-1.3.1, GTFL-1.3.2, GTFL-1.3.3, GTFL-1.3.4].
- List the ecosystem components and their interfaces: machine, interface board, site or bank controller, central servers (accounting, management, cashless, player services, progressive), lottery terminals and central management system, online channels [GTFL-2.2.1, GTFL-2.2.2, GTFL-2.2.3, GTFL-2.2.4]. Note where the outcome is produced (in the machine, or by a server using a random number generator or a finite pool).
- Note the key concepts that apply: progressive jackpots, random number generator, win selection process, player privacy and geolocation, regulators [GTFL-1.4.1, GTFL-1.4.2, GTFL-1.4.3, GTFL-1.4.4, GTFL-1.4.5].
- Add the skills checklist that sets this field apart: compliance, math, fun factor, game audio, multiplayer, interoperability through gambling protocols [GTFL-1.1.2].

### 2. Fix the test basis and the certification path

- Create two bases: the game or product specification (functional tests) and the jurisdictional specifications plus lab standards and protocol checklists (compliance tests) [GTFL-3.1.1, GTFL-3.1.3].
- Describe the path: quality assurance, pre-compliance, submission to the independent test lab, certificate, regulator approval, possible withdrawal after a major field issue [GTFL-1.6.2, GTFL-1.6.3, GTFL-2.1.2].
- Record per jurisdiction: specification identifier and version, protocol requirements, submission obligations. Unknown items become open questions.

### 3. Plan test types across the lifecycle

- Map the development phases to test work: concept and design (reviews), alpha (functional, usability, exploratory, regression, math and RTP testing), code complete (black-box and white-box, automation, memory leaks, confirmation and regression), beta build (internal pre-certification against each jurisdiction), release build (lab certification) [GTFL-1.6.1].
- Choose the quality assurance test types and say why: localization, functional, performance, memory leak, installability, portability, system integration, operational, pre-compliance, customer acceptance [GTFL-2.1.1].
- Make clear that certification costs and delays make a thorough quality assurance and pre-compliance cycle worthwhile.

### 4. Design the functional tests for game rules and play

- For each functional area derive test conditions from the game specification: setup and configuration, functionality and play, math, memory, lockups and tilts, attract mode, help and rules screens, audit mode, graphics and messages, artwork, bonus features, player interface, money in and out, game history, audio, fun factor [GTFL-3.1.1].
- Add a condition per step of the win selection process (start, random number, scaling, mapping, evaluation, award, display, payment, end), and for interruption between steps [GTFL-1.4.3].
- Target the defect areas where gambling software typically fails: rules not followed, audio or graphics out of step, wrong payouts, wrong history, simultaneous button presses, power loss, loopholes for cheating, unmet jurisdictional rules [GTFL-3.1.2].
- Check money invariants after every test: credit meter, accounting, meters and history agree (practice note).
- Where fun cannot be derived from a specification, schedule exploratory play sessions with a rated question list.

### 5. Design the math tests

- Cover pay tables and all permutations, random number generator results and RTP computations; the tester verifies, the mathematician designs [GTFL-3.2.1].
- State the four goals: no pattern over time in the RNG, implementation equals the PAR sheet design, every specification that affects payback is tested, every jurisdictional math specification is tested [GTFL-3.2.1].
- Use the PAR sheet as the oracle. Recompute RTP and hit frequency independently, compare with the implementation, run a sample with a stated size and tolerance, and repeat for each configuration and after each change [GTFL-1.4.2, GTFL-3.2.1]. Procedure and worked illustration: `references/game-functional-math-and-compliance.md`.
- For progressive jackpots add contribution, reset value, maximum-bet eligibility and the linked-type behaviour [GTFL-1.4.1].
- Leave certification of the RNG itself to the lab or regulator; test its correct use [GTFL-1.4.2].

### 6. Design the compliance tests

- Reuse the functional conditions but take expected results from the jurisdictional specification, using standard test plans and compliance checklists that remove subjective judgement [GTFL-3.1.3, GTFL-2.1.2].
- Cover: electronic metering; game history; tokens and residual credits; rules of play and bonus games; machines that offer several games; payout percentage, odds, non-cash awards and the RNG; power cycles; setup and configuration limited to the permitted ones [GTFL-3.1.3, GTFL-2.1.2].
- Run these as pre-compliance tests before submission so that the lab finds as few defects as possible [GTFL-2.1.1].

### 7. Extend the tests to the surrounding layers

- For platform, casino system, protocol, hardware and remote systems write functional and compliance conditions, and add integration tests where components meet [GTFL-3.3.1, GTFL-3.3.2, GTFL-3.3.3, GTFL-3.3.4, GTFL-3.4.1, GTFL-3.4.2, GTFL-3.4.3].
- Protocol: link, clock, meters, peripherals, doors, game status, cashless transfer, memory clears, reboot, power; use protocol simulators and verification tools [GTFL-3.5.1, GTFL-3.5.2, GTFL-3.5.3, GTFL-3.5.4].
- Hardware: functional, compliance and integration conditions, with the defect-prone components and test types of the reference [GTFL-3.6.1, GTFL-3.6.2, GTFL-3.6.3, GTFL-3.6.4, GTFL-3.6.5, GTFL-3.6.6, GTFL-3.6.7].
- Remote systems and jackpot controllers: cashless, progressive, monitoring, control, reporting, backup and recovery; bonus mode and contribution rules [GTFL-3.7.1, GTFL-3.9.1, GTFL-3.9.2]. Details: `references/system-layers-online-and-security.md`.

### 8. Cover online and mobile play, privacy, geolocation and security

- Online gambling: game identity per player, playability and rules, standards, RNG, RTP and history, player administration, payments, disruptions, third-party services, collusion detection, browsers and devices, reports [GTFL-3.10.1, GTFL-3.10.2].
- Select the online test types: functional, exploratory, browser, portability, interoperability, compatibility, network, platform, load, RNG, pre-compliance and compliance, security, payment, scalability, affiliate, reliability [GTFL-3.10.3].
- Privacy and geolocation: authorised access only, encryption in transit, location rules enforced [GTFL-1.4.4].
- Security: confidentiality, data integrity, authenticity, availability, authentic software, physical access control [GTFL-3.8.1].

### 9. Prioritise, set exit criteria and metrics, then write the output

- Rank conditions with the risk of wrong money flow, regulatory failure (revocation, delay) and player harm; math, win selection, metering and cashless transfers rank high by default (practice note).
- Define exit criteria for quality assurance (all compliance checklist items passed in pre-compliance, math within tolerance, no open money or lock-up defects) before lab submission (practice note).
- Plan the metrics: first pass percentage, resubmittal factor, number of revocations and the escaped compliance defects behind them [GTFL-1.5.1, GTFL-1.5.2].
- Produce the output below and mark clearly which conditions need data you were not given.

## Output format

```markdown
# Gambling test approach — <product>

## Summary
- Product type, outcome architecture, channels: <...>
- Jurisdictions and basis: <known / unknown>; certification path: <...>
- Test conditions: <n> (functional <n>, math <n>, compliance <n>, layers <n>, online <n>)
- Math: PAR sheet available <yes / no>; RTP and hit frequency checks planned <n>
- Metrics to track: first pass percentage, resubmittal factor, revocations
- Open questions: <n> (<n> blocking)
- Status: AI-generated draft; not legal advice; lab and regulator decide compliance

## 1. Product and ecosystem
## 2. Test basis and certification path
## 3. Test types by lifecycle phase
## 4. Functional test conditions
## 5. Math test conditions
## 6. Compliance test conditions
## 7. Platform, system, protocol, hardware, jackpot and remote conditions
## 8. Online, privacy, geolocation and security conditions
(Sections 4–8 each hold this table.)
| ID | Test condition | Test basis (spec, PAR, jurisdiction) | Expected result source | Technique or approach | Priority |
## 9. Priorities, exit criteria and metrics

## Assumptions & open questions
- **A-1**: <assumption>. Affects: <ids>. Blocking: no
- **Q-1** (confirms A-1): <question>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] Functional and compliance conditions have separate test bases and expected result sources.
- [ ] Every jurisdiction-dependent limit is a placeholder or comes from a supplied specification; none comes from memory.
- [ ] All nine steps of the win selection process are covered, including interruption.
- [ ] Math conditions use the PAR sheet as oracle, state sample size and tolerance, and cover every configuration, denomination and permutation.
- [ ] The RNG is tested for use (range, scaling, mapping); its certification is left to the lab or regulator.
- [ ] Money invariants (credit meter, accounting, meters, history) are checked in the conditions that move money.
- [ ] Each layer in scope (platform, casino system, protocol, hardware, jackpot controller, remote, online) has both functional and compliance conditions.
- [ ] Privacy, geolocation and software authenticity are addressed where players or networks are involved.
- [ ] Pre-compliance runs before lab submission; metrics for first pass percentage, resubmittal factor and revocations are defined.
- [ ] No statement claims legal compliance, certification or an observed result that was not obtained.
- [ ] After the title, the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Product type and ecosystem | 1.1–1.4, 2.2 | GTFL-1.1.2, GTFL-1.2.1, GTFL-1.3.1, GTFL-1.3.2, GTFL-1.3.3, GTFL-1.3.4, GTFL-1.4.1, GTFL-1.4.2, GTFL-1.4.3, GTFL-1.4.4, GTFL-1.4.5, GTFL-2.2.1, GTFL-2.2.2, GTFL-2.2.3, GTFL-2.2.4 |
| 2 Test basis and certification path | 1.6, 2.1.2, 3.1 | GTFL-1.6.2, GTFL-1.6.3, GTFL-2.1.2, GTFL-3.1.1, GTFL-3.1.3 |
| 3 Test types by lifecycle | 1.6.1, 2.1.1 | GTFL-1.6.1, GTFL-2.1.1 |
| 4 Functional tests | 3.1.1, 3.1.2, 1.4.3 | GTFL-3.1.1, GTFL-3.1.2, GTFL-1.4.3 |
| 5 Math tests | 3.2, 1.4.1, 1.4.2 | GTFL-3.2.1, GTFL-1.4.1, GTFL-1.4.2 |
| 6 Compliance tests | 2.1.2, 3.1.3 | GTFL-2.1.1, GTFL-2.1.2, GTFL-3.1.3 |
| 7 Other layers | 3.3–3.7, 3.9 | GTFL-3.3.1, GTFL-3.3.2, GTFL-3.3.3, GTFL-3.3.4, GTFL-3.4.1, GTFL-3.4.2, GTFL-3.4.3, GTFL-3.5.1, GTFL-3.5.2, GTFL-3.5.3, GTFL-3.5.4, GTFL-3.6.1, GTFL-3.6.2, GTFL-3.6.3, GTFL-3.6.4, GTFL-3.6.5, GTFL-3.6.6, GTFL-3.6.7, GTFL-3.7.1, GTFL-3.9.1, GTFL-3.9.2 |
| 8 Online, privacy, security | 1.4.4, 3.8, 3.10 | GTFL-1.4.4, GTFL-3.8.1, GTFL-3.10.1, GTFL-3.10.2, GTFL-3.10.3 |
| 9 Priorities, exit criteria, metrics | 1.5 | GTFL-1.5.1, GTFL-1.5.2 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **test-design**: derive concrete cases (wager boundaries, win decision tables, game state models) for the conditions set here.
- **risk-based-testing**: a fuller risk analysis when the default ranking in Step 9 is not enough.
- **security-test-design**: in-depth security tests for the network, payment and application layers.
- **financial-systems-testing**: general money-handling, transaction and reconciliation tests that complement the invariants here.
- **performance-testing**: load, scalability and response time tests for online play and central systems.

## References

| File | Read when |
|---|---|
| references/ecosystem-lifecycle-and-metrics.md | Steps 1, 2, 3 and 9: types of gambling, ecosystems, key concepts, regulation and certification, lifecycle phases, quality assurance test types, metrics. |
| references/game-functional-math-and-compliance.md | Steps 4, 5 and 6: functional areas, defect areas, win selection checks, PAR sheet, math test procedure, RTP illustration, game compliance areas, technique hints. |
| references/system-layers-online-and-security.md | Steps 7 and 8: platform, casino system, protocol, hardware, jackpot controller, remote, online testing, privacy, geolocation and security. |
