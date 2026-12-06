# K3 · 预训练与动态样本量

Perturb-FISH 原七种测试扰动保持不变。训练折按独立扰动嵌套抽取，各比例的两种初始化实际读入相同的 3、7、14、27 种动作，更新次数逐比例配对。两条曲线均固定同一候选、纯网络读出。无 H1 的对照保留相同外部基因语义资源，重新初始化可训练参数。跨比例样本量与总更新量一起变化。

本组完成 8 个外层拟合，每折 12 轮。

| 终点 | 模型 | PCC Δ50 | 方向准确率 | 全基因 PCC |
| --- | --- | ---: | ---: | ---: |
| B1 FISH | curve_scratch_10 | 0.0759 | 51.7% | 0.0537 |
| B1 FISH | curve_scratch_10_neural | 0.0759 | 51.7% | 0.0537 |
| B1 FISH | curve_H1_10 | 0.0638 | 54.9% | 0.0499 |
| B1 FISH | curve_H1_10_neural | 0.0638 | 54.9% | 0.0499 |
| B1 FISH | curve_H1_25 | 0.3159 | 61.1% | 0.2839 |
| B1 FISH | curve_H1_25_neural | 0.3159 | 61.1% | 0.2839 |
| B1 FISH | curve_scratch_25 | 0.2722 | 54.0% | 0.2025 |
| B1 FISH | curve_scratch_25_neural | 0.2722 | 54.0% | 0.2025 |
| B1 FISH | curve_H1_50 | 0.1813 | 57.1% | 0.1585 |
| B1 FISH | curve_H1_50_neural | 0.1813 | 57.1% | 0.1585 |
| B1 FISH | curve_scratch_50 | 0.3786 | 60.9% | 0.2698 |
| B1 FISH | curve_scratch_50_neural | 0.3786 | 60.9% | 0.2698 |
| B1 FISH | curve_H1_100 | 0.2687 | 59.1% | 0.2244 |
| B1 FISH | curve_H1_100_neural | 0.2687 | 59.1% | 0.2244 |
| B1 FISH | curve_scratch_100 | 0.4360 | 68.3% | 0.3704 |
| B1 FISH | curve_scratch_100_neural | 0.4360 | 68.3% | 0.3704 |

[逐指标结果](scores.tsv) · [与原模型的配对差值](paired_effects.tsv) · [同口径基线及简单对照](comparators.tsv) · [训练预算和监督数量](training.tsv) · [逐折](folds.tsv) · [图](ablation.png) · [验收](acceptance.json)
