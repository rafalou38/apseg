# Changelog

This file documents notable changes to the APSEG website project.

Format: entries grouped by date, in reverse chronological order.  
Suggested categories: `Added`, `Changed`, `Fixed`, `Security`, `Removed`.

## [Unreleased]

### 2026-12-17 — Fernando CALVELO

#### Fixed
- Added `.nvmrc` (`22`) and `engines.node` (`>=22.23.4`) to `package.json` so Netlify uses a Node.js version compatible with Astro 7 and the production build no longer fails at dependency install.

### 2026-12-16 — Fernando CALVELO

#### Dependency updates
- Updated `astro` from `^2.7.2` to `^7.5.2` (major version upgrade).
- Regenerated `package-lock.json` and `yarn.lock` to reflect the updated dependency tree.

#### Security fixes
- Resolved vulnerabilities reported by `npm audit` (final result: **0 vulnerabilities**).
- Added `overrides.css-what` (`8.1.0`) in `package.json` to force a patched version in the transitive `svgo/css-select/css-what` chain.
- Removed the unused `astro-iconify` dependency, which pulled a vulnerable dependency chain.
- Removed the unused `astro-iconify` import from `src/components/Header.astro`.

#### Documentation
- Rewrote `README.md` in English with project description, tech stack, local setup instructions, and deployment details.
- Added `AGENTS.md` with repository guidance for coding agents.
- Added `ROADMAP.md` with planned features (including a future language selector).

#### Notes
- Verified with `npm run build` (static build succeeds, 9 pages generated).
- Pending: quick local visual check (`npm run dev`) after the Astro major upgrade (v2 → v7).
