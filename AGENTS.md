# AGENTS.md

Guidance for AI agents working in this repository.

## Project status

This repository (`cursor-dwsktop-1`) is currently a **placeholder**. It contains only `README.md` with the title "cursor desktop". There is no application source code, dependency manifest, build configuration, or service definitions yet.

## Cursor Cloud specific instructions

### Services

No services are defined or required. There is nothing to start, lint, test, or build until application code is added.

### VM toolchain

Verified on the Cursor Cloud VM (2026-06-10):

| Tool | Version |
|------|---------|
| Node.js | v22.14.0 |
| npm | 10.9.7 |
| pnpm | 10.33.3 |
| yarn | 1.22.22 |
| Python | 3.12.3 |
| pip | 24.0 |
| Git | 2.43.0 |

Docker is **not** installed on this VM.

When this repo gains a stack (e.g. `package.json`, `pyproject.toml`, `docker-compose.yml`), update the VM update script in Cursor Cloud settings to install dependencies (e.g. `npm install`, `pnpm install`, `pip install -r requirements.txt`).

### Environment smoke check

Until application code exists, verify the VM with:

```bash
node -e "console.log('node ok')"
python3 -c "print('python ok')"
git status
```

### Lint / test / run

Not applicable until code and scripts exist. Check `README.md` and any added manifests for project-specific commands once the codebase is scaffolded.

### Gotchas

- Do not assume Electron, Tauri, or any desktop framework is present until manifests and source directories are added.
- The repository name suggests a future Cursor Desktop–related project; confirm intended architecture before scaffolding.
