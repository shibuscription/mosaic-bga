# Framework Reference - Game Logic (Server Side)

## Purpose

This document is a Codex-friendly reference for the **serve:contentReference[oaicite:0]{index=0}Arena (BGA) game.

It focuses on the files and concepts that define game rules, persistence, turn flow, validation, and state transitions on the server.

This is not a verbatim copy of the BGA Wiki. It is a structured working reference for implementation.

---

## Scope

This document covers the server-side part of the BGA framework, mainly:

- `yourgamename.game.php` / `Game.php`
- `states.inc.php`
- `dbmodel.sql`
- `material.inc.php`
- `stats.json`
- legacy / deprecated note for `yourgamename.action.php`

It also explains how these files work together.

---

## Important note about version drift

Older BGA materials and PDFs may refer to:

- `yourgamename.game.php`
- `yourgamename.action.php`
- `stats.inc.php`

Current BGA Wiki reflects some newer naming and guidance:

- `Game.php` is used in the modern file reference
- `yourgamename.action.php` is marked **deprecated** if you use autowired actions
- statistics are documented with **`stats.json`** as the current format, while older projects may still use `stats.inc.php`

When creating new reference docs for implementation, prefer the **current Wiki behavior**, while still recognizing older tutorial materials. :contentReference[oaicite:2]{index=2}1. Server-side architecture at a glance

In BGA, the server is the authority for the game.

The server is responsible for:

- initializing the game
- storing and updating the real game state
- validating player actions
- changing game states
- updating scores and statistics
- sending notifications so the client can refresh UI

The client does not decide the rules. The client only displays data and sends requests. The server determines whether an action is legal and what the resulting state becomes. This is the core mental model for BGA development. :contentReference[oaicite:4]{index=4}2. Main server-side files

### 2.1 `yourgamename.game.php` / `Game.php`

This is the main server logic file.

Its responsibilities include:

- defining the main game class
- setting up a new game
- loading all data needed by the client after a reload
- implementing game rules
- validating player actions
- computing state arguments
- performing state transitions
- handling zombie players
- notifying the client about changes

The usual structure described by BGA includes:

- constructor
- `setupNewGame`
- `getAllDatas`
- `getGameProgression`
- utility methods
- player action methods
- game state argument methods
- game state action methods
- `zombieTurn`

This is the core file where rule enforcement lives. :contentReference[oaicite:6]{index=6}`states.inc.php`

This file defines the game state machine.

It describes:

- all states
- each state’s type
- transitions between states
- what actions are allowed
- what server method runs when entering a state
- what argument method supplies extra state data

BGA games are fundamentally modeled as finite state machines. The main logic file and the state machine file are tightly coupled. :contentReference[oaicite:8]{index=8}`dbmodel.sql`

This file defines the database schema for the game table.

It is used when the game table is created, and it defines custom tables and custom columns needed by the game logic.

Important BGA defaults already exist:

- `global`
- `stats`
- `gamelog`
- `player`

You must not alter the framework-owned tables except where the documentation explicitly allows additions, such as adding columns to the `player` table. :contentReference[oaicite:10]{index=10}`material.inc.php`

This file is for static material definitions.

Typical contents:

- card definitions
- tile types
- token metadata
- labels
- constants
- tooltips
- static configuration that never changes during play

The purpose is to keep immutable game content out of the database and to reduce clutter in the main logic file. It is loaded by the constructor of the main game logic. :contentReference[oaicite:12]{index=12}`stats.json`

This file defines statistics shown by BGA at the end of games and in aggregate reporting.

It defines:

- table statistics
- player statistics
- each statistic’s id, name, and type

The current documented format is JSON. Older projects may still use `stats.inc.php`, but new reference material should treat `stats.json` as the default unless the project is explicitly legacy. :contentReference[oaicite:14]{index=14}`yourgamename.action.php` (legacy / deprecated path)

The Wiki currently marks this file as **deprecated** when using autowired actions.

That means new implementations should not automatically assume that a hand-written action file is the preferred approach.

However, older tutorials, examples, and generated skeletons may still reference it, so Codex should recognize it when reading existing BGA codebases. :contentReference[oaicite:16]{index=16}3. Main game logic file: what belongs there

## 3.1 Constructor

The constructor is where globally available variables and shared setup are established.

It is also where `material.inc.php` becomes useful, because static definitions loaded there can be referenced from the main logic.

Do not place per-game mutable state in static definitions. Mutable state belongs in database tables or game state values. :contentReference[oaicite:18]{index=18}setupNewGame`

`setupNewGame` is called when a new table is created.

Typical responsibilities:

- initialize player data
- assign turn order and colors
- create decks / token pools / starting resources
- initialize game globals
- initialize statistics
- create any database rows representing initial board state

This method is the canonical place to initialize statistics. The current API documents `tableStats` and `playerStats` helpers for this purpose. :contentReference[oaicite:20]{index=20}getAllDatas`

`getAllDatas` returns everything the client needs after a full reload.

This is a critical boundary:

- if the browser refreshes
- if a reconnect happens
- if replay-like reconstruction needs a full state snapshot

the client depends on `getAllDatas` to rebuild the visible interface.

Therefore, the server must keep the full game state in reconstructable form, not only as temporary client-side UI state. :contentReference[oaicite:22]{index=22}getGameProgression`

This method computes the progression percentage used by BGA.

It should reflect meaningful progress through the game, not merely “whose turn it is”.

The implementation depends on the game’s structure, for example:

- rounds completed
- board filled percentage
- milestones reached
- endgame threshold progress

It is a UX signal, so it should be stable and intuitive. :contentReference[oaicite:24]{index=24}tility methods

Utility methods are internal helpers used by action handlers and state handlers.

Examples:

- retrieving board state
- computing legal moves
- checking adjacency / connectivity
- computing score deltas
- generating derived data structures
- querying player order
- serializing or normalizing database results

A useful rule is:

- action methods should be thin entry points
- utility methods should carry reusable rule logic

This keeps the code easier to test mentally and easier for Codex to extend safely.

## 3.6 Player action methods

These are server entry points for player-triggered actions.

Typical responsibilities:

- identify the acting player
- validate the current state
- validate the specific move
- update database / globals
- emit notifications
- move the state machine forward

BGA explicitly documents that `checkAction` should be the **first** call in every PHP method that handles a player action, so illegal actions are blocked according to the current state’s `possibleactions`. :contentReference[oaicite:26]{index=26}ame state argument methods

These methods provide extra information for a specific state.

Use them when a state needs derived data like:

- legal moves
- currently selectable pieces
- confirmation summary
- which players must react
- context-sensitive values for the active state

These methods help keep `getAllDatas` smaller and keep state-specific logic attached to the relevant state.

## 3.8 Game state action methods

These run automatically when entering certain states.

Typical uses:

- setup for a new turn
- resolve an automatic phase
- distribute resources
- mark the next active player(s)
- determine whether to skip or branch
- auto-transition to another state

These methods are essential in BGA because some states are not “waiting states” but “processing states” that exist only to run server-side logic. :contentReference[oaicite:28]{index=28}zombieTurn`

The main logic file also contains logic for zombie handling.

A zombie player is a player who has effectively left the game. BGA expects explicit behavior for what happens if it becomes that player’s turn.

This is especially important for online multiplayer flow and must not be treated as an afterthought. :contentReference[oaicite:30]{index=30}4. State machine relationship

The state machine is not a side feature. It is the backbone of the server-side rule flow.

Each state typically defines:

- `name`
- `description`
- `descriptionmyturn`
- `type`
- `possibleactions`
- `transitions`
- optional `action`
- optional `args`
- optional `updateGameProgression`

The state `type` controls how the game behaves:

- `manager`
- `game`
- `activeplayer`
- `multipleactiveplayer`

The server logic file then provides the methods referenced by these states. :contentReference[oaicite:32]{index=32}tical interpretation

Think of the relationship like this:

- `states.inc.php` = declares the legal flow graph
- `Game.php` = implements the behavior at each node and transition

For Codex, this means state design and server methods should always be read together.

---

## 5. Action validation model

BGA’s validation model is state-first.

A player action is valid only if:

1. the current game state allows that action name in `possibleactions`
2. the acting player is allowed to act in that state
3. the move is legal according to the game rules
4. the server confirms and persists the change

That is why `checkAction($actionName)` must be called first in action handlers. It enforces state-machine-level permission before rule-specific checks. :contentReference[oaicite:34]{index=34}mmended server-side validation layers

For implementation, use this order:

1. `checkAction(...)`
2. identify current / active player correctly
3. validate payload shape and IDs
4. validate rule legality against server state
5. apply DB/global changes atomically as much as possible
6. send notifications
7. call `nextState(...)`

This pattern is especially important in online multiplayer, where the client cannot be trusted.

---

## 6. Active player handling

BGA distinguishes several concepts around “whose turn it is”.

Important methods include:

- `getActivePlayerId()`
- `getCurrentPlayerId()`
- `activeNextPlayer()`
- `activePrevPlayer()`
- `changeActivePlayer($player_id)`
- multiactive helpers such as `setAllPlayersMultiactive()`, `setPlayersMultiactive(...)`, and `getActivePlayerList()`

A crucial nuance:

- `getActivePlayerId()` returns the active player id tracked by the framework
- but in `game` or `multipleactiveplayer` states, that may not mean what a beginner expects
- `getCurrentPlayerId()` is the player who sent the request, which is especially relevant in multiplayer states

This distinction is one of the most important server-side concepts to internalize. :contentReference[oaicite:36]{index=36}ementation warning

Do not casually use `getActivePlayerId()` in a `multipleactiveplayer` state and assume it identifies “the acting player”.

In such cases, prefer:

- the request origin (`getCurrentPlayerId()`)
- the state type
- explicit active player lists

This matters a lot for simultaneous-choice games and partial confirmation phases. :contentReference[oaicite:38]{index=38}7. Notifications

Server-side changes must be communicated to the client through notifications.

Important behavior documented by BGA:

- notifications are sent at the end of the request
- if the server throws an exception, notifications are not sent

This means notification timing and exception flow matter.

Practical implication:

- validate before mutating when possible
- avoid sending conceptual UI assumptions from the client
- after successful state changes, send notifications describing what changed

The client should react to notifications as updates from the authoritative server state. :contentReference[oaicite:40]{index=40}8. Database model (`dbmodel.sql`)

## 8.1 Purpose

`dbmodel.sql` defines the database tables for mutable game state.

Use it for state that changes during play, such as:

- board occupancy
- tile placement
- drafted items
- piece ownership
- per-turn flags
- queued effects
- card locations
- hidden information containers

Do **not** store static material definitions here. Those belong in `material.inc.php`. :contentReference[oaicite:42]{index=42}efault tables

BGA creates these framework tables by default:

- `global`
- `stats`
- `gamelog`
- `player`

Do not modify framework-managed schemas except for supported extensions such as adding custom columns to `player`. Also do not directly query framework-internal tables in unsupported ways. :contentReference[oaicite:44]{index=44}ractical schema guidance

For game-specific mutable entities, create dedicated tables.

Examples:

- `piece`
- `tile`
- `cell`
- `marker`
- `card`
- `action_queue`

Good schema design principles for BGA server logic:

- use normalized identifiers
- keep row purpose clear
- make turn-resolution queries straightforward
- store enough information to rebuild client state from `getAllDatas`
- avoid mixing static definitions with runtime state

## 8.4 Replay-related caution

The current documentation notes a naming caveat: do not use a column name identical to the table name, because replay-related framework behavior relies on substitutions that can break in that case. :contentReference[oaicite:46]{index=46}9. Static material (`material.inc.php`)

`material.inc.php` is for immutable data.

Typical examples:

- token type definitions
- card metadata
- display labels
- localized names
- costs
- tooltips
- type constants

Benefits:

- keeps `Game.php` smaller
- keeps static configuration centralized
- avoids unnecessary database storage
- improves readability for Codex and humans alike

If a value is fixed by the game design and does not change during a match, it is a strong candidate for `material.inc.php`. :contentReference[oaicite:48]{index=48} of thumb

- static design data -> `material.inc.php`
- mutable match state -> database / globals / state values

---

## 10. Statistics (`stats.json`)

Statistics are defined separately from rule logic, but initialized and updated from server code.

Current documented structure:

- `"table"` stats: one value for the whole game
- `"player"` stats: one value per player

Types include:

- `int`
- `float`
- `bool`

The current API uses `tableStats` and `playerStats` helpers in game logic for init, set, increment, and get operations. Older API names such as `initStat`, `setStat`, and `incStat` may still appear in older materials. :contentReference[oaicite:50]{index=50}tical usage pattern

- define stats in `stats.json`
- initialize them in `setupNewGame`
- update them when meaningful events happen
- keep ids stable once a public game exists

The docs explicitly warn that changing statistics definitions after release can break continuity of historical data. :contentReference[oaicite:52]{index=52}11. Legacy `yourgamename.action.php`

The current BGA Wiki marks this file as deprecated if you are using autowired actions. :contentReference[oaicite:54]{index=54}w project, this means:

- do not blindly design around old tutorials that assume a custom action file is mandatory
- inspect the current BGA skeleton and examples before deciding the action plumbing
- if working on an older codebase, still understand the file because it may already exist

For Codex, the safe stance is:

- support both legacy and current patterns
- prefer current documented guidance in new scaffolding

---

## 12. How the server-side pieces fit together

A useful mental model:

1. `dbmodel.sql`
   - defines mutable storage

2. `material.inc.php`
   - defines static design data

3. `states.inc.php`
   - defines legal turn-flow structure

4. `Game.php`
   - implements all real game behavior:
     - setup
     - validation
     - rule resolution
     - notifications
     - progression
     - zombie handling

5. `stats.json`
   - defines measurable outcomes and counters

Together, these form the server-side rule engine of the BGA adaptation. :contentReference[oaicite:56]{index=56}13. Codex implementation guidance

When Codex works on BGA server-side code, it should follow these principles:

### 13.1 Treat the server as authoritative
Never assume client-side UI state is the truth.
Every legal move must be validated from server-side state. :contentReference[oaicite:58]{index=58} Make action handlers thin
A player action method should mostly:

- call `checkAction`
- identify the acting player
- call reusable rule helpers
- persist results
- send notifications
- transition state

Keep reusable rule logic in utility functions.

### 13.3 Design states before coding large action logic
If the state machine is unclear, the implementation will become brittle.
State design is not documentation after the fact; it is part of the architecture. :contentReference[oaicite:60]{index=60} Keep reload safety in mind
Anything needed after refresh must be reproducible through `getAllDatas`.
Do not rely on ephemeral UI assumptions. :contentReference[oaicite:62]{index=62} Separate static and mutable data
Do not put static game definitions in SQL if they can live in `material.inc.php`. :contentReference[oaicite:64]{index=64} Be careful with current vs active player
This is a common source of bugs in simultaneous or response states. :contentReference[oaicite:66]{index=66} Recognize legacy docs, but prefer current Wiki behavior
Especially for:
- `yourgamename.action.php`
- `stats.inc.php` vs `stats.json` :contentReference[oaicite:68]{index=68}14. MOSAIC-specific interpretation notes

For a MOSAIC adaptation on BGA, the server-side design should likely emphasize:

- strict server-side validation of legal placements and resulting structure
- a clean finite-state representation of turn flow
- robust board-state persistence that can fully reconstruct the visible board on reload
- state-specific legal move generation for the active player
- careful notification design so opponents see exactly what changed
- future-safe separation between static piece / rule definitions and mutable match state

Because BGA is primarily an online multiplayer framework, the server-side implementation should be optimized first for:

- authoritative validation
- turn synchronization
- reconnection safety
- replay-safe persistence

This is more important than mirroring an existing standalone web app architecture one-to-one.

This MOSAIC section is an implementation inference based on BGA’s documented framework shape, not a direct statement from BGA docs. It should be treated as project guidance. :contentReference[oaicite:70]{index=70}15. Suggested next reading order

After this server-side reference, the most natural next docs are:

1. `11-framework-client-en.md`
2. `12-framework-other-components-en.md`
3. `13-game-components-reference-en.md`
4. `14-user-guide-en.md`

This order follows the practical implementation flow:

- server truth first
- client rendering second
- supporting framework pieces third
- broader workflow / operations last

---

## 16. Quick checklist for Codex before editing BGA server code

Before changing server-side code, confirm:

- Which state am I in?
- Which action names are allowed here?
- Who is actually acting: active player or current player?
- Is this data static or mutable?
- Does the DB schema already support this rule?
- Will `getAllDatas` fully reconstruct the state after reload?
- Are notifications sent after successful mutation?
- Is the next state explicit and correct?
- Is this using current BGA patterns or legacy ones?

If any answer is unclear, inspect `states.inc.php`, `Game.php`, and `dbmodel.sql` together before coding.

---

## References

Primary BGA pages used for this summary:

- Main game logic / Game.php
- State machine / `states.inc.php`
- Database model / `dbmodel.sql`
- Material file / `material.inc.php`
- Statistics / `stats.json`
- Player actions / deprecated `yourgamename.action.php`

See the official BGA documentation for exact API details and up-to-date examples.