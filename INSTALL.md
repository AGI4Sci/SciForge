# 安装与最小使用

[English](./INSTALL.en.md) · [首页](./README.zh-CN.md)

## 下载安装包

[v0.2.18 Frontier](https://github.com/AGI4Sci/SciForge/releases/tag/v0.2.18) 是**预发行版**。GitHub 的 Latest 标记可能指向更早的版本，下载前请在[全部发行版](https://github.com/AGI4Sci/SciForge/releases)中核对版本号和发行说明。要体验开发中的功能，可以按下文从 `main` 源码启动。

| 平台 | 安装包 |
| --- | --- |
| Windows x64 | [SciForge-0.2.18-win-x64.exe](https://github.com/AGI4Sci/SciForge/releases/download/v0.2.18/SciForge-0.2.18-win-x64.exe) |
| macOS · Apple Silicon | [SciForge-0.2.18-mac-arm64.dmg](https://github.com/AGI4Sci/SciForge/releases/download/v0.2.18/SciForge-0.2.18-mac-arm64.dmg) |
| macOS · Intel | [SciForge-0.2.18-mac-x64.dmg](https://github.com/AGI4Sci/SciForge/releases/download/v0.2.18/SciForge-0.2.18-mac-x64.dmg) |
| Linux x86_64 | [SciForge-0.2.18-linux-x86_64.AppImage](https://github.com/AGI4Sci/SciForge/releases/download/v0.2.18/SciForge-0.2.18-linux-x86_64.AppImage) |

### 校验下载文件

v0.2.18 的 Windows 安装包未签名，macOS 安装包采用临时签名，未经公证。在下载目录运行对应的命令，按文件名比对校验值。Windows 使用 [SHA256SUMS-windows.txt](https://github.com/AGI4Sci/SciForge/releases/download/v0.2.18/SHA256SUMS-windows.txt)，macOS 和 Linux 使用 [SHA256SUMS.txt](https://github.com/AGI4Sci/SciForge/releases/download/v0.2.18/SHA256SUMS.txt)。如结果不同，请停止安装并重新下载。

| 平台 | SHA-256 校验命令 |
| --- | --- |
| Windows PowerShell | `(Get-FileHash -Algorithm SHA256 SciForge-0.2.18-win-x64.exe).Hash` |
| macOS · Apple Silicon | `shasum -a 256 SciForge-0.2.18-mac-arm64.dmg` |
| macOS · Intel | `shasum -a 256 SciForge-0.2.18-mac-x64.dmg` |
| Linux x86_64 | `sha256sum SciForge-0.2.18-linux-x86_64.AppImage` |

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

## 试跑一个本地任务

在空工作区新建 `measurements.csv`，写入下方内容。在该工作区发起对话，输入“请读取 measurements.csv，告诉我有几条观测记录，计算 value 列的平均值，保持文件原样。”

```csv
sample,value
A,10
B,14
C,18
```

预期得到 **3 条观测记录**，**平均值为 14**。如果找不到文件，检查工作区目录和读取权限。如果对话无法启动，检查执行引擎路径和登录或模型配置。此任务无需登录 SciForge 云端。

## 开发验证

```bash
npm run typecheck
npm test
npm run build
```

各命令的前置构建与环境要求见[开发指南](./docs/DEVELOPMENT.zh-CN.md)。

更多操作说明见[使用手册](https://agi4sci.github.io/sciforge-docs-v2/)，研究复现请从[案例索引](./docs/CASES.md)进入。
