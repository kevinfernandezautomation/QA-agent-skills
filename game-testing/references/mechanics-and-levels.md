# Game mechanics, game state and game levels

Read this in Steps 3 and 6 of the workflow. Source: ISTQB CT-GaMe v1.0.1, chapters 2 and 5. Citations in square brackets name learning objectives. Statements marked "(practice note)" go beyond the syllabus.

Sections: 1 Classes of mechanics · 2 Test approach per class · 3 Defects in mechanics · 4 Review of mechanics documents · 5 Mechanics by stage · 6 Game state · 7 Save and load · 8 Level components · 9 Level defects · 10 Level stages · 11 Level roles and tools

## 1. Classes of mechanics [GAME-2.1.1]

A mechanic is a way the game and the player act on each other: the player's action, the game's feedback and the resulting change of the game state. Classify every mechanic on three independent axes.

| Axis | Class | Meaning |
|---|---|---|
| Player interaction | Gameplay mechanic | The player acts knowingly, from available information, and sees the result |
| | Non-gameplay mechanic | The player can influence it only partly or not at all; a part is hidden (for example the chain of database, payment, log and e-mail steps behind an in-game purchase) |
| Effect on the main gameplay | Core mechanic | Forms the basis of the game; actions the player repeats throughout |
| | Meta mechanic | Lies outside the main gameplay but influences it, steering the player to return, keep playing or buy |
| Architecture | Client mechanic | Handled only on the player's device |
| | Server mechanic | Handled only on the game server |
| | Client-server mechanic | Handled on both, with constant data exchange |

## 2. Test approach per class [GAME-2.1.2, GAME-2.1.3, GAME-2.1.4]

| Class | How testing differs |
|---|---|
| Gameplay | Functional testing against a formal or informal specification; results are visible in the game |
| Non-gameplay | Functional testing too, but the requirements must be written down formally because nothing is evident; the tester follows the hidden chain through logs, database and mail |
| Core | Removing it changes the game's nature. Tested from the earliest versions for functional correctness and appeal to the target audience; timing matters (a delayed jump or ability can make the game unwinnable), so add performance checks |
| Meta | Usually added later, tested from production on; functional correctness matters more than small delays (a cosmetic change a second late is no defect). Effect on session length, invitations, purchases is assessed in beta, often with A/B testing |
| Client | Black-box through the user interface; the client holds all its data, so a player can alter it; in single-player play this is rarely a major defect, in multiplayer play client-only mechanics must not affect others |
| Server | Protected from player intervention, so critical logic is placed here. Tests need no user interface: server consoles, special tools, logs, the database. Functional, performance and security testing matter most (for example matchmaking of similar ratings) |
| Client-server | One test can touch many mechanics, for example logging in, loading a map and defeating an opponent. The server must validate all client data (for example funds before a purchase) and replace falsified values; test with tampered client values (practice note) |

## 3. Defects in mechanics [GAME-2.1.5]

1. Functional defects in the mechanic itself (a weapon does not reload, loot cannot be collected, a zoom does not zoom). Usually coding errors, easy to see.
2. Defects of recognisability: the game gives no feedback, or confusing feedback, so the player does not understand what happened (why the game ended). Check that a response exists and is justified; the quality of the visual or audio effect belongs to graphics or sound testing.
3. Defects of effectiveness in the game context: a mechanic works alone but fails with others, objects or level geometry (two balanced opponents become unbalanced on hilly terrain). Needs integration with usability testing and ad hoc testing, often in beta with many players.

## 4. Review of mechanics documents [GAME-2.2.3]

- Quality characteristics to check: completeness of the description, compliance with reality (is it implementable and consistent with the world), structure and ease of navigation.
- Process problems a review prevents: wrong understanding and effort estimates due to vague text, incompatibility with existing mechanics, impossibility in this project.
- Player problems a review prevents: mechanic does not suit the game, is uninteresting, unbalanced or rarely used.

## 5. Mechanics through the stages [GAME-2.2.1, GAME-2.2.2]

- Prototype (core mechanics only): functional correctness, level of interest, attractiveness. Review that all mechanics and their rules are completely and unambiguously described; work out every allowed interaction and its impact on the whole gameplay.
- Production: functional testing against requirements with sets of test conditions and checklists aiming at maximum coverage of each mechanic; exploratory and ad hoc testing for interactions between mechanics, which grow too numerous to specify in large multiplayer games. Non-functional: resource use (memory, processor), freezes, frame-rate drops, compatibility (for example with security software), server performance; plan performance tests when performance-relevant mechanics are implemented.
- Beta: meta mechanics, clarity and convenience, feedback from many players; earlier alpha tests may include players in large multiplayer games.
- After release: handle reported defects, test new mechanics.
- Mechanics are the backbone of the game; defects there are usually the most critical, but even a rarely used mechanic (riding a horse) harms the overall impression when wrong.

## 6. Game state [GAME-2.2.4]

- The game state is the value of all parameters and variables of all objects at a moment. Parameters are visible (experience, weapon properties, inventory limit, store prices) or hidden (an accuracy value, drop rate, speed on surface types, effect of plot choices).
- Objective: show that the game really uses the actual parameter values.
  - Visible parameters: compare the displayed value with the effect (attack value doubled should double damage; compare with the hint text if one exists). Ordinary players notice absence or decrease of an effect, not small numeric errors; a tester follows the documented formulas, or judges relatively with common sense if none exist.
  - Hidden parameters: compare expected and actual values, sometimes through the game database.
  - If the player can change parameters, test the change and the display.

## 7. Save and load [GAME-2.2.4]

A save stores the objects whose state matters, their changing parameters and a code for each parameter. Choose test depth by game type.

| Saving type | What to test |
|---|---|
| Checkpoints | Saved automatically at points set by developers, overwriting earlier progress for the session; the documentation must list all checkpoints and their locations because the player may not notice them |
| Stationary saves | Ability to save at every save point and to save and load each state repeatedly |
| Autosave | Save happens at the defined points (for example on exit) and every achieved state can be loaded; new game versus load choice |
| Manual or quick save | Correct loading, file name and location, behaviour in a new game version, use of the file on another computer |

- Games with a single correct path and an unchanging character: loading the right level is enough.
- Games where the character's parameters change through play: also check that the player returns to the level reached, owns the found artefact, and that the artefact's effect (for example higher speed) is restored.

## 8. Level components [GAME-5.1.1]

A level is a separate part of the game world in which the player completes a task. Components: structural geometry (terrain, boundaries, guidance to exit); game environment objects (large, medium and small); lighting; sound accompaniment; game functionality settings, which are normally visible only in the level editor:

- progress settings: spawn points of characters and opponents, victory and defeat conditions, automatic save points, triggers that start events or scripts;
- settings of interactive objects (doors, pickups, destructible objects, traps);
- the physical shell that keeps the character in the level and out of stuck positions.

## 9. Level defects [GAME-5.1.2]

| Class | Description |
|---|---|
| Geometry | Character stuck at map edges, ledges, slopes; falling through the surface; unreachable restart needed |
| Inaccessible places | Spot meant to be unreachable can be entered by a character with special abilities, giving an illegal advantage (a deliberate strong position is a design element, not a defect) |
| Complicated gameplay | No goal pointers, required action not obvious |
| Game balance | Opponents too strong to pass; unequal starting conditions for teams |
| Inappropriate restrictions | An obstacle that looks passable (a waist-high fence) but blocks; harms immersion |
| Narrative | Scenery contradicts the story (intact buildings in a destroyed city) |
| Colour coding | An object type changes colour or shape (red barrels that explode should always look the same) or interactive objects look like decoration |

## 10. Level stages and tests [GAME-5.2.1]

| Stage | What exists | Testing |
|---|---|---|
| Block-out prototype (grey box) | Simple solids that only affect gameplay; metrics from the game designer (jump distance and height, body sizes, maximum slope) | Playtests with experience-based techniques (requirements not fixed): shelters large enough, crevices jumpable, ledges climbable, ceilings high enough, difficulty and pacing as intended (many shelters for a firefight, bare space for a boss) |
| Art block-out (white box) | Temporary models replace solids | Playtests again: did the art break mechanics or blocking (a stone model closing a passage, a tree crown hiding the view); appearance and lighting in parallel |
| Final version | Decorated level | Performance and compatibility on different devices (frame rate, model quality at distance, lighting and shadows); collision tests (walk around a large object from all sides: touch but no entering) |

Level testing joins mechanics, visuals, sound and AI and resembles system testing.

## 11. Roles and tools [GAME-5.2.2, GAME-5.3.1]

- Level designer: geometry, object and trigger placement, shelter size; supports the core gameplay. Artist: textures, lighting, effects, plausibility. Tester: usually works on final levels and checks that the player can play without technical or artistic defects: every object has a physical model, no invisible obstacles, no way out of the map.
- Tools: testers use the developers' 3D editors, level editors and the engine. Engine functions can configure maps for tests; an in-house engine may be changed at the test team's request. Switching off textures reveals impassable places or unintended paths (important in multiplayer). A map algorithm can find hanging or sunken objects.
