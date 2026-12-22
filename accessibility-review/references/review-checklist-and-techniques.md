# Accessibility review checklist and techniques

Use at Steps 4 and 5 of the accessibility-review workflow. The syllabus (CT-UT 1.2.3, 3.2.2, 4.2.2) requires reviewing against the guidelines of a recognised standard and names text alternatives, keyboard operability and resizable text as examples. Everything else in this file is a practice note: a working checklist built on the principles of the web accessibility guidelines, numbered after WCAG 2.0. Check numbers and levels against the version the owner adopted; later versions add criteria.

## 1. How to use it

- Take the rows at or below the target level (A for level A; A and AA for level AA). Mark each row per location as pass, fail, not applicable or not tested.
- "Running" means you can operate the product; "static" means you only have markup, source, design files or documents.
- Findings must name the criterion. A barrier that matches no row is an expert finding and is labelled so [UTFL-4.2.2].

## 2. Perceivable: content can be seen, heard or otherwise perceived

| Criterion (level) | Check | Running | Static |
|---|---|---|---|
| 1.1.1 Non-text content (A) | Every image, icon, control image and chart has an equivalent text alternative; decorative items are ignored by assistive technology | Read the page with a screen reader; turn images off | Look for missing or meaningless alternative text; empty alternatives only on decorative items |
| 1.2.1 to 1.2.3 Time-based media (A); 1.2.4, 1.2.5 (AA) | Prerecorded video has captions and an audio description or alternative; live video has captions; audio-only has a transcript | Play the media; check captions exist and match | Check that caption tracks and transcripts are present |
| 1.3.1 Information and relationships (A) | Structure shown visually (headings, lists, tables, form groups, labels) is also in the markup | Navigate by headings, lists and landmarks | Check for real heading, list, table header and label elements instead of styled text |
| 1.3.2 Meaningful sequence (A) | Reading order in the markup makes sense | Read linearly with a screen reader | Compare source order with visual order |
| 1.3.3 Sensory characteristics (A) | Instructions do not rely only on shape, position, colour or sound ("click the green button") | Read the instructions | Search the instruction text |
| 1.4.1 Use of colour (A) | Colour is not the only way to show state, error or required fields | View in greyscale; check forms and charts | Check that state has text, an icon or a pattern as well |
| 1.4.2 Audio control (A) | Audio that plays automatically for over three seconds can be paused or silenced | Load the page | Check autoplay attributes |
| 1.4.3 Contrast, minimum (AA) | Text against its background has at least 4.5:1 contrast, or 3:1 for large text | Measure with a contrast tool, in all states | Compute from colour values in styles |
| 1.4.4 Resize text (AA) | Text enlarges to 200% without assistive technology, with no loss of content or function [CT-UT 3.2.2] | Zoom text to 200%; look for clipping and overlap | Check for fixed-size containers and units |
| 1.4.5 Images of text (AA) | Real text is used rather than images of text, except logos | Try selecting text | Check for text inside images |

## 3. Operable: all functions can be used without a mouse or exact timing

| Criterion (level) | Check | Running | Static |
|---|---|---|---|
| 2.1.1 Keyboard (A) | All functions work from the keyboard alone, without keystroke timing [CT-UT 3.2.2] | Unplug the pointer; tab through everything; use menus, dialogs, custom controls | Look for click-only handlers and non-interactive elements acting as buttons |
| 2.1.2 No keyboard trap (A) | Focus can always be moved away with the keyboard | Tab into and out of widgets, dialogs and embedded content | Review focus handling in dialogs and scripts |
| 2.2.1 Timing adjustable (A); 2.2.2 Pause, stop, hide (A) | Time limits can be extended or turned off; moving, blinking or auto-updating content can be paused | Wait through session time-outs and carousels | Check time-out and auto-refresh logic |
| 2.3.1 Three flashes (A) | Nothing flashes more than three times a second | Watch animations and videos | Check animation settings |
| 2.4.1 Bypass blocks (A) | A way to skip repeated blocks (skip link or landmarks) | Tab from the top of a page | Check skip links and landmark elements |
| 2.4.2 Page titled (A) | Each page has a descriptive title | Check titles | Check title elements |
| 2.4.3 Focus order (A) | Tab order follows a meaningful sequence | Tab through | Check element order and tab index values |
| 2.4.4 Link purpose (A) | Link text or its context tells the target | List links out of context | Check link texts for "click here" |
| 2.4.5 Multiple ways (AA); 2.4.6 Headings and labels (AA) | More than one way to find pages; headings and labels describe their content | Use navigation, search, site map | Review headings and labels |
| 2.4.7 Focus visible (AA) | The keyboard focus is visible at all times | Tab and watch | Check that outlines are not removed without a replacement |

## 4. Understandable: content and operation are predictable and errors are handled

| Criterion (level) | Check | Running | Static |
|---|---|---|---|
| 3.1.1 Language of page (A); 3.1.2 Language of parts (AA) | The language is declared for the page and for passages in another language | Listen with a screen reader | Check language attributes |
| 3.2.1 On focus (A); 3.2.2 On input (A) | Moving focus or entering a value does not change context unexpectedly | Tab through; change selects and checkboxes | Review change handlers |
| 3.2.3 Consistent navigation (AA); 3.2.4 Consistent identification (AA) | Repeated navigation keeps its order; the same function has the same name | Compare pages | Compare templates and labels |
| 3.3.1 Error identification (A); 3.3.3 Error suggestion (AA) | Errors are identified in text and describe the fix | Submit invalid and empty forms | Review validation messages |
| 3.3.2 Labels or instructions (A) | Every input has a label or instruction | Tab through form fields | Check label association |
| 3.3.4 Error prevention for legal, financial, data (AA) | Submissions can be reversed, checked or confirmed | Walk through payment or deletion | Review confirm and undo steps |

## 5. Robust: content works with assistive technology

| Criterion (level) | Check | Running | Static |
|---|---|---|---|
| 4.1.1 Parsing (A) | Markup is well-formed with unique identifiers | Run a markup validator | Validate |
| 4.1.2 Name, role, value (A) | Custom controls expose name, role and state to assistive technology, and changes of state or value are announced; compare with the ISO 9241-171 guideline on making names available [CT-UT 3.2.1] | Operate each control with a screen reader; read the accessibility tree | Check semantic elements and accessible-name attributes on custom components |

## 6. Techniques to plan (Step 4)

| Technique | Finds | Limit |
|---|---|---|
| Keyboard-only walkthrough | Operability, focus order, traps, visible focus | Does not show how a screen reader announces content |
| Screen reader walkthrough (more than one if possible) | Names, roles, structure, reading order, announcements | Needs skill; results differ per reader and browser |
| Zoom and text enlargement, narrow viewport | Resize and reflow failures | Visual judgment |
| Contrast and colour checks, greyscale view | Contrast, colour-only information | Needs real colour values in all states |
| Accessibility tree and markup inspection | Missing names, roles, labels, structure | Static; does not prove behaviour |
| Automated checker | Part of the structural failures quickly and repeatably | Cannot judge meaning, such as whether alternative text is accurate; never use a pass as a conformance claim |
| Sessions with users with disabilities | Real barriers; think aloud; tasks aimed at concerns [CT-UT 1.2.3] | Needs recruitment and consent; small samples |

## 7. Review sequence for one journey (practice note)

1. Run the automated checker on each page state; list but do not trust a clean result.
2. Keyboard walkthrough of the whole journey, including error states and dialogs.
3. Screen reader walkthrough of the same journey.
4. Zoom to 200% and a narrow viewport; check contrast on every state of the key controls.
5. Walk forms with invalid input; check error messages and labels.
6. Check media, motion and time limits.
7. Record results per criterion; attach evidence; note what was not tested.
