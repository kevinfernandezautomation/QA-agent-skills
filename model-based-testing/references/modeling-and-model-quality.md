# Modeling for MBT: subject, language, text formats, model quality and review

Read this during Steps 2 to 5 of the workflow. Sources: ISTQB CT-MBT v1.1 sections 2.1 to 2.3 and 1.3.2. The syllabus defines two simplified graphical languages in an appendix that is not reproduced here; the text formats in section 2 are generic and are a practice note.

## 1. What the model is about and which language fits — CT-MBT 2.1.2, 2.1.3, 2.2

Model subjects [MBT-2.1.3]:

| Subject | Describes | Tests generated from it check | Example |
|---|---|---|---|
| System model | The system as it should be | That the system conforms to the model | State machine of a component; class structure |
| Environment or usage model | The surroundings or typical use | Fitness for expected usage | Probabilistic model of user behavior |
| Test model | One or several test cases, including the expected behavior and its evaluation | The procedure itself | Abstract test descriptions; a graphical test procedure |

Most real models combine these, for example dynamic behavior triggered by typical user actions plus a static description of data.

Focus: structural models (static structure, relations of data objects, classification of data) and behavioral models (activities, workflows, states, inputs and outputs) [CT-MBT 2.1.2].

Language categories [MBT-2.2.1]: structural languages (interfaces, components, hierarchies), data languages (data types and values), behavioral languages (events, actions, reactions, interactions: activity diagrams, state machines, process models) and integrated languages that combine aspects. A language is defined by its concepts, its syntax and its semantics.

Fit between objective, model and language [MBT-2.1.4, MBT-2.2.2]:

| Test objective | Suitable model | Typical language category |
|---|---|---|
| Verify that the business workflow is implemented correctly | Business process or activity model | Behavioral (workflow) |
| Verify the responses of the system to requests in a specific state | State machine | Behavioral (state transition) |
| Verify that an interface is available and complete | Description of the interface structure | Structural |
| Gain confidence that the object suits expected usage | Usage model of user behavior | Behavioral or integrated |
| Business rules in system testing | Decision table | Data or behavioral rules |
| Control and command behavior | State transition diagram | Behavioral (state transition) |
| End-to-end test of an information system | Activity diagram or process model | Behavioral (workflow) |
| Certification or audit needs | A language that links requirements to code and tests and carries annotations for documentation | Chosen by the standard |

Abstraction level: abstraction helps against complexity and focuses the model, but the more abstract the model, the more work is needed to adapt tests for execution; the level also decides which stakeholders can discuss the design [CT-MBT 2.1.1]. Model only the quality characteristics and parts of the system relevant to the objectives; functionality is the common focus, performance and security may be added [CT-MBT 2.1.1].

## 2. Text formats for simple models (practice note)

### 2.1 Workflow-based model

Element types: start, end, activity, decision (with labelled outgoing branches that are complete and exclusive), flow, and optionally a sub-workflow and an annotation. A simple model has fewer than fifteen elements [MBT-2.1.1].

Format:

| ID | Kind | Name | Requirement | Notes |
|---|---|---|---|---|
| S | start | Order received | REQ-1 | |
| A1 | activity | Check stock | REQ-2 | |
| D1 | decision | Stock sufficient? | REQ-2 | yes / no |
| A2 | activity | Reserve items | REQ-3 | |
| A3 | activity | Offer backorder | REQ-4 | |
| E1 | end | Order accepted | REQ-3 | |
| E2 | end | Order declined | REQ-4 | |

| Flow | From | Condition | To |
|---|---|---|---|
| F1 | S | | A1 |
| F2 | A1 | | D1 |
| F3 | D1 | yes | A2 |
| F4 | D1 | no | A3 |
| F5 | A2 | | E1 |
| F6 | A3 | | E2 |

Coverage items for such a model: activities, branches (flows leaving decisions), paths [MBT-3.1.3].

### 2.2 State transition-based model

Element types: initial state, state, final state (optional), transition with event (trigger), optional guard condition and optional action or output [MBT-2.1.2]. A simple model has fewer than fifteen elements, counting states and transitions.

Format:

| ID | From | Event [guard] | Action or output | To | Requirement |
|---|---|---|---|---|---|
| T1 | Draft | submit | notify approver | Submitted | REQ-1 |
| T2 | Submitted | approve | | Approved | REQ-2 |
| T3 | Submitted | reject | notify requester | Rejected | REQ-3 |
| T4 | Rejected | revise | | Draft | REQ-3 |
| T5 | Approved | close | | Closed | REQ-4 |
| T6 | Draft | cancel | | Closed | REQ-5 |

State list: Draft (initial), Submitted, Approved, Rejected, Closed (final). That is 5 states and 6 transitions, 11 elements, which is a simple model.

Events not shown in the table for a state are either ignored or invalid; say which, and add the invalid ones as transitions to an error outcome if they are to be tested (practice note).

### 2.3 Data and oracle information in the model

Add what the generator or the human needs to decide pass or fail: the output or state after each step, the data domains with partitions or boundary values, and the expected results at a level that fits the test case form (high-level or low-level) [CT-MBT 2.1, MBT-4.1.1].

## 3. Linking requirements and other information — MBT-2.3.3

Benefits of the link between requirement and model element: easier model review, automatic linking of generated tests to requirements, selection of tests by requirement and execution order by priority, measurement of requirements coverage, impact analysis of requirement changes for regression scope, generation of a traceability matrix.

Choose a visible way to link: a column in the element tables as above, a tag, or a keyword on the element. Other information that can be attached: test procedure content, script segments or keywords, risks, priorities, durations, equipment and configuration rules. This lets selection and planning use the model.

If the interface is not yet stable, the model can capture the functional requirements first and keyword-driven scripts can be generated; when the interface is fixed, only the adaptation layer remains to implement [CT-MBT 2.3.3].

## 4. Model quality and its review — MBT-2.3.1, MBT-2.3.2, MBT-2.3.7

| Quality | Meaning | How to check | Typical findings |
|---|---|---|---|
| Syntactic (correctness) | The model follows the language and guideline rules so generation works | Tool check or manual check against the element rules in section 2 | Dangling flows, decisions without all outcomes, unnamed or duplicate IDs, missing initial state |
| Semantic (validity) | The content is correct for what it describes, so generated tests do not fail because of wrong tests | Review against the test basis with the owner; simulation of paths; compare transitions and flows to each requirement | Wrong target state, wrong guard, a requirement without model element, an element without requirement |
| Pragmatic (suitability) | The model suits the objective and the generator | Review against the objectives and the selection criteria; generate a trial set | Too coarse or too detailed for the objective; produces too many or too few tests |

Reviews cover semantic and pragmatic quality; simulators add a dynamic check by running paths [MBT-2.3.1]. Develop incrementally and generate tests each time, because generation is itself a simulation that gives feedback on the behavior covered [MBT-2.3.7].

Review checklist (practice note):

- [ ] Every requirement in scope maps to at least one element; every element maps to a requirement or a stated reason.
- [ ] Each decision has labelled branches that cover all outcomes without overlap.
- [ ] Each state has its handling of every event defined, or an explicit "undefined" marker.
- [ ] Initial and final states, or start and end events, are present.
- [ ] No behavior in the model that the test basis does not state, unless marked as a tester's assumption.
- [ ] The abstraction level matches the objective; sub-models are used if the model grows.
- [ ] A trial generation was done and its output reviewed.

Typical mistakes [MBT-2.3.2]: too many or too few details for the objectives, and one model that tries to cover all aspects. Better two focused models, for example a state model to verify the implementation and a workflow model to validate the process.

## 5. Modeling guidelines — MBT-2.3.4

Guidelines are documented instructions on how to design, write and read models. They help review by all stakeholders, enforce the syntax demanded by process, domain, organization or tool, limit or extend the notation, make models by several authors consistent, teach good practice and support maintenance and reuse. Projects without guidelines take extra risk of the classic mistakes. Content (practice note): allowed elements, naming, ID scheme, size limit, requirement link rule, review rule, how undefined behavior is marked.

## 6. Reusing existing models — MBT-2.3.5

| Situation | Judgement |
|---|---|
| A state machine from design, used to test a command and control system | Appropriate as a start, if enriched |
| A class diagram, used for workflow-based testing | Inadequate: wrong focus for the objective |
| A design model used unchanged | Gives verification tests only (does the implementation match the design), not validation; errors in the design also reach the tests (single-source problem) |
| A requirements model enriched with tester's cases | Appropriate for validation; the model grows with unforeseen transitions and error cases and reflects the tester's mindset |
| A model not written for MBT | May miss guideline and generator needs and cause test case explosion |

Recommendation: write independent models for design and for testing, by different authors.

## 7. Requirements engineering benefit — MBT-1.3.2

Share full or partial models with business representatives and developers to discuss and validate expected behavior; the tests generated from the model show possible user scenarios for them to review; early validation is possible even while requirements are still changing; requirements and risks feed modeling and generation, and MBT can automate the traceability links. Record defects found in the requirements during modeling and report them.
