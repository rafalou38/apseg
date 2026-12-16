# Roadmap

This file tracks planned features and improvements for the APSEG website.
Status legend: `[ ]` planned, `[~]` in progress, `[x]` done.

## Planned

- [ ] **Language selector (i18n)**
  - Add a language switcher in the site header (`src/components/Header.astro`) using a dropdown with flags.
  - Allow visitors to switch the site language (base language is currently French).
  - Define the content/translation approach (per-page translations or i18n routing) and keep URLs/SEO in mind.
  - Candidate languages to evaluate: French (default), Spanish, English.

## Ideas / Backlog

- [ ] Review and update the HelloAsso membership link each school year.
- [ ] Add upcoming school-year events as new pages under `src/pages/events/`.
- [ ] Improve accessibility (set `lang="fr"` as default in `src/layouts/Layout.astro`, contrast, keyboard navigation for dropdown menus).
- [ ] Evaluate removing unused dependencies (`flamethrower-router`) or re-enabling it intentionally.
- [ ] Add basic CI check (install + `npm run build`) on pull requests.
