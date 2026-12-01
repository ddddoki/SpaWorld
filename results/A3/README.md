# A3 · Novae 数据准备结果

2026-12-02 验收了 78 张切片、28,909,516 个细胞。Xenium、MERSCOPE、CosMx 各有 57、18、3 张切片。所有分片均通过源文件 SHA-256 校验及 AnnData 回读。这里的数量对应 A12 防泄漏过滤前的预训练池。

| 结果文件 | 内容 |
| --- | --- |
| [切片清单](manifest.tsv) | 78 个分片的细胞数、特征数、来源和输出校验值。`h5ad` 是相对于服务器数据发布目录的路径。 |
| [统一基因词表](gene_vocab.tsv) | 人类 19,017 个、小鼠 5,017 个可训练基因及其面板覆盖数。 |
| [基因映射统计](gene_summary.json) | 逐切片的特征映射、技术对照和可训练列数。 |
| [来源表](provenance.tsv) | 公开供应商或研究内的样本标识与依据。21 张切片有供体标签，39 张有实验批次依据，3 张有已核实的 GEO 样本号。 |
| [逐片审计](audit_source.json) · [审计汇总](audit_summary.json) | 表达矩阵、原始计数、空间坐标和切片标识的核查结果。 |
| [发布验收记录](validation.json) | 78 个分片的验收汇总及服务器发布文件的 SHA-256。记录中的相对路径沿用当时的服务器目录结构。 |

归档日期以北京时间计。原始数据版本为 [Novae db5ef36](https://huggingface.co/datasets/prism-oncology/novae/tree/db5ef366c281bec6de80e5d7f77347e879cb7dbf)。
