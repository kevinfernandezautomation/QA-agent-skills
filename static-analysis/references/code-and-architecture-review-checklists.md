# Code and architecture review checklists

Read this at step 5. The syllabus gives a checklist for code reviews and one for architectural designs, and says checklists are examples to customise for the organisation and the project [CTAL-TTA 5.2]. The wording below is paraphrased. Add language-specific items and common anti-patterns, which are especially helpful to less experienced developers [CTAL-TTA 5.2.2]. Content marked "(practice note)" goes beyond the syllabi. If the organisation supplies its own checklist, use that one and keep this one as a cross-check.

How to use a checklist:
- Answer each item per unit: yes, no (with location), or not applicable (with reason).
- Checklists remind reviewers what to check and make the review impersonal: the same list is used for every review [CTAL-TTA 5.2]. Do not use the results to judge people (practice note).
- Add every anomaly you find that no item covers.

## 1. Code or pseudo-code checklist [TTA-5.2.2]

### Structure
- Does the code implement the design completely and correctly?
- Does it follow the coding standard, and is its style and layout consistent?
- Is there code that is never called, never reachable, or left over from stubs and test routines?
- Could any code be replaced by a call to an existing reusable component or library function?
- Are there repeated blocks that should become one routine?
- Is storage used efficiently, and are named constants used instead of unexplained literal numbers and strings?
- Is any module so complex that it should be restructured or split?

### Documentation
- Are comments clear, easy to maintain and consistent with what the code does?
- Does the documentation follow the applicable standard?

### Variables
- Are all variables declared with meaningful, consistent names?
- Are there redundant or unused variables?

### Arithmetic operations
- Is equality comparison of floating-point values avoided?
- Does the code prevent or control rounding errors?
- Are operations that combine numbers of very different magnitude avoided?
- Are divisors checked for zero or for values too close to zero?

### Loops and branches
- Is every loop, branch and logical construct complete, correct and nested the right way?
- Is every case of an if-else chain or case statement handled, including the else or default part?
- Is the loop termination condition obvious and always reachable?
- Are loop indices initialised just before the loop and left untouched inside it?
- Could statements that do not depend on the loop move outside it?
- Are the most frequent cases tested first in a chain of conditions (practice note: only where that does not change the logic)?

### Defensive programming
- Are indices, pointers and subscripts checked against array, record or file bounds?
- Are imported data and input arguments checked for validity and completeness?
- Are all output variables assigned?
- Does each statement operate on the intended data?
- Is every memory allocation released?
- Are timeouts or error traps used when accessing external devices?
- Are files checked for existence before access?
- Are all files and devices left in the correct state when the program ends?

## 2. Architecture checklist starter [TTA-5.2.1]

Use the checklist provided with the review where there is one. If none is given, this starter list is a practice note: select the items that fit the architecture and add system-specific ones.

| Topic | Questions |
|---|---|
| Structure and dependencies | Are components, responsibilities and interfaces clearly defined? Are there cyclic dependencies or components that know too much about each other? |
| Resource handling | Are scarce resources such as connections or threads pooled or limited? Are they released on every path? |
| Load and scale | How is work distributed? What happens as load grows? Where are the single points of contention? |
| Caching and data freshness | What is cached, for how long, and what invalidates it? |
| Concurrency and transactions | How are concurrent updates ordered? What happens when a transaction fails half way? |
| Data and replication | Where is the authoritative copy? How are replicas kept consistent? Is analytical load isolated from transactional load? |
| Client and server split | Which processing runs on the client and which on the server, and why? What can a client alter? |
| Security | Where are identity, authorisation, input validation and data protection enforced? Is the design robust against misuse of interfaces? |
| Error handling and logging | How are failures detected, reported and recovered? Is enough logged to diagnose failures without exposing sensitive data? |
| Testability and maintainability | Can components be tested in isolation? Can parts be changed without touching others? |

Reviewing an architecture also means checking how each element interacts with the others: whether the items to be integrated are ready, whether their dependencies are documented, and whether data exists to test the integration points [CTAL-TTA 5.1].
