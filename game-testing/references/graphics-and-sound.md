# Graphics testing and sound testing

Read this in Steps 4 and 5 of the workflow. Source: ISTQB CT-GaMe v1.0.1, chapters 3 and 4. Citations in square brackets name learning objectives. Statements marked "(practice note)" go beyond the syllabus.

Sections: 1 Graphic content · 2 Graphics defects · 3 Approaches · 4 Checks by production stage · 5 Historical validity · 6 Graphics tools · 7 Sound content · 8 Sound defects · 9 Sound approaches · 10 Sound integration · 11 Sound roles and tools

## 1. Graphic content to cover [GAME-3.1.1]

| Area | What it is and what to check |
|---|---|
| Levels (maps) | Separate areas of the world; graphics testing is often combined with map testing |
| Models | 2D (vector, raster), 3D (polygonal, voxel) and computer-generated imagery; the screen shows a raster in the end |
| Textures | Bitmaps on model surfaces; check presence on visible objects, correct display, uniformity, and no low-quality textures among high-resolution ones |
| Collisions | Which objects pass through each other; static scenery blocks the character, decorative objects may deliberately have no collision (game convention) |
| Animation | Skeleton (rigging) and skin binding; frame rate of the animation |
| Effects | Gameplay (interaction) effects and natural (environment) effects, depending on genre |
| Scene lighting | Guides attention, creates mood, affects finding items; static and dynamic sources; central and peripheral view should not contradict each other |
| Historical accuracy | See section 5 |

Graphics defects concentrate most of the problems that shape the player's impression, so they are a critical test area. Testers need some knowledge of physics, optics, colour rendering and, where relevant, history.

## 2. Graphics defects [GAME-3.1.2]

| Class | Typical defects and causes |
|---|---|
| Visual | Image tearing, missing textures, unexpected cropping |
| Textures | Missing, lost during play, or temporary placeholder textures; the first two often come from weak graphics processors or old drivers, placeholders from development |
| Level of detail (LoD) | Detailed model for close objects, simpler models farther away; defects: slow or visible switching on weak hardware (an ugly model shown first), also for animation and AI bots |
| Collider | A collider smaller than the model lets the character sink into it; larger gives an invisible wall or standing in the air; critical in multiplayer (hiding in an obstacle, unfair advantage) and exploited by speedrunners |
| Hitbox and hurtbox | Visible impact area does not match the damage result (weapon touches but does not hurt, or hurts while passing by) |
| Placement | Objects hanging in the air or sunk in the terrain after the terrain changed; visible seams where terrain textures meet |
| Destruction | Destroyed model does not match the original (wrong material, wrong size) |
| Lighting | Faults in global light, point, spot, area, directional, emissive or diffuse sources; wrong settings or inexperience |
| Animation | Stretched limbs or detached parts from rigging or skinning errors, often when colliding or in certain animations |
| Visual effects | Effect not synchronised with its trigger (muzzle flash and shot), or too heavy for the frame rate (stuck explosions) |
| Authenticity | Realistic games with wrong historical or technical details |

## 3. Three approaches [GAME-3.2.1, GAME-3.2.2, GAME-3.2.3]

- Artistic testing: checks that the implemented result is what the designer intended (for example transparency, behaviour when scaled). Artists and modelers confirm geometry, textures and collision models before export; testers check after export into the engine; players can contribute in playtests. Give the artist the running build for review; the tester prepares the environment and test accounts and documents defects (practice note).
- Technical testing: limits and formats against the specification, done by testers and technical artists: polygon limits per object class, texture formats (compression and size), LoD switching distances, unused or temporary files in the resources, completeness of references (textures in models, models on maps), client logs for missing resources (a missing post-effect texture may not be visible), repeat after every new export. Includes performance and size checks because graphics drive frame rate and memory.
- Gameplay testing: factors that influence play, such as health points matching the object's nature and the collision model matching the visual model (a player visually behind cover but still hit).

## 4. Checks by production stage [GAME-3.3.1]

| Stage | Typical defects or checks |
|---|---|
| Grey box mock-up | Convenience for artists to work with it |
| Visible geometry and UV mapping | Duplicated polygons, excessive or insufficient detail, unrendered parts; coordinates between 3D surface and texture |
| Texturing | Colour palette, dirt or stray pixels, visible seams between differently coloured parts |
| LoD and collision review | Collision models too detailed or too coarse; level designers judge gameplay impact |
| Export to engine | LoD switch distances and health points; visibility of LoD switching, noticeable gaps and seams, readable inscriptions, destruction effect, animation faults |
| Placement on the map | Hanging or sunken objects when several people edit the terrain |
| Effects | Effect parameters in the client, for example fade time |
| Playtests | Map in game situations; artistic and technical problems, freezes, rendering errors |
| Map validation | Complete checklist-based validation on the finished map; testers with specialised tools find more than visual inspection |

## 5. Historical validity [GAME-3.3.2]

- Historical authenticity: characteristic images of an episode without reference to specific events. Historical accuracy: a period shown with its key events, people and images, excluding alien images.
- Games often give up authenticity for play value; accuracy needs attention when the plot is tied to an era. Check resemblance of characters to prototypes, architecture, weapons, equipment, vehicles, clothing, everyday life, events and dates. Consider a historical consultant; look at reference photographs. Fantasy settings tolerate invented designs; games that claim realism do not.

## 6. Graphics tools [GAME-3.4.1]

- Engine editors (object, world, lighting) where most tests happen, with the same tools developers use; graphics-card tools that capture frames and show how a frame is built (geometry, textures, draw calls) and where performance problems arise; automated scripts that move a character along a fixed route for performance and compatibility testing.

## 7. Sound content [GAME-4.1.1]

- Sound sets mood, warns, conveys emotion; poor or missing sound breaks immersion. Content: environmental sound, character voices, background music, effects, sound objects, voice files.
- Types: music (theme, intensity, atmosphere); effects (interaction and interface feedback); character sounds ("foley": steps, breathing, cloth); speech (each character a voice); ambient sound (location background, independent of player action).
- Technology: occlusion (sound passing a barrier changes in character, not only in volume), reverberation (space and depth), binaural effect (direction and distance with headphones), sound areas with fading transitions between zones.

## 8. Sound defects [GAME-4.2.1, GAME-4.2.2]

| Category | Examples and typical causes |
|---|---|
| No sound | Footsteps missing on a surface because nobody linked the sound |
| Wrong sound | Wrong file for an object (boat sounds like a car), someone else's lines, volume set wrongly, wrong source position, wrong reach radius, breach of historical authenticity when realism is promised |
| Incorrect playback | Audio drop (hard to notice when several sounds play), skipping and distortion (often performance problems or frame-rate drops, or a damaged file), endless loop (stop pointer wrong), stuttering (assembly problem or unstable client), lag behind animation (lip movement and voice out of sync) |

## 9. Sound approaches [GAME-4.3.1, GAME-4.3.2, GAME-4.3.3]

- Formal testing: presence, correctness, volume and integrity of every audio file. Informal testing: realism and atmosphere (for example a heavy score in a horror game). Derive test cases from the reviewed specification of each sound object (where, in which scenes and situations it plays); consult the audio designer when details are unclear.
- Content-auditory testing (every file): fit to object and setting (metal armour sounds like metal); voices match character gender, age, setting and accent; not annoying in combination; same volume level across files; effects used correctly; all expected sources present in a detailed scene.
- Mix: all components in harmony; no sound that lasts longer than its action; correct volume; the source position matches the object (a door that sounds as if behind the player); timing relative to the screen; test on small built-in speakers and large systems.
- Music composition: after mastering, test the music for defects, discontinuities and interference.

## 10. Integration and levels [GAME-4.4.1, GAME-4.4.2, GAME-4.4.3, GAME-4.4.4]

- Sound testing often starts late. Sound creators test their samples first (audio designer, foley artist); the tester checks the finished sound picture in the client.
- Checks after integration: switching sound and music on and off; volume control; consistent file naming and folder structure; placement of sources and reach zones on the map; system performance with sound; compatibility across headphones, speakers and monitor speakers.
- The procedure depends on the object: a new weapon needs all its sounds (fire, reload, repeated reload, firing-mode click) exercised on a test map; an environment object needs its trigger distance checked.
- Roles: composer, audio engineer, sound engineer (final sound picture), audio designer, foley artist, voice actor, developer (integration), level designer (placement of sources), narrative designer, game designer, tester.

## 11. Sound tools [GAME-4.5.1]

- Engine audio editor (balancing, equalising, mixing; assets in named, versioned folders; compressed formats to spare hardware) and the map or level editor, which shows source positions and reach as spheres or zones, supports simulated play in the editor, and lets the tester describe a defect by a specific source (wrong distance, too loud next to neighbours).
