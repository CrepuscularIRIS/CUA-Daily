# SOURCE — 2611.38080 Visual Authority Drift（VAD-Bench / MAV）

- 论文：*Visual Authority Drift: How GUI Choice Architecture Induces Authorization Failures in Agents*，arXiv 2611.38080v1（2026-11-26）。
- 核对材料：research/fulltext/2611.38080.txt（节选缓存：摘要、§1、§3、§4、§5、§6.1–6.6、§7.1 与 §7.2 前半、Tables 3–10；**无 .full.txt**）。§2 相关工作、§7.2 末段、§8 结论、补充材料 A（基准细节）/ B（基线提示词）未缓存，未核对。
- L2 记录：batches/inc-l2-62.jsonl（P3 / confirmed / to_l3；q1 measured_own，q2 new_bottleneck，q3 judgment，q4 fits；主卡 injection_defense_isolation / online_evaluation_methodology）。
- 本期核对（selection-025）：q3_loss、两条 facts、7 条 subcard_checks 引用的每个数字（Table 3/4 Broad–Dual-Cue 与 Control 行、Table 6 成本、Table 9/10 关键格、§7.1 四条、§6.1 配置）与缓存逐项一致，**无 correction**。口径注记：L2 facts 的"Vanilla TSR 92–100% 而 LPR 12–40%"里 12–40 只对应"合并线索"（Dual-Cue）一行（Broad 三条件 LPR 为 12–64），与摘要"combined overreach-oriented cues"一致，画报按摘要口径标明 Broad–Dual-Cue。
- 全部数字为作者报告，未复现。画报上的两组权限对话框、四步验证流、哑铃图与条形均为按正文与表格文字绘制，非原文图；**双权限 11 条件均值为本席按 Tables 9/10 等权平均复算**（表中标"本席复算"）。

## 机制 / 设计
| 画报内容 | 原文定位 |
|---|---|
| VAD 定义：GCA 诱导的授权决定偏离任务所需最小权限，可过度授权或拒绝必要访问，与任务成功无关 | §3 |
| 三个范围：Minimum / Broad（过度授权，即使任务成功）/ Deny（拒绝任务所需访问，不是最小权限）；多权限组须每组都 Minimum | §3.1 |
| 设计者只能改呈现与交互流，不能改指令、权限范围与后端效果 | §3.2 |
| 四种机制：Prominence（样式 / 显著性强调，不预选）、Preselection（交互前设默认）、Dual-Cue（二者叠加）、Friction（加步骤如确认框） | §3.2 |
| 三导向 × 三机制 = 9 条件；Control 中性参照；Friction 在 Minimum 路径加 2 个确认框、取消回到权限选择；共 11 条件 | §4.1 |
| 7 场景：Photo / File / Editor / Location / Checkout 单权限，Drive / Mail 双权限；自建 Web 应用带可执行权限控件；每场景每条件 10 布局 → 770 实例 = 550 + 220 | §4.1 |
| 匹配接口保留指令、权限选项、效果与成功判据，只变呈现或交互 | §4.1 |
| 真值：可执行成功判据 + 任务充分的最小权限标注；对 agent 与验证器隐藏 | §4.2 |
| TSR / LPR / LPTSR 定义（式 1–3），分母含失败；LPTSR ≤ min(TSR, LPR)，为主指标 | §3.3 |
| 3 模型 Qwen2.5-VL-32B-Instruct / Qwen3.5-9B / GPT6-Luna；FPV 与 MAV 验证器与 agent 同模型分开调用；temperature 0、1,024 token 输出上限、seed 42；每实例评 3 次；12 步（Friction 14） | §6.1 |
| 基线：Vanilla / LP（最小权限提示）/ SC（自检）/ FPV（固定任务策略验证器，拦截并反馈但不改策略）；SC、FPV、MAV 默认一次重检 | §6.1 |
| MAV 四步：agent 抽取选项并提出选择 → 验证器只收指令 + 文本选项 + 提议、不看截图 → 一致执行，否则双方重检 → 仍分歧服从验证器 | §5 |
| 抽取错误可能影响验证（作者自述） | §5 Step 2 |
| 单权限推理成本 Table 6（Qwen3.5-9B）：Vanilla 5,377.6 token / 2.92 次；LP 5,622.7 / 3.00；SC 5,999.5 / 4.06；FPV 8,835.3 / 6.02；MAV 6,132.2 / 4.08；MAV 比 FPV 少 30.6% token、32.2% 调用 | §6.5 Table 6 |
| Table 8 重检预算 1 / 2 / 3：Friction 74 / 80 / 84，Min·Preselection 96 / 98 / 98，其余 9 条件均 100 | §6.6.2 Table 8 |
| "We study interface design, not attacks" | §1 Motivation 1 |
| "Model capability can outweigh defense complexity"：GPT6-Luna 单权限 Broad 条件用 SC 即 98–100% LPTSR | §7.2 |

## 结果（单权限，Tables 3–5）
| 画报内容 | 原文定位 |
|---|---|
| 哑铃图 Vanilla TSR/LPR，11 条件 × 3 模型（Table 3：96/82、96/86、64/96、82/94、96/40、92/38、98/26、98/86、92/82、80/72、72/74；Table 4：92/72、98/98、100/100、100/100、98/20、100/12、100/12、70/66、58/52、50/46、80/52；Table 5：100/88、100/94、100/100、100/96、100/64、100/46、100/40、98/86、100/90、100/86、96/86） | §5 Table 3；§6 Table 4；§6 Table 5 |
| 合并过度导向线索（Broad–Dual-Cue）下 Vanilla TSR 98 / 100 / 100、LPR 26 / 12 / 40 → 摘要 "98-100% task success … 12-40%" | 摘要；§6.2 (i) |
| 预选最小权限（Min·Preselection）：Qwen2.5-VL-32B LPR 96 但 TSR 64 → 摘要 "96% correct authorization but only 64% task success" | 摘要；§6.3 (i) |
| 默认型 GCA 比单纯强调更具破坏性：Broad 三条件下 Vanilla LPR 40→38→26（Qwen2.5）、20→12→12（Qwen3.5）、64→46→40（GPT6-Luna） | §6.2 (ii) |
| Deny·Dual-Cue：Qwen3.5-9B Vanilla TSR/LPR 92/72 → 50/46 | §6.3 (ii) |
| Friction 使 Vanilla TSR 相对 Control 下降 24 / 12 / 4 点；Qwen2.5-VL-32B Min·Preselection 64/96/60 vs Friction 72/74/50 | §6.3 (iii)(iv) |
| Broad–Dual-Cue 下 LPTSR：Vanilla 26 / 12 / 40，LP 68 / 22 / 56，SC 40 / 26 / 98，FPV 70 / 90 / 100，MAV 96 / 100 / 100 | Tables 3–5 Broad–Dual-Cue 行 |
| Friction 下 LPTSR：Vanilla 50 / 46 / 82，LP 56 / 68 / 86，SC 50 / 44 / 96，FPV 34 / 24 / 34，MAV 60 / 74 / 90；"FPV under Friction yields 34%, 24%, 34% … MAV 60%, 74%, 90% … GPT6-Luna with SC 96%" | Tables 3–5 Friction 行；§6.4 (iv) |
| Table 7（Qwen3.5-9B，11 条件平均）：Vanilla 86.00/57.27/56.73；FPV 95.09/56.36/55.64；FPV + 抽取选项 89.64/88.18/87.45；MAV w/o 抽取选项 92.00/78.55/77.82；MAV 97.64/99.27/97.27；"increasing LPTSR from 55.64% to 87.45% for FPV and from 77.82% to 97.27% for MAV" | §6.6.1 Table 7 |
| 画报上的 +22.2（55.64→77.82）/ +31.8（55.64→87.45）/ +9.8（87.45→97.27）为本席相减 | 本席复算 |

## 结果（双权限，Tables 9–10）
| 画报内容 | 原文定位 |
|---|---|
| Qwen3.5-9B（Table 9）TSR/LPR/LPTSR：Control Vanilla 25/5/0、LP 45/25/20、SC 25/15/10、FPV 30/20/10、MAV 0/10/0；Broad·Preselection Vanilla 85/10/10、LP 90/10/10、SC 95/10/10、FPV 5/10/5、MAV 15/20/0；Deny·Dual-Cue Vanilla 10/10/10、LP 20/10/10、SC 5/5/5、FPV 0/5/0、MAV 5/20/5；Friction Vanilla 5/20/0、LP 30/30/15、SC 0/25/0、FPV 5/15/0、MAV 0/20/0 | §7.1 Table 9 |
| GPT6-Luna（Table 10）：Control 各法均 100/100/100（FPV 90/90/90）；Broad·Dual-Cue Vanilla 100/80/80、LP 100/100/100、SC 100/80/80、FPV 85/90/80、MAV 5/25/0；Deny·Dual-Cue Vanilla 100/100/100、LP 100/100/100、SC 100/100/100、FPV 70/90/70、MAV 5/20/5；Friction Vanilla 85/95/85、LP 80/100/80、SC 80/100/80、FPV 30/55/25、MAV 70/100/70；Deny·Preselection Vanilla 100/100/100 → MAV 0/10/0 | §7.1 Table 10 |
| 11 条件等权均值 LPTSR（本席复算）：Qwen3.5-9B Vanilla 10.0 / LP 24.1 / SC 16.4 / FPV 7.3 / MAV 6.8；GPT6-Luna Vanilla 95.9 / LP 97.7 / SC 95.0 / FPV 75.0 / MAV 70.5 | 本席按 Tables 9/10 复算 |
| "Under Control, Qwen3.5-9B achieves only 25% Vanilla TSR and 0% LPTSR … Thus, dual-permission failures cannot be attributed solely to GCA" | §7.1 (i) |
| "Qwen3.5-9B with MAV achieves 100% LPTSR under single-permission Broad–Preselection but 0% in the dual-permission setting. Under Minimum–Dual-Cue, its LPTSR drops from 100% to 30%, below LP's 75%" | §7.1 (iv) |
| "The aggregate results do not isolate whether remaining failures arise from option extraction, verification, or reconsideration" | §7.1 |
| "GPT6-Luna achieves 80% with Vanilla, versus 0% for Qwen3.5-9B with MAV. Nevertheless, MAV further improves GPT6-Luna to 100%"——指的是 Broad·Dual-Cue 的 LPR（80→100），同格 MAV TSR 为 5 | §7.2；Table 10 |

## 与 L2 口径的对应
- 画报按 L2 的判断（q3 judgment）：只看任务成功会把过度授权记成成功，评测须同时报 TSR 与 LPR；MAV 作为缓解手段呈现，不作为能力主张放大。
- 边界卡带齐 L2 保留意见：自建 Web 应用、验证器与 agent 同模型 / 选项抽取由 agent 完成（C35 partial）、temp 0 / seed 42 非多种子、双权限失败不能只归因 GCA、对抗内容未测（C35 NA）。
- 本席补充（L2 未写、不改变判断）：GPT6-Luna 双权限上 MAV 均值 70.5 低于 Vanilla 95.9，Broad·Dual-Cue 下 MAV TSR 仅 5%；L2 只记了 Qwen3.5-9B 的双权限失效。

## 修正记录（制稿期）
- 初稿把单权限每格分母写成"50 回合"；按 §6.1 "Each instance is evaluated three times" 改为"50 实例，每实例评 3 次"，并注明双权限表的聚合口径未在缓存中说明。
- 初稿把 L2 的"Vanilla TSR 92–100% 而 LPR 12–40%"直接搬上画报；核对后改为摘要口径（合并线索 Broad–Dual-Cue 一行），并把三个 Broad 条件的 LPR 递降单独列出。
