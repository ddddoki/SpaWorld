# J6 · SpaWorld 蓝图 baseline 全量结果

10 种主表 baseline 共 80 个适用折，全部完成并通过验收，每折 12 轮。最终评分写于 2026 年 12 月 4 日 16:22（北京时间）。Perturb-FISH 有 2 个方法组合不适用。

评分来源为此前完成 40 折、node1 完成 27 折、node2 完成 13 折。续跑可继承前一节点的检查点。每折的评分节点、物理 GPU、划分与权重指纹见验收表。

[完整指标](combined_scores.tsv) · [指标覆盖](coverage.tsv) · [逐折验收](folds.tsv) · [运行矩阵](run_matrix.tsv) · [验收记录](acceptance.json) · [总览图](effects.png)

[J1 单细胞扰动](../../J1/blueprint-baselines-final-2026-12-04/README.md) · [J2 预训练编码器](../../J2/blueprint-baselines-final-2026-12-04/README.md) · [J3 空间动力学](../../J3/blueprint-baselines-final-2026-12-04/README.md) · [J4 图生成与传输](../../J4/blueprint-baselines-final-2026-12-04/README.md)

Δ50 与 Δ200 分别在实测变化量绝对值最高的 50 和 200 个基因上计算。PCC 衡量变化量相关性，方向准确率按 0–1 报告。横线表示该读数缺少适用条件。

## Bench 1 · Perturb-FISH

7 种留出扰动等权。冻结面板覆盖 154 个基因，所以 Top-200 不适用。TERRA 和 Novae 所需的可靠空间邻域在该划分不可用。

| 任务 | Baseline | PCC Δ50 | 方向准确率 Δ50 | PCC Δ200 | 方向准确率 Δ200 |
| --- | --- | ---: | ---: | ---: | ---: |
| J1 | [GEARS](../../J1/blueprint-baselines-final-2026-12-04/fish/README.md) | 0.1478 | 0.5257 | — | — |
| J1 | [CPA](../../J1/blueprint-baselines-final-2026-12-04/fish/README.md) | 0.0960 | 0.5771 | — | — |
| J1 | [CellOT](../../J1/blueprint-baselines-final-2026-12-04/fish/README.md) | -0.0194 | 0.5400 | — | — |
| J2 | TERRA · 不适用 | — | — | — | — |
| J2 | Novae + PerturbMLP · 不适用 | — | — | — | — |
| J2 | [CellWorld](../../J2/blueprint-baselines-final-2026-12-04/fish/README.md) | 0.1493 | 0.5514 | — | — |
| J3 | [moscot 动作适配](../../J3/blueprint-baselines-final-2026-12-04/fish/README.md) | 0.1282 | 0.5429 | — | — |
| J3 | [NRDO 启发对照](../../J3/blueprint-baselines-final-2026-12-04/fish/README.md) | 0.0666 | 0.5457 | — | — |
| J4 | [Graph Transformer + DDPM](../../J4/blueprint-baselines-final-2026-12-04/fish/README.md) | -0.0670 | 0.4000 | — | — |
| J4 | [OT-CFM](../../J4/blueprint-baselines-final-2026-12-04/fish/README.md) | 0.1133 | 0.5086 | — | — |

## Bench 1 · Perturb-Map

按小鼠留出三折，以 3 只小鼠等权汇总 7 个留出终点。表达单位为 Visium spot。TERRA 的 5 个留出靶基因与折组合均未被输入面板测得，这三折评估动作条件预测头。

| 任务 | Baseline | PCC Δ50 | 方向准确率 Δ50 | PCC Δ200 | 方向准确率 Δ200 | Moran 一致性 | LR-CoLoc F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| J1 | [GEARS](../../J1/blueprint-baselines-final-2026-12-04/pmap/README.md) | 0.0427 | 0.5033 | 0.0197 | 0.4846 | 0.8896 | 0.3417 |
| J1 | [CPA](../../J1/blueprint-baselines-final-2026-12-04/pmap/README.md) | 0.2724 | 0.6533 | 0.2561 | 0.5679 | 0.8758 | 0.5992 |
| J1 | [CellOT](../../J1/blueprint-baselines-final-2026-12-04/pmap/README.md) | 0.1475 | 0.5000 | 0.0605 | 0.4921 | 0.7703 | 0.3587 |
| J2 | [TERRA](../../J2/blueprint-baselines-final-2026-12-04/pmap/README.md) | 0.8222 | 0.8950 | 0.7787 | 0.7404 | 0.8842 | 0.5608 |
| J2 | [Novae + PerturbMLP](../../J2/blueprint-baselines-final-2026-12-04/pmap/README.md) | 0.8111 | 0.9000 | 0.7599 | 0.7454 | 0.8814 | 0.5575 |
| J2 | [CellWorld](../../J2/blueprint-baselines-final-2026-12-04/pmap/README.md) | 0.8100 | 0.8983 | 0.7606 | 0.7567 | 0.8862 | 0.5525 |
| J3 | [moscot 动作适配](../../J3/blueprint-baselines-final-2026-12-04/pmap/README.md) | 0.8315 | 0.8967 | 0.7890 | 0.7604 | 0.8841 | 0.5066 |
| J3 | [NRDO 启发对照](../../J3/blueprint-baselines-final-2026-12-04/pmap/README.md) | 0.8200 | 0.8850 | 0.7693 | 0.7487 | 0.8744 | 0.5730 |
| J4 | [Graph Transformer + DDPM](../../J4/blueprint-baselines-final-2026-12-04/pmap/README.md) | 0.1048 | 0.4067 | 0.0725 | 0.4087 | 0.8750 | 0.5097 |
| J4 | [OT-CFM](../../J4/blueprint-baselines-final-2026-12-04/pmap/README.md) | 0.8548 | 0.9017 | 0.8176 | 0.7746 | 0.8901 | 0.5923 |

## Bench 2 · MOSTA

主表为 E11.5 整时点留出。四步推演独立从 E9.5 开始，逐步自回归。

| 任务 | Baseline | PCC Δ50 | 方向准确率 Δ50 | PCC Δ200 | 方向准确率 Δ200 | Moran 一致性 | LR-CoLoc F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| J2 | [TERRA](../../J2/blueprint-baselines-final-2026-12-04/development/README.md) | 0.7149 | 0.8200 | 0.6497 | 0.8000 | 0.9150 | 0.7586 |
| J2 | [Novae + PerturbMLP](../../J2/blueprint-baselines-final-2026-12-04/development/README.md) | -0.0181 | 0.5600 | -0.0917 | 0.5100 | 0.9223 | 0.6897 |
| J2 | [CellWorld](../../J2/blueprint-baselines-final-2026-12-04/development/README.md) | 0.7452 | 0.8800 | 0.6737 | 0.8300 | 0.9183 | 0.8000 |
| J3 | [moscot 动作适配](../../J3/blueprint-baselines-final-2026-12-04/development/README.md) | 0.5645 | 0.8800 | 0.5090 | 0.7850 | 0.9415 | 0.7500 |
| J3 | [NRDO 启发对照](../../J3/blueprint-baselines-final-2026-12-04/development/README.md) | 0.6852 | 0.8200 | 0.6253 | 0.7900 | 0.9144 | 0.7143 |
| J4 | [Graph Transformer + DDPM](../../J4/blueprint-baselines-final-2026-12-04/development/README.md) | 0.4748 | 0.4400 | 0.3187 | 0.4800 | 0.8944 | 0.7857 |
| J4 | [OT-CFM](../../J4/blueprint-baselines-final-2026-12-04/development/README.md) | 0.4278 | 0.7400 | 0.4032 | 0.6450 | 0.9171 | 0.6667 |

### E9.5 起始的四步推演

表中给出第 4 步的表达效应，并保留 T3 与 T4 相对第 1 步的每步分布漂移。负值表示散度相对第 1 步下降。完整数值文件保存四个时间步的表达、绝对分布散度及空间分量。

| 任务 | Baseline | PCC Δ50 | 方向准确率 Δ50 | PCC Δ200 | 方向准确率 Δ200 | RolloutDiv T3 | RolloutDiv T4 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| J2 | [TERRA](../../J2/blueprint-baselines-final-2026-12-04/development/scores.tsv) | 0.7204 | 0.8400 | 0.6793 | 0.7150 | 0.0146 | 0.0131 |
| J2 | [Novae + PerturbMLP](../../J2/blueprint-baselines-final-2026-12-04/development/scores.tsv) | 0.1968 | 0.6800 | 0.1803 | 0.6050 | 0.0174 | 0.0176 |
| J2 | [CellWorld](../../J2/blueprint-baselines-final-2026-12-04/development/scores.tsv) | 0.7673 | 0.8400 | 0.7223 | 0.6950 | 0.0047 | 0.0042 |
| J3 | [moscot 动作适配](../../J3/blueprint-baselines-final-2026-12-04/development/scores.tsv) | 0.9530 | 0.9600 | 0.9268 | 0.8950 | 0.0155 | 0.0098 |
| J3 | [NRDO 启发对照](../../J3/blueprint-baselines-final-2026-12-04/development/scores.tsv) | 0.8237 | 0.7800 | 0.7888 | 0.6750 | 0.0245 | 0.0214 |
| J4 | [Graph Transformer + DDPM](../../J4/blueprint-baselines-final-2026-12-04/development/scores.tsv) | 0.1638 | 0.2800 | 0.1090 | 0.4050 | -0.0030 | -0.0006 |
| J4 | [OT-CFM](../../J4/blueprint-baselines-final-2026-12-04/development/scores.tsv) | 0.7454 | 0.8600 | 0.7026 | 0.7900 | 0.0170 | 0.0138 |

## Bench 3 · 黑色素瘤抗 PD-1

3 位患者逐一留出，先对同一患者的重复随访求平均，再对患者等权。共 4 个实测随访终点。

| 任务 | Baseline | PCC Δ50 | 方向准确率 Δ50 | PCC Δ200 | 方向准确率 Δ200 | Moran 一致性 | LR-CoLoc F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| J2 | [TERRA](../../J2/blueprint-baselines-final-2026-12-04/clinical/README.md) | 0.2227 | 0.5167 | 0.1975 | 0.5283 | 0.9375 | 0.8863 |
| J2 | [Novae + PerturbMLP](../../J2/blueprint-baselines-final-2026-12-04/clinical/README.md) | 0.4170 | 0.6567 | 0.3168 | 0.6308 | 0.9073 | 0.6666 |
| J2 | [CellWorld](../../J2/blueprint-baselines-final-2026-12-04/clinical/README.md) | 0.2892 | 0.5800 | 0.1919 | 0.5892 | 0.9409 | 0.8516 |
| J3 | [moscot 动作适配](../../J3/blueprint-baselines-final-2026-12-04/clinical/README.md) | 0.4046 | 0.5800 | 0.3396 | 0.5800 | 0.9204 | 0.8120 |
| J3 | [NRDO 启发对照](../../J3/blueprint-baselines-final-2026-12-04/clinical/README.md) | 0.1292 | 0.5367 | 0.1098 | 0.5475 | 0.9377 | 0.7455 |
| J4 | [Graph Transformer + DDPM](../../J4/blueprint-baselines-final-2026-12-04/clinical/README.md) | 0.2208 | 0.5667 | 0.1050 | 0.6225 | 0.8636 | 0.6799 |
| J4 | [OT-CFM](../../J4/blueprint-baselines-final-2026-12-04/clinical/README.md) | 0.3592 | 0.6800 | 0.2700 | 0.5967 | 0.9255 | 0.7493 |

## Bench 4 · 肝病外部验证

在 OMIX010136 训练，在 SCP3359 验证。主表比较按供体等权汇总的 9 位健康来源预测和 9 位实测 MASH 供体。空间指标使用交叉配对的描述性评分，详情见各任务表。

| 任务 | Baseline | PCC Δ50 | 方向准确率 Δ50 | PCC Δ200 | 方向准确率 Δ200 |
| --- | --- | ---: | ---: | ---: | ---: |
| J2 | [TERRA](../../J2/blueprint-baselines-final-2026-12-04/liver/README.md) | -0.1401 | 0.1800 | -0.2497 | 0.3400 |
| J2 | [Novae + PerturbMLP](../../J2/blueprint-baselines-final-2026-12-04/liver/README.md) | 0.3426 | 0.4400 | 0.3316 | 0.5000 |
| J2 | [CellWorld](../../J2/blueprint-baselines-final-2026-12-04/liver/README.md) | 0.0371 | 0.3800 | -0.0767 | 0.4500 |
| J3 | [moscot 动作适配](../../J3/blueprint-baselines-final-2026-12-04/liver/README.md) | 0.1793 | 0.4800 | 0.0936 | 0.6200 |
| J3 | [NRDO 启发对照](../../J3/blueprint-baselines-final-2026-12-04/liver/README.md) | 0.3458 | 0.4800 | 0.2926 | 0.4900 |
| J4 | [Graph Transformer + DDPM](../../J4/blueprint-baselines-final-2026-12-04/liver/README.md) | 0.1376 | 0.4200 | 0.0719 | 0.6600 |
| J4 | [OT-CFM](../../J4/blueprint-baselines-final-2026-12-04/liver/README.md) | 0.2044 | 0.3600 | 0.1051 | 0.3750 |

### 肝病空间分量与组分辅助读数

81 个交叉比较共享 18 位供体。两个空间分量先按来源供体汇总。组分采用沿用来源标签和单位质量权重的对照，7 种方法的外部主终点 JSD 均为 0.0583 bit，交叉比较 JSD 均为 0.0966 bit。

| Baseline | Moran 一致性 | LR-CoLoc F1 |
| --- | ---: | ---: |
| TERRA | 0.9520 | 0.6925 |
| Novae + PerturbMLP | 0.9606 | 0.6709 |
| CellWorld | 0.9586 | 0.6994 |
| moscot 动作适配 | 0.9554 | 0.7064 |
| NRDO 启发对照 | 0.9559 | 0.6553 |
| Graph Transformer + DDPM | 0.9389 | 0.5937 |
| OT-CFM | 0.9583 | 0.7446 |

## 评估口径

J1 在 Bench 1 运行单细胞扰动方法，J2 使用公开编码器和动作条件预测头，J3 使用空间传输与连续场适配方法，J4 使用本项目实现的图扩散和 OT-CFM。Moran 一致性是空间结构分量。BR-W₂、完整 BASF 和 WFR 质量指标所缺的测量条件见覆盖表。

MOSTA 与肝病的组分 JSD 使用沿用的来源组织标签和单位质量权重，表示组分保持的对照。临床面板无法提供匹配的组分 JSD。零动作漂移按各方法的自身状态尺度报告。

### 零动作漂移

以下是第 1 步零动作漂移，两个模型分别按自身状态空间的尺度报告。MOSTA 四步划分的后续时间步沿用同一第 1 步诊断。

| 留出任务 | NRDO 启发对照 | OT-CFM |
| --- | ---: | ---: |
| Perturb-FISH | — | 22.6589 |
| Perturb-Map | 1.7367 | 13.5488 |
| MOSTA E11.5 | 2.0211 | 12.1367 |
| MOSTA E9.5 四步划分 | 3.0244 | 19.0399 |
| 黑色素瘤 ICB | 2.2317 | 22.0134 |
| SCP3359 肝病外部队列 | 2.1682 | 31.0175 |
