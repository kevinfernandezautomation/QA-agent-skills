# Review types, roles and planning

Read section 1 at step 3, section 2 at step 4 and section 3 at step 2. Citations in brackets name the syllabus section a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

## 1. Review types

Review types range from informal to formal. The formality required depends on the lifecycle followed, the maturity of the development process, how critical and complex the work product is, legal or regulatory requirements and the need for an audit trail [FL-3.2.4]. Choosing the type that matches the objectives is the key decision; it is also shaped by project needs, resources, work product type and risks, business domain and company culture [FL-3.2.4].

| Type | Main objectives | Who leads | Process and output |
|---|---|---|---|
| Informal review | Detect anomalies | Not defined | No defined process and no formal documented output [FL-3.2.4] |
| Walkthrough | Evaluate quality, build confidence, educate reviewers, gain consensus, generate ideas, motivate authors, detect anomalies | The author | Reviewers may perform an individual review beforehand, but it is not required [FL-3.2.4]. Often uses scenarios, dry runs or simulations (practice note) |
| Technical review | Gain consensus and make decisions on a technical problem; also detect anomalies, evaluate quality, build confidence, generate ideas, motivate authors | A moderator, with technically qualified reviewers | Individual review before the meeting is expected; the meeting is led by a facilitator who is not the author; results documented (practice note) |
| Inspection | Find the maximum number of anomalies; also evaluate quality, build confidence, motivate authors | A trained moderator | Follows the full generic process; metrics are collected and used to improve the lifecycle and the inspection process itself [FL-3.2.4]; checklists or rules and a recorded defect log are usual (practice note) |

Selection guide (practice note):

| Situation | Suggested type |
|---|---|
| Early draft, quick feedback from a colleague, low risk | Informal review |
| Shared understanding needed, author wants to explain and gather ideas, no strict need for a record | Walkthrough |
| A technical decision between alternatives must be made, qualified people are available | Technical review |
| High criticality, regulatory demand, audit trail needed, or measured process improvement wanted | Inspection |
| A work product with mixed maturity | Start informal, follow with a more formal type once the draft is stable [FL-3.2.4] |

Choose the lightest type that satisfies the objectives and the formality factors above, and record why heavier ones were not used.

## 2. Roles and responsibilities [FL-3.2.3]

One person may hold several roles, and further, more detailed roles exist in the ISO/IEC 20246 standard [FL-3.2.3].

| Role | Responsibility |
|---|---|
| Manager | Decides what is reviewed; provides staff, time and other resources |
| Author | Creates the work product under review and fixes it |
| Moderator (facilitator) | Runs review meetings effectively: mediation, time management and a safe setting where everyone can speak freely |
| Scribe (recorder) | Collects anomalies from reviewers; records decisions and new anomalies found in the meeting |
| Reviewer | Carries out the review; can come from the project team, be a domain expert, or represent another stakeholder group |
| Review leader | Owns the review as a whole: chooses the participants and arranges the time and place |

Role planning (practice note):
- Pick reviewers whose knowledge matches the focus areas, and avoid having only the author's close colleagues.
- Give technical work products at least one technically qualified reviewer and, where tests will be derived from them, one test analyst; testers bring a behavioural viewpoint that developers may miss [CTAL-TTA 5.1].
- Where an AI agent takes a role, name it. It can act as reviewer or as scribe's assistant, but not as moderator of a human meeting.

## 3. Planning the review

Planning defines the scope: the purpose, the work product, the quality characteristics to be evaluated, the areas to focus on, the exit criteria, supporting information such as standards, and the effort and timeframe [FL-3.2.2].

Review plan template:

```text
Purpose:            <why the review happens; objective in one sentence>
Work product:       <name, version, size, location>
Quality focus:      <correctness, completeness, consistency, clarity, testability, maintainability, security ...>
Focus areas:        <risky or new parts first>
Type and reason:    <type; rejected alternatives>
Roles:              <role: person or "to be assigned">
Technique:          <technique and checklist>
Supporting info:    <standards, templates, related work products>
Exit criteria:      <measurable conditions, see below>
Effort/timeframe:   <preparation time per reviewer; meeting length; deadline>
Chunks:             <how the product is split if large; order>
```

Exit criteria are measurable and never about evaluating participants [FL-3.2.5]. Examples (practice note):
- All parts in scope reviewed by the planned number of reviewers.
- No open anomaly classed critical; every major defect has an owner and a fix date.
- Review effort and the number of anomalies per page or per unit of size within the agreed range (an unusually low number may mean the review was shallow).
- Every defect has a defect report and a status.

Sizing (practice note): reviews of small parts keep reviewers concentrated; a review session of about two hours and a preparation load that fits the reviewers' other work are common starting points. Adjust to experience.

## 4. Success factors [FL-3.2.5]

Use the list as a check on the plan.

| Factor | How to apply it |
|---|---|
| Clear objectives and measurable exit criteria | Written in the plan; participants are never the subject of evaluation |
| Right review type for objectives, product, people, project | Step 3 rationale |
| Small chunks | Split the product; one chunk per session |
| Feedback to stakeholders and authors | Report in step 9; share lessons |
| Adequate preparation time | Planned and protected |
| Management support | Manager role fulfilled; time allocated |
| Reviews part of the culture | Regular, lightweight reviews; no blame |
| Training | Brief participants on roles, technique and the checklist |
| Facilitation of meetings | A moderator for meetings of technical review or inspection type |
