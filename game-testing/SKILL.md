---
name: game-testing
description: Plans and designs tests for video games across their six game-specific areas - game mechanics (gameplay and non-gameplay, core and meta, client and server, game state, save and load), graphics (models, textures, collisions, lighting, animation, effects), sound (effects, speech, music, mix, integration), game levels, game controllers and input devices, and localization with internationalization. Sets priorities from the chance that players meet a defect and its effect on players and the owning company, and picks checklists, exploratory testing, playtests and tools per development stage. Use when asked to "test a game", "write a game test plan", "test the game mechanics", "graphics bugs", "sound defects", "level or map testing", "controller testing", "localization testing", "playtest plan" or "game QA checklist". Gambling products belong to a different skill.
metadata:
  title: "Game Testing"
  activity: "Industry & platform"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CT-GaMe v1.0.1"
  glossary: "ISTQB Glossary terminology"
  summary: "Plans game tests for mechanics, graphics, sound, levels, controllers and localization, ranked by player impact and stage."
---
# Game Testing

Plan and design the testing of a video game so that the game-specific areas get the right approach at the right development stage: mechanics, graphics, sound, levels, controllers and localization. The skill turns a game description into prioritised test conditions, an approach per area (checklist, exploratory session, playtest, technical check), the roles that must take part and the tools that help. It treats a game as software; genre and number of players do not change the approach [GAME-1.1.1].

Citations in square brackets name a learning objective (for example [GAME-2.2.4]) or a syllabus section (for example [§3.2]). Statements marked "(practice note)" are practical guidance added beyond the syllabus.

## When to use

- A user asks how to test a game, a build, a feature, a level, an update or a localized version.
- A game test plan, test conditions, checklists, exploratory charters or a playtest plan are needed.
- A user asks what could go wrong in mechanics, graphics, sound, levels, controllers or translations, or which defects are typical there.
- A user needs to decide who tests what (tester, game designer, artist, audio designer, level designer, translator, UX specialist) and with which tools.

## When not to use

- Gambling, wagering and lottery products, including casino games with real-money outcomes: a game in this sense is software for play, not gambling → **gambling-system-testing** [GAME-1.1.1].
- Detailed performance test design (load profiles, measurements) → **performance-testing**; the findings of this skill only tell where performance tests are needed.
- Usability evaluation methods in depth → **usability-testing**; a deep exploratory session design → **exploratory-testing**.
- Writing defect reports after a failure → **defect-reporting**.

## Inputs

Required: a description of the game or build (genre, platforms, what is to be tested). Everything else sharpens the result.

| Input | Used in | If missing: record an assumption and continue (practice note) |
|---|---|---|
| Game design document and mechanics specification | Steps 3, 6 | Derive mechanics from the description; mark them "unspecified" and prefer exploratory approaches |
| Platforms, architecture (client, server), monetisation | Steps 1–3 | Assume the common platform and a client-server game if players interact online |
| Lifecycle stage and available builds | Steps 1, 9 | Assume production stage |
| Art and audio specifications, asset limits | Steps 4, 5 | Test against visible consistency only and list the missing limits as open questions |
| Level or map list and level metrics | Step 6 | Test against the metrics visible in play |
| Controllers supported, platform-owner requirements | Step 7 | Assume the standard controller of each platform; list the owner requirements as an open question |
| Target locales, reference localization, glossary | Step 8 | Treat the source language as reference and the locale list as unknown |
| Defect history | Step 2 | Use typical defect areas from Step 2 |

Execution mode (practice note). If you can run a build, an editor or scripts, execute the checks that are objective (file and resource checks, log reading, repeatable input sequences, string comparison, frame and memory measurements) and report observed results with exact reproduction steps. Judgements about fun, look, sound quality, difficulty and cultural fit need human players or native speakers: design the session and the questions, but never claim to have judged them. If you can only read documents, produce test conditions, checklists and charters and mark each expected result as "from the specification".

## Workflow

### 1. Frame the product, the stage and the roles

- Record platforms (computer builds, web, mobile, console), single or multiplayer, the client-server split, monetised features, controllers and target markets [GAME-1.1.1].
- Name the lifecycle stage and its test work: concept (review vision and concept documents, test strategy, draft plan), pre-production (prototype with core mechanics, review of requirements, plan and schedule), production (alpha and beta; checklists, test conditions, functional and non-functional tests, integration, system and acceptance testing, confirmation and regression testing), post-production (updates, regression) [GAME-1.3.1].
- List the roles involved in testing and decisions: business owner, project manager, analyst, developer, game designer, tester, and the specialists named in later steps [GAME-1.2.1].
- Remember that testing is not playing: the tester checks the game against requirements, repeats the same situations and may not represent the target players; real play happens mainly in playtests [GAME-1.1.5].

### 2. Assess game-specific risks and set priorities

- Check the specific product risks: unfair advantage by cheating, success that depends on subjective player and critic opinion, multiplatform differences (each update on every platform; console owners' proprietary requirement lists; special development units), and the difficulty of predicting whether mechanics work in play [GAME-1.1.2].
- Add typical game defects as test ideas: graphics and animation faults, broken physics of the game world, artificial intelligence faults, plot inconsistencies, interface elements acting wrongly (floating cars, characters that do not attack). They are easy to see but hard to reproduce, so the report needs exact steps [GAME-1.1.3].
- Plan negative testing: players look for unintended routes and exploits, for example walking through a wall, or stacking boxes to skip a fight. In monetised games exploits also reduce income [GAME-1.1.3].
- Rank each test or area by two questions: how likely are players to meet a defect here, and what does it do to players and to the owner? Defects in the first session or tutorial usually matter more than defects at the fiftieth hour. Group defects into clusters (graphics, sound, localization, client-server, hardware) and fix causes, not single symptoms [GAME-1.1.4].
- Because full coverage of objects, events and combinations is impossible, state what is deliberately not covered.

### 3. Test the game mechanics

- Classify every mechanic on three axes: gameplay or non-gameplay, core or meta, client, server or client-server [GAME-2.1.1]. Use the class to choose the approach [GAME-2.1.2, GAME-2.1.3, GAME-2.1.4].
- Review the mechanics documentation: completeness, compliance with reality, structure and navigation. Look for missing rules, mechanics that clash with others, unfinished descriptions and balance problems [GAME-2.2.3].
- Design the tests by stage: prototype (functional correctness, interest, attractiveness of core mechanics), production (test conditions and checklists for maximum coverage, exploratory and ad hoc testing for interactions, resource use, freezes, frame rate, compatibility, server performance), beta (meta mechanics with many players, A/B comparisons), after release (reported defects, new mechanics) [GAME-2.2.1, GAME-2.2.2].
- Cover the game state: visible and hidden parameters, whether the game uses the real values, and every save and load type of the game [GAME-2.2.4]. Choose depth by whether the character changes during play.
- Look for the three defect types: functional, recognisability (missing or confusing feedback) and effectiveness in context [GAME-2.1.5]. Details: `references/mechanics-and-levels.md`.

### 4. Test graphics

- Cover the areas: levels, models (2D, 3D, generated imagery), textures, collisions and hitboxes, animation, effects, scene lighting [GAME-3.1.1].
- Use the three approaches: artistic testing (intended look, with artists), technical testing (polygon, texture and LoD limits, resource completeness, client logs, size and performance) and gameplay testing (health points, collision against visual model) [GAME-3.2.1, GAME-3.2.2, GAME-3.2.3].
- Map checks to the production stage of each asset (mock-up, geometry, texturing, LoD and collision review, export, map placement, effects, playtest, map validation) [GAME-3.3.1].
- For games with a historical setting add historical accuracy checks (characters, architecture, equipment, events) and decide whether authenticity or accuracy is the goal [GAME-3.3.2].
- Search for the defect classes of the reference [GAME-3.1.2] and name the tools that help: engine editors, frame capture and analysis tools, route scripts [GAME-3.4.1]. Details: `references/graphics-and-sound.md`.

### 5. Test sound

- Identify the sound types of the game (music, effects, character sounds, speech, ambient) and technologies in use (occlusion, reverberation, binaural audio, sound areas) [GAME-4.1.1].
- Plan for the three defect categories: no sound, wrong sound, incorrect playback, and for known causes [GAME-4.2.1, GAME-4.2.2].
- Combine formal checks (presence, correctness, volume, integrity of every audio file) with informal ones (realism, atmosphere); cover content-auditory testing, the mix and the mastered music [GAME-4.3.1, GAME-4.3.2, GAME-4.3.3].
- Plan the stages: creators test samples first, the tester then checks the integrated result (switches, volume, naming and folders, source positions and reach, performance, different audio systems) [GAME-4.4.1, GAME-4.4.2, GAME-4.4.3].
- Define the procedure per sound object (for example every sound of a new weapon) and the editor tools to use [GAME-4.4.4, GAME-4.5.1]. Details: `references/graphics-and-sound.md`.

### 6. Test game levels

- List the components of each level: structural geometry, environment objects, lighting, sound, and the hidden functionality settings (spawn points, win and loss conditions, save points, triggers, interactive objects, physical shell) [GAME-5.1.1].
- Derive test ideas from the level defect classes: geometry traps, inaccessible places, unclear goals, imbalance, inappropriate restrictions, narrative breaks, colour coding changes [GAME-5.1.2].
- Match tests to the level stage: block-out prototype (playtests, experience-based testing against the character metrics), art block-out (retest that art did not break play), final version (performance and compatibility on devices, collision walk-arounds) [GAME-5.2.1].
- Assign responsibilities: level designer, artist, tester; the tester's final check is that every object has a physical model, there are no invisible obstacles and the player cannot leave the map [GAME-5.2.2].
- Name the tools: level editors, engine functions for test configuration, switching textures off to find impassable places [GAME-5.3.1]. Details: `references/mechanics-and-levels.md`.

### 7. Test game controllers

- Classify the supported devices as typical or specialised and note their application [GAME-6.1.1, GAME-6.1.2, GAME-6.1.3].
- Derive test conditions: connect and disconnect, low battery, manufacturer and interface support, several controllers, non-trivial use, vibration [GAME-6.2.1]. Add the test types: functional, security, ergonomics, compliance with layout conventions and owner requirements, fairness of aim assistance.
- Search for the known defect causes: outdated driver, incompatible model, faulty device or batch, gameplay that contradicts the instructions, missing tips after a controller switch [GAME-6.1.4].
- Divide the work: UX specialists, testers and game designers [GAME-6.2.2]; choose capture and input-display tools [GAME-6.3.1]. Details: `references/controllers-and-localization.md`.

### 8. Test localization

- State the objective and separate internationalization (preparation by developers) from localization (adaptation to a region) [GAME-7.1.1, GAME-7.1.3].
- Cover the localization testing stages: translation testing, compliance testing (age ratings, currency and exchange rules, regional law), colours and symbols, regional keyboard layouts, availability of third-party integrations [GAME-7.1.2].
- Run the localization process: preliminary stage (documents, glossary, previous version, defect tool), regional and cultural checks, linguistic test, interface, functionality, audio and video [§7.3.2].
- Choose full localization testing for a new locale and partial testing for text changed after an update [GAME-7.3.1].
- Classify the localization type being tested (box, interface, text, voice, graphic, deep adaptation) and set the test scope to it [GAME-7.3.2].
- Use the defect classes and causes (technical, translation, cultural adaptation, legal) to derive checks [GAME-7.2.1]. Assign translator, editor, writer and localization tester tasks [GAME-7.3.3] and pick comparison tools [GAME-7.4.1]. Details: `references/controllers-and-localization.md`.

### 9. Schedule, assign and close the plan

- For each test condition fix the approach (test conditions and checklists, exploratory or ad hoc session, playtest, technical check, tool run), the stage, the owner role and the priority from Step 2.
- Use experience-based techniques where requirements are not final (level prototypes, interaction of mechanics) [GAME-5.2.1, GAME-2.2.1].
- State coverage in countable terms (practice note): test conditions with at least one executed test ÷ test conditions; areas by platform matrix; locales tested; checklist items checked.
- Record what needs human judgement and who provides it. Then write the output.

## Output format

```markdown
# Game test approach — <game or build>

## Summary
- Product, platforms, architecture, stage: <...>
- Test conditions: <n> (mechanics <n>, graphics <n>, sound <n>, levels <n>, controllers <n>, localization <n>)
- Sessions: <n> exploratory charters, <n> playtests, <n> technical checks
- Top risks and priorities: <...>
- Not covered and why: <...>
- Status: AI-generated draft; judgements on fun, look, sound and culture need human testers

## 1. Product, stage and roles
## 2. Risks and priorities
| Risk or area | Likelihood players meet a defect | Impact on players and owner | Priority |
## 3. Mechanics
## 4. Graphics
## 5. Sound
## 6. Levels
## 7. Controllers
## 8. Localization
(Sections 3–8 each hold a classification line and this table.)
| ID | Test condition | Test basis | Approach | Stage | Owner role | Priority |
## 9. Schedule, ownership and tools
- Sequence by stage, owners, tools, what needs human judgement

## Assumptions & open questions
- **A-1**: <assumption>. Affects: <ids>. Blocking: no
- **Q-1** (confirms A-1): <question>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] Every mechanic is classified on all three axes and its test approach follows the class.
- [ ] Priorities come from the two questions (likelihood of player contact, impact on players and owner), not from area alone.
- [ ] Graphics, sound, levels, controllers and localization each have test conditions for the typical defect classes of that area, or a stated reason why not.
- [ ] Negative tests (unintended player behaviour, exploits, tampered client values) are present for mechanics and levels.
- [ ] Hidden parameters and every save type are addressed in the game state tests.
- [ ] Each condition names an approach, a stage and an owner role; checks that only humans can judge are labelled.
- [ ] Localization states full or partial scope, the localization type and who checks language, culture and technical display.
- [ ] Platform-owner requirements, driver and device variants are listed or raised as open questions.
- [ ] No result is claimed from a build that was not run; no taste judgement is presented as a test result.
- [ ] After the title, the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Frame product, stage, roles | 1.1, 1.2, 1.3 | GAME-1.1.1, GAME-1.1.5, GAME-1.2.1, GAME-1.3.1 |
| 2 Risks and priorities | 1.1 | GAME-1.1.2, GAME-1.1.3, GAME-1.1.4 |
| 3 Game mechanics | 2.1, 2.2 | GAME-2.1.1, GAME-2.1.2, GAME-2.1.3, GAME-2.1.4, GAME-2.1.5, GAME-2.2.1, GAME-2.2.2, GAME-2.2.3, GAME-2.2.4 |
| 4 Graphics | 3.1–3.4 | GAME-3.1.1, GAME-3.1.2, GAME-3.2.1, GAME-3.2.2, GAME-3.2.3, GAME-3.3.1, GAME-3.3.2, GAME-3.4.1 |
| 5 Sound | 4.1–4.5 | GAME-4.1.1, GAME-4.2.1, GAME-4.2.2, GAME-4.3.1, GAME-4.3.2, GAME-4.3.3, GAME-4.4.1, GAME-4.4.2, GAME-4.4.3, GAME-4.4.4, GAME-4.5.1 |
| 6 Game levels | 5.1–5.3 | GAME-5.1.1, GAME-5.1.2, GAME-5.2.1, GAME-5.2.2, GAME-5.3.1 |
| 7 Game controllers | 6.1–6.3 | GAME-6.1.1, GAME-6.1.2, GAME-6.1.3, GAME-6.1.4, GAME-6.2.1, GAME-6.2.2, GAME-6.3.1 |
| 8 Localization | 7.1–7.4 (process in 7.3.2) | GAME-7.1.1, GAME-7.1.2, GAME-7.1.3, GAME-7.2.1, GAME-7.3.1, GAME-7.3.2, GAME-7.3.3, GAME-7.4.1 |
| 9 Schedule and close | 1.3, 2.2.1, 5.2.1 | GAME-1.3.1, GAME-2.2.1, GAME-5.2.1 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **exploratory-testing**: design and run the exploratory sessions and charters this plan calls for, especially for mechanic interactions and level prototypes.
- **performance-testing**: design the performance tests that Steps 3, 4 and 6 flag (frame rate, memory, server load).
- **usability-testing**: evaluate clarity, learning curve and controller ergonomics with representative players.
- **risk-based-testing**: apply a fuller risk analysis when the game-specific ranking in Step 2 is not enough.
- **defect-reporting**: report the failures found, with the exact steps game defects need.

## References

| File | Read when |
|---|---|
| references/mechanics-and-levels.md | Steps 3 and 6: classes of mechanics and their test approach, mechanic defects, game state, save types, level components, level defects and stages. |
| references/graphics-and-sound.md | Steps 4 and 5: graphic areas, defect classes, artistic, technical and gameplay testing, checks by production stage, historical validity, sound types, defects, approaches and integration checks. |
| references/controllers-and-localization.md | Steps 7 and 8: input devices, controller defects and test conditions, internationalization versus localization, localization defects, scope, process, types, roles and tools. |
