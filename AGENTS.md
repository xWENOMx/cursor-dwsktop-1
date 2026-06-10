# AGENTS.md

Guidance for AI agents working in this repository.

## Project status

This repository (`cursor-dwsktop-1`) is currently a **placeholder**. It contains only `README.md` with the title "cursor desktop". There is no application source code, dependency manifest, build configuration, or service definitions yet.

## Cursor Cloud specific instructions

### Services

No services are defined or required. There is nothing to start, lint, test, or build until application code is added.

### VM toolchain

The cloud VM provides standard development tools out of the box:

- **Node.js** (v22 via nvm) with `npm`, `pnpm`, and `yarn`
- **Python 3.12** with `pip`
- **Git**

When this repo gains a stack (e.g. `package.json`, `pyproject.toml`, `docker-compose.yml`), update the VM update script in Cursor Cloud settings to install dependencies (e.g. `npm install`, `pnpm install`, `pip install -r requirements.txt`).

### Lint / test / run

Not applicable until code and scripts exist. Check `README.md` and any added manifests for project-specific commands once the codebase is scaffolded.

### Gotchas

- Do not assume Electron, Tauri, or any desktop framework is present until manifests and source directories are added.
- The repository name suggests a future Cursor Desktop–related project; confirm intended architecture before scaffolding.
