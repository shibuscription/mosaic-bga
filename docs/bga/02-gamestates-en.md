# BGA Game States Overview

## Purpose

This document is a practical summary of how game states work in BGA.
It is intended for both human developers and AI coding assistants.

The goal is not to reproduce the original presentation in full, but to capture the concepts that matter most during implementation.

## Why game states matter

BGA models game flow as a finite-state machine.

This is not optional or secondary.
Understanding game states is essential because the current state drives:

- what the UI shows
- which player is allowed to act
- which actions are available
- when automatic server-side processing runs
- what state comes next :contentReference[oaicite:0]{index=0}

When implementing a BGA game, always think of the game as a sequence of states and transitions.

---

## Where game states are defined

Game states are defined in:

- `states.inc.php`

This file contains a PHP array keyed by game state IDs. :contentReference[oaicite:1]{index=1}

Two special state IDs are reserved:

- `1` = `gameSetup`
- `99` = `gameEnd` :contentReference[oaicite:2]{index=2}

These are framework-level states and should be treated as special.

---

## The four state types

BGA uses four types of game states.

### 1. `activeplayer`
A single player is active and allowed to act.

Use this when only one player should make a decision or perform an action.

Typical example:
- normal turn-based play where one player chooses a move

### 2. `multipleactiveplayer`
Several players are active at the same time.

Use this when multiple players may act in parallel.

Typical example:
- simultaneous selection or secret choice phases

### 3. `game`
No player input is expected.
The server performs automatic processing.

Use this for transition logic, checks, automatic resolution, cleanup, or advancing the turn.

Typical example:
- determine the next active player
- resolve effects
- check whether the game has ended

### 4. `manager`
Special states used by the framework for setup and end-of-game management. :contentReference[oaicite:3]{index=3}

---

## Active player vs current player

These are not always the same thing.

- **active player** = the player whose turn or action phase is currently active
- **current player** = the player who sent the current request

In many cases they match, but not always.
Do not assume they are identical in all contexts. :contentReference[oaicite:4]{index=4}

This is important when validating actions and permissions.

---

## What a state definition usually contains

A game state definition typically includes:

- `name`
- `description`
- `descriptionmyturn`
- `type`
- `possibleactions`
- `transitions`
- `action` for automatic `game` states
- `args` if extra UI data is needed

Not every field is used in every state, but these are the main building blocks.

---

## State descriptions

### `description`
Text shown in the status bar for other players.

### `descriptionmyturn`
Text shown to the active player.

These messages are part of the state definition and should reflect the current phase clearly. :contentReference[oaicite:5]{index=5}

Example pattern:

- `${actplayer} must play a disc`
- `${you} must play a disc`

Use concise status text that matches the actual expected action.

---

## Possible actions

`possibleactions` lists the actions that are valid in the current state.

This is important because BGA uses it to determine which player actions are accepted from the client side.

Do not expose actions globally.
Tie them to the appropriate state.

---

## Transitions

Transitions define where the game can move next.

A state definition contains a `transitions` map, where each transition name points to another state ID. :contentReference[oaicite:6]{index=6}

Example pattern:

- `nextTurn` → player turn state
- `cantPlay` → special handling state
- `endGame` → game end state

On the PHP side, code typically advances using something like:

- `nextState('nextTurn')`

The transition name is the semantic decision.
The target state ID is defined in `states.inc.php`.

---

## Recommended mental model

When coding a BGA game, think like this:

1. What state are we in now?
2. Who is allowed to act in this state?
3. What actions are valid now?
4. If an action succeeds, what transition should be taken?
5. Is the next step manual or automatic?

This is often more important than thinking purely in terms of UI screens.

---

## Reversi example from the presentation

The presentation uses a simple Reversi-style flow:

- `gameSetup`
- `playerTurn`
- `nextPlayer`
- `gameEnd` :contentReference[oaicite:7]{index=7}

Typical interpretation:

- `playerTurn` is an `activeplayer` state
- `nextPlayer` is a `game` state
- `gameEnd` is the terminal state

This is a useful default pattern for a turn-based two-player game.

---

## Practical state design pattern

For a simple turn-based board game, a common structure is:

- setup
- player turn
- automatic resolution
- next player check
- end game check
- game end

This does not mean every game must stay simple.
It means the simplest correct state machine is usually the best starting point.

---

## How this should influence Codex behavior

When editing BGA code, Codex should assume:

- game flow is explicitly represented through states
- state transitions are central to the architecture
- UI actions must align with `possibleactions`
- automatic logic belongs in `game` states
- the status bar text should match the current state
- adding a new gameplay phase usually means adding or adjusting states

Codex should not collapse state-driven flow into vague conditional logic spread everywhere.
If the game flow changes, the state machine should be updated explicitly.

---

## Common mistakes to avoid

- treating states as mere labels instead of actual control flow
- putting too much logic directly in client-side JavaScript
- allowing actions in the wrong state
- forgetting to define transitions for all logical outcomes
- mixing manual and automatic phases without clear separation
- writing status messages that do not match the current phase

---

## MOSAIC-oriented guidance

A likely first draft for MOSAIC on BGA could start with states such as:

- `gameSetup`
- `playerTurn`
- `resolveMove`
- `nextPlayer`
- `gameEnd`

Depending on the rules, more automatic states may later be added, such as:

- resolving structure creation
- checking chain reactions
- checking scoring or end conditions

The important principle is:
if a phase is conceptually distinct in the board game flow, it probably deserves an explicit state in BGA.

---

## Summary

Game states are the backbone of BGA game implementation.

Always design with these questions in mind:

- what is the current state
- who is active
- what can happen now
- what transition happens next

If those answers are clear, the implementation will usually become much easier to reason about.