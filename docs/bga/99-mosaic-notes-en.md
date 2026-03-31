# MOSAIC for BGA - Pre-Implementation Notes

## Purpose

This document is a pre-implementation memo for building MOSAIC on BGA.

It is not a general BGA theory note.
It describes how **this specific MOSAIC project** should be approached.

Intended readers:

- Shibuyan
- Codex
- any future developer working on this project

---

## Project context

## 1. Nature of this project
The MOSAIC rights holder is positive about publishing the game on BGA and wants the game to appear there.

Therefore, this should be treated as:

- not an unofficial fan-made adaptation
- but a BGA implementation project developed with rights-holder cooperation

However, actual BGA development for MOSAIC is expected to require:

- completion of the publisher-side license authorization flow

before the game can properly move into the BGA Studio implementation phase.

---

## 2. Relationship to the existing standalone web version
MOSAIC already has a standalone web version with features such as:

- local play
- CPU play
- online play
- 2D rendering
- 3D rendering
- custom digital presentation features such as playback and effects

The BGA version is **not** a direct port of that application.

The BGA version should instead be treated as a separate implementation aligned with:

- the BGA framework
- the BGA state-machine model
- the BGA UI guidelines
- BGA’s human-vs-human online play philosophy

The existing web version should be used mainly as:

- a reference for rules
- a reference for board and piece concepts
- a reference for terminology
- a reference for overall player experience goals

---

## 3. What the BGA version should prioritize
The primary goal of MOSAIC on BGA is:

**to let people who know the physical game play it naturally online against another human**

Therefore, priorities should be:

### High priority
- online human-vs-human play
- accurate rule implementation
- stable turn progression
- BGA-compatible UI
- recognizability for players who know the physical game

### Lower priority
- flashy custom presentation
- rich UI patterns from the standalone web version
- CPU play
- local hotseat play
- digital-only embellishments that make the game feel different

---

## Scope policy

## 4. Initial scope
The first BGA version of MOSAIC should start as small as possible.

Suggested initial scope:

- two-player play
- core rule implementation
- turn progression
- move legality validation
- move application
- end-game detection
- minimal necessary state display
- UI aligned with standard BGA expectations

At this stage:

- CPU play is out of scope
- advanced effects are out of scope

---

## 5. Features not to bring into the initial BGA version
Some features from the standalone web version are likely **not** part of the initial BGA scope:

- CPU logic
- local same-screen play assumptions
- rich replay presentation
- 3D-first UI structure
- standalone-app style heavy overlays
- custom digital embellishments not needed for faithful online play

These can be reconsidered later if needed, but they should not define the first BGA implementation.

---

## Implementation principles

## 6. Core implementation principles for MOSAIC on BGA

### 6-1. Server is the source of truth
- board state should be stored on the server
- move legality should be validated in PHP
- the client must not own rule authority

### 6-2. Use explicit state-machine design
- turn progression should not be hidden inside vague condition chains
- `states.inc.php` should be treated as a central design file
- conceptually distinct gameplay phases should become explicit states when appropriate

### 6-3. Keep UI aligned with BGA patterns
- use player panels
- use status bar actions
- avoid hiding important information too much
- aim for a UI that feels native to BGA

### 6-4. Prioritize fidelity to the original game
- respect the flow of the physical MOSAIC game
- do not over-digitalize it
- make it feel like a natural board game adaptation

---

## 7. Early state model draft
This is not yet a final design, but the initial mental model may include states like:

- `gameSetup`
- `playerTurn`
- `resolveMove`
- `nextPlayer`
- `checkEnd`
- `gameEnd`

Possible future additions depending on rules:

- `resolveMosaic`
- `resolveChain`
- `applyScore`
- `cantPlay`
- `specialResolution`

Principle:
**if a phase is conceptually distinct in the board game flow, it should be considered for an explicit BGA state**

---

## 8. What Codex should assume
Codex should support this BGA MOSAIC implementation under the following assumptions.

### Required reading
Before proposing or editing code, read:

- `docs/bga/01-framework-overview-en.md`
- `docs/bga/02-gamestates-en.md`
- `docs/bga/03-guidelines-en.md`

### Implementation attitude
Codex should:

- avoid importing React/Vite architectural assumptions
- assume server-authoritative rule logic
- treat the game flow as an explicit state machine
- prefer BGA-standard UI patterns
- avoid suggestions that reduce fidelity to the original game
- avoid introducing unnecessary dependencies or large custom frameworks

### Helpful proposal types
Codex may propose:

- better state separation
- clearer status bar actions
- cleaner player panel information placement
- naming improvements
- better separation of notifications and rendering
- maintainable structure improvements

### Proposal types to avoid
Codex should avoid proposing:

- a front-end-dominant architecture rewrite
- moving core rule logic into the client
- flashy UI redesigns that break the BGA feel
- premature scope expansion for the first version

---

## UI direction

## 9. UI principles for MOSAIC on BGA
The UI should aim for:

- immediate recognition by physical MOSAIC players
- the board as the visual center
- visible necessary information
- important actions not being hidden
- usability on smaller screens
- a natural fit for BGA users

### Board
- keep the board visually central
- avoid decorative elements that compete with the board
- prioritize clarity over spectacle

### Secondary information
- player-specific information should go to player panels
- temporary actions should go to the status bar
- additional explanation can use tooltips when needed

### Custom UI
- only introduce custom UI when clearly justified
- avoid too many overlays or modal-heavy flows

---

## Asset direction

## 10. Piece presentation
At the moment, piece colors are aligned with the official physical product lineup.
There is also a possibility that the rights holder may later provide official piece image assets.

Therefore, the implementation should keep open the possibility of moving from:

- color-based piece rendering

to:

- official image-asset-based rendering

in the future.

However, the initial BGA version should prioritize:

- stable implementation
- clarity
- readability

### Practical policy
- start with the simplest readable presentation
- keep future asset replacement possible
- do not make advanced 2D/3D presentation a first-version requirement

---

## Stakeholder strengths

## 11. Strength of the current project network
This project has several advantages:

- direct contact with the rights holder
- access to a board game café context
- access to strong competitive/community stakeholders
- easy access to knowledgeable playtesters familiar with MOSAIC

Therefore, testing and review should strongly prioritize:

**early feedback from people who know the physical game well**

---

## Suggested development phases

## 12. Recommended phases

### Phase 0
- learn BGA
- complete Studio tutorial work
- prepare documentation
- wait for publisher-side license completion

### Phase 1
- minimal MOSAIC implementation
- basic board
- turn progression
- legality checks
- end-game handling

### Phase 2
- UI refinement
- clearer state communication
- readability improvements
- playtesting

### Phase 3
- rights-holder review
- BGA-compatibility refinement
- pre-submission quality pass

---

## How to use this document

## 13. Usage
This document should be revisited:

- before starting MOSAIC implementation on BGA
- during state-machine design
- before asking Codex to implement features
- when making UI decisions
- when scope starts to expand too quickly

---

## Final note

The BGA version of MOSAIC is not a copy of the standalone web version.

The goal is:

**to create a faithful, natural online adaptation of physical MOSAIC within the conventions and strengths of BGA**