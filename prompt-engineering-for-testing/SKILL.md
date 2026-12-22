---
name: prompt-engineering-for-testing
description: Writes, tests and refines prompts that make a generative AI (LLM) produce useful testware for each test activity. Builds structured prompts from the six components (role, context, instruction, input data, constraints, output format), separates system prompts from user prompts, selects prompt chaining, few-shot prompting or meta prompting, gives prompt patterns for test analysis, test design and implementation, automated regression testing and test monitoring and control, and evaluates prompt versions on a fixed input set with GenAI metrics, A/B comparison and iterative refinement. Use when asked to "write a prompt for test cases", "prompt to generate acceptance criteria", "improve this prompt", "which prompting technique", "system prompt for a test assistant", "few-shot examples" or "how good is this prompt". Reviewing the generated output is done by ai-testware-review.
metadata:
  summary: "Writes, evaluates and refines structured prompts that make a generative AI produce good testware for each test activity."
  title: "Prompt Engineering for Testing"
  activity: "AI & testing"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CT-GenAI v1.1"
  glossary: "ISTQB Glossary terminology"
---
# Prompt Engineering for Testing

Design the prompt, not only the request. A good prompt raises the chance that a generative AI tool performs a test task accurately and efficiently and returns useful results. This skill builds a structured prompt for a given test task, chooses the prompting technique that fits the task, tests the prompt on a fixed set of inputs, and refines it from measured results. It treats a prompt as a work product that is versioned, evaluated and reused.

Citations in square brackets name a learning objective (for example [GENAI-2.1.1]) or a syllabus section (for example [CT-GenAI 2.2.5]). Statements marked "(practice note)" are practical guidance added beyond the syllabus.

## When to use

- A user asks for a prompt, a system prompt or a prompt template for test analysis, test case design, test data, test scripts, regression test maintenance, test reports or test monitoring.
- An existing prompt gives incomplete, inconsistent, off-format or invented results and must be improved.
- The user must choose between prompt chaining, few-shot prompting and meta prompting, or combine them.
- Several prompt versions must be compared, or a team wants a shared prompt library with evidence of quality.
- A test assistant or an LLM-powered test tool needs a well-designed system prompt.

## When not to use

- Generated test cases, scripts, data or reports must be checked for hallucination, reasoning errors, bias, privacy or security problems → use **ai-testware-review**. It also maps findings to prompt fixes; this skill designs and evaluates the prompt.
- The task needs the test techniques themselves, not the prompt (equivalence partitioning, boundary values, decision tables) → use **test-design**; use **test-analysis** to derive test conditions.
- A system that contains AI is itself the test object → use **ai-system-testing**.
- Scenario text in a specific format is wanted without any AI involvement → use **bdd-scenarios**.

## Inputs

Required: the test task and the input data the model will work from.

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Test task and test activity (analysis, design and implementation, regression automation, monitoring and control) | Steps 1, 6 | Infer from the request and state it |
| Test basis and other input data (user stories, acceptance criteria, wireframes, code, existing tests, logs) | Steps 2, 3 | Write the prompt with placeholders and list the data each placeholder needs |
| Target model and interface: chat, programming interface or test tool; can a system prompt be set | Step 4 | Assume a chat interface with an editable system prompt |
| Organisation templates, glossary, conventions, example work products | Steps 3, 5 | Create neutral examples and mark them as examples to replace |
| Success criteria and risk level of the output | Steps 1, 7 | Choose the metrics in step 1 and ask for confirmation; assume medium risk |
| Ability to send prompts to a model | Steps 7, 8 | Design only: deliver the prompt and the evaluation plan; mark every result "not measured" |

Never stall on missing information (practice note). Record each gap as an assumption (A-n) and continue. Never place real personal data, credentials or confidential material in a prompt that leaves the organisation's controlled environment; use synthetic or anonymised data (practice note, see ai-testware-review for privacy and security checks).

## Workflow

### 1. Define the task, the work product and the bar [GENAI-2.2.1, GENAI-2.2.2, GENAI-2.2.3, GENAI-2.2.4]

- Name the test activity and the work product: for test analysis, test conditions, acceptance criteria or coverage analysis; for test design and implementation, test cases, test data, scripts or a schedule; for automated regression testing, keyword-driven scripts, impact analysis, adapted scripts or report analysis; for monitoring and control, metrics, summaries or completion reports [CT-GenAI 2.2].
- State the quality bar as the metrics that matter for this task (step 7), and the risk of the output: the higher the risk, the more human verification each step needs. GenAI can make mistakes, so the output is checked in proportion to risk [CT-GenAI 2.2.3].
- Decide what the model must not do (invent data, go beyond the test basis, produce personal data) and keep it for step 3.

### 2. Prepare the input data [GENAI-2.2.1, GENAI-4.1.2]

- The quality and relevance of the input data decide the accuracy and precision of the output [CT-GenAI 2.2.1]. Collect the test basis with element IDs, constraints on fields, business rules, wireframes or screenshots, existing test cases or logs, and a few example outputs.
- Trim to what the task needs; label each part so the prompt can refer to it (practice note).
- If the material is large or changes often, supply it by retrieval-augmented generation: documents are split into chunks, encoded and retrieved by similarity so the answer is grounded in the latest specifications and existing test data [GENAI-4.1.2]. Check what was retrieved before trusting an answer that depends on it.

### 3. Write the structured prompt [GENAI-2.1.1]

Use the six components; templates and weak-versus-strong examples are in references/prompt-components-and-techniques.md section 1.

| Component | Content for a test task |
|---|---|
| Role | the perspective: tester, test analyst, test manager, test automation engineer |
| Context | test object, functionality under test, test level, background that determines the test conditions |
| Instruction | a clear, imperative, concise task with its requirements (name the test technique and coverage criterion when relevant) |
| Input data | the material from step 2, delimited and labelled |
| Constraints | how to apply the instruction to the input: stay inside the test basis, list what is unclear instead of guessing, data rules, length |
| Output format | structure, fields, table or schema, so the answer can be checked and reused |

### 4. Split into system prompt and user prompt [GENAI-2.1.3]

- The system prompt is set by the developer or tester, guides overall behaviour, is normally invisible to the chat user and stays constant for the session. Put the stable parts there: role, context, general constraints, tone, domain rules and expected output form.
- The user prompt is the specific request that changes with each interaction. Keep it focused and structured: explicit instruction, relevant extra context, input data and output format.
- When the interface offers no system prompt, put the stable parts first in the first user message (practice note).

### 5. Select the prompting technique [GENAI-2.1.2, GENAI-2.2.5]

| Task characteristic | Technique | Use |
|---|---|---|
| Complex, needs precision, steps can be verified | Prompt chaining | split into subtasks; check and correct each result before the next prompt |
| Repetitive, or output must follow a fixed pattern | Few-shot prompting | add several examples (one example is one-shot; none is zero-shot) |
| Flexible, new or hard-to-specify task | Meta prompting | ask the model to draft or improve the prompt, then review and refine it yourself |

Techniques combine: draft the prompt by meta prompting, adapt and enrich its examples (few-shot), then split the task into verifiable stages (chaining) [CT-GenAI 2.2.5]. Record the choice and why.

### 6. Apply the pattern for the test activity [GENAI-2.2.1, GENAI-2.2.2, GENAI-2.2.3, GENAI-2.2.4]

Use the prompt patterns in references/prompt-patterns-per-test-activity.md for test analysis, test design and implementation, automated regression testing, and test monitoring and control. For design tasks name the test technique and the coverage criterion in the instruction, ask for a coverage table, and check completeness in a second prompt of the chain (practice note).

### 7. Test the prompt on an evaluation set [GENAI-2.3.1]

- Build a fixed evaluation set (practice note): typical inputs, edge cases, and trap inputs with missing or contradictory information, each with a reference answer written or approved by an expert.
- Select the metrics from the syllabus list that fit the task: accuracy, precision, recall, relevance and contextual fit, diversity, execution success rate, time efficiency, or task-specific ones. The measurements for a prompt version are in references/prompt-evaluation-and-refinement.md section 1.
- Because output is non-deterministic, the metrics must rest on enough runs. Run every version several times per input and report mean and range (practice note: at least five runs).
- Measure by manual review or automatically against the reference. Check each generated artefact against the test basis with **ai-testware-review** before using it.

### 8. Refine and compare versions [GENAI-2.3.2]

- Techniques: iterative prompt modification (add context, adjust terminology); A/B testing of prompt versions on the same inputs and metrics; output analysis to see which errors or inconsistencies with the test basis occur; tester feedback on usefulness and level of detail; adjusting length and specificity (more context sometimes helps, sometimes a shorter prompt generalises better).
- Change one thing per version so that the effect is attributable (practice note). Keep a refinement log: version, change, reason, metrics, decision.
- Accept a version only if it improves the target metric without lowering another that matters (practice note).
- Share accepted prompts and lessons in a prompt library; sharing standardises quality and spreads learning [CT-GenAI 2.3.2].

### 9. Deliver the prompt package and plan its operation [GENAI-4.1.3, GENAI-4.2.1, GENAI-4.2.2]

- Deliver the final system and user prompts, the technique rationale, the evaluation evidence, known limits and the human verification step required before use.
- If the prompt will run inside an LLM-powered agent or tool, keep humans in the loop for critical tasks, because agents share the risks of hallucination, reasoning errors and bias [GENAI-4.1.3]. Version the prompt with the tool, and review prompt changes like code changes (practice note; operating LLMs is part of LLMOps [GENAI-4.2.2]).
- If repeated refinement cannot reach the needed output format or terminology, note fine-tuning of a language model on the organisation's own examples as an option and its cost [GENAI-4.2.1].

## Output format

One Markdown document per prompt. Put prompt text in fenced blocks so it can be copied exactly.

````markdown
# Prompt package — <test task>

## Summary
- Test activity and work product: ...
- Technique(s): chaining / few-shot / meta prompting — <reason>
- Versions evaluated: <n>; selected version: <vN>
- Result of selected version: <metric> = <mean> (range <min>–<max>, <n> runs, <n> inputs)
- Status: AI-generated draft; outputs must be reviewed (ai-testware-review) before use

## 1. Task and success criteria
- Task, test level, risk level, metrics and targets

## 2. Input data plan
| Part | Source | Delivery (pasted / retrieved) | Sensitive data handled |
|---|---|---|---|

## 3. Prompt
### System prompt
```text
<role, context, general constraints, output expectations>
```
### User prompt template
```text
<instruction, input data placeholders, constraints, output format>
```
### Chain (if prompt chaining)
1. <step prompt> → <check before next step>

## 4. Technique rationale
- Why this technique or combination; alternatives rejected

## 5. Evaluation
| Version | Metric | Mean | Range | Runs | Inputs |
|---|---|---|---|---|---|
- Evaluation set description and reference answers

## 6. Refinement log
| Version | Change | Reason | Metric effect | Decision |
|---|---|---|---|---|

## 7. Usage notes and limits
- Human verification steps, known failure patterns, data restrictions

## Assumptions & open questions
- **A-1**: <assumption>. Affects: <step>
- **Q-1**: <question>. Blocking: yes / no
````

## Quality checks before you finish

- [ ] The prompt has all six components, each identifiable, and the instruction names the work product.
- [ ] Stable content sits in the system prompt and task-specific content in the user prompt.
- [ ] The technique choice follows the task characteristic and is justified.
- [ ] Constraints tell the model to stay within the test basis and to list unknowns instead of inventing details.
- [ ] The output format is specific enough to check against the test basis (IDs, fields, tables).
- [ ] Few-shot examples are correct, varied, consistent with each other and replaceable placeholders are marked.
- [ ] Evaluation used a fixed input set with references, several runs per input, and reports mean and range; results not measured are said to be not measured.
- [ ] Each refinement changed one thing and is logged with its metric effect.
- [ ] No real personal data, credentials or confidential material appears in the prompt or the examples.
- [ ] After the title line, the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Task, work product, bar | CT-GenAI 2.2 | GENAI-2.2.1, GENAI-2.2.2, GENAI-2.2.3, GENAI-2.2.4 |
| 2 Input data | CT-GenAI 2.2.1, 4.1.2 | GENAI-2.2.1, GENAI-4.1.2 |
| 3 Structured prompt | CT-GenAI 2.1.1 | GENAI-2.1.1 |
| 4 System and user prompt | CT-GenAI 2.1.3 | GENAI-2.1.3 |
| 5 Technique selection | CT-GenAI 2.1.2, 2.2.5 | GENAI-2.1.2, GENAI-2.2.5 |
| 6 Patterns per test activity | CT-GenAI 2.2.1 to 2.2.4 | GENAI-2.2.1, GENAI-2.2.2, GENAI-2.2.3, GENAI-2.2.4 |
| 7 Evaluate with metrics | CT-GenAI 2.3.1 | GENAI-2.3.1 |
| 8 Refine and compare | CT-GenAI 2.3.2 | GENAI-2.3.2 |
| 9 Package and operation | CT-GenAI 4.1.3, 4.2.1, 4.2.2 | GENAI-4.1.3, GENAI-4.2.1, GENAI-4.2.2 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **ai-testware-review**: use it on every output the prompt produces, and to turn review findings into prompt fixes; it also holds the full evaluation metric definitions.
- **test-analysis**: the ISTQB method that the analysis prompts should reproduce: test conditions from a test basis, with defects found in it.
- **test-design**: the techniques and coverage criteria that design prompts must name, and the standard to check generated test cases against.
- **bdd-scenarios**: the scenario format and quality rules to put into few-shot examples for scenario generation.
- **ai-system-testing**: use it when the AI-based system, not the testware, is what you test.

## References

Read a reference only at the step named.

| File | Read when |
|---|---|
| references/prompt-components-and-techniques.md | Steps 3 to 5: component templates, weak versus strong examples, system and user prompt split, technique selection and combination. |
| references/prompt-patterns-per-test-activity.md | Step 6: prompt skeletons and chains for test analysis, test design and implementation, regression automation, monitoring and control. |
| references/prompt-evaluation-and-refinement.md | Steps 7 to 9: evaluation set, metric measurement, A/B comparison of prompt versions, refinement log, prompt library entry, operation notes. |
