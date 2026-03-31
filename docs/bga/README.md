# BGA Docs Index

## Purpose

This directory contains practical Markdown summaries of key BGA concepts.

These notes are intended to support both:

- human understanding
- AI-assisted coding with Codex

They are not official documentation.
They are working notes derived from the BGA materials we reviewed and reorganized for implementation use.

This directory now contains three layers of notes:

1. **Foundational summaries (01-03)**  
   Early distilled notes based on the original BGA PDFs/materials we reviewed.

2. **Structured reference set (10-17)**  
   A broader, more implementation-oriented documentation set organized by topic:
   - server-side framework
   - client-side framework
   - supporting framework files
   - official reusable components
   - workflow
   - testing/debugging
   - release/operations
   - common cross-cutting topics

3. **Extended practical/supporting set (18-23, 98)**  
   Additional topic-focused notes for:
   - environment/tooling
   - licenses/project readiness
   - practical pitfalls
   - player-facing content
   - modern stack options
   - bots/AI
   - Studio runtime environment memo

---

## How to use these docs

### For Codex

Use the English files as the primary implementation reference.

Recommended starting point for most BGA coding work:

1. `10-framework-server-en.md`
2. `11-framework-client-en.md`
3. `12-framework-other-components-en.md`
4. `13-game-components-reference-en.md`

Then, depending on the task:

- workflow / project setup -> `14-studio-workflow-en.md`
- testing / debugging -> `15-testing-and-debugging-en.md`
- alpha / beta / release operations -> `16-release-and-operations-en.md`
- translations / replay / compatibility / migration -> `17-common-topics-en.md`
- environment / build / tooling -> `18-environment-and-tooling-en.md`
- licensing / project viability -> `19-licenses-and-project-readiness-en.md`
- practical gotchas -> `20-practical-tips-and-pitfalls-en.md`
- player-facing help/rules -> `21-player-facing-content-en.md`
- stack choice -> `22-modern-stack-options-en.md`
- bots / testing bot strategy -> `23-bots-and-ai-en.md`

### For Shibuyan

Japanese notes are provided in two styles:

- **Detailed Japanese references**
  - `14-studio-workflow-ja.md`
  - `15-testing-and-debugging-ja.md`
  - `16-release-and-operations-ja.md`
  - `17-common-topics-ja.md`
  - `18-environment-and-tooling-ja.md`
  - `19-licenses-and-project-readiness-ja.md`
  - `20-practical-tips-and-pitfalls-ja.md`
  - `21-player-facing-content-ja.md`
  - `22-modern-stack-options-ja.md`
  - `23-bots-and-ai-ja.md`
  - `98-studio-environment-notes-ja.md`

- **Overview-style Japanese summaries**
  - `10-framework-server-ja.md`
  - `11-framework-client-ja.md`
  - `12-framework-other-components-ja.md`
  - `13-game-components-reference-ja.md`

Also keep using the earlier Japanese summaries when useful:

- `01-framework-overview-ja.md`
- `02-gamestates-ja.md`
- `03-guidelines-ja.md`

A practical rule is:

- use **English docs** for Codex-facing implementation guidance
- use **Japanese docs** for quick understanding, discussion, and design alignment

---

## Document structure

### Layer 1: Early foundational summaries

These are compact summaries created first from the initial BGA materials.

#### `01-framework-overview-en.md`
Practical English summary of the earlier BGA framework overview.

Focus:
- server side vs client side
- database / PHP / JavaScript responsibilities
- initialization flow
- `setupNewGame`
- `getAllDatas`

#### `01-framework-overview-ja.md`
Japanese version of the framework overview summary.

#### `02-gamestates-en.md`
Practical English summary of BGA game states.

Focus:
- finite-state machine model
- `states.inc.php`
- state types
- `possibleactions`
- `transitions`
- status text
- state-driven game flow

#### `02-gamestates-ja.md`
Japanese version of the game states summary.

#### `03-guidelines-en.md`
Practical English summary of BGA UI and quality guidelines.

Focus:
- fidelity to the original board game
- visible layout over hidden UI
- player panels
- status bar actions
- BGA-standard interface patterns
- maintainability and framework alignment

#### `03-guidelines-ja.md`
Japanese version of the BGA UI and quality guidelines summary.

---

### Layer 2: Structured reference set

These are the main implementation-oriented reference docs going forward.

#### `10-framework-server-en.md`
Main English reference for BGA server-side framework behavior.

Focus:
- authoritative server model
- `Game.php`
- state-machine relationship
- action validation
- `dbmodel.sql`
- `material.inc.php`
- `stats.json`
- notification thinking
- current-vs-legacy server file patterns

Use this when:
- implementing or reviewing server-side rules
- deciding what belongs in DB vs static material
- designing action handlers
- checking refresh-safe authoritative state design

#### `10-framework-server-ja.md`
Japanese overview of the server-side framework reference.

Use this when:
- quickly understanding server-side responsibilities in Japanese
- aligning discussion before reading the full English version

---

#### `11-framework-client-en.md`
Main English reference for BGA client-side framework behavior.

Focus:
- `Game.js`
- `setup(gamedatas)`
- `onEnteringState(...)`
- `notif_...(...)`
- client rendering responsibilities
- notification-driven UI updates
- modern client patterns
- `bgaPerformAction(...)`
- layout/template role in the current framework

Use this when:
- implementing UI behavior
- deciding where a client feature should live
- planning notification-driven rendering
- checking mobile/rebuild implications

#### `11-framework-client-ja.md`
Japanese overview of the client-side framework reference.

Use this when:
- quickly understanding client-side responsibilities in Japanese
- discussing UI/update design before using the full English version

---

#### `12-framework-other-components-en.md`
English reference for supporting framework files and adjacent systems.

Focus:
- `gameinfos.inc.php`
- `gameoptions.json`
- `gamepreferences.json`
- translations
- replay
- metadata/assets
- official supporting components
- supporting framework concerns outside core server/client logic

Use this when:
- deciding whether something is rule logic or metadata/config
- separating game options from user preferences
- checking replay/translation implications
- reviewing project completeness beyond core logic

#### `12-framework-other-components-ja.md`
Japanese overview of the supporting framework files/components reference.

Use this when:
- understanding surrounding BGA structure in Japanese
- discussing options/preferences/metadata/replay at a high level

---

#### `13-game-components-reference-en.md`
English reference for official reusable BGA components.

Focus:
- `Deck`
- `PlayerCounter`
- `TableCounter`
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

Use this when:
- deciding whether to reuse an official component
- comparing component fit vs custom implementation
- checking which components are likely relevant to MOSAIC

#### `13-game-components-reference-ja.md`
Japanese overview of the reusable components reference.

Use this when:
- quickly deciding which BGA components are relevant
- discussing component choice in Japanese before implementation

---

#### `14-studio-workflow-en.md`
English reference for the overall BGA Studio development workflow.

Focus:
- first steps in Studio
- tutorial-first learning path
- modern vs legacy framework direction
- recommended implementation order
- lifecycle awareness
- Studio-specific working habits

Use this when:
- planning how to start or structure development
- deciding workflow and staging
- checking whether a proposed path fits current BGA direction

#### `14-studio-workflow-ja.md`
Japanese version of the Studio workflow reference.

Use this when:
- aligning overall development flow in Japanese
- discussing where the project currently is in the BGA journey

---

#### `15-testing-and-debugging-en.md`
English reference for testing and debugging in BGA Studio.

Focus:
- local tests vs Studio tests
- `debug_...` helpers
- `setupNewGame` debugging
- Studio logs
- troubleshooting patterns
- notification/update verification
- refresh/reconstruction testing

Use this when:
- debugging a stuck table
- investigating notification problems
- testing complex logic locally
- planning how to verify a feature properly

#### `15-testing-and-debugging-ja.md`
Japanese version of the testing/debugging reference.

Use this when:
- discussing how to investigate a bug in Japanese
- deciding whether an issue is logic, integration, or runtime-related

---

#### `16-release-and-operations-en.md`
English reference for Alpha/Beta/release and post-release operations.

Focus:
- lifecycle stages for release
- pre-release checklist interpretation
- Alpha/Beta request flow
- production deployment
- live-game safety
- DB/schema/options/statistics change risk
- player communication after release

Use this when:
- preparing for Alpha or Beta
- evaluating live-update risk
- planning safe changes after release

#### `16-release-and-operations-ja.md`
Japanese version of the release/operations reference.

Use this when:
- discussing review readiness in Japanese
- checking whether a change is safe for live games

---

#### `17-common-topics-en.md`
English reference for cross-cutting BGA topics.

Focus:
- translations
- replay
- compatibility
- mobile-awareness
- migration
- reading strategy for mixed-generation BGA documentation

Use this when:
- a decision touches several layers at once
- checking replay/translation/compatibility impact
- interpreting modern vs legacy guidance

#### `17-common-topics-ja.md`
Japanese version of the common-topics reference.

Use this when:
- discussing cross-cutting BGA concerns in Japanese
- checking broad architectural risks before implementation

---

### Layer 3: Extended practical/supporting set

These are additional docs that deepen practical development and project planning.

#### `18-environment-and-tooling-en.md`
English reference for development environment and tooling.

Focus:
- local editor/sync workflow
- TypeScript / SCSS
- `bga-framework.d.ts`
- build/watch flow
- auto-upload thinking
- modern frontend tooling choices
- Studio runtime assumptions

Use this when:
- deciding how to structure frontend source/build flow
- choosing TypeScript/SCSS
- setting up a more maintainable local dev environment

#### `18-environment-and-tooling-ja.md`
Japanese version of the environment/tooling reference.

Use this when:
- discussing editor/build/sync choices in Japanese
- aligning on TS/SCSS/tooling direction

---

#### `19-licenses-and-project-readiness-en.md`
English reference for licensing and real-project viability.

Focus:
- available licenses
- project duplication checks
- publisher/designer coordination
- public-domain vs licensed projects
- readiness before serious implementation investment

Use this when:
- evaluating whether a project is worth pursuing seriously
- checking whether licensing is a hard blocker
- framing exploratory vs release-intended work

#### `19-licenses-and-project-readiness-ja.md`
Japanese version of the licensing/project-readiness reference.

Use this when:
- discussing whether a target game is realistically publishable
- aligning on publisher/designer readiness in Japanese

---

#### `20-practical-tips-and-pitfalls-en.md`
English reference for practical lessons and common traps.

Focus:
- browser cache/devtools habits
- `debug_...` leverage
- PHP globals pitfalls
- pairing notifications with `getAllDatas()`
- tutorial/replay-safe action design
- UI targetability

Use this when:
- something feels subtly wrong despite “correct” code
- looking for common BGA-specific gotchas
- improving development speed and reliability

#### `20-practical-tips-and-pitfalls-ja.md`
Japanese version of the practical-tips reference.

Use this when:
- discussing BGA-specific pitfalls in Japanese
- collecting “先に知っておくと楽” knowledge

---

#### `21-player-facing-content-en.md`
English reference for player-facing help/rules content.

Focus:
- game-page help/rules
- relationship to tutorials and tooltips
- what is worth explaining to players
- maintaining player-facing explanations after release

Use this when:
- designing game-page help content
- deciding what to explain outside the live UI
- aligning tutorial/help/rules wording

#### `21-player-facing-content-ja.md`
Japanese version of the player-facing-content reference.

Use this when:
- discussing help/rules content in Japanese
- planning player guidance for confusing UI/rules points

---

#### `22-modern-stack-options-en.md`
English reference for modern frontend stack choices.

Focus:
- plain modern JS modules
- TypeScript + SCSS
- type-safe template approaches
- Vue as an optional heavier stack
- complexity vs maintainability trade-offs

Use this when:
- choosing how modern/heavy the frontend stack should be
- comparing official-ish vs community stack options
- deciding how much tooling the project really needs

#### `22-modern-stack-options-ja.md`
Japanese version of the modern-stack-options reference.

Use this when:
- discussing whether TS/SCSS/Vue is worth it
- aligning on stack complexity in Japanese

---

#### `23-bots-and-ai-en.md`
English reference for bots and AI in BGA.

Focus:
- no generic framework bot support
- testing bot vs production bot
- server-driven simulated bot logic
- fake-player data modeling
- keeping bots out of initial scope when appropriate

Use this when:
- deciding whether bots belong in scope
- planning testing-bot helpers
- understanding realistic bot implementation paths

#### `23-bots-and-ai-ja.md`
Japanese version of the bots/AI reference.

Use this when:
- discussing bot scope in Japanese
- separating testing-bot ideas from production-bot ambitions

---

#### `98-studio-environment-notes-en.md`
Short English memo on current Studio runtime assumptions.

Focus:
- PHP / MySQL / Dojo baseline hints
- Font Awesome availability
- currently listed PHP extensions
- environment-sensitive assumptions

Use this when:
- checking practical baseline assumptions before making tool/runtime choices

#### `98-studio-environment-notes-ja.md`
Japanese version of the Studio environment memo.

Use this when:
- quickly checking current Studio environment assumptions in Japanese

---

## Recommended reading order

### Minimum reading for Codex

If time is limited, read in this order:

1. `10-framework-server-en.md`
2. `11-framework-client-en.md`
3. `13-game-components-reference-en.md`
4. `17-common-topics-en.md`

Why:
- server/client split is the core of BGA implementation
- reusable components help avoid unnecessary custom work
- common topics prevent cross-cutting mistakes such as replay/translation/migration issues

### Expanded reading for Codex

For serious implementation work, read:

1. `10-framework-server-en.md`
2. `11-framework-client-en.md`
3. `12-framework-other-components-en.md`
4. `13-game-components-reference-en.md`
5. `15-testing-and-debugging-en.md`
6. `17-common-topics-en.md`

Then add as needed:

- project flow -> `14-studio-workflow-en.md`
- release/review -> `16-release-and-operations-en.md`
- tooling/build -> `18-environment-and-tooling-en.md`
- licensing viability -> `19-licenses-and-project-readiness-en.md`
- common pitfalls -> `20-practical-tips-and-pitfalls-en.md`
- player help/rules -> `21-player-facing-content-en.md`
- stack choice -> `22-modern-stack-options-en.md`
- bot/testing-bot topic -> `23-bots-and-ai-en.md`
- runtime assumptions -> `98-studio-environment-notes-en.md`

### Minimum reading for Shibuyan

If time is limited, read in this order:

1. `10-framework-server-ja.md`
2. `11-framework-client-ja.md`
3. `13-game-components-reference-ja.md`
4. `17-common-topics-ja.md`

### Expanded reading for Shibuyan

For broader understanding, read:

1. `10-framework-server-ja.md`
2. `11-framework-client-ja.md`
3. `12-framework-other-components-ja.md`
4. `13-game-components-reference-ja.md`
5. `14-studio-workflow-ja.md`
6. `15-testing-and-debugging-ja.md`
7. `16-release-and-operations-ja.md`
8. `17-common-topics-ja.md`
9. `18-environment-and-tooling-ja.md`
10. `19-licenses-and-project-readiness-ja.md`
11. `20-practical-tips-and-pitfalls-ja.md`
12. `21-player-facing-content-ja.md`
13. `22-modern-stack-options-ja.md`
14. `23-bots-and-ai-ja.md`
15. `98-studio-environment-notes-ja.md`

Also refer back to:
- `01-framework-overview-ja.md`
- `02-gamestates-ja.md`
- `03-guidelines-ja.md`

when you want the earlier compact conceptual summaries.

---

## Rules for AI-assisted coding

When Codex edits a BGA project, it should follow these principles:

1. Treat the server as the source of truth.
2. Treat game flow as an explicit state machine.
3. Keep client-side JavaScript mainly responsible for presentation and interaction.
4. Prefer notification-driven UI updates.
5. Prefer BGA-standard patterns over unnecessary custom inventions.
6. Stay aware of modern vs legacy framework differences.
7. Consider replay, translations, compatibility, and mobile constraints early.
8. Avoid introducing non-standard dependencies unless clearly justified.
9. Treat licensing/project readiness as a real delivery constraint.
10. Prefer maintainable tooling/build choices over flashy stack complexity.
11. Keep live-game safety in mind before suggesting post-release changes.

If a proposed change conflicts with these notes, re-check the design before coding.

---

## Suggested prompt snippet for Codex

Use something like this before BGA-related implementation work:

Read these files before making changes:

- docs/bga/10-framework-server-en.md
- docs/bga/11-framework-client-en.md
- docs/bga/12-framework-other-components-en.md
- docs/bga/13-game-components-reference-en.md
- docs/bga/17-common-topics-en.md

Use them as project-specific BGA implementation guidance.
Prefer server-authoritative rules, explicit state-driven flow, notification-driven UI updates, and BGA-standard patterns.
Be careful to distinguish modern framework guidance from legacy/reference material.

If the task involves debugging, also read:
- docs/bga/15-testing-and-debugging-en.md
- docs/bga/20-practical-tips-and-pitfalls-en.md

If the task involves workflow/release/review planning, also read:
- docs/bga/14-studio-workflow-en.md
- docs/bga/16-release-and-operations-en.md
- docs/bga/19-licenses-and-project-readiness-en.md

If the task involves tooling/build/frontend stack choices, also read:
- docs/bga/18-environment-and-tooling-en.md
- docs/bga/22-modern-stack-options-en.md
- docs/bga/98-studio-environment-notes-en.md

If the task involves player help/tutorial/rules content, also read:
- docs/bga/21-player-facing-content-en.md

If the task involves bots or testing bots, also read:
- docs/bga/23-bots-and-ai-en.md

---

## Relationship to official documentation

These notes are support documents.
They do not replace official BGA Studio documentation.

Recommended approach when details are unclear:

1. check these notes first
2. identify whether the issue is server, client, workflow, release, common-topic, tooling, licensing, pitfalls, player-content, stack, or bot related
3. check the relevant official BGA Studio docs
4. compare with sample implementations
5. then decide implementation details

Because current BGA documentation contains both legacy and modern material, always check which framework generation a page is describing before applying it directly.

---

## Relationship between the old and new docs

The `01-03` docs are still useful as compact conceptual summaries.

The `10-17` docs are the main structured reference set.

The `18-23` and `98` docs extend that set with more practical and project-planning-oriented coverage.

A practical rule is:

- use `01-03` for quick conceptual grounding
- use `10-17` for implementation/debugging/workflow/release core guidance
- use `18-23` and `98` for tooling, readiness, pitfalls, player support, stack choice, and advanced planning

---

## MOSAIC-specific intention

These docs were prepared in advance of a possible BGA implementation of MOSAIC.

Current expected direction:

- use BGA for online human-vs-human play
- keep the implementation faithful to the physical game
- use explicit states for turn flow and automatic resolution
- keep UI simple, visible, and BGA-compatible
- treat the existing standalone web app as reference material, not as architecture to copy directly
- prefer modern BGA framework guidance for new implementation decisions, while still understanding legacy material when needed
- keep licensing/publisher alignment visible as a real project constraint
- keep replay/mobile/compatibility in mind relatively early

---

## Possible future additions

Possible future additions include:

- a refreshed `99-mosaic-notes-ja.md`
- a refreshed `99-mosaic-notes-en.md`
- implementation checklists tied to actual MOSAIC milestones
- Codex prompt presets for:
  - server-side tasks
  - client-side tasks
  - debugging tasks
  - release/review tasks
  - tooling/setup tasks
  - player-help/tutorial tasks

These would help connect the general BGA notes more directly to the actual MOSAIC implementation project.