[简体中文](./README.md) | **English**

# SciForge · An Agent Workbench for Scientific Research

**Advance research that takes days, involves multiple contributors, and needs results others can check.**

SciForge brings agent execution, cross-role collaboration, shared cloud documents and scientific evidence review into one workbench. Researchers set goals, confirm assignments and review deliveries. Agents use tools, run analyses and organize results; subsequent work continues from the recorded materials and review decisions.

[Download](https://github.com/AGI4Sci/SciForge/releases) · [User guide](https://agi4sci.github.io/sciforge-docs-v2/) · [Research cases](./docs/CASES.md) · [Build from source](./INSTALL.en.md)

## What SciForge provides

| Capability | How it helps research |
| --- | --- |
| **Cross-role collaboration** | Define task inputs, deliverables and acceptance criteria around a shared research goal. Contributors submit versioned results; project owners review, request revisions or accept them before downstream work proceeds. |
| **Shared cloud documents** | Use the embedded SiYuan editor alongside conversations. Access personal and project spaces through account and membership permissions, and keep research notes, comments and result summaries together. |
| **Evidence chains and independent review** | Connect claims to source locations, data and file versions, analysis records and review decisions. Preserve review snapshots, flag results affected by upstream changes and inspect evidence gaps through read-only review. |
| **Scientific tools and laboratory resources** | Connect analysis tools and authorized resources through domain extensions, plugins, Skills and MCP, working with literature, code, figures, sequences, molecules and omics data. |

The desktop runs local research and tools; cloud services maintain projects, membership and delivery state. With the corresponding services configured, a mobile messaging entry point supports progress checks and human responses. An AI coordinator helps organize plans and progress, while authorized researchers confirm formal assignments, consequential approvals and acceptance.

## From a question to a reviewable delivery

1. **Define the study**: agree on goals, input materials, roles and acceptance criteria.
2. **Execute by role**: work in separate workspaces and submit methods, results and versioned artifacts.
3. **Review together**: check claims against materials, request specific revisions and inspect the next delivery.
4. **Accept and continue**: retain accepted results, evidence and review history for subsequent tasks.

## Working with execution engines

SciForge supports **Pi, Codex, Claude Code and DeepSeek Harness (DSH)**. Engines handle conversation, reasoning and tool execution; SciForge supplies the scientific workspace, collaboration contracts, governed capability access and evidence review interface.

| Integration | Research workflow added by SciForge |
| --- | --- |
| Pi / Codex / Claude Code / DSH | Connect local execution to project assignments, delivery versions, shared documents and research records across sessions. |
| Plugins / Skills / MCP | Integrate existing laboratory tools through governed capabilities, retaining calls, outputs and review context. |
| Team and business systems | Connect authorized interfaces for material collection, progress summaries and human decisions through system-specific connectors. |

Select an engine in settings. The current public source defaults to Codex and includes a Pi adapter. See [installation](./INSTALL.en.md) for executable discovery, model configuration and runtime support.

## Research cases

The current technical report contains seven collaborative studies and a plotting capability evolution experiment. Appendices A–H provide reviewable materials showing how review changed an analysis, proof or interpretation.

| Appendix | Case | Key process | Public materials |
| --- | --- | --- | --- |
| A | **Plotting capability evolution and centralized feedback** | Candidate revision, evaluation, human approval, in-session activation and rollback, with a server feedback workflow. | [Materials](https://github.com/MultiHugo/sciforge-self-evolution/tree/b30c64821a435a3eedf4e35bb5a28a1ae12b5188) |
| B | **TISSUE spatial transcriptomics intervals** | Freeze the split, correct feature leakage identified in review, then deliver coverage and differential analysis. | [Materials](https://github.com/ClaudiaW124/sciforge-tissue-dataset7-intervals) |
| C | **Pediatric sepsis: bulk and single-cell analysis** | Connect candidate screening, revised input checks and single-cell profiling through three-role handoffs. | [Materials](https://github.com/jiweichen28-web/sciforge-transcriptomics-singlecell/tree/5c8474a) |
| D | **Heart Disease cohort collaboration** | Share local baselines and use cross-review to investigate the VA accuracy–AUROC discrepancy. | [Materials](https://github.com/MultiHugo/sciforge-heart-disease-collaboration/tree/f5a20783505fa179e3cdbeb756f6ed0e594e7784) |
| E | **Small-molecule prioritization for Alzheimer’s disease** | Hand off literature, activity models and ADMET risk assessments, recording a concrete screening-rule adjustment. | [Materials](https://github.com/CPLASF2049/sciforge-ad-smallmolecule/tree/75dc5ac) |
| F | **Lean proof of two-pass stable sorting** | Progress from finite tests to a proof for arbitrary inputs, followed by independent recompilation. | [Materials](https://github.com/zx070326-hash/sciforge-lean-cuda-cases/tree/2538d5716c065cb290e8851910da210afb6f1ff5/lean) |
| G | **CUDA RMSNorm optimization** | Separate invocation preparation from GPU execution and qualify performance claims through review. | [Materials](https://github.com/zx070326-hash/sciforge-lean-cuda-cases/tree/2538d5716c065cb290e8851910da210afb6f1ff5/cuda) |
| H | **Three-role GBM-Space computational reproduction** | Coordinate single-nucleus, spatial pathology and clone analyses using versioned dictionaries and independent recomputation. | [Materials](https://github.com/jiweichen28-web/sciforge-gbm-team-reproduction) |

The [case index and pinned versions](./docs/CASES.md) link to result summaries, reproduction instructions and SVG figures. [Earlier demonstrations](./docs/LEGACY_CASES.md) preserve studies including gene discovery and protein design.

## Get started

Choose an installer for your platform from [Releases](https://github.com/AGI4Sci/SciForge/releases), or run from source:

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

Contributions of analysis tools, scientific previews, Skills, runtime adapters, reproducible cases and documentation are welcome. Submit research needs through the [request form](https://agi4sci.github.io/SciForge/submit/); confirmed submissions become public GitHub issues, so use information suitable for publication.

This repository maintains the desktop client, domain extensions and shared contracts; cloud services are deployed separately. Installers, public source and case environments may use different versions. Reproduce each study with its specified commit and dependencies.

## License

The client uses [Apache-2.0](./LICENSE). Domain packages, plugins and third-party assets retain their declared licenses; see [NOTICE](./NOTICE) and [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md).

<a href="https://github.com/AGI4Sci/SciForge/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=AGI4Sci/SciForge" alt="SciForge contributors">
</a>
