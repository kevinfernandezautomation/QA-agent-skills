# Game controllers and localization

Read this in Steps 7 and 8 of the workflow. Source: ISTQB CT-GaMe v1.0.1, chapters 6 and 7. Citations in square brackets name learning objectives. Statements marked "(practice note)" go beyond the syllabus.

Sections: 1 Input devices · 2 Controller defects · 3 Controller test conditions · 4 Controller roles and tools · 5 Internationalization and localization · 6 Localization defects · 7 Localization scope and process · 8 Localization types, roles, tools

## 1. Input devices [GAME-6.1.1, GAME-6.1.2, GAME-6.1.3]

A game controller is an input device that lets the player steer elements of the game, usually a character.

| Group | Devices (use in brief) |
|---|---|
| Typical | Gamepad (main console device); keyboard and mouse (standard on computers, optional on some consoles); racing wheel; trackball; touchscreen (phones, portable consoles, other touch devices) |
| Specialised: simulators | Joystick (now mainly flight simulators); steering wheel; pedals; throttle lever; shift lever; train control panel; racing gamepad with extra steering axis |
| Specialised: other | Light pistol; graphics tablet; rhythm instruments; dance platform; gaming keyboard with macro keys; fishing rod; microphone or headset for voice commands |
| Motion based | Head tracking; remote controls with infrared sensors and accelerometers; cameras that track the controller or the body in 3D space; devices reading voice commands, body postures or shown objects |

## 2. Controller defects and causes [GAME-6.1.4]

- Possible causes: outdated driver, model incompatible with the application, a defect in a single device or whole batch, gameplay that departs from the manufacturer's instructions.
- Frequent defect: missing or unchanged on-screen tips after the player switches controller during play. Key bindings differ between games and can be reassigned.
- Missing or old drivers make a controller behave unexpectedly. Software causes are fixed by updates; hardware shortcomings only by a new hardware revision. Inaccurate reading of a wheel or stick can come from hardware or from software calculation; where accuracy matters, the design document must state required values (for example angles).
- Platform owners may set requirements for in-game images of their controllers (outlines, trademarks, on packaging too). For motion sensors they may require a safety message and the use of holding straps before play starts, because a thrown controller can damage equipment or hurt people.

## 3. Controller test conditions [GAME-6.2.1]

Testing starts when the game is ready for a standard controller (keyboard and mouse on computers, gamepad on consoles). Conditions to cover:

- connecting and disconnecting the controller (also during play);
- low battery level;
- support for specific manufacturers;
- support for the interfaces through which the application reads controller data;
- one and several controllers at once;
- non-trivial use (negative testing), for example many keys at once;
- vibration: presence and intensity.

Test types:

- Functional: all functions of the application work with the connected device; the user can drive both the menu and the gameplay without changing devices; assigned buttons, sticks, wheel turns, voice commands or movements match the game actions. On disconnect the game should pause if possible; if play is real-time and cannot stop, the player must not be dropped from the server and an informative message appears.
- Security: a controller may carry vulnerabilities that open the console to hacking (access to developer mode, bypassing a network block with flight mode); mixes hardware faults with software behaviour.
- Ergonomics: established button meanings (confirm, cancel); button combinations that different groups of players (genre, age, disability) can reach at once or in sequence.
- Compliance and UX: the layout follows conventions (confirm and cancel buttons on gamepads; direction keys, crouch and jump keys on keyboards; left and right mouse buttons by genre). No controller may give a substantial advantage: check auto-targeting on gamepads (how far the crosshair follows and whether it locks on a vulnerable area).

## 4. Controller roles and tools [GAME-6.2.2, GAME-6.3.1]

- UX specialists and game designers shape the interface and its conventions; testers verify that controller input and interface action correspond and judge the user experience in cooperation with them. Testers check conformity and operability; designers decide conventions; UX specialists judge ease of use (practice note on the split).
- Tools: screen capture for defect reports (nature of the defect and steps to reproduce); tools that overlay a schematic gamepad and commands on the video; services that show input, stick deflection and vibration strength; tools that display keystrokes.

## 5. Internationalization and localization [GAME-7.1.1, GAME-7.1.3]

| Aspect | Internationalization | Localization |
|---|---|---|
| Aim | Prepare the product for use almost anywhere | Adapt it to one specific region and culture |
| When and who | Early in development, by developers, usually without translators | After or beside development, with translators and often native speakers |
| Content | Unicode or other encoding approach; support for bidirectional or vertical text; room for regional data (dates, calendars, numbers, number systems, lists, names, contact forms); localisable elements outside the code, such as loadable language packs | Translation of dialogue, subtitles, tips, messages, names, interface and menus; redrawn textures; casting and recording of voices; integration; website, packaging, marketing material; post-release support |
| What to test | Encodings, data formats, text direction | Translation, legal requirements, currency and foreign-exchange rules, colours and symbols, keyboard layout and hotkeys, availability of third-party integrations |

- Localization is more than translation, and localization testing differs from linguistic testing, which checks spelling, grammar and style only.
- Compared with application software, games add: graphic content to adapt (signs, symbols, items), audio content to re-record, mixed text styles (instructions, news, diaries, documents, colloquial dialogue) and genre-typical terms, plus mandatory cultural adaptation (history, religion, politics) that can lead to a ban when ignored.

## 6. Localization defects and causes [GAME-7.2.1]

| Group | Defects |
|---|---|
| Technical | Garbled characters from wrong encoding; text longer than its space (cut off, scrolling); layout offset after localization; untranslated text in dialogs, images or documents; overlapping controls; missing text; wrong default font or size; hotkeys unavailable in the target language or keyboard; variables inside text templates (sentence split around variables breaks grammar, plural and case forms); translated speech longer or shorter than the original, hurting sound and lip synchronisation |
| Translation | Wrong translation or transliteration of names, dates, numbers, historical events, jargon, abbreviations, nicknames; the same term translated differently in different places |
| Cultural adaptation | Humour, religion, historical perception, national worldview and stereotypes, legal limits (age ratings, child protection, bans on symbols, violence, drugs), excessive localization of items that should stay as is (trademarks, logos, product names) |

- Causes to address in content: images, sounds and soundtracks, realistic or historical scenes, phrases and quotations that are prohibited or offensive in a region. Precedents and regulations should be studied before release.
- Sensitive topics testers watch: religion, sexual content and vulgar language, stereotypes, war and terrorism, politics and history.
- Compliance topics: age rating systems and ages of majority differ by country; currency rules and purchases of randomised reward boxes may fall under regional laws, such as disclosure of probabilities or gambling restrictions; colours and symbols carry different meanings in different cultures.
- Difficulty: testers rarely master every target language; localization testing takes time to study regions; simulation-type games need subject knowledge.

## 7. Stages, scope and process [GAME-7.1.2, GAME-7.3.1, §7.3.2]

- Stages named by the syllabus: translation testing (translation defects, addresses, names, currencies, dates and times, units), compliance testing (age rating systems, currency and exchange rules, regional legal limits), colours and symbols, regional keyboard layouts and hotkeys, availability of third-party integrations by region.
- Full localization testing: thorough, all test types, for a new localization where no string has been tested before; the most expensive.
- Partial localization testing: only changed text after an update, checked against the reference localization; the efficient choice for later updates.
- Preliminary stage: all documentation for testers; glossary and translation memory; previous localized version for comparison; a defect tracking tool or document.
- Compare the localized strings with the reference localization for: grammar, punctuation and syntax; regional requirements (time, date, units, legal compliance); missing technical data (variables, formatting sections); departures from art style and context; display defects (too long lines, font problems). Grammar and style checks usually need the localizers or native speakers; the test team checks regional requirements, technical data and display.
- Test areas: regional and cultural characteristics (date and time, phone numbers and addresses, colours, product names, currency, units; adapt the unit and not only the number); language features (terminology, grammar, spelling, punctuation, text direction, brand and place names); interface (captions in pictures localized, layout equals the original, line breaks follow target rules, pop-ups, fit of text on buttons); functionality (input functions, special characters, shortcuts, fonts, separators); audio and video (speech length against the scene, gender of voices, clarity, volume balance, synchronisation, accents and style).

## 8. Types, roles and tools [GAME-7.3.2, GAME-7.3.3, GAME-7.4.1]

| Type | Content |
|---|---|
| Box | Packaging or store page |
| Interface | Menus, help, button labels |
| Text | All texts down to subtitles |
| Voice | Dialogue translated and re-recorded |
| Graphic | Inscriptions inside the game world; translate those needed for the plot, leave pure decoration |
| Deep (cultural adaptation) | Textures, plot, dialogue, models redone; only code and mechanics remain; rare |

- Roles: writer or narrative designer (localization strategy and plan, terminology, context for translators); translator (translation, proofreading); editor (cultural and ethical fit, uniform style); localization tester (correct translation in context and meaning, technical compliance of appearance, fonts and separators, technical integration).
- Tools: visual comparison of reference and target strings; automatic scripts that find defects; checks of the localization file structure for missing or extra files; screenshot comparison between reference and tested localization; detection of changes in the target based on changes in the reference; comparison of variables and numbers in each string pair.
