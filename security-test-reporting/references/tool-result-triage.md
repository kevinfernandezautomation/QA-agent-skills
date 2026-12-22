# Tool result triage and false-positive removal

Read this during Steps 2–3 of the workflow. Sources: ISTQB CT-STE v1.0.1 sections 8.2, 9.1 and 9.2; ISTQB CT-SEC (2016) sections 8.1 and 8.2. Statements marked "(practice note)" are additions beyond the syllabi. Verification means repeating authorised tests inside the agreed scope; stop at proof and do not extend an exploit.

## 1. Tool categories — STE-9.1.1

| Category | Needs | Looks for | Typical limits |
|---|---|---|---|
| White-box | code-level access and permission to analyse; knowledge of code, configuration, libraries, architecture, logins | weaknesses visible in code and configuration | depends on the quality of that knowledge; permission to analyse must exist |
| Black-box | a running application in a production-like environment, no internal knowledge | weaknesses visible while running | sees only what is reachable from outside |
| Grey-box | some internal information plus a running version | weaknesses found by running tests that use internal details | mix of both limits |
| Static (SAST, SCA) | read access to code, libraries or configuration files; the system need not run | unsecured code, misconfiguration, known weaknesses in components | not context aware; reports code that never runs |
| Dynamic (DAST, IAST) | the system running | weaknesses visible at run time | takes more time and resources; predefined attack vectors |
| Open source / closed source | licence and support model | the same | see section 6 |

- SAST analyses source on every check-in in a delivery pipeline and gives quick feedback and good code coverage figures; it concentrates on the application, mostly not on platform or infrastructure, and needs the code (for closed-source products only partial results, such as detected reused libraries, may be possible).
- Software composition analysis (SCA) checks the code including dependencies and open-source components against public vulnerability databases and may suggest fixes by component.
- DAST drives a running system like an attacker with a configurable black-box tool: input validation, fuzzing, authentication and authorisation, configuration, session management, error handling, cryptography. Its findings often point to infrastructure used by the application.
- Interactive application security testing (IAST) combines both: an agent in the runtime watches the application while a tester or a dynamic tool interacts with it, and shows whether known code weaknesses can actually be exploited.
- A dynamic tool may probe a database or host rather than the application; used that way it acts as a static check [CT-SEC 8.1].

## 2. What each result can and cannot show — STE-9.2.1, STE-9.2.2, AS-8.1.1

| Result | Can show | Cannot show |
|---|---|---|
| Static finding | where a risky construct or configuration is; early in the lifecycle, even on incomplete systems | whether the code is reached, whether the weakness is exploitable in the deployed context |
| Composition finding | a component version with published weaknesses | whether the vulnerable function is used or reachable |
| Dynamic finding | a symptom on the running system | root cause location in code; weaknesses outside the attack vectors the tool tries |
| Dynamic clean result | the tried vectors failed | that the system is secure; a false sense of security is a risk |
| Manual test pass | the specific scenario was handled | other scenarios |

Dynamic tools scan a set of predefined vectors, so other security tests stay mandatory. Different tools use different test data, implementations and interpretations; do not compare raw counts between tools [CT-SEC 8.1].

## 3. Triage procedure (practice note)

For each raw finding F-n:
1. **Read the claim**: weakness type, location, evidence, severity given by the tool, tool and rule version.
2. **Check scope and age**: was the target in scope; is the finding from the current build; is the rule set current [AS-8.2.3]?
3. **Check reachability and context** (mainly static and composition findings): is the code on an executed path; is the component deployed; is the affected function used; is the version really affected; does a compensating control sit in front of it?
4. **Reproduce** with independent evidence: repeat the test or tool run; confirm manually; use a second method of another category where possible.
5. **Check test artefacts**: wrong account or precondition, test data problem, environment fault, disabled control.
6. **Decide the disposition** (section 4) and write the reason.
7. **Group** with similar findings for demarcation (see references/vulnerability-rating-and-remediation.md).

Per category, ask these first:
- Static: "Can input from outside reach this line?"; "Is this file part of the shipped product?".
- Composition: "Is the vulnerable function called?"; "Is a fixed version available?".
- Dynamic: "Can I trigger the same response by hand?"; "Does the response differ from the baseline only because of the tool's own input?".
- Behaviour-based detection tools: "Would the same activity be legitimate for this user or system?".

## 4. Dispositions (practice note)

| Disposition | Meaning | Evidence required | Goes on to |
|---|---|---|---|
| Confirmed | the weakness exists and is reproducible in the tested system | steps, expected and actual result, tool output | demarcation, rating |
| False positive | the tool or test reports a weakness that does not exist | why it does not exist (for example input is constant, check present, rule misfires) | suppression record |
| True, not exploitable in context | the weakness exists but cannot be used where deployed | the unreachable path or compensating control, and who confirmed | register with a low rating and a review date |
| Unverified | cannot decide with the information and permission available | what is missing; who can supply it | open question; do not rate as confirmed |
| Duplicate | same vulnerability as another finding | ID of the lead finding | demarcation of the lead finding |

Rules: never delete a finding; keep suppressions with owner, reason and review date; revisit "not exploitable" findings when the architecture or deployment changes.

## 5. Tool efficiency and what the tool did not cover (practice note)

- Where ground truth is known (seeded weaknesses, earlier confirmed findings), count false positives (reported, not real) and false negatives (real, not reported) per tool and per weakness class. The number of false positives and false negatives is a recognised measure of tool efficiency for security testing.
- False-positive share = false positives ÷ all reported findings. State both numbers.
- A false negative is a problem that should have been reported but was not; list the vectors and areas the tool cannot see, and put them in the report's limitations.
- Behaviour-based tools generate many false positives and false negatives; state their accuracy and when it was last tuned.

## 6. Tool considerations for the report — STE-9.1.1, AS-8.2.1, AS-8.2.2, AS-8.2.3

- Document the testing need the tool serves: interfaces to test, protocols and standards to verify, coding guidelines, component configurations to be hardened, and whether security testing belongs to development or to operations [AS-8.2.1].
- Select tools by what has to be verified; avoid dependence on one supplier for a result; look at the market from time to time [CT-STE 9.1.6].
- Open-source tools can be inspected and adapted, but they may lack professional support, may carry licence conditions, need skills to adapt, and their own weaknesses can be found and abused. Costs to consider: limited scope, learning time, configuration, upgrades, direction of the project, community responsiveness [AS-8.2.2, CT-STE 9.1.6].
- Closed-source tools bring support contracts but also fees, vendor dependence, limited customisation and no guarantee against hidden problems [CT-STE 9.1.6].
- Vendor evaluation attributes: licence types and scalability, helpdesk hours, user community, update frequency, manuals, support and maintenance contracts. Update frequency matters because threats change daily [AS-8.2.3].
- Rules can force an organisation to use certified or commercial tools only [AS-8.2.2].
