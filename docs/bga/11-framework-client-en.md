# Framework Reference - Game Interface (Client Side)

## Purpose

This document is a Codex-friendly reference for the **client-side** part of a Board Game Arena (BGA) game.

It explains how the browser-side interface works, how it connects to server-side logic, and which files and concepts matter most when implementing a modern BGA adaptation.

This is not a verbatim copy of the BGA Wiki. It is a structured working reference for implementation.

---

## Scope

This document covers the client-side part of the BGA framework, mainly:

- `modules/js/Game.js`
- `yourgamename.css`
- `yourgamename.view.php`
- `yourgamename_yourgamename.tpl`
- mobile/responsive considerations
- notifications
- client actions and server calls
- client-side state hooks

It also explains how these pieces work together with the server-side logic.

---

## Important note about version drift

Older BGA materials and PDFs may refer to:

- `yourgamename.js`
- older `dojo`-style class definitions
- `ajaxcall(...)`
- heavier reliance on `.view.php` + `.tpl` for HTML generation

Current BGA Wiki reflects newer guidance:

- the main client file is now **`modules/js/Game.js`**
- modern games use **ES Modules**
- `ajaxcall(...)` is deprecated in favor of **`bgaPerformAction(...)`**
- some layout previously created in PHP templates can now be generated directly from JS
- the framework API is now more clearly grouped under **`this.bga.*`**

When creating new reference docs for implementation, prefer the **current Wiki behavior**, while still recognizing older tutorials and legacy projects. ([BGA Studio](https://en.doc.boardgamearena.com/Studio), [Migration Guide](https://en.doc.boardgamearena.com/BGA_Studio_Migration_Guide), [Game.js](https://en.doc.boardgamearena.com/Game_interface_logic%3A_yourgamename.js))

---

## 1. Client-side architecture at a glance

In BGA, the **server is authoritative**, and the client is responsible for:

- displaying the game state
- sending player intentions to the server
- reacting to notifications from the server
- updating the visible interface when the state changes
- handling animations, highlights, selections, and interaction flow

The client does **not** decide what is legal. It can show possible moves and guide the player, but the final rule validation always belongs to the server. This is the most important architectural rule to keep in mind. ([Game.js](https://en.doc.boardgamearena.com/Game_interface_logic%3A_yourgamename.js))

---

## 2. Main client-side files

### 2.1 `modules/js/Game.js`

This is the main client logic file in the current BGA structure.

Its responsibilities include:

- setting up the user interface on load / refresh
- reacting to game state changes
- handling player interactions
- sending actions to the server
- responding to server notifications
- managing client-side rendering and animations
- organizing UI logic into sub-components or helper classes

The current BGA documentation explicitly says the main file is now named `Game.js`, located in `modules/js/`. Older projects may still use `yourgamename.js` in the root directory. ([Game.js](https://en.doc.boardgamearena.com/Game_interface_logic%3A_yourgamename.js))

### 2.2 `yourgamename.css`

This file defines the interface styling.

Typical responsibilities:

- overall layout styling
- board positioning
- token/card/piece appearance
- highlights for selectable or active elements
- animation classes
- responsive behavior
- mobile-specific adjustments when needed

The CSS file should be treated as the visual layer of the client interface.

### 2.3 `yourgamename.view.php`

This file is the PHP-side layout entry point for the client page.

Historically, it works together with the `.tpl` file to provide the HTML structure of the game page.

Typical responsibilities:

- assigning template variables
- inserting repeated template blocks
- generating base HTML structure
- exposing translated or static values to the page

However, the current documentation notes that these files are increasingly less central if the template is generated from JS. In other words, they still exist and matter, but modern BGA development may place more emphasis on JS-created interface elements than older tutorials did. ([Game layout](https://en.doc.boardgamearena.com/Game_layout%3A_view_and_template%3A_yourgamename.view.php_and_yourgamename_yourgamename.tpl))

### 2.4 `yourgamename_yourgamename.tpl`

This is the static template file paired with `.view.php`.

Typical responsibilities:

- defining the base HTML structure
- declaring template variables
- declaring template blocks
- optionally defining JavaScript templates for dynamic elements

The BGA docs explicitly say these files should generate only the **base layout**, not the full current game state. The current game situation should be created and updated by JavaScript. ([Game layout](https://en.doc.boardgamearena.com/Game_layout%3A_view_and_template%3A_yourgamename.view.php_and_yourgamename_yourgamename.tpl))

---

## 3. Main client logic file: what belongs in `Game.js`

## 3.1 Constructor

The constructor is where global client-side variables and component references are prepared.

The current BGA documentation highlights that the framework is now split into multiple sub-components, available through the `bga` object passed to the constructor.

Typical pattern:

- store `this.bga = bga`
- initialize UI managers, helpers, or rendering helpers
- define client-only variables like selected piece, hovered cell, temporary animation flags, etc.

This is the main place to establish the structure of the client-side object. ([Game.js](https://en.doc.boardgamearena.com/Game_interface_logic%3A_yourgamename.js))

## 3.2 `setup(gamedatas)`

`setup` is called when the page is loaded or refreshed.

Its responsibilities usually include:

- initializing the board from `gamedatas`
- creating visible game elements
- attaching event listeners
- rendering current scores / counters / panel data
- setting up notifications
- restoring the visible interface for the current player

This method must be robust because it is used not only at game start, but also after browser refresh or reopening the table later. ([Game.js](https://en.doc.boardgamearena.com/Game_interface_logic%3A_yourgamename.js))

### Practical interpretation

Think of `setup` as the client equivalent of `getAllDatas`:

- server returns the current truth via `getAllDatas`
- client uses `setup(gamedatas)` to rebuild the visible UI from that truth

This is why client code must not rely only on incremental updates. It must always be able to reconstruct the interface from a full data snapshot.

## 3.3 `onEnteringState(...)`

This method is called each time the interface enters a game state.

Typical responsibilities:

- highlighting legal moves
- enabling/disabling interaction controls
- showing selection prompts
- switching the UI mode for the active state
- preparing client-side state for a specific phase

The docs note that state arguments are available through `args?.args`.

Important warning from the documentation:

- in `MULTIPLE_ACTIVE_PLAYER` states, players are **not yet active** at this stage in the way beginners often expect
- if behavior depends on active/inactive status in such states, `onUpdateActionButtons` / player activation handling is safer

This is a subtle but important client-side nuance. ([Game.js](https://en.doc.boardgamearena.com/Game_interface_logic%3A_yourgamename.js))

## 3.4 `onLeavingState(...)`

This method is called when leaving a game state.

Typical responsibilities:

- clearing highlights
- removing temporary listeners
- resetting selection mode
- hiding state-specific UI elements
- cleaning up client-only markers or temporary widgets

A good rule is that any temporary UI created specifically for one state should either be cleaned up here or be safely overwritten on the next state entry.

## 3.5 Player activation handling in multiple-active states

The current docs explicitly describe a dedicated pattern for handling `MULTIPLE_ACTIVE_PLAYER` states.

These states require special care because:

- several players may be able to act
- active/inactive client behavior can change dynamically
- assumptions that work in `ACTIVE_PLAYER` states may be wrong here

The modern pattern is to implement logic that responds when the current player becomes active or inactive in such a state, instead of assuming that `onEnteringState` alone is enough. ([Game.js](https://en.doc.boardgamearena.com/Game_interface_logic%3A_yourgamename.js))

### Implementation warning

When adapting a game like MOSAIC later, this may matter if the design ever includes:

- simultaneous confirmations
- simultaneous setup choices
- reaction windows
- multi-step acknowledgements

Even if the initial implementation is strictly turn-based, Codex should understand this distinction early.

---

## 4. `gamedatas` and client data model

The client receives `gamedatas` from the server.

According to the docs, `this.gamedatas` contains the initial set of data used to initialize the game after start or refresh. You may update it client-side if needed, but structural changes must be done carefully because framework functions may expect a certain shape. ([Game.js](https://en.doc.boardgamearena.com/Game_interface_logic%3A_yourgamename.js))

### Practical guidance

Treat `gamedatas` as:

- the client’s snapshot of server truth
- useful for rendering and lookup
- safe to reference
- not the place to invent new authoritative state

Good practice:

- read from `gamedatas`
- derive client-only display helpers from it
- avoid mutating it structurally unless there is a clear reason
- if local UI state is needed, keep it in separate client properties

### Hotseat note

The current docs warn that in hotseat mode, the framework does not keep separate `gamedatas` for each hotseat player, and instead shares the same set as the main player. That means client code should avoid assumptions that depend on separate local snapshots per player. ([Game.js](https://en.doc.boardgamearena.com/Game_interface_logic%3A_yourgamename.js))

---

## 5. Framework sub-components under `this.bga`

The modern client framework groups functionality into sub-components accessible under `this.bga`.

The docs mention sub-components such as:

- `statusBar`
- `sounds`
- `gameArea`
- `playerPanels`
- `images`
- `userPreferences`
- `players`
- `actions`
- `notifications`
- `dialogs`

This is an important evolution from older, flatter APIs, because it makes the framework easier to reason about and helps separate responsibilities. ([Game.js](https://en.doc.boardgamearena.com/Game_interface_logic%3A_yourgamename.js))

### Practical implication for Codex

When reading or writing modern BGA client code, prefer:

- `this.bga.players...`
- `this.bga.notifications...`
- `this.bga.userPreferences...`

instead of assuming everything hangs directly off the old game object.

---

## 6. Player and table helpers on the client

The current docs explicitly mention several useful player helpers:

- `this.bga.players.getPlayer(playerId)`
- `this.bga.players.getActivePlayer()`
- `this.bga.players.getCurrentPlayer()`
- `this.bga.players.getFormattedPlayerName(playerId)`

These are useful for:

- showing player names consistently
- determining who the current user is
- determining who is currently active
- rendering UI labels or effects tied to a player

This is part of the broader modernized API surface. ([Game.js](https://en.doc.boardgamearena.com/Game_interface_logic%3A_yourgamename.js))

### Practical distinction

Client code should still be careful not to confuse:

- the player who is logged in on this browser
- the active player according to the game state
- the player represented by a given piece or panel

The helper methods reduce boilerplate, but they do not remove the need for clear game-specific logic.

---

## 7. Sending actions from client to server

Client actions represent **intent**, not final truth.

Typical client flow:

1. player clicks or selects something
2. client checks whether this interaction should be allowed locally
3. client sends the action request to the server
4. server validates the action authoritatively
5. server changes the state and sends notifications
6. client updates the display based on those notifications

### Current guidance: prefer `bgaPerformAction(...)`

The migration guide explicitly says `ajaxcall(...)` is deprecated and recommends using **`bgaPerformAction(...)`** instead of the older `checkAction(...) + ajaxcall(...)` client pattern. ([Migration Guide](https://en.doc.boardgamearena.com/BGA_Studio_Migration_Guide))

This is a major modernization point.

### Practical client-side rule

The client may prevent obviously invalid interactions for UX reasons, but:

- it must not assume legality
- it must not implement authoritative rules
- it must expect the server to reject illegal actions

For Codex, this means action methods in `Game.js` should be UI-driven request senders, not rule engines.

---

## 8. Notifications

Notifications are one of the most important client-side concepts in BGA.

When something happens on the server, the client receives a notification and updates the visible state accordingly.

The current docs recommend using:

- `this.bga.notifications.setupPromiseNotifications()`

This automatically registers handlers for methods on the game object whose names start with `notif_`. ([Game.js](https://en.doc.boardgamearena.com/Game_interface_logic%3A_yourgamename.js), [Tutorial Reversi](https://en.doc.boardgamearena.com/Tutorial_reversi))

### Example mental model

- server sends notification `playDisc`
- client implements `notif_playDisc(args)`
- framework connects them automatically through `setupPromiseNotifications()`

### Why promise-based notifications matter

The docs explain that registered notifications become synchronous and can respect minimum display durations.

If a `notif_...` handler returns a Promise:

- the notification waits for the Promise to resolve
- this makes it possible to sequence animations cleanly

If the handler does not return a Promise:

- it is treated as complete once the minimum duration expires

This is important for polished client-side animation flow. ([Game.js](https://en.doc.boardgamearena.com/Game_interface_logic%3A_yourgamename.js))

### Predefined / reserved notifications

The docs also describe some predefined notifications such as:

- `message`
- `simplePause`
- `tableWindow`

and warn that many notification names are reserved by the framework and must not be reused arbitrarily.

This matters when designing a custom client notification vocabulary. ([Game.js](https://en.doc.boardgamearena.com/Game_interface_logic%3A_yourgamename.js))

---

## 9. Client rendering model

The client-side rendering layer is responsible for showing the game state, but it should be designed with a clear boundary:

- the server owns the truth
- the client owns the presentation

Typical client rendering responsibilities:

- place pieces or cards on the board
- show selectable locations
- animate moves
- update counters and labels
- display prompts or action buttons
- show status changes based on notifications

### Good rendering pattern

Use this split:

- **initial render / rebuild:** `setup(gamedatas)`
- **state-specific UI changes:** `onEnteringState(...)`
- **incremental updates:** `notif_...(...)`
- **cleanup:** `onLeavingState(...)`

This makes the client predictable and easier to extend.

---

## 10. Layout files: `.view.php` and `.tpl`

## 10.1 Their role

The current game layout docs explain that:

- `.view.php` and `.tpl` work together to generate the HTML layout
- they should define the **base layout**
- they should not attempt to fully represent the current game situation

This is because dynamic and changing state belongs in JavaScript rendering. ([Game layout](https://en.doc.boardgamearena.com/Game_layout%3A_view_and_template%3A_yourgamename.view.php_and_yourgamename_yourgamename.tpl))

### Good uses for base layout

Examples of things that belong in layout files:

- overall interface regions
- fixed board background / coordinates / slots
- stable containers for dynamic elements
- translated headers or labels
- repeated fixed board cells generated through blocks

### Things that should usually stay out of layout files

Examples of things better handled in JS:

- pieces that move during the game
- hidden information that changes
- temporary highlights
- current legal move markers
- transient UI elements that appear only in some states

---

## 11. Template system concepts

The BGA template docs describe several important concepts.

### 11.1 Template variables

In `.tpl`, uppercase placeholders like `{MY_HAND}` can be filled from `.view.php`.

Warnings from the docs include:

- do not use `{id}`
- do not use variables starting with `LB_`
- do not use `{ID}`

These may interfere with framework behavior. ([Game layout](https://en.doc.boardgamearena.com/Game_layout%3A_view_and_template%3A_yourgamename.view.php_and_yourgamename_yourgamename.tpl))

### 11.2 Template blocks

Blocks let you repeat sections of HTML, such as:

- board cells
- player mini-areas
- repeated placeholders

This is useful for fixed repeated structures.

### 11.3 Nested blocks

Nested blocks are supported, but require careful reset handling in `.view.php`.

### 11.4 JavaScript templates

The docs also describe JavaScript templates declared in the `.tpl` file and rendered client-side with `format_block(...)`.

This can still be useful, but modern implementations may also choose other JS-side rendering patterns depending on how the current BGA skeleton is structured. ([Game layout](https://en.doc.boardgamearena.com/Game_layout%3A_view_and_template%3A_yourgamename.view.php_and_yourgamename_yourgamename.tpl))

---

## 12. CSS and styling responsibilities

The CSS file is responsible for presentation, not rules.

Typical responsibilities:

- board positioning and scaling
- piece appearance
- hover / selectable / active styling
- overlays and prompts
- animation classes
- responsive layout changes
- spectator / inactive visual distinctions where useful

### Practical guidance

For BGA client code, CSS should work with stable semantic class names such as:

- piece type
- owner / color
- selectable / selected
- disabled / inactive
- animating / resolved

Try to avoid tying CSS too tightly to transient state machine names unless there is a clear reason.

---

## 13. Mobile and responsive considerations

The Studio overview explicitly includes “Your game mobile version” as part of the client-side framework area. ([Studio](https://en.doc.boardgamearena.com/Studio))

Even when there is not a separate codebase, the client-side interface must be designed with mobile users in mind.

Typical concerns:

- touch-friendly hit areas
- board scaling
- scroll vs drag conflicts
- fixed panel density
- avoiding hover-only interactions
- keeping action buttons reachable
- ensuring dynamic elements remain legible on small screens

### Practical rule

Do not treat mobile support as a late CSS patch only.

For Codex, mobile-readiness should influence:

- layout choices
- interaction patterns
- animation assumptions
- density of controls and labels

This will be especially important for a spatial game like MOSAIC.

---

## 14. Resizing and screen changes

The current docs note that `this.bga.gameui.onScreenWidthChange()` can be overridden to manage client-side behavior when the browser window is resized. ([Game.js](https://en.doc.boardgamearena.com/Game_interface_logic%3A_yourgamename.js))

This matters when the game board or panel layout depends on available width.

Typical use cases:

- reflowing the board and side panels
- switching between compact and expanded layouts
- recalculating transforms / scaling
- hiding or collapsing auxiliary areas

---

## 15. Splitting client code into multiple files

The current Game.js documentation notes that multiple classes can be declared in the main file, and that additional JS files can be imported using ES Module syntax.

This is an important modernization point.

Typical uses:

- board renderer
- player panel manager
- selection manager
- animation manager
- utility functions
- shared UI components

For Codex, this means large BGA client logic does **not** need to stay as one monolithic file. The modern structure supports more maintainable separation. ([Game.js](https://en.doc.boardgamearena.com/Game_interface_logic%3A_yourgamename.js))

---

## 16. Client-side architecture patterns for Codex

When Codex works on BGA client-side code, it should follow these principles:

### 16.1 Treat the client as a renderer and interaction layer
The client shows the current state and collects input, but the server decides legality. ([Game.js](https://en.doc.boardgamearena.com/Game_interface_logic%3A_yourgamename.js))

### 16.2 Rebuild safely from `gamedatas`
A page refresh must produce a correct interface without relying on prior local history. ([Game.js](https://en.doc.boardgamearena.com/Game_interface_logic%3A_yourgamename.js))

### 16.3 Use state hooks intentionally
- `setup` for rebuild
- `onEnteringState` for state-specific UI
- `notif_...` for incremental updates
- `onLeavingState` for cleanup

### 16.4 Prefer current APIs over legacy ones
Especially:
- `Game.js` over legacy `yourgamename.js`
- `bgaPerformAction(...)` over deprecated `ajaxcall(...)`
- `this.bga.*` grouped APIs over older flat assumptions ([Migration Guide](https://en.doc.boardgamearena.com/BGA_Studio_Migration_Guide))

### 16.5 Keep layout, rendering, and rule validation separate
- layout files define base containers
- JS renders dynamic state
- server validates legality

### 16.6 Design with notifications in mind
Server-side events should map cleanly to client-side `notif_...` handlers. If the animation sequence matters, handlers should return Promises. ([Game.js](https://en.doc.boardgamearena.com/Game_interface_logic%3A_yourgamename.js))

### 16.7 Be careful with multiple-active states
These are a common source of subtle UI bugs if handled as if they were normal active-player states. ([Game.js](https://en.doc.boardgamearena.com/Game_interface_logic%3A_yourgamename.js))

---

## 17. MOSAIC-specific interpretation notes

For a MOSAIC adaptation on BGA, the client-side design should likely emphasize:

- clear rendering of the current board structure from authoritative server data
- reliable rebuild after refresh or reconnect
- clean visual distinction between legal and illegal placement targets
- animations driven by server notifications, not by speculative local assumptions
- responsive board presentation on desktop and mobile
- a rendering architecture that can grow without turning `Game.js` into a single large file

Because MOSAIC is spatial and visual, the client will matter a lot for usability. But the safest implementation pattern is still:

- server computes legality and outcomes
- client displays and animates those outcomes

This MOSAIC section is an implementation inference based on BGA’s documented framework shape, not a direct statement from BGA docs. It should be treated as project guidance.

---

## 18. Suggested next reading order

After this client-side reference, the most natural next docs are:

1. `12-framework-other-components-en.md`
2. `13-game-components-reference-en.md`
3. `14-user-guide-en.md`

This order follows a practical flow:

- main client logic first
- surrounding framework pieces next
- reusable components after that
- broader usage guidance last

---

## 19. Quick checklist for Codex before editing BGA client code

Before changing client-side code, confirm:

- Is this behavior part of rendering, interaction, or rules?
- Does the server already expose the needed data in `getAllDatas` or state args?
- Should this be handled in `setup`, `onEnteringState`, `notif_...`, or `onLeavingState`?
- Is this using current `Game.js` / `this.bga.*` patterns or legacy ones?
- Should this call `bgaPerformAction(...)` instead of older request code?
- Will the interface still rebuild correctly after refresh?
- Does this interaction work on mobile as well as desktop?
- Is this logic safe in multiple-active states?
- Should this UI be in the base layout or created dynamically in JS?

If any answer is unclear, inspect `Game.js`, the current layout files, and the relevant server notifications together before coding.

---

## References

Primary BGA pages used for this summary:

- Studio overview
- Game interface logic / `Game.js`
- BGA Studio Migration Guide
- Game layout / `.view.php` and `.tpl`
- Tutorial Reversi notification examples

See the official BGA documentation for exact API details and up-to-date examples.