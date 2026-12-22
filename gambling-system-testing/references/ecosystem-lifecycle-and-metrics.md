# Gambling ecosystem, certification path, lifecycle and metrics

Read this in Steps 1, 2, 3 and 9 of the workflow. Source: ISTQB CT-GT v1.0 (2019), chapters 1 and 2. Citations in square brackets name learning objectives. Statements marked "(practice note)" go beyond the syllabus.

Sections: 1 Gambling-specific concerns · 2 Types of gambling · 3 Ecosystems · 4 Key concepts · 5 Regulation and certification · 6 Lifecycle · 7 Test types in quality assurance · 8 Metrics

## 1. What is specific to gambling testing [GTFL-1.1.2, GTFL-1.2.1]

- Gambling means staking money or something of value on an event with an unknown outcome, with the intent of winning more money, goods or trips. A gambling machine is any machine that takes such wagers (slot machine, roulette table, a computer used for online gambling).
- Skills and test areas not found elsewhere: the proprietary ecosystem of hardware, firmware and operating systems; compliance with the rules of very many certification boards (one game is sold in several jurisdictions and must satisfy each); "fun factor" testing from the player's view, since a game is an entertainment product; math testing (pay tables, permutations, random number generator results, return to player); game audio that supports play; multiplayer testing; interoperability through industry protocol standards or proprietary protocols of the jurisdiction's central server.

## 2. Types of gambling [GTFL-1.3.1, GTFL-1.3.2, GTFL-1.3.3, GTFL-1.3.4]

| Type | Essentials for testing |
|---|---|
| Casino table games | Roulette, blackjack, baccarat, poker; normally tested only as electronic table game versions |
| Electronic gaming machines (EGM) | Slot machines and video lottery terminals (VLT); one player at a time, no casino staff needed; the game software, machine, operating system and platform are all tested. VLTs run under government lotteries, slot machines under private operators; both are licensed |
| Random number ticket games | Keno and simulated racing; outcomes from a computerised random number generator or other equipment |
| Lottery | Numbered tickets for prizes. Traditional tickets for scheduled draws (ball drop machine or electronic draw; drawn numbers entered into the lottery central management system). Chance depends on how many numbers exist, how many are drawn, whether order matters, whether drawn numbers return. Instant tickets: finite pool of pre-determined outcomes (scratch or break-open); validation by barcode in the central system, the scratching is entertainment only |
| Race and sports wagering | Predicting results of sports or other events at an outlet, with a bookmaker or online. Bet types: moneyline (winner), spread (handicap), proposition (events other than the final result), over/under (total), parlay or accumulator (several selections in one wager, all must win), progressive parlay (reduced payout if some selections lose), future (long horizon, settled at season end) |
| Online and mobile | Internet, mobile, in-venue wireless and interactive television; access by browser or downloadable application; electronic wallet for money transfer; geolocation to allow play only where legal (micro-location with the venue's network or beacons in venues; cell-tower triangulation or wireless-network positioning outside); proxies and anonymisers are used to evade it and may be detected |

## 3. Ecosystems [GTFL-2.2.1, GTFL-2.2.2, GTFL-2.2.3, GTFL-2.2.4]

- Organisations: game developers; machine manufacturers (hardware, platform, operating system, games); independent test labs (ITL); regulatory commissions that license deployment after certification.
- VLT ecosystem: the EGM; a site controller (distributed venues, fewer than about 100 VLTs, also handles retailer functions such as player cards and ticket payout, may convert protocols) or a bank controller (venue environment, several hundred VLTs); central servers: casino accounting, VLT central management, and in some jurisdictions cashless wagering (ticket-in/ticket-out or electronic funds transfer), content distribution, player services (loyalty, responsible gambling), progressive server, business intelligence. VLT outcome architectures: standalone (own random number generator in the machine) or server-based (server-side random number generator, or a pre-determined finite pool of outcomes, like electronic instant tickets).
- Slot machine ecosystem: the machine with a local random number generator and currency devices; a slot machine interface board (SMIB) that captures amounts wagered and paid, player card data, and implements the protocol; a data collection unit or bank controller; central servers. Class II games (electronic bingo): outcomes from a central bingo server, played against other players for a common prize, minimum player count, network switches, cashless input. Class III: other casino games, local random number generator.
- Lottery ecosystem: point-of-sale lottery terminal (sells traditional tickets by slip scan or quick pick, scans instant tickets), printer, customer display, self-serve validation terminal, multimedia display; everything coordinates with the lottery central management system, which also holds transactions and reports; alternative channels (vending, kiosks, online) must coordinate the same way.
- Lottery functional areas: online game rules, scratch ticket management, player accounts, geolocation, player services, multiplayer gaming, loyalty, account-based cashless play, responsible gaming, game play and playability, random number algorithm and math rules, artwork against requirements, host accounting and reporting, tournaments and real-time events, multiple game engines, integrations with external sites and mobile devices.

## 4. Key concepts [GTFL-1.4.1, GTFL-1.4.2, GTFL-1.4.3, GTFL-1.4.4]

- Progressive jackpot: a prize that grows by a small share of each wager until won, then resets to a fixed start value; usually requires a maximum bet. Types: standalone (one machine), local-area linked (machines in a venue), multi-site or wide-area linked (several venues, mostly within one jurisdiction). Linked solutions add a display, a controller (links the games, sends the value to the display) and a server (manages several controllers, collects data for audit).
- Random number generator (RNG): produces a number sequence without pattern; any machine-based gambling uses one; certified by an ITL or the jurisdiction's regulatory board. Hardware generators are preferred where unpredictability is essential, as in security.
- Win selection process (the "did I win?" process), on the machine or on a server depending on technology and jurisdiction: 1 start of play; 2 the RNG delivers a raw number; 3 the raw number is scaled to a usable range; 4 the number is mapped to a game element; 5 the outcome is evaluated; 6 the prize is awarded (credits taken after a loss, credited after a win); 7 the outcome is displayed; 8 any prize is paid; 9 end of play.
- Player privacy and geolocation: tracked player data (for responsible gambling or loyalty) follows privacy law; test that access is limited to authorised users and that transfers between devices and systems are encrypted. Where location matters, test that play is restricted according to the rules of the player's location.

## 5. Regulation and certification [GTFL-1.4.5, GTFL-1.6.2, GTFL-1.6.3, GTFL-2.1.2]

- Compliance testing is also called jurisdictional testing. Every jurisdiction (hundreds worldwide, at least one per state, province or country that legalised gambling) has its own rules, usually tested by an ITL, sometimes also by a government lab. Licensing authorities issue licences; a manufacturer cannot operate without one.
- A product that fails goes back to the manufacturer for correction and returns to the lab until it passes all mandatory certification tests; this can take many rounds. A certificate of compliance is issued; the regulator then allows installation.
- After certification the regulator can order a game withdrawn from every site for a major field issue (stops the game, wrong payouts, deviation from required rules of play) and requires modification within a time frame for minor issues, followed by re-certification.
- Compliance test plans use compliance checklists built from: jurisdictional specifications, ITL-defined standards, and other required standards such as a protocol standard with its own compliance checklist. Many areas repeat functional testing, but the basis is the jurisdiction's specification, not the game specification. Checklists remove subjective judgement.

## 6. Lifecycle [GTFL-1.6.1]

| Phase | Content and typical testing |
|---|---|
| Game concept and design | Idea, storyboard, prototype scrutinised by a target audience group; deliverables are concept and technical design documents (the blueprint). Review stage |
| Alpha (not alpha testing) | Gameplay and math implemented, media partly done. Black-box testing: functional, usability, exploratory, regression, math and return-to-player testing |
| Code complete | Features, audio, video and math final; only defect fixes change code. Black-box and white-box testing; emphasis on test automation, memory leaks, confirmation and regression testing |
| Beta build (not beta testing) | Continues until no failure prevents certification. Internal pre-certification testing against each jurisdiction's requirements; not a formal certification cycle; defects fixed, builds retested, regression run |
| Release build | Sent to the ITLs; final certification signoff releases it to casinos or online; failure returns it to the developer |

## 7. Test types in gambling quality assurance and compliance [GTFL-2.1.1]

- Quality assurance follows the fundamental test process (planning, monitoring and control, analysis, design, implementation, execution, completion), iterating with development until the exit criteria hold, before submitting to a lab (lab fees and forms are costly).
- Test types: localization; functional; performance; memory leak; installability; portability; system integration; operational (reliability, security, recovery, failover); pre-compliance (regulations met before submission); customer acceptance by the lottery or casino. Others named: exploratory, regression, penetration.
- Compliance areas for a game: see the compliance list in `references/game-functional-math-and-compliance.md`.

## 8. Metrics [GTFL-1.5.1, GTFL-1.5.2]

| Metric | Definition | Why it matters |
|---|---|---|
| First pass percentage | Share of games certified by the ITL at the first submission | Extra rounds add development, test and certification cost and delay market entry |
| Resubmittal factor | Average number of resubmissions to the ITL before a game passes certification (for example 4.5) | Measures escaped compliance defects found by the ITL |
| Revocations | Number of games pulled from the field in a period because of escaped compliance defects (two removals in a year gives two) | A revocation costs the right to operate in the jurisdiction, revenue, brand and floor space |

Also usable: the common test metrics such as defect counts, test progress and coverage. Calculation (practice note): first pass percentage = games passed at first submission ÷ games submitted × 100; report per jurisdiction and per game type.
