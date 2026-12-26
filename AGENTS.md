# Traefik Rules Manager

Traefik watches the YAML directory. A write there can change live routing.
Use a disposable config directory and separate test metadata and backup paths.
Never point local tests at the live proxy.

Keep YAML validation, atomic file replacement and backup retention together
when changing rule writes. Preserve metadata when a rule changes on disk.
Keep authentication and API key checks on protected routes.

- Run `npm ci` and `npm test` from the root. Vitest uses temporary directories.
- For browser changes use `npm run test:e2e` with Chromium installed.
- See [local setup](README.md) for server and UI commands. Merging to
  `main` publishes Docker images.
