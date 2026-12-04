# J1 · Bench 1 单细胞扰动基线

GEARS、CPA 和 CellOT 共 12 个评测折通过验收，每折训练 12 轮。本次归档复核了此前保存的评分、最终权重校验值和留出划分。

| 方法 | Perturb-Map PCC Δ50 | 方向准确率 Δ50 | Perturb-FISH PCC Δ50 | 方向准确率 Δ50 |
| --- | ---: | ---: | ---: | ---: |
| GEARS | 0.0427 | 50.33% | 0.1478 | 52.57% |
| CPA | 0.2724 | 65.33% | 0.0960 | 57.71% |
| CellOT | 0.1475 | 50.00% | -0.0194 | 54.00% |

Perturb-Map 使用 512 个实测基因、945 个留出 Visium 点位和 7 个终点比较。先在小鼠内平均，再对 3 只小鼠等权。Perturb-FISH 使用 154 个实测基因和 2,478 个留出细胞，对 7 种留出扰动等权。表中报告真实变化幅度排名前 50 的基因。Perturb-Map 的 Top-200 和空间结构分量保存在数值表中。

- GEARS 用每个训练折的表达重建共表达图，配合 GO 扰动图拟合。[GEARS 论文](https://www.nature.com/articles/s41587-023-01905-6)
- CPA 用 3 个 GO 近邻的已训练动作嵌入插值，构造留出扰动的动作嵌入。[CPA 论文](https://link.springer.com/article/10.15252/msb.202211517)
- CellOT 将共同的 GO 动作条件拼接到作者的 ICNN 输入。[CellOT 论文](https://www.nature.com/articles/s41592-023-01969-x)

[Perturb-Map 数值表、图和验收](pmap/README.md) · [Perturb-FISH 数值表、图和验收](fish/README.md)
