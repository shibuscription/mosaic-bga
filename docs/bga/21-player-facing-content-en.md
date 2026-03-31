# Player-Facing Content Reference

## Purpose

This document is a Codex-friendly reference for player-facing help, rules, and explanatory content in BGA.

It focuses on what belongs on the game page beyond the live game interface itself.

---

## Scope

This document covers:

- player help/rules placement
- game page explanatory content
- relationship to tutorial/help overlays
- maintenance of player-facing text after release
- practical design of non-code player guidance

---

## 1. Why this matters

The Studio overview explicitly includes `Player Resources` as part of the game development process area, with the description “add player help/rules to your game page”.

This means player-facing explanatory content is part of the expected project surface, not an afterthought.

---

## 2. Player-facing content is not the same as UI text

There are at least three different content layers:

1. live UI strings
2. notifications/log text
3. player help/rules/explanatory resources

They overlap, but should not be treated as one thing.

---

## 3. Typical player-facing content areas

A practical BGA project may need player-facing content such as:

- concise rules summary
- turn structure explanation
- icon/key legend
- FAQ-style clarifications
- examples of scoring or tie-breaks
- edge-case clarifications that confuse players
- release/update notes when relevant

---

## 4. Good player-facing content is complementary, not redundant

Player help should not merely restate every line of the rulebook word-for-word.

The strongest player-facing content usually does one or more of these:

- explain what is easy to misunderstand online
- explain digital/UI-specific behavior
- explain iconography or panel information
- clarify how the BGA implementation expresses the board-game rules

---

## 5. Relationship to tutorials

The Tutorials checklist shows that tutorial creation depends on replay validity, consistent action flow, and targetable UI elements.

This means player-facing guidance can eventually exist at several levels:

- static game-page help
- interactive tutorial overlays
- in-game UI hints/tooltips

A good project keeps these aligned.

---

## 6. Relationship to translations

Player-facing content should be written with the same English-source discipline as other translatable content.

Stable wording reduces later maintenance pain and makes translation/community support easier.

---

## 7. Relationship to post-release operations

After release, player-facing content may need updates when:

- a common confusion emerges
- an icon/tooltip is not understood
- a rules clarification is repeatedly needed
- a new feature/expansion changes expectations

This makes player help part of ongoing operations, not just initial documentation.

---

## 8. Practical design principles

Good player-facing content is usually:

- concise
- structured
- specific to the digital adaptation
- visible enough to find
- stable enough not to churn every patch
- consistent with the actual implementation

---

## 9. What is especially worth documenting

Priority content often includes:

- what a turn looks like on BGA
- how the interface expresses legal actions
- how special cases appear online
- how scoring/tie-break works
- what spectators can/cannot see, if relevant
- how to understand unusual panels/markers/icons

---

## 10. Codex guidance

When Codex helps with player-facing content, it should:

- distinguish help/rules content from UI microcopy
- explain online-specific behavior, not only board-game theory
- keep wording stable and reusable
- align tutorial/help content with actual UI affordances
- treat player confusion reports as useful design signals

---

## 11. MOSAIC-specific interpretation notes

For MOSAIC, player-facing content will likely matter because:

- board structure and placement interpretation may be visually rich
- online legal-move guidance may need explanation
- tie-break or end-state reading may need concise examples
- future tutorial overlays may benefit from early targetable board/UI structure

---

## References

Primary BGA pages used for this summary:

- Studio
- Player Resources
- Tutorials checklist
- Translations
- Post-release phase

See official BGA documentation for current exact player-resources behavior.