# AGENTS.md

Guidance for AI agents working in this repository.

## Project status

This repository (`cursor-dwsktop-1`) is currently a **placeholder**. The working
tree on `main` contains only `README.md` (title "cursor desktop"). There is no
application source code, dependency manifest, build configuration, or service
definition yet.

## Cursor Cloud specific instructions

### Services

No services are defined or required. There is nothing to start, lint, test, or
build until application code is added.

### VM toolchain

Verified on the Cursor Cloud VM (2026-06-13):

| Tool   | Version  |
|--------|----------|
| Node.js| v22.14.0 |
| npm    | 10.9.7   |
| pnpm   | 10.33.3  |
| yarn   | 1.22.22  |
| Python | 3.12.3   |
| pip    | 24.0     |
| Git    | 2.43.0   |

Docker is **not** installed on this VM.

### Update script

The startup update script is intentionally guarded: it installs dependencies only
if a manifest appears (`package-lock.json`/`package.json` → npm,
`requirements.txt` → pip). With the current empty tree it is effectively a no-op.
When this repo gains a real stack, prefer the package manager matching the
committed lockfile and adjust the update script accordingly.

### Lint / test / run

Not applicable until code and scripts exist. Once the codebase is scaffolded,
check `README.md` and any added manifests/`package.json` scripts/`Makefile` for
project-specific commands.

### Gotchas

- Do not assume Electron, Tauri, or any desktop framework is present until
  manifests and source directories exist.
- The repository name suggests a future Cursor Desktop–related project; confirm
  the intended architecture before scaffolding.
