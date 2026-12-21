# Contributing to ARA 2894 — Heritage Guide · Old Photography

Thank you for helping improve this local-first, trilingual (EN/PT/ES) history and heritage agent.

## Principles
- **Local-first:** `index.html` must work offline, with no account, server, tracking or required network calls. Tour notes stay on the device.
- **Accessible, respectful guiding:** heritage guidance must plan step-free routes, alt text, large print, language needs and sensitive-content framing with community voice and consent.
- **Anchored in photographs:** every stop or talk segment is tied to a specific old photograph and a verifiable detail, with dates as ranges.
- **i18n parity:** every user-facing string, guide section and scenario summary must exist in English, Portuguese (pt-BR) and Spanish. Update the three READMEs together.

## Before you commit
1. Open `index.html` locally and check the Heritage Guide workflows in EN, PT and ES.
2. Run:

   ```sh
   node tests/run.mjs
   ```

3. Confirm required files exist: `index.html`, the three READMEs, `docs/banner.svg`, `docs/guide.md`, `examples/scenarios.md`, `CHANGELOG.md` and `LICENSE`.
4. Keep commits small and specific, e.g. `Add accessible photograph walk checklist`.

## Content guidelines
- Prefer specific guiding practice: rephotography viewpoints, then-and-now comparison, observation before explanation, timing and pauses.
- Never present sensitive histories without context, consent and community perspective.
- Do not add copyrighted photograph collections or private tour data; describe sources in general terms.

## Pull requests
Describe what changed, which languages were updated, and the output of `node tests/run.mjs`. Never include private photographs or community contributions without permission and credit.
