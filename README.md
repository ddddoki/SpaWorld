# SpaWorld 实验结果

按任务编号归档已经完成并验收的结果。实验完成后，在对应目录保存数值表、图和验收记录，并在这里登记。

| 任务 | 已验收结果 |
| --- | --- |
| [H3 · B2 逐基因输出尺度权重消融](results/H3/scale-weights-2026-12-08/README.md) | 10% 和 25% 的额外序列第四步脑区剩余 PCC 分别为 0.428、0.441，方向准确率均为 34%。两档主序列第二步 PCC 均转负，只有仅状态（0%）满足全部条件。 |
| [H3 · B2 预测状态下的特征截断与输出尺度消融](results/H3/amplitude-split-2026-12-08/README.md) | 额外序列第四步脑区剩余 PCC 从仅状态的 0.416 变为仅改特征截断的 0.407、仅改逐基因输出尺度的 −0.312。两组第二步均只在一条序列保持正相关。 |
| [H3 · B2 固定原损失的两两组合消融](results/H3/dual-pairwise-2026-12-08/README.md) | 额外序列第四步的状态＋幅度组脑区剩余 PCC 为 −0.295，三项全开为 −0.311。第二步参照＋状态使两条序列 PCC 均为正，但主序列从 0.504 降到 0.127。 |
| [H3 · B2 双读出配置与损失交叉消融](results/H3/dual-loss-cross-2026-12-08/README.md) | 三项改动搭配原损失时，主序列第二步脑区剩余为 0.585 / 60%，换合并版损失后为 −0.254 / 44%。额外序列第四步的 PCC 下降主要出现在三项并用时；额外序列第二步只有合并版同时达到 0.277 / 64%。 |
| [H3 · B2 双读出三项单因素消融](results/H3/dual-ablations-2026-12-08/README.md) | 仅接第一步预测将额外序列第二步脑区剩余从 −0.191 / 50% 提至 0.126 / 60%，主序列第二步 PCC 从 0.504 降到 0.036。仅统一参照使主序列该步升至 0.630 / 56%。两条序列均已逐步与 moscot 核对。 |
| [H3 · B2 自回归双读出与四步核对](results/H3/rollout-dual-2026-12-08/README.md) | 额外序列第二步脑区剩余 Top-50 为 0.277 / 64%，上一轮 −0.191 / 50%，moscot 0.138 / 50%。Cd24a 转为下调，Nrep、Sox11 仍判反。主序列第二步和额外序列第四步出现退步。 |
| [H3 · B2 三基因的 E10.5 起点复核](results/H3/early-direction-2026-12-08/README.md) | 冻结权重从实测额外 E10.5 重新推演。Cd24a、Sox11 脑区剩余变化转为下降；Nrep 在四区参照下仍判反，仅更换剩余头输入参照后恢复下降。 |
| [H3 · B2 跨组织共有变化与脑区剩余变化双读出](results/H3/dual-expression-2026-12-08/README.md) | 原划分训练两个表达读出。主序列去掉 Cd44 的脑区 Top-50 为 0.257 / 70%；额外序列脑区剩余幅度从实测的 5.5% 升到 44.0%，PCC 从 0.233 降到 −0.194。 |
| [H3 · B2 第二步跨组织变化与脑区剩余变化](results/H3/brain-panel-2026-12-07/README.md) | 477 个共同基因中，主序列与额外序列分别有 41、40 个基因在多个组织同向变化。冻结 B2 和原 moscot 的脑区分量逐项比较，附去掉 Cd44 及逐基因敏感性分析。 |
| [H3 · B2 脑区 Cd44 切片与冻结预测复核](results/H3/brain-cd44-2026-12-07/README.md) | 四张 MOSTA 切片、477 个共同基因。两类共有标记区均呈主片下降、额外切片上升，五个非脑区域也有同向切片差异；保留的 B2 在两条序列脑区各自判反。附原始分子复核。 |
| [H3 · B2 区域内表达变化与方向监督](results/H3/within-region-expression-2026-12-07/README.md) | 保留心脏与起点份额。主片第二步方向由 64% 升至 72%，PCC 由 0.171 降至 0.071；额外切片第二步仍为负。附 1,250 条区域基因记录、逐步 moscot 对照及仅变化量消融。 |
| [H3 · B2 脊髓、腔体与区域组成预测](results/H3/regional-composition-2026-12-07/README.md) | 保留心脏分支。主切片第二步 PCC Δ50 从 0.171 升到 0.193，第三、四步回退；额外切片第二步仍为负。含来源标注覆盖、原 moscot 及同组成读出对照。 |
| [H3 · B2 器官发育与 B4 细胞组成对照](results/H3/tissue-conditioned-2026-12-07/README.md) | B2 的心脏第二步在两条 MOSTA 序列转正，整片第二步仍落后于 moscot。B4 使用相同来源标签和组成读出时，原 SpaWorld、训练均值、GraphDDPM 的 PCC Δ50 分别为 0.863、0.819、0.895。 |
| [H2 · MOSTA 八个胚龄与两张补充片的邻域白化评测](results/H2/tissue-conditioned-2026-12-07/README.md) | 八张主片的 FIDE 均提高，切片等权均值由 0.901 升至 0.940；器官 ARI 由 0.324 降至 0.317。 |
| [H3 · B2 跨切片发育诊断与 B3 同药对照](results/H3/readout-controls-2026-12-07/README.md) | B2 对齐面板、试验分位带均值和起始状态校正，附三条实测序列间的方向比较。B3 同药支持读出三折 PCC 为 0.4915。 |
| [H2 · MOSTA 白化与分支拼接消融](results/H2/readout-controls-2026-12-07/README.md) | 三张切片、九组新评分。单独白化双尺度邻域后，三片 FIDE 均高于原邻域，两片器官 ARI 提高。 |
| [H2 · 跨切片白化与双分支静态评测](results/H2/state-readouts-2026-12-07/README.md) | 六张 Atera、十张 MOSTA 与宫颈同块复用原 H1 和同中心评分，附原读出与 Novae、TERRA 对照。 |
| [H3 · B2 递推基因程序与四基准读出](results/H3/state-readouts-2026-12-07/README.md) | 原划分 B2 主序列四步相邻 PCC 均为正，另有 61 个独立胚胎的扩展对照。ICB 三折平均 PCC 0.4505，方向准确率 71.3%。附表达、组成、空间评分与逐折结果。 |
| [H3 · 基线领先台账与 B2 表达分布头](results/H3/distribution-readout-2026-12-07/README.md) | 逐指标核对论文与简单对照。Map、ICB 群体读出和 B2 两个分布头有单项提高，三条序列的完整轨迹分别归档。 |
| [H3 · B2 四模块修订正式结果](results/H3/b2-cdef-r4-2026-12-07/README.md) | 原两折均完成。四步主序列逐日 PCC Δ50 为 0.542、−0.327、0.190、−0.723，附补充序列和 CPU 复算。 |
| [H3 · B2 训练监督与群体表达读出](results/H3/cdef-r4-checks-2026-12-06/README.md) | B2 两折训练预检、空间块与整片差异已核实。B1、B3、B4 共八折按原权重复算，B3 新读出 PCC Δ50 为 0.3813。 |
| [K4 · 去除差异表达损失](results/K4/two-layer-2026-12-06/README.md) | 已验收 10 个十二轮拟合。完整模型、适用基线与分折结果同列。 |
| [H4 · B2 动态双尺度图](results/H4/two-layer-2026-12-06/README.md) | 已验收 2 个十二轮拟合。完整模型、适用基线与分折结果同列。 |
| [K6 · 解码器加入空间坐标](results/K6/two-layer-2026-12-06/README.md) | 已验收 9 个十二轮拟合。完整模型、适用基线与分折结果同列。 |
| [H2 · E16.5 E2S1 新切片](results/H2/mosta-e16-extra-2026-12-06/README.md) | 冻结 H1 图规则，在第二个胚胎与 Novae、TERRA 同中心比较。 |
| [K3 · 预训练与动态样本量](results/K3/two-layer-2026-12-06/README.md) | 已验收 8 个十二轮拟合。完整模型、适用基线与分折结果同列。 |
| [H3 · MOSTA 另五张切片四步推演](results/H3/mosta-extra-sections-2026-12-06/README.md) | 五个冻结预测头同面板比较相邻与累计变化，标明可能的同胚取样。 |
| [K2 · 传输目标与质量守恒](results/K2/two-layer-2026-12-06/README.md) | 已验收 12 个十二轮拟合。完整模型、适用基线与分折结果同列。 |
| [K5 · 四步空动作漂移](results/K5/two-layer-2026-12-06/README.md) | 已验收 1 个十二轮拟合。完整模型、适用基线与分折结果同列。 |
| [K1 · 物理流场分支](results/K1/two-layer-2026-12-06/README.md) | 已验收 12 个十二轮拟合。完整模型、适用基线与分折结果同列。 |
| [H2 · 两层蓝图静态主表](results/H2/two-layer-2026-12-06/README.md) | Atera 六片、MOSTA 九片 99 个读出组合、宫颈七种面板与中心口径均完成。 |
| [I3 · 绝对质量与位移的独立谱系对照](results/I3/two-layer-2026-12-06/README.md) | 从同一影片实测细胞核、分裂与位置复核梯度，单列于四个组织基准。 |
| [I2 · 外部 Xenium 分环复算](results/I2/two-layer-2026-12-06/README.md) | 同片 19 个 guide 组的描述性关联，主 B1 严格 BR-W₂ 与衰减误差继续缺真值。 |
| [H3 · 两层新蓝图四基准动态主表](results/H3/two-layer-2026-12-06/README.md) | 10 个 H3 折和 80 个基线折逐单位核对。保留训练均值、B1 纯网络、相邻及累计变化与五维覆盖。 |
| [J6 · 新蓝图十种动态基线](results/J6/two-layer-2026-12-06/README.md) | 80 个适用折已重放；汇总表达误差、方向、全基因和四步相邻预测。 |
| [K7 · 原 H1 半面板全验证集](results/K7/two-layer-2026-12-06/README.md) | 10 张 Xenium、2,093,080 个留出中心。掩掉一半基因后，阳性表达 RMSE 从 0.7254 升至 0.7590。 |
| [H2 · MOSTA 冻结 H1 双尺度邻域与远邻表达降权](results/H2/mosta-dual-scale-8658-2026-12-06/README.md) | E16.5 器官 ARI 从固定 100 µm 的 0.254 升至 0.460。原大簇的最大后继仅含原成员的 19.4%。其余七片中五片三项均高于固定 100 µm，E10.5 三项回落。 |
| [H2 · MOSTA 冻结 H1 读出与建图半径](results/H2/mosta-readout-radius-8658-2026-12-06/README.md) | 八片同 bin、同 FIDE 图。邻域 25→100 µm，ARI/NMI/FIDE 从 0.150/0.232/0.351 升至 0.284/0.483/0.871。E16.5 出现跨组织大簇，50 µm 的器官 ARI 高于 100 µm。 |
| [H2 · MOSTA 器官区域与 B2 四步推演](results/H2/mosta-organ-8658-2026-12-06/README.md) | 八个胚龄 461,277 个同中心有标注 bin。H1 的片等权 ARI/NMI/FIDE 为 0.150/0.232/0.351，各片均低于 Novae 和 TERRA。另列补充 E9.5 切片，并与同胚龄的逐间隔表达预测对照。 |
| [H2 · 冻结 H1 的六片 Atera 细胞类型评测](results/H2/atera-cell-8658-2026-12-06/README.md) | 2,244,229 个同中心逐片比较。H1 在 Azimuth 四片上的等权 ARI/NMI 为 0.2701/0.3569，在 10x custom 两片上为 0.1251/0.2896。TERRA 六片两项均居首。 |
| [H3 · STAMP 独立胎盘四步验证](results/H3/bench2-stamp-fixed-reference-2026-12-05/README.md) | 固定第二步的解码参照后，第二至四步 PCC Δ50 为 −0.379、−0.367、−0.615。第四步方向准确率升至 72%，后两步 PCC 均低于原两步 C。 |
| [H3 · MOSTA 两步 C 后两步反向诊断](results/H3/bench2-late-restart-2026-12-05/README.md) | 从实测 E11.5 重启，后两步 PCC Δ50 为 0.861、−0.109。从 E9.5 推演并固定第二步的解码参照，后两步为 0.331、0.245。 |
| [H3 · MOSTA 两步表达监督](results/H3/bench2-two-step-C-2026-12-05/README.md) | 等更新预算下 E10.5→E11.5 的逐间隔 PCC Δ50 为 0.4331，后两步为 -0.0972 和 -0.3538。 |
| [H3 · MOSTA E10.5→E11.5 表达反向诊断](results/H3/bench2-E10-E11-diagnosis-2026-12-05/README.md) | 固定权重和空间图，只改第二步解码参照，C 的逐间隔 PCC Δ50 从 −0.463 升至 0.374，C+F 从 −0.337 升至 0.524。相同改法降低了后两步得分。 |
| [H3 · MOSTA 表达终点与区域软监督消融](results/H3/bench2-endpoint-ablations-2026-12-05/README.md) | 在 moscot 更新预算下，最后一个发育间隔的 PCC Δ50 分别为 C 0.2478、C+F 0.0055。 |
| [H3 · MOSTA B2 正式训练提速](results/H3/bench2-training-throughput-2026-12-05/README.md) | E11.5 留出折从第 10,388 步续训。C 和 C+F 的正式训练吞吐分别达到切换前的 2.56 和 2.64 倍，987 个固定块的图几何全部逐元素核对通过。 |
| [H3 · MOSTA 发育推演冻结权重诊断](results/H3/bench2-frozen-diagnostics-2026-12-05/README.md) | 四步末端的训练终点均值 PCC Δ50 为 0.965，SpaWorld 为 −0.220，moscot 为 0.953。单独评价末次间隔，两个模型分别为 −0.674 和 0.126。 |
| [H3 · Stage 2 校准后的正式留出评测](results/H3/stage2-calibrated-endpoints-2026-12-05/README.md) | 10 个划分各 12 轮。Perturb-Map 的融合、训练均值、纯网络 PCC Δ50 分别为 0.8237、0.8235、0.7543；四步发育外推末步为 −0.2205。 |
| [H3 · Stage 2 模块修订的训练折内检验](results/H3/stage2-module-checks-2026-12-05/README.md) | 原 H1 上完成四个 Bench 的 10 项检查。Bench 1 新旧模型各训一轮，FISH 和两个 Map 内层划分的 PCC 提高，一个 Map 划分下降。 |
| [H3 · Stage 2 留出终点评测](results/H3/stage2-endpoints-2026-12-04/README.md) | 原 Novae78 H1 初始化。四个基准共 10 个划分，全部完成 12 轮训练及逐折评分。 |
| [H3 · Stage 2 监督与评分入口验收](results/H3/stage2-supervision-check-2026-12-04/README.md) | 四基准五个真实训练输入均取得平台项梯度。记录组织动态监督的缺口、独立谱系对照和四步一致性。 |
| [A3 · Novae 预训练池](results/A3/README.md) | 78 张切片，28,909,516 个细胞。78/78 个 AnnData 分片回读通过。 |
| [A6 · ICB 配对数据核查，2026-12-02](results/A6/README.md) | 5 名患者、12 次空间取样、7 条配对已取得两端表达与坐标。其中 3 条乳腺癌配对存在多线或联合用药混杂。肾癌仍缺可公开核验的患者级配对数据。 |
| [A12 · 第一轮防泄漏核查](results/A12/round1-A6-2026-12-02/README.md) | Novae 78 张切片对照 A6，确认剔除 0 张，暂缓复核 51 张，暂留 27 张（8,394,109 个细胞）。 |
| [A12 · 第二轮防泄漏核查](results/A12/round2-A4-A7-2026-12-02/README.md) | Novae 78 张切片对照 A4–A7 已登记来源，确认同源 0 张，暂缓 61 张，暂留 17 张（7,504,488 个细胞）。原 H1 划分中新增暂缓 9 张训练切片、1 张验证切片。 |
| [A12 · H1 冻结划分 v1](results/A12/h1-v1-2026-12-02/README.md) | 放行 8 张，按供体划分。训练 7 张、4,452,780 个细胞，验证 1 张、358,485 个细胞。 |
| [A12 · 第三轮逐片复核](results/A12/round3-A4-A7-2026-12-02/README.md) | 复核 70 张。新增 8 张候选、1,851,969 个细胞，62 张继续暂缓，确认同源 0 张。 |
| [H1 · 真实切片单批次零动作梯度验收](results/H1/zero-action-check-2026-12-02/README.md) | 2,150 个核心细胞，零动作损失传到全部三个输出头、四层旁分泌投影和四层 AdaLN。优化器更新 0 次。 |
| [B1 · Novae 78 张空间分块](results/B1/novae78-coverage-2026-12-02/README.md) | 15,184 个块逐片复验，28,909,516 个细胞各覆盖一次。满足原半径和细胞数要求的细胞占比由 68.83% 升至 84.73%。 |
| [H1 · 全部 78 张输入验收](results/H1/novae78-inputs-2026-12-02/README.md) | 训练 65 张、验证 13 张。78 份缓存已回读，三个平台在两种划分上的 6 个真实批次通过 CPU 读取，优化器更新 0 次。 |
| [H1 · 四卡最大扁桃体块](results/H1/four-gpu-tonsil-2026-12-02/README.md) | GPU 1、3、5、6 完成 167,376 个上下文细胞的完整前向与反向。四卡峰值已分配显存分别为 11.60、9.09、9.09、9.26 GiB。 |
| [H1 · 两卡和四卡训练速度与显存](results/H1/layout-benchmark-2026-12-02-step-100/README.md) | 同一断点、相同两步更新，两卡与四卡耗时中位数分别为 47.82 和 47.98 秒。两卡完成最大扁桃体块更新，峰值已分配显存为 11.76 和 9.59 GiB。 |
| [H1 · CPU 构图耗时与按切片复用](results/H1/cpu-geometry-profile-2026-12-02/README.md) | 四个训练块的 CPU 批准备中，200 µm 构图占 91.94%。在另一张切片的 82 个块上，按切片复用将几何准备加快 6.27–6.40 倍，所有邻居与距离逐字节一致。 |
| [H1 · 快速精确构图与单块预取](results/H1/fast-geometry-2026-12-02/README.md) | 同断点三个训练步骤回放，原构图与逐块网格耗时中位数为 64.86、22.29 秒。集成网格串行与单块预取为 21.05、17.79 秒。 |
| [J2 · Novae 双卡训练计时](results/J2/novae-ddp-timing-2026-12-02/README.md) | 两张 NVIDIA L20 在一张含 24,406 个细胞的人脑切片上完成 3 轮、141 次同步更新，完整训练轮耗时中位数 20.73 秒。 |
| [H2/K7 · 第 4,800 步预检](results/H2/step4800-panel-2026-12-03/README.md) | 13 张验证切片，26 个块，39,206 个核心细胞；配对评估半 panel 下的表示与重建。 |
| [B7 · 临床患者留出预检](results/B7/icb-patient-folds-2026-12-03/README.md) | 5 名患者、7 条配对，3 个黑色素瘤折和 2 个乳腺癌探索折。 |
| [J2 · Novae + PerturbMLP 黑色素瘤三折](results/J2/novae-icb-2026-12-03/README.md) | 3 名留出患者、4 条配对，336 个共同基因。患者等权 RMSE 为 0.1142。 |
| [H2 · 宫颈跨平台评测输入](results/H2/cervix-inputs-2026-12-03/README.md) | 原生面板各 10,000 个评分中心，共同面板 4,952 个基因。 |
| [H3 · 黑色素瘤三折数据输入](results/H3/melanoma-inputs-2026-12-03/README.md) | 7 个样本、164,364 个观测，三折均保留 336 个共同评分基因。 |
| [A7 · SCP3359 肝病端点输入](results/A7/scp3359-endpoints-2026-12-03/README.md) | 18 位供体、320,694 个肝细胞，发现与留出供体各为 10、8 位。 |
| [H1 · Novae78 一轮正式预训练](results/H1/novae78-epoch1-2026-12-03/README.md) | 8,658 步覆盖 26,055,245 个训练细胞。13 张留出切片的核心细胞加权验证损失为 1.1000。 |
| [H2 · 最终 H1 宫颈同块跨平台评测](results/H2/cervix-final-8658-2026-12-03/README.md) | 两平台各 10,000 个中心，原生面板 iLISI 为 1.0297，MMD² 为 0.3690。 |
| [J2 · 黑色素瘤三折全中心训练](results/J2/novae-icb-fullcoverage-2026-12-03/README.md) | 三折各 12 轮，全中心覆盖、患者等权。336 个基因的患者平均 RMSE 为 0.1690。 |
| [H3 · 四套基准首轮表达预测](results/H3/four-benchmark-pilot-2026-12-03/README.md) | 四项主实验、三项补充实验，12 次微调及 34 条留出预测均已复算。MOSTA 单时点优于两项简单基线，黑色素瘤长随访出现外推失稳。 |
| [A4 · Bench 1 原位扰动数据准备](results/A4/bench1-spatial-inputs-2026-12-03/README.md) | 8 个计数矩阵。Perturb-FISH 含 154,418 个细胞，Perturb-Map 核对 6,363 个注释点位，外部验证集含 229,775 个细胞。 |
| [A4 · Bench 1 局部扰动数据覆盖](results/A4/bench1-local-supervision-2026-12-04/README.md) | 逐行核对 154,418 个 Perturb-FISH 细胞和 7,627 个 Visium 点位。六个成像面板的 1,197,193 个细胞中心已计算同图边界距离。四折的微米距离环均待补足局部监督。 |
| [H3 · 四基准训练准备与梯度验收](results/H3/fourbench-readiness-2026-12-04/README.md) | 四项 CPU 预检。发育、临床和肝病的六个划分通过五项损失梯度检查，三个完整核心块通过训练入口反向。严格版 H1 权重与 Bench 1 局部真值待补。 |
| [H3 · Bench 1 原位扰动正式评测](results/H3/bench1-formal-2026-12-03/README.md) | Perturb-FISH 留出 7 种扰动，H3 RMSE 为 0.06548。Perturb-Map 逐鼠三折为 0.09859。两项平均误差均高于训练组平均变化基线。 |
| [H3 · Bench 1 四模块与五项损失](results/H3/bench1-fourmodules-2026-12-03/README.md) | 7 种扰动和逐鼠三折的 RMSE 分别为 0.07602、0.12820，均高于上轮。四折权重回放通过。 |
| [H3 · Bench 1 细胞表达组成旁路](results/H3/bench1-composition-2026-12-03/README.md) | 同机配对重训后，旁路使 Perturb-Map 的 RMSE 从 0.09652 降到 0.09146，Perturb-FISH 从 0.06222 升到 0.06453。8 份权重回放通过。 |
| [H3 · Bench 1 蓝图五项损失](results/H3/bench1-blueprint-loss-2026-12-04/README.md) | 训练折内定标并验证后，每折重训 12 轮。Perturb-FISH 与 Perturb-Map 的 RMSE 为 0.06384、0.12804，均高于训练组平均变化基线。四份权重回放通过。 |
| [H3 · Bench 1 蓝图五维评分](results/H3/fourbench-blueprint-scores-2026-12-04/bench1/README.md) | Perturb-FISH 留出 7 种扰动，Perturb-Map 按小鼠三折。表中保留可评分维度和缺失真值说明。 |
| [H3 · Bench 3 蓝图五维评分](results/H3/fourbench-blueprint-scores-2026-12-04/bench3/README.md) | 黑色素瘤患者三折，按患者等权，并分层报告应答与非应答组。 |
| [J1 · Bench 1 单细胞扰动基线](results/J1/blueprint-baselines-final-2026-12-04/README.md) | GEARS、CPA 和 CellOT 在两个 Bench 1 数据集共 12 个适用折通过验收。 |
| [J2 · 蓝图预训练编码器基线](results/J2/blueprint-baselines-final-2026-12-04/README.md) | TERRA、Novae + PerturbMLP 和 CellWorld 共 28 个适用折通过验收，附逐折输入覆盖。 |
| [J3 · 蓝图空间动力学基线](results/J3/blueprint-baselines-final-2026-12-04/README.md) | 动作条件 moscot 和 NRDO 启发的反应扩散对照，共 20 个适用折通过验收。 |
| [J4 · 蓝图图生成与传输基线](results/J4/blueprint-baselines-final-2026-12-04/README.md) | Graph Transformer + DDPM 和 Standard OT-CFM，共 20 个适用折通过验收。 |
| [H3 · SpaWorld 四个基准的冻结检验](results/H3/paused-checkpoints-2026-12-04/README.md) | 9/10 个划分已有分数。Bench 1 和 Bench 3 各折完成 12 轮，MOSTA 为第 6 轮，SCP3359 肝病外部检验为第 5 轮。 |
| [J6 · 十种 baseline 的冻结检验](results/J6/paused-checkpoints-2026-12-04/README.md) | 共 43 份逐折评分，包括此前完成的 40 份，以及暂停后用现有检查点评估的 3 份。各方法采用本项目的适配配置。 |
| [J6 · 蓝图 baseline 全量结果](results/J6/blueprint-baselines-final-2026-12-04/README.md) | 十种方法、四套基准共 80 个适用折全部通过验收，每折完成 12 轮。总表保留多步外推与缺失指标说明。 |
