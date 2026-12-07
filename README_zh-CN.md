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
    面向 PanIndex 的高性能 FreeBSD 交叉编译、构建与自动化发布工程体系。
    <br />
    <a href="docs/whitepaper.md"><strong>探索项目白皮书 »</strong></a>
    <br />
    <br />
    <a href="docs/getting-started.md">快速上手</a>
    &middot;
    <a href="https://github.com/LoveDoLove/panindex-freebsd/issues/new?labels=bug&template=bug-report---.md">报告 Bug</a>
    &middot;
    <a href="https://github.com/LoveDoLove/panindex-freebsd/issues/new?labels=enhancement&template=feature-request---.md">提出新特性</a>
  </p>
  <p align="center">
    <strong>简体中文</strong> | <a href="README.md">English</a>
  </p>
</div>

---

## 关于项目

**PanIndex FreeBSD** 是一个企业级的自动化交叉编译与发布工程项目，旨在将 [PanIndex](https://github.com/px-org/PanIndex)（一款极速的文件索引与分享平台）无缝带入 **FreeBSD** 生态系统。

虽然 PanIndex 提供了卓越的文件浏览与索引性能，但在生产级 FreeBSD 服务器上部署时，往往需要强大的 CGO 交叉编译工具链、精准的 sysroot 管理以及持续集成发布自动化。本项目正是为此而生。

### 核心功能

- 🚀 **自动化 FreeBSD 发布：** 每日定时 CI 工作流（`.github/workflows/build.yml`）自动同步上游 PanIndex 最新版本，针对 FreeBSD 15.1+ 进行交叉编译并发布生产级二进制文件。
- ⚙️ **精准 Clang Sysroot 集成：** 通过隔离的系统根目录（`/opt/freebsd`），完美支持从 Linux 运行器到 FreeBSD 的 CGO 交叉编译。
- 🔍 **构建元数据可追溯：** 自动将 Git 提交哈希、准确的 Go 版本、构建时间戳及标签注入二进制文件的 `ldflags` 中。
- 📖 **完善的文档体系：** 在 `docs/` 目录下提供结构清晰的技术指南、架构深度解析与双语白皮书。

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## 快速上手

### 前置条件
- Go 1.21+
- 支持交叉编译目标的 Clang
- FreeBSD 基础根目录 (`base.txz`)

### 本地构建
```bash
# 克隆仓库
git clone https://github.com/LoveDoLove/panindex-freebsd.git
cd panindex-freebsd

# 准备 FreeBSD sysroot（Linux 宿主机示例）
sudo mkdir -p /opt/freebsd
wget -q https://download.freebsd.org/releases/amd64/15.1-RELEASE/base.txz
sudo tar -xf base.txz -C /opt/freebsd

# 运行构建脚本
bash build.sh
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## 文档指引

欢迎查阅 `docs/` 目录下的完整文档：
- [快速上手指南](docs/getting-started.md)
- [架构设计与交叉编译](docs/architecture.md)
- [双语白皮书](docs/whitepaper.md)
- [AI Agent 开发指引](AGENTS.md)

<p align="right">(<a href="#readme-top">back to top</a>)</p>


## 参与贡献

欢迎贡献代码、报告 Bug 或提出新特性建议！
1. Fork 本仓库
2. 创建您的特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交您的修改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## 许可证

本项目采用 MIT 许可证发布。详见 `LICENSE` 文件。

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## 致谢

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
