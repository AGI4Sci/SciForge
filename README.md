**简体中文** | [English](./README.en.md)

# SciForge · 面向科研的智能体工作台

**推进耗时数天、多人配合、结果需要复核的复杂研究。**

SciForge 把 AI 执行、跨角色协作、协同云文档和科研证据审查放进同一工作台。研究者确定目标、确认分工并审阅交付；智能体调用工具、运行分析、整理结果，下一轮研究从已记录的材料与审阅意见继续。

[下载安装](https://github.com/AGI4Sci/SciForge/releases) · [使用手册](https://agi4sci.github.io/sciforge-docs-v2/) · [科研案例](./docs/CASES.md) · [源码安装](./INSTALL.md) · [English](./README.en.md)

## 特色能力

| 能力 | 如何帮助研究 |
| --- | --- |
| **跨角色科研协作** | 围绕课题目标分工，明确任务输入、交付物和验收标准。成员提交版本化结果，负责人审阅、退回修改或采纳；后续任务沿着已确认的材料推进。 |
| **协同云文档** | 内嵌思源编辑器，与对话分屏使用；个人空间与项目空间按账号和成员权限访问。研究记录、评论与结果说明可在同一项目内共同整理。 |
| **科研证据链与独立审查** | 将结论连接到来源位置、数据与文件版本、分析过程和审阅记录。保留审阅快照，提示受上游变化影响的结果，并通过只读审查帮助发现证据缺口。 |
| **科学工具与实验室资源接入** | 通过领域扩展、插件、Skills 和 MCP 连接分析工具与获授权资源，处理文献、代码、图表、序列、分子和组学数据。 |

桌面端承担本地研究与工具执行，云端服务维护项目、成员和交付状态；配置相应服务后，可通过手机消息入口查看进度、回应需要人工确认的事项。AI 协调者协助整理计划与进度，正式派单、关键审批和成果采纳由授权负责人确认。

## 从研究问题到可复核交付

1. **明确问题**：建立项目，约定研究目标、输入材料、角色与验收标准。
2. **分工执行**：成员在各自工作区开展分析，提交方法、结果和版本化产物。
3. **共同审阅**：对照材料检查结论，提出具体修订意见，完成下一轮交付。
4. **确认与延续**：负责人采纳结果，将研究记录、证据与审阅历史留给后续任务。

## 与执行引擎配合

SciForge 支持 **Pi、Codex、Claude Code 和 DeepSeek Harness（DSH）**。执行引擎承担对话、推理和工具执行，SciForge 提供科研工作区、协作协议、统一能力入口与证据审阅界面。

| 接入方式 | SciForge 增加的科研工作流 |
| --- | --- |
| Pi / Codex / Claude Code / DSH | 将本地执行纳入项目分工、交付版本、云文档和跨会话研究记录。 |
| 插件 / Skills / MCP | 将实验室已有工具接入受控能力入口，保留调用、产物和审阅上下文。 |
| 团队办公与业务系统 | 在获授权的接口上衔接材料收集、进度汇总和人工确认；具体系统由相应连接器适配。 |

引擎可在设置中选择。当前公开源码默认选择 Codex，Pi 已有适配入口；可执行程序、模型配置和各引擎支持的操作见[安装说明](./INSTALL.md)。

## 科研案例

当前技术报告包含七项协作研究，以及一项绘图能力演化实验。下面按附录 A–H 提供可复查材料，展示审阅如何实际改变分析、证明或结果解释。

| 附录 | 案例 | 关键过程 | 公开材料 |
| --- | --- | --- | --- |
| A | **科研绘图插件自进化与集中反馈** | 候选修改、评测、人工批准、会话内激活与故障回滚；附服务器反馈流程。 | [材料](https://github.com/MultiHugo/sciforge-self-evolution/tree/b30c64821a435a3eedf4e35bb5a28a1ae12b5188) |
| B | **TISSUE 空间转录组预测区间** | 冻结数据划分，审阅发现特征泄露后返修，再交付覆盖率与差异分析。 | [材料](https://github.com/ClaudiaW124/sciforge-tissue-dataset7-intervals) |
| C | **儿童脓毒症 bulk 与单细胞联合分析** | 候选筛选、输入规范返修和单细胞定位，通过三方交接形成联合结果。 | [材料](https://github.com/jiweichen28-web/sciforge-transcriptomics-singlecell/tree/5c8474a) |
| D | **Heart Disease 机构分区协作分析** | 共享本地基线，由交叉审阅追问 VA 准确率与 AUROC 的差异。 | [材料](https://github.com/MultiHugo/sciforge-heart-disease-collaboration/tree/f5a20783505fa179e3cdbeb756f6ed0e594e7784) |
| E | **阿尔茨海默病小分子优选** | 文献、活性建模与 ADMET 风险交接，记录筛选规则的具体调整。 | [材料](https://github.com/CPLASF2049/sciforge-ad-smallmolecule/tree/75dc5ac) |
| F | **Lean 两遍稳定排序证明** | 从有限枚举测试推进到任意输入的形式化证明，并独立复编。 | [材料](https://github.com/zx070326-hash/sciforge-lean-cuda-cases/tree/2538d5716c065cb290e8851910da210afb6f1ff5/lean) |
| G | **CUDA RMSNorm 算子优化** | 区分调用准备与 GPU 执行成本，审阅并修正性能结论的适用范围。 | [材料](https://github.com/zx070326-hash/sciforge-lean-cuda-cases/tree/2538d5716c065cb290e8851910da210afb6f1ff5/cuda) |
| H | **GBM-Space 三方计算复现** | 单核、空间病理和克隆分析分工，共享版本化字典并交叉复算。 | [材料](https://github.com/jiweichen28-web/sciforge-gbm-team-reproduction) |

[案例索引与固定版本](./docs/CASES.md)包含结果摘要、复现入口及 SVG 图件链接；[早期案例](./docs/LEGACY_CASES.md)保留基因发现、蛋白设计等研究记录。

## 开始使用

在 [Releases](https://github.com/AGI4Sci/SciForge/releases) 选择对应系统的安装包，或从源码启动：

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

欢迎贡献分析工具、科学数据预览、Skills、运行引擎适配、复现案例与文档。真实科研需求可以通过[需求采集页](https://agi4sci.github.io/SciForge/submit/)提交，确认后会成为公开 GitHub Issue，请使用适合公开的信息。

本仓维护桌面客户端、领域扩展和共享协议；云端服务单独部署。安装包、公开源码和案例环境可能属于不同版本，复现时请使用案例指定的提交与依赖。

## 许可证

客户端主体采用 [Apache-2.0](./LICENSE)。领域包、插件和第三方资产保留各自声明的许可证；参见 [NOTICE](./NOTICE) 与 [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)。

<a href="https://github.com/AGI4Sci/SciForge/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=AGI4Sci/SciForge" alt="SciForge contributors">
</a>
