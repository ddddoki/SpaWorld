# A6 配对空间 RNA 数据核查

2026-12-02 版。按同一队列、同一患者将 ICB 治疗前的空间 RNA 样本与各次随访逐一核对。每次随访计一条配对，重复用到的患者和基线样本各计一次。详细数量见 [coverage.tsv](coverage.tsv)。

| 癌种 | 两端表达和坐标已核验 | 临床解释 |
| --- | --- | --- |
| 肾癌 | 0 人 | UTSW 报告 15 人有配对组织，TRACERx Renal/NKI 也报告测量了有基线活检的子集。两项研究均缺可公开联接的两端矩阵、逐人编号与应答。[UTSW](https://doi.org/10.1158/1538-7445.AM2026-6684) · [TRACERx](https://doi.org/10.1093/oncolo/oyag312.072) |
| 乳腺癌 | SMMART，2 人、5 次活检、3 条配对 | 核验了 960 基因的 CosMx RNA 矩阵，5 次活检共 179,858 个有坐标的细胞。配对跨越多药方案或治疗换线。另核实 NCT03366844 的 4 人、12 次活检及手术应答，矩阵受限。[SMMART](https://doi.org/10.21203/rs.3.rs-9365657/v1) · [病理应答队列](https://pmc.ncbi.nlm.nih.gov/articles/PMC12209978/) |
| 黑色素瘤 | KEYNOTE-001 与 SPECIAL，3 人、7 张切片、4 条配对 | Slide-seq V2 共 78,826 个珠位点，Xenium 共 85,538 个细胞。两队列随访均在 ICB 治疗中。1 人为临床 PR，2 人为作者定义的 NR，其中一人的 SD/PD 在补表间有分歧。[KEYNOTE-001](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE216055) · [SPECIAL 空间数据](https://doi.org/10.48804/GSAXBN) · [SPECIAL 临床定义](https://pmc.ncbi.nlm.nih.gov/articles/PMC12409281/) |

计入元数据的 36 条配对均有来源支持的患者和时间点。8 条来自进展取材海报，最佳疗效缺失。临床应答保留各研究使用的 RECIST、病理应答、pCR/RCB 或作者报告的终点。当前公开数据尚不足以形成三癌种的患者级独立评测。本次为数据获取核查，尚未划分训练、验证或测试集。

从已下载配对表反向检查两端切片引用的 16 个表达或坐标文件，共 461,507,253 字节，全部从服务器读回并通过 SHA-256 校验。乳腺癌的多次活检共用作者发布的矩阵和坐标文件。[验收记录](verification.json)
