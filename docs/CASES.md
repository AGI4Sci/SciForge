# 科研案例 / Research cases

[中文首页](../README.md) · [English overview](../README.en.md) · [早期案例 / Earlier demonstrations](./LEGACY_CASES.md)

本索引对应 SciForge 2.0 技术报告的附录 A–H：一项能力演化实验与七项协作研究。报告中已指定的提交沿用固定链接；未指定固定提交的材料指向案例仓库。索引核对日期：2026-12-10。

This index maps to Appendices A–H of the SciForge 2.0 technical report: one capability evolution experiment and seven collaborative studies. Links preserve the report's pinned commits where available; otherwise they point to the case repository. Last checked: 10 December 2026.

| 附录 / Appendix | 案例 / Case | 研究与审阅 / Research and review | 材料 / Materials |
| --- | --- | --- | --- |
| A | 科研绘图插件自进化与集中反馈<br>Plotting capability evolution and centralized feedback | 候选修改、评测、人工批准、会话内激活与故障回滚；附服务器反馈流程。<br>Candidate revision, evaluation, human approval, in-session activation and rollback, with a server feedback workflow. | [Repository](https://github.com/MultiHugo/sciforge-self-evolution/tree/b30c64821a435a3eedf4e35bb5a28a1ae12b5188) |
| B | TISSUE 空间转录组预测区间<br>TISSUE spatial transcriptomics intervals | 冻结数据划分，审阅发现特征泄露后返修，再交付覆盖率与差异分析。<br>Freeze the split, correct feature leakage identified in review, then deliver coverage and differential analysis. | [Repository](https://github.com/ClaudiaW124/sciforge-tissue-dataset7-intervals) |
| C | 儿童脓毒症 bulk 与单细胞联合分析<br>Pediatric sepsis: bulk and single-cell analysis | 候选筛选、输入规范返修和单细胞定位，通过三方交接形成联合结果。<br>Connect candidate screening, revised input checks and single-cell profiling through three-role handoffs. | [Repository](https://github.com/jiweichen28-web/sciforge-transcriptomics-singlecell/tree/5c8474a) |
| D | Heart Disease 机构分区协作分析<br>Heart Disease cohort collaboration | 共享本地基线，由交叉审阅追问 VA 准确率与 AUROC 的差异。<br>Share local baselines and use cross-review to investigate the VA accuracy–AUROC discrepancy. | [Repository](https://github.com/MultiHugo/sciforge-heart-disease-collaboration/tree/f5a20783505fa179e3cdbeb756f6ed0e594e7784) |
| E | 阿尔茨海默病小分子优选<br>Small-molecule prioritization for Alzheimer’s disease | 文献、活性建模与 ADMET 风险交接，记录筛选规则的具体调整。<br>Hand off literature, activity models and ADMET risk assessments, recording a concrete screening-rule adjustment. | [Repository](https://github.com/CPLASF2049/sciforge-ad-smallmolecule/tree/75dc5ac) |
| F | Lean 两遍稳定排序证明<br>Lean proof of two-pass stable sorting | 从有限枚举测试推进到任意输入的形式化证明，并独立复编。<br>Progress from finite tests to a proof for arbitrary inputs, followed by independent recompilation. | [Repository](https://github.com/zx070326-hash/sciforge-lean-cuda-cases/tree/2538d5716c065cb290e8851910da210afb6f1ff5/lean) |
| G | CUDA RMSNorm 算子优化<br>CUDA RMSNorm optimization | 区分调用准备与 GPU 执行成本，审阅并修正性能结论的适用范围。<br>Separate invocation preparation from GPU execution and qualify performance claims through review. | [Repository](https://github.com/zx070326-hash/sciforge-lean-cuda-cases/tree/2538d5716c065cb290e8851910da210afb6f1ff5/cuda) |
| H | GBM-Space 三方计算复现<br>Three-role GBM-Space computational reproduction | 单核、空间病理和克隆分析分工，共享版本化字典并交叉复算。<br>Coordinate single-nucleus, spatial pathology and clone analyses using versioned dictionaries and independent recomputation. | [Repository](https://github.com/jiweichen28-web/sciforge-gbm-team-reproduction) |

## 从哪里开始 / Where to start

- **协作过程 / Collaboration**：从 [Heart Disease](https://github.com/MultiHugo/sciforge-heart-disease-collaboration/tree/f5a20783505fa179e3cdbeb756f6ed0e594e7784) 查看分工、本地基线与交叉审阅。VA 的测试准确率为 0.7556、AUROC 为 0.5629，审阅由此转向类别构成和评测解释。Start with task handoffs and cross-review of local baselines; the VA accuracy–AUROC discrepancy motivates closer examination of class composition and evaluation.
- **输入与数据划分 / Inputs and splits**：查看儿童脓毒症案例的输入检查返修，以及 TISSUE 案例的特征泄露修订。Inspect the sepsis input-check revision and the TISSUE feature-leakage correction.
- **证明与性能 / Proofs and performance**：Lean 案例区分有限测试与全称证明；CUDA 案例区分执行区间与完整调用成本。The Lean case distinguishes finite tests from universal proof; the CUDA case separates execution-region timing from end-to-end invocation cost.
- **工具改进 / Tool improvement**：绘图案例包含原始评测、会话内激活实验和集中反馈流程。The plotting case includes evaluation records, in-session activation experiments and centralized feedback handling.

## 绘图案例图文材料 / Plotting case reports and figures

这些链接固定到案例 A 的 `b30c64821a435a3eedf4e35bb5a28a1ae12b5188` 版本。
These links are pinned to the Appendix A publication snapshot.

| 内容 / Material | 链接 / Link |
| --- | --- |
| 中文报告 / Chinese report | [PDF](https://github.com/MultiHugo/sciforge-self-evolution/blob/b30c64821a435a3eedf4e35bb5a28a1ae12b5188/appendix/preview.zh.pdf) |
| 英文报告 / English report | [PDF](https://github.com/MultiHugo/sciforge-self-evolution/blob/b30c64821a435a3eedf4e35bb5a28a1ae12b5188/appendix/preview.en.pdf) |
| SVG 图、图源与构建脚本 / SVG figures and build sources | [Appendix files](https://github.com/MultiHugo/sciforge-self-evolution/tree/b30c64821a435a3eedf4e35bb5a28a1ae12b5188/appendix) |

## 复查与复现 / Reviewing and reproducing a case

先读案例问题和关键修订，再按仓库中的环境、数据来源、命令和结果表复跑。保留所用提交、输入版本与评测口径；引用性能数字时同时引用对应计时或统计定义。

Read the research question and key revision first, then follow the repository's environment, data, commands and result tables. Preserve the commit, input versions and evaluation protocol, and cite the timing or statistical definition alongside each result.

各案例的执行环境与验证范围不同。例如 Heart Disease 是本地基线协作分析，未进行联邦训练；绘图案例的原始运行时实验与后续服务器反馈部署分别留有记录。详细范围见各案例方法与原始材料。

Execution environments and validation scope differ across cases. Heart Disease studies collaboration around local baselines without federated training; the plotting case separately records its original runtime experiment and subsequent server feedback deployment. Consult each case's methods and records for the applicable scope.
