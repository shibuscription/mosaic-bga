# Practical Tips and Pitfalls Reference

## Purpose

This document is a Codex-friendly reference for practical lessons, common mistakes, and easy-to-miss habits in BGA development.

It is intentionally shorter and more tactical than the framework docs.

---

## Scope

This document covers:

- practical lessons from Studio tips pages
- tutorial-related pitfalls
- replay/tutorial safety
- browser/devtools habits
- notification/data reconstruction mistakes
- common “I wish I knew this earlier” patterns

---

## 1. Why this document exists

BGA development has many “small truths” that are individually simple but collectively save a lot of time.

The Studio docs explicitly include pages like:

- `Tutorials checklist`
- `I wish I knew this when I started`
- `Tools and tips of BGA Studio`

That is a strong signal that these practical lessons are worth collecting separately.

---

## 2. Browser caches are a real source of confusion

If CSS/images/scripts do not seem updated, browser cache may be the reason.

A practical habit is to use hard refresh and, when necessary, disable cache temporarily in browser dev tools while debugging frontend issues.

---

## 3. Browser dev tools are core tools, not optional extras

The “I wish I knew this...” notes strongly reinforce that browser dev tools are central for:

- DOM inspection
- CSS inspection
- JS debugging
- trying small visual fixes live
- hitting `debugger` breakpoints

This is basic, but it saves huge time.

---

## 4. You do not always need separate real logins to test perspectives

Studio testing already provides convenient ways to switch among dev test users.

Use those tools instead of making the testing workflow heavier than necessary.

---

## 5. `debug_...` methods are worth planning early

If a PHP method starts with `debug_`, it becomes available in Studio debug tooling.

That makes it useful for:

- jumping to states
- building scenarios
- testing endgame/edge cases
- rebuilding setup

This is one of the most leverage-heavy Studio habits.

---

## 6. Never rely on PHP globals between actions

One of the clearest practical warnings is that PHP global variables do not persist between actions in the way beginners may expect.

Persistent game state must live in:

- database
- globals
- other proper framework-managed storage

not in ordinary PHP process memory assumptions.

---

## 7. Notification thinking is not optional

A very important practical lesson is that BGA ajax actions do not behave like a normal “request returns full new UI state” application.

The practical “I wish I knew this...” guidance reminds developers that the action itself does not carry the whole response model; instead, meaningful updates must be sent through notifications.

This is tightly connected to replay, refresh safety, and multi-user correctness.

---

## 8. `getAllDatas()` must reflect visible state too

A powerful rule of thumb from the practical tips is:

almost every meaningful visible change that is introduced through notifications also needs to be representable again through `getAllDatas()`.

Otherwise:

- refresh breaks
- reconnect breaks
- mid-game reconstruction breaks

---

## 9. Tutorial safety depends on action discipline

The Tutorials checklist says tutorial creation depends on at least three things:

- replay must be valid from start to finish
- replay actions must be manually reproducible
- interface elements must be attachable for highlights/comments

It also explicitly warns against programmatically calling `this.ajaxcall()` / `this.bgaPerformAction()` inside notifications or callbacks, and warns that multiple UX paths should still trigger the same underlying game action consistently.

This is a subtle but important design discipline.

---

## 10. Stable UX paths matter more than they first seem

If the same logical player action can be triggered through different URLs/argument patterns depending on the UX path, tutorial/replay tooling becomes harder to support.

A good implementation keeps the underlying action contract stable even if the UI offers several ways to reach it.

---

## 11. Make UI elements attachable and inspectable

Tutorial tooling depends on being able to comment/highlight interface elements.

That is a strong practical reason to keep important UI elements:

- present in the DOM
- individually selectable
- not overly opaque or dynamically impossible to target

This also tends to help debugging and maintainability.

---

## 12. Quick browser-console tricks matter

Useful practical habits include:

- trying JS via browser console
- reaching the modern game object as `gameui.GameModule`
- trying CSS/DOM adjustments live
- using `debugger;` for breakpoints

These are simple but high-value.

---

## 13. Use project check and spell-checking discipline

The practical tips also remind developers that Project Check is useful not only for static analysis but also for string/spelling review.

That matters because player-facing English text is expensive to change later.

---

## 14. CSS tricks are part of practical productivity

Some practical notes are very small but useful, such as:

- using relative units like `em` for scalable pieces
- adjusting styles live in dev tools
- using parent/sibling-based CSS selectors more effectively

Not every improvement requires framework changes.

---

## 15. Codex guidance

When Codex supports BGA implementation, it should remember these practical rules:

- suspect browser cache before over-diagnosing frontend weirdness
- use dev tools aggressively
- plan `debug_...` helpers
- never rely on PHP globals for persistent game state
- treat notifications and `getAllDatas()` as paired responsibilities
- keep action contracts stable across UX paths
- keep important UI elements targetable for tutorials/debugging

---

## 16. MOSAIC-specific interpretation notes

For MOSAIC, these practical points likely matter especially for:

- board-refresh correctness
- notification-driven piece updates
- edge-case setup helpers
- targetable board cells/elements for future tutorial or help overlays
- keeping move paths consistent even if multiple UI affordances are offered

---

## References

Primary BGA pages used for this summary:

- Studio
- Tutorials checklist
- I wish I knew this when I started
- Tools and tips of BGA Studio

See official BGA documentation for current details.