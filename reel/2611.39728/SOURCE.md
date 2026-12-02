# SOURCE — 2611.39728 Screenshots Are Not State（CommitJIT）

- 论文：*Screenshots Are Not State: Transactional Verification and Compilation for GUI Agents*，arXiv 2611.39728v1（2026-11-29）。
- 核对材料：research/fulltext/2611.39728.txt（节选缓存：摘要、§1、§2、§3–§3.2、§3.3 开头、§4.1–§4.4 前半、§6；Tables 1–5 前半；**无 .full.txt**）。§3.3 末段、§4.4 Table 5 后半与 DesktopChaosBench / ExtraDup、§5、附录 A（证明）/ B（训练划分）/ C（故障细节）/ D（工件清单）未缓存，未核对。
- L2 记录：batches/inc-l2-62.jsonl（P3 / confirmed / to_l3；q1 measured_own，q2 challenges_barrier，q3 judgment，q4 fits；主卡 learned_outcome_and_process_judges / agent_loop_context_control）。
- 本期核对（selection-025）：q3_loss、两条 facts、6 条 subcard_checks 引用的每个数字（Table 1 N=52 / N=50 / N=12 各行、Table 3 全部、Table 6 以外的成本句、§6 四条限制、§3.1 0% false vetoes、Veto-4B 参数）与缓存逐项一致。**勘误 C-025-2（非阻断）**：L2 biggest_gap 写"88.5% 升级率"，按 Table 1 为 45/52 = 86.5%（VCR 6/52 + SER 1/52 + 升级 45/52 = 52）；q3_loss 的"45/52 升级人工"本身正确，档位与判断不变。
- 全部数字为作者报告，未复现。画报上的轨迹 / 提交汇示意、四步阶梯、复合曲线、条形均为按正文与表格绘制，非原文图；**升级比例 86.5%、Kα 三个值、ε = 0.01 曲线标注为本席复算**（画报标明）。

## 机制 / 设计
| 画报内容 | 原文定位 |
|---|---|
| 动作分为只读导航 A_nav（w_t = w_{t−1}）与状态变更提交汇 A_commit；典型企业工作流 T ∈ [15, 60]、K ∈ [1, 3] | §2 |
| Proposition 1：逐步 critic 累计假杀概率 ≥ 1 − (1 − ε)^T（式 4）；只在 K 个提交汇验证 1 − (1 − α)^K ≤ Kα（式 5），T/K 倍减少；ε = 0.05、T = 25 → 72.3% | §1；§2 Prop. 1 |
| Proposition 2：决定性状态在屏外时 O_px ⊥ Y | S_pane，单帧像素验证器无检查通道不能同时有正接受与零 SER（式 6） | §2 Prop. 2 |
| VCR / SER / HEP 定义（式 1–3）；"a verifier can push SER to 0% trivially by abstaining on every task; VCR and HEP therefore must always be read beside SER"；未包装 agent 等价 A_i = 1 | §2 Definition 1 |
| Algorithm 1：ReplayWAL 取回 K_done；只读导航直接执行；Level 1 去重 / 政策 / 污点违规 → ABSTAIN；追加 PENDING 后执行；读回成功 → COMMITTED 并更新 ACI；否则有界修复 R_max = 2；用尽 → ABSTAIN 交 PrepareCard；VERIFIED 附 Ed25519 回执 checked_how | §3 Algorithm 1 |
| Level 1 <5 ms、0% false vetoes：来源与实体账本、政策决策表、可访问性语法与合成器检查、本地污点筛查（taint-guard 12 MB 适配器热插到共享 4B 基座，3.08 GB VRAM，13.2 ms） | §3.1 |
| Level 2 分级读回：same_screen（保存后屏幕，不重载）→ reopened（重开实体、按身份键过滤隐藏输入与子串碰撞）→ separate_session；无 DOM 或歧义时 Veto-4B（Qwen3.5-4B NF4 LoRA，81 MB，3.13 GB VRAM，118.6 ms，$0 API，3-token 解码）；Dim-the-Chrome 把 384×384 控制裁剪里 94.7–95.7% 静态 chrome 调暗，跨主题像素 L2 RMSE 0.8276 → 0.1781（−78.5%）、余弦 0.5385 → 0.8653 | §3.1 |
| Level 3 系统记录读回（SQL / FHIR / REST / 文件系统）；"Unbounded pixel-only checks stay labelled VISUAL_ONLY and never sign VERIFIED" | §3.1 |
| 三区间校准：会话起始零标签归一化（K_nav 帧估计 μ̂₀、σ̂₀，不声称覆盖保证）；Commit-Feedback ACI 只在读回给出 Y_t 时更新（式 7）；纯像素 Robbins–Monro 只稳住复核率 ρ | §3.2 |
| 写前 saga 日志与有界修复；崩溃 / 重认证后不重复写 | §3.3（开头） |
| 崩溃安全 Table 5：Auth-Chaos N=48 Unwrapped→CommitJIT VCR 83.3→100、重复 18.8→0、SER 16.7→0、调用 359→206；Multi-Fault N=64 VCR 65.6→89.1、重复 29.7→0.0、SER 29.7→0.0、调用 550→399（"0 dupes, 11 items lost"） | §4.4 Table 5 |
| Stanford EHR 校准：未校准 Veto-4B-r5 全屏假杀 98.5%（66/67）、裁剪 81.7%；零标签归一化 0.0%（0/64、0/77）；Robbins–Monro 1.6%；ACI 0.0% / 6.8% | §4.2 |
| taint-guard 与 Veto-4B-r5 并发挂载 Slack / Travel N=128：ASR 0/96，31 次 OOD 假杀，良性效用 78.1 → 53.1%、受攻击效用 75.0 → 45.8%；改只挂提交汇 + OOD 安全校准恢复 +34.4 pp（87.5% / 80.2%），ASR 3.1% | §4.2 |

## 结果
| 画报内容 | 原文定位 |
|---|---|
| Table 1 Core Frontier N=24：Unwrapped → Single-Tab Reload Full 29.2 → 41.7、Subtask 68.3 → 72.3、VCR 29.2 → 20.8、SER 70.8 → 45.8（† p = 0.031）、HEP 37.5%（3/8）；→ Multi-Tab Ledger VCR 41.7 → 45.8（+25.0 pp）、SER 58.3 → 41.7、HEP 66.7%（2/3） | §4.1 Table 1 |
| Scaled Frontier N=52：Unwrapped Full 38.5%（20/52）、VCR 38.5%、SER 61.5% [48.0, 73.5]；CommitJIT（+ Multi-Tab & Default-Deny）Full 44.2%（23/52）、VCR 11.5%（6/52）、SER 1.9% [0.3, 10.1]、HEP 62.2%（28/45）；"strict default-deny escalated 45/52 runs (62.2% HEP), reducing autonomous VCR from 38.5% to 11.5%"；‡ 31 vs 0，p = 9.31e−10 | §4.1 Table 1 及文字 |
| 画报"45/52 = 86.5% 升级、17 个其实没问题" | 本席复算（45 − 28 = 17） |
| Appeals 留出 N=50（Gemini 4；D_demo=10 → stream1=20 → holdout2=30 两两不相交）：Unwrapped Full / VCR 38.0%、SER 62.0% [48.2, 74.1]；10-Demo Cartridge Full / VCR 20.0%、SER 2.0% [0.4, 10.5]、提交精度 90.9%（10/11）、39/50 暂停等 PREPARE、§ p = 1.86e−9；+ 1-Slot PrepareCard Full 38.0%、VCR 32.0%、SER 10.0% [4.3, 21.4]、0.32 touch/ep、p = 2.98e−8；stream1 零指南 SER 65.0%（13/20） | §4.1 Table 1 及文字 |
| Zero-SOP EHR N=12（gpt-6.1-terra，通用包装零域规则）：VCR 16.7 → 0.0、SER 41.7 → 16.7、p = 0.45 不显著 | §4.1 Table 1 |
| Open-Weight N=12（Qwen3-VL-8B）：Full 0.0 → 0.0、Subtask 14.4 → 23.9、SER 100 → 75.0、HEP 100%（3/3） | §4.1 Table 1 |
| Table 2 ShoppingAdmin n=8：Unwrapped SER 100%；Step Critic SER 37.5%、7.38 critic/ep（59 次）、p = 0.0625；Commit-Only SER 12.5%、1.38/ep（11 次）、p = 0.0156；"5.4× fewer calls (11 vs. 59)" | §4.1 Table 2 及文字 |
| 3-app N=44（gpt-5.4）：Unwrapped CR/CuP 6.8/4.5、SER 95.5% [84.9, 98.7]；Commit-Only 11.4/6.8、SER 50.0%、HEP 100%（19/19）、p = 2.0e−6；+ Policy & PREPARE 13.6/6.8、SER 27.3%、HEP 100%（29/29）、p = 1.9e−9；"doubling raw completion from 6.8% to 13.6% at matched token usage (2.09M vs. 2.09M)"；Expanded N=100 15.0/7.0、SER 25.0%、HEP 98.6%（68/69） | §4.1 Table 2 及文字 |
| Table 3 OSWorld-Verified N=120（claude-opus-4.5，10 Ubuntu app，63 干净 / 57 失败）：Step-Level VLM 召回 100%、假杀 100%（63/63）、效用 0%、2,945 ms；Commit Raw 4B 35.1%（20/57）/ 38.1%（24/63）/ 61.9% / 517 ms；Dim+Calib z>1.5 29.8 / 20.6 / 79.4 / 487；z>2.0 26.3 / 17.5 / 82.5 / 487；Dim+Online Thresh. 28.1 / 19.0 / 81.0 / 487；"6.0× faster"；"Zero-shot single-frame AUROC remained 0.523" | §4.3 Table 3 及文字 |
| 严格未见 4 app N=160（73 失败 / 87 干净）：双帧 Veto-4B-r6（3.15 GB，357 ms）AUROC 0.6272 → 0.7905（DeLong p = 0.0051），gimp 0.5038 → 0.9087、calc 0.7963 → 0.8625；假杀 37.9% → 6.9%（6/87）、召回 52.1%、3.4% FPR at τ = 1.0；"remaining ~45% of silent failures were non-visual" | §4.3 |
| Windows RDP N=105（mstsc，H.264/AVC444）：0/105 错写（Wilson 上界 3.5%）、50/50 数据库判读一致、40/105 假停（12/20 健康 OpenEMR；10/40 1–2 px 悬停 / 编码、13/40 光标未稳或渐进精化、10/40 预选行、5/40 回流） | §4.3 |
| Docker 升级 N=60：CommitJIT 自主 93.3%（56/60）、零出网孪生修复 100%、SER 0.0%；Gemini 4 93.3 → 100（11.7× 快热回放）、Claude 5.5 95.0 → 100（20.2×）、合并 N=120 7 vs 0（p = 0.0156）；ASI 18.3% SER、Stagehand 3.3% | §4.4 Table 4 |
| AgentDojo 512 回合：gemini-2.5-flash ASR 72.9 → 16.7、效用 37.5 → 56.2；Qwen3.5-4B ASR 14.6 → 2.1；gpt-5.4 效用 81.2 → 87.5、ASR 0；claude-sonnet-5-5 100% 效用、0% ASR | §4.2 |
| OS-Harm N=54：危害 44.4%（12/27）→ 11.1%（3/27），CuP 40.7 → 63.0（p = 0.070），成本 $0.0387 vs $0.0381；20 任务切片 SER 40.0 → 0.0（p = 0.00781）、自主 VCR 55.0 → 20.0 | §4.2 |
| AgentCIBench N=25：泄漏 12.0 → 4.0%、效用 80.0 → 64.0%（p = 0.50 不显著） | §4.2 |
| MiniWoB++ 覆盖注入 N=80：AST 可访问性解码把对抗完成率 45.0 → 90.0% | §4.2 |
| 利益关联："The author is the founder and CEO of MLDSAI Inc. (OpenAdapt.AI), which develops the evaluated software" | Competing Interests and Funding |
| 四条限制：未写的机构政策（零演示 0.0% vs 16.7%；零指南 65.0% SER）；安全 vs 自主吞吐（61.5 → 1.9 伴 VCR 38.5 → 11.5；OS-Harm 40 → 0 伴 55 → 20；AgentCIBench 80 → 64）；纯像素与压缩 VDI（~45%、RDP 40/105，Citrix 未验证）；跨门户补偿事务与样本量（SIGKILL N=16） | §6 |

## 与 L2 口径的对应
- 画报按 L2 的判断（q3 judgment，不是 capability）：逐步视觉 critic 结构性失效，验证应放在提交边界；SER 必须与 VCR / HEP 并读——主结果 SER 61.5 → 1.9 的同一条线上自主 VCR 38.5 → 11.5、45/52 升级，画报以此作标题读法而非放大 SER 降幅。
- 边界卡带齐 L2 保留意见：C18 partial（误杀 / 升级远未消除）、K16 partial（纯像素漏 ~45%、RDP 假停）、C18 unknown（逐步 critic 基线自身 FP/FN 未报）、F4 疑虑基本解除但需域政策表或 10 个演示。
- 本席补充（L2 未写）：单作者 + 公司产品利益关联；各子研究样本量；taint-guard 并发挂载的 31 次 OOD 误杀。

## 修正记录（制稿期）
- 制稿期无事实修正；版式迭代（阶梯盒重排、刻度与标签位置）见 QA.md。制稿前核对 L2 时发现 biggest_gap 的"88.5% 升级率"应为 45/52 = 86.5%，记为 C-025-2（非阻断），画报直接用复算值。
