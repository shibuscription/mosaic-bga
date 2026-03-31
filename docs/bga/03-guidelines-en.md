# BGA UI and Quality Guidelines

## Purpose

This document is a practical summary of the BGA Studio guidelines.
It is intended for both human developers and AI coding assistants.

The goal is not to restate the original slides verbatim, but to preserve the implementation rules that matter most during design, coding, and review.

---

## Core principle: adapt the board game, do not reinvent it

BGA is for online adaptations of existing board games.
The adaptation should feel natural to someone who already knows the physical game.

Three core ideas should guide every decision:

- a player who knows the original game should not need to relearn it
- fidelity to the original game is essential
- do not turn the game into a flashy video game if the physical game does not work that way :contentReference[oaicite:0]{index=0} :contentReference[oaicite:1]{index=1}

When in doubt, prefer clarity and faithfulness over novelty.

---

## Layout philosophy

### Do not hide important game elements
Important information and controls should stay visible.
Do not push key game elements into hidden dialogs, deep menus, or overlays unless there is a very strong reason. :contentReference[oaicite:2]{index=2}

BGA pages can scroll.
If the screen is small, placing less-frequent elements lower on the page is often better than hiding them entirely.

### Use fluid layouts
The interface should work across different widths.
Large screens can show more at once.
Smaller screens may require scrolling, but the game should remain usable. :contentReference[oaicite:3]{index=3}

Do not assume a single fixed desktop resolution.

### Group secondary information cleanly
Information outside the main board area should be organized in a structured way.
Use standard BGA layout conventions rather than inventing an entirely custom screen system. :contentReference[oaicite:4]{index=4}

---

## Use standard BGA UI patterns

### Use player panels properly
Player-related information should live in the player panels whenever possible.

Typical examples:
- score
- turn-related player info
- key per-player counters

If BGA already provides a standard place for a concept, use it. :contentReference[oaicite:5]{index=5}

### Use the status bar for state-dependent actions
If an action is only relevant in a specific phase, put it in the status bar action area rather than cluttering the main board permanently. :contentReference[oaicite:6]{index=6}

This aligns naturally with the BGA state machine:
- state changes
- available actions change
- status bar actions change accordingly

### Use tooltips and standard interaction helpers
If players may wonder what something is or what it does, use tooltips and standard BGA UI helpers. :contentReference[oaicite:7]{index=7}

Favor standard affordances over custom unexplained interaction.

---

## Accuracy to the original game

### Preserve the original game flow
If the original game has a recognizable sequence of phases or actions, the BGA version should preserve that structure unless there is a very strong usability reason not to. :contentReference[oaicite:8]{index=8}

### Preserve the meaning of physical elements
Boards, cards, tokens, markers, tracks, and player aids should keep their functional meaning.

You may simplify presentation for clarity, but not distort the rules or create a different game feel.

### Do not add artificial “video game” features without need
Avoid effects, metaphors, or interface inventions that make the game feel unlike the tabletop version unless they provide clear value and remain faithful to gameplay. :contentReference[oaicite:9]{index=9}

---

## Technical quality expectations

### Prefer BGA standard tools
BGA provides standard systems for common needs such as:
- card handling
- dialogs
- tooltips
- interface helpers

Use those instead of exotic libraries or fragile custom tricks when possible. 

Why:
- compatibility with framework evolution
- easier maintenance
- more consistent player experience
- lower risk during future BGA platform changes

### Avoid exotic dependencies
Do not introduce unusual third-party libraries unless truly necessary and justified.
A custom dependency that works today may become painful later on the BGA platform. :contentReference[oaicite:11]{index=11}

### Favor maintainability
A good BGA implementation should be understandable, stable, and aligned with the framework.
Clever hacks are less valuable than predictable compatibility.

---

## Practical design rules for Codex

When making UI or architecture decisions in a BGA project, Codex should follow these rules:

1. Respect the original board game first.
2. Prefer visible, understandable interfaces over clever hidden ones.
3. Use standard BGA zones for standard concepts.
4. Put temporary phase-specific actions in the status bar.
5. Keep player-specific information in player panels when appropriate.
6. Avoid adding large custom frameworks or exotic libraries.
7. Prefer a layout that scales and scrolls over a rigid fixed-size design.
8. When unsure, choose the solution that feels more like a board game adaptation and less like a standalone video game.

---

## Common mistakes to avoid

- hiding important actions in menus or modals
- using custom widgets where BGA already has a standard pattern
- over-designing the interface like a modern app dashboard
- prioritizing visual spectacle over tabletop clarity
- changing the original game flow unnecessarily
- introducing dependencies that are hard to maintain on BGA
- spreading important player information outside the expected BGA UI areas

---

## MOSAIC-oriented guidance

For MOSAIC on BGA, these guidelines suggest:

- the board should remain the visual center
- state-based actions should appear in the status bar
- player-related information should stay in player panels when possible
- the visual style should feel close to the real tabletop experience
- avoid overcomplicating the interface with too many custom overlays
- if something must be secondary, place it lower or aside, not deeply hidden

The BGA version of MOSAIC should feel like:
- “a faithful online board game adaptation”
not
- “a heavily gamified digital remake”

---

## Review checklist

Before submitting or reviewing a UI change, ask:

- would a physical MOSAIC player recognize this immediately
- is any important action hidden unnecessarily
- is this action in the correct BGA area
- is the player panel used appropriately
- is the layout still understandable on smaller screens
- did we introduce any unnecessary non-standard dependency
- does this feel like BGA, or like a separate app trying to imitate BGA

If these answers are good, the implementation is likely on the right track.