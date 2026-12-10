# 安装与最小使用

[English](./INSTALL.en.md) · [首页](./README.md)

## 下载安装包

从 [GitHub Releases](https://github.com/AGI4Sci/SciForge/releases) 选择对应系统和架构的安装包。当前公开发行版 `v0.2.18` 提供：

| 系统 | 文件 |
| --- | --- |
| Windows x64 | `SciForge-0.2.18-win-x64.exe` |
| macOS Apple Silicon / Intel | `SciForge-0.2.18-mac-arm64.dmg` / `SciForge-0.2.18-mac-x64.dmg` |
| Linux x86_64 | `SciForge-0.2.18-linux-x86_64.AppImage` |

安装说明、文件校验值与后续版本以[发行页](https://github.com/AGI4Sci/SciForge/releases/tag/v0.2.18)为准。Windows 此版本未做正式代码签名，系统可能提示未知发布者。发行包与 `main` 源码并不一定具有相同功能。

## 从源码启动

需要 **Node.js 22.13+**、npm、Git 和当前系统的原生构建工具，与根目录 `package.json` 的 `engines` 要求一致。Electron、node-pty 等依赖可能下载制品或编译原生模块；安装时不要跳过生命周期脚本。

```bash
git clone https://github.com/AGI4Sci/SciForge.git
cd SciForge
npm ci
npm run dev
```

## 首次配置

1. 打开本地工作区，选择用于研究的目录。
2. 在设置中选择执行引擎：Pi、Codex、Claude Code 或 DSH。当前公开源码默认使用 Codex；Pi 通过可发现的 `pi` 命令或显式可执行路径接入。所选引擎需要可用的程序与对应模型或登录配置。
3. 按需配置模型提供方和 API 密钥。编辑器内的 AI 改写使用本机 Model Router 的 API 文本模型配置，密钥不会交给共享笔记服务器。
4. 需要团队协作或托管云笔记时，配置服务管理方提供的地址并登录。自建思源服务在云服务设置中单独配置。

本地客户端不要求云端账号。`.env.local` 也是可选项：需要通过环境变量设置服务地址时，参考 [`.env.local.example`](./.env.local.example)，不要将凭据提交到仓库。

## 开发验证

```bash
npm run typecheck
npm test
npm run build
```

以上是开发检查命令，不代表每次文档更新都重新做过全平台安装验收。各命令的前置构建与环境要求见[开发指南](./docs/DEVELOPMENT.zh-CN.md)。

更多操作说明见[使用手册](https://agi4sci.github.io/sciforge-docs-v2/)，研究复现请从[案例索引](./docs/CASES.md)进入。
