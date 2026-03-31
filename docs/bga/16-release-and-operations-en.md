# Release and Operations Reference

## Purpose

This document is a Codex-friendly reference for **release, deployment, and post-release operations** in Board Game Arena (BGA) Studio.

It focuses on what changes as a project moves from development toward Alpha, Beta, and Gold, what must be checked before requesting promotion, how production updates are shipped, and what kinds of changes require extra care once real players are already using the game.

This is not a verbatim copy of the BGA Wiki. It is a structured working reference for implementation planning and live-operations decisions.

---

## Scope

This document covers:

- lifecycle stages relevant to release
- pre-release checklist interpretation
- requesting Alpha and Beta
- shipping production updates
- post-release bug handling
- risky changes in live games
- options/statistics/schema updates after release
- version mismatch risks between backend and frontend
- communication with players after deployment
- how Codex should reason about live operations on BGA

It is the third document in the “workflow / operations” section.

---

## Important note about BGA release thinking

On BGA, “release” is not a single one-time event.

The official lifecycle distinguishes at least these stages:

- Pre-alpha
- Alpha
- Public beta
- Gold

and the requirements and risks change significantly between them. Alpha is a review-heavy phase, Public beta opens the game to all players, and Gold is the stable official-release stage coordinated with BGA and the publisher. :contentReference[oaicite:0]{index=0}

This means release planning on BGA should be treated as an ongoing operational discipline, not just a one-click deployment step. :contentReference[oaicite:1]{index=1}

---

## 1. Lifecycle stages that matter for release

The lifecycle page describes a practical progression:

- **Initial**: choose or join a project
- **Assigned**: begin development
- **Pre-alpha**: active development
- **Alpha**: BGA review, publisher/designer review, and alpha-tester approvals
- **Public beta**: all players can play
- **Gold**: stable official-release state, with launch coordination and announcement on BGA news

The page also notes that Beta typically requires publisher approval and enough reviewer approvals, with 10+ approvals recommended, though strong reception and low issue volume may allow discretion. Gold additionally requires a publisher email request for official release. :contentReference[oaicite:2]{index=2}

### Practical interpretation

Release decisions should always be tied to lifecycle stage.

- In **Pre-alpha**, the main question is whether the game is becoming review-ready.
- In **Alpha**, the focus shifts to feedback, approvals, and fixing review issues.
- In **Public beta**, live-player bug response becomes part of normal work.
- In **Gold**, stability and careful change management matter more than feature experimentation. :contentReference[oaicite:3]{index=3}

---

## 2. What “ready for Alpha” really means

The Pre-release checklist explicitly says that if you think your game is ready to be reviewed by BGA admins and/or the publisher for Alpha, you should consult the checklist first. The first hard gate is licensing: BGA must have a license for the game before the project can move to production, even to Alpha. :contentReference[oaicite:4]{index=4}

### Practical interpretation

“Ready for Alpha” does **not** simply mean:

- the game mostly runs
- or the main rules are implemented

It means the project is mature enough in licensing, metadata, visuals, server/client behavior, UI, and testing that review can start without wasting everyone’s time. :contentReference[oaicite:5]{index=5}

---

## 3. Pre-release checklist: key categories

The current Pre-release checklist organizes Dev -> Alpha readiness into several major areas:

- License
- Metadata and graphics
- Server side
- Client side
- User Interface
- Special testing
- Cleanup
- Static analysis
- Final Alpha request steps

This is the most useful official “review readiness” structure for release preparation. :contentReference[oaicite:6]{index=6}

### Practical interpretation

A good internal release checklist should mirror those same categories rather than only tracking “bugs remaining”.

---

## 4. Metadata and graphics before Alpha

The checklist requires that:

- `gameinfos.inc.php` is correct and up to date
- box graphics and publisher icon are correct
- requested metadata images are added
- unused images are removed
- repeated art such as cards is sprite-compressed where appropriate
- each image should stay under 4 MB
- total image size should stay under 10 MB unless there is a justified reason
- extra fonts must be freeware and accompanied by license text

It also warns that database schema should be sufficient for the complete game and ideally future expansions, because changing schema later is much harder. :contentReference[oaicite:7]{index=7}

### Practical interpretation

Before Alpha, release readiness includes project hygiene and asset discipline, not just code correctness. Overgrown assets, stale files, or weak metadata are review issues, not cosmetic afterthoughts. :contentReference[oaicite:8]{index=8}

---

## 5. Server-side release readiness

The Pre-release checklist calls out several server-side requirements before Alpha:

- give extra time to players when giving their turn
- implement `getGameProgression()`
- implement `zombieTurn()`
- define meaningful statistics
- provide meaningful notification messages
- implement tie-breaking using aux score and update metadata accordingly
- avoid programmatic transaction management or schema-changing queries during normal operations
- ensure the schema is robust enough for the full game and likely extensions

These items show that BGA expects production-readiness in online play handling, not just rule execution. :contentReference[oaicite:9]{index=9}

### Practical interpretation

For release purposes, server readiness includes:

- timer/turn fairness
- abandoned-player handling
- stable statistics
- safe DB behavior
- complete end-of-game ordering
- understandable game logs/messages

---

## 6. Client-side and UI release readiness

The checklist also imposes client/UI expectations:

- use `ajaxcall` / `bgaPerformAction` only for real player actions, not programmatic calls, to avoid race conditions, deadlocks, replay issues, and tutorial breakage
- review the BGA UI Guidelines
- ensure English messages use proper punctuation, capitalization, present tense in notifications, and gender neutrality
- center partially filled horizontal zones
- provide tooltips for non-self-explanatory graphic elements
- make strings ready for translation
- prefix CSS classes to avoid namespace conflicts

These are release criteria, not optional polish. :contentReference[oaicite:10]{index=10}

### Practical interpretation

A game can be “functionally correct” and still be **not ready** for Alpha if its UI/UX and localization hygiene are not in line with BGA expectations. :contentReference[oaicite:11]{index=11}

---

## 7. Special testing before Alpha

The checklist includes several specific tests before requesting Alpha:

- test with minified JS and CSS
- test as a spectator and ensure only public information is visible
- test in-game replay from the last move
- test full replay from game start to end
- test at least in Chrome and Firefox, with Edge and Safari strongly recommended
- test on mobile devices or at least mobile emulation
- test realtime mode
- test 3D mode if relevant
- check against waiting-screen failures

This makes it clear that release readiness depends on testing breadth, not only happy-path desktop play. :contentReference[oaicite:12]{index=12}

### Practical interpretation

Before Alpha, you should assume that spectator mode, replay, minified assets, realtime timing, and mobile behavior are part of core release quality. :contentReference[oaicite:13]{index=13}

---

## 8. Cleanup and static analysis before promotion

The checklist also requires cleanup before Alpha:

- remove unnecessary `console.log` and JS tracing
- remove unnecessary PHP debug logging
- ensure copyright headers use the correct name
- remove unnecessary files from the main folder
- remove unused graphics

It also mentions a **Check project** static-analysis path from the control panel. :contentReference[oaicite:14]{index=14}

### Practical interpretation

Release prep is partly a code-cleanliness exercise. Debug scaffolding, asset leftovers, and folder clutter are treated as real pre-release problems. :contentReference[oaicite:15]{index=15}

---

## 9. Requesting Alpha

The Pre-release checklist says that once ready, you should:

- ensure the project name matches the formal game name if possible
- create a build from the Manage Game page
- verify the build succeeded and appears in “Versions available for production”
- click **Request ALPHA status**
- optionally request **private Alpha** if you want to invite people manually rather than expose it immediately to the wider reviewer community

It also notes that the first Alpha deploy is performed by admins, not by the developer directly. :contentReference[oaicite:16]{index=16}

### Practical interpretation

Alpha is not just “deploying your dev code”. It is a formal review request plus a platform-side process gate. :contentReference[oaicite:17]{index=17}

---

## 10. Requesting Beta

The lifecycle and pre-release pages together indicate that Beta typically requires:

- publisher approval, if the game is not public domain
- enough reviewer approvals, with 10+ recommended
- no significant unresolved issues
- then a **Request BETA status** action on the latest build

This is the practical gate from reviewer/tester-oriented Alpha into broader player exposure. :contentReference[oaicite:18]{index=18}

### Practical interpretation

A good Beta request is less about “we want more visibility” and more about “the game is stable enough that broad exposure is appropriate”. :contentReference[oaicite:19]{index=19}

---

## 11. Gold and official release

The lifecycle page says Gold is the stage where the game is stable on BGA, and the publisher must send an email to request official release. BGA then works with the team to choose a launch date and announces the game in BGA news. Even after Gold, the documentation says you can still modify and optimize the game following the post-release process. :contentReference[oaicite:20]{index=20}

### Practical interpretation

Gold does **not** mean the game becomes immutable.  
It means changes must now be treated as live-operations changes against a stable public product. :contentReference[oaicite:21]{index=21}

---

## 12. Post-release bug handling

The Post-release page opens with a simple message: once your game is on BGA, bugs and optimizations will still happen, and you are still allowed to modify the game. It directs developers to watch the BGA bugs page, especially in the days just after publication and from time to time thereafter. :contentReference[oaicite:22]{index=22}

### Practical interpretation

Post-release work is normal, expected, and ongoing.

The release mindset should therefore include:

- watching bug reports
- preparing safe hotfixes
- communicating changes
- being careful about changes that can affect ongoing games :contentReference[oaicite:23]{index=23}

---

## 13. How to ship a post-release update

The Post-release page describes the normal production update flow from the Control Panel:

- enter release notes in **Build a new release version**
- click **Commit & build a new version now**
- verify the build completed without errors
- deploy the new version to production
- verify deploy success
- check that the online version changed
- optionally post an update announcement on the game’s group page

It also mentions two protective tools for popular games:

- disable / lock table creation for the new deploy
- force players to refresh after the new deploy :contentReference[oaicite:24]{index=24}

### Practical interpretation

A production release on BGA is a **build + deploy + verification + communication** process, not just a code push. :contentReference[oaicite:25]{index=25}

---

## 14. Live-game safety: changes that can break games in progress

The Post-release page warns that everything can technically be modified after release, but some changes require special attention because they can break ongoing games. The listed examples include:

- database schema changes
- new globals or game options accessed during the game
- changing IDs of existing game states
- changing the flow/order of game states

The page recommends avoiding such changes where possible, grouping them if unavoidable, and informing BGA explicitly so they can block the game temporarily if needed. :contentReference[oaicite:26]{index=26}

### Practical interpretation

Any live change should be evaluated with one core question:

**“Is this safe for a game already in progress?”**

That question should become part of every release review once the game has real players. :contentReference[oaicite:27]{index=27}

---

## 15. Updating game options after release

The Post-release page warns that if you add options, BGA may need the arena-mode value updated. It also warns that removing an option or changing an option ID can break arena configuration and prevent new arena game creation, and explicitly says not to change option IDs once the game is in production. :contentReference[oaicite:28]{index=28}

### Practical interpretation

Option IDs are effectively production API contracts.  
Treat them as stable identifiers once the game is live. :contentReference[oaicite:29]{index=29}

---

## 16. Updating statistics after release

The same page warns to be careful with statistics:

- adding a new statistic means it may not be historically correct for ongoing games
- updating a statistic should preserve the same ID rather than removing/recreating it
- removing statistics from a published game loses historical data

This matches the broader “stable identifiers” mindset for live games. :contentReference[oaicite:30]{index=30}

### Practical interpretation

Statistics should be versioned conservatively.  
Do not casually rename/recreate them once players have historical records attached. :contentReference[oaicite:31]{index=31}

---

## 17. Updating database schema after release

The Post-release page gives especially strong warnings about `dbmodel.sql` changes once the game is open to everyone from Beta onward:

- inform BGA before releasing the schema change
- mirror the change in `upgradeTableDb($from_version)`
- use `DBPREFIX_` and `applyDbUpgradeToAllDB(...)`
- test the upgrade path on Studio by reverting to the production revision, launching a game, then returning to HEAD and simulating the production version in the `global` table
- be extra careful if undo support can re-trigger `upgradeTableDb()`

The page repeatedly stresses that DB changes are risky and should be avoided if possible. :contentReference[oaicite:32]{index=32}

### Practical interpretation

Schema changes after public release are a **migration project**, not a routine patch.  
They need explicit planning, rollback thinking, and often coordination with BGA. :contentReference[oaicite:33]{index=33}

---

## 18. Updating translatable strings after release

The Post-release page warns that when you modify a string marked for translation, the current community translations for that string are lost. It recommends first asking:

- is this only an English spelling mistake?
- has the meaning changed?
- is there already a similar existing string that can be reused?

This is a strong argument for careful string discipline after release. :contentReference[oaicite:34]{index=34}

### Practical interpretation

Treat player-visible English strings as semi-stable assets after release, not casual wording you can rewrite freely every patch. :contentReference[oaicite:35]{index=35}

---

## 19. Communicating with the community

The Post-release page explicitly encourages posting updates in the player group/newsfeed when you fix bugs or add features. It frames this as a normal and welcome part of taking care of the game’s player community. :contentReference[oaicite:36]{index=36}

### Practical interpretation

Operational maturity on BGA includes not only safe deployment but also player-facing communication.  
A good update is both technically safe and socially visible. :contentReference[oaicite:37]{index=37}

---

## 20. Major changes after release

The Post-release page says that major changes such as:

- introducing a new expansion
- major code rewriting/refactoring

should be reported, and BGA may move the game back from Gold to Public beta to encourage bug reporting and, potentially, announce the update. :contentReference[oaicite:38]{index=38}

### Practical interpretation

Large updates should be treated like mini-releases, not quiet maintenance patches. :contentReference[oaicite:39]{index=39}

---

## 21. Avoiding frontend/backend version mismatches

One of the most important operational notes in the Post-release page is that PHP backend code takes effect immediately after deployment, but JS/HTML/CSS frontend code does not take effect for current players until they refresh. The page warns this can create hard-to-reproduce bugs where old client code talks to new server code, and recommends implementing a “force players to refresh after new deploy” strategy. :contentReference[oaicite:40]{index=40}

### Practical interpretation

This is a core live-ops risk on BGA.

A deployment can be “successful” and still create broken live sessions if version mismatches are not managed. :contentReference[oaicite:41]{index=41}

---

## 22. Recommended release/operations mindset for Codex

When Codex supports BGA release and operations work, it should follow these principles:

### 22.1 Treat lifecycle stage as part of the deployment context
Alpha, Beta, and Gold are different operational environments, not just labels. :contentReference[oaicite:42]{index=42}

### 22.2 Use the official pre-release categories
Release readiness should be checked across licensing, metadata, assets, server behavior, client behavior, UI, testing, cleanup, and static analysis. :contentReference[oaicite:43]{index=43}

### 22.3 Evaluate every post-release change for live-game safety
Ask explicitly whether the change is safe for games already in progress. :contentReference[oaicite:44]{index=44}

### 22.4 Treat IDs as stable production contracts
This especially applies to game options, game states, and statistics. :contentReference[oaicite:45]{index=45}

### 22.5 Treat schema changes as migrations
They require planning, testing, and often prior coordination. :contentReference[oaicite:46]{index=46}

### 22.6 Plan for frontend/backend mismatch risk
Safe deployment on BGA includes refresh/version-mismatch strategy. :contentReference[oaicite:47]{index=47}

### 22.7 Communicate updates
Bug fixes and features should often be announced to players, not only deployed silently. :contentReference[oaicite:48]{index=48}

---

## 23. MOSAIC-specific interpretation notes

For a MOSAIC adaptation on BGA, release and operations likely mean:

- licensing/publisher alignment should remain a top gating condition before Alpha
- visual/UI quality will matter disproportionately in review readiness
- replay, spectator mode, and refresh safety should be treated as release criteria, not polish
- board/state structure changes after Beta should be treated very cautiously because they may affect live games
- if the game receives major future feature additions, they may need to be treated like a renewed beta-style stabilization phase

This MOSAIC section is an implementation inference based on current BGA Studio documentation, not a direct statement from BGA docs.

---

## 24. Suggested next reading order

After this release/operations reference, the most natural next doc is:

1. `17-common-topics-en.md`

---

## 25. Quick checklist for Codex before proposing a live release

Before proposing an Alpha/Beta/published-game change, confirm:

- What lifecycle stage is the project in?
- Is licensing/publisher status sufficient for the requested promotion?
- Has the relevant part of the pre-release checklist been satisfied?
- Is this change safe for games already in progress?
- Does it affect option IDs, state IDs, or statistic IDs?
- Does it require a DB migration?
- Is there a plan for frontend/backend version mismatch?
- Does the release need player/community communication?

If any answer is unclear, the release plan is not complete yet.

---

## References

Primary BGA pages used for this summary:

- BGA game Lifecycle
- Pre-release checklist
- Post-release phase

See the official BGA documentation for exact API details and up-to-date examples.