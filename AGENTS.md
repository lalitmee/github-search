# Repository Guidelines

## Project Overview

github-search is a React (Create React App) application using Redux, React Router, Axios, and Semantic UI React.

## Structure

- `src/` — React components, Redux store/actions/reducers, and styles
- `public/` — static HTML and assets
- `docs/`, `_config.yml` — GitHub Pages docs/config
- `.eslintrc`, `.prettierrc.json`, `jsconfig.json` — lint/format/editor configs

## Development & Checks

- `npm start` / `yarn start` — start CRA dev server
- `npm run build` — build production bundle into `build/`
- `npm test` — run CRA tests (`jsdom`)
- `npm run lint` — run ESLint on `src`
- `npm run deploy` — publish `build/` via `gh-pages` (do not run without explicit approval)

## Commit Guidelines

Follow strict Conventional Commits (enforced via `.githooks/commit-msg`):
- Header max 52 chars: `type(optional-scope): lowercase imperative subject` (no trailing period)
- Optional body separated by one blank line, wrapped at 72 chars (URLs exempt)
- No `Co-authored-by` or AI attribution trailers
- Do not commit or push unless explicitly asked.
