# Installation and first use

[简体中文](./INSTALL.md) · [Overview](./README.en.md)

## Download an installer

[v0.2.18 Frontier](https://github.com/AGI4Sci/SciForge/releases/tag/v0.2.18) is a **pre-release**. GitHub’s Latest badge can point to an older build. Check the tag and release notes on the [Releases page](https://github.com/AGI4Sci/SciForge/releases) before downloading. For the current development version, run the source from `main`.

| Platform | Installer |
| --- | --- |
| Windows x64 | [SciForge-0.2.18-win-x64.exe](https://github.com/AGI4Sci/SciForge/releases/download/v0.2.18/SciForge-0.2.18-win-x64.exe) |
| macOS · Apple Silicon | [SciForge-0.2.18-mac-arm64.dmg](https://github.com/AGI4Sci/SciForge/releases/download/v0.2.18/SciForge-0.2.18-mac-arm64.dmg) |
| macOS · Intel | [SciForge-0.2.18-mac-x64.dmg](https://github.com/AGI4Sci/SciForge/releases/download/v0.2.18/SciForge-0.2.18-mac-x64.dmg) |
| Linux x86_64 | [SciForge-0.2.18-linux-x86_64.AppImage](https://github.com/AGI4Sci/SciForge/releases/download/v0.2.18/SciForge-0.2.18-linux-x86_64.AppImage) |

### Verify your download

For v0.2.18, the Windows installer is unsigned and the macOS builds are ad hoc signed and unnotarized. In your download folder, run the command for your file. Compare the output with the matching entry in [SHA256SUMS-windows.txt](https://github.com/AGI4Sci/SciForge/releases/download/v0.2.18/SHA256SUMS-windows.txt) or [SHA256SUMS.txt](https://github.com/AGI4Sci/SciForge/releases/download/v0.2.18/SHA256SUMS.txt) for macOS and Linux. If the values differ, stop and download the file again.

| Platform | SHA-256 command |
| --- | --- |
| Windows PowerShell | `(Get-FileHash -Algorithm SHA256 SciForge-0.2.18-win-x64.exe).Hash` |
| macOS · Apple Silicon | `shasum -a 256 SciForge-0.2.18-mac-arm64.dmg` |
| macOS · Intel | `shasum -a 256 SciForge-0.2.18-mac-x64.dmg` |
| Linux x86_64 | `sha256sum SciForge-0.2.18-linux-x86_64.AppImage` |

## Run from source

Use **Node.js 22.13+**, npm, Git and platform-native build tools, matching the root `package.json` engine requirement. Dependencies such as Electron and node-pty may download artifacts or compile native modules; do not skip installation lifecycle scripts.

```bash
git clone https://github.com/AGI4Sci/SciForge.git
cd SciForge
npm ci
npm run dev
```

## First configuration

1. Open a local workspace and choose the directory for your research.
2. Select Pi, Codex, Claude Code or DSH in settings. The current public source defaults to Codex. Pi uses a discoverable `pi` command or an explicit executable path. The selected engine needs an available executable and its model or login configuration.
3. Configure a model provider and API key as needed. AI rewriting inside the note editor uses the local Model Router's API text-model configuration; provider keys are not handed to the shared note server.
4. For team collaboration or managed cloud notes, configure the service operator's endpoint and sign in. Custom SiYuan services are configured separately in cloud settings.

Local use does not require a cloud account. `.env.local` is optional: use [`.env.local.example`](./.env.local.example) when configuring service endpoints through environment variables, and never commit credentials.

## Try a local task

In an empty workspace, save the following as `measurements.csv`. Start a conversation in that workspace and ask the selected engine to read the file, report the number of observations and calculate the mean of `value` without editing the file.

```csv
sample,value
A,10
B,14
C,18
```

Expect **3 observations** and a **mean of 14**. If the file cannot be found, check the workspace directory and file access. If the conversation fails to start, check the engine executable and its authentication. This task requires no SciForge cloud account.

## Development checks

```bash
npm run typecheck
npm test
npm run build
```

See the [development guide](./docs/DEVELOPMENT.md) for prerequisites and lifecycle builds.

Continue with the [user guide](https://agi4sci.github.io/sciforge-docs-v2/) or the [case index](./docs/CASES.md) for research reproduction.
