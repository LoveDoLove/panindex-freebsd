# AGENTS.md — AI Coding Agent Guidelines for PanIndex FreeBSD

Welcome to **panindex-freebsd**. This file serves as the primary project guideline for AI coding agents working on this codebase.

## Project Overview
`panindex-freebsd` is an automated cross-compilation and packaging harness that builds **PanIndex** (a modern file indexing and sharing server) natively for **FreeBSD** (specifically targeting FreeBSD 15.1+ using Clang cross-compilation and Go) via GitHub Actions and local build scripts (`build.sh`).

## Core Architecture & Components
- **`build.sh`**: The core build script that sets environment variables (`CGO_ENABLED=1`, `CC` targeting FreeBSD via `/opt/freebsd` sysroot) and compiles PanIndex with build-time metadata (`ldflags` capturing git commit, Go version, build time, version).
- **`.github/workflows/build.yml`**: Daily automated workflow that fetches the FreeBSD base sysroot (`base.txz`), clones the latest upstream PanIndex tag, executes `build.sh`, and releases the compiled FreeBSD binary.
- **Upstream Integration**: Pulls source from `px-org/PanIndex` dynamically at build time.

## Development Rules for Agents
1. **Minimalist Change / Ponytail Principle**: Always implement the smallest change that fully solves the problem. Avoid over-engineering, unnecessary abstractions, or duplicate code.
2. **Cross-Compilation Constraints**: Any changes to `build.sh` or workflows must respect FreeBSD target flags, Clang sysroot requirements (`/opt/freebsd`), and Go CGO requirements.
3. **Documentation Integrity**: Keep documentation (`README.md`, `docs/`) up to date with any build or architecture modifications.
4. **Verification**: Verify script syntax (`bash -n build.sh`) and GitHub Action workflow syntax when modifying automation logic.

## Directory Structure
- `build.sh`: Local FreeBSD cross-compilation script.
- `.github/workflows/`: Automated CI/CD and release pipelines.
- `docs/`: In-depth documentation (Architecture, Getting Started, Whitepaper).
- `images/`: Project logos and assets.
