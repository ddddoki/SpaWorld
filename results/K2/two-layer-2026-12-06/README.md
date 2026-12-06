# K2 · 传输目标与质量守恒

对 ICB 三名患者和 Map 三只小鼠分别比较原 WFR、保质量 Sinkhorn 与最近邻配对。后两者固定质量，保质量耦合在训练端使源端与目标端的归一化边缘一致。最近邻按同一成本选择对应点。两个主任务均缺绝对增长真值。

本组完成 12 个外层拟合，每折 12 轮。

| 终点 | 模型 | PCC Δ50 | 方向准确率 | 全基因 PCC |
| --- | --- | ---: | ---: | ---: |
| B3 ICB | balanced | 0.1858 | 51.7% | 0.0911 |
| B1 Map | balanced | 0.8240 | 91.7% | 0.7784 |
| B1 Map | balanced_neural | 0.7574 | 86.3% | 0.6192 |
| B1 Map | nearest | 0.8235 | 91.5% | 0.7780 |
| B1 Map | nearest_neural | 0.7319 | 87.8% | 0.5378 |
| B3 ICB | nearest | -0.0369 | 44.0% | -0.0158 |

[逐指标结果](scores.tsv) · [与原模型的配对差值](paired_effects.tsv) · [同口径基线及简单对照](comparators.tsv) · [训练预算和监督数量](training.tsv) · [逐折](folds.tsv) · [图](ablation.png) · [验收](acceptance.json)
