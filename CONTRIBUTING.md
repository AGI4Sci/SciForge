# 贡献指南

[English](./docs/CONTRIBUTING.md) · [完整贡献流程](./docs/CONTRIBUTING.zh-CN.md) · [开发与测试](./docs/DEVELOPMENT.zh-CN.md)

欢迎改进客户端、领域扩展、插件、测试和文档。小改动可以直接向 `main` 提交 PR。较大的改动请先说明研究场景和预期结果。

- [反馈故障](https://github.com/AGI4Sci/SciForge/issues/new?template=bug_report.yml)时，附上安装包版本或源码提交、系统架构和最小复现步骤。涉及引擎或插件时，请注明名称和版本。
- [建议功能](https://github.com/AGI4Sci/SciForge/issues/new?template=feature_request.yml)时，描述当前做法、遇到的困难和判断改进是否有效的方法。
- [提交科研需求](https://agi4sci.github.io/SciForge/submit/)时，使用可公开的示例。请勿上传患者信息、未公开数据或账号凭据。

使用 Node.js 22.13+ 和 npm，通过 `npm ci` 安装依赖。提交前运行与改动有关的测试、`npm run typecheck` 和 `npm run build`，说明未执行或失败的门禁，不把局部测试写成全量通过。

不要提交凭据、个人绝对路径、内部报告、第三方论文 PDF、闭源服务端或 remote-ssh 内容。新增第三方代码或素材需说明来源、许可证及必要署名。各包沿用其声明许可证，不统一覆盖成根许可证。

安全漏洞请按[安全策略](./SECURITY.zh-CN.md)私下报告。
