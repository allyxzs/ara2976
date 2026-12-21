# Contributing to ARA 2976 — Organizer · Breakfast

Thank you for helping improve this local-first, trilingual (EN/PT/ES) breakfast Organizer agent. Small, focused changes are welcome: clearer pantry and shopping-list flows, better task timing, quantity helpers, and wording that removes morning friction.

## Ground rules
- Local-first always: no accounts, no tracking, no network calls for user lists. Anything typed stays on the device unless the user explicitly exports it.
- i18n parity: every user-facing string must exist in English, Portuguese (pt-BR), and Spanish (es) with the same meaning. Update all three in the same pull request, and keep `README.md`, `README.pt-BR.md`, and `README.es.md` in step.
- Accessibility: sufficient contrast, visible focus, keyboard-friendly controls, and labels a screen reader can announce clearly.
- Dependency-free: plain HTML, CSS, and JavaScript in `index.html`, working offline by opening the file.

## Before you open a pull request
- Run the tests: `node tests/run.mjs` (Node 20, same as CI). All checks must pass.
- Open `index.html` locally and try a full week plan in all three languages, including a stock-out and a two-shift morning.
- Describe what changed, why, and how you tested it. One topic per pull request.

## Ideas that fit this role
Pantry inventory with expiry dates, shopping quantities per person per day, prep timelines that work backwards from departure, task ownership, and leftover planning. Ideas needing a server or sending data away do not fit the local-first promise.

## Reporting problems
Open an issue with browser, language, steps to reproduce, and expected versus actual behaviour. Never include private household details.
