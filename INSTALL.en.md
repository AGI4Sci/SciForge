# Installation and first use

[简体中文](./INSTALL.md) · [Overview](./README.en.md)

## Download an installer

Choose your operating system and architecture from [GitHub Releases](https://github.com/AGI4Sci/SciForge/releases). The current public release, `v0.2.18`, provides:

| Platform | File |
| --- | --- |
| Windows x64 | `SciForge-0.2.18-win-x64.exe` |
| macOS Apple Silicon / Intel | `SciForge-0.2.18-mac-arm64.dmg` / `SciForge-0.2.18-mac-x64.dmg` |
| Linux x86_64 | `SciForge-0.2.18-linux-x86_64.AppImage` |

Consult the [release page](https://github.com/AGI4Sci/SciForge/releases/tag/v0.2.18) for installation notes and checksums. This Windows release is unsigned and may display an unknown-publisher prompt. Release packages and `main` may contain different capabilities.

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

## Development checks

```bash
npm run typecheck
npm test
npm run build
```

These are development commands, not a claim of fresh cross-platform installation validation for each documentation change. See the [development guide](./docs/DEVELOPMENT.md) for prerequisites and lifecycle builds.

Continue with the [user guide](https://agi4sci.github.io/sciforge-docs-v2/) or the [case index](./docs/CASES.md) for research reproduction.
