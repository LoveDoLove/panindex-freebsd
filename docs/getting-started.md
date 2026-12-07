# Getting Started with PanIndex FreeBSD

This guide covers how to set up, build, and deploy PanIndex on FreeBSD using this repository.

## Prerequisites

To build PanIndex locally from this repository, ensure your build host (Linux or macOS with Clang) has:
- **Go** (latest stable release)
- **Clang** (with cross-compilation support)
- **Wget / Git / Gawk / Tar**
- Root or `sudo` privileges to set up the FreeBSD sysroot.

## Local Build Guide

1. **Clone the repository:**
   ```bash
   git clone https://github.com/LoveDoLove/panindex-freebsd.git
   cd panindex-freebsd
   ```

2. **Prepare the FreeBSD Sysroot:**
   Download and extract the FreeBSD base sysroot into `/opt/freebsd`:
   ```bash
   sudo mkdir -p /opt/freebsd
   wget -q https://download.freebsd.org/releases/amd64/15.1-RELEASE/base.txz
   sudo tar -xf base.txz -C /opt/freebsd
   ```

3. **Run the Build Script:**
   The `build.sh` script automatically fetches the latest upstream PanIndex source and compiles it for FreeBSD:
   ```bash
   bash build.sh
   ```

4. **Locate the Binary:**
   The compiled FreeBSD binary will be located at `PanIndex/PanIndex`.

## Deployment on FreeBSD

1. Transfer the binary to your FreeBSD target server.
2. Configure your configuration file (or environment variables) as per [Upstream PanIndex Documentation](https://github.com/px-org/PanIndex).
3. Set up a service manager (e.g., FreeBSD `rc.d` script or `sysrc`) to run PanIndex as a daemon.
