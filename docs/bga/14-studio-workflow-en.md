# Studio Workflow Reference

## Purpose

This document is a Codex-friendly reference for the **overall BGA Studio development workflow**.

It is not focused on individual APIs. Instead, it explains the practical flow of developing a game on Board Game Arena from initial setup through implementation, iteration, review readiness, and platform-specific workflow decisions.

This is not a verbatim copy of the BGA Wiki. It is a structured working reference for implementation planning and project operation.

---

## Scope

This document covers the practical BGA Studio workflow, mainly:

- getting started in Studio
- creating and launching a project
- recommended learning path
- moving from tutorial work to a real game
- modern vs legacy framework expectations
- practical implementation order
- lifecycle awareness
- commit / backup habits
- how Codex should interpret BGA’s development flow

It is the first document in the “workflow / operations” section.

---

## Important note about current framework direction

The current BGA documentation shows a significant modernization compared with older tutorials and PDFs.

In particular:

- the modern framework uses newer patterns such as `Game.php`, `Game.js`, JSON config files, and attribute-based action declarations
- the complete walkthrough explicitly says it covers the **modern framework**
- older materials may still reference `states.inc.php`, `material.inc.php`, `gameoptions.inc.php`, `stats.inc.php`, heavy Dojo usage, `.tpl`, and `.view.php`
- the current guidelines now say `.tpl` should contain only a single div or be deleted, and `.view.php` should not be used anymore
- the walkthrough says HTML is now generated from JavaScript / TypeScript in the modern framework

This means BGA Studio documentation currently contains both legacy knowledge and modern direction, and Codex must distinguish them carefully. :contentReference[oaicite:0]{index=0}

---

## 1. Big-picture workflow

A practical BGA Studio development flow looks like this:

1. join / access Studio
2. create a tutorial project first
3. set up local development + file sync
4. learn the framework through tutorial / walkthrough
5. choose a real licensed or public-domain game
6. create the actual project
7. build the interface skeleton first
8. implement core server/client rule flow
9. iterate with testing and debugging
10. prepare for review using the lifecycle and pre-release expectations
11. move through alpha -> beta -> gold as the game matures

This sequence reflects the structure of the current Studio documentation and lifecycle guidance. :contentReference[oaicite:1]{index=1}

---

## 2. First steps in Studio

The official “First steps with BGA Studio” page explains the basic starting workflow:

- log in to the Studio site with a developer account
- open Control Panel -> Manage Games
- create a new project there
- use the SFTP credentials from the Studio email for file sync / editing
- launch the game from Studio and test changes by editing the provided skeleton

The same page also recommends using **Express start** for normal multiplayer development and notes that solo mode is a special case where “Start Game” is preferable. It also explicitly recommends maintaining your own external version control such as a local git repo or GitHub, because Studio commit alone is not enough as a full development workflow. :contentReference[oaicite:2]{index=2}

### Practical Codex interpretation

For project docs and planning:

- assume Studio access and SFTP setup are part of the environment
- assume local git should exist even if Studio commit exists
- treat Studio launch / Express start as part of normal iteration, not as a final-stage task

---

## 3. Recommended learning path before a real game

The “Complete Walkthrough” page is very explicit:

Before building a real game, you should:

- read the Studio/framework overview
- know at least somewhat the languages used by BGA
- set up the development environment
- complete at least one tutorial project first

It explicitly says not to start a real game until after completing at least one tutorial. :contentReference[oaicite:3]{index=3}

### Practical interpretation

For Codex and project planning, this means:

- tutorial work is not optional “extra reading”
- it is the recommended path to understand the platform conventions before serious implementation

This matters because BGA has many platform-specific patterns that differ from standalone web app development.

---

## 4. Choosing the real game project

The complete walkthrough also says that for a first real game, the game should come from:

- Available Licenses
- or Public Domain

It further warns not to start a project unless the game is actually licensable / publishable on BGA, and recommends checking the list of existing projects first to avoid duplication. :contentReference[oaicite:4]{index=4}

### Practical interpretation

For MOSAIC or any other target game, this reinforces an early workflow checkpoint:

- do not over-invest in Studio implementation before license / permission status is clear
- check project uniqueness and platform viability early

This is especially relevant when working with publisher/designer coordination.

---

## 5. Modern framework direction vs legacy materials

The current walkthrough is one of the clearest signals of framework direction.

It says the modern framework uses:

- PHP state classes
- TypeScript encouraged but not mandatory
- JSON config files
- attribute-based action declarations

and it explicitly labels older patterns such as:

- `states.inc.php`
- `material.inc.php`
- `gameoptions.inc.php`
- `stats.inc.php`
- heavy Dojo usage

as old patterns. :contentReference[oaicite:5]{index=5}

At the same time, parts of the wider documentation and file reference still mention legacy-style filenames and components, which means current BGA documentation is partly transitional. :contentReference[oaicite:6]{index=6}

### Codex guidance

When reading BGA docs:

- prefer current walkthrough/guidelines as the primary direction for new work
- recognize legacy pages as compatibility / interpretation material
- do not blindly combine old and new patterns without checking whether they belong to the same framework generation

---

## 6. Recommended implementation order

The modern walkthrough recommends starting with the **layout and graphics pieces** first, even before full rules are working.

It specifically suggests:

- create layout of main board, player areas, zones, and support areas
- create initial CSS/HTML snippets for pieces
- hook layout to player counts and colors
- decide what appears in player panels
- create static material definitions for relevant game elements

The rationale is partly practical and partly motivational: even when the game does not work yet, seeing the layout helps. :contentReference[oaicite:7]{index=7}

### Practical implementation order for Codex

A strong default order is:

1. environment + project setup
2. visible layout skeleton
3. player panels / responsive structure
4. static art / placeholders
5. server-side data structures
6. state flow
7. action validation
8. notifications
9. polish / replay / mobile / review readiness

This order aligns better with BGA’s platform nature than “pure backend first” development.

---

## 7. Studio launch and iteration loop

The first-steps page gives a very concrete loop:

- open the game from Studio
- create a training table
- use Express start
- edit the skeleton files
- refresh the browser to see the changes
- switch between dev player accounts
- stop the game and start again as needed

This makes it clear that BGA development is highly iterative and multi-account aware from the start. :contentReference[oaicite:8]{index=8}

### Practical interpretation

Codex should assume that “works for one local user” is not enough.  
Normal BGA development expects:

- multiple dev accounts
- role / turn perspective switching
- repeated table creation and refresh
- fast edit-test cycles

---

## 8. Version control and commit habits

The first-steps page says Studio commit exists and is useful, but also recommends using another version control system such as a local git repo or GitHub. :contentReference[oaicite:9]{index=9}

### Practical interpretation

For a serious project, use both layers:

- Studio commit for platform-side checkpoints
- local git for real development history, diff review, rollback, branching, and collaboration

### Codex guidance

Documentation and working habits should assume:

- local git is the real source-history tool
- Studio commit is a platform-side milestone/checkpoint
- commit comments should reflect meaningful development milestones

---

## 9. Lifecycle awareness

The BGA lifecycle page defines a broad progression:

- Initial
- Assigned
- Pre-alpha
- Alpha
- Public beta
- Gold

It also explains what typically happens during those phases, including BGA review, publisher/designer review, alpha testers, broader player access, and eventual official release. Public beta becomes available after approval and sufficient review/approvals, while Gold is the stable official-release stage. :contentReference[oaicite:10]{index=10}

### Practical interpretation

Lifecycle is not just status labeling.  
It changes who is involved and what matters:

- early phases focus on development
- alpha adds formal review and feedback loops
- beta adds real-world player exposure
- gold emphasizes stability and launch coordination

### Codex guidance

When planning work, always ask:

- Are we still exploring architecture?
- Are we preparing for review?
- Are we fixing real player-reported issues?
- Are we polishing for launch?

The correct next task depends heavily on the lifecycle stage.

---

## 10. Guidelines that affect workflow

The Studio Guidelines include several workflow-relevant expectations:

- code should be readable and understandable
- everything in code should be in English
- another developer should be able to continue the project if needed
- generated code is tolerated if both source and built files are provided
- built JS/CSS remains the deployed form
- JS template strings are preferred over `.tpl`
- `.tpl` should be minimal or removed
- `.view.php` should not be used anymore

These are not only style notes; they directly affect project structure and maintainability decisions. :contentReference[oaicite:11]{index=11}

### Practical Codex interpretation

Codex should favor:

- readable naming
- maintainable structure
- explicit generated-source relationships
- modern JS-rendered layout patterns
- English code/comments/identifiers where applicable

---

## 11. Workflow implications of compatibility and maintainability

The compatibility page says the main site aims for support across older browsers and recommends following the site’s browser targets, with Babel or equivalent tooling for backwards compatibility where needed. :contentReference[oaicite:12]{index=12}

### Practical interpretation

Workflow choices should not assume only the newest browser environment.

This affects:

- JS language features
- build tooling decisions
- CSS assumptions
- polyfill/transpile strategy
- mobile/browser testing expectations

For Codex, “clean modern code” must still be filtered through BGA compatibility needs.

---

## 12. Practical project structure mindset

Across First Steps, Complete Walkthrough, Guidelines, and Lifecycle, a consistent mindset emerges:

- start with the platform’s intended workflow
- learn from tutorial work first
- prefer modern framework patterns for new work
- build visible structure early
- keep code readable and transferable
- use Studio tools, but keep independent source control
- treat lifecycle transitions as real process gates

This is the most useful summary of the Studio workflow perspective. :contentReference[oaicite:13]{index=13}

---

## 13. Codex workflow guidance

When Codex is helping with a BGA adaptation, it should follow these workflow principles:

### 13.1 Respect framework generation
Check whether the target codebase is using the modern approach or legacy approach before proposing structure. :contentReference[oaicite:14]{index=14}

### 13.2 Treat Studio setup as part of the system
SFTP, Studio launch, Express start, and multi-account testing are not incidental details; they are part of normal BGA development. :contentReference[oaicite:15]{index=15}

### 13.3 Prefer staged implementation
Start with layout + skeleton, then authoritative rule flow, then testing/polish. :contentReference[oaicite:16]{index=16}

### 13.4 Assume lifecycle transitions matter
Advice that is good in pre-alpha may be different from advice that is good in alpha or beta. :contentReference[oaicite:17]{index=17}

### 13.5 Preserve maintainability
Readable English code, understandable structure, and clear file organization are platform expectations, not just personal preference. :contentReference[oaicite:18]{index=18}

### 13.6 Use real version control outside Studio
Do not rely on Studio commit alone for serious development practice. :contentReference[oaicite:19]{index=19}

---

## 14. MOSAIC-specific interpretation notes

For a MOSAIC adaptation on BGA, the workflow implications are likely:

- license/publisher alignment should be treated as an early gating condition
- early visible board layout work is worthwhile because the game is highly spatial
- modern-framework assumptions should be checked carefully before following older PDF material
- replay/mobile/compatibility should be considered relatively early because the game is visual
- lifecycle planning matters if the project moves toward real publisher/admin review

This MOSAIC section is an implementation inference based on current BGA Studio documentation, not a direct statement from BGA docs.

---

## 15. Suggested next reading order

After this workflow overview, the most natural next docs are:

1. `15-testing-and-debugging-en.md`
2. `16-release-and-operations-en.md`
3. `17-common-topics-en.md`

This sequence follows the natural progression from “how we work” to “how we verify” to “how we ship and operate”.

---

## 16. Quick checklist for Codex before proposing workflow decisions

Before proposing a BGA development step, confirm:

- Are we working in modern framework style or legacy style?
- Has at least one tutorial / framework-learning path been completed?
- Is Studio access / SFTP / local git workflow already in place?
- Is the target game actually license-ready / project-ready?
- Are we in layout/skeleton stage, rule stage, or review/polish stage?
- Are the proposed file patterns consistent with current guidelines?
- Does the plan make sense for the current lifecycle phase?
- Are compatibility and maintainability being considered early enough?

If any answer is unclear, check the current Studio documentation before locking in the workflow.

---

## References

Primary BGA pages used for this summary:

- First steps with BGA Studio
- Create a game in BGA Studio: Complete Walkthrough
- Tutorial reversi
- BGA game Lifecycle
- BGA Studio Guidelines
- Compatibility

See the official BGA documentation for exact API details and up-to-date examples.