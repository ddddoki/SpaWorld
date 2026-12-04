# J2 · 冻结预训练编码器基线

每个编码器连接一个使用共同面板和动作条件的残差预测头。每折使用预训练公开权重并冻结编码器，预测头训练 12 轮。逐折记录实测输入覆盖及权重校验。

- Perturb-Map 的 TERRA、Novae + PerturbMLP 和 CellWorld 均通过逐鼠三折。TERRA 检查了 5 个留出靶基因与折组合，冻结输入面板的实测覆盖为 0，分数反映动作条件头的表现。[Perturb-Map](pmap/README.md)
- Perturb-FISH 的 CellWorld 以单细胞块运行。冻结数据缺少重建同视野邻域所需的信息，TERRA 和 Novae 的空间编码协议无法应用。[Perturb-FISH](fish/README.md)
- 逐患者留出结果保留同一患者的重复随访，并在患者级汇总。[黑色素瘤 ICB](clinical/README.md)

[TERRA 预印本](https://www.biorxiv.org/content/10.64898/2026.07.29.741565v1.full) · [Novae 论文](https://www.nature.com/articles/s41592-025-02899-6) · [CellWorld 预印本](https://arxiv.org/abs/2608.06659)
