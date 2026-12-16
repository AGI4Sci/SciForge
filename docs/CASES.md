# 科研案例 / Research cases

[中文首页](../README.zh-CN.md) · [English overview](../README.md)

下表按 SciForge 2.0 技术报告的附录 A–D 排列。点击版本号可打开论文使用的代码和实验记录。复现时请按对应版本的说明准备数据和环境。

The four studies follow Appendices A–D of the SciForge 2.0 technical report. Each revision links to the code and records used in the paper. Follow that revision’s instructions for data and environment setup.

| 附录 / Appendix | 案例 / Study | 论文版本 / Revision |
| --- | --- | --- |
| A | 科研绘图插件的受控自进化 / Controlled self-evolution of a scientific plotting plugin | [b30c648](https://github.com/MultiHugo/sciforge-self-evolution/tree/b30c64821a435a3eedf4e35bb5a28a1ae12b5188) |
| B | 蛋白质结构的多模态比对 / Multimodal protein structure comparison | [6b3a2fb](https://github.com/CPLASF2049/Protein-Modality-Interaction/tree/6b3a2fba0c5043aa57409d4efe954732dd108f85) |
| C | CUDA RMSNorm 融合算子的加速条件 / Auditing a fused CUDA RMSNorm speedup | [2538d57 · cuda](https://github.com/zx070326-hash/sciforge-lean-cuda-cases/tree/2538d5716c065cb290e8851910da210afb6f1ff5/cuda) |
| D | 胶质母细胞瘤多模态分析的协作复现 / Collaborative reproduction of a multimodal glioblastoma analysis | [45ebe73](https://github.com/jiweichen28-web/sciforge-gbm-team-reproduction/tree/45ebe73ee22408fe8b41000b39b154014c7771e5) |

## A · 绘图插件修复 / Plotting plugin repair

同一组数据在单面板图中有误差棒，换到多面板图后却丢失了。五组配对试验分别从相同的代码和会话状态出发。获得评测反馈的分支中，3 组通过全部 8 项公开测试，无反馈分支中有 1 组通过。面对 5 项隐藏测试，反馈分支在 3 组中得分更高，另 2 组持平。

研究者批准更新后，团队用同一签名包做了 10 组配对测试。会话内激活的版本就绪时间中位数为 0.93 秒，冷重启为 30.97 秒。另行注入的 5 次激活故障均触发回滚，恢复了稳定版本。

The same series lost its error bars when moved from a single panel to a multi-panel plot. Each of five trials branched from identical code and session state. Three branches with evaluator feedback passed all eight public tests, compared with one without it. On five hidden tests, feedback improved scores in three pairs and tied in two.

After researcher approval, ten paired comparisons used the same signed package. Median version readiness was 0.93 seconds for in-session activation and 30.97 seconds for a cold restart. All five injected activation faults triggered rollback to the stable version.

## B · 从图像到坐标 / From images to coordinates

研究者先在 Trp-cage 结构图上定位 Pro12，再用本地脚本把六个设计及一个天然序列对照与实验结构 1L2Y 比对。预测置信度最高的 `mpnn_8` 与天然结构的 Cα RMSD 为 0.73 Å，`mpnn_2` 为 0.58 Å，天然序列对照为 0.51 Å。这个例子说明，预测置信度排名与实测结构偏差排名可以不同。

Researchers identified Pro12 in an image of Trp-cage, then used a local script to compare six designs and a native-sequence control with experimental structure 1L2Y. The highest-confidence prediction, `mpnn_8`, had a Cα RMSD of 0.73 Å, compared with 0.58 Å for `mpnn_2` and 0.51 Å for the native-sequence control. Confidence and agreement with the experimental backbone ranked the designs differently.

## C · CUDA 性能复核 / CUDA benchmark review

审阅者要求把调用准备与 GPU 执行分开计时。融合残差加法与 RMSNorm 的算子在 72 种配置下，预先校验后重放相对 PyTorch 的几何平均加速比为 1.41 倍。每次调用都校验输入时，融合算子在 61 种配置下更慢。复查时应分别对照两种计时方式。

The reviewer requested separate measurements for call preparation and GPU execution. Across 72 configurations, the kernel fusing residual addition and RMSNorm achieved a geometric mean speedup of 1.41× over PyTorch under prepared replay. With input validation on every call, it was slower in 61 configurations. Compare the two timing protocols separately when reproducing the result.

## D · 胶质母细胞瘤协作复现 / Glioblastoma reproduction

三个研究角色在独立工作区分析 [GBM Space](https://www.gbmspace.org/) 的公开数据。两组分析对 AT15 假栅栏区 Hypoxic 1 的富集差值分别估计为 17.94 和 17.41 个百分点。统一对略高于 1 的覆盖率数值的容差后，两组均得到 17.41 个百分点。另一项坏死核心区分析中，合并所有空间点与按患者等权汇总得到的差值分别为 −5.56 和 +27.48 个百分点。

Three research roles analysed public GBM Space data in separate workspaces. Independent estimates of Hypoxic 1 enrichment in AT15 pseudopalisading regions were 17.94 and 17.41 percentage points. Both reached 17.41 after applying the same tolerance to coverage values just above one. In a separate necrotic-core analysis, the contrast was −5.56 percentage points when pooling spots and +27.48 when weighting patients equally.
