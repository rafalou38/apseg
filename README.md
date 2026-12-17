# APSEG — Website

Static website for **APSEG** (Association des Parents d'Élèves de la Section Espagnole de Grenoble / Parents' Association of the Spanish Section of Grenoble).

**Live site:** [apseg.netlify.app](https://apseg.netlify.app)

## About the Project

APSEG is a non-profit association whose purpose is to promote the learning of the Spanish language and the culture of Spanish-speaking countries within the Spanish section of Grenoble (École Bizanet, Collège and Lycée International Europole de Grenoble).

The website presents the association and centralizes its practical information:

- **Home / Presentation** (`/`): the association's mission and objectives.
- **Membership**: link to the current HelloAsso membership form.
- **Events** (`/events`): activities organized or supported by the association (Hispanic Week, polvorones sale, exhibitions/openings, brunch, etc.), grouped by school year, with a detail page per event.
- **Contact** (`/contact`): address, contact email (`apsegrenoble@gmail.com`), and board members.
- **Useful links**: Cité Scolaire Internationale Europole and Sección Española de Grenoble.

> The website's base language is French.

## Technologies and Libraries

| Technology / Library | Purpose |
| :--- | :--- |
| [Astro](https://astro.build/) (`astro`, ^7.5.2) | Static site framework/generator. Handles file-based routing (`src/pages`), `.astro` components, layouts, and the production build to `dist/`. |
| [Sass](https://sass-lang.com/) (`sass`) | CSS/SCSS preprocessor used for global styles (`src/app.scss`) and scoped component styles (e.g. `<style lang="scss">`). |
| [Node.js](https://nodejs.org/) + [npm](https://www.npmjs.com/) | JavaScript runtime and package manager used to install dependencies and run project scripts. |
| [Font Awesome](https://fontawesome.com/) (CDN) | Icon library loaded via CDN in the main layout. |
| [auto-spa](https://www.npmjs.com/package/auto-spa) (CDN) | CDN script for smoother page-to-page navigation (progressive enhancement). |
| [flamethrower-router](https://github.com/fireship-io/flamethrower) (dependency) | Lightweight SPA router listed as a dependency; its import is currently commented out in the layout (not active). |

## Prerequisites

- **Node.js >= 22.23.4** (which includes npm). This project targets Node.js 22 (see `.nvmrc`) and requires `>=22.23.4` (see `engines` in `package.json`). Netlify must use Node.js 22+ to build the site. Check your installation:

```bash
node -v
npm -v
```

If Node.js/npm are not installed, use the official installer for your OS from [nodejs.org](https://nodejs.org/) (the LTS version is recommended).

Alternatively, use a package manager:

- **macOS**: `brew install node` (Homebrew)
- **Windows**: `winget install OpenJS.NodeJS.LTS` (or Chocolatey: `choco install nodejs-lts`)
- **Linux** (Debian/Ubuntu): `sudo apt install nodejs npm` — or use [nvm](https://github.com/nvm-sh/nvm) to install a specific Node.js version without touching the system packages.

## Local Setup and Development

All commands are run from the project root, in a terminal:

```bash
# 1) Go to the project folder
cd /path/to/apseg

# 2) Install dependencies (first time, or after updates)
npm install

# 3) Start the development server
npm run dev
```

Then open the URL printed in the terminal (Astro default: `http://localhost:4321`).

To stop the server: `Ctrl + C`.

## Commands

| Command                   | Action                                               |
| :------------------------ | :--------------------------------------------------- |
| `npm install`             | Installs dependencies                                |
| `npm run dev`             | Starts the local dev server (URL printed in terminal) |
| `npm run build`           | Builds the production site to `./dist/`              |
| `npm run preview`         | Previews the production build locally                |
| `npm run astro ...`       | Runs Astro CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Shows Astro CLI help                                 |

## Project Structure

```text
/
├── public/                  # Static assets (images, favicon, etc.)
│   └── images/
├── src/
│   ├── app.scss             # Global styles
│   ├── components/          # Reusable components (Header, Footer)
│   ├── layouts/             # Main layout (Layout.astro)
│   └── pages/               # Site pages/routes
│       ├── index.astro      # Home / presentation
│       ├── contact.astro    # Contact
│       └── events/          # Events list and event detail pages
├── astro.config.mjs         # Astro configuration
├── package.json             # Dependencies and npm scripts
├── CHANGELOG.md             # Project change history
├── ROADMAP.md               # Planned features / backlog
├── AGENTS.md                # Guidance for coding agents
└── tsconfig.json            # TypeScript configuration (Astro)
```

Astro looks for `.astro` or `.md` files in `src/pages/`. Each file becomes a route based on its name/path.

Static assets (images, etc.) are placed in `public/`.

## Deployment

- **Production:** [https://apseg.netlify.app](https://apseg.netlify.app)
- **Hosting:** [Netlify](https://www.netlify.com/)
- **Source:** GitHub repository ([`rafalou38/apseg`](https://github.com/rafalou38/apseg))
- **CI / integration:** GitHub integration with CI assistance based on **Houston** (Astro bot, `astrobot-houston`).

## Notes

- The site is generated as a **static** build (`npm run build` outputs the `dist/` directory).
- `CHANGELOG.md` tracks project changes (updates, fixes, etc.).
- `ROADMAP.md` tracks planned features (e.g. multilingual language selector).
- Astro documentation: [docs.astro.build](https://docs.astro.build).
