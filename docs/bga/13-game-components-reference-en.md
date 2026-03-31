# Game Components Reference - Choosing and Using Official BGA Components

## Purpose

This document is a Codex-friendly reference for the **official reusable game components** available in Board Game Arena (BGA).

It is intended to answer a practical implementation question:

**“Before building a custom system, is there already an official BGA component that fits this need?”**

This is not a verbatim copy of the BGA Wiki. It is a structured working reference for implementation and component selection.

---

## Scope

This document focuses on the official reusable components listed in the current BGA Studio documentation, including:

### PHP components
- `Deck`
- `PlayerCounter`
- `TableCounter`

### JavaScript components
- `Counter`
- `Draggable`
- `ExpandableSection`
- `Scrollmap`
- `Stock`
- `Zone`
- `bga-animations`
- `bga-cards`
- `bga-dice`
- `bga-autofit`
- `bga-score-sheet`

It also explains when each component is a good fit, when it is not, and what Codex should consider before introducing it. ([Studio](https://en.doc.boardgamearena.com/Studio))

---

## 1. Why component selection matters

The BGA Studio documentation explicitly lists a set of official reusable components as part of the framework surface. These are intended to reduce duplicated effort for common interaction and rendering patterns. ([Studio](https://en.doc.boardgamearena.com/Studio))

This means that for many implementation problems, the first question should not be:

- “How do we build this from scratch?”

but rather:

- “Is there already an official component designed for this exact pattern?”

### Practical rule for Codex

Before inventing a custom subsystem, check whether the problem is really one of:

- cards or card zones
- counters
- drag-and-drop
- scrollable / pannable game area
- grouped display of items
- animations
- dice rendering
- text-fitting
- score-sheet presentation

If yes, an official component may already exist. ([Studio](https://en.doc.boardgamearena.com/Studio))

---

## 2. High-level decision guide

A practical first-pass selection guide:

- **Need card piles / hands / draw / discard / shuffle on server?** -> `Deck`
- **Need numeric counters persisted on server?** -> `PlayerCounter` / `TableCounter`
- **Need numeric counters displayed on client only?** -> `Counter`
- **Need drag-and-drop interactions?** -> `Draggable`
- **Need collapsible UI sections?** -> `ExpandableSection`
- **Need a large scrollable board area?** -> `Scrollmap`
- **Need a displayed set of items at known positions?** -> `Stock`
- **Need a zone where several items come and go and should be arranged together?** -> `Zone`
- **Need structured animation flow?** -> `bga-animations`
- **Need modern card UI helpers?** -> `bga-cards`
- **Need dice UI helpers?** -> `bga-dice`
- **Need text to fit inside fixed-size UI?** -> `bga-autofit`
- **Need end-game animated score summary?** -> `bga-score-sheet`

This guide is a project-oriented interpretation of the current official component list. ([Studio](https://en.doc.boardgamearena.com/Studio))

---

## 3. PHP components

## 3.1 `Deck`

### What it is

The BGA Studio file reference describes **Deck** as a PHP component to manage cards, including deck creation, hands, picking cards, moving cards, and shuffling. ([Studio](https://en.doc.boardgamearena.com/Studio))

### Good fit when

Use `Deck` when the game truly has card-like entities and card-zone movement such as:

- draw piles
- discard piles
- player hands
- face-up / face-down card locations
- shuffle behavior
- standard movement between logical card containers

### Not a good fit when

Do **not** use `Deck` simply because a game has “pieces”.

If the entities are spatial board pieces, placed tokens, or geometric structures that do not behave like cards moving between card zones, `Deck` is probably the wrong abstraction.

### Codex guidance

Use `Deck` when the game model genuinely benefits from the vocabulary of:

- draw
- deal
- move card
- shuffle
- hand
- visible / hidden card locations

Otherwise, custom domain tables and rule helpers are often clearer.

### MOSAIC relevance

For a MOSAIC adaptation, `Deck` is probably not central unless a future mode introduces card-like scenario content or setup helpers. The main game itself is spatial rather than card-driven.

---

## 3.2 `PlayerCounter` and `TableCounter`

### What they are

The official component docs describe:

- **PlayerCounter** for per-player counters
- **TableCounter** for shared table-wide counters

They support initialization in `setupNewGame`, retrieval, setting, incrementing, and front-end update notifications such as `setPlayerCounter` and `setTableCounter`. ([PlayerCounter and TableCounter](https://en.doc.boardgamearena.com/PlayerCounter_and_TableCounter))

### Good fit when

Use these when the game has persistent numeric values such as:

- score
- resources
- action counts
- shared round markers
- global pool counts
- move counters
- per-player token totals

### Not a good fit when

Do not use them for complex state that is only *incidentally* numeric.

Examples of poor fit:

- a numeric code that actually encodes many meanings
- board occupancy that happens to be countable but is better represented as rows/cells/pieces
- a rich phase structure disguised as numbers

### Codex guidance

If the game conceptually has “a counter”, use the counter component.  
If it conceptually has “structured state”, do not flatten it into counters just because a number can represent it.

### MOSAIC relevance

Potentially useful for:

- move count
- turn count
- score-like derived counters if needed
- optional analytics / stats-like live display

But not for representing the board structure itself.

---

## 4. JavaScript components

## 4.1 `Counter`

### What it is

The Studio page lists **Counter** as a JS component to manage a counter that can increase or decrease, with the example of a player's score. ([Studio](https://en.doc.boardgamearena.com/Studio))

### Good fit when

Use `Counter` when the client needs to display changing numeric values such as:

- visible score
- local UI counters
- displayed totals
- animated numeric increments/decrements

### Not a good fit when

Do not use it as a substitute for authoritative server state.  
It is a display/UI helper, not a rules engine.

### Codex guidance

Use `Counter` to **show** numbers cleanly.  
Use server-side state and notifications to **decide** what those numbers should be.

---

## 4.2 `Draggable`

### What it is

The Studio page lists **Draggable** as a JS component to manage drag-and-drop actions. ([Studio](https://en.doc.boardgamearena.com/Studio))

### Good fit when

Use `Draggable` when drag is genuinely the clearest interaction model, for example:

- dragging pieces to destinations
- dragging tiles/cards between visible areas
- manipulating objects in a way that is spatially natural

### Not a good fit when

Avoid drag-and-drop when the game works more reliably with:

- click-to-select then click-to-place
- tap-to-select on mobile
- explicit button-driven actions

This is especially important because drag-heavy interfaces can become awkward on touch devices and under responsive layout constraints. The broader Studio docs separately call out mobile support and layout guidance as part of the framework expectations. ([Studio](https://en.doc.boardgamearena.com/Studio))

### Codex guidance

Choose `Draggable` only if it improves clarity for both desktop and mobile users.  
Do not assume drag is more “modern”; often it is more fragile.

### MOSAIC relevance

Probably optional rather than necessary. A click/tap placement model may be cleaner and safer than drag for a precise spatial strategy game.

---

## 4.3 `ExpandableSection`

### What it is

The Studio page lists **ExpandableSection** as a JS component to manage a rectangular block of HTML that can be displayed or hidden. ([Studio](https://en.doc.boardgamearena.com/Studio))

### Good fit when

Use it for secondary UI sections such as:

- help panels
- advanced detail panels
- logs / history side sections
- optional status summaries
- collapsible setup / explanation areas

### Not a good fit when

Do not hide critical always-needed gameplay information inside collapsible sections by default.

### Codex guidance

Use `ExpandableSection` for secondary or optional interface density, not for core game actions players must constantly access.

---

## 4.4 `Scrollmap`

### What it is

The Studio page lists **Scrollmap** as a JS component for a scrollable game area and explicitly notes it is useful when the game area can be effectively infinite, with examples such as Saboteur or Takenoko. ([Studio](https://en.doc.boardgamearena.com/Studio))

### Good fit when

Use `Scrollmap` when the play area is:

- large
- pannable
- larger than the viewport
- not naturally bounded to a compact fixed board

### Not a good fit when

Do not introduce `Scrollmap` for a compact board that already fits naturally on screen.

It can add complexity without benefit if the board is small enough to render directly with responsive scaling.

### Codex guidance

Ask these questions before using it:

- Is the play area truly larger than a normal fixed game panel?
- Is panning part of the natural interaction model?
- Will mobile users benefit from it, or will it create gesture friction?

### MOSAIC relevance

Probably unnecessary if the board remains compact and self-contained.  
Potentially useful only if a future variant introduces a larger or expanding play area.

---

## 4.5 `Stock`

### What it is

The Studio page lists **Stock** as a JS component to manage and display a set of game elements displayed at a position. ([Studio](https://en.doc.boardgamearena.com/Studio))

### Good fit when

Use `Stock` for visible collections of items such as:

- cards in a display row
- tiles in a market
- tokens in a reserve
- selectable sets of items shown together

### Not a good fit when

Do not force `Stock` to represent a strongly geometric board if the board has its own spatial semantics and cell logic.

### Codex guidance

Use `Stock` for “a displayed set of things”.  
Do not use it when what you really need is “a board with domain-specific placement rules”.

### MOSAIC relevance

Possible fit for off-board reserves or optional UI trays, but probably not for the core board structure.

---

## 4.6 `Zone`

### What it is

The Studio page lists **Zone** as a JS component for a board area where several game elements can come and leave, while still being displayed neatly together. It specifically contrasts this with board areas that need grouped arrangement rather than exact fixed positions. ([Studio](https://en.doc.boardgamearena.com/Studio))

### Good fit when

Use `Zone` for places like:

- token holding areas
- grouped discard or waiting areas
- collections that should cluster visually
- display spots where order/packing matters more than exact coordinates

### Not a good fit when

Do not use `Zone` when each object has a precise logical coordinate on the board.

### Codex guidance

Use `Zone` when the UI need is “show these together nicely in one area” rather than “place each element at an exact geometric coordinate”.

### MOSAIC relevance

Probably more useful for side areas than for the main board.

---

## 5. Modern JS helper components

## 5.1 `bga-animations`

### What it is

The Studio page lists **bga-animations** as an official JS component for animations. ([Studio](https://en.doc.boardgamearena.com/Studio))

The dedicated documentation explains that it is Promise-based and can handle scale/rotation cases that are awkward with older Dojo-based animation approaches. ([BgaAnimations](https://en.doc.boardgamearena.com/BgaAnimations))

### Good fit when

Use it when the game needs:

- orderly animation sequences
- async-friendly notification handling
- animations with transforms such as scale/rotation
- maintainable animation flow rather than ad hoc timeouts

### Not a good fit when

Do not introduce complex animation plumbing if the game only needs trivial visual feedback.

### Codex guidance

For visual games, this is one of the most important modern helpers.  
Prefer notification-driven, Promise-friendly animation flow over scattered local animation hacks. The broader BGA client model already leans toward Promise-capable notification handlers. ([Studio](https://en.doc.boardgamearena.com/Studio))

### MOSAIC relevance

High.  
If MOSAIC needs polished piece placement and board-update animations, `bga-animations` is one of the strongest candidates among the official components.

---

## 5.2 `bga-cards`

### What it is

The Studio page lists **bga-cards** as an official JS component for cards. ([Studio](https://en.doc.boardgamearena.com/Studio))

### Good fit when

Use it when the game has card UI that benefits from a dedicated client-side card presentation layer.

### Not a good fit when

Do not use it merely because some elements are rectangular.  
It is for card-like UI behavior, not generic tiles by default.

### Codex guidance

Reach for `bga-cards` only when the game truly has card semantics or card-heavy UI.

---

## 5.3 `bga-dice`

### What it is

The Studio page lists **bga-dice** as an official JS component for dice. ([Studio](https://en.doc.boardgamearena.com/Studio))

### Good fit when

Use it for games with dice results and dice-centric UI.

### Not a good fit when

Clearly unnecessary for games without dice mechanics.

### MOSAIC relevance

None for the core game.

---

## 5.4 `bga-autofit`

### What it is

The Studio page lists **bga-autofit** as a JS component to make text fit inside a fixed-size div. ([Studio](https://en.doc.boardgamearena.com/Studio))

### Good fit when

Use it when labels must remain readable inside constrained UI areas such as:

- markers
- compact panels
- counters
- board annotations
- responsive widgets with tight size limits

### Not a good fit when

Do not use it to avoid solving basic layout design problems.  
If the UI is fundamentally overcrowded, autofitting text alone will not fix the design.

### Codex guidance

Treat `bga-autofit` as a precision tool for constrained text, not as a substitute for good UI structure.

### MOSAIC relevance

Potentially useful for compact side panels, labels, or mobile UI if tight spaces arise.

---

## 5.5 `bga-score-sheet`

### What it is

The Studio page lists **bga-score-sheet** as a JS component to help display an animated score sheet at the end of the game. ([Studio](https://en.doc.boardgamearena.com/Studio))

### Good fit when

Use it if the game has:

- a meaningful end-game scoring reveal
- multiple score categories
- an end-of-game breakdown that benefits from structured presentation

### Not a good fit when

Do not use it when the game has no real score breakdown and the winner is determined directly by board condition or simple victory state.

### MOSAIC relevance

Maybe optional.  
If MOSAIC ends with a simple winner state and little breakdown, this may not be needed.

---

## 6. Choosing between similar-looking components

Some official components solve superficially similar problems. Here is a practical distinction guide.

### `Stock` vs `Zone`

- **Stock**: display a set of elements at a position
- **Zone**: display an area where elements gather and should be arranged neatly together

Use `Stock` when the displayed collection itself is the focus.  
Use `Zone` when a board/location area is the focus and items need to gather there neatly. ([Studio](https://en.doc.boardgamearena.com/Studio))

### `PlayerCounter/TableCounter` vs `Counter`

- **PlayerCounter/TableCounter**: server-side persistent counters
- **Counter**: client-side display counter

Use the PHP components when the number is authoritative game state.  
Use the JS `Counter` when the number is a visual display helper. ([Studio](https://en.doc.boardgamearena.com/Studio), [PlayerCounter and TableCounter](https://en.doc.boardgamearena.com/PlayerCounter_and_TableCounter))

### `Draggable` vs simple click/tap interaction

- **Draggable**: spatial direct-manipulation interaction
- **Click/tap**: clearer for many precise or mobile-friendly workflows

Choose based on interaction clarity, not aesthetics.

### `Scrollmap` vs responsive scaling

- **Scrollmap**: large or effectively unbounded area
- **Responsive scaling**: compact fixed board

Do not over-engineer a compact board.

---

## 7. Component-selection checklist for Codex

Before adding an official component, ask:

1. What exact UI/state problem am I solving?
2. Is there already an official component that matches this pattern directly?
3. Does the component’s abstraction match the domain, or am I forcing it?
4. Will this help both desktop and mobile usage?
5. Does this reduce complexity, or merely move it?
6. Will the resulting code be easier to understand later?
7. Does this affect only rendering, or also authoritative state?
8. If animation is involved, can notifications drive it cleanly?

This checklist is a project-level recommendation based on the official component ecosystem and the broader Studio architecture. ([Studio](https://en.doc.boardgamearena.com/Studio))

---

## 8. Recommended default stance for new implementations

A healthy default approach is:

- use official components where the fit is obvious
- avoid custom infrastructure for common patterns the framework already solves
- avoid forcing official components into problems they were not designed for
- keep the domain model clear even when using helpers
- preserve the server-authoritative architecture
- keep replay and notification flow in mind for anything visual

This is especially important in BGA, where the framework is opinionated and many UI/state mistakes come from fighting the platform rather than aligning with it. The Studio docs frame these components as part of the intended developer toolbox. ([Studio](https://en.doc.boardgamearena.com/Studio))

---

## 9. MOSAIC-specific interpretation notes

For a MOSAIC adaptation on BGA, the most likely component priorities seem to be:

### High-interest candidates
- `bga-animations`
- possibly `Counter`
- possibly `PlayerCounter` / `TableCounter`
- possibly `bga-autofit`

### Situational candidates
- `Stock`
- `Zone`
- `ExpandableSection`

### Probably low relevance for the core game
- `Deck`
- `bga-cards`
- `bga-dice`

### Probably optional / design-dependent
- `Draggable`
- `Scrollmap`
- `bga-score-sheet`

This MOSAIC prioritization is a project inference based on the current official component catalog and MOSAIC’s spatial nature, not a direct statement from BGA docs.

---

## 10. Suggested next reading order

After this component catalog, the most natural next document is:

1. `14-user-guide-en.md`

At that point, the documentation set will cover:

- server-side framework
- client-side framework
- supporting framework files
- official component selection
- broader Studio workflow / lifecycle / operational guidance

---

## 11. Quick checklist for Codex before introducing a component

Before adding any official BGA component, confirm:

- Is this component solving a real repeated problem?
- Is the fit conceptual, not just superficial?
- Does it match current BGA patterns?
- Will it help replay-safe / notification-friendly behavior if relevant?
- Will it still behave well on mobile?
- Is the component reducing code, or hiding confusion?
- If I skip this component, would custom code truly be simpler?

If those answers are not clear, inspect the official component docs first.

---

## References

Primary BGA pages used for this summary:

- Studio overview and component catalog
- PlayerCounter and TableCounter
- bga-animations

See the official BGA documentation for exact API details and up-to-date examples.