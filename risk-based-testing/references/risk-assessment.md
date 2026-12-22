# Risk identification and risk assessment

Use this file in **Workflow Steps 1–4**: to choose the weight of the analysis (Step 1), to identify product and project risks systematically (Steps 2 and 3), and to rate risk likelihood, risk impact and risk level consistently (Step 4). Citations in parentheses name the syllabus section a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

Sections: 1 Terms · 2 Identification techniques · 3 Likelihood factors · 4 Impact factors · 5 Default scales · 6 Default risk matrix · 7 Quantitative approach · 8 Lightweight vs heavyweight · 9 Project risks · 10 Calibration and common difficulties

---

## 1. Terms (CTFL 1.4.3, 5.1.1, 5.2, 5.2.1, 5.2.2)

- **Risk**: a potential event, hazard, threat or situation whose occurrence would cause an adverse effect.
- **Risk likelihood**: the probability that the risk occurs; it is greater than zero and less than one. A certain or already-occurred event is an issue or a defect, not a risk.
- **Risk impact** (harm): the consequences if the risk occurs.
- **Risk level**: the measure of a risk, expressed through its likelihood and impact. The higher the level, the more important its treatment.
- **Product risk**: related to product quality characteristics (e.g., functions that are missing or wrong, calculation errors, runtime errors, weak architecture, inefficient algorithms, response times that are too slow, poor user experience, security vulnerabilities).
- **Project risk**: related to the management and control of the project; when it occurs it affects schedule, budget or scope.
- **Risk register**: the documentation used to assess, prioritise and track identified risks. In testing it is a test planning work product listing risks with their likelihood, impact and mitigation information (CTFL 1.4.3), often part of the test plan (CTFL 5.1.1).
- **Risk analysis** = risk identification + risk assessment. **Risk control** = risk mitigation + risk monitoring (CTFL 5.2).

## 2. Identification techniques (CTFL 5.2.3; CTAL-TA 2.1; CTAL-TM 1.3.2)

The syllabi name brainstorming, workshops, interviews, cause-effect diagrams (CTFL 5.2.3), expert interviews, independent assessments, retrospectives, risk workshops, checklists and referring to past experience (CTAL-TM 1.3.2; CTAL-TA 2.1). Involving a broad sample of stakeholders often finds most of the significant risks; missing a key stakeholder can be very problematic (CTAL-TM 1.3.2).

When you work only from documents, emulate them (practice note):

| Technique | How to apply it as an agent |
|---|---|
| Interviews, expert interviews | Write the questions you would ask each stakeholder group; list them as `Q-n` with the role that can answer |
| Workshops, brainstorming | Take each stakeholder group's viewpoint in turn (users, operators, business owner, support, security and compliance, developers, testers) for each test item |
| Checklists | Apply `quality-characteristics-risk-checklist.md` plus any checklist the organisation provides |
| Retrospectives, past experience | Use the defect history, failure reports and lessons learned supplied; if none is supplied, say so as an assumption |
| Cause-effect diagrams | For each impact-5 consequence, trace back to the defects and conditions that could cause it; each distinct cause may be a separate risk |
| Independent assessment | Recommend an independent review of the register; route AI-generated registers, including your own output, to **ai-testware-review** (say so in the Summary status line) |
| Requester's own statements | Treat stated priorities, user groups and concerns as stakeholder input: cite them as the source and rate them through the anchors in §5 (SKILL.md Inputs) |

Record in the Summary (Method line) which stakeholder perspectives you emulated and which real stakeholders should validate the ratings.

**By-products** (CTAL-TM 1.3.2): identification also surfaces questions, issues and defects in referenced documents such as requirements. Keep them out of the risk register: list defects and issues under "By-products and handoffs" and questions as `Q-n`.

## 3. Likelihood factors

From CTAL-TM 1.3.3 (paraphrased):
- Complex technology, tools or system architecture
- Low organisational maturity
- People issues: skills, availability, motivation, ability to work autonomously, familiarity with the SDLC in use
- Conflict within the team; geographically distributed teams
- Contractual problems with suppliers
- Weak managerial or technical leadership
- Pressure on time, resources or budget, and management pressure
- Little or no early quality assurance (e.g., no reviews)
- High rate of change in the test basis, the product or the personnel

From CTAL-TA 2.1 and CTFL 1.3:
- Quality of the test basis (CTAL-TA 2.1 lists it among risk-level factors; it acts on likelihood — classification is a practice note)
- Predicted or observed defect clusters in the test item (CTFL 1.3, principle 4)

Additional technical factors (practice note):
- Size and depth of the change; new or unfamiliar technology or component
- Number of interfaces and integrations touched; concurrency or timing dependencies
- Complex data, rules, or state behaviour
- Third-party components of unknown quality
- Low testability, or no existing regression tests in the area

## 4. Impact factors

From CTAL-TM 1.3.3 and CTAL-TA 2.1 (paraphrased):
- How often the affected feature is used
- How critical the feature is, and how critical the business objective it supports is
- Financial, environmental, social or reputational damage; loss of business income; liability
- Civil or criminal legal sanctions; legal or safety needs
- Interfacing and integration issues
- No reasonable workaround

Consequences listed in CTFL 5.2.2: user dissatisfaction; loss of revenue, trust or reputation; damage to third parties; high maintenance cost and help-desk overload; criminal penalties; in extreme cases physical damage, injury or death.

Rate impact by the **consequence for stakeholders**, not by how technically severe the defect looks (practice note).

## 5. Default scales (practice note)

Use these only when the organisation has no scales of its own. Five ordinal points match the example scale in CTAL-TM 1.3.3 (very low to very high).

**Likelihood**

| Rating | Anchor |
|---|---|
| 1 Very low | Simple, stable, unchanged or trivially changed area; proven in operation; clear test basis; no defect history |
| 2 Low | Small change in a well-understood area; at most one weak likelihood factor |
| 3 Medium | Moderate complexity or change; some ambiguity in the test basis or some defect history |
| 4 High | New, complex or heavily changed; weak or volatile test basis; known defect cluster; many interfaces; or several factors together |
| 5 Very high | Several strong factors combine, or similar failures have occurred repeatedly |

**Impact**

| Rating | Anchor |
|---|---|
| 1 Very low | Cosmetic or negligible; easy workaround; few users notice |
| 2 Low | Minor inconvenience; workaround readily available; rarely used or non-critical feature |
| 3 Medium | A function is degraded or fails for some users; workaround is costly; noticeable dissatisfaction, support load, or limited financial or reputational effect |
| 4 High | A frequently used or critical function fails for many users without a reasonable workaround; significant financial or reputational loss; recoverable data corruption; a contractual or regulatory obligation is not met |
| 5 Very high | Possible harm to people or the environment; legal sanctions; irrecoverable loss or disclosure of data; failure of a critical business objective; widespread damage to third parties |

Reading the impact-5 anchors (practice note):
- "Harm to people": the failure itself must be able to endanger life, health, property or the environment. Rate indirect consequences, such as a delayed service, by the other anchors; §8 decides whether the system is safety-critical.
- "Failure of a critical business objective": the objective as a whole is defeated. A critical function failing for many users, or only in some environments, while a workaround (even a costly one) exists, is at most impact 4.

Rationale format (one line each, in the "Rating rationale" list under the register, one bullet per risk ID, or in rationale columns if the user's tool needs them; cite the source): `L4: new component, volatile test basis (A-2)` · `I5: failure exposes stored personal data; legal sanctions possible (test basis: data protection requirement)`.

## 6. Default risk matrix (practice note)

In the qualitative approach the risk level is read from a risk matrix (CTFL 5.2.3), and the result is a relative rating on an ordinal scale (CTAL-TM 1.3.3). This default matrix gives impact slightly more weight than likelihood: testing reduces the likelihood of failures (CTAL-TM 1.3.4), whereas impact can be reduced only by other measures such as a contingency plan.

| Likelihood \ Impact | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| **5** | Low | Medium | High | Very high | Very high |
| **4** | Low | Medium | High | High | Very high |
| **3** | Low | Medium | Medium | High | High |
| **2** | Low | Low | Medium | Medium | High |
| **1** | Low | Low | Low | Medium | Medium |

Rules:
- Read the level from the matrix; do not add or multiply the ordinal ratings and report the result as a measurement.
- Order risks with the same level by impact, then likelihood (both descending).
- If the organisation supplies a different matrix or number of levels, use it and state the mapping.

## 7. Quantitative approach (CTFL 5.2.3; CTAL-TM 1.3.3)

Use only when extensive, statistically valid data exists for the risk. Express likelihood as a probability and impact as an amount; the risk level is their product. Neutral illustration: a failure with an estimated probability of 0.02 per release and an estimated loss of 50 000 currency units gives a risk level of 1 000 currency units per release. State the data source. Without such data the analysis is qualitative and rests on stakeholder judgement; say so.

## 8. Lightweight vs heavyweight techniques (CTAL-TM 1.3.5)

**Lightweight** techniques need less effort and a narrower group of stakeholders, and usually reduce the risk factors to likelihood and impact on ordinal scales. They are usual for systems that are not safety-critical. Named examples: Systematic Software Testing (SST, needs requirements specifications), Pragmatic Risk Analysis and Management (PRAM) and Product Risk Management (PRISMA), which can use specifications but can also work from stakeholder input alone. This skill's default (sections 5–6) is a lightweight approach.

**Heavyweight** techniques are formal, use defined procedures and detailed documentation, involve broad stakeholder groups, and calculate likelihood and impact from detailed factors. They are very often used for safety-critical systems. Named examples:
- **Hazard analysis**: works upstream to find the hazards behind each risk.
- **Cost of exposure**: for each risk item, estimates the likelihood of failure, the cost of a typical failure, and the cost of testing for it.
- **Failure mode and effect analysis (FMEA)** and variants: identifies risks with their potential causes and likely effects, then assigns severity, priority and detection ratings.
- **Fault tree analysis**: links potential failures to the defects that could cause them, then to the errors behind those defects, down to root causes.

Deciding (practice note): the system is safety-critical when a failure of the test object could itself endanger human life, health, property or the environment (the glossary sense of safety), or when a standard or regulation classifies it as safety-related. Then use a heavyweight technique and check which techniques and coverage the standard prescribes (CTAL-TM 1.3.4). Indirect harm (e.g., a person relying on a service that is delayed) and data-protection or privacy obligations raise impact but do not by themselves call for a heavyweight technique; record an assumption about the safety classification and ask a `Q-n`.

When a heavyweight technique is required, you may draft its structure (practice note), for example an FMEA worksheet with one row per failure mode and the columns `ID | Test item | Failure mode | Potential cause (defect/error) | Effect | Severity | Priority | Detection | Mitigation` (the syllabus names severity, priority and detection ratings; many FMEA standards also rate occurrence), but state that the ratings must be set by qualified people following the applicable standard.

## 9. Project risks (CTFL 5.2.2; CTAL-TM 1.3.1)

Categories and syllabus examples:

| Category | Examples |
|---|---|
| Organisational | Late delivery of work products, inaccurate estimates, cost cutting |
| People | Insufficient skills, conflicts, communication problems, staff shortage |
| Technical | Scope creep, poor tool support |
| Supplier | Third-party delivery failure, insolvency of a supporting company |

The test manager focuses on project risks that affect quality assurance, such as ambiguous requirements causing major problems in late validation, or insufficient test environments blocking test execution (CTAL-TM 1.3.1).

Testing-relevant prompts (practice note): Will the test object be delivered on time and in a testable state? Are representative test environments available when needed? Can suitable test data be obtained within privacy and other constraints? Is the test basis stable? Are connected systems available for integration testing? Do testers have the domain and technique skills needed for the highest risks? Is there a single-person dependency? Are tools and licences available?

Response options for project risks (practice note): reduce (preventive action), prepare a contingency, escalate, or accept; always name an owner role.

Rate project risks with the same scales, matrix and one-line rationales as product risks. If an example such as staff shortage is already certain (e.g., a capacity shortfall computed from known figures), it is an issue, not a risk (CTFL 5.2.1): record it as a by-product and keep only the uncertain part (e.g., whether the estimate itself is accurate) as a project risk.

## 10. Calibration and common difficulties

Difficulties named in CTAL-TM 1.3.6 (paraphrased) and their remedies:
- **Hard to estimate likelihood and impact** → use historical data and ask key stakeholders for their judgement.
- **"Keen beginnings"** → risk-based testing is set up but then neglected under short-term pressure; keep monitoring and reporting risk to stakeholders.
- **"Déjà vu"** → the same risks are raised on every project and people become complacent; involve the right people and mitigate only the risks judged important.
- **Key risks missed** → usually caused by inexperienced or unsuitable participants; involve appropriate people and train them.
- **Stakeholder churn** → stakeholders and risks change, so repeat the analysis iteratively rather than once.

Agent-specific pitfalls (practice note):
- Rating almost everything Medium (anchoring) or everything High (inflation). Use the anchors and the calibration rule in SKILL.md Step 4. The default matrix has a wide High band; in domains where most failures have impact 4–5, expect many High risks and rely on the order within the level (impact, then likelihood) rather than lowering ratings.
- Letting a requester's emphasis jump a rating past the anchor that fits; record the emphasis as the source and mark the rating for stakeholder confirmation instead.
- Generic risks copied from a list without naming the test item and the consequence.
- Treating a known defect as a risk (it is an issue: report it) or a risk as a defect.
- Rating impact by technical severity instead of stakeholder consequence.
- Silent assumptions: every rating that depends on an unstated fact must cite an `A-n`.
