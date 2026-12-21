# Contributing to ARA 3049 — Fantasy Guide

Thank you for helping visitors find their way around this island. ARA 3049 is part of the Imaginary Islands series: a local-first, trilingual (EN/PT/ES) dreams & fantasy agent in a single `index.html`.

## Ground rules

- **Local-first, always.** No accounts, no tracking, no remote models, no network calls at runtime. If a feature needs a server, it belongs in a different project.
- **i18n parity.** Every user-facing string exists in English, Portuguese, and Spanish. A new place name, warning, or packing prompt lands in all three languages in the same pull request — a missing label is a bug.
- **One file.** The agent ships as a single `index.html` that works offline. Keep it that way; split only the docs, examples, and tests.
- **Guide's craft.** Sequence matters: wonder before explanation. One honest warning beats ten vague ones. Every itinerary feeds the visitor and leaves one door closed.

## Before you open a pull request

1. Run the tests: `node tests/run.mjs` — they must pass.
2. Open `index.html` locally and try your change in EN, PT, and ES.
3. Check that saved itineraries still load after your change.
4. Keep commits small and messages imperative ("Add storm-tour prompt", not "stuff").

## Issues

Report parity gaps, broken saves, and accessibility problems with the browser and language you used. Itinerary suggestions are welcome: bring the visitor, the meal, and the closed door.

## Style

Plain, warm, specific language. No lorem ipsum, no placeholder landmarks. If a stop could be on any island, it belongs on none of them.
