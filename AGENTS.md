# AGENTS.md

## Project overview

`ors-test` is an empty scaffold repository. The only tracked source file is `README.md`. There is no application code, dependency manifest, test suite, or service configuration yet.

## Development commands

| Task | Command | Status |
|------|---------|--------|
| Lint | — | No linter configured |
| Test | — | No test runner configured |
| Build | — | No build system configured |
| Run (dev) | — | No application to start |

When application code is added, update this table with the actual commands (e.g. `npm run dev`, `pytest`, `make lint`).

## Cursor Cloud specific instructions

- **Repository state:** Empty scaffold — no `package.json`, `pyproject.toml`, `Dockerfile`, or `docker-compose.yml`.
- **Services:** None required. No databases, caches, or external APIs are referenced.
- **Environment variables:** None documented. Add a `.env.example` when secrets or config are introduced.
- **Toolchain available in the VM:** Git, Node.js (v22 via nvm), pnpm/npm/yarn, Python 3.12, pip. Docker is not required for this repo in its current state.
- **Update script:** No-op (`true`) until a dependency manifest exists. After adding one, replace the update script with the appropriate install command (e.g. `npm install`, `pip install -r requirements.txt`).
