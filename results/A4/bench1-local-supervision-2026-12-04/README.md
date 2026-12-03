# A4 · Bench 1 局部扰动数据准备与覆盖核验

2026-12-04。复用 A4 已验收的表达矩阵与 H3 已冻结的留出名单，新增逐行 RNA 索引、原生成像边界和像素距离，核验局部监督的观测覆盖。处理使用确定性几何计算，抽查点按原始行号等距选取。

| 数据 | 已验收 | 蓝图评测条件 |
| --- | --- | --- |
| Perturb-FISH | 154,418 个 RNA 细胞、154 个基因。细胞编号、原生坐标、扰动标签与原始文件逐行一致。3,827 个肿瘤细胞带单一非对照标签，3,415 个为显式对照，37,521 个 T 细胞为候选旁观者。 | 27 种训练扰动、7 种留出扰动。原留出集覆盖 771 个带标签的目标细胞和 1,707 个对照起点。缺逐细胞切片归属、肿瘤成像标定、与 RNA 可连接的分割边界，以及预测前可独立指定的局部掩码。 |
| Perturb-Map RNA | GEO 四张切片来自 3 只小鼠，共 7,627 个点位，6,363 个有作者注释。像素至阵列坐标最大核验误差 1.42 µm 以内。 | 保留逐鼠三折。冻结的区域评测中总计 595 个参照点位和 350 个病灶点位。跨模态配准通过 0/4 张，点位 RNA 的空间分辨率应单列。 |
| Perturb-Map 成像 | 已回读 82 张图像中的 4,067 个原始边界要素，其中 4,065 个为面，2 个为线。三个编号候选肺叶的 6 个面板共 1,197,193 个成像细胞中心，均已计算到同图最近面边界的像素距离。每个面板抽查 32 个中心，192 个结果与逐面直接求距一致。 | 其他 76 个面板的细胞表已登记。6 个已处理面板与 3 个 GEO 样本仅在编号上存在候选对应。作者使用相邻 Hyperion 切片给 Visium 病灶分型，公开 MICSSS 图像的像素距离尚无法连接到 RNA 点位。 |

四个留出划分分别核对 0–20、20–50、50–100、100–200 µm 四个距离环。16 个“划分 × 距离环”的旁观者数均无法估计，以空值保存。目前可核验的克隆边界距离与 RNA 读出的配对数为 0。该结果是数据覆盖验收。

- [逐切片覆盖](visium_sections.tsv) · [逐成像面板几何核验](imaging_geometry_qc.tsv)
- [原留出观测覆盖](heldout_coverage.tsv) · [逐折距离环可观测性](ring_observability.tsv) · [验收与校验值](acceptance.json)

![六个成像面板中，细胞中心与作者注释多边形的包含关系](imaging-center-coverage.png)

Perturb-FISH 的 BIL 肿瘤原表本次未下载成功，BIL 在 12 月 1 日公告中说明数据中心迁移仍在进行。Perturb-Map 作者将分割数据与边界存入 BioImage Archive，原始成像按申请提供。[BIL 数据登记](https://doi.org/10.35077/ace-gem-get) · [BIL 状态公告](https://www.brainimagelibrary.org/datacentermove.html) · [GEO GSE193460](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE193460) · [BioImage Archive S-BIAD267](https://www.ebi.ac.uk/biostudies/bioimages/studies/S-BIAD267) · [Perturb-Map 原文](https://pmc.ncbi.nlm.nih.gov/articles/PMC8992964/)
