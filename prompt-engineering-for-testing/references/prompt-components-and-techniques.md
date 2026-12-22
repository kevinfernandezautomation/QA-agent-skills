# Prompt components, system and user prompts, and prompting techniques

Read this at steps 3 to 5 of the workflow. Source: ISTQB CT-GenAI v1.1 sections 2.1, 2.1.1, 2.1.2, 2.1.3 and 2.2.5 (GENAI-2.1.1, GENAI-2.1.2, GENAI-2.1.3, GENAI-2.2.5). Statements marked "(practice note)" go beyond the syllabus.

## 1. The six components [GENAI-2.1.1]

A structured prompt for a test task typically has six components. Each adds clarity and precision, and the structure is combined with a prompting technique (section 3) depending on the task and the model.

| Component | Weak | Stronger (illustrative) |
|---|---|---|
| Role | "Help me with tests." | "Act as a test analyst who works from written requirements and applies ISTQB terminology." |
| Context | (missing) | "Test object: the order checkout of a web shop. Test level: system testing. Target users: consumers on desktop and mobile." |
| Instruction | "Make test cases." | "Derive test conditions from the user story below. Then apply equivalence partitioning and 2-value boundary value analysis to the quantity field." |
| Input data | "The story is in the usual place." | The story text, acceptance criteria and field rules pasted and labelled US-1, AC-1 to AC-4, FR-1 to FR-3. |
| Constraints | (missing) | "Use only the information given. If something is unclear, list it under Open questions. Do not invent field names, limits or messages." |
| Output format | "Give me a list." | "Return a table: ID, test condition, source element, technique, coverage item. Then a second table mapping each acceptance criterion to the test conditions that cover it." |

Component notes:
- Role: sets the perspective and tone and tells the model its responsibilities.
- Context: the background the model needs to decide on test conditions: the test object, the function under test and relevant circumstances.
- Instruction: a directive with a task description and its requirements; clear, imperative and concise.
- Input data: user stories, acceptance criteria, screenshots, code, existing test cases or example outputs. Detailed, structured input gives more accurate, context-aware results.
- Constraints: restrictions and special considerations; they specify how to apply the instruction to the input.
- Output format: the expected format, structure or characteristics of the answer.

Assembled example (test analysis, neutral):

```text
Role: You are a test analyst.
Context: Test object is a library lending service, system test level. Users are members and staff.
Instruction: Review the user story and acceptance criteria for ambiguities, missing information and
untestable statements. Then list test conditions, one per testable aspect.
Input data:
<US-1> As a member I can renew a loan once for 14 days. </US-1>
<AC-1> Renewal is refused after the loan is overdue. </AC-1>
Constraints: Use only the input. Do not assume rules that are not stated. Put every unclear point under Open questions.
Output format: Table 1: ID, issue, type (ambiguity / gap / contradiction), source. Table 2: test condition ID, condition, source.
```

## 2. Wording rules (practice note)

- One task per instruction; use the imperative; state the work product by name.
- Label and delimit the input data so the model can cite it; ask it to cite IDs.
- Say what to do when information is missing (list it), not only what not to do.
- Give measurable requirements: counts, technique names, coverage criterion, maximum length.
- State terminology to use; add a short glossary for domain terms.
- Do not rely on the model to remember earlier turns; repeat essentials, or put them in the system prompt.

## 3. System prompt and user prompt [GENAI-2.1.3]

| Aspect | System prompt | User prompt |
|---|---|---|
| Defined by | developer or tester | the chat user, for each interaction |
| Visibility | usually not visible or editable by the chat user | visible, forms the immediate context |
| Lifetime | constant through the session; sets the rules for the whole conversation | changes with each turn |
| Typical content | role, context, constraints, general instructions such as tone, domain rules, expected output form, behaviours to avoid | the specific request: instruction, input data, extra context, output format |
| Quality bar | clear and specific about role and constraints | focused and well structured with explicit instructions |

Typical use: set the system prompt once at the start, then send user prompts; the model answers from both together.

Illustrative system prompt for a test assistant (practice note):

```text
You are a test analyst assistant. Work only from material the user provides. Use ISTQB terminology.
Cite the ID of every source element you use. If information is missing or contradictory, list it under
"Open questions" instead of assuming. Answer in the format the user requests; default to tables for
structured content. Never output real personal data; use clearly synthetic values.
```

Illustrative user prompt: "Derive test conditions from US-7 (below). Return the table described in the format section." followed by the labelled input.

## 4. Prompting techniques [GENAI-2.1.2]

| Technique | What it is | Strength | Watch out for |
|---|---|---|---|
| Prompt chaining | the task is split into intermediate steps (several prompts); each result is checked and refined, by a person or automatically, before the next step; each answer informs the next prompt | accuracy on complicated tasks; systematic checking of intermediate output; dynamic interaction | each step needs a defined check; errors carry forward if unchecked |
| Few-shot prompting | the prompt contains examples; none is zero-shot, one is one-shot, several is few-shot | consistent output in a given pattern; the model generalises from the examples | poor or unrepresentative examples are copied; examples bias the content |
| Meta prompting | the model writes or improves prompts, which the tester evaluates and refines; useful when unsure how to word a prompt; the tester and the model co-create | efficiency, prompt optimisation, pairing with the AI | generated prompts must be reviewed and tested |

## 5. Choosing the technique [GENAI-2.2.5]

| Task characteristic | Technique | Typical test tasks |
|---|---|---|
| Complex task needing precision, with human verification at each step | Prompt chaining | test analysis, test design, test automation where each step is checked for functional correctness |
| Repetitive generation with a specific pattern or constrained output format | Few-shot prompting | scenario-style test cases, keyword-driven tests, reports in a fixed layout |
| Flexible, dynamic task, or a new task where the prompt is hard to write | Meta prompting | test report analysis, anomaly detection, drafting prompts for a new test task |

Decision questions (practice note):
1. Does the output need a fixed layout or house style? Add examples.
2. Can one step go wrong without being noticed? Split it and add a check.
3. Do I know how to specify the task? If not, start with meta prompting, then review the generated prompt.
4. Can the task be checked cheaply by a script (format, coverage table)? Automate that check between chain steps.

Combining: meta prompting can produce an initial prompt whose examples you adapt and extend (few-shot); then divide the task into smaller subtasks so intermediate results can be validated (chaining) [CT-GenAI 2.2.5].

Few-shot example guidelines (practice note):
- Use two to five examples; more only when evaluation shows gains.
- Make them correct, because errors are copied; check them against the test basis like any testware.
- Vary them: include a typical case, an edge case and a case where the right answer is "information missing".
- Keep a uniform layout in all examples and in the requested output.
- Mark clearly where an example ends and the real input begins.

Chain design (practice note): for each step define the input, the prompt, the expected output form, the check (person or script) and what happens when the check fails (correct the output, re-prompt, stop). Feed the next step only the corrected output.
