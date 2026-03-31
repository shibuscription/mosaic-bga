# Bots and Artificial Intelligence Reference

## Purpose

This document is a Codex-friendly reference for bot/AI-related thinking in BGA projects.

It is not a promise that every game should have bots. It explains the practical status of bot support and what implementation styles are realistically available.

---

## Scope

This document covers:

- the current practical status of bot support
- testing bots vs production bots
- JS-side testing bots
- server-driven fake-player approaches
- architectural cautions around bot support

---

## 1. Important first principle

The current BGA page on Bots and Artificial Intelligence says there is no general framework support for AI/Bots “for now”, so bot support is essentially custom work.

This means bot design should be treated as game-specific engineering, not a standard checkbox feature.

---

## 2. Testing bot vs production bot

A very useful distinction is:

- **testing bot**
- **production bot**

The docs describe a practical testing bot as a Studio-only JS helper that presses buttons / reacts to states on behalf of a player.

This is extremely useful for testing, even if the game will never ship with public bots.

---

## 3. JS AI is limited

The BGA bot page is skeptical about browser-side JS as a true production AI engine, because it depends on a real connected browser/player context.

That makes it weak as a general production bot foundation.

---

## 4. Separate registered bot players are not a normal path

The docs say a true registered bot-player approach is not generally available as a reusable technique.

So developers should not plan around “the framework will give me official bot accounts” as the normal solution.

---

## 5. Practical production path: server bot as game-state action

The page describes the practical production-feasible path as a **server bot handled through game-state actions**.

That means:

- bot behavior is modeled in server logic
- fake bot state is tracked manually
- the bot is simulated during state processing
- the implementation behaves like part of game resolution, not like a normal human account

This is the realistic production direction if bot behavior is truly needed.

---

## 6. Fake bot-player data model

Because fake bot players cannot simply be added as ordinary rows in the normal player table and activated like normal players, the docs describe using separate bot-related data structures/tables, such as a `playerextra`-like table.

This is a strong sign that bot support requires explicit domain modeling.

---

## 7. Action design for bots

A key practical lesson from the docs is that bot-capable actions should not assume “active player only” in the human sense.

Instead, functional logic should be separated from the ajax-entry method, and actions should be callable with an explicit `player_id` or equivalent.

This separation makes it possible for the same rule logic to be triggered by:

- human action entry
- bot decision/state processing

---

## 8. Player panels and notifications with bots

The docs also show that if bots are represented in player-facing UI, extra care is needed for:

- fake player names
- fake player colors
- player panel rendering
- notifications using player placeholders
- `getAllDatas()` containing matching bot-like player records

In other words, once bots are visible, the UI/data model must consistently support them.

---

## 9. Good reason to keep bots out of scope initially

Since bot support is not generic framework support and tends to require explicit server-side modeling, it is usually wise to keep it out of the initial scope unless:

- solo/bot play is central to the game’s release goals
- the game already has a natural automa-like ruleset
- the implementation team is ready for the added complexity

---

## 10. Great use even when production bots are out of scope: testing bots

Even when public bot support is not planned, a Studio-only testing bot can still be very valuable.

It helps with:

- repetitive clicking
- long-flow regression checks
- faster iteration on turn/state flow
- smoke-testing after changes

This makes bot-related thinking valuable even for human-vs-human projects.

---

## 11. Codex guidance

When Codex is asked about bots in BGA, it should:

- start from “custom work, not framework default”
- distinguish testing bots from production bots
- prefer server-driven simulated bot logic over browser-only fantasy AI
- keep initial scope small unless solo/bot play is a core requirement
- separate reusable rule logic from human-only ajax entrypoints

---

## 12. MOSAIC-specific interpretation notes

For MOSAIC, bot/AI is probably a later topic, not an initial one.

However, a Studio-only testing bot could still become useful for:

- repeated move-sequence testing
- regression checks after state/notification changes
- board-update smoke tests

A production bot seems clearly optional rather than required for first release goals.

---

## References

Primary BGA pages used for this summary:

- Studio
- Bots and Artificial Intelligence

See official BGA documentation for current exact bot-related guidance.