# Example mapping, user story slicing and bias checks

Read this during Steps 2–4 of the workflow. Sources: ISTQB CTAL-AT v2.0 sections 4.1.3, 4.1.4 and 4.1.5; ISTQB CTFL v4.0.1 sections 4.5.1 to 4.5.3. Statements marked "(practice note)" are additions beyond the syllabi.

## 1. Example mapping procedure — CTAL-AT 4.1.3, AT-4.1.3

Example mapping refines a user story through a structured conversation. It brings out business rules, the examples that illustrate them (which can become test cases) and the questions that remain open.

| Card | Meaning | Colour used in the syllabus (a convention) |
|---|---|---|
| Story | The user story under discussion, one per map | yellow |
| Rule | A business rule or acceptance criterion that governs the story | blue |
| Example | A concrete case that illustrates one rule | green |
| Question | Something nobody present can answer yet | red |

Procedure:

1. Place the story card at the top. Fix a time box before starting (practice note: a short one, so the session stays focused).
2. Ask for the rules first. Write each rule as a short statement and put the card under the story.
3. For each rule, ask for examples. Each example gets its own card under its rule and names concrete values and the expected outcome.
4. Write a question card whenever the group disagrees or does not know. Do not settle it by majority and do not leave it unrecorded.
5. Continue until the group agrees the scope of the story is clear or the time box ends.
6. Read the map (section 2), decide whether the story is ready, needs slicing or needs more refinement, and record the decision.

When the agent works alone (practice note): derive rules from the acceptance criteria and the wording of the story, derive examples from the rules, write the cards below as a nested list and mark each card "proposed". The team confirms or corrects them.

Text form of a map (practice note):

```text
Story S-1: <story>
  Rule R-1: <rule>                          [AC-1 | proposed]
    Example E-1: <values> -> <outcome>
    Example E-2: <values> -> <outcome>
  Rule R-2: <rule>
    Example E-3: ...
  Question Q-1 (R-2): <what is unknown>
```

Questions that help to find rules and examples (practice note):

- What has to be true for this to work, and what happens when it is not?
- What is the smallest and the largest case that still counts? What just beyond it?
- Who else is affected, and in which state can they be?
- What happens if the action is repeated, interrupted or done in the wrong order?
- Can you give me a case where this rule does not apply?

## 2. Reading the map — CTAL-AT 4.1.3

| Signal | Meaning | Action |
|---|---|---|
| Many question cards | The team still has much to learn about the story | Hold the story back from development, answer the questions, run the session again |
| Many rule cards | The story is large and complex | Slice it (section 4) |
| One rule with many example cards | The rule is large or hides several rules | Slice the story, or split the rule into smaller rules |
| Time box ran out first | The story is too complex or needs refinement | Decide the next step explicitly: refine, slice or defer |
| Few rules, each with one or two examples and no questions | The story is probably clear | Move on to writing scenarios |

When a story is sliced, split the rules and examples between the original story and the new slice, create a new story card for the slice and put it on the backlog.

Benefits to keep visible in the output: the examples ground abstract requirements in agreed concrete cases, reduce ambiguity and show hidden assumptions and conflicting interpretations early; they also suggest boundaries and edge cases to explore and keep the trace from examples to rules and user needs [AT-4.1.3].

## 3. Judging the quality of a rule and its examples (practice note)

| Check | Pass condition |
|---|---|
| Rule is testable | A tester could say, for a given example, whether the rule holds |
| Rule is single | It contains one condition and one consequence; an "and" or "unless" usually hides a second rule |
| Example is concrete | It has real values, a stated starting situation and an observable outcome |
| Example is minimal | It contains only the data that matters for its rule |
| Example is distinct | It shows a characteristic that no other example for this story shows |
| Question is specific | It names the rule it blocks and who could answer it |

## 4. User story slicing — CTAL-AT 4.1.5, AT-4.1.5

Slicing breaks a large story into smaller ones that deliver value, fit an iteration and stay testable. Choose the dimension that makes each slice independently verifiable.

| Dimension | How it cuts the story | Typical first slice | Watch out |
|---|---|---|---|
| Workflow | By the user tasks or steps of the business process | One task or interaction that produces observable behavior | A slice that only prepares data without visible behavior is not testable |
| Data complexity | One happy-path example with the simplest data first; further data conditions and edge cases move to later slices | The simplest data | Keep enough variation in each slice to allow a meaningful test |
| Interface | Separates backend logic exposed through an interface from the user-interface behavior | The backend slice, tested through its interface | Do not merge them back through the user-interface tests |
| Scenario | Starts with the most common business scenario, then adds less frequent or more complex ones | The most common scenario | Use example mapping to find the scenarios |
| Vertical | A thin complete path through all layers | A thin end-to-end path | If the end-to-end scope grows, fall back to workflow or scenario slicing |
| Constraints | General assumptions first, conditions from constraints later | The case where all assumptions hold | For example, handle the failure of a precondition in a separate slice |

Rules for the acceptance criteria after slicing [AT-4.1.5]:

- Rewrite the criteria for each slice. Copying the original criteria into every slice is wrong.
- One narrow user outcome per slice; do not combine several behavior variations in one slice.
- Each criterion must be testable and demonstrable within its slice.
- Taken together, the criteria of all slices cover the original story.

Testability test for every slice [AT-4.1.5]: (1) can it be validated independently? (2) can clear acceptance criteria be derived? (3) can business-facing tests be created for it? If any answer is no, refine the story further.

## 5. Bias checks — CTAL-AT 4.1.4, AT-4.1.4

Biases distort collaborative specification and weaken the examples and, later, the automated scenarios. The syllabus names three that matter here:

| Bias | How it shows in example mapping | Counter-measure (the first two are practice notes) |
|---|---|---|
| Confirmation bias | Only examples that confirm the expected behavior; no failure paths | For each rule ask for an example where the rule fails or is violated |
| Anchoring | Early wording or expectations fix the group on one interpretation; only happy paths in the first stories | Ask for alternative behaviors, edge cases, accessibility and localisation concerns the story does not mention |
| Conformity | Quiet members agree with dominant voices; testers copy each other | Let each participant write examples alone before sharing; invite dissent explicitly |

General mitigation: diversity of thought, session-based exploratory testing, an atmosphere where questioning is safe, debriefs and pairing [AT-4.1.4].

## 6. Hand-offs from this step

- Story defects found (ambiguity, conflict, missing rule): D-n, to the owner of the story or to test-analysis.
- Questions: Q-n, each with the rule it blocks.
- Rules and examples for the feature file: Step 5.
- Charter ideas for exploratory testing (examples often suggest boundaries and edge cases worth exploring): pass to **exploratory-testing** (practice note).
