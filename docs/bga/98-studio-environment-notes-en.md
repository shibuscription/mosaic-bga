# Studio Environment Notes

## Purpose

This document is a short internal memo about the current BGA Studio runtime environment and related practical assumptions.

It is intentionally lightweight.

---

## 1. Current environment hints from Studio overview

The Studio overview currently lists the following notable runtime/tooling assumptions:

- Dojo Toolkit 1.15
- PHP 8.4
- MySQL 5.7
- JS/CSS/HTML constrained by what BGA minimization tools support
- Font Awesome 4.7 available as `fa`
- Font Awesome 6.4.0 available as `fa6`

This should be treated as a practical baseline when making implementation decisions.

---

## 2. PHP extensions

Studio also publishes a list of currently available PHP extensions.

This is useful mainly as a “what probably exists” memo when considering:

- image handling
- XML/JSON handling
- compression/archive handling
- sockets/system features
- optional math/text helpers

Do not assume availability outside what Studio actually lists.

---

## 3. Practical use of this memo

Check this note when asking questions like:

- can we rely on this PHP feature?
- does this font/icon set already exist?
- how conservative should frontend/browser assumptions be?
- is this dependency overkill compared with what Studio already provides?

---

## 4. Caution

This memo is environment-sensitive and can become stale.

Always prefer the current Studio page if exact runtime assumptions matter.

---

## References

Primary BGA page used for this summary:

- Studio