# Contributing to ARA 2651 — Meteorologist · Plains

Thank you for helping improve this local-first, trilingual (EN/PT/ES) earth & climate agent. Contributions of weather-observation knowledge over plains — cloud reading, fronts, storm behaviour, frost hollows, dust and heat — are especially welcome.

## Ground rules
- **Local-first:** the agent must keep working offline from `index.html`, with no accounts, trackers, analytics or network calls. Observation logs stay in browser storage.
- **i18n parity:** every user-facing string exists in English, Portuguese (pt-BR) and Spanish. A change that adds or edits text in one language must update the other two in the same pull request, keeping meaning — not just words — equivalent. Weather terms need care: a "front", "frente" and "frente" align, but local wind names (pampero, minuano) should be explained, not translated away.
- **Safety honesty:** never present observation-based estimates as official forecasts. Severe-weather guidance must point to national meteorological services and stay conservative on lightning.
- **No build step:** plain HTML, CSS and JavaScript only.

## Running the tests
```bash
node tests/run.mjs
```
The suite checks that the page, the three READMEs, the banner and the workflows exist and stay consistent. It must pass before and after your change; CI runs the same command on every push and pull request.

## Making a change
1. Fork and branch from `main`, e.g. `fix/frost-hollow-wording`.
2. Keep each commit focused, imperative messages: "Add shelf-cloud stop rule".
3. Update `docs/guide.md` and `examples/scenarios.md` when advice changes.
4. Add a line to `CHANGELOG.md` under Unreleased.
5. Open a pull request in any of the three languages, describing what changed, why, and how you tested it.

## Style
- Concrete observed signs over abstract claims: "mare's tails thickening from the west", not "conditions deteriorating".
- Metric units, with imperial in parentheses where helpful; times in local time with the offset stated.
- Distinguish observation, inference and forecast explicitly.

## Reporting problems
Open an issue with language, browser, the observations you entered, the agent's reading, and what actually happened. Region and season matter enormously on plains — include them.
