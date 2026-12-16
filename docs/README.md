# SciForge 文档 / Documentation

[中文首页](../README.zh-CN.md) · [English overview](../README.md) · [在线手册 / User guide](https://agi4sci.github.io/sciforge-docs-v2/)

## 从这里开始 / Start here

| 我想做什么 | 中文 | English |
| --- | --- | --- |
| 安装并试跑本地任务 | [下载、校验与首次配置](../INSTALL.md) | [Install and try a local task](../INSTALL.en.md) |
| 了解团队如何审阅结果 | [工作台与证据链](./WORKBENCH.md) | [Collaboration and evidence](./WORKBENCH.en.md) |
| 复核论文中的结果 | [附录 A–D 与复现版本](./CASES.md) | [Studies and pinned revisions](./CASES.md) |
| 查找插件 | [公开插件目录](https://agi4sci.github.io/SciForge-market/) | [Plugin catalog](https://agi4sci.github.io/SciForge-market/) |
| 修改客户端 | [开发与测试](./DEVELOPMENT.zh-CN.md) | [Development and testing](./DEVELOPMENT.md) |
| 贡献改进 | [贡献指南](./CONTRIBUTING.zh-CN.md) | [Contributing](./CONTRIBUTING.md) |
| 私下报告漏洞 | [安全策略](../SECURITY.zh-CN.md) | [Security policy](../SECURITY.md) |

## 选择版本 / Which version to use

- **桌面体验 / Desktop** — 在[发行页](https://github.com/AGI4Sci/SciForge/releases)按操作系统和架构选择安装包，查看对应版本的功能与签名说明。Check the release notes for supported platforms, available features and signing details.
- **开发 / Development** — 从 `main` 创建分支。报告源码问题时，请附上 `git rev-parse --short HEAD` 的输出。Branch from `main` and include the commit ID when reporting a problem with a source build.
- **复现 / Reproduction** — [案例索引](./CASES.md)列出了每项研究使用的独立仓库和提交。Use the case repository and revision cited in the index to reproduce the study.

## 实现入口 / Source map

| 研究环节 / Task | 代码与说明 / Implementation |
| --- | --- |
| 分工与交付 / Assignments and submissions | [Collaboration](../packages/domains/collaboration/README.md) · [Identity and access](./contexts/identity-access/CONTEXT.md) |
| 共同记录 / Shared notes | [Cloud notes](../packages/domains/siyuan-content-space-provider/README.md) · [Model access](./model-access-and-tracing.md) |
| 复核结论 / Review a claim | [Evidence DAG](../packages/domains/evidence-dag/README.md) · [Project DAG](../packages/domains/project-dag/README.md) · [Research checkpoints](../packages/domains/research-checkpoints/README.md) |
| 扩展工具 / Extend the workbench | [Plugins](../plugins/README.md) · [Scientific plotting](../plugins/scientific-plotting/README.md) · [Runtime contract](./agent-runtime-contract.md) |
