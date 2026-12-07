# OpenSpec-Docs-zh

> [OpenSpec](https://github.com/Fission-AI/OpenSpec) 官方文档的**中文翻译在线版本**。
> 提供完整的单页可交互文档，并对部分英文专有术语进行了本地化调整，以便中文读者更易理解和上手。

[![官方仓库](https://img.shields.io/badge/upstream-Fission--AI%2FOpenSpec-6366f1?style=flat-square&logo=github)](https://github.com/Fission-AI/OpenSpec)
[![本项目](https://img.shields.io/badge/本项目-radebit%2FOpenSpec--Docs--zh-8b5cf6?style=flat-square&logo=github)](https://github.com/radebit/OpenSpec-Docs-zh)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](https://github.com/Fission-AI/OpenSpec/blob/main/LICENSE)

---

## 在线预览

- **在线文档**：[https://openspec.radebit.com](https://openspec.radebit.com)
- **GitHub Pages**：[https://radebit.github.io/OpenSpec-Docs-zh](https://radebit.github.io/OpenSpec-Docs-zh)
- **本地预览**：克隆仓库后启动静态服务（见下方[本地运行](#本地运行)），不要直接双击打开 HTML

![页面预览](assets/home-page.jpg)

---

## 项目结构

```
OpenSpec-Docs-zh/
├── index.html              # 主入口（约 450 行，精简骨架）
├── styles.css              # AI 科技风格样式
├── script.js               # 交互脚本（粒子背景、动态加载、侧边栏等）
├── sections/               # 按章节拆分的内容文件（动态加载）
│   ├── getting-started.html # 安装指南 + 快速开始
│   ├── concepts.html       # 核心概念（规范/变更/产物/Delta/Schema）
│   ├── commands.html       # 工作流技能参考与工具调用方式
│   ├── cli.html            # CLI 终端命令参考
│   ├── advanced.html       # 工作流/定制化/支持工具/多语言/贡献
│   ├── practice-guide.html # 实战指南（深入理解/最佳实践/从零开始/FAQ）
│   └── about.html          # 关于文档 + 更新历史
├── assets/                 # 图片资源
│   ├── home-page.jpg       # 页面预览截图
│   ├── openspec_bg.png
│   ├── openspec_dashboard.png
│   ├── openspec_pixel_dark.svg
│   └── openspec_pixel_light.svg
└── README.md               # 本文件
```

> **注意**：`sections/` 目录下的文件通过 `fetch` 动态加载，需通过 HTTP/HTTPS 服务访问（直接双击打开 HTML 文件会因浏览器跨域限制导致内容无法加载）。

---

## 文档内容

涵盖 OpenSpec 官方所有核心文档的中文翻译：

| 章节 | 对应官方原文 |
|------|-------------|
| 项目概览 & 设计哲学 | `README.md` |
| 安装指南 | `docs-lab/start/installation.md` |
| 快速开始 | `docs-lab/start/setup.md`、`docs-lab/start/quickstart.md` |
| 核心概念（规范/变更/产物/Delta/Schema/Store/Workset） | `docs-lab/guides/concepts.md`、`docs-lab/multi-repo/`、`docs-lab/reference/schemas/` |
| 工作流技能与工具调用方式 | `docs-lab/reference/skills.md`、`src/core/profiles.ts` |
| CLI 终端命令参考 | `docs-lab/reference/cli.md` |
| 工作流模式 | `docs-lab/reference/skills.md`、`src/core/templates/workflows/` |
| 自定义配置与生命周期动作 | `docs-lab/customize/`、`docs-lab/reference/configuration/config-yaml.md` |
| 支持的 AI 工具（含通用 skills 目录） | `docs-lab/reference/supported-tools.md`、`src/core/config.ts` |
| 多语言支持 | `docs-lab/customize/project-config.md`、`src/core/init.ts` |
| 实战指南 | 社区补充内容 |
| 关于文档 & 更新历史 | 社区维护 |

---

## 与官方文档的关系

- 本项目基于官方英文文档翻译整理，**为独立社区项目，非官方出品**
- 当前同步至官方版本：**v2.3.0**（2026-12-07 更新）
- 内容涵盖独立安装、全局与项目技能、路由入口、生命周期动作、Store / Workset（Beta）、更新预览和工具集成
- core profile：`propose`、`explore`、`apply`、`update`、`sync`、`archive`，非空工作流集合另含 `openspec` 路由技能
- 部分技术术语进行了本地化处理，例如：
  - `Source of Truth` → 权威基准
  - `Brownfield Development` → 存量项目开发
  - `Artifact` → 产物
- 文档内容会随官方版本迭代**定期更新同步**

官方资源：

- 官方仓库：[github.com/Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec)
- 官方 Discord：[discord.gg/YctCnvvshC](https://discord.gg/YctCnvvshC)

---

## 本地运行

无需任何构建工具，纯静态文件，启动服务即可：

```bash
# 方式一：Python 3（推荐，无需安装额外依赖）
git clone https://github.com/radebit/OpenSpec-Docs-zh.git
cd OpenSpec-Docs-zh
python3 -m http.server 8080
# 浏览器访问 http://localhost:8080
```

```bash
# 方式二：Node.js
npx serve .
```

如果从 OpenSpec 源码仓库预览本站：

```bash
python3 -m http.server 8080 --bind 127.0.0.1 --directory html-doc
```

浏览器访问 `http://localhost:8080`。

---

## 部署到 GitHub Pages

1. Fork 本仓库或 push 到你的 GitHub
2. 进入仓库 **Settings → Pages**
3. Source 选择 `main` 分支，目录选择 `/ (root)`
4. 保存后访问 `https://<your-username>.github.io/OpenSpec-Docs-zh`

---

## 参与贡献

欢迎任何形式的贡献，一起让中文文档更完善：

- **文档勘误**：发现翻译错误或表述不准确，欢迎提 [Issue](https://github.com/radebit/OpenSpec-Docs-zh/issues)
- **内容补充**：有实战经验、使用技巧或示例想分享，欢迎提 PR
- **术语建议**：对某个术语的本地化译法有更好建议，欢迎在 Issue 中讨论

---

## 免责声明

本项目为独立社区翻译项目，与 Fission AI 官方团队无任何关联。OpenSpec 的所有权利归属于 [Fission AI](https://github.com/Fission-AI) 及其贡献者，遵循 [MIT 协议](https://github.com/Fission-AI/OpenSpec/blob/main/LICENSE)。

---

## License

本翻译文档同样遵循 [MIT License](https://github.com/Fission-AI/OpenSpec/blob/main/LICENSE)。
