# Game functional tests, math testing and game compliance tests

Read this in Steps 4, 5 and 6 of the workflow. Source: ISTQB CT-GT v1.0 (2019), sections 2.1.2 and 3.1–3.2. Citations in square brackets name learning objectives. Statements marked "(practice note)" go beyond the syllabus.

Sections: 1 Test basis · 2 Functional areas · 3 Typical defects · 4 Win selection checks · 5 Math testing · 6 Worked RTP illustration · 7 RNG checks · 8 Compliance areas of a game · 9 Technique hints

## 1. Two test bases [GTFL-3.1.1, GTFL-3.1.3]

- Functional testing: test plans, test conditions and test cases derive from the game design documents (game specification) and interoperability needs with systems, platforms and operating systems.
- Compliance testing: the same areas, but the expected results come from the jurisdictional specifications (and lab standards or protocol checklists), not from the game design. A game can pass its own specification and still fail a jurisdiction.
- Keep one condition list with two expected-result columns: "game specification" and "jurisdiction X" (practice note).

## 2. Functional areas of a game [GTFL-3.1.1]

| Area | What to establish |
|---|---|
| Setup and configuration | Game works with each specified parameter set |
| Game functionality, game play | Complete behaviour against the game design documents |
| Math and PAR sheet | Right mathematical results to the screen, the player's account and the casino account in all cases |
| Memory and leaks | Memory no longer needed is released |
| Lockups, tilts, recovery | What can lock the game or put it in a tilt state and how it recovers; in a tilt the machine is disabled and normal play must not continue until the condition is cleared |
| Attract mode (display or show mode) | Pre-recorded demonstration when idle |
| Help, rules and pay screens | Match the real play and rules; correct text and display order |
| Audit mode | Operator functions against design documents and jurisdiction |
| Standalone progressive | Contribution share of each wager into the jackpot; meter shows value |
| Graphic sequences, messages, artwork | Sequences and messages at the right time and order; clear, non-overlapping artwork without spelling errors |
| Bonus features | Bonuses, free spins and similar work as designed |
| Player interface | Touch screen, video buttons, button panel and other inputs |
| Money in, money out, wagering | Inserting and removing money, wagering; the credit meter always equals the outstanding balance |
| Game history | Recall screens show start and end time, credits at start less wager, wager amounts, credits at end, credits won |
| Audio | Sound matches the event (win sounds only at a win) |
| Fun factor (player view) | Testers play, explore and report whether the game is fun |

## 3. Typical defect areas and defects [GTFL-3.1.2]

- Areas: game rules, video hardware components, graphics, software, accounting (wagered money booked correctly), game or player history, pay tables, game play, menus, audio, peripherals, help files, overall fun.
- Examples: documentation differs from the game specification; rules not followed; graphics or audio out of step with the game; software stops; wrong player history; wrong menus or help; two buttons pressed together not handled; game does not please the player; wrong payouts; loopholes that let someone change the software or cheat; jurisdictional rules unmet; loss of power not handled as specified.

## 4. Win selection checks [GTFL-1.4.3]

For each of the nine steps of the process (start, raw random number, scaling, mapping, evaluation, award, display, payment, end) write at least one condition (practice note):

- Scaling: lowest and highest raw numbers map to the first and last allowed values; no value outside the range; all values reachable.
- Mapping: each scaled value maps to exactly one game element; the mapping table equals the design.
- Evaluation: every winning pattern pays the pay-table amount; overlapping patterns follow the stated rule (highest only, or sum); non-winning outcomes pay nothing.
- Award and display: credits change by exactly wager and win; the amount displayed equals the amount booked and the amount recorded in history and meters.
- Interruption: power loss, disconnection or door opening between steps leaves a recoverable, consistent state; the outcome is not lost or repeated.
- Server-based outcome: the outcome shown is the outcome the server delivered; a lost or duplicated response is handled.

## 5. Math testing [GTFL-3.2.1, GTFL-1.4.2]

The tester does not design the return-to-player (RTP) mathematics but must test that the implementation delivers them. The RTP (theoretical payback percentage) is the share of money wagered that returns to players as winnings over time.

Objects to test: the many pay tables and every permutation of them (denominations, bet levels, lines, features), RNG results, RTP computations.

Goals: the RNG produces no visible pattern over time; the implementation matches the mathematical design in the PAR sheet; every specification that affects payback is tested; every jurisdictional specification about the game mathematics is tested.

PAR sheet contents (use it as the oracle): game name; number of reels; number of pay combinations (line, scatter or pattern wins); supported denominations and credit value; minimum and maximum wager per play; symbols per reel; payback percentage (RTP); hit frequency (share of plays that win something, on average, per line); average number of plays before the jackpot and before a bonus; volatility index (how much payback varies over a number of plays; higher index, larger variation per session); diagrams of the winning patterns.

Procedure (practice note):

1. Check the PAR sheet itself for completeness and internal consistency against the game design and the jurisdictional RTP limits; raise defects in the sheet as test basis defects.
2. Recompute RTP and hit frequency from the pay table and reel strips (or equivalent outcome table) independently, preferably by full enumeration when the outcome space is finite. Compare with the PAR sheet and with the implementation's configuration.
3. Verify the implementation's pay table values, symbol frequencies and bet options for every configuration and denomination.
4. Run a large simulated or logged sample and compare observed RTP and hit frequency with theory; state the sample size and the tolerance, and choose both with the volatility index in mind (high volatility needs a larger sample). A single sample outside tolerance is a signal to investigate, not proof of a defect.
5. Check progressive contributions and jackpot or bonus frequencies in the same way.
6. Repeat after every change that touches pay tables, reel strips, RNG mapping or configuration.

## 6. Worked RTP illustration (practice note)

A reel game has 1,000 equally likely stop combinations and a one-credit wager. One combination pays 400, four pay 50, forty pay 5, the rest pay 0.

- Total return over all combinations: 400 + 4 × 50 + 40 × 5 = 800 credits for 1,000 credits wagered, so RTP = 80 %.
- Hit frequency: (1 + 4 + 40) ÷ 1,000 = 4.5 %.
- If the jurisdiction requires a minimum RTP above 80 %, this configuration fails compliance whatever the software does.

## 7. RNG checks (practice note unless stated)

- Certification of the RNG itself is done by an ITL or regulatory board [GTFL-1.4.2]; the tester checks that the game uses it correctly: seeding and call pattern, range, scaling, mapping, no reuse of a value for two decisions.
- Pattern checks on long output logs: frequency of values against uniform expectation, runs and repeats, correlation between consecutive outcomes. Report observations to the mathematician or lab; do not declare a generator "random".

## 8. Compliance areas of a game [GTFL-2.1.2, GTFL-3.1.3]

| Area | Check against the jurisdictional specification |
|---|---|
| Rules of play | The rules meet the jurisdiction |
| RNG, payout percentage, odds, non-cash awards | The payout percentage lies in the regulated range |
| Bonus games | Bonus regulations |
| Multiple games on a machine | Rules for offering several games |
| Electronic metering | Every meter the jurisdiction requires is monitored and reported |
| Tokens and residual credits | Handling of tokens and leftover credits |
| Game history | At least the required number of past games is kept |
| Power-up and power-down | Behaviour as specified |
| Setup and configuration | Only configurations permitted in the jurisdiction can be enabled |

## 9. Technique hints (practice note)

- Wager and credit limits, denominations, maximum bets, jackpot thresholds: equivalence partitions and boundary values.
- Win evaluation for combinations of symbols, features and bet levels: decision table.
- Game states (idle, play, evaluation, bonus, tilt, recovery, power loss): state transition model; test invalid events as well.
- Money invariants after every test: credits at end = credits at start − wager + win; meters, history and accounting report agree.
- Use **test-design** to derive concrete cases once these conditions are set.
