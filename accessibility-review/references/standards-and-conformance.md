# Accessibility standards, levels, legislation and conformance statements

Use at Steps 1 and 7 of the accessibility-review workflow. Sources: CT-UT 1.2.3, 3.1, 3.2. Items marked "(practice note)" go beyond the syllabus.

## 1. What a standard is for [CT-UT 3.2, UTFL-3.2.1]

An accessibility standard bundles user interface guidelines that steer the design of dialogues so that they can be used by people with disabilities. A guideline is a low-level, specific rule that leaves little room for interpretation, so designers apply it consistently. Without such rules it is hard to decide what is "unacceptable" accessibility. Choose by product type:

| Product | Primary standard | Also consider |
|---|---|---|
| Web content (sites, web applications, web documents) | Web Content Accessibility Guidelines (WCAG) | Applicable legislation; ISO 9241-171 for software behaviour |
| Desktop, mobile or embedded software | ISO 9241-171 guidance on software accessibility | Platform and manufacturer guidelines for accessibility and user interface design [UTFL-3.1.1]; WCAG principles for any web view (practice note) |
| Documents and media (practice note) | The relevant document accessibility guidance | Plain-language and captioning practice |

## 2. ISO 9241-171 [CT-UT 3.2.1, UTFL-3.2.1]

- Guidance on the design of interactive software so that it reaches as high a level of accessibility as possible.
- Contains definitions of accessibility terms (for example, a screen reader is assistive technology that lets users operate software without seeing the display) and over 140 guidelines with notes and examples.
- Example guideline (paraphrased): software must expose the name of each interface element, and its relation to other elements, to assistive technology in a documented and stable way. Review implication: check that controls have programmatic names and that these names stay available as the interface changes.

## 3. WCAG [CT-UT 3.2.2, UTFL-3.2.1]

Published by the web accessibility initiative of the main international web standards body. Guidelines make content accessible, chiefly for people with disabilities. Three conformance levels:

| Level | Characteristics (paraphrased) | Syllabus example |
|---|---|---|
| A | High impact on a broad range of users, not tied to one disability; least effect on presentation and business logic; usually the easiest to implement | Text alternatives for non-text content (guideline 1.1.1: every image has an equivalent text alternative in the markup). Keyboard accessible (2.1.1: all functions operable by keyboard or by tools that imitate it, such as speech input, without timing demands on individual keystrokes) |
| AA | Also high impact, sometimes for specific groups, but important; may require changes to presentation or business logic | Distinguishable (1.4.4: text can be enlarged to 200% without assistive technology and without loss of content or function, except captions and images of text) |
| AAA | Often targets improvements for specific groups; may be hard or costly on some platforms, so cost-benefit may justify lower priority | Keyboard accessible with no exceptions (2.1.3) |

Ambition level: the syllabus recommends AA as the target because it covers the most basic requirements and the biggest barriers [CT-UT 1.2.3]. Guidelines written for developers should be in line with legal requirements and the chosen level, be checked for accuracy, and be usable by the developers themselves.

Structure and versions (practice note):
- Success criteria are grouped under four principles: perceivable, operable, understandable, robust. Each criterion has a number (for example 1.4.3), a level and a testable statement.
- The syllabus refers to WCAG 2.0. Later versions exist and add criteria, notably for low vision, touch and mobile use. Ask which version the contract, policy or law cites, and state it. When no version is named, propose the latest published version that the owner agrees to and record the assumption.
- Criterion numbers in references/review-checklist-and-techniques.md follow the 2.0 numbering. Verify them against the version adopted.

## 4. Legislation named in the syllabus [CT-UT 3.2.3, UTFL-3.2.2]

Report what the syllabus says, add no legal conclusions, and ask the owner to confirm applicability.

| Law | Content (paraphrased) | Relevance to review |
|---|---|---|
| Equality Act 2010 (United Kingdom) | Protects against discrimination at work and in wider society. A statutory code of practice treats websites as part of the provision of services. Organisations must take reasonable steps to make a site accessible; "reasonable" is undefined and cost may be weighed | Level A is generally seen as the minimum for meeting the legal obligation, which improves chances in a dispute but is no guarantee; some regard level AA as the minimum for proper accessibility |
| Americans with Disabilities Act (United States) | Prohibits discrimination based on disability; requires private websites to be accessible particularly to blind and visually impaired users; covers places of public accommodation and their goods, services and facilities | A site of such an organisation needs accessible content |
| Rehabilitation Act of 1973, Section 508 (United States) | Federal agencies must make their electronic and information technology accessible when they develop, procure, maintain or use it; employees and the public must get access comparable to others | Applies to federal agencies and, in practice, to their suppliers (practice note) |

Other jurisdictions may have equivalent laws (practice note). Record the jurisdiction as an open question if unknown.

## 5. Stating the target (Step 1) [CT-UT 1.2.3]

A target statement has: product and scope; standard and version; level; applicable legislation (as noted by the owner); techniques and assistive technology the review will use; date of the review.

Template:

```markdown
Target: the registration and checkout journeys of <product> <version>
Standard: WCAG <version> level AA (PROPOSED), plus ISO 9241-171 guidance for the desktop client
Legal context noted: <laws named by the owner>; legal applicability not assessed here
Techniques: keyboard-only, 200% text enlargement, screen reader walkthrough, contrast measurement, automated checker
```

## 6. Stating the result (Step 7)

State what was evaluated and what the result means:

- Scope: pages, screens, flows, platforms, browsers and assistive technology versions.
- Counts per level: criteria passed, failed, not applicable, not tested.
- A conformance claim only for the evaluated scope: "The evaluated journeys do not conform to level AA: n criteria fail." Never write "the product is accessible" or "conforms" for unevaluated parts.
- Known limits: what could not be tested (for example no screen reader available, no running build), what automated checkers cannot judge, and that the review is not a substitute for testing with users who have disabilities.
- Date and version of the product, because accessibility changes with every release (practice note).
