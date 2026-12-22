# Device, operating system and connectivity test conditions

Use at Steps 4 and 5 of the mobile-app-testing workflow. Sources: CT-MAT 2.1 to 2.3. Each table row is a test condition to turn into test cases for the portfolio devices. Items marked "(practice note)" go beyond the syllabus. Mark every condition that an emulator cannot show as "real device".

## 1. Device features and displays [CT-MAT 2.1.1, 2.1.2; MAT-2.1.1, MAT-2.1.2]

Device features differ even between models of one manufacturer and change over time (a sensor common in the upper range may be absent in the lower range). Portfolio selection balances market coverage, cost and risk.

| Condition | What to check |
|---|---|
| Varied device features | Different ways to switch off and to navigate; hard and soft keyboards; radio, USB, short-range radio, cameras, speakers, microphone, headphone access: none interferes with the app |
| Absent feature | The app still works if a feature it can use is missing, for example only one camera, several cameras or none |
| Screen size, aspect ratio, resolution (pixels or dots per inch) | All interface elements scale to the screen size and density |
| Layout | No overlapping elements; no touch problems (targets too small or too close); images are not shrunk to unusability on high-density screens |
| Portfolio spread | Test the extremes and the commonest combinations of size and density in the target market |

## 2. Temperature, power and battery [CT-MAT 2.1.3, 2.1.9; MAT-2.1.3, MAT-2.1.9]

| Condition | What to check |
|---|---|
| Overheating | Run long, energy-intensive uninterrupted sessions (charging, intense workload, background apps, continuous radio use, location); the device may cut processor speed, free memory or switch off parts; the app must show no unexpected behaviour |
| Battery drain | Power use while active under heavy and light use, and in the background; log analysis tools help extract drain patterns; plan unattended long runs |
| Low and dead battery | Battery-state-related defects; data integrity when power runs out |
| Power-saving mode | Delayed or suppressed notifications and background work (see section 6) |

## 3. Sensors and input methods [CT-MAT 2.1.4, 2.1.5; MAT-2.1.4, MAT-2.1.5]

| Condition | What to check |
|---|---|
| Location | Accuracy with location services on and off, with good and poor signal, and the fallbacks (Wi-Fi, cell tower, manual entry) |
| Motion sensors | Circular, back-and-forth and walking motions |
| Light sensors | Light-dependent features under different lighting |
| Sound | Input and output with volume buttons, microphones, wired and wireless speakers, ambient noise |
| Other sensors | Pressure, temperature, humidity, heartbeat, touchless input where the device has them |
| Soft keyboards | The widely used keyboards, including those from device makers; the keyboard appears by default with the right layout and keys |
| Gestures | Touch, double touch, multi-touch, swipe, tap, double tap, drag, pinch open and close; each screen responds to the gestures it supports and ignores the others |
| Camera input | Photos, videos, scanning codes and documents, measuring distance; the right camera starts by default (front or rear); behaviour with one camera only, especially when it is the missing one |

## 4. Orientation [CT-MAT 2.1.6; MAT-2.1.6]

| Condition | What to check |
|---|---|
| Single switch | Usability and function after switching to portrait or landscape |
| Repeated switches | Several uninterrupted switches, because rendering or state errors may show only after more than one |
| State | Entered data in input fields is kept; output fields show the same data in the same session |
| Where | In every state of the interface, with and without data |

## 5. Interrupts [CT-MAT 2.1.7; MAT-2.1.7]

| Interrupt | Examples to run during typical use |
|---|---|
| Incoming | Voice call, message, other notification, charger connected, low-memory warning |
| User-initiated | Switching to another app, putting the device in standby, locking the screen |
| Do-not-disturb mode | Notifications suppressed; many arrive at once when the mode ends after a long time |
| Outcome | The app handles each interrupt without harm; state, data and sessions are preserved; the user returns to where they were |

Interrupt at different points (during input, during a transaction, during a download) rather than only at rest (practice note).

## 6. Permissions [CT-MAT 2.1.8; MAT-2.1.8]

| Condition | What to check |
|---|---|
| Refused at install or first use | The app works with reduced permission, asks again at a sensible moment and does not fail in an unexplained way |
| Withdrawn later | Behaviour when a permission is revoked in the settings while the app is installed or running |
| Granted after install | The feature becomes available without reinstalling |
| Scope | Only permissions relevant to the app's functions are requested; each request is justified and correctly worded |
| Knowledge needed | Why each permission is needed and how function should change without it |

## 7. Notifications, quick-access links, preferences [CT-MAT 2.2.1 to 2.2.3; MAT-2.2.1, MAT-2.2.2, MAT-2.2.3]

| Area | What to check |
|---|---|
| Notification delivery | The OS may delay or drop notifications to save power; handle foreground and background arrival, especially at low battery |
| Notification interaction | A reply made from the notification is available later inside the app |
| Deep links | A notification with a link opens the target page, not the home screen |
| Quick-access links (shortcuts from the home screen) | Behave correctly on OS versions that offer them and on those that do not; actions taken there show correctly when the app opens |
| OS preferences | Sound, brightness, network, power saving, date and time, time zone, language, access type, notifications: the app obeys them (for example no sound when the device is muted) |

## 8. Platform and app types, co-existence [CT-MAT 2.2.4 to 2.2.6; MAT-2.2.4, MAT-2.2.5, MAT-2.2.6]

| Area | What to check |
|---|---|
| Native app | Device compatibility; use of device features |
| Hybrid app | Interaction with native features; performance cost of the wrapper; look and feel versus native apps |
| Browser-based app | Compatibility with the common mobile browsers; different scripting engines; use of OS features such as date pickers and keyboards; look and feel |
| Several platforms | Interrupts, notifications and energy-saving optimisations per platform; apps that share code versus apps that do not (if no code is shared, treat them as two applications with full testing for each); cross-platform framework effects |
| OS versions | Backward compatibility; features introduced or changed by new versions (test on versions with and without the feature) |
| Co-existence with other apps | Correct data exchange with apps the app uses (contacts, mail); no damage to their data; conflicting behaviours (one app turning location services off to save energy while another turns them on). Cannot be exhaustive: choose by risk |

## 9. Connectivity [CT-MAT 2.3, 1.5; MAT-2.3.1]

Connection types: cellular generations, Wi-Fi, short-range radio, near-field communication.

| Condition | What to check |
|---|---|
| Functionality per connection mode | The app works in each mode it supports and degrades predictably |
| Switching | Moving from Wi-Fi to cellular, between networks and cells, going through dead spots, flight mode on and off: no unexpected behaviour, no data loss |
| User information | The user is told what is restricted and why when there is no network, limited functions or low bandwidth |
| Connectivity modes of the app | Never-connected: runs offline. Always-connected: handles loss gracefully. Partially connected: queues and sends later |
| Synchronisation | Continuous versus store-and-forward; synchronous versus asynchronous calls; callbacks when the client or network is unavailable |
| Bandwidth and latency | Slow, jittery and lossy networks, plus the cost of caching and keeping many sessions open on the server |

Ways to produce the conditions [CT-MAT 2.3]: emulators and simulators (limited value) and some remote device services; a purpose-built network with bandwidth control (costly); field testing (cheaper, but hard to reproduce).

## 10. How to turn conditions into test cases (practice note)

1. For each condition, list the portfolio devices and OS versions where it applies (feature present, absent, different).
2. Write a test case per condition with a start state, the trigger (interrupt, permission change, connection switch), the expected state afterwards and the expected message.
3. Run the same trigger in more than one app state (idle, mid-input, mid-transaction, background).
4. Mark the environment: emulator-capable, real device, or field.
