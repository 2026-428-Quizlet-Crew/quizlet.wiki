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

## Deliverable 4: PERT and Gantt charts

Note that the required features have shifted slightly from deliverable 3. This is intentional; these planned features were more realistic.

if the images fail to embed, the image can be also found [here](https://ganttpert.com/app#csv64=VGFzayxMZXZlbCxTdGFydCxEdXJhdGlvbixQcm9ncmVzcyxQcmVkZWNlc3NvcnMsTm90ZXMsT3B0aW1pc3RpYyxNb3N0IExpa2VseSxQZXNzaW1pc3RpYw0KRGVtbyAxLDEsMjAyNi0xMC0wOCwxMSwwLCwsLCwNCkluaXRpYWxpemUgTmV4dC5qcyByZXBvc2l0b3J5ICsgdG9vbGluZywyLDIwMjYtMTAtMDgsMSwwLCwsMCwwLDENCkNyZWF0ZSBPYmplY3QgaW50ZXJmYWNlcywyLDIwMjYtMTAtMDksMiwwLDIsLDEsMiwzDQpEZWNrIENyZWF0aW9uL0VkaXRpbmcsMiwyMDI2LTEwLTEzLDEsMCwzLCwxLDEsMQ0KQW5zd2VyIHZhbGlkYXRpb24gbG9naWMsMiwyMDI2LTEwLTEzLDIsMCwzLCwxLDEsMg0KRGVjayBTYXZpbmcsMiwyMDI2LTEwLTE0LDIsMCwzLCwxLDEsMg0KRGVjayBMb2FkaW5nLDIsMjAyNi0xMC0xNSwyLDAsMywsMSwxLDINClN0dWR5IG1vZGUgbG9vcCwyLDIwMjYtMTAtMTUsMiwwLDUsLDEsMiwzDQpEZWNrIENyZWF0aW9uIEUyRSB0ZXN0cywyLDIwMjYtMTAtMTksMiwwLDc7Njs0LCwxLDEsMg0KU3R1ZHkgbW9kZSBFMkUgdGVzdHMsMiwyMDI2LTEwLTE5LDIsMCw4LCwxLDIsMw0KQ0kgZGVwbG95bWVudCBwaXBlbGluZSwyLDIwMjYtMTAtMjEsMSwwLDIsLDEsMSwxDQpEZW1vIDEgZmluYWwgdGVzdGluZywyLDIwMjYtMTAtMjIsMSwwLDExOzk7MTAsLDEsMSwxDQpEZW1vIDIsMSwyMDI2LTEwLTEwLDE2LDAsLCwsLA0KQ3VzdG9tIGNhcmQgQVBJIC8gdGVtcGxhdGUgZmlsZSwyLDIwMjYtMTAtMjMsMiwwLDEyLHdoYXQncyB0aGUgd2lsZGVzdCB0aGluZyB3ZSdkIHN1cHBvcnQ_LDEsMSwzDQpEZXNpZ24gc3VwYWJhc2UgZGF0YWJhc2UsMiwyMDI2LTEwLTIzLDIsMCwxMiwsMSwyLDMNClJlc2VhcmNoIHJ1bm5pbmcgdXNlci1wcm92aWRlZCBjb2RlLDIsMjAyNi0xMC0yMywyLDAsMTIsLDEsMiwzDQpDcmVhdGUgbG9naW4vYWNjb3VudCwyLDIwMjYtMTAtMjcsMiwwLDE1LCwxLDEsMg0KU3VwYWJhc2UgZGVwbG95bWVudCwyLDIwMjYtMTAtMjcsMiwwLDE1LCwxLDEsMg0KTG9naW4gRTJFIHRlc3RpbmcsMiwyMDI2LTEwLTI5LDIsMCwxNywsMSwxLDINClVwbG9hZCB1c2VyIGNvZGUgYXMgY3VzdG9tIGZsYXNoY2FyZCwyLDIwMjYtMTAtMjcsMSwwLDE1LCwxLDEsMQ0KQ2xvdWQgc2F2aW5nLDIsMjAyNi0xMC0yOSwyLDAsMTc7MTUsLDEsMSwyDQpDbG91ZCBzYXZpbmcgRTJFIHRlc3RpbmcsMiwyMDI2LTEwLTI5LDIsMCwxOCwsMSwyLDINCkludGVncmF0ZSBjdXN0b20gZmxhc2hjYXJkLDIsMjAyNi0xMC0yOCw1LDAsMTY7MjAsVGhpcyBpcyBvdXIgYmlnZ2VzdCBrbm93biB1bmtub3duLDIsNCw3DQpDdXN0b20gZmxhc2hjYXJkIHNhbmRib3ggcGVuZXRyYXRpb24gdGVzdGluZywyLDIwMjYtMTEtMDQsNCwwLDIzLCwyLDMsNQ0KQ3VzdG9tIGZsYXNoY2FyZCBFMkUgdGVzdGluZywyLDIwMjYtMTEtMTAsMiwwLDE4OzIzOzI0LCwxLDIsMw0KRmluYWwgRGVtbyAyIHRlc3RpbmcsMiwyMDI2LTExLTEzLDEsMCwyNTsyNDsyMjsxOSwsMSwxLDENCkRlbW8gMywxLDIwMjYtMTEtMDgsMTUsMCwsLCwsDQpGdW5jdGlvbiBmbGFzaGNhcmQgaW50ZXJmYWNlLDIsMjAyNi0xMS0xNiwyLDAsMjYsLDEsMiwzDQpJbnB1dC9jb25maWcgcGFyc2VyLDIsMjAyNi0xMS0xOCwyLDAsMjgsLDEsMSwzDQpEZXNpZ24gZnVuY3Rpb24gZmxhc2hjYXJkIGludGVybmFsIGxvZ2ljLDIsMjAyNi0xMS0xOCwyLDAsMjgsLDEsMiwyDQppbXBsZW1lbnQgZnVuY3Rpb24gZmxhc2hjYXJkIGludGVybmFscywyLDIwMjYtMTEtMjAsMywwLDMwLCwyLDIsNQ0KZnVuY3Rpb24gZmxhc2hjYXJkIGRpc3BsYXksMiwyMDI2LTExLTIwLDIsMCwzMCwsMSwxLDMNCmZ1bmN0aW9uIGZsYXNoY2FyZCBFMkUgdGVzdCwyLDIwMjYtMTEtMjUsMiwwLDMyOzMxOzI5LCwxLDEsNQ0KZ2VuZXJhbCBvdmVyaGF1bCwyLDIwMjYtMTEtMjcsNSwwLDMzLCJzZXJ2ZXMgYXMgcGFkZGluZyBhbmQgZmluYWwgdGVzdGluZywgcG9zc2libHkgYWRkaW5nIG1vcmUgZmVhdHVyZXMiLCwsDQpGaW5hbCBEZW1vIDMgdGVzdGluZywyLDIwMjYtMTItMDQsMSwwLDM0LCwsLA0K), though the critical path may not be highlighted (critical tasks are bolded in the PERT calculation table). If images load but look strange, try using the `open image in new tab` option via the right-click menu.

PERT
<img width="402" height="51" alt="pert" src="https://github.com/user-attachments/assets/743b569e-86af-4d3c-b065-15c6875da05e" />

Gantt
<img width="192" height="290" alt="Quizlet-but-better-gantt-20261008-2346" src="https://github.com/user-attachments/assets/5aa22760-ca9c-4840-8d75-82fa4a257604" />

