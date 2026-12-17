[English](./README.md) | **简体中文**

# SciForge 2.0 · 面向可复核研究的人机协作工作台

**从一条研究结论，追溯到它用过的数据、代码和审阅意见。**

研究者提出问题，智能体把目标拆成任务，调用本地工具完成分析。研究者确认计划、批准关键操作，并决定采纳结果还是退回修改。SciForge 记录每次交接所用的版本和审阅决定。数据更正后，团队可以查到哪些结论需要重新核对。

[下载安装](./INSTALL.md) · [使用手册](https://agi4sci.github.io/sciforge-docs-v2/) · [科研案例](./docs/CASES.md) · [文档导航](./docs/README.md)

## 特色能力

| 能力 | 如何帮助研究 |
| --- | --- |
| **跨角色科研协作** | 围绕课题目标分工，明确任务输入、交付物和验收标准。成员提交版本化结果，负责人审阅、退回修改或采纳；后续任务沿着已确认的材料推进。总览列出各项目的采纳进度、阻塞任务和等待自己的决定；收件箱把阻塞下游最多、等待最久的决定排在前面。 |
| **飞书群协作**（构建中） | 目前已支持：在项目群 @机器人查询进展、派发任务；私聊时先选项目再提问。机器人可把飞书妙记整理成要点、决议和待办。群回复和需求转 issue 都要归属人在桌面批准后才发出。 |
| **协同云文档** | 内嵌思源编辑器，与对话分屏使用；个人空间与项目空间按账号和成员权限访问。研究记录、评论与结果说明可在同一项目内共同整理。 |
| **科研证据链与独立审查** | 将结论连接到来源位置、数据与文件版本、分析过程和审阅记录。保留审阅快照，提示受上游变化影响的结果，并通过只读审查帮助发现证据缺口。 |
| **工作区数据边界** | 原始数据放在智能体工作区之外。每次工具调用前按数据清单判定，未登记的路径和对象默认拒绝。外发时按内容哈希识别副本：原始和受限数据不外发，非公开的派生数据需记录批准。 |
| **科学工具与实验室资源接入** | 通过领域扩展、插件、Skills 和 MCP 连接分析工具与获授权资源，处理文献、代码、图表、序列、分子和组学数据。桌面应用操作（评估中）可接入 DeepSeek Harness 的 Computer Use 或 Cua Driver，每段操作和每个应用都需用户确认。 |

桌面端承担本地研究与工具执行，云端服务维护项目、成员和交付状态；配置相应服务后，可在飞书或其他手机消息入口查看进度、回应需要人工确认的事项。AI 协调者协助整理计划与进度，正式派单、关键审批和成果采纳由授权负责人确认。

## 科研案例

SciForge 2.0 技术报告用四项研究展示团队如何修复工具、核对测量结果和复查结论。下表按论文附录顺序排列，点击案例名可查看公开材料。

| 附录 | 案例 | 研究发现 |
| --- | --- | --- |
| A | [科研绘图插件的受控自进化](https://github.com/MultiHugo/sciforge-self-evolution) | 多面板绘图漏掉了误差棒。五组配对试验中，有评测反馈时 3 组通过全部公开测试，无反馈时为 1 组。会话内更新将版本就绪时间中位数从 30.97 秒降至 0.93 秒。 |
| B | [蛋白质结构的多模态比对](https://github.com/CPLASF2049/Protein-Modality-Interaction) | 研究者看图定位残基，再用本地脚本比对原子坐标。六个设计中，预测置信度最高的候选与天然结构的 Cα RMSD 为 0.73 Å，另一个候选更接近天然结构，为 0.58 Å。 |
| C | [CUDA RMSNorm 融合算子的加速条件](https://github.com/zx070326-hash/sciforge-lean-cuda-cases/tree/2538d5716c065cb290e8851910da210afb6f1ff5/cuda) | 在 72 种配置下，预先校验输入后重放 CUDA 图，相比 PyTorch 的几何平均加速比为 1.41 倍。若每次调用都校验输入，融合算子在其中 61 种配置下更慢。 |
| D | [胶质母细胞瘤多模态分析的协作复现](https://github.com/jiweichen28-web/sciforge-gbm-team-reproduction) | 两组独立分析对同一区域的富集差值估计相差 0.53 个百分点。交叉审阅发现覆盖率的边界处理不同，统一容差后，两组结果均为 17.41 个百分点。 |

[查看各案例的实验条件、审阅过程和复现版本](./docs/CASES.md)

## 与执行引擎配合

SciForge 支持 **Pi、Codex、Claude Code 和 DeepSeek Harness（DSH）**。执行引擎承担对话、推理和工具执行，SciForge 提供科研工作区、协作协议、统一能力入口与证据审阅界面。

| 接入方式 | SciForge 增加的科研工作流 |
| --- | --- |
| Pi / Codex / Claude Code / DSH | 将本地执行纳入项目分工、交付版本、云文档和跨会话研究记录。 |
| 插件 / Skills / MCP | 将实验室已有工具接入受控能力入口，保留调用、产物和审阅上下文。 |
| 团队办公与业务系统 | 在获授权的接口上衔接材料收集、进度汇总和人工确认；具体系统由相应连接器适配。 |

引擎可在设置中选择。当前公开源码默认选择 Codex，Pi 已有适配入口；可执行程序、模型配置和各引擎支持的操作见[安装说明](./INSTALL.md)。

## 开始使用

体验桌面版可下载 [v0.2.18 Frontier 预发行版](https://github.com/AGI4Sci/SciForge/releases/tag/v0.2.18)，按[安装指南](./INSTALL.md)选择系统并校验文件。要运行当前源码，请执行以下命令。

```bash
git clone https://github.com/AGI4Sci/SciForge.git
cd SciForge
npm ci
npm run dev
```

源码环境需要 **Node.js 22.13+** 和平台原生构建工具。打开本地工作区后，配置执行引擎与模型；团队协作和托管云文档需要可用的云端服务及账号。[完整安装步骤](./INSTALL.md)包括 Windows、macOS、Linux 的发行入口和配置说明。

## 文档与参与

| 入口 | 内容 |
| --- | --- |
| [使用手册](https://agi4sci.github.io/sciforge-docs-v2/) | 入门、功能操作与教程 |
| [能力与架构](./docs/WORKBENCH.md) | 桌面、云端、执行引擎、文档与证据的关系 |
| [案例索引](./docs/CASES.md) | 技术报告对应的公开仓库、固定版本与复现材料 |
| [开发指南](./docs/DEVELOPMENT.zh-CN.md) | 环境、测试、构建和协作约定 |
| [贡献指南](./CONTRIBUTING.md) · [安全策略](./SECURITY.zh-CN.md) | 提交改进与报告安全问题 |

[反馈故障](https://github.com/AGI4Sci/SciForge/issues/new?template=bug_report.yml) · [建议功能](https://github.com/AGI4Sci/SciForge/issues/new?template=feature_request.yml) · [提交科研需求](https://agi4sci.github.io/SciForge/submit/)

这些表单会创建公开 Issue。提交前请移除凭据和未公开的研究数据。安全问题请按[安全策略](./SECURITY.zh-CN.md)私下报告。

本仓维护桌面客户端、领域扩展和共享协议；云端服务单独部署。安装包、公开源码和案例环境可能属于不同版本，复现时请使用案例指定的提交与依赖。

## 许可证

客户端主体采用 [Apache-2.0](./LICENSE)。领域包、插件和第三方资产保留各自声明的许可证；参见 [NOTICE](./NOTICE) 与 [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)。

<a href="https://github.com/AGI4Sci/SciForge/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=AGI4Sci/SciForge" alt="SciForge contributors">
</a>
