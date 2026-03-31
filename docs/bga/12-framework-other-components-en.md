# Framework Reference - Other Components and Supporting Files

## Purpose

This document is a Codex-friendly reference for the **other framework components** of a Board Game Arena (BGA) game.

It focuses on the files, supporting systems, and reusable components that are not the core server-side or client-side logic files, but still matter significantly during implementation, migration, polishing, and release preparation.

This is not a verbatim copy of the BGA Wiki. It is a structured working reference for implementation.

---

## Scope

This document covers supporting BGA components and files such as:

- `gameinfos.inc.php`
- `gameoptions.json`
- `gamepreferences.json`
- translations
- replay behavior
- images / sounds / metadata-related assets
- common official reusable components
- a few operational concerns that affect implementation choices

It also explains how these pieces relate to the main game logic and interface logic.

---

## Important note about version drift

Older BGA materials and PDFs may refer to:

- `gameoptions.inc.php`
- older option / preference APIs
- older flat framework structures
- legacy assumptions around client request handling

Current BGA documentation reflects newer guidance:

- options and preferences are now split into **`gameoptions.json`** and **`gamepreferences.json`**
- older `gameoptions.inc.php` is deprecated in favor of the JSON-based approach
- the framework file reference now consistently uses newer names like `Game.php` and `Game.js`
- replay guidance assumes notification-driven UI updates rather than client-side callback-driven resolution

When creating new reference docs for implementation, prefer the **current Wiki behavior**, while still recognizing older tutorial material and legacy codebases. :contentReference[oaicite:0]{index=0}

---

## 1. Where “other components” fit in the BGA framework

In the BGA Studio overview, “Other components” sits alongside:

- game logic (server side)
- game interface (client side)

and explicitly includes topics such as:

- translations
- game options and preferences
- game meta-information
- game replay

This means these topics are not optional side notes. They are part of the framework surface a production-quality implementation is expected to handle. :contentReference[oaicite:1]{index=1}

---

## 2. `gameinfos.inc.php` — game meta-information

## 2.1 Purpose

`gameinfos.inc.php` is the game’s meta-information file.

It belongs to the official file reference and is treated as a first-class part of the project structure, alongside core files like `dbmodel.sql`, `Game.php`, `Game.js`, and `states.inc.php`. :contentReference[oaicite:2]{index=2}

### Practical interpretation

This file is where the game declares platform-facing metadata rather than gameplay rule logic.

Typical examples of metadata concerns include:

- game identity / descriptors
- overall table behavior metadata
- structural settings that the platform needs to know about the game

For Codex, the key point is:

- `gameinfos.inc.php` is **not** where game rules belong
- it is a configuration / metadata file that helps the platform understand the game

## 2.2 Why it matters early

Even if rule implementation is still in progress, the meta-information layer affects how the game exists on the platform.

That makes it worth documenting early, instead of treating it as “final packaging”.

---

## 3. `gameoptions.json` and `gamepreferences.json`

## 3.1 Current model

The current BGA docs define:

- **`gameoptions.json`** for game options (variants)
- **`gamepreferences.json`** for user preferences

These are the current supported files for options and preferences. The older `gameoptions.inc.php` path is deprecated and is now part of migration guidance rather than the preferred format for new work. :contentReference[oaicite:3]{index=3}

## 3.2 Difference between options and preferences

The docs make the distinction explicit:

- **Game options** are table-level choices, usually corresponding to rulebook variants
- **User preferences** are personal UI or comfort settings visible only to the individual player

Examples given by the docs include:

- a variant such as whether to include a special expansion-like rule as a **game option**
- layout or prompting behavior as a **user preference** :contentReference[oaicite:4]{index=4}

### Practical interpretation

Use this rule:

- if it changes the actual match definition for everyone at the table, it is probably a **game option**
- if it changes only how one user experiences the interface, it is probably a **user preference**

This distinction is very important for Codex because mixing them leads to poor architecture.

## 3.3 Operational caveat

After editing options/preferences definitions, the docs say you must go to the Studio control panel and press **“Reload game options configuration”** for the changes to take effect. :contentReference[oaicite:5]{index=5}

### Practical implication

When debugging options/preferences behavior, remember that a correct file edit alone may not be enough. Studio reload of the configuration is part of the workflow.

## 3.4 JSON migration note

The migration guide explicitly says that the old single-file format has been replaced by two JSON files. It also notes that Studio can generate JSON content from the deprecated file path during migration workflows. :contentReference[oaicite:6]{index=6}

### Codex guidance

For a new project:

- design around `gameoptions.json`
- design around `gamepreferences.json`
- do not scaffold new work around the deprecated `gameoptions.inc.php`

For an older project:

- recognize legacy patterns
- prefer migrating toward the current JSON structure

---

## 4. Translations

## 4.1 Core model

The BGA translations documentation says localization happens largely on the **client**, and games should be developed in **English**. English strings are sent, and translation to the player’s language happens on the client when a translation exists. :contentReference[oaicite:7]{index=7}

This is one of the most important conceptual differences from systems where the server emits already-localized strings.

## 4.2 Practical rule

For implementation:

- write canonical source strings in English
- mark strings correctly for translation
- avoid inventing per-language server-side branching for ordinary UI text
- understand that notifications also participate in this client-side localization model :contentReference[oaicite:8]{index=8}

## 4.3 Notification implication

The translations page specifically calls out notifications as an important difference: server-originating notification strings are translated client-side for each player’s language. :contentReference[oaicite:9]{index=9}

### Practical implication

This reinforces the broader BGA architecture:

- server sends the event and source message structure
- client-localized presentation is handled on the receiving side

## 4.4 Translator-friendly habits

The translations doc recommends reusing the exact same strings consistently to reduce translator burden, and avoiding marking things as translatable when they do not truly need translation. :contentReference[oaicite:10]{index=10}

### Codex guidance

When generating strings:

- reuse identical phrasing when the meaning is identical
- do not create trivial capitalization variants unless they are genuinely needed
- do not mark non-linguistic tokens for translation unnecessarily

This is a quality-of-life issue for both translators and long-term maintenance.

---

## 5. Replay behavior

## 5.1 Framework-managed replay

The replay documentation says replay is managed by the framework, and developers do not need to implement special replay logic beyond correctly updating the client interface through the **framework notification system**. :contentReference[oaicite:11]{index=11}

## 5.2 Why notifications matter

The docs explicitly warn that replay should rely on framework notifications rather than client-side action callbacks such as the callback of `ajaxcall` or the promise of `bgaPerformAction`. :contentReference[oaicite:12]{index=12}

### Practical interpretation

This is a major architectural lesson:

- if UI correctness depends on “what happened after the local request returned”
- rather than “what notification sequence the server emitted”

then replay correctness may break.

## 5.3 Replay model

The replay documentation explains the model this way:

- static files at the time the game started are archived
- all notifications sent to the browser are archived
- replay re-loads those static files and replays the notification sequence :contentReference[oaicite:13]{index=13}

### Practical implication

A BGA replay behaves like a recorded notification timeline.

That means:

- server notifications should fully describe visible changes
- client UI should respond correctly to notifications
- local speculative UI updates should not be the sole source of truth

This is especially important for visual games.

## 5.4 Preview-video note

The replay page also notes that preview videos use `target=video` in the query string, and games may conditionally hide popups or similar UI for those preview contexts. :contentReference[oaicite:14]{index=14}

### Codex guidance

This is not core gameplay logic, but it is useful to know when polishing presentation.

---

## 6. Official reusable components

BGA documentation repeatedly lists official reusable components available to developers. Across the Studio/file-reference pages and component pages, these include items such as:

- Deck
- PlayerCounter / TableCounter
- Draggable
- Counter
- ExpandableSection
- Scrollmap
- Stock
- Zone
- bga-animations
- bga-cards
- bga-dice
- bga-autofit
- bga-score-sheet :contentReference[oaicite:15]{index=15}

These components are not all mandatory. They are building blocks to use when they match the game’s needs.

---

## 7. Deck

The official file-reference pages list **Deck** as a PHP component for managing cards, including operations such as decks, hands, picking cards, moving cards, and shuffling. :contentReference[oaicite:16]{index=16}

### Practical interpretation

Use Deck when the game genuinely has card-like structures and card-zone movement patterns.

For a non-card spatial game, this may be irrelevant. But Codex should know it exists rather than reinventing low-level card handling if the game ever needs it.

---

## 8. PlayerCounter and TableCounter

The official component page describes:

- **PlayerCounter** for per-player counters
- **TableCounter** for shared table-level counters

The documented API includes database initialization in `setupNewGame`, retrieval methods, setters, and incrementers, and the component can send front-end update notifications like `setPlayerCounter` and `setTableCounter`. :contentReference[oaicite:17]{index=17}

### Practical interpretation

These are useful when the game has clean numeric counters such as:

- per-player resource totals
- per-player action counters
- shared round/resource counters
- global pool counts

### Codex guidance

Prefer these counters when the game conceptually has “a counter” rather than inventing an ad hoc table plus custom update plumbing for simple numeric state.

---

## 9. Draggable

The official file reference lists **Draggable** as a JS component for drag-and-drop actions. :contentReference[oaicite:18]{index=18}

### Practical interpretation

Use Draggable only when drag-and-drop is genuinely the clearest interaction pattern. Do not force drag behavior into a design that is easier and more reliable with click/tap selection.

This is especially relevant for mobile usability.

---

## 10. Other useful JS/UI components

The current docs list several other reusable components:

- **Counter** for a client-side counter UI
- **ExpandableSection** for collapsible content blocks
- **Scrollmap** for large or effectively unbounded game areas
- **Stock** for displaying sets of elements
- **Zone** for displaying areas where multiple elements gather
- **bga-animations** for Promise-friendly animation handling
- **bga-cards** for card UI support
- **bga-dice** for dice UI support
- **bga-autofit** for fitting text in fixed-size areas
- **bga-score-sheet** for animated end-game score sheet presentation :contentReference[oaicite:19]{index=19}

### Practical interpretation

These components should be thought of as accelerators, not obligations.

A good Codex habit is:

- first understand the UI need
- then check whether an official component already matches that need
- only build bespoke infrastructure when the official components are a poor fit

---

## 11. `bga-animations`

The component page says `bga-animations` is a JavaScript component for handling animations, can handle scale/rotation cases that older Dojo animations in `this` cannot, and is Promise-based, which makes it easy to integrate with async notification functions. :contentReference[oaicite:20]{index=20}

### Practical implication

This is especially relevant for modern client code because current BGA notification handling already leans toward Promise-based flow.

### Codex guidance

For animation-heavy games:

- prefer notification-driven animations
- consider Promise-based animation flow
- avoid ad hoc animation systems unless the built-in component is clearly insufficient

---

## 12. `bga-autofit`

The docs list **bga-autofit** as a JS component to make text fit inside a fixed-size div. :contentReference[oaicite:21]{index=21}

### Practical interpretation

This is useful for UI cases like:

- compact labels
- counters
- markers with constrained space
- responsive text areas where truncation is not acceptable

For a board or spatial game with tight UI elements, this can be more useful than it first appears.

---

## 13. Images, sounds, and media-related assets

The BGA file references explicitly include directories such as:

- `img/` for game art
- `sounds/` in the broader file reference / metadata listings
- Game Metadata Manager for tags and metadata media :contentReference[oaicite:22]{index=22}

### Practical interpretation

These assets are part of the project surface, not merely decoration.

They affect:

- usability
- clarity
- discoverability
- overall presentation quality

### Codex guidance

When documenting the project structure, keep asset decisions explicit:

- what art is static UI/background art
- what sounds correspond to gameplay feedback
- what metadata-facing assets exist for the platform

This reduces confusion later when release polish begins.

---

## 14. Mobile and layout guidelines that affect component choices

The current BGA Studio Guidelines include several layout expectations, including:

- the game should work on a square ratio
- the game should be centered for devices and large screens
- a “no action” margin zone should exist around the game area
- mobile should prefer vertical stacking over endless horizontal scroll
- important information like score, turn, and objectives should remain accessible without popups :contentReference[oaicite:23]{index=23}

### Practical implication

These are not just CSS notes. They influence which components are wise to adopt.

For example:

- drag-heavy interaction may become worse on mobile
- large-scroll layouts may need Scrollmap or a different board strategy
- dense overlays may conflict with the “always accessible” guidance

For Codex, this means supporting components should be chosen with layout policy in mind, not only raw technical convenience.

---

## 15. Development-process and operational support pages

The file reference and Studio overview repeatedly surface operational resources such as:

- Studio logs
- Practical debugging
- Troubleshooting
- Tools and tips of BGA Studio
- Studio FAQ
- Studio Bugs :contentReference[oaicite:24]{index=24}

### Practical interpretation

These are not framework APIs, but they are part of real development workflow.

For Codex-oriented project docs, it is useful to remember that implementation work on BGA often includes:

- configuration reload steps
- Studio-side diagnostics
- framework-specific debugging paths
- migration-specific operational steps

---

## 16. How these “other components” fit together

A useful mental model:

- `gameinfos.inc.php` describes platform-facing metadata
- `gameoptions.json` defines match-level variants
- `gamepreferences.json` defines per-user UI preferences
- translations define how English source strings become multilingual on the client
- replay depends on notification-correct architecture
- reusable components reduce bespoke work for common patterns
- images / sounds / metadata assets support presentation and discoverability

None of these replace `Game.php`, `Game.js`, or `states.inc.php`. Instead, they support and constrain how the main implementation should be built. :contentReference[oaicite:25]{index=25}

---

## 17. Codex implementation guidance

When Codex works on BGA “other components”, it should follow these principles:

### 17.1 Prefer current file formats over legacy ones
Especially:
- `gameoptions.json`
- `gamepreferences.json`
instead of deprecated `gameoptions.inc.php` for new work. :contentReference[oaicite:26]{index=26}

### 17.2 Keep game options and user preferences conceptually separate
Do not treat UI comfort settings as match rules, and do not treat game variants as private UI choices. :contentReference[oaicite:27]{index=27}

### 17.3 Design notifications with replay in mind
If a visible change matters, it should be represented in the notification flow rather than depending solely on local action resolution. :contentReference[oaicite:28]{index=28}

### 17.4 Write English source strings cleanly and consistently
BGA localization expects English source strings and client-side translation behavior. Reuse strings where possible to reduce translator burden. :contentReference[oaicite:29]{index=29}

### 17.5 Reuse official components when they match the problem
Do not reinvent counters, drag-and-drop plumbing, or common UI helpers unnecessarily. :contentReference[oaicite:30]{index=30}

### 17.6 Let layout and mobile guidance influence component choice
A technically possible component may still be a poor UX fit if it conflicts with BGA’s current layout/mobile guidance. :contentReference[oaicite:31]{index=31}

---

## 18. MOSAIC-specific interpretation notes

For a MOSAIC adaptation on BGA, these “other components” likely matter in the following way:

- `gameinfos.inc.php` will matter as the adaptation becomes more formal on the platform
- game options/preferences should be kept minimal and clearly separated unless there is a genuine need
- replay-safe notification design will be especially important because MOSAIC is visual and move history clarity matters
- translation discipline will matter if logs, prompts, and board-related messages become numerous
- official components should be used selectively rather than by default, since MOSAIC is not primarily a card/deck game
- mobile/layout guidance should strongly influence the board presentation strategy

This MOSAIC section is an implementation inference based on BGA’s documented framework shape, not a direct statement from BGA docs. It should be treated as project guidance.

---

## 19. Suggested next reading order

After this supporting-components reference, the most natural next docs are:

1. `13-game-components-reference-en.md`
2. `14-user-guide-en.md`

This keeps the flow practical:

- core server
- core client
- supporting framework files/components
- reusable component catalog / selection guidance
- broader workflow and user-facing process

---

## 20. Quick checklist for Codex before editing “other component” files

Before changing these supporting files/components, confirm:

- Is this a match-level variant or a per-user preference?
- If I changed options/preferences, did I remember the Studio reload step?
- Is this string intended for translation, and is the English phrasing stable and reusable?
- Will this UI still replay correctly through notifications?
- Does an official component already solve this problem?
- Is this metadata/configuration rather than actual game rule logic?
- Will this choice still make sense on mobile and within BGA layout rules?
- Is this using current JSON/current-framework patterns rather than a legacy tutorial pattern?

If any answer is unclear, inspect the current BGA docs for the specific file/component before coding.

---

## References

Primary BGA pages used for this summary:

- Studio overview
- Studio file reference
- Game meta-information / `gameinfos.inc.php`
- Options and preferences / `gameoptions.json`, `gamepreferences.json`
- BGA Studio Migration Guide
- Translations
- Game replay
- PlayerCounter and TableCounter
- ExpandableSection
- bga-animations
- BGA Studio Guidelines

See the official BGA documentation for exact API details and up-to-date examples.