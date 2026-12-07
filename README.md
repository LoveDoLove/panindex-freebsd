<a id="readme-top"></a>

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![License][license-shield]][license-url]
[![Trendshift][trendshift-shield]][trendshift-url]

<br />
<div align="center">
  <a href="https://github.com/LoveDoLove/panindex-freebsd">
    <img src="images/logo.png" alt="PanIndex FreeBSD Logo" width="80" height="80">
  </a>

<h3 align="center">PanIndex FreeBSD</h3>

  <p align="center">
    High-performance FreeBSD build, cross-compilation, and release automation harness for PanIndex.
    <br />
    <a href="docs/whitepaper.md"><strong>Explore Whitepaper »</strong></a>
    <br />
    <br />
    <a href="docs/getting-started.md">Getting Started</a>
    &middot;
    <a href="https://github.com/LoveDoLove/panindex-freebsd/issues/new?labels=bug&template=bug-report---.md">Report Bug</a>
    &middot;
    <a href="https://github.com/LoveDoLove/panindex-freebsd/issues/new?labels=enhancement&template=feature-request---.md">Request Feature</a>
  </p>
  <p align="center">
    <a href="README_zh-CN.md">简体中文</a> | <strong>English</strong>
  </p>
</div>

---

## About The Project

**PanIndex FreeBSD** is an enterprise-grade automated cross-compilation and release engineering harness designed to bring [PanIndex](https://github.com/px-org/PanIndex)—a lightning-fast file indexing and sharing platform—natively to the **FreeBSD** ecosystem. 

While PanIndex delivers exceptional file browsing and indexing performance, deploying it on production FreeBSD servers requires robust CGO cross-compilation toolchains, precise sysroot management, and continuous release automation. This project bridges that gap.

### Core Features

- 🚀 **Automated FreeBSD Releases:** Daily CI pipelines (`.github/workflows/build.yml`) automatically fetch the latest upstream PanIndex releases, cross-compile for FreeBSD 15.1+, and publish production binaries.
- ⚙️ **Precise Clang Sysroot Integration:** Fully supports CGO cross-compilation from Linux runners to FreeBSD using isolated base sysroots (`/opt/freebsd`).
- 🔍 **Build Metadata Traceability:** Automatically injects precise Git commit SHAs, exact Go versions, build timestamps, and tags into binary `ldflags`.
- 📖 **Comprehensive Documentation:** Fully structured technical guides, architecture deep-dives, and dual-language whitepapers under `docs/`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Quick Start

### Prerequisites
- Go 1.21+
- Clang with cross-compilation target support
- FreeBSD base sysroot (`base.txz`)

### Local Build
```bash
# Clone the repository
git clone https://github.com/LoveDoLove/panindex-freebsd.git
cd panindex-freebsd

# Set up FreeBSD sysroot (Linux host example)
sudo mkdir -p /opt/freebsd
wget -q https://download.freebsd.org/releases/amd64/15.1-RELEASE/base.txz
sudo tar -xf base.txz -C /opt/freebsd

# Run the build script
bash build.sh
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Documentation

Explore our structured documentation suite in the `docs/` directory:
- [Getting Started Guide](docs/getting-started.md)
- [Architecture & Cross-Compilation](docs/architecture.md)
- [Project Whitepaper (Bilingual)](docs/whitepaper.md)
- [AI Agent Guidelines](AGENTS.md)

<p align="right">(<a href="#readme-top">back to top</a>)</p>


## Contributing

Contributions, bug reports, and feature requests are welcome! 
1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## License

Distributed under the MIT License. See `LICENSE` for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Acknowledgments

- [PanIndex Upstream](https://github.com/px-org/PanIndex)
- [FreeBSD Project](https://www.freebsd.org)
- [GitHub Actions](https://github.com/features/actions)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
[contributors-shield]: https://img.shields.io/github/contributors/LoveDoLove/panindex-freebsd.svg?style=for-the-badge
[contributors-url]: https://github.com/LoveDoLove/panindex-freebsd/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/LoveDoLove/panindex-freebsd.svg?style=for-the-badge
[forks-url]: https://github.com/LoveDoLove/panindex-freebsd/network/members
[stars-shield]: https://img.shields.io/github/stars/LoveDoLove/panindex-freebsd.svg?style=for-the-badge
[stars-url]: https://github.com/LoveDoLove/panindex-freebsd/stargazers
[issues-shield]: https://img.shields.io/github/issues/LoveDoLove/panindex-freebsd.svg?style=for-the-badge
[issues-url]: https://github.com/LoveDoLove/panindex-freebsd/issues
[license-shield]: https://img.shields.io/github/license/LoveDoLove/panindex-freebsd.svg?style=for-the-badge
[license-url]: https://github.com/LoveDoLove/panindex-freebsd/blob/main/LICENSE
[trendshift-shield]: https://img.shields.io/badge/Trendshift-Trending-blue?style=for-the-badge&logo=trending
[trendshift-url]: https://trendshift.io
