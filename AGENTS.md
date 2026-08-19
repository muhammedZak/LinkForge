# Repository Guidelines

## Project Structure & Module Organization

LinkForge is intended as a JavaScript monorepo with a React frontend and an Express backend. Keep browser code in `client/` and API code in `server/`. Within each application, place implementation files under `src/`, tests beside the code they cover or in `src/__tests__/`, and static frontend assets in `client/public/`. Keep route handlers thin; move reusable business logic into clearly named service or utility modules. The repository is currently at the scaffolding stage, so document any structure that differs from this convention.

## Build, Test, and Development Commands

Run commands from the relevant application directory after its `package.json` is added:

- `npm install` installs declared dependencies.
- `npm run dev` starts the React or Express development server.
- `npm test` runs that application's test suite.
- `npm run build` creates the production frontend bundle.

Scripts are not yet defined in this repository. When adding them, keep script names consistent between `client/package.json` and `server/package.json`, and update `README.md` with any required setup.

## Coding Style & Naming Conventions

Use modern JavaScript, two-space indentation, semicolons, and single quotes unless an adopted formatter specifies otherwise. Name React components with PascalCase (`LinkCard.jsx`), functions and variables with camelCase (`createShortLink`), and constants with UPPER_SNAKE_CASE. Use descriptive, plural Express route modules such as `routes/links.js`. Prefer small modules and explicit exports. If ESLint or Prettier is introduced, commit its configuration and expose `npm run lint` and `npm run format` scripts.

## Testing Guidelines

No test framework or coverage threshold is configured yet. Add tests with each behavior change and select tooling appropriate to each application, such as Vitest with React Testing Library for the client and a request-level library for Express. Name tests `*.test.js` or `*.test.jsx`. Cover success, validation, and error paths; avoid tests that depend on external services.

## Commit & Pull Request Guidelines

The current history contains only `Initial commit`. Continue using short, imperative commit subjects, for example `Add link creation endpoint`. Keep commits focused. Pull requests should explain the change, list verification commands, link related issues, and include screenshots for visible UI changes. Call out new environment variables or migrations explicitly.

## Security & Configuration

Never commit credentials or `.env` files. Provide safe placeholders in `.env.example`, validate required configuration at startup, and treat all API input as untrusted.
