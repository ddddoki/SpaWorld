# H3 · Stage 2 留出终点评测

2026 年 12 月 4 日北京时间 17:45 开始，23:13 完成。全部 10 个外层划分各训练 12 轮并完成评分。初始化使用原 Novae78 H1，SHA-256 为 `bc55b6fafee9a12bfe7181b84ab161cb7246868a3e7891a017fd4b18282f7ba5`。

| 基准 | 留出协议 | Top-50 表达变化相关系数 |
| --- | --- | ---: |
| [Bench 1 · Perturb-FISH、Perturb-Map](bench1/README.md) | 7 种扰动联合留出，小鼠三折 | FISH 0.277，Map −0.083 |
| [Bench 2 · MOSTA](bench2/README.md) | 留出 E11.5，从 E9.5 连续推演四步 | E11.5 单步 0.151，四步推演的第 4 步 −0.054 |
| [Bench 3 · 黑色素瘤](bench3/README.md) | 三位患者分别留出，患者等权 | −0.104 |
| [Bench 4 · 肝病](bench4/README.md) | OMIX 训练，SCP3359 外部健康和 MASH 端点按供体等权 | 0.303 |

各基准的 `folds.tsv` 给出实测基因数、终点比较数、该折测试观测数以及划分和权重指纹。各折的生物学重复单位见基准说明。MOSTA 四步推演始终使用起始空间图，第 4 步的 RolloutDiv 为 0.01184 bit/间隔。

验收字段 `endpoint_primary_complete` 表示新版方案的主终点可评分。原蓝图中缺实测依据的指标按 `coverage.tsv` 保留 NA，包括原队列的克隆旁观者环、绝对亚群增长和跨时点边界。原组织训练折的位移及绝对增长有效数为 0。外部 Xenium 单片的分环表达关联另见[补充统计](xenium-rings.json)。
