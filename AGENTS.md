# AGENTS.md

## Cursor Cloud specific instructions

This is a minimal **Next.js 15 + Netlify** starter (Pages Router). Source lives in `pages/`, `components/`, and `styles/`. Standard commands are in `package.json` (`dev`, `build`, `start`).

- **Run (development):** `npm run dev` serves the app on http://localhost:3000 with Fast Refresh (hot reload) enabled. Prefer this over `npm run build`/`npm start` while developing.
- **Build:** `npm run build` produces a production build in `.next/`.
- **Node version:** `.nvmrc` pins Node v18, but the project builds and runs fine on the environment's Node 22 (Next.js 15 supports Node 18.18+/20/22). No nvm switch is required.
- **Lint:** There is no ESLint config or `lint` script. `next lint` is interactive and will prompt to configure ESLint, so do not run it in non-interactive/CI contexts.
- **Tests:** No automated tests are present. The README mentions Cypress, but no Cypress config or test files exist in the repo.
