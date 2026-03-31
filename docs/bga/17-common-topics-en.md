# Common Topics Reference

## Purpose

This document is a Codex-friendly reference for **cross-cutting topics** in Board Game Arena (BGA) Studio.

Unlike the server-side, client-side, or workflow documents, this file focuses on topics that repeatedly affect architecture and implementation decisions across the whole project.

This is not a verbatim copy of the BGA Wiki. It is a structured working reference for implementation and project-wide decision making.

---

## Scope

This document covers cross-cutting topics that frequently influence both architecture and day-to-day implementation, mainly:

- translations
- replay
- compatibility
- mobile-awareness
- migration between legacy and modern framework styles
- documentation-reading strategy for mixed-generation BGA materials

It is the final document in the current “workflow / operations / common topics” section.

---

## Important note about these topics

The BGA Studio overview groups these topics under **Guides for Common Topics**, specifically:

- `Translations`
- `Game Replay`
- `Mobile Users`
- `Compatibility`

It also separately links the **BGA Studio Migration Guide** from the user-guide/tooling section. This means these topics are intended as recurring concerns across many parts of a project, not as isolated afterthoughts. ([Studio](https://en.doc.boardgamearena.com/Studio))

---

## 1. Why these are “common topics”

These topics are not tied to one file or one layer.

For example:

- translations affect server notifications, client strings, and UI design
- replay affects how server notifications and client rendering are structured
- compatibility affects JS/CSS/build choices
- mobile-awareness affects layout, interaction style, and visual density
- migration affects how you interpret almost every older tutorial or file reference

Because of that, these topics are best treated as project-wide constraints rather than later polish tasks. ([Studio](https://en.doc.boardgamearena.com/Studio))

---

## 2. Translations

## 2.1 Core model

The Translations page explains that a very important thing to understand about BGA translations is that localization happens **on the client side** and that games should be developed in **English**. The English source strings are sent, and each client sees translations in their own language when available. ([Translations](https://en.doc.boardgamearena.com/Translations))

### Practical interpretation

This means BGA translation architecture is not:

- server chooses the final language text for everyone

but rather:

- server and client use stable English source strings
- the final localized display is resolved for each receiving player

This matters especially for logs, notifications, prompts, and UI labels. ([Translations](https://en.doc.boardgamearena.com/Translations))

## 2.2 String-writing discipline

The Translations page gives several concrete guidelines:

- reuse the same sentence when the meaning is the same
- avoid short ambiguous strings that lack context
- avoid splitting sentences unnaturally
- use present tense
- avoid gender-specific wording
- avoid singular “their” because BGA has its own pronoun replacement system

These are not merely linguistic preferences; they influence implementation and maintainability. ([Translations](https://en.doc.boardgamearena.com/Translations))

### Practical Codex guidance

When generating or revising text:

- prefer stable English phrasing
- avoid trivial wording churn
- make strings understandable without needing hidden context
- think of each translatable string as a semi-stable interface

## 2.3 Translation impact after release

Once a game is live, changing a translatable string can discard accumulated community translations for that string. This makes wording changes much more expensive after release than before release. This operational implication is reinforced by the post-release documentation. ([Translations](https://en.doc.boardgamearena.com/Translations), [Post-release phase](https://en.doc.boardgamearena.com/Post-release_phase))

### Practical interpretation

Translation-friendly writing is not only for translators. It is also a long-term release-management concern.

---

## 3. Replay

## 3.1 Framework-managed replay

The Game Replay page states that replay is managed by the framework, and developers do not need special replay-specific logic, except that the client interface must be updated through the **framework notification system** rather than through local request callbacks such as `ajaxcall` callbacks or `bgaPerformAction` promises. ([Game Replay](https://en.doc.boardgamearena.com/Game_replay))

## 3.2 How replay works

The same page explains the replay model:

- static files at the time of game start are archived
- all notifications sent to the browser are archived
- replay loads those static files, then replays the notifications

It describes replay as essentially an exact recording. ([Game Replay](https://en.doc.boardgamearena.com/Game_replay))

### Practical interpretation

Replay works best when:

- visible game changes are notification-driven
- the client is a renderer reacting to notifications
- local speculative UI updates are not the only source of truth

This directly affects architecture for both server and client.

## 3.3 Preview-video note

The replay page also notes that preview videos are generated with `target=video`, and some games may conditionally hide popups or similar UI in that context. ([Game Replay](https://en.doc.boardgamearena.com/Game_replay))

### Practical interpretation

This is not a core gameplay issue, but it is part of presentation polish and is useful to know for later-stage refinement.

---

## 4. Compatibility

## 4.1 Broad browser support mindset

The Compatibility page says the main BGA site aims to work on browsers including Safari, Firefox, Chrome, Edge, and Internet Explorer 11, and recommends that games follow the same compatibility targets. It also recommends using Babel or equivalent tooling for JavaScript compatibility when needed. ([Compatibility](https://en.doc.boardgamearena.com/Compatibility))

### Practical interpretation

BGA compatibility expectations are broader than “latest Chromium only”.

This affects:

- JS syntax choices
- build/transpile decisions
- CSS feature assumptions
- test browser selection
- mobile browser caution

## 4.2 Progressive enhancement mindset

The compatibility guidance does not mean games must avoid all modern techniques. It means those techniques should be introduced with awareness of BGA’s target environment and tooling expectations. ([Compatibility](https://en.doc.boardgamearena.com/Compatibility))

### Practical Codex guidance

When proposing client architecture or build setup:

- ask whether the result can be transpiled safely
- avoid assuming cutting-edge browser-only features
- prefer clarity and compatibility over novelty

---

## 5. Mobile-awareness

## 5.1 Why mobile is a cross-cutting topic

The Studio overview explicitly lists **Mobile Users** under common topics, and it also separately includes “Your game mobile version” under the client-side framework area. That means mobile support is not just a CSS detail; it is part of the expected project surface. ([Studio](https://en.doc.boardgamearena.com/Studio))

## 5.2 Practical interpretation

Even when the game shares one codebase, mobile affects decisions such as:

- whether drag interactions are wise
- how dense the board and side panels can be
- whether hover-only affordances are acceptable
- how action buttons are reached
- whether labels/tooltips remain usable
- whether the board should scale, pan, or reflow

This is consistent with the broader Studio documentation and guidelines around UI, layout, and testing. ([Studio](https://en.doc.boardgamearena.com/Studio), [Pre-release checklist](https://en.doc.boardgamearena.com/Pre-release_checklist))

## 5.3 Practical Codex guidance

Treat mobile-readiness as an input to design, not just a final responsive patch.

A strong default rule is:

- if an interaction is difficult on touch, reconsider the interaction pattern itself

---

## 6. Migration and mixed-generation documentation

## 6.1 Why migration matters even in new projects

Current BGA documentation is mixed-generation:

- the Studio overview and file reference still list legacy-looking files such as `states.inc.php`, `material.inc.php`, `.view.php`, `.tpl`, and `X.action.php`
- the Migration Guide describes major structural changes toward the newer framework
- the modern walkthrough also clearly describes newer patterns

This means developers often read both old-style and new-style materials in the same documentation space. ([Studio](https://en.doc.boardgamearena.com/Studio), [BGA Studio Migration Guide](https://en.doc.boardgamearena.com/BGA_Studio_Migration_Guide))

## 6.2 Important migration signals

The Migration Guide gives several especially important mappings:

- `gameoptions.inc.php` -> `gameoptions.json` + `gamepreferences.json`
- `<gamename>.game.php` -> `modules/php/Game.php`
- `<gamename>.action.php` -> remove
- `<gamename>.view.php` and `<gamename>_<gamename>.tpl` -> remove
- `stats.inc.php` -> `stats.json`
- `states.inc.php` -> `modules/php/States`
- `material.inc.php` becomes optional
- `<gamename>.js` -> `modules/js/Game.js`

It also notes a new optional `exception_on_warning` flag in `gameinfos.inc.php` to better detect warnings. ([BGA Studio Migration Guide](https://en.doc.boardgamearena.com/BGA_Studio_Migration_Guide))

### Practical interpretation

This is one of the most important cross-cutting topics because it changes how you interpret almost every example.

For Codex, the key question is always:

- am I reading this as current primary guidance
- or as legacy material that helps me interpret an older codebase?

## 6.3 Do not mix generations carelessly

A common mistake is to combine:

- old file structure assumptions
- new API assumptions
- partial migration ideas

without checking whether those pieces belong to the same framework generation.

### Practical Codex guidance

When in doubt:

- prefer current walkthrough/migration guidance for new work
- treat legacy pages as compatibility context
- explicitly note when a recommendation is legacy-only or migration-only

---

## 7. Reading strategy for BGA documentation

Because BGA documentation currently spans both older and newer framework eras, a practical reading strategy helps.

### Suggested order for new projects

1. Studio overview
2. Complete Walkthrough
3. Migration Guide
4. file/component reference pages as needed
5. common-topic pages when the topic becomes relevant

This order reduces the risk of accidentally anchoring on legacy patterns first. ([Studio](https://en.doc.boardgamearena.com/Studio), [BGA Studio Migration Guide](https://en.doc.boardgamearena.com/BGA_Studio_Migration_Guide))

### Practical interpretation

The documentation is not contradictory so much as layered.  
The challenge is knowing which layer is normative for new work.

---

## 8. Cross-topic interactions

These common topics reinforce each other.

### 8.1 Translations + release management

Stable English strings reduce translator burden and reduce costly translation resets later. ([Translations](https://en.doc.boardgamearena.com/Translations), [Post-release phase](https://en.doc.boardgamearena.com/Post-release_phase))

### 8.2 Replay + notification architecture

Replay safety pushes the project toward notification-driven client updates and away from local callback-driven assumptions. ([Game Replay](https://en.doc.boardgamearena.com/Game_replay))

### 8.3 Compatibility + build choices

Browser support expectations push toward transpilation-aware JS setup and conservative feature assumptions. ([Compatibility](https://en.doc.boardgamearena.com/Compatibility))

### 8.4 Mobile + interaction design

Touch constraints often change whether drag, hover, dense overlays, or fixed-size labels are appropriate. ([Studio](https://en.doc.boardgamearena.com/Studio), [Pre-release checklist](https://en.doc.boardgamearena.com/Pre-release_checklist))

### 8.5 Migration + architecture choices

Understanding the framework generation affects file layout, action plumbing, options/preferences config, and the basic client/server structure. ([BGA Studio Migration Guide](https://en.doc.boardgamearena.com/BGA_Studio_Migration_Guide))

---

## 9. Codex common-topics guidance

When Codex works on a BGA project, it should follow these cross-cutting principles:

### 9.1 Write English source strings carefully
Treat source strings as long-lived assets with translation cost, not disposable text. ([Translations](https://en.doc.boardgamearena.com/Translations))

### 9.2 Design client updates for replay
If a visible change matters, ensure the notification path is the authoritative driver for the client update. ([Game Replay](https://en.doc.boardgamearena.com/Game_replay))

### 9.3 Filter technical choices through compatibility
Do not assume the newest browser/runtime as the only target. ([Compatibility](https://en.doc.boardgamearena.com/Compatibility))

### 9.4 Include mobile in architectural decisions
Touch and small-screen constraints should influence interaction models early. ([Studio](https://en.doc.boardgamearena.com/Studio), [Pre-release checklist](https://en.doc.boardgamearena.com/Pre-release_checklist))

### 9.5 Always identify framework generation
Before suggesting files, APIs, or structure, determine whether the context is modern, legacy, or migration. ([BGA Studio Migration Guide](https://en.doc.boardgamearena.com/BGA_Studio_Migration_Guide))

### 9.6 Use the Studio overview as a map
The Studio page is a useful index for understanding how framework reference, components, workflow, and common topics fit together. ([Studio](https://en.doc.boardgamearena.com/Studio))

---

## 10. MOSAIC-specific interpretation notes

For a MOSAIC adaptation on BGA, these common topics likely matter as follows:

- translation discipline will matter if the game develops many logs/prompts/tooltips
- replay safety will matter a lot because move history and board evolution are central to understanding the game
- compatibility and mobile-awareness will influence how the board is rendered and interacted with
- migration awareness is especially important because current BGA docs mix old and new patterns, and MOSAIC planning is happening during that transition

This MOSAIC section is an implementation inference based on current BGA Studio documentation, not a direct statement from BGA docs.

---

## 11. Quick checklist for Codex on common topics

Before finalizing a BGA implementation decision, confirm:

- Is the user-visible English wording stable and translation-friendly?
- Will replay still work correctly through notifications?
- Is the approach compatible with BGA browser expectations?
- Does the interaction still work on mobile/touch?
- Am I following modern guidance or interpreting legacy material?
- Am I mixing framework generations by accident?

If any answer is unclear, check the relevant common-topic page before locking the design.

---

## References

Primary BGA pages used for this summary:

- Studio
- Translations
- Game Replay
- Compatibility
- BGA Studio Migration Guide
- Pre-release checklist
- Post-release phase

See the official BGA documentation for exact API details and up-to-date examples.