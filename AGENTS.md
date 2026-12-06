# AGENTS.md

Express.js app (`apps/`, package name `back`) deployed as a Docker Swarm service, driven by Taskfile. Infra tasks come from the `taskfiles/` Git submodule.

## Structure

- `apps/` — the Express app (Express 4, Pug, nodemon). `apps/package.json` holds app deps; root `package.json` only holds dev tooling (cypress, jscpd, release-it).
- `taskfiles/` — **Git submodule** (`koromerzhin/taskfiles`). Never edit here; changes are lost on bump. Clone with `git clone --recursive`.
- `cypress/` — e2e tests; `cypress.config.js` loads `.env` via dotenv and copies `process.env` into `config.env`.
- `.githooks/` — versioned hooks (pre-commit runs `task lint:all`, commit-msg enforces Conventional Commits). Activate with `task hooks:install`.

## Setup

- Node version: `.nvmrc` = 24 (`nvm use`). Docker image runs Node 26.8.
- `.env` is gitignored. Create from example: `cp .env.example .env`, then edit `FOLDERLAMPY` to your local lampy path (example uses `./lampy`). Never commit `.env`.
- Lampy (sibling infra repo) must be deployed first: it creates the external `proxylampy` network the app depends on. `cd ../lampy && task exec`.
- Install app deps: `task create:apps` (runs `npm install` inside the node container).

## Commands

- `task exec` — full one-shot: pull images, deploy lampy-less app stack, wait for `www`, list services. Run from repo root (compose uses `${PWD}` bind mounts).
- `task deploy` — redeploy after compose/config changes.
- `task shell` — shell into the `www` container.
- `task lint:all` — yml + md + action + docker lint (also the pre-commit gate).
- `task hooks:install` / `task hooks:uninstall`.
- `npm run release` — release-it, only from `main`; runs `task lint:all` and regenerates `CHANGELOG.md`.

## Tests

- Cypress e2e only, no unit tests. Run `npx cypress run` (or `npx cypress open`). Single spec: `npx cypress run --spec cypress/e2e/spec.cy.js`.
- The spec visits `https://${Cypress.env('SERVERNAME')}`; `SERVERNAME` is not in `.env.example` — set it (e.g. `expressjs.traefik.me`) or the URL becomes `https://undefined`.
- CI runs tests with `continue-on-error: true`; artifacts in `cypress/screenshots`, `cypress/videos`.

## Gotchas

- `taskfiles/` is a submodule; do not fix infra bugs there.
- Commit messages must match `^(feat|fix|chore|...)(scope)?: subject` (Conventional Commits); merge/revert commits exempt.
- Markdown lint disables `MD013`, `MD033`, `MD041`, `MD004` (see `.markdownlint.json`); `CHANGELOG.md` is excluded from `lint:md`.
- `lint:action` requires `go` and auto-installs `actionlint`.
- `.nvmrc` (24) vs Docker node image (26.8): tooling uses 24, runtime uses 26.
- Release requires branch `main`.
