# Modern Stack Options Reference

## Purpose

This document is a Codex-friendly reference for modern frontend stack choices around BGA projects.

It focuses on optional stack decisions such as:

- plain modern JS modules
- TypeScript + SCSS
- type-safe template approaches
- Vue-based frontend structure

---

## Scope

This document covers:

- when a modern stack is worth it
- how far BGA officially goes vs community tooling
- choosing between lighter and heavier frontend structure
- decision criteria for new projects

---

## 1. Why this is a separate topic

BGA now clearly supports more modern frontend patterns than older Dojo-heavy tutorials imply.

At the same time, not every modern stack choice is equally official or equally necessary.

This creates a real design question for new projects.

---

## 2. Plain modern JS modules

A good default modern path is:

- current `Game.js`
- ES module structure
- split helper files when useful
- minimal extra tooling

This is often enough for many games.

Use this when:

- the UI is moderately complex
- the team wants to stay close to official docs
- the project benefits from lower setup overhead

---

## 3. TypeScript + SCSS

This is the most practical “modern but still close to current docs” path.

Use it when:

- the project is expected to grow
- client-side data shape matters
- multiple helpers/components will exist
- CSS organization would benefit from variables/modules

This path is relatively conservative and maintainable.

---

## 4. Type Safe Template

The BGA Type Safe Template is a community-oriented step beyond raw TS/SCSS.

Use it when:

- the team wants stronger typing from day one
- scaffolding speed matters
- the developers are comfortable with community tooling
- the project prefers a more opinionated setup

Use caution because it is not official BGA core guidance.

---

## 5. Vue

Vue is an even stronger frontend framework choice.

Use it when:

- the UI is genuinely complex
- the team already knows Vue well
- the added abstraction is worth the integration cost

Avoid it when:

- the project is still relatively small
- the team mostly wants to stay close to standard BGA examples
- the added stack complexity would outweigh the benefits

---

## 6. Decision ladder

A practical selection ladder is:

1. plain modern JS modules
2. TS + SCSS
3. TS + stronger typing/template tooling
4. Vue only if clearly justified

This keeps complexity proportional to actual need.

---

## 7. Main trade-offs

### Simpler stack
Pros:
- closer to official examples
- lower build complexity
- easier for future maintainers unfamiliar with extra tools

Cons:
- weaker typing
- less structure for large UI codebases

### Richer stack
Pros:
- stronger maintainability for larger code
- stronger typing
- better modular organization

Cons:
- more build complexity
- more onboarding burden
- greater risk of drifting from official examples

---

## 8. Codex guidance

When Codex suggests a stack, it should ask:

- how complex is the actual UI?
- how large will the client code become?
- how much extra tooling will future maintainers tolerate?
- is the team optimizing for speed now, or maintainability later?
- is the chosen stack official, community, or experimental?

---

## 9. MOSAIC-specific interpretation notes

For MOSAIC, the most likely sensible stack order seems to be:

- plain modern JS modules, or
- TypeScript + SCSS

Vue feels optional rather than obviously necessary.

A full type-safe community template could be attractive if the team wants strong client-side structure from the start.

---

## References

Primary BGA pages used for this summary:

- Studio
- Using Typescript and Scss
- BGA Type Safe Template
- Using Vue
- BGA Studio Guidelines

See official/community docs as appropriate for exact setup details.