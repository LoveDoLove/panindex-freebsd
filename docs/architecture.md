# Architecture & Cross-Compilation Design

## Overview
`panindex-freebsd` bridges high-performance file indexing (PanIndex) with enterprise-grade FreeBSD environments. Because PanIndex relies on Go and CGO capabilities, cross-compiling from Linux (GitHub Actions runners) to FreeBSD requires a complete FreeBSD userspace sysroot and precise Clang target configuration.

## System Architecture

```
┌────────────────────────────────────────────────────────┐
│               GitHub Actions CI Runner                 │
│         (Ubuntu Linux / x86_64 Environment)            │
└──────────────────────────┬─────────────────────────────┘
                           │
             1. Fetch FreeBSD 15.1 Base Sysroot
             2. Clone Upstream PanIndex Source
                           ▼
┌────────────────────────────────────────────────────────┐
│                 Build Engine (build.sh)                │
│  - CGO_ENABLED=1                                       │
│  - CC="clang --target=x86_64-unknown-freebsd14.1       │
│        --sysroot=/opt/freebsd"                         │
│  - Go ldflags injection (Version, Commit, Time)        │
└──────────────────────────┬─────────────────────────────┘
                           │
                           ▼
┌────────────────────────────────────────────────────────┐
│             Compiled FreeBSD Binary                    │
│              (Native PanIndex for FreeBSD)             │
└────────────────────────────────────────────────────────┘
```

## Key Components

### 1. The Sysroot (`/opt/freebsd`)
During CI execution, the official FreeBSD release base archive (`base.txz`) is extracted into `/opt/freebsd`. This provides headers, libraries, and C runtime support required when CGO is enabled for FreeBSD targets.

### 2. Clang Toolchain Configuration
Cross-compilation uses Clang targeting FreeBSD explicitly:
```bash
export CGO_ENABLED=1
export CC="clang --target=x86_64-unknown-freebsd14.1 --sysroot=/opt/freebsd"
export GOOS=freebsd
```

### 3. Build-Time Metadata Injection (`ldflags`)
`build.sh` injects git commit hash, exact Go version, build timestamp, and git description tag into the binary via Go linker flags (`-X`), ensuring verifiable and traceable production builds.
