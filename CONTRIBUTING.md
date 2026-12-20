# Contributing to ARA 2743 — Fauna Guide · Butterflies

Thank you for improving this local-first, trilingual fauna-guide agent for butterflies.

## Ground rules
- **Local-first:** no accounts, trackers, remote fonts or network calls for core features. Trip logs stay in the browser until exported.
- **i18n parity:** every user-facing string must exist in English, Português (pt-BR) and Español. Update all three READMEs together when behaviour changes.
- **Guiding integrity:** preserve effort, zeros, route conditions and identification uncertainty; model honest `cf.` records for visitors.
- **Wildlife and visitor ethics:** no baiting, handling or chasing; stay on trail; do not publish precise rare-species locations; obtain consent for participant photos.
- **Accessibility:** visible keyboard focus, explicit labels, sufficient contrast and inclusive pacing/descriptions in all languages.

## Development
Open `index.html` directly — no build step. Keep the page self-contained and dependency-free.

## Tests
Run before every pull request:

```sh
node tests/run.mjs
```

Update `tests/run.mjs` when structure, language keys or required files change. CI runs the same command.

## Pull requests
State the guiding workflow changed, languages verified, test output, and effect on exported trip records. Prefer small focused commits.

## Português
Mantenha local-first, paridade EN/PT/ES, ética de guiagem e execute `node tests/run.mjs` antes de enviar.

## Español
Mantenga local-first, paridad EN/PT/ES, ética de guiado y ejecute `node tests/run.mjs` antes de enviar.
