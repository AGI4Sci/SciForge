**English** | [简体中文](./README.zh-CN.md)

# SciForge 2.0 · A Workbench for Verifiable Human–Agent Research

**Trace a research claim back to the data, code and review decisions behind it.**

Researchers set a goal. Agents break it into tasks and run analyses with local tools. Researchers confirm the plan, approve consequential actions and decide whether to accept a result or request a revision. SciForge records the versions and decisions at each handoff so the team can identify which conclusions need review when an input changes.

[Install](./INSTALL.en.md) · [User guide](https://agi4sci.github.io/sciforge-docs-v2/) · [Research cases](./docs/CASES.md) · [Documentation index](./docs/README.md)

## What SciForge provides

| Capability | How it helps research |
| --- | --- |
| **Cross-role collaboration** | Define task inputs, deliverables and acceptance criteria around a shared research goal. Contributors submit versioned results; project owners review, request revisions or accept them before downstream work proceeds. An overview shows each project's adoption progress, blocked tasks and the decisions waiting on you; the inbox puts decisions that block the most downstream work, and those waiting longest, first. |
| **Feishu group collaboration** (in progress) | Available so far: mention the bot in a project group to check progress or assign work, or message it privately after choosing a project. The bot can turn Feishu meeting minutes into key points, decisions and to-dos. Group replies and issue drafts are sent only after the owner approves them on the desktop. |
| **Shared cloud documents** | Use the embedded SiYuan editor alongside conversations. Access personal and project spaces through account and membership permissions, and keep research notes, comments and result summaries together. |
| **Evidence chains and independent review** | Connect claims to source locations, data and file versions, analysis records and review decisions. Preserve review snapshots, flag results affected by upstream changes and inspect evidence gaps through read-only review. |
| **Workspace data boundary** | Raw data stays outside the agent workspace. Every tool call is checked against a data manifest before it runs, and unlisted paths and objects are denied by default. Egress checks identify copies by content hash: raw and restricted data never leave, and non-public derived data needs a recorded approval. |
| **Scientific tools and laboratory resources** | Connect analysis tools and authorized resources through domain extensions, plugins, Skills and MCP, working with literature, code, figures, sequences, molecules and omics data. Desktop application control (under evaluation) can use DeepSeek Harness Computer Use or Cua Driver, with each operation and each application confirmed by the user. |

The desktop runs local research and tools; cloud services maintain projects, membership and delivery state. With the corresponding services configured, Feishu or another mobile messaging entry point supports progress checks and human responses. An AI coordinator helps organize plans and progress, while authorized researchers confirm formal assignments, consequential approvals and acceptance.

## Research cases

Four studies in the SciForge 2.0 technical report show how teams repair tools, check measurements and review claims. The cases appear in appendix order. Each title links to the public materials.

| Appendix | Case | Finding |
| --- | --- | --- |
| A | [Controlled self-evolution of a scientific plotting plugin](https://github.com/MultiHugo/sciforge-self-evolution) | Error bars disappeared in multi-panel figures. Across five paired trials, three runs with evaluator feedback passed all public tests, compared with one without feedback. In-session activation cut median version readiness from 30.97 to 0.93 seconds. |
| B | [Multimodal protein structure comparison](https://github.com/CPLASF2049/Protein-Modality-Interaction) | Researchers located a residue visually, then compared atomic coordinates locally. Among six designs, the highest-confidence prediction had a Cα RMSD of 0.73 Å from the native structure. Another design was closer at 0.58 Å. |
| C | [Auditing a fused CUDA RMSNorm speedup](https://github.com/zx070326-hash/sciforge-lean-cuda-cases/tree/2538d5716c065cb290e8851910da210afb6f1ff5/cuda) | Across 72 configurations, CUDA graph replay with prevalidated inputs yielded a geometric mean speedup of 1.41× over PyTorch. When each call validated its inputs, the fused kernel was slower in 61 configurations. |
| D | [Collaborative reproduction of a multimodal glioblastoma analysis](https://github.com/jiweichen28-web/sciforge-gbm-team-reproduction) | Two independent estimates of regional enrichment differed by 0.53 percentage points. Review traced the gap to how the analyses handled coverage near a boundary. With a common tolerance, both estimates reached 17.41 percentage points. |

[Explore the experimental conditions, review decisions and exact versions used in the paper](./docs/CASES.md)

## Working with execution engines

SciForge supports **Pi, Codex, Claude Code and DeepSeek Harness (DSH)**. Engines handle conversation, reasoning and tool execution; SciForge supplies the scientific workspace, collaboration contracts, governed capability access and evidence review interface.

| Integration | Research workflow added by SciForge |
| --- | --- |
| Pi / Codex / Claude Code / DSH | Connect local execution to project assignments, delivery versions, shared documents and research records across sessions. |
| Plugins / Skills / MCP | Integrate existing laboratory tools through governed capabilities, retaining calls, outputs and review context. |
| Team and business systems | Connect authorized interfaces for material collection, progress summaries and human decisions through system-specific connectors. |

Select an engine in settings. The current public source defaults to Codex and includes a Pi adapter. See [installation](./INSTALL.en.md) for executable discovery, model configuration and runtime support.

## Get started

For a packaged build, see the [v0.2.18 Frontier pre-release](https://github.com/AGI4Sci/SciForge/releases/tag/v0.2.18) and [download checks](./INSTALL.en.md). To run the current source, use the following commands.

```bash
git clone https://github.com/AGI4Sci/SciForge.git
cd SciForge
npm ci
npm run dev
```

Source builds require **Node.js 22.13+** and platform-native build tools. Open a local workspace and configure an execution engine and model. Team collaboration and managed cloud notes require a reachable service and account. See the [installation guide](./INSTALL.en.md) for Windows, macOS and Linux download and setup details.

## Documentation and contributions

| Entry | Contents |
| --- | --- |
| [User guide](https://agi4sci.github.io/sciforge-docs-v2/) | Getting started, feature walkthroughs and tutorials |
| [Capabilities and architecture](./docs/WORKBENCH.en.md) | How the desktop, cloud, engines, documents and evidence fit together |
| [Case index](./docs/CASES.md) | Public repositories, pinned versions and reproduction materials for the technical report |
| [Development guide](./docs/DEVELOPMENT.md) | Setup, testing, builds and collaboration |
| [Contribution guide](./docs/CONTRIBUTING.md) · [Security policy](./SECURITY.md) | Propose improvements and report vulnerabilities |

[Report a bug](https://github.com/AGI4Sci/SciForge/issues/new?template=bug_report.yml) · [Suggest a feature](https://github.com/AGI4Sci/SciForge/issues/new?template=feature_request.yml) · [Describe a research need](https://agi4sci.github.io/SciForge/submit/)

These forms create public issues. Remove credentials and unpublished data. Report security concerns privately through the [security policy](./SECURITY.md).

This repository maintains the desktop client, domain extensions and shared contracts; cloud services are deployed separately. Installers, public source and case environments may use different versions. Reproduce each study with its specified commit and dependencies.

## License

The client uses [Apache-2.0](./LICENSE). Domain packages, plugins and third-party assets retain their declared licenses; see [NOTICE](./NOTICE) and [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md).

<a href="https://github.com/AGI4Sci/SciForge/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=AGI4Sci/SciForge" alt="SciForge contributors">
</a>
