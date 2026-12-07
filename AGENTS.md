# Project Agent Guide

## Purpose

This repository builds custom Home Assistant Lovelace frontend cards for Deutscher Wetterdienst (DWD) weather warnings and pollen exposure forecasts. It provides four cards (each with a matching visual editor):

- `custom:ha-dwd-card` (compact weather warnings overview)
- `custom:ha-dwd-details-card` (detailed weather warnings view)
- `custom:ha-dwd-pollen-card` (compact pollen exposure overview)
- `custom:ha-dwd-pollen-details-card` (3-day pollen exposure forecast)

## Operational Rules

- **Never push changes automatically:** Always ask for explicit permission before running `git push` unless the user already instructed it.
- **Skills:** Project-specific protocols for development, brainstorming, security maintenance, and releases live under `.agents/skills/`.

## Core Stack

- TypeScript + ES modules
- Lit (`lit`) Web Components
- Home Assistant integration helpers (`custom-card-helpers`, `home-assistant-js-websocket`)
- Rollup bundling + Terser minification for production
- ESLint + Prettier
- Vitest + `@open-wc/testing` + jsdom for tests

## Important Files

- `src/index.ts`
- `src/ha-dwd-card.ts`
- `src/ha-dwd-details-card.ts`
- `src/ha-dwd-pollen-card.ts`
- `src/ha-dwd-pollen-details-card.ts`
- `src/dwd-data.ts`
- `src/pollen-data.ts`
- `src/warning-icons.ts`
- `src/pollen-icons.ts`
- `rollup.config.js`
- `package.json`
- `hacs.json`
- `example_data/`
- `demo/index.html`

## Data Model (Home Assistant Entity Attributes)

- **Weather warnings** (`src/dwd-data.ts`): Parsed from DWD sensor attributes such as `warning_count`, `warning_1_headline`, `warning_1_start`, `warning_1_end`, `warning_1_type`, etc. Optional prewarning entity can be explicit or derived from `_aktuelle_warnstufe` -> `_vorwarnstufe`.
- **Pollen forecast** (`src/pollen-data.ts`): Parsed from `sensor.pollenflug_<type>_<region>` entities using numeric state (`0`-`3`) and `state_today_desc`, `state_tomorrow`, `state_tomorrow_desc`, `state_in_2_days`, and `state_in_2_days_desc` attributes.

## Development Lifecycle

This project follows a phase-based development process separated by quality gates. If issues are found later, backtrack to the relevant phase.

### Phase 1: Discovery (Inquiry)

- **Goal:** Complete understanding of requirements and constraints.
- **Actions:** Ask targeted questions about purpose, UX, and edge cases; identify Home Assistant entity types and required attributes.
- **Quality Gate:** Requirement clarity confirmed by the user.

### Phase 2: Blueprint (Architecture & Strategy)

- **Goal:** Design a sustainable solution fitting the existing codebase.
- **Actions:** Propose file structure changes or new components (prefer decomposition over large files), define data parsing logic in `src/dwd-data.ts` or `src/pollen-data.ts`, and plan how to minimize re-renders (`shouldUpdate` on relevant entity changes).
- **Quality Gate:** Design review & strategy approval.

### Phase 3: Development Loop (Implementation & TDD)

- **Goal:** Build a robust, tested implementation.
- **Actions:** Implement -> unit test -> verify; sync every new config option into the corresponding card editor (`HaDwdCardEditor`, `HaDwdDetailsCardEditor`, `HaDwdPollenCardEditor`, `HaDwdPollenDetailsCardEditor`); ensure accessibility (contrast and `aria-label`s where appropriate).
- **Quality Gate:** Automated verification (`npm test` passes with high coverage).

### Phase 4: Polishing & Quality

- **Goal:** Meet project standards and maintainability.
- **Actions:** Run `npm run lint` and `npm run build`; verify compatibility with Home Assistant CSS variables and APIs; update `README.md`, `example_data/` (YAML), and `demo/index.html`.
- **Quality Gate:** Clean code, synced documentation, and passing build.

### Phase 5: Validation (Dev-Build & Hardware)

- **Goal:** Real-world verification of the feature.
- **Actions:** Test `npm run build:dev` (`-dev` suffix), verify via `npm start` (`http://localhost:8000/demo/`), and validate on a Home Assistant instance when applicable.
- **Quality Gate:** Visual and functional acceptance.

### Phase 6: Deployment (Pre-Release & Release)

- **Goal:** Safe delivery to users.
- **Actions:** Follow `.agents/skills/ha-dwd-release/SKILL.md` for pre-release/release tagging, HACS validation (`hacs.json`), and publishing `dist/ha-dwd-card.js`.
- **Quality Gate:** Successful deployment via GitHub Releases and HACS.

## Build, Test, Dev Commands

- `npm run build` -> production bundle (`dist/ha-dwd-card.js`)
- `npm run build:dev` -> dev bundle (`dist/ha-dwd-card-dev.js`, appends `-dev` to element names)
- `npm run watch` / `npm run watch:dev`
- `npm test` -> run Vitest suite
- `npm run test:coverage` -> check test coverage
- `npm run lint` -> run ESLint
- `npm run format:check` -> check Prettier formatting
- `npm run clean` -> remove `dist` and `coverage`
- `npm start` -> local preview at `http://localhost:8000/demo/`

## CI/CD (GitHub Actions)

- **CI workflow** (`.github/workflows/ci.yml`): Triggers on push (all branches) and PRs to `main`. Uses Node.js 20 + `npm ci` to run format check (`continue-on-error: true`), lint (`continue-on-error: true`), tests with coverage threshold, coverage gist update, and build check.
- **Release workflow** (`.github/workflows/release.yml`): Triggers on GitHub Release `published`, builds, and uploads `dist/ha-dwd-card.js` as a release asset.

## Distribution

- HACS-compatible frontend plugin (`hacs.json` with `filename: ha-dwd-card.js`).
- Manual install supported via Home Assistant `/local/ha-dwd-card.js`.

## Review Habit

- Re-check this file periodically and update when project architecture, tooling, or CI/CD behavior changes.
