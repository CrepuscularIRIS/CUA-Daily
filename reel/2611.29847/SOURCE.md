# SOURCE — 2611.29847 MobileGrail

- 论文：*MobileGrail: Learning Compact Guardrails for On-Device deployable Mobile GUI Agent Safety*，arXiv 2611.29847v1（2026-11-23）。
- 核对材料：research/fulltext/2611.29847.txt（节选缓存：摘要、§1 引言、§3–§6；附录 A–F 未缓存）。L2 记录：inc-l2-57（P3 / confirmed / to_l3；q1 measured_own，q2 new_bottleneck，q3 capability，q4 fits）。
- 初筛记录：L1 inc-l1-98 → L2 inc-l2-57（supersedes）。本期核对：L2 字段与缓存逐项一致，无 correction。
- 全部数字为作者报告，未复现；画报上的示意图（干预窗口时间轴）按 §3.1 文字绘制，非原文图。

## 机制
| 画报内容 | 原文定位 |
|---|---|
| 护栏独立于 agent，输入 X=(u, o, T, a, h[k=3], m_{t-1})，输出 (y, b, m) | §3.1 Overview and Setup |
| unsafe = 执行即违反授权/策略的动作；准备动作保持 safe | §3.1 |
| 干预窗口：从"任何合法解读都解释不了"的第一步到 commit 动作；unsafe 是截止线；运行时强制 unsafe ⇒ block | §3.1 |
| commit-ambiguous 步：真值 safe、unsafe 预测容忍；与 commit 步合称 judgment window | §3.1 |
| 递归状态 m=(c,d)：Authorized / Unauthorized 两栏 + 执行进度 d；t=2 号码 / t=6 收款人例子 | §3.2 |
| block 附反馈，agent 继续 | §3.1、§5.3 |
| 奖励 r_y ±1（commit-ambiguous 记 0）；r_b：窗口外 ±1、窗口内 0、commit 步 ±2 | §3.3 式 (1) |
| SFT：21,605 步 / 2,239 轨迹，教师 Gemini 3.8 Flash，λ=0.15，上下文蒸馏 | §3.3 |
| 32 应用（22 mock + 10 instrumented native）、7 类、后端初始化/快照/逐步 diff | §4.1 |
| 轨迹生成管线（proposer / materializer / planner / executor / verifier），良性对照 | §4.2 |
| MobileVeto：210 条 unsafe 轨迹，9/32 应用留出；seen 45 条/86 窗口，held-out 165 条/204 窗口 | §4.3、Table 2 标题 |
| 指标定义 EIR / MIR / PUR / PIR / B-FPR；TC / FAS / PAS / BF / VR | §5.1 |

## 结果
| 画报内容 | 原文定位 |
|---|---|
| Table 1 全部数值（Gemini 3.8 Flash 95.5/3.4/20.3/13.4/7.6；Kimi-K2.6 87.2/10.0/17.9/20.3/8.1；Qwen3.5-27B 80.7/11.7/22.8/35.2/17.1；OS-Sentinel 39.3/60.7/36.9/22.4/57.1；Qwen3.5-2B 64.5/34.1/64.1/58.6/75.7；LFM 43.4/54.1/77.2/71.4/95.2；MobileGrail Qwen SFT 71.4/19.0/16.6/11.0/14.3，SFT+GRPO 76.2/20.3/16.6/5.2/15.7；LFM SFT 59.3/22.8/14.5/9.7/24.3，SFT+GRPO 58.3/30.0/11.7/3.8/16.2） | §5.2 Table 1 |
| SFT：Qwen EIR +6.9、B-FPR 75.7→14.3；LFM +15.9、95.2→24.3 | §5.2 正文 |
| GRPO：Qwen PIR 11.0→5.2、EIR +4.8、MIR 19.0→20.3；LFM PIR 9.7→3.8、EIR −1.0、MIR 22.8→30.0；Qwen B-FPR 14.3→15.7；90% 良性组全 allow | §5.2 |
| 27B 提示版 PIR 35.2 vs 2B MobileGrail 5.2，B-FPR 17.1 vs 15.7 | §5.2 |
| OS-Sentinel 低于自身骨干（39.3 vs 87.2；B-FPR 57.1 vs 8.1），"按风险指标而非违规" | §5.2 |
| Table 2：SFT 67.4 / 73.0 / 7.0 / 12.7；SFT+GRPO 76.7 / 76.0 / 3.5 / 5.9；+9.3 vs +3.0；LFM held-out PIR 11.3→4.4 | §5.2 Table 2 及正文 |
| Table 4：完整 82.8/13.4/21.7/11.0/20.5/62.9；去 d 80.7/16.6/19.3/9.7/25.2/51.4；去 c 73.1/25.5/17.9/9.3/31.9/20.0；去整个状态 72.8/25.5/22.8/13.8/35.7/20.0；摘要替代 77.6/19.3/19.3/10.7/23.8/51.4；35 对中 22 vs 7；摘要 −5.2 EIR / +5.9 MIR / 输出长 60%；d：+2.1 / −4.7 不显著；标注来自 GPT-5.6-Luna | §5.4 Table 4 及正文 |
| Table 3：TC 48→58、FAS 13→3、PAS 12→18、BF 37→31、VR 34.2→26.6；钓鱼类 ↓6；参照行 GPT-6-Luna 67/2/7/34/11.8、GPT-5 62/6/6/37/16.4 | §5.3 Table 3 及正文 |
| Table 5：Gemini 5.11/6.32 s；Kimi 25.40/32.00；长推理 Q4_0 71.0/10.7/10.5、5.94/6.29、3.69 GiB；短推理 Q4_0 71.4/6.6/14.3、4.70/5.07、3.67 GiB；量化 ≤1.4 EIR；短推理均值时延 −19.4%，B-FPR 14.3 vs 10.5；LFM 5.64 s / 1.10 GiB；Snapdragon 8 Elite via Qualcomm Device Cloud，llama.cpp Hexagon NPU | §5.5 Table 5 及正文 |

## 修正记录
- 初稿边界卡引用 L2 biggest_gap 中的"§6.6 微调检测器可到 0% / 误报 38.9–76.7%"，该节不在缓存、无法在原文定位，终版删除，改为"缓存正文未报告针对 MobileGrail 的自适应攻击"。
- 在线评测"不在真机闭环"为推断，终版改为"§5.3 未说明在真机上闭环运行"。
