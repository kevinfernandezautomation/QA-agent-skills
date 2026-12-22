# Platform, casino system, protocol, hardware, jackpot, remote, online and security testing

Read this in Steps 7 and 8 of the workflow. Source: ISTQB CT-GT v1.0 (2019), sections 1.4 and 3.3–3.10. Citations in square brackets name learning objectives. Statements marked "(practice note)" go beyond the syllabus.

Sections: 1 Pattern for every layer · 2 Platform · 3 Casino system · 4 Protocol · 5 Hardware · 6 Jackpot controller · 7 Remote gambling · 8 Online gambling · 9 Privacy, geolocation and security

## 1. Pattern for every layer

Each layer (platform, casino system, protocol, hardware) is tested twice: functionally against the game or product specification, and for compliance against the jurisdictional specification using standard test plans and compliance checklists [GTFL-3.3.1, GTFL-3.3.3, GTFL-3.4.1, GTFL-3.4.2, GTFL-3.5.1, GTFL-3.5.3, GTFL-3.6.1, GTFL-3.6.3]. In addition to the game, the platform, system, protocol and hardware must each satisfy the gambling quality assurance, pre-compliance and compliance specifications. Use one condition list per layer with a "specification" and a "jurisdiction" expected result (practice note).

## 2. Platform [GTFL-3.3.1, GTFL-3.3.2, GTFL-3.3.3, GTFL-3.3.4]

- The platform is the total package on which games run: hardware, the machine, operating system and runtime libraries on the machine or servers. Games are distributed through it. Typical capabilities: open architecture (casino chooses content from many games), business-to-business platform with casino management, bonusing and business intelligence integration, online marketing tools, mobile integration, branded look, security features such as geolocation and age verification, payment processing, affiliate module.
- Functional areas: power-up and power-down; setup and configuration; operator mode (the operator can do only what the specification allows); general game play (launch and spot checks); accounting meters; credit cards, money and vouchers; tilt conditions; diagnostic logs; recovery test modes. Online portals are also platforms (mobile, social, free-play and wager-based play).
- Compliance areas: the same list against jurisdictional rules, plus graphic sequences, game messages, and integration of platform, operating system and printers. The aim is that every platform level meets the jurisdiction on technical integrity, safety and security.

## 3. Casino system [GTFL-3.4.1, GTFL-3.4.2, GTFL-3.4.3]

- Functional: cashless wagering (electronic transfers to and from a machine); peripheral integration; redemption (correct amounts paid or won); patron kiosk (captures, reports and measures play); end-to-end flows through the system in realistic user scenarios.
- Compliance: slot accounting system (all transactions recorded and accessible); revenue reporting (correct reporting to government and stakeholders); minimum internal control standards of the jurisdiction. The aim is to show every system function meets the jurisdiction's minimum control standards.

## 4. Protocol [GTFL-3.5.1, GTFL-3.5.2, GTFL-3.5.3, GTFL-3.5.4]

- A protocol defines syntax, semantics, synchronisation and error recovery of communication between machine and host; it may be in hardware, software or both. Industry protocols named by the syllabus include G2S (class-based, with software download, remote configuration and remote software verification; each class has an owner host), SAS (machine meter and event reporting, grown to player tracking, bonusing, ticketing and cashless play) and a regional variant of G2S.
- Functional areas: communication link between machine and host; real-time clock and time synchronisation; host reporting of accounting meters, peripherals and drivers, security doors, game status; cashless transfer and ticket-in/ticket-out; non-volatile memory clears (after pulling the plug, the machine holds the same data when powered again); reboot; volume control; power off and on.
- Compliance areas: the communication link must keep faulty data or signals from affecting machine operation; associated equipment passes only the data needed for play; on loss of communication, critical revenue, integrity and security information is kept and sent when contact resumes; progressive jackpot communication uses a secure, real-time, two-way protocol and only for progressive functions and approved complements.
- Tools: protocol simulators imitate the host when the machine is tested, or the machine when the system is tested; protocol compliance verification tools check basic implementation and interoperability and are used by labs.

## 5. Hardware [GTFL-3.6.1 to GTFL-3.6.7]

- Functional (specification as test basis): doors resist forced entry and keep evidence of it; game logic, program storage and any circuitry that affects outcome, accounting, communication, security or integrity sits in a separately locked metal cabinet; cash box has a separate keyed lock; tower light on top of the cabinet. Defect-prone components: cabinet door, monitor and touch screens, mechanical reels, bank note acceptor, coin acceptor, diverter and drop box, printer, hopper, tower light, edge lighting, topper, firmware, drivers.
- Compliance (jurisdiction as basis): rigid, tamper-resistant cabinet; note acceptor and electrostatic discharge impact on integrity; tower light; printer alarm or message when a voucher is ready and no second voucher until collected; money handling devices with keyed locks that accept only the jurisdiction's currency and enabled denominations; critical non-volatile memory retains data for the specified time; player identification devices reject invalid cards; accurate touch screen with recalibration; correct tilt messages when a required component is lost or in error; peripheral communication protocol complete.
- Integration: two or more hardware components together often fail through interface defects, tested against one casino platform. Defect areas: note acceptor, hopper payouts, edge lighting, printers, coin acceptors, light tower, topper, buttons, cabinet door, screens, reels, firmware, drivers. Test types: interface, functional, end-to-end, reliability, system-level fault injection.

## 6. Jackpot controller [GTFL-3.9.1, GTFL-3.9.2]

- A jackpot controller manages jackpots and progressive jackpots remotely, updates settings, shows values and triggers effects; one controller may manage more than a thousand machines.
- Areas: jackpot management; machine interfaces; bonus mode activation; display system; incremental contributions (difference between the progressive amount and amounts added from wagers); entering the bonus mode period when the value reaches the activation value because of a unit bet; awarding bonus jackpots according to the pay table in use; subtracting awarded bonus jackpots from the current value; ending the bonus period when the jackpot is won; restart of the progressive after a win.
- Practice note: test contributions at the boundary values of the activation value and with simultaneous wagers from several machines; check the value shown, the value held by the controller and the value paid agree.

## 7. Remote gambling systems [GTFL-3.7.1]

Management systems for a casino or lottery. Areas: cashless wagering (electronic wallet functions, deposits and withdrawals, direct transfer to and from a machine); progressive jackpot functions; central monitoring (credit issue and redemption, money added or removed, all metering); central control (enable or disable machines or games, download software, remote configuration, validate installed software; for lotteries: ticket sales and draws); reporting (at least net win per machine, drop per medium, metered against actual jackpot, theoretical against actual hold, significant event log, other jurisdiction reports); backup and recovery (redundancy so a single component failure does not stop gambling).

## 8. Online gambling [GTFL-3.10.1, GTFL-3.10.2, GTFL-3.10.3]

- Types: casino games, sports betting, card games, fantasy sports, lotteries, social gambling; accessed through websites, applications and platforms on computers, phones, tablets, consoles and television devices. Games must meet high user expectations, comply with strict law including geolocation and be released across many platforms at once.
- Areas to test: the requested game is the game loaded for each player in multiplayer games; functional requirements and playability, play follows the rules; compliance with gambling standards including geolocation and security; RNG implemented correctly; RTP accurate and player history correct; player administration (registration, accounts, protection, privacy, backup and recovery); financial transactions between payment gateways and players, and back-end financial transactions, analytics and administration; correct operation when disruptions occur (screens, speed, connectivity delays and recovery, interface, input/output, stability, security, multiple applications, event handling, memory, messages and calls, date and time including daylight saving and time zones, error handling, game logs and interruptions against legal requirements); third-party services (tournaments and all possible stakes); collusion detection and prevention for multiplayer games; verification of game history, audit logs, player and payment reports; many desktop and mobile browsers; system reports.
- Test types: functional and exploratory; browser testing for accessibility, usability and compatibility; portability to phones, tablets, consoles, television platforms; interoperability; compatibility; network; platform; load and performance; RNG testing as required; pre-compliance; compliance as required; security at application, network and host level; payment; scalability; affiliate testing (affiliates managed and paid correctly); reliability and resilience on the intended mobile devices.

## 9. Privacy, geolocation and security [GTFL-1.4.4, GTFL-3.8.1]

- Privacy: player data held for responsible gambling or loyalty follows privacy law. Test that only authorised roles can read it and that it is encrypted in transit. Use synthetic player data in tests (practice note).
- Geolocation: test that the location function restricts play by the rules of the player's location, including at the edge of an allowed area and when location cannot be determined (practice note); test that detection of proxies and anonymisers blocks access where the rules require it.
- Network and system security aims: regulatory network security specifications met; security design principles in hardware and software; the network performs critical functions correctly; sensitive gambling messages protected end to end. Check the four service properties: confidentiality, data integrity, authenticity of sender, availability.
- Software authenticity: all software on the network is an authentic copy of the manufacturer's release, verified for example with a software authentication protocol standard; the network and its services are protected against unauthorised change, destruction or disclosure through proper physical access control.
