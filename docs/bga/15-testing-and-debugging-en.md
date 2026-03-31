# Testing and Debugging Reference

## Purpose

This document is a Codex-friendly reference for **testing and debugging** in Board Game Arena (BGA) Studio.

It focuses on how to verify game behavior during development, how to debug common failures, which Studio tools matter most, and how to organize debugging work without fighting the platform.

This is not a verbatim copy of the BGA Wiki. It is a structured working reference for implementation and troubleshooting.

---

## Scope

This document covers:

- the practical role of testing during BGA development
- local and Studio-side debugging approaches
- `debug_...` helper methods
- debugging `setupNewGame`
- Studio logs
- production error access
- common stuck states and typical causes
- the role of page refresh and reconstruction
- how Codex should approach verification work in BGA

It is the second document in the “workflow / operations” section.

---

## Important note about testing in BGA

BGA testing is not only about isolated logic correctness.

Because BGA games are online, stateful, and notification-driven, verification must include:

- server-side rule correctness
- client-side rendering correctness
- refresh/reconnect safety
- notification flow correctness
- multi-player and multi-account behavior
- Studio-specific operational checks

The Studio documentation explicitly groups Practical debugging, Testing by developer, Studio logs, and Troubleshooting together under the Studio user guide/tooling area. :contentReference[oaicite:0]{index=0}

---

## 1. Big-picture testing model

A practical BGA testing model has several layers:

1. isolated logic checks
2. Studio table testing
3. multi-account / multi-perspective testing
4. refresh / reconstruction testing
5. replay-safe notification testing
6. targeted troubleshooting when things get stuck

This layered view matches the way current BGA documentation separates formal developer testing, debugging advice, logging, and troubleshooting resources. :contentReference[oaicite:1]{index=1}

---

## 2. Testing by developer

The Studio user-guide area explicitly includes a dedicated page called **Testing by developer**. :contentReference[oaicite:2]{index=2}

A key modern point from that page is that BGA projects can include proper PHP-side tests. The page shows examples using PHPUnit-style test classes and local test structure such as `tests/BoardManagerTest.php`, stubs, and autoload setup for game classes. This is a strong signal that isolated local testing is now a real part of the supported workflow, especially for complex rule logic. :contentReference[oaicite:3]{index=3}

### Practical interpretation

Use local tests when you want to verify logic such as:

- legal move generation
- board evaluation
- scoring logic
- turn-resolution helpers
- state-independent utility logic

These are often easier to validate outside the full Studio runtime.

### Codex guidance

If a rule can be expressed as deterministic pure or mostly-pure logic, prefer testing it locally as a class/helper instead of only through manual table clicking.

---

## 3. Testing in Studio tables

Local tests are useful, but they are not enough.

BGA development also requires real Studio-side table testing, because the full runtime includes:

- server state machine behavior
- notifications
- client rendering
- player roles/perspectives
- multi-account timing
- refresh/reconnect behavior

The Studio workflow pages make clear that real development involves launching tables, switching accounts, refreshing, and iterating through the full online flow. :contentReference[oaicite:4]{index=4}

### Practical rule

A feature should not be considered “tested” in BGA until:

- the logic works
- the table flow works
- the client updates correctly
- refresh still reconstructs correctly
- at least the relevant player perspectives have been checked

---

## 4. Debugging approaches in practice

The Practical debugging page presents several practical techniques, including direct output like `var_dump(...)` with a forced stop, local debugging with stubs, and Studio-specific helper workflows. It also explicitly suggests local PHP debugging with stubbed external calls for complex logic. :contentReference[oaicite:5]{index=5}

### Practical interpretation

There are three main debugging modes:

1. **local logic debugging**
   - best for algorithmic or utility logic

2. **Studio runtime debugging**
   - best for state machine, notifications, multi-player flow, and rendering issues

3. **log-driven investigation**
   - best when the game fails in a way that prevents normal interaction

### Codex guidance

Choose the debugging mode that matches the bug:

- wrong move generation -> local logic test
- state transition bug -> Studio runtime + logs
- refresh mismatch -> Studio runtime + refresh checks
- launch failure / blank page -> troubleshooting + logs first

---

## 5. `debug_...` helper methods

One of the most useful techniques in BGA Studio debugging is the `debug_...` method convention.

The Practical debugging page explains that methods prefixed with `debug_` appear in the Studio debug menu, and BGA detects both parameterless and parameterized versions. It also shows examples such as `debug_initMyTables()` and `debug_goToState(...)`. :contentReference[oaicite:6]{index=6}

### Why these matter

They let you:

- jump to a later state
- reset or rebuild specific data
- simulate a situation quickly
- inspect or manipulate game state intentionally
- debug setup or edge cases without replaying the whole game manually

### Good uses

Examples of good debug helpers:

- reset board to a known scenario
- jump to a target state
- seed test resources
- force a specific turn/player configuration
- set up edge cases for scoring/endgame
- temporarily rebuild data after schema or setup changes

### Codex guidance

For complex implementations, debug helpers are often worth planning intentionally rather than adding only after something breaks.

---

## 6. Debugging `setupNewGame`

The Practical debugging page gives especially important advice for `setupNewGame`.

It says tracing methods do not work there in the normal way, and recommends keeping `setupNewGame` close to the template while moving custom initialization into a separate helper like `initMyTables()`. It then suggests calling that helper from a `debug_...` method during debugging, possibly after clearing tables, until it works correctly. It also notes that this setup phase cannot send notifications or query active/current player in the normal way, and suggests using `loadPlayersBasicInfos()` when player data is needed. :contentReference[oaicite:7]{index=7}

### Practical interpretation

This is one of the most important debugging patterns in BGA:

- keep `setupNewGame` thin
- move custom initialization into a separate method
- debug that method outside normal table creation if necessary
- only reintegrate after it is stable

### Codex guidance

When initialization is complex, structure it from the start so it can be debugged independently.

---

## 7. Logs in Studio

The **Studio logs** page explains how to inspect request/response logs, SQL traces, custom traces, unexpected exceptions, and production-side errors. It shows that request responses appear as `[notice]`, SQL requests are logged, and custom trace helpers such as `$this->trace(...)` and `$this->dump(...)` can be used. It also explains that unexpected exception logs include full stack traces. :contentReference[oaicite:8]{index=8}

### Practical interpretation

Studio logs are essential when:

- the UI does not tell you enough
- the move appears to go through but nothing updates
- a request returns but the next step fails
- SQL/data problems are suspected
- an exception occurs before the client shows a meaningful message

### Good workflow

Use logs to answer questions like:

- Did the request actually complete?
- Was there an exception?
- Did the expected SQL happen?
- Did my debug trace line run?
- Did the server return normally before the client got stuck?

---

## 8. Production errors and Sentry-style reporting

The Studio logs page also explains how to access recent production errors from the game page and describes the newer issue-reporting flow based on Sentry-like concepts, including frontend/backend aggregation and issue grouping. :contentReference[oaicite:9]{index=9}

### Practical interpretation

This matters later in the lifecycle, but it is still worth understanding early:

- not all important bugs happen in local Studio dev flow
- frontend and backend issues can both be tracked
- production-side visibility matters once broader testing begins

### Codex guidance

When discussing debugging strategy for later-stage projects, include production observability as part of the plan, not just local logs.

---

## 9. Troubleshooting common failure modes

The **Troubleshooting** page is extremely useful because it maps symptoms to likely causes.

Some especially important examples:

- **Blank page** can come from syntax errors in `view.php`, view class naming mismatch, or `getGameName()` mismatch. :contentReference[oaicite:10]{index=10}
- **“Ooooops, this page does not exists :/”** can mean the action PHP file is missing or misnamed. :contentReference[oaicite:11]{index=11}
- **HTTP 500 after table creation** can mean `getAllDatas()` or related loading failed, for example due to PHP type errors, and can also be triggered by legacy `gameoptions.inc.php` misuse. :contentReference[oaicite:12]{index=12}
- **“Move recorded, waiting for update ...” forever** usually means the server accepted the move but did not send the expected notification, and the doc recommends adding `notify->all` or `notify->player` accordingly. :contentReference[oaicite:13]{index=13}
- **“Sending move to server...” then reset / no completion** may indicate infinite loops or server timeout, and the page recommends more logging to trace where execution hangs. :contentReference[oaicite:14]{index=14}
- **“Ajaxcall error: empty answer”** can come from a missing `self::ajaxResponse();` in legacy action handling or parameter issues. :contentReference[oaicite:15]{index=15}

### Practical interpretation

These symptoms are common enough that they should be part of the standard BGA debugging vocabulary.

---

## 10. Refresh and reconstruction testing

The current BGA Studio Guidelines explicitly say:

- a page refresh must restore the interface to a stable state
- after refresh, the game must return to the exact same state with no missing/corrupted information
- temporary UI indicators should be restored
- the server is the source of truth
- client-only memory must not be relied on for critical state :contentReference[oaicite:16]{index=16}

### Practical interpretation

This means refresh testing is not optional polish. It is a core correctness test.

Every significant feature should eventually be checked with:

- refresh during the active player’s turn
- refresh during an intermediate UI state
- refresh after a move but before the next user action
- refresh from another player’s perspective if relevant

### Codex guidance

Any feature that only works “if you never refresh” is not finished in BGA terms.

---

## 11. Testing notifications, not just actions

Troubleshooting and replay-related documentation together imply an important testing principle:

- the request completing is not enough
- the correct notifications must also fire
- the client must update from those notifications

The troubleshooting page makes this very concrete with the “Move recorded, waiting for update ...” case, where the move request returned normally but the client remained stuck waiting for notifications. :contentReference[oaicite:17]{index=17}

### Practical interpretation

When testing a move, verify all three layers:

1. server accepted the move
2. server emitted the correct notifications
3. client reacted correctly to them

---

## 12. Debugging with custom traces

Studio logs document custom tracing helpers such as:

- `$this->trace("...")`
- `$this->dump("label", $variable)` :contentReference[oaicite:18]{index=18}

The same page also notes that temporary warning/error tracing can be added with `self::warn()` in the error log path, but warns not to leave temporary tracing in place unnecessarily. :contentReference[oaicite:19]{index=19}

### Practical guidance

Use custom traces when you need to know:

- whether a path executed
- which state transition path happened
- what values were seen at a critical point
- whether loops or conditions are behaving as expected

### Codex guidance

Prefer trace points at meaningful domain transitions rather than spamming low-value logging everywhere.

---

## 13. Local debugging outside Studio

The Practical debugging page explicitly recommends local PHP debugging with stubbed external calls for complex logic, and points to cookbook-style examples for creating a test class to run PHP locally. :contentReference[oaicite:20]{index=20}

### Practical interpretation

This is especially valuable for:

- board analysis
- move-generation code
- scoring algorithms
- chain resolution
- AI/bot evaluation logic if present

### Codex guidance

When logic is complex and mostly independent from Studio runtime, move it into testable helper classes and verify it locally first.

---

## 14. Readability and maintainability affect debugging

The Guidelines emphasize that code should be easy to read and understand, and that everything in code should be in English so another developer can continue the project. They also require refresh stability and document expectations around generated code and modern JS/CSS usage. :contentReference[oaicite:21]{index=21}

### Practical interpretation

Good debugging depends heavily on maintainability:

- clear naming shortens investigation time
- separated responsibilities reduce false leads
- stable refresh/rebuild design makes bugs easier to isolate
- readable generated-source relationships make tooling easier to trust

### Codex guidance

Do not treat debugability as something added later. Structure affects how easy bugs are to find.

---

## 15. Recommended testing order for a feature

A good default order for testing one new feature is:

1. verify local logic if possible
2. run in Studio with one dev account
3. run in Studio with multiple relevant accounts/perspectives
4. inspect logs if anything is ambiguous
5. test refresh/reconstruction
6. test edge cases via `debug_...` helpers if needed
7. only then consider the feature stable

This sequence is a practical synthesis of Testing by developer, Practical debugging, Studio logs, Troubleshooting, and current Guidelines. :contentReference[oaicite:22]{index=22}

---

## 16. Codex testing and debugging guidance

When Codex supports BGA testing/debugging work, it should follow these principles:

### 16.1 Separate logic bugs from integration bugs
Use local tests for logic; use Studio tables for integrated online behavior. :contentReference[oaicite:23]{index=23}

### 16.2 Plan debug helpers intentionally
`debug_...` methods are first-class productivity tools, not hacks. :contentReference[oaicite:24]{index=24}

### 16.3 Keep `setupNewGame` debuggable
Move complex initialization into separate helpers. :contentReference[oaicite:25]{index=25}

### 16.4 Inspect logs early when symptoms are unclear
Studio logs and unexpected exception traces often resolve ambiguity much faster than guessing. :contentReference[oaicite:26]{index=26}

### 16.5 Test refresh as a correctness requirement
Do not defer refresh/rebuild testing until late polish. :contentReference[oaicite:27]{index=27}

### 16.6 Treat notifications as part of the feature
A move is not correct unless the notification/update path is correct too. :contentReference[oaicite:28]{index=28}

### 16.7 Use troubleshooting vocabulary
Recognize common symptoms like blank page, HTTP 500, waiting-for-update forever, and empty answer as standard BGA debugging patterns. :contentReference[oaicite:29]{index=29}

---

## 17. MOSAIC-specific interpretation notes

For a MOSAIC adaptation on BGA, testing and debugging should likely emphasize:

- legal move generation and structure resolution as locally testable logic
- notification-driven board updates as a first-class integration concern
- refresh-safe reconstruction of the full board state
- visual debugging helpers for edge-case board setups
- multi-account testing for turn/perspective correctness

Because MOSAIC is spatial and state-rich, isolated rule tests and Studio integration tests will both matter significantly.

This MOSAIC section is an implementation inference based on current BGA Studio documentation, not a direct statement from BGA docs.

---

## 18. Suggested next reading order

After this testing/debugging reference, the most natural next docs are:

1. `16-release-and-operations-en.md`
2. `17-common-topics-en.md`

---

## 19. Quick checklist for Codex before claiming something is “tested”

Before saying a BGA feature is sufficiently tested, confirm:

- Has the core logic been checked in isolation if possible?
- Has the feature been exercised in a real Studio table?
- Has the relevant other player perspective been checked?
- Have logs been inspected if behavior was ambiguous?
- Does refresh reconstruct the exact same state correctly?
- Do the expected notifications fire?
- Have likely edge cases been exercised?
- Are any temporary debug traces/helpers still intentionally present?

If any answer is unclear, the feature should still be considered under verification.

---

## References

Primary BGA pages used for this summary:

- Studio overview
- Testing by developer
- Practical debugging
- Studio logs
- Troubleshooting
- BGA Studio Guidelines

See the official BGA documentation for exact API details and up-to-date examples.