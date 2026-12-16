# AGENTS.md

Guidance for coding agents working in this repository.

## Project Overview

- **Project:** APSEG website (Association des Parents d'Élèves de la Section Espagnole de Grenoble).
- **Purpose:** Static informational website for the association (presentation, membership link, events, contact, useful links).
- **Production URL:** https://apseg.netlify.app
- **Repository:** https://github.com/rafalou38/apseg
- **Hosting / deploy:** Netlify, integrated from GitHub (CI assistance via Houston / `astrobot-houston`).

## Language Conventions

- **Website base language:** French (page content, labels, event texts).
- **Project documentation and code comments:** English.
  - Keep `README.md`, `CHANGELOG.md`, `AGENTS.md`, `ROADMAP.md`, and comments in Astro/SCSS/code files in English.
- When adding user-facing site content, default to French unless the task explicitly requests another language.

## Tech Stack

- **Astro** (`astro`, ^7.5.2): static site framework (file-based routing, `.astro` components/layouts, build to `dist/`).
- **Sass** (`sass`): global styles (`src/app.scss`) and scoped component styles (`<style lang="scss">`).
- **Node.js + npm**: dependency management and scripts.
- **Font Awesome** (CDN): icons loaded from the main layout.
- **auto-spa** (CDN): progressive enhancement for smoother page navigation.
- **flamethrower-router** (npm dependency): currently present but not active (import commented out in `src/layouts/Layout.astro`).

## Project Structure

```text
/
├── public/                  # Static assets served as-is (images, favicon, etc.)
│   └── images/
├── src/
│   ├── app.scss             # Global styles
│   ├── components/          # Reusable components (Header, Footer)
│   ├── layouts/             # Base layout (Layout.astro)
│   └── pages/               # File-based routes
│       ├── index.astro      # Home / presentation
│       ├── contact.astro    # Contact page
│       └── events/          # Events index + event detail pages
├── astro.config.mjs         # Astro configuration
├── package.json             # Dependencies and npm scripts
├── package-lock.json        # npm lockfile
├── yarn.lock                # Yarn lockfile (legacy; keep in sync when dependencies change)
├── CHANGELOG.md             # Project change log
├── ROADMAP.md               # Planned features / backlog
└── README.md                # Project documentation
```

## Local Development

Run commands from the project root:

```bash
npm install        # install dependencies
npm run dev        # start local dev server (Astro prints the local URL)
npm run build      # build static site to ./dist/
npm run preview    # preview the production build locally
```

Notes:
- Node.js/npm are independent from Python `venv` environments.
- The repository contains both `package-lock.json` and `yarn.lock`; prefer npm for local work unless asked otherwise.

## Content Editing Notes

- **Pages/routes:** add or edit `.astro` files under `src/pages/`.
- **Events:** the events index is `src/pages/events/index.astro`. Individual event pages live in `src/pages/events/` and are linked manually from the index.
- **Navigation/header:** `src/components/Header.astro` (includes the external HelloAsso membership link).
- **Site-wide metadata/layout:** `src/layouts/Layout.astro`.
- **Static assets (images):** place under `public/images/` and reference with absolute paths like `/images/...`.

## Working Conventions

- Keep changes small and consistent with the existing Astro/SCSS style.
- Preserve the site's French content unless a change is explicitly requested.
- Do not commit secrets/credentials.
- When updating dependencies:
  - run `npm audit` and `npm run build`;
  - keep lockfiles updated (`package-lock.json`, and `yarn.lock` when applicable);
  - record notable changes in `CHANGELOG.md`.
- Before committing, prefer a quick local visual check (`npm run dev`) for UI changes.

## Known Notes / Pending Work

- See `ROADMAP.md` for planned features.
- Current planned feature: language selector with flag dropdown in `src/components/Header.astro` (i18n / multilingual support; base language remains French).
