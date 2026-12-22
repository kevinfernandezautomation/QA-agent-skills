# Security test case template, safety classes and tests of people

Read this during Steps 6–7 of the workflow. Sources: ISTQB CT-STE v1.0.1 sections 2.1.2, 2.2 and 2.2.1; ISTQB CT-SEC (2016) sections 5.7, 5.8 and chapter 6. Statements marked "(practice note)" are additions beyond the syllabi. Everything here applies only inside written authorisation and scope.

## 1. Test case fields (practice note)

| Field | Content |
|---|---|
| ID, title | ST-n; the objective in one line, for example "Locked account stays locked for the full lock-out period" |
| Traces | test condition SC-n, risk R-n, requirement or policy clause B-n, objective O-n |
| Mechanism and origin | mechanism under test; weakness origin: design, construction or configuration |
| Test type | static or dynamic; black-box, grey-box or white-box; functional security test, penetration test, scan, review |
| Safety class | destructive or non-destructive; intrusive or not intrusive (section 2) |
| Authorisation reference | record ID, permitted technique, window |
| Environment | development, test or pre-production; isolation needed |
| Preconditions | accounts and roles, configuration, data, monitoring informed |
| Test data | synthetic values; account names by role; secrets by reference to a secure store |
| Steps or inputs | numbered actions; for ordered scenarios a procedure |
| Expected secure behaviour | observable outcome per step: what is denied, rejected, logged, not disclosed, unchanged |
| Test oracle | requirement, policy or procedure, standard or best practice, threat model, assumed (A-n) |
| Evidence | screenshots, responses, log excerpts, tool name and version; with secrets masked |
| Stop condition and restore | when to stop; how to return the system to its baseline |
| Automation | candidate or not; run in the pipeline or on demand |
| Result | not executed, passed, failed, blocked; for failed see security-test-reporting |

Expected results: write the secure behaviour, not the attack outcome. Examples: "request refused, no data returned, event logged with user and time"; "error text contains no system detail"; "session invalid after logout"; "second account's record not returned". Where the specification is silent, use a standard or best practice as the oracle: published standards and best-practice lists can supply expected results for lower levels such as libraries, operating system and network traffic (practice note).

## 2. Safety classes (practice note, based on CT-STE 2.2)

| Class | Meaning | Rules |
|---|---|---|
| Non-destructive, not intrusive | observes or uses functions normally | may run in any authorised environment |
| Non-destructive, intrusive | probes beyond normal use without damage (scans, guessing against test accounts) | agreed window; monitoring team informed; rate limits |
| Destructive | can corrupt data, crash services or contaminate other systems (fuzzing, denial of service, malformed packets) | isolated environment; restore point taken; run last; never in production |

Rules for every dynamic test:
1. Use test accounts and synthetic data; never real credentials or personal data.
2. Use harmless markers instead of damaging content.
3. Rate-limit; stop at the first confirmed weakness for the test; do not go on to read or copy real data.
4. Record time, source address and account of every action so that alerts can be matched with tests.
5. Stop and report immediately if the test affects anything outside the scope.

## 3. Abuse case form (practice note)

| Field | Content |
|---|---|
| Actor | attacker type: external, insider, partner; skill and motivation |
| Goal | what the actor wants (read data, change a balance, take over an account, stop the service) |
| Abuse steps | ordered steps in the intended misuse of a function or process |
| Expected defence | which control should prevent, detect or limit it |
| Detection | what is logged or alerted |
| Test cases | the ST-n that check prevention and detection |

Use abuse cases next to use cases: for every important business function write the misuse (steps out of order, repeating a one-time action, changing identifiers, skipping approval) and test that the process refuses it.

## 4. Reconnaissance and footprint tests — AS-6.1.1, AS-6.1.2, AS-6.1.3

An attack begins with gathering information, and what is published is found sooner or later. Design a footprint check:
- **Passive**: search public sources for the organisation, its systems, addresses, technologies, e-mail address formats and employee posts; query public registries and name services. No contact with the target.
- **Active**: discover hosts, open ports, operating systems and service versions by touching the system (ping sweep, port scan, service identification). Needs explicit authorisation and a window.
- Compare the findings with the approved list of exposed services; every difference is a finding or an update to the attack surface map.
- Repeat the check when public information changes, because earlier test coverage then ages.
- Attackers range from low-skill users of ready-made tools to professional groups; their motives include curiosity, prestige, revenge, money and politics. Insiders cause many incidents. Pick the perspective of the test (external, internal) from the threat model.

## 5. Tests of training, social engineering and awareness — AS-5.8.1, AS-5.8.2, AS-6.2.1, AS-6.3.1, AS-6.3.2

People are often the weakest link, so test whether training changes behaviour.

| Test | Observation |
|---|---|
| Pretext telephone call asking for a password or access | does the person give it, verify the caller, or report it? |
| Search for written-down passwords at workplaces | any credentials in view or under keyboards? |
| Password audit with an auditing tool | share of weak passwords (the tool may reveal passwords to the tester; limit access and keep the output secret) |
| Attempt to enter a restricted area unauthorised (following an employee in) | does staff challenge the visitor? |
| Simulated phishing message or pop-up asking for credentials (practice note) | click rate, entry rate, report rate |
| Developer-focused: a flaw found by testing, such as missing input checks | indicates a training gap; examine other code for the same practice |

Rules (practice note): written approval from the sponsor, and human resources and legal advice before testing people; define target groups and stop rules; do not capture or keep real passwords, stop at proof; plan a debrief that is constructive and not punitive; protect the identity of individuals in reports.

Social engineering uses in-person methods (following someone into a restricted area, listening in, looking over a shoulder, telephone pretexts) and computer-based methods (infected e-mail, chat messages, pop-ups, spam links, targeted phishing). No single defence exists; least privilege, separation of duties and rotation of duties limit damage, and education and awareness at all levels is the main defence.

Turn outcomes into awareness actions using real cases from testing or incidents, answering: how was it done, what were the business consequences, what did investigation and repair cost, how could it have been avoided, which changes will follow [AS-6.3.2]. Different groups (developers, operations, management, general staff) need different content [AS-6.3.1].
