# Deliverable 1: Team Members
- Andrew Cambridge
- Anna Egbert
- Brayden Walker
- Connor Harvey
- Ethan Rushforth
- Justin Palmer

# Deliverable 2: Organization

<img width="1056" height="816" alt="org-chart" src="https://github.com/user-attachments/assets/c21e03da-8cb3-4ecb-a780-a5c5bcaf205e" />

# Deliverable 3: Requirements

## Release Features

By the end of this project, we aim to have all of these features. 
> [!NOTE]
>_**Emphasized**_ items are non-negotiable and cannot be dropped or postponed to a future update without crippling the release version.

- _**Flashcards — create and use digital flashcards**_
  - _**Save (and load) flashcard decks**_
  - _**Edit existing decks**_
  - _**"definition" flashcards — expect the answer to be an exact match**_
  - _**"concept" flashcards — user-graded, answer may not be an exact match but should identify key points**_
  - "function" flashcards — define a set of variables and the function that produces the answers, then randomize values each time
    - restrict answer & variables to "neat" values (must be integers, max/min values, etc)
    - display variables within a word problem (or set of word problems) provided when building
- _**Study mode — present a random flashcard's question, take user input, score response**_
- Test/Quiz mode — multiple choice/matching/fill-in-the-blank questions based on a flashcard deck
    - Define allowed question types per card and randomize from that list

## Future Features

Features in this section are to be implemented only after the release project is complete. This section represents features to be added in ANY future version, not necessarily the next.

> [!IMPORTANT]
> Any new features (or extensions of features) not already required by the previous section must fall into this category. 

- Flashcards
  - Update "concept" flashcard grading 
    - addition of an (optional) AI model that can determine whether a free-response answer is conceptually identical
      - AI grading can be overridden by the user
  - Histogram showing learning progress over time for a given deck
    - possibly as detailed as by card
    - reuse data to target frequently missed
  - "sequential" flashcards — place a series of events/steps in order
    - "flowchart" flashcards cards — similar to sequential, but for non-linear processes
  - "checkbox" flashcards — have multiple correct answers
    - can be free-response
    - apply either exact or approximate answer-checking (or AI checker, if implemented)
  - Custom flashcard API — allow advanced users to create their own flashcard types, so long as they create the right interface 
    - provide some kind of package?
  - Cloud storage for decks
- Games
- Convert to a mobile app

## Target Schedule

### Demo 1 (prototype):
- Required feature logic completed
- Simple UI (could be CLI)

### Demo 2 (beta):
- Function flashcards (partial)
- Test/Quiz mode (partial)
- More developed UI (definitely not CLI, but not necessarily pretty either)

### Demo 3 (release):
- Bug-free (as far as we can tell)
- All planned features complete
- UI ready for non-technical users

# Deliverable 4: PERT and Gantt charts

Note that the required features have shifted slightly from deliverable 3. This is intentional; these planned features were more realistic.

if the images fail to embed, the image can be also found [here](https://ganttpert.com/app#csv64=VGFzayxMZXZlbCxTdGFydCxEdXJhdGlvbixQcm9ncmVzcyxQcmVkZWNlc3NvcnMsTm90ZXMsT3B0aW1pc3RpYyxNb3N0IExpa2VseSxQZXNzaW1pc3RpYw0KRGVtbyAxLDEsMjAyNi0xMC0wOCwxMSwwLCwsLCwNCkluaXRpYWxpemUgTmV4dC5qcyByZXBvc2l0b3J5ICsgdG9vbGluZywyLDIwMjYtMTAtMDgsMSwwLCwsMCwwLDENCkNyZWF0ZSBPYmplY3QgaW50ZXJmYWNlcywyLDIwMjYtMTAtMDksMiwwLDIsLDEsMiwzDQpEZWNrIENyZWF0aW9uL0VkaXRpbmcsMiwyMDI2LTEwLTEzLDEsMCwzLCwxLDEsMQ0KQW5zd2VyIHZhbGlkYXRpb24gbG9naWMsMiwyMDI2LTEwLTEzLDIsMCwzLCwxLDEsMg0KRGVjayBTYXZpbmcsMiwyMDI2LTEwLTE0LDIsMCwzLCwxLDEsMg0KRGVjayBMb2FkaW5nLDIsMjAyNi0xMC0xNSwyLDAsMywsMSwxLDINClN0dWR5IG1vZGUgbG9vcCwyLDIwMjYtMTAtMTUsMiwwLDUsLDEsMiwzDQpEZWNrIENyZWF0aW9uIEUyRSB0ZXN0cywyLDIwMjYtMTAtMTksMiwwLDc7Njs0LCwxLDEsMg0KU3R1ZHkgbW9kZSBFMkUgdGVzdHMsMiwyMDI2LTEwLTE5LDIsMCw4LCwxLDIsMw0KQ0kgZGVwbG95bWVudCBwaXBlbGluZSwyLDIwMjYtMTAtMjEsMSwwLDIsLDEsMSwxDQpEZW1vIDEgZmluYWwgdGVzdGluZywyLDIwMjYtMTAtMjIsMSwwLDExOzk7MTAsLDEsMSwxDQpEZW1vIDIsMSwyMDI2LTEwLTEwLDE2LDAsLCwsLA0KQ3VzdG9tIGNhcmQgQVBJIC8gdGVtcGxhdGUgZmlsZSwyLDIwMjYtMTAtMjMsMiwwLDEyLHdoYXQncyB0aGUgd2lsZGVzdCB0aGluZyB3ZSdkIHN1cHBvcnQ_LDEsMSwzDQpEZXNpZ24gc3VwYWJhc2UgZGF0YWJhc2UsMiwyMDI2LTEwLTIzLDIsMCwxMiwsMSwyLDMNClJlc2VhcmNoIHJ1bm5pbmcgdXNlci1wcm92aWRlZCBjb2RlLDIsMjAyNi0xMC0yMywyLDAsMTIsLDEsMiwzDQpDcmVhdGUgbG9naW4vYWNjb3VudCwyLDIwMjYtMTAtMjcsMiwwLDE1LCwxLDEsMg0KU3VwYWJhc2UgZGVwbG95bWVudCwyLDIwMjYtMTAtMjcsMiwwLDE1LCwxLDEsMg0KTG9naW4gRTJFIHRlc3RpbmcsMiwyMDI2LTEwLTI5LDIsMCwxNywsMSwxLDINClVwbG9hZCB1c2VyIGNvZGUgYXMgY3VzdG9tIGZsYXNoY2FyZCwyLDIwMjYtMTAtMjcsMSwwLDE1LCwxLDEsMQ0KQ2xvdWQgc2F2aW5nLDIsMjAyNi0xMC0yOSwyLDAsMTc7MTUsLDEsMSwyDQpDbG91ZCBzYXZpbmcgRTJFIHRlc3RpbmcsMiwyMDI2LTEwLTI5LDIsMCwxOCwsMSwyLDINCkludGVncmF0ZSBjdXN0b20gZmxhc2hjYXJkLDIsMjAyNi0xMC0yOCw1LDAsMTY7MjAsVGhpcyBpcyBvdXIgYmlnZ2VzdCBrbm93biB1bmtub3duLDIsNCw3DQpDdXN0b20gZmxhc2hjYXJkIHNhbmRib3ggcGVuZXRyYXRpb24gdGVzdGluZywyLDIwMjYtMTEtMDQsNCwwLDIzLCwyLDMsNQ0KQ3VzdG9tIGZsYXNoY2FyZCBFMkUgdGVzdGluZywyLDIwMjYtMTEtMTAsMiwwLDE4OzIzOzI0LCwxLDIsMw0KRmluYWwgRGVtbyAyIHRlc3RpbmcsMiwyMDI2LTExLTEzLDEsMCwyNTsyNDsyMjsxOSwsMSwxLDENCkRlbW8gMywxLDIwMjYtMTEtMDgsMTUsMCwsLCwsDQpGdW5jdGlvbiBmbGFzaGNhcmQgaW50ZXJmYWNlLDIsMjAyNi0xMS0xNiwyLDAsMjYsLDEsMiwzDQpJbnB1dC9jb25maWcgcGFyc2VyLDIsMjAyNi0xMS0xOCwyLDAsMjgsLDEsMSwzDQpEZXNpZ24gZnVuY3Rpb24gZmxhc2hjYXJkIGludGVybmFsIGxvZ2ljLDIsMjAyNi0xMS0xOCwyLDAsMjgsLDEsMiwyDQppbXBsZW1lbnQgZnVuY3Rpb24gZmxhc2hjYXJkIGludGVybmFscywyLDIwMjYtMTEtMjAsMywwLDMwLCwyLDIsNQ0KZnVuY3Rpb24gZmxhc2hjYXJkIGRpc3BsYXksMiwyMDI2LTExLTIwLDIsMCwzMCwsMSwxLDMNCmZ1bmN0aW9uIGZsYXNoY2FyZCBFMkUgdGVzdCwyLDIwMjYtMTEtMjUsMiwwLDMyOzMxOzI5LCwxLDEsNQ0KZ2VuZXJhbCBvdmVyaGF1bCwyLDIwMjYtMTEtMjcsNSwwLDMzLCJzZXJ2ZXMgYXMgcGFkZGluZyBhbmQgZmluYWwgdGVzdGluZywgcG9zc2libHkgYWRkaW5nIG1vcmUgZmVhdHVyZXMiLCwsDQpGaW5hbCBEZW1vIDMgdGVzdGluZywyLDIwMjYtMTItMDQsMSwwLDM0LCwsLA0K), though the critical path may not be highlighted (critical tasks are bolded in the PERT calculation table). If images load but look strange, try using the `open image in new tab` option via the right-click menu.

<br>
<img width="602" height="77" alt="pert" src="https://github.com/user-attachments/assets/743b569e-86af-4d3c-b065-15c6875da05e" />

<br>
<img width="484" height="580" alt="Quizlet-but-better-gantt-20261008-2346" src="https://github.com/user-attachments/assets/5aa22760-ca9c-4840-8d75-82fa4a257604" />

# Deliverable 5: Architecture and Design Document

| Contents |
|--|
|[1. Purpose and scope](https://github.com/2026-428-Quizlet-Crew/quizlet/wiki/Deliverables/#1-purpose-and-scope)|
|[2. Goals and Quality Requirements](https://github.com/2026-428-Quizlet-Crew/quizlet/wiki/Deliverables/#2-goals-and-quality-requirements)|
|[3. Architecture Overview](https://github.com/2026-428-Quizlet-Crew/quizlet/wiki/Deliverables/#3-architecture-overview)|
|[4. Subsystems in detail](https://github.com/2026-428-Quizlet-Crew/quizlet/wiki/Deliverables/#4-subsystems-in-detail)|
|[5. Data Design](https://github.com/2026-428-Quizlet-Crew/quizlet/wiki/Deliverables/#5-data-design)|
|[6. Deployment, support, and cost](https://github.com/2026-428-Quizlet-Crew/quizlet/wiki/Deliverables/#6-deployment-support-and-cost)|
|[7. Hard problems and risks](https://github.com/2026-428-Quizlet-Crew/quizlet/wiki/Deliverables/#7-hard-problems-and-risks)|

## 1. Purpose and scope

Quizlet BB is a customizable flashcard website that, other than a remote database, runs entirely on the client. Its main distinction is that users can create custom flashcards (using TypeScript/JavaScript) that follow the project’s interface, then have the app render and display them.

Planned features include deck creation, editing, saving, and loading; flashcard and quiz modes; custom flashcards; and cloud saving for logged-in users. Users can also export decks to a file and import them later. A function flashcard will be provided as an example custom flashcard and as a test of how custom-card system functions for card developers.

This document describes the system’s major parts, how they connect, the main design choices, and the technical risks to address early.

## 2. Goals and quality requirements

The project must address all of the quality areas in the assignment. The most relevant constraints are that the project has the financial backing of a handful of college students (leading to a total budget of $0), it must be built entirely in less than a single semester, and that the app will be running in a browser.

| Quality | Design goal |
|---|---|
| **Reliability** | Avoid losing deck data. Validate decks and custom-card inputs, handle storage failures clearly, and support file export and re-import. Extensive testing will be performed on each system to ensure proper handling of edge cases. |
| **Performance** | Keep common deck and study interactions responsive and snappy. Custom cards should not be able to block the page indefinitely. |
| **Functionality** | Support deck creation, editing, flashcard mode (answer is simply displayed on request), quiz mode (user input is scored against flashcard answer), support for user-built flashcards, cloud saving for logged-in users, and file export/import. |
| **Competitiveness** | Stand out through user-written custom flashcards and flexible grading, rather than only through standard study modes. |
| **Compatibility** | Work as a website in all major browsers (Firefox, Chromium/Chrome, and Safari/Webkit)|
| **Lifespan** | Exported files provide a way for users to keep their work. The project is only planned to be live for this December's final exam season; keep the card interface and deck format maintainable just in case. |
| **Deployment** | Deploy the web app through Vercel and use Supabase for authentication and cloud storage. |
| **Support** | Treat support and maintenance as limited to the class and hobby project. Post-semester support is not guaranteed, but is possible assuming financial feasibility. Project will remain public for self-hosting. |
| **Cost** | Use free hosting and service tiers where possible; design should function within the limits of those tiers. |

## 3. Architecture overview

The current repository organization is:

```mermaid
flowchart TD
    A["App"] --> B["Components"]
    A --> C["Hooks"]
    B --> C
    B --> D["Service"]
    C --> D
    D --> E["Storage"]
```
Edges between folders represent permitted dependencies. An additional `Shared` folder is accessible by all layers.

Our system architecture is approximately the following:

| System | Description |
| -- | -- |
| Storage | Consists of a localStorage implementation as well as a remote database provided by Supabase. Supabase was chosen to enable us to forgo having a backend, and simply make direct calls to the database from the client (safely) |
| Authentication | Also via supabase, to enable their RLS features (critical for security) |
| Deck Management | Drives the exporting, loading, creating, and editing processes for flashcard decks |
| Quiz Mode | Poses questions to be answered by the user from a deck (retrieved from Deck Management/memory) |
| Flashcard Mode | Similar to Quiz Mode, except it simulates a standard paper flashcard instead of an interactive quiz |
| Custom Flashcard | Each custom flashcard is an independent system that interacts with interfaces exposed by Deck Management, Quiz Mode, and Flashcard Mode. The system is heavily sandboxed for security purposes |

The interaction between these systems is shown here:

```mermaid
flowchart BT
subgraph Storage
  Local[(localStorage)]
  Cloud@{ shape: cloud, label: "Cloud Storage via Supabase"}
end
subgraph Sandbox
 CF[[Custom Flashcard]]
end
A["Authentication (via Supabase)"] --> Cloud
DM["Deck Management"] --> Storage
Sandbox --> DM
Sandbox --> FM["Flashcard Mode"]
FM --> DM
Sandbox --> QM["Quiz Mode"]
QM --> DM
```

## 4. Subsystems in Detail

### Storage

This system manages storing flashcard decks and custom code. Since the Deck Management system will deal with converting flashcards into a storeable file format, both localStorage and cloud storage can simply store these files (likely as text) and retrieve them upon request.

### Auth

Supabase provides a pre-built authorization system that can be easily integrated into an app. The `SupabaseClient` class provided by the `@supabase/supabase-js` package exposes auth functions in addition to standard query functions, and manages almost every aspect of authorization. The way to interface with this object is well-documented, and implementation should follow Supabase documentation.

### Deck Management

This is the most critical system of the app, as it produces and manages the `Deck` and `Flashcard` objects used everywhere else. Most engineering here will be data design (see [section 5](https://github.com/2026-428-Quizlet-Crew/quizlet/wiki/Deliverables/#5-data-design)). However, it will also need to modify that data and convert it into saveable formats (csv or json are likely candidates). Decks should be able to add or remove flashcards, and all possible options for individual flashcard configurations should be visible and make their function obvious. In regards to exporting and importing files, a distinction should be made between whether a user is exporting a deck to share (which would need to remove personal history) or to save for personal use. Lastly, all data formats need to be validated and errors should be clearly presented to the user while also remaining recoverable.

### Flashcard Mode

This system is by far the simplest. It merely needs to loop through each flashcard, rendering one side, then flipping (rendering the other side) on the user's request. If time permits, we may add a way for the user to mark a card for restudying, and allow them to redo this subset of the deck once each card has been viewed.

### Quiz Mode

This system is another loop similar to Flashcard mode, but graded. There will be several grading scales flashcards can use: binary (right/wrong), stars (out of 5) and percentage(rounded to the nearest 1%). These may be implemented as a single value with different display modes, or could use wholly distinct values under the hood; the particulars are beyond the scope of this document. There will also be two modes of grading: user-driven (the user scores their own answer—useful for large blocks of text) or automatic (with an option for the user to override with their own score). Scores will be tracked with each card, and the data displayed to the user at the end of the session. Further use of this scoring data is possible, but will be "bonus" functionality to be added if time permits.

### Custom Flashcards

Custom flashcards will exist as their own system, provided they implement the right interfaces. They will need to implement a "save" function that converts their data into a text string, and also a "load" function that can extract this data and construct a flashcard object. This flashcard object will need to provide methods for editing/creating cards (including UI), though we will provide prebuilt methods and components for the most common formats (LaTeX, Markdown, raw text, etc.). Flashcards will need to implement similar methods for rendering in the Flashcard and Quiz modes, as well as validation for the Quiz Mode (though again, we will provide common methods that can be called/copied in). 

This system has the most unknown unknowns, so much of the implementation will require a degree of research or trial and error. Hence, this system gets the bulk of our available development time (at least 1.5 demos will be spent here). 

We will be implementing a "Function" flashcard to refine the interface. Function flashcards aim to provide randomly generated values to populate word problems (provided with the card, not AI generated) as well as a function to determine the answer of said word problem. This requires building some form of algebraic calculator, as well as a way to generate inputs in such a way that the output is reasonable for any arbitrary formula (as in, not 10 decimal places. It is undetermined whether we will have enough time to give the user full control over both input AND output bounds, but the important part is testing our interface, so it doesn't particularly matter). 

We will also need to modify the file import/export design made for the Deck Manager so that we can provide a `.zip` file of interfaces, and receive a `.zip` of a completed flashcard. 

Most importantly, ustom-card code is untrusted and must run in an isolated sandbox. It should receive only the card data needed for the current operation and communicate with the app through a narrow, validated interface. It must not have access to deck storage, authentication state, or the Supabase client. Row Level Security protects database operations and will prevent data breaches, but it is not a substitute for isolating custom code.

## 5. Data design

A deck contains the information needed to identify and display its cards. Cards need to distinguish their content from the implementation that renders and grades them. For a custom card, that likely means storing card data separately from the custom-card implementation or type it uses.

Our current model has the following objects:

- **Deck:** identifier, title, array of contained cards, custom card type implementations, and ownership or storage information.
- **Card:** identifier, card type, prompt or card data, answer history, and any grading configuration.
- **Custom Card:** identifier, custom type, answer history, and data string (to be parsed by the custom implementation) 

It is vital that all interfaces remain as stable as possible in order to prevent custom cards from becoming obsolete across versions.

## 6. Deployment, support, and cost

The website will use Next.js and deploy on Vercel. Supabase is the planned authentication and cloud storage provider. The project will rely on free service tiers and is not intended to have long-term hosting or support commitments.

The team should document how to configure deployment and required Supabase settings so another team member can reproduce the release. The design should also make the export/import path usable if hosted access ends, so that interested users can continue to use their flashcards (by cloning our repository). 

## 7. Hard problems and risks

1. **Sandboxing user-written cards.** Custom code must be isolated from user data and app credentials while still being able to render and grade a card. This is the largest architectural risk and should be tested before building many card types.
2. **Defining a durable custom-card interface.** The interface must support rendering, input, grading, and multiple grading scales. Changes to it may break existing custom cards, so its contract and versioning need early attention.
3. **Saving and transferring decks.** localStorage, Supabase, and exported files must represent decks consistently. Import should validate files and report unsupported or invalid content without silently losing work.
4. **Maintaining consistent grading behavior.** The app must support self-grading for concept cards and grading implemented by custom cards while giving users understandable results.
5. **Testing the function-card example.** Because it is intended as an extensive test of the custom-card system, it should exercise configuration, randomized values, prompt display, answer generation, and grading.

# Deliverable 6: Test/Quality Assurance Plan

## Aims

It is impossible to build a bug-free system within the time/budget constraints we are working under. Our goal is to ensure that the bugs that do remain are limited in scope and severity. Additionally, a number of our group members have discussed the idea of forking our project at the end of the semester and building in additional functionality for their own benefit, so we will need to ensure that our codebase is simple to understand (especially since developers are a critical part of our target user group.

## Automated Processes (day-to-day):

We have a number of automated processes that will be run on each push, commit, and PR. These processes must succeed before any push is approved, and can also be run at any time by a developer.

1. Testing — In order to ensure consistent functionality across changes, it is important that each component, in the same PR it is implemented in, have an accompanying unit test that validates whether it properly implements its appropriate interface. These will be via Jest, and have a minimum code coverage requirement (likely 80%, though adjustments may be made). While code coverage is not a perfect metric to measure tests with, it will help ensure a minimum benchmark to be met. Additionally, we will use Playwright to write an integration/E2E test for each feature as it is completed. These will serve as smoke tests to ensure the system as a whole is functioning properly, while more comprehensive testing will be left to the unit tests.

2. Linting and Code Quality — We will be using ESLint to enforce various coding conventions, as well as catch common code smells like unused variables, unreachable imports, and others. Also, we’ve added Dependency Cruiser to enforce the file/module structure rules laid out in our architectural document, as well as graph each module’s file structure and dependencies. Dependency Cruiser will help prevent circular dependencies, out-of-bounds imports, avoid dependencies on test code, and a few other dependency rules (see the config file for exact details). We’ve configured it to automatically diagram our dependency structure, which can help reveal where components and systems are tightly-coupled (and where they aren’t).

## Scheduled QA (big picture):

During the scheduling process, we dedicated around 60% of our time to planned testing, debugging, or other required maintenance processes. 

For the first demo, we plan to have almost all of the necessary (and extremely simple) functionality for a standard quiz/flashcard app. The main purpose here is to serve as a proof-of-concept of our architecture and the broader details of the system interfaces so that their functionality can be proven before we are too far along to make changes (at the time of writing, this has proven to be a good decision—issues have arisen that were corrected in a few minutes, but might have taken weeks if done later).
By the second demo, we will have entirely finished the functionality of our website. All the features that we want present will be implemented—cloud saving, uploading and running custom flashcard code—and our interfaces will be mostly finalized. We should be fairly confident that our system works at this point, thanks to the concurrent development of unit and integration tests, though we will likely be aware of many non-critical bugs that could be fixed.

The entirety of our development for the third demo will involve identifying and fixing bugs, as well as actually using the website to help identify (and correct) pain points in its use. Our team will be building at least one custom flashcard that has a significant degree of complexity. The aim here is to understand how the process will look from the user’s perspective and see what problems they might encounter. At this stage, we may also reach out to friends and family and invite them to try our website (similar to Early Access in many video games). By getting real-world users, we’ll be able to see how our app actually behaves in the real world with many different configurations and receive feedback or learn of bugs that could go unnoticed otherwise. We’ll already know the app works thanks to our work for demo 2, but by the time of our final demo, we’ll be able to say that it works *well*.


