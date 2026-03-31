# Environment and Tooling Reference

## Purpose

This document is a Codex-friendly reference for the practical development environment around BGA Studio.

It is not about game rules. It is about the tools, local setup, build flow, typing strategy, file sync, and modern frontend workflow choices that make BGA development more maintainable.

---

## Scope

This document covers:

- Studio-side development workflow basics
- local editor and sync setup
- TypeScript / SCSS workflow
- type-safe template direction
- Vue as an optional modern stack path
- build/watch/upload habits
- environment assumptions from current Studio docs

---

## Why this matters

BGA development is not only about PHP and game states.

In practice, productivity and maintainability are strongly affected by:

- how files are synced to Studio
- how frontend files are authored and built
- whether typings are available
- whether the project stays readable for later maintainers
- whether the chosen stack matches BGA’s actual runtime constraints

---

## 1. Core environment mindset

A healthy BGA development environment usually has these layers:

1. BGA Studio account and project
2. local working directory
3. file sync to Studio
4. source control outside Studio
5. optional frontend build tooling
6. optional typing/tooling enhancements

Studio itself is part of the environment, but it should not be the only place where development discipline lives.

---

## 2. File sync and day-to-day iteration

BGA documentation repeatedly assumes that developers edit locally and sync to Studio.

Practical options include:

- editor-integrated SFTP sync
- command-line sync tools
- manual upload for very small projects

For larger or more modern setups, automatic upload of generated JS/CSS is especially helpful.

---

## 3. VSCode-oriented workflow

The Studio docs explicitly recommend a VSCode-based path as a practical setup option.

Even if a different editor is used, the underlying idea remains useful:

- one place to edit code
- one place to trigger builds
- one place to upload changed files
- one place to inspect generated assets

A reasonable default setup includes:

- editor
- SFTP/sync support
- terminal access
- browser dev tools
- optional linting/type support

---

## 4. TypeScript and SCSS workflow

The current `Using Typescript and Scss` page describes a supported practical path where:

- TypeScript source is authored locally
- SCSS source is authored locally
- JS/CSS build artifacts are generated in the BGA-expected locations
- watch mode can rebuild continuously
- generated JS/CSS remain the files actually used by BGA

This matches the broader Guidelines rule that generated code is acceptable as long as source files and built files are both provided and the built files are not minified beyond maintainability.

---

## 5. Typical TypeScript/SCSS structure

A common structure is:

- `src/` for source TS/SCSS
- `modules/js/Game.js` as generated output
- `yourgamename.css` as generated output
- `package.json` for scripts
- `rollup.config.mjs` and `tsconfig.json` for TS build

This is not the only possible structure, but it aligns well with the current tooling guidance.

---

## 6. Why TypeScript can help

TypeScript is useful in BGA mainly for:

- clearer `gamedatas` typing
- safer notification argument handling
- better editor autocomplete
- better large-project refactoring
- easier separation of client-side helpers into modules

It is especially attractive once a project grows past a single small file.

---

## 7. Why SCSS can help

SCSS is useful when the interface has:

- many repeated style patterns
- shared variables
- componentized styling
- responsive branches
- animation/style helpers

Like TypeScript, it should be judged by whether it improves clarity, not by novelty alone.

---

## 8. `bga-framework.d.ts` and typing support

The current TypeScript guidance explicitly calls out the importance of `bga-framework.d.ts`.

This file helps provide type information for BGA framework objects and improves code completion and safety in TS-based projects.

A practical habit is to keep this file synced and not accidentally exclude it from the project.

---

## 9. Build/watch workflow

A practical modern frontend workflow usually includes:

- `npm run build`
- `npm run watch`

or an editor-integrated equivalent.

The key idea is:

- source files are edited
- build artifacts are regenerated automatically
- only the BGA-consumable files are uploaded/run

This reduces manual rebuild mistakes.

---

## 10. Auto-upload strategy

If using a watcher-based build, it is usually best to auto-upload only the generated files that Studio actually needs, such as:

- `modules/js/*.js`
- `*.css`

and to exclude heavy local-only directories like:

- `node_modules`
- editor settings folders
- other local helper directories

---

## 11. Modern library imports

The current TS/SCSS docs also describe how to use newer frontend libs with ES-module-style loading and how to load older Dojo libraries when needed.

This is important because real BGA projects may mix:

- newer ES module patterns
- older Dojo-based utilities
- official BGA libs such as `bga-animations` or `bga-cards`

The project should handle that mix deliberately.

---

## 12. Type Safe Template

The BGA Type Safe Template is a community-created, not officially supported, path for creating a strongly typed project structure.

Its value is mostly in:

- faster setup for typed projects
- cleaner project scaffolding
- stronger typing around game data/config
- a more modern-feeling frontend development workflow

It should be treated as an optional accelerator, not as official framework law.

---

## 13. Using Vue

The Studio docs also link to a Vue-based path.

This suggests that modern frontend framework experiments exist, but they should be treated carefully.

A Vue-based stack may be appropriate when:

- the UI is complex enough to benefit from structured reactive components
- the team already has Vue fluency
- the integration cost is understood

It may be unnecessary when a simpler TS/JS modular setup is enough.

---

## 14. Tools and tips beyond the editor

The Studio docs also mention practical environment helpers such as:

- one-click start/stop in Studio
- switching between test users
- direct DB/log links from the Studio page
- command-line file transfer tools
- local PHP CLI usage
- image tooling such as ImageMagick

These are not “nice extras”; they meaningfully shorten iteration cycles.

---

## 15. Environment constraints from current Studio docs

The current Studio overview lists environment assumptions such as:

- Dojo Toolkit 1.15
- PHP 8.4
- MySQL 5.7
- Font Awesome 4.7 and 6.4.0 availability

It also lists currently available PHP extensions.

These constraints matter when choosing:

- PHP language features
- JS/CSS assumptions
- server-side helper ideas
- optional external tooling expectations

---

## 16. Recommended practical default

A strong default environment for a new serious BGA project is:

- local git repo
- VSCode or equivalent
- SFTP or equivalent sync
- browser dev tools
- optional TypeScript
- optional SCSS
- generated JS/CSS committed and uploadable
- conservative runtime assumptions matching Studio

---

## 17. Codex guidance

When Codex works on environment/tooling decisions, it should:

- separate official guidance from community tooling
- prefer setups that keep built files explicit
- avoid introducing fragile dependencies without clear benefit
- respect Studio runtime constraints
- treat typing/build tooling as maintainability tools, not mandatory ideology

---

## 18. MOSAIC-specific interpretation notes

For a MOSAIC adaptation, the most attractive environment/tooling path likely is:

- local git
- modern editor + sync
- TypeScript-friendly client code
- notification-safe modular rendering
- optional SCSS for board/UI organization

Vue seems optional rather than necessary.

---

## References

Primary BGA pages used for this summary:

- Studio
- Tools and tips of BGA Studio
- Using Typescript and Scss
- BGA Type Safe Template
- Using Vue
- BGA Studio Guidelines

See official BGA documentation for current exact setup details.