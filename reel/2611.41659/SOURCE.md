# SOURCE — 2611.41659 Time to Ground（SS-E / H-GATE）

- 论文：*Time to Ground: Can GUI Grounding Match Human Efficiency?*，arXiv 2611.41659v1（2026-11-30）。
- 核对材料：research/fulltext/2611.41659.txt（节选缓存：摘要、§1、§3.1–3.4、§4.1–4.3、§5、Tables 1–3；**无 .full.txt**）。§2 相关工作、§4.4–4.5、附录 A–L（动作空间、场景定义与样本、H-GATE 性质分析、全表、预算扫描、放大结果、失败分解、实验设置、专家计时协议、局限）未缓存，未核对；Table 3 只缓存 A100 与 RTX 3090 的 4 行。
- L2 记录：batches/inc-l2-62.jsonl（P3 / confirmed / to_l3；q1 measured_own，q2 open_failure，q3 judgment，q4 fits；主卡 high_resolution_target_localisation / online_evaluation_methodology）。
- 本期核对（selection-025）：subcard_checks 与 facts 引用的数字（Table 2 人类行与三模型行、ScreenSpot-v2 / VisualWebBench 反超、38 / 14 / 87 / 7 / 5 次、33.33 / 66.67、11 位专家、§3.3 原句）与缓存一致。**勘误 C-025-1（非阻断）**：L2 q3_loss 写"SS-E 上人类 Acc 99.0 vs 最佳模型 18.4"，18.4 是 UI-TARS-1.5-7B 一行；Table 2 最高 Acc 为 Qwen3.5-397B-A17B 42.2、最高 H-GATE 43.0（§4.2 原文亦如此）。"全部远落后"的判断不变，差距按正确口径为 Acc 56.8 点、H-GATE 23.2 点；档位 / q3 / q4 不变。
- 全部数字为作者报告，未复现。画报上的时间尺、示例分、跨基准点图、Acc-S/Acc 条、thinking 哑铃均为按正文与表格绘制，非原文图；**H-GATE 六个示例分数、各差值与"反超 / 落后"点数为本席按公式或 Table 2 复算**（画报标明）。

## 机制 / 设计
| 画报内容 | 原文定位 |
|---|---|
| grounding 是原子能力，延迟累积；高精度靠扩展推理与局部放大 / 裁剪；缺人类参照的系统评测 | §1 |
| 36 类场景由 7 位不同职业的熟练 GUI 用户定出；5 位采集者用常用设备录真实工作与生活；候选任务状态处暂停交互给 agent 留响应时间；剪辑保留原速、不含录制者执行目标动作的状态变化；隐私遮罩并在审查中复核 | §3.1 |
| 时间标注给出目标满足指令的有效区间（跳过键出现 → 广告消失）；空间标注目标区域或点 | §3.1 |
| 质量控制：每题由采集组另外 4 人检查（首位审清晰度 / 空间精度 / 时间有效性 → 创建者修订或重录 → 再两人审 → Codex + GPT-6 Astra High 全帧无时限复核 → 再修订 → 最后 1 人终审） | §3.1 |
| 9,160 题；两级模式 × 七类 × 36 场景；常规 5,149（56.2%）：搜索与选择、编辑与拖拽（最大类 2,634）、顺序操作、视觉检查；时敏 4,011（43.8%）：事件驱动交互、协作与竞争、实时游戏 | §3.2 |
| 11 位专家（极其熟悉、尽快完成）每题均值作参考；"clearly shorter than those expected of typical users"；"gives every task a common time scale … rather than a controlled comparison between humans and agents" | §3.3 |
| pᵢ = hᵢ/(hᵢ+tᵢ)、qᵢ = tᵢ/(hᵢ+tᵢ)、Bᵢ = cᵢpᵢ − qᵢ（式 1–2）；uᵢ = κ + αcᵢ + βBᵢ，边界条件定 κ = 0、α = β = 1；H-GATE = (100/3N)Σ(uᵢ+1)（式 3）；33.33 中性、66.67 人类参照；失败也计入 | §3.4 |
| 画报示例分：正确 t→0 → 100；t = h/3 → 83.3；t = h → 66.7；t = 3h → 50.0；失败 t = h → 16.7；失败 t→0 / ∞ → 0 | 本席按式 1–3 复算 |
| 38 个开放权重模型 / 14 族 / 87 配置（thinking 与非 thinking、多级视觉 token 预算、zoom-in）；vLLM；H200 / A100 / 910C / RTX 3090 / 4090 / 5090 / C550；每配置 5 次、单并发；SS-E 实时回放，Acc 要求落在有效窗口 | §4.1 |

## 结果
| 画报内容 | 原文定位 |
|---|---|
| Table 2 人类行：SS-E Acc-S 100.0 / Acc 99.0 / 2.35 s / H-GATE 66.2；ScreenSpot-Pro 99.2 / 1.46 / 66.2；ScreenSpot-v2 100.0 / 0.97 / 66.7；OSWorld-G 99.9 / 1.11 / 66.6；VisualWebBench 100.0 / 1.06 / 66.7 | §4.1 Table 2 |
| 各基准表中最高 H-GATE（本席按 Table 2 复算）：SS-E 43.0（Qwen3.5-397B-A17B）；ScreenSpot-Pro 60.3（GUI-Owl-1.5-4B）；ScreenSpot-v2 79.8（UI-Venus-1.5-2B）；OSWorld-G 69.8（UI-Venus-1.5-30B-A3B）；VisualWebBench 83.9（UI-Venus-1.5-2B）——与 §4.2 "the best displayed H-GATE across the four existing benchmarks spans 60.3 to 83.9" 一致 | Table 2；§4.2 |
| 各基准表中最高 Acc（本席复算）：SS-E 42.2；ScreenSpot-Pro 72.9（GUI-Owl-1.5-32B）；ScreenSpot-v2 96.5（UI-Venus-1.5-30B-A3B）；OSWorld-G 75.4（UI-Venus-2-9B）；VisualWebBench 92.6（UI-Venus-1.5-30B-A3B） | Table 2 |
| "the highest displayed model Acc and H-GATE in Tab. 2 are 42.2% and 43.0% for Qwen3.5-397B-A17B, against 99.0% and 66.2 in the Human row"；UI-TARS-1.5-7B 在 ScreenSpot-v2 H-GATE 68.1 > 人类 66.7、VisualWebBench 74.7 > 66.6 | §4.2；Table 2 |
| "Every configuration in Tab. 2 drops 5.5 to 14.3 points from Acc-S to Acc"；Qwen3.5-397B-A17B 50.8 → 42.2、UI-Venus-2-9B 44.7 → 33.3、Qwen3.5-9B-T 34.5 → 20.2、UI-Venus-1.5-30B-A3B 40.3 → 29.5、UI-Venus-1.5-8B 37.6 → 26.3、Qwen3.5-27B 38.0 → 32.2、POINTS-GUI-8B 31.7 → 23.2、Qwen3.5-9B 28.6 → 21.7、Holo2-8B 28.5 → 20.9、GUI-Owl-1.5-8B 26.3 → 18.4、UI-TARS-1.5-7B 24.2 → 18.4、ScaleCUA-7B-T 24.2 → 18.7 | §4.2；Table 2 |
| 失败分解（Table E13，8 个 H200 配置）：定位错误 33.87–67.45%；不开 thinking 的 6 个配置证据不足 + 答早了 29.20–39.55%、答晚了 ≤1.69%；Qwen3.5-27B → -T 答早了 1.32 → 0.03%、答晚了 1.12 → 14.89% | §4.2 |
| thinking 三对：ScaleCUA 7B → 7B-T 30.5 → 22.8（延迟 0.89 → 3.28 s，Acc 13.9 → 18.7）；Holo2 8B → 8B-T 35.8 → 20.3（1.37 → 13.86 s，Acc 20.9 → 16.2）；Qwen3.5 9B → 9B-T 36.4 → 11.4（0.74 → 53.90 s，Acc-S 28.6 → 34.5、Acc 21.7 → 20.2）；"7.7 to 25.0 points" | §4.3；Table 2 |
| zoom-in 9 对：Acc +2.65 ~ +9.75，H-GATE 每对 −1.23 ~ −5.52（Figure 5d；逐对值在附录 F，未缓存） | §4.3 |
| 视觉 token 预算：保留 25%–50% 可优化部分架构的 H-GATE；激进压缩破坏空间感知；更少 token 不保证更快（附录 G，未缓存） | §4.3 |
| 显式等待：80 道"上传后再发送"题（全部 Acc-S 100%），UI-Venus-2-9B Acc 0.0 → 48.8、H-GATE 30.2 → 46.3、延迟 0.5 → 3.5 s；Qwen3.5-9B-T 无等待 43.8% Acc / 12.7 s / 39.9；390 道短窗口题（≤3 s）等待只动 ≤0.7 点 | §4.3；§5 |
| Table 3（SS-E 列）：A100 UI-Venus-1.5-30B-A3B 40.3 / 32.2 / 3.85 s / 34.1；A100 UI-Venus-1.5-8B 37.7 / 28.4 / 1.45 / 35.4；RTX 3090 UI-Venus-1.5-8B 37.7 / 25.5 / 6.44 / 21.2；RTX 3090 GUI-Owl-1.5-2B 21.8 / 15.0 / 1.16 / 30.4 | §4.3 Table 3 |
| "The most efficient model varies across hardware"；稠密族加大规模更稳定提升 accuracy 而非效率，MoE 效率潜力强 | 摘要；§1；§5 |
| 评测对象为 38 个开放权重模型（vLLM） | §4.1 |

## 与 L2 口径的对应
- 画报按 L2 的判断（q3 judgment）：只报精度会奖励用推理与缩放换分；H-GATE 把评测改成以人类时间为参照的精度—时间联合；时敏差距（Acc-S → Acc）与"等待比推理顺带等更便宜"是本席据 §4.2–4.3 补充的机制读法。
- 边界卡带齐 L2 保留意见：H-GATE 仿射参数与 Appendix C 性质分析未核、无排名一致性的经验校验；专家计时方式未说明；跨硬件排名数据在附录；单步 grounding 不外推（C26 NA）。
- L2 的 q3_loss 数字按 C-025-1 更正后使用（42.2 / 43.0 而非 18.4）。

## 修正记录（制稿期）
- 初稿跨基准点图把 ScreenSpot-Pro 与 VisualWebBench 的"最高 Acc / H-GATE 模型"抄错（Pro 最高 H-GATE 为 GUI-Owl-1.5-4B 60.3 而非 60.0；最高 Acc 为 GUI-Owl-1.5-32B 72.9；VisualWebBench 最高 Acc 为 UI-Venus-1.5-30B-A3B 92.6），并误写"其余四个基准都反超人类"（ScreenSpot-Pro 落后 5.9）；逐行复核 Table 2 后改正，并改标题为"三个简单基准反超 3.2–17.2 点"。
- 初稿 Table 3 把 UI-Venus-1.5-30B-A3B 行标为 RTX 3090，核对后改为 A100。
