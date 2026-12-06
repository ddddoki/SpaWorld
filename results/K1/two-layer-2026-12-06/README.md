# K1 · 物理流场分支

11 个 Perturb-Map 空间输入共有 3,304 条不同点之间的 200 µm 边。25 µm 内不同点之间连边数为零。原模型保留的 100 µm 点位上下文在所有设置中一致。去接触与去 LR 的变化缺少短程边支持。逐折表达与空间分量可评，近远场 BR-W₂ 和动态 BASF 缺真值。四层标准 Graph Transformer 是替换主干的另一个对照，参数构成有差异。

本组完成 12 个外层拟合，每折 12 轮。

| 终点 | 模型 | PCC Δ50 | 方向准确率 | 全基因 PCC |
| --- | --- | ---: | ---: | ---: |
| B1 Map | no_macro | 0.8237 | 91.7% | 0.7782 |
| B1 Map | no_macro_neural | 0.7543 | 88.2% | 0.6080 |
| B1 Map | no_contact | 0.8237 | 91.7% | 0.7782 |
| B1 Map | no_contact_neural | 0.7543 | 88.2% | 0.6080 |
| B1 Map | no_lr | 0.8237 | 91.7% | 0.7782 |
| B1 Map | no_lr_neural | 0.7543 | 88.2% | 0.6080 |
| B1 Map | transformer | 0.8238 | 91.7% | 0.7782 |
| B1 Map | transformer_neural | 0.7416 | 86.3% | 0.6047 |

[逐指标结果](scores.tsv) · [与原模型的配对差值](paired_effects.tsv) · [同口径基线及简单对照](comparators.tsv) · [训练预算和监督数量](training.tsv) · [逐折](folds.tsv) · [图](ablation.png) · [验收](acceptance.json)
