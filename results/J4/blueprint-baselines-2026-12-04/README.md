# J4 · Graph Transformer + DDPM 与标准 OT-CFM

两项均为项目实现，使用四个主干块，并核对可训练参数量与 SpaWorld 预算的相对差异。Graph Transformer + DDPM 在标准化的实测基因空间进行 64 步采样。标准 OT-CFM 在仅用训练样本拟合的 PCA 空间计算平衡批内传输，以 16 步积分获得预测。[DDPM 论文](https://proceedings.neurips.cc/paper/2020/hash/4c5bcfec8584af0d967f1ab10179ca4b-Abstract.html) · [OT-CFM 论文](https://openreview.net/pdf/dc6be529e2849f1257ce18efde8e9a5ca78f4438.pdf)

- [Perturb-Map 逐鼠留出](pmap/README.md)
- [Perturb-FISH 扰动留出](fish/README.md)
- [MOSTA 隐藏时间点和四步外推](development/README.md)
- [黑色素瘤 ICB 逐患者留出](clinical/README.md)
- [肝病跨队列留出](liver/README.md)
