# Capabilities, interfaces and layers

Read this at Steps 2 and 3 of the workflow. It turns the generic test automation architecture (gTAA) and the framework layering into tables you can fill in or check against. Citations in square brackets name the learning objective a statement is based on. Content marked "(practice note)" goes beyond the syllabus.

## 1. The four interfaces of the gTAA [TAE-3.1.1]

| Interface | What it connects | Design questions (practice note) |
|---|---|---|
| SUT interface | The SUT and the test automation framework (TAF) | Which SUT interfaces are reachable (UI, API, protocol, database)? What must the SUT expose for control and observation? Which adaptors are needed? |
| Project management interface | The progress of the automation development | Where is the backlog? How are progress and effort recorded and reported? |
| Test management interface | Test case definitions and automated test cases | How does an automated test link to its test case and requirement? How are results sent back? |
| Configuration management interface | Pipelines, environments and testware | Where are scripts, configuration and data versioned? Which pipeline starts which suite on which environment? |

## 2. The four capabilities [TAE-3.1.1]

Select the core capabilities from the available tools and libraries as the project needs.

| Capability | Purpose | Optional? | Decide |
|---|---|---|---|
| Test generation | Automated design of test cases from a test model (model-based tools can help) | Yes | Is a test model available and maintained? If not, drop it |
| Test definition | Defining and implementing test cases and suites, optionally derived from a model; separates the test definition from the SUT and tools; covers high- and low-level tests held in test data, test cases and test libraries | No | Where do tests, data and libraries live? Who writes them, in which form? |
| Test execution | Running the selected tests automatically, with test logging and test reporting components | No | Which runner? How are suites selected and parallelised? Where do logs and reports go? |
| Test adaptation | Adapts the automated tests to the components and interfaces of the SUT through adaptors for APIs, protocols and services | No | Which adaptors exist, which must be built, how are unreachable parts emulated? |

Capability worksheet (practice note):

| Capability / interface | Needed (yes/no/later) | Provided by (tool, library, custom) | Gap or risk | Owner |
|---|---|---|---|---|
| Test generation | | | | |
| Test definition | | | | |
| Test execution (runner, logging, reporting) | | | | |
| Test adaptation (adaptors) | | | | |
| SUT interface | | | | |
| Project management interface | | | | |
| Test management interface | | | | |
| Configuration management interface | | | | |

## 3. What the architecture must settle [TAE-3.1.2]

- Tools and tool-specific libraries to use; plugins or components to develop.
- Connectivity and interface requirements: firewalls, databases, addresses and connections, mocks and stubs, message queues, protocols.
- Connections to test management and defect management tools.
- Version control and repositories.

A TAS rests on the functional, non-functional and technical requirements of the SUT plus the existing or required tools; it may need SUT-specific adaptors [TAE-3.1.2].

## 4. TAF and its layers [TAE-3.1.3]

The TAF is the foundation of the TAS. It often includes a test harness (also called a test runner), test libraries, test scripts and test suites. A layer is a distinct border around classes with a similar purpose, such as test cases, reporting, logging, encryption or the harness. Splitting every purpose into its own layer complicates the design, so keep the number of layers low.

| Layer | Contains | May call | Must not | Smells (practice note) |
|---|---|---|---|---|
| Test scripts | Test cases of the SUT and suite annotations | Business logic layer (test steps, user flows, API calls) | Call core libraries directly | Locators, raw driver calls or sleeps inside scripts |
| Business logic | All SUT-dependent libraries; extend core classes or use their facades; set up the TAF to run against the SUT and extra configuration | Core libraries (by inheritance or via facades) | Hold SUT-independent utilities that other projects need | Copies of core utilities; scripts duplicated per page |
| Core libraries | Everything independent of any SUT, reusable in any project on the same stack | Platform and tool APIs | Know about any one SUT | Mentions of product names, screens or business terms |

Dependency rule: scripts call business logic; business logic calls core libraries; nothing calls upwards, and no script skips the middle layer. Check it in review or with a dependency check in the build (practice note).

## 5. Scaling [TAE-3.1.3]

The core libraries give a reusable base for several TAFs. One project can have two TAFs on the same core libraries (for example one for a UI and one for services), and a separate project can build its own TAF on top of the same libraries. One engineer can own each TAF while the core libraries stay shared.

When a new major version of a core library appears, run a pilot and an impact analysis first, then decide whether all teams update at once through the core layer's build file or each team moves when ready by changing the dependency in its own business logic layer (practice note).

## 6. Text diagram template (practice note)

```
[Test management] <--results/mapping--> [TAF: test scripts] --> [business logic] --> [core libraries] --> [SUT interface/adaptors] --> SUT
[Configuration mgmt: repo + pipeline + environments + testware versions] feeds all of the above
[Project management: automation backlog and progress]
```

Add one line per adaptor (UI driver, API client, protocol client, database client) and mark which are bought, open source or custom.

## 7. Layer review questions (practice note)

1. Can a new test be written without importing anything from the core layer?
2. If a locator or address changes, in how many places must you edit?
3. Could the core layer be moved to another project without changes?
4. Is there more than one layer with the same purpose?
5. Is any layer there only because a pattern said so?
6. Are logging, reporting and the harness replaceable without touching test scripts?
