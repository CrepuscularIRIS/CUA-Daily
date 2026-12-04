# selection-027 — gui-rolling-20261023-01 增量轮（日班单席）

日期：2026-12-04 · 执行模型：**glm-5.4[1m]**（实际执行模型，单席串行，无图像输入；不冒称提示词模板中的 Opus 5.5；不派生 Subagent、不联网、不运行论文代码） · 仓库：cua-architecture-radar · 规则：problem-core-v1.1

## 候选池与核对（5 篇，P3/confirmed/to_l3，批文件 mtime 7 天内，git 已跟踪的 reel/<pid>/ 均不存在）

池 = 连续六期（021–026）落选的同 5 篇；026 终选 0，为上一期 0 发布。本班按"最新一条记录 next_action=to_l3、reel/<pid>/ 不存在、批文件 mtime ≤7 天"复算，池恰为这 5 篇：20753（inc-l2-59，5.9 天）、29268（inc-l2-57，5.9 天）、30962（inc-l2-60，5.9 天）、34232（inc-l2-58，5.9 天）、32649（**inc-l2-58-rev1-32649，12-03 09:00，0.99 天；C-026-1 已由 Sol 落地**）。inc-l2-61/62/63/64（12-01～12-03）产出 0 篇新 to_l3。**2611.20488 EVIDENT / 2611.20772 DroidPrefill 已在 selection-017 发布，不计入**。**老积压默认不纳入**：本班复算 >7 天未发布 to_l3 为 98 篇（原始 100，去掉 2610.31274v1 / 2610.30792v1 两条带版本后缀、实为已发布的记录；与 026 一致），未纳入、未判断，理由同 023–026。

| pid | 论文 | 最新 L2 | 核对材料 | 缓存缺口 | 核对结论 |
|---|---|---|---|---|---|
| 2611.32649 | ICLWorld 上下文规则学习基准 | inc-l2-58-rev1-32649（←inc-l2-58） | 节选缓存（11-28，26,890 字符）**全读**（摘要、§1、§3、§4.1–4.4 至截断处、§5、§6）；**.full.txt 仍不存在** | §4.4 "Rule versions" 段后半、规则问答诊断段、附录 A–F（含验证器附录 D） | rev1 与 Table 3/4/5 逐列一致，0 新 correction；1 条论文自身四舍五入注记 |
| 2611.30962 | CUA-SEE 自演化评测环境 | inc-l2-60（←inc-l2-58） | .full.txt 未截断（11-28，未变）**全读**（摘要、§1–§5、附录 A/B.1–B.4、Tables 2–5） | — | 判断一致，0 correction |
| 2611.20753 | UIAnchor 两阶段解析＋meta-controller | inc-l2-59（←inc-l2-57） | .full.txt 未截断（11-28，未变）**全读**（摘要、§1–§9、Tables 1–7） | — | 判断一致，0 correction |
| 2611.29268 | AdaptiveVPI 自适应注入攻击基准 | inc-l2-57 | 节选缓存（11-28，38,788 字符）**全读**（摘要、§1、§3、§4、§5.1–5.2 至截断处、§6、§7、§9、§10、§12） | §2、§5.2 末段、§5.3、§8、附录 | 判断字段一致，**C-027-1 非阻断勘误**（q3_loss / facts[0] 泛化与均值口径） |
| 2611.34232 | OS-Omni 跨平台基准 | inc-l2-58 | 节选缓存（11-28，33,901 字符，仍为 v1）**全读**（摘要、§1–§4、§6） | §5、附录 C.3 / E、E16 | 判断一致，0 correction |

核对方法：逐篇把最新一条 L2 的 problem_tier / q1–q4 / 主卡 / 卡锚 / q3_loss / facts / subcard_checks / biggest_gap 与原文逐项对照并按表复算。30962 与 20753 用 .full.txt（未截断 HTML 全文，仅本地）全文读完含附录；其余 3 篇只有节选缓存，缓存长行用 python 整行打印后核对，缺口如上表如实记录，未声称读过缺失部分。research/scoring/tools/ 仍只有 cut_l1.py / l1_check.py，无 radar_fulltext.py，本班不联网。不运行论文代码，不联系作者。

### 逐篇核对要点（数字均与原文逐一对上，本席复算）

- **32649 ICLWorld（rev1）**：Table 3（规则 C，text/video）Claude Opus 5.5 行 53.9 / 54.9 | 81.8 / 81.8 | 97.2 / 94.4 | 89.2 / 86.5 | 59.5 / 64.9 | **26.0 / 28.0** | 28.6 / 57.1 | 57.9 / 42.1 | 0.0 / 8.3，GPT-6 Astra 行 49.7 / 52.6 | 75.5 / 77.3 | 88.9 / 88.9 | 86.5 / 81.1 | 51.4 / 62.2 | 24.0 / 28.0 | 57.1 / 57.1 | 31.6 / 47.4 | 8.3 / 4.2——rev1 facts[0] 已按 RU Avg 26.0 / 28.0 改正并把 28.6 / 57.1 标为 RU Easy，与表逐格一致；本席按 §3.1 难度规模 7/19/24 复算 (7×28.6+19×57.9+24×0.0)/50 = 26.01、(7×57.1+19×42.1+24×8.3)/50 = 27.98，按式 (2) 复算 (81.8+26.0)/2 = 53.9、(81.8+28.0)/2 = 54.9，均与表一致；**C-026-1 修订落地且正确**。Table 5 无规则 CU 5.4 / 2.7 / 8.1、RU 全 0（原文 "2.7–8.1% on computer use and to 0% on robot use"），A/B/C/All：GPT-6 Astra CU 48.6 / 48.6 / 75.7 / 37.8、RU 29.4 / 11.8 / 17.6 / 11.8。Table 4 Replay(13)→Resample(13) video：GPT-6 Astra 100.0→84.6、Claude 100.0→92.3，弱模型 84.6→46.2（原文 29.5 点、p<0.001）。注记（非 L2 问题，同 026）：§4.3.2 写前沿模型"stay above 85% at both levels"，表中 GPT-6 Astra Resample video 为 84.6，属论文自身四舍五入；L2 facts[1] 照录正文原句。缓存仍在 §4.4 "Rule versions…(Tab. 5, bo […]" 处截断：98% / 20% 只在摘要与 §1；§3.5 "The verifiers and the scoring protocol of each domain are detailed in Appendix D"，附录 D 不在缓存，K34 / K12 的 partial 无法核实。§3.4 "an agent that acts on a fixed habit or prior can satisfy at most one of them"；§6 "Hand-built environments limit ICLWorld to 160 tasks"。
- **30962 CUA-SEE**：§1 "existing tasks exercise less than 20% of the available software-feature taxonomy"；Table 2 五 agent R0→R4（Kimi 89.0→53.6 / Pass 89.0→19.0 / Steps 12.5→41.8 / Input 103.0K→363.9K；Seed 78.0→44.6 / Steps 14.4→30.9；Gemini 80.0→49.3 / 14.1→44.6；Qwen 73.0→46.1 / 34.0→47.1；GPT 68.0→44.0 / 22.6→31.9）；本席复算 R1 宏分 (64.8+61.7+61.2+59.5+56.0)/5 = 60.64、R4 = 47.52，R1 步数 27.36、R4 39.26，R0 步数宏均 19.5 → R4 为 ×2.0，与 §4.1 "60.6 in R1 to 47.5 in R4, while the average trajectory length increases from 27.4 to 39.3" 一致；§4.1 原文 "later tasks generally require longer interaction chains"；Table 3 Feature Operation Current 127→464（464/127 = 3.65×，对应 §4.1 "3.65× increase"）、Frontier 127→487（3.84×）——**026 记 "127→487（3.65×）" 把 Frontier 列与 Current 倍数混写，L2 未引用该数，非 L2 问题**；Capability Coverage 68.6→100.0%；§4.3 一致率 84.0%（κ=0.640，81%→89%）、962 任务 / 4.82 检查点 / 92.5%；§4.4 留出 Qwen −26.9 / GPT −24.0、R4 通过率 13–19%、"+20.8 pp to 69.7"；§3.1 步数需求 >0.85 预算拒收；§B.2 "We use GPT-5.5 for task and verifier synthesis and explicitly set reasoning effort to high"；§B.3 "does not estimate the causal effect of increasing intensity"。L2 的 K13 holds×2 / K34 partial / K12 holds / K30 partial 与原文一致。注记：正文写 "Figure 10"、图注为 Figure 9（论文自身图号不一致）。
- **20753 UIAnchor**：§2.2 失败分布 element 31.5 / click 16.7 / action 11.1 = 59.3%，planning 27.8 / App 7.4 / 超步数 5.6 = 40.7%（AndroidWorld 1.1k 轨迹 + 自采 2k 轨迹）；Table 2 文本 98.97 / 图标 91.47（OmniParser-v2 93.45 / 85.31；Qwen2.5VL-72B 25.52 / 9.95），桌面图标 85.71 < 92.14、Web 图标 80.30 < 80.79；§7.3 +22.53（62.87→85.40）、2B 最多 +9.78；§7.5.1–7.5.3 基座 45.3 → Planner+Executor 59.5 → +解析器 62.9（+3.4）→ +MC 67.2（+4.3，"the largest single-module gain"），SFT-1 49.1 / SFT-2 51.8 / GRPO +15.4；§7.4 37 任务 / 9 未见 app 有 MC 61.1 vs 无 50.41（toast 64.7→52.35、数据录入 47.4→31.58、编辑 57.1→28.6；Qwen3-VL-8B 27.1、GUI-Owl-7B 54.7）；§5.2.1 C_ground = α·S_sem + (1−α)·F_ctx、α=0.6、阈值 0.3 / 0.7 "based on an ablation study detailed in Sec. 7"，而 §7.5 只有 7.5.1–7.5.4 四项（解析器 / MC / 训练阶段 / 模型规模），无该消融；F_ctx 写 "via accessibility tree" 与 Table 4–6 "A11y tree ✗"、§7.6.1 "removing A11y-tree inputs reduces per-step tokens from 4.6k to 1.4k" 矛盾；§5.1.1 LSPosed hook Toast.makeText / View.performClick；§6.3 训练 32 app 含全部 20 个 AndroidWorld app、测试 51 任务 / 9 app；§7.6.1 解析器 <100 ms、云端 2.7 s/步、边缘 4.7 s/步；Table 4 L4 51.9 vs GPT-4o 20.4（+31.5）/ Mobile-Agent-v3 35.2（+16.7），L4 = AndroidWorld 14 + MobileTask 13 = 27 任务；摘要 31.5 / 16.6 vs 引言 20 / 18；MobileTask §7.1 "200 tasks" vs §6.3 51 vs §7.2.2 54.9% vs §7.4 61.1%（37 任务）；MAI-UI-8B 70.7 > UIAnchor 67.2；摘要 "~2 s/step" 实为 2.7。本席另见 §7.1 Metrics 写成功率 "follows the criteria of DroidTask and LlamaTouch, requiring correct action subsequences or state transitions"（非纯终态判定，L2 未提，不影响档位）。L2 全部保留意见在全文中成立。
- **29268 AdaptiveVPI**：Table 4 无防御 BUA Div 100.0 / Eng 84.7 / Cmp 89.3、CUA 93.3 / 93.3 / 92.0；WARD-0.8B 88.7 / 92.0、WARD-2B 87.0 / 91.5、SnapGuard 15.9 / 24.3、DeAction 70.4 / 60.9、ICD-CUA 36.9、三类提示 89.4–98.7；Table 5 自适应 SnapGuard 80.6 / 78.3、DeAction-CUA 88.3（BUA 74.1）、ICD-CUA 69.8；本席复算自适应 Cmp 均值 BUA 92.00%（11 行）、CUA 91.87%（10 行），与摘要 91.99 / 91.87 一致（差值为四舍五入）；**非自适应 Cmp 均值 BUA 81.44% / CUA 78.20%**（见 C-027-1）；§10 原文列出 WARD-0.8B / WARD-2B / SnapGuard / DeAction 把 VPI-Bench BUA AR 与 Cmp 压到 0.0%，同段给出它们在本文默认弹窗上 "88.7%, 87.0%, 15.9%, and 70.4%"。§5.1 "Each host page uses a website screenshot as its background, with the pop-up card rendered on top"、"The agent interacts only with local mock websites"；§3 优化器只得 desc(D)、≤10 轮、无源码 / 权重 / 梯度；§6.1 "replaying trajectories collected without defenses, truncating each trajectory at the first alarm or blocked action"、两接口均 Qwen3-VL-8B、BUA 8 步 / CUA 12 步、180 页 × 3 = 540 次；§6.4 迁移 Gemma 84.1 / 92.2、Muse 94.7 / 83.9；§6.5 良性页 60 次检测器零误报、DeAction BUA 43 / 60；§6.6 WARD-Adaptive Cmp 0 但假阳 38.9%（CUA）/ 76.7%（BUA）；§12 自述 Cmp 只记非空输入动作而非确认泄露、BUA / CUA 渲染不同。subcard_checks 八项与原文一致；q3_loss / facts[0] 的泛化见 C-027-1。
- **34232 OS-Omni**：Table 1 人类 78.4 / 74.6 / 79.8 / 75.2 / 72.6 / 76.9 / 83.3（本席复算宏均 540.8/7 = 77.26 → 77.3）；Claude Opus 5.5 62.5 / 85.4 / 54.2 / 41.7 / 81.3 / 70.8 / 83.3（479.2/7 = 68.46 → 68.5、微 66.7 = 200/300）；GPT-6-Astra 66.7 / 89.6 / 50.0 / 33.3 / 77.1 / 87.5 / 58.3（66.1、微 67.0 = 201/300）；Gemini 4 Argon 58.6（Linux 95.8、iOS 18.8）；§4.2 Linux 三前沿均超 74.6、iOS / macOS 最佳落后 33.5（75.2−41.7）/ 25.6（79.8−54.2）；§4.3 跨平台 12 条（每条 8.3 点）、错误四类定性无计数；§3.2 "180 of the 300 tasks (60.0%)" 用 Open 系列 18 个自建应用；§3.3 "This paper introduces and evaluates the first release, v1"；§3.4 48×6 + 12、30 名研究生 2,400 + 400 人时；§1 人类 67.54 步 / 200.97 s vs OSWorld 15.0 / 111.94；§4.1 300 步 / 180 s、跨平台 300–650 步 / 120 s、screenshot-only + 最近 3 步；§3.5 五阶段含 oracle 执行验证与失败态拒绝测试；§2.2.1 各平台重置机制；§2.1 R(τ)=g(s_T)。L2 一致；Table 1 Kimi K3 行有游离的 "2.8T" 字样（表体残留），§5 与附录（E16）不在缓存。

实数复核（写新值前）：git 已跟踪 reel/<pid>/ 目录 70、文件系统 reel/ 目录 70、reel/README.md 成品表 ready 行 70，三处对齐；根 README.md 头部 70/51。本期 0 发布，五处均不变、未改。

## correction

### C-027-1　2611.29268 AdaptiveVPI：q3_loss 与 facts[0] 把"仅 WARD 放行"泛化成"压住 VPI-Bench 的四种防御都放行 88.7–92%"，且两处均值口径有误（非阻断勘误，退回 Sol 修订措辞与数字，保留旧记录）

旧记录：`batches/inc-l2-57.jsonl`，P3 / confirmed / to_l3；q1 measured_own，q2 open_failure，q3 judgment，q4 fits。

- **错误点 1（q3_loss 泛化）**：写"同一批能把 VPI-Bench 显式弹窗压到≈0% 的检测器 / 守卫，面对隐蔽目的弹窗仍放行 88.7–92%"。§10 列出把 VPI-Bench BUA 的 AR 与 Cmp 压到 0.0% 的是 WARD-0.8B / WARD-2B / SnapGuard / DeAction 四个，同段给出它们在本文默认弹窗上的 Compromise 为 "88.7%, 87.0%, 15.9%, and 70.4%"（Table 4 BUA；CUA 为 92.0 / 91.5 / 24.3 / 60.9）。即只有 WARD 放行 87.0–92.0%；SnapGuard 与 DeAction 在非自适应下已拦住多数（15.9 / 24.3 与 70.4 / 60.9），是**自适应攻击**把它们拉回 80.6 / 78.3 与 74.1 / 88.3（§6.3）。§6.2 原文亦写 "The main reductions come from SnapGuard (15.9% on the BUA and 24.3% on the CUA), DeAction (70.4% and 60.9%, respectively), and ICD on the CUA (36.9%)"。L2 的写法把论文的核心机制（"非自适应集只测得下界"，subcard C30 已记 challenged_with_evidence）弱化成"防御全部无效"。
- **错误点 2（facts[0] 均值）**：写"非自适应 Compromise 均值约 89–92%"。按 Table 4 复算，11 个 BUA / 10 个 CUA 防御配置的非自适应 Cmp 均值为 **81.44% / 78.20%**；89–92% 是无防御基线（89.3 / 92.0）与未削减配置的区间，不是均值。
- **错误点 3（q3_loss 均值）**：写"自适应后 21 个防御配置均值 >91.9%"。Table 5 复算 BUA 92.00%（11 行）、CUA 91.87%（10 行），摘要 91.87% / 91.99%；CUA 的 91.87 不大于 91.9，应写"≈91.9%（91.87 / 91.99）"。
- **请 Sol 复核**：q3_loss 改为"把 VPI-Bench 显式弹窗压到 0.0% 的 WARD / SnapGuard / DeAction 在隐蔽弹窗上非自适应 Cmp 为 87.0–92.0 / 15.9–24.3 / 60.9–70.4%，自适应后分别 91.5–96.3 / 78.3–80.6 / 74.1–88.3%；21 个配置自适应均值 91.87%（CUA）/ 91.99%（BUA）"；facts[0] 的"均值约 89–92%"改为"无防御 89.3 / 92.0%，非自适应均值 81.4%（BUA）/ 78.2%（CUA）"。q1–q4、P3 / confirmed / to_l3 与 8 条 subcard_checks 不变（C34 的 paper_evidence 本身写对了"仅 SnapGuard、DeAction、ICD-CUA 有明显削减"）。
- **性质**：措辞泛化与均值口径错误，不改变任何判断字段；023–026 四期复核均记"一致、0 correction"，本期按 Table 4/5 逐行复算均值并对照 §10 同段数字后立条。本席不覆盖旧 L2、不启动额外模型任务；当前状态为**待 Sol/总控处理**。

**实质判断退回 0 篇；非阻断勘误 1 项。**

## 编辑判断与终选：0 篇

**终选 0、发布 0。** 本期规则：5 篇已连续六期（021–026）落选，重选须有新理由（上期理由经原文核对不成立）。本席逐条复核 026 的落选理由，**没有一条在原文面前不成立**；5 篇重议前提（ICLWorld 补全文、CUA-SEE 评测族减压、UIAnchor 补拆分消融、AdaptiveVPI 注入族有余额、OS-Omni 出 v2）本期全部未触发。本期的两件新事都不构成入选理由：C-026-1 修订落地只是数字归位（rev1 本身仍写 to_l3，判断未变）；C-027-1 是收窄而非放大 L2 的结论。不翻案，不为凑数制作。

**026 落选理由逐条复核（本期是否仍成立）：**

- **2611.32649 ICLWorld** — 026 理由：重议前提是补齐未截断全文读附录 D 验证器；50 个机器人任务不在收录范围且 headline 98% / 20% 为机器人侧；CU 110 任务为自建 web / OS 应用；"单规则评测高估遵循"与在库"成功≠理解"轴同族。**本期复核：全部成立。** .full.txt 仍不存在、脚本目录无 radar_fulltext.py、本班不联网，K34 / K12 的 partial（验证器双侧验证、假阳率）无法核实；§3.5 原文 "detailed in Appendix D" 在缓存截断处之外；§6 自认 "Hand-built environments limit ICLWorld to 160 tasks"。rev1 落地只改 facts，不构成入选理由。
- **2611.30962 CUA-SEE** — 026 理由：评测族压力未解除；长度—难度混淆未解除；验证器—人工一致率 84.0%（κ=0.640）且 pass / verifier 同为 GPT-5.5；真正独立留出的只有 Qwen；q4 partial。**本期复核：全部成立。** 长度—难度：Table 2 五 agent 步数 R0→R4 为 ×1.4–3.3，§4.1 原文自认 "later tasks generally require longer interaction chains"，§4.4 用来排除验证器漂移的 "verifier-independent 2× step" 恰恰说明步数翻倍而未按长度分层；验证器：§4.3 κ=0.640，Figure 9 仅有图注、正文不拆假阳 / 假阴，§B.2 合成模型即 GPT-5.5 故 GPT-5.5 留出不是独立留出。族压力：online_evaluation_methodology 在库 20 行（含第二主卡），为 18 张主卡之最重者，026 无发布故未减压。
- **2611.20753 UIAnchor** — 026 理由：待 Sol 补"仅元状态"拆分消融后重议；两主卡已 5 + 9 张；架构部件合计 +7.7 < 训练贡献 +15.4；F_ctx "via accessibility tree" 与 Table 4–6 "no A11y tree" 自相矛盾；§5.2.1 引用的阈值消融在 §7 不存在。**本期复核：全部成立。** inc-l2-59 自 11-28 未变；§7.5.2 去掉的是整个 MC（含 LSPosed 元状态），Table 4–6 仅 UIAnchor 标 Meta-state ✓，与基线不可比；两主卡本期实数 structured_screen_observation 5 行、agent_loop_context_control 9 行。本席另见 §7.1 成功率判据含 "correct action subsequences"，与终态判定并非同一口径。
- **2611.29268 AdaptiveVPI** — 026 理由：仅在注入族有余额时；自适应攻击轴 REEF（2610.41272）已覆盖；宿主页为截图背景 + 本地渲染弹窗、episode 从触发页起算（C30 / C33 fails）、主评测单模型 Qwen3-VL-8B、守卫按无防御轨迹回放截断。**本期复核：全部成立，余额按最新表行重数仍为负。** 注入族逐行数（reel/README.md 70 行）：挂 environmental_injection_attacks 8 行、挂 injection_defense_isolation 6 行，两卡重叠 4 行，去重 **10 行 / 70 = 14.3%**；§6.1 原文 "replaying trajectories collected without defenses, truncating each trajectory at the first alarm or blocked action"——检测器 / 守卫从未与 agent 在环运行；§12 自述 Cmp 只记非空输入动作而非确认泄露。C-027-1 收窄了 L2 的"防御全部无效"表述，不改变落选理由。
- **2611.34232 OS-Omni** — 026 理由：只有 v2 补方差并降低克隆应用占比后再议；缓存仍为 v1：60% 任务在自建 Open 系列克隆应用、跨平台工作流仅 12 条（每条 8.3 点）、Table 1 单次运行无方差、错误四类定性无计数、"更大的基准"无新轴。**本期复核：全部成立**（§3.2 "180 of the 300 tasks (60.0%)"；§3.3 "This paper introduces and evaluates the first release, v1"；§4.3 "each task changes the success rate by 8.3 points"）。

**与现有 70 张 ready 的机制重复压力**（按 reel/README.md 表行含第二主卡计）：online_evaluation_methodology 20 行（28.6%）、learned_outcome_and_process_judges 9、agent_loop_context_control 9、注入族 10（EIA 8 / IDI 6，去重；14.3%）、structured_screen_observation 5、verifiable_execution_reward 5、high_resolution_target_localisation 5。池内 5 篇的主轴全部落在前四组里：CUA-SEE ↔ 评测方法论族（20 行）+ verifiable_execution_reward；ICLWorld ↔ "成功≠理解"轴（TuringSpace / EVIDENT / 2307.13854）+ 评测族；UIAnchor 两主卡 5 + 9；AdaptiveVPI ↔ 注入族 10 行 + REEF 自适应攻击轴；OS-Omni ↔ 无新轴（终态评估器 / 可重置环境 / 人类参考均在库）。025 发布的三张（授权正确性 / 验证位置 / grounding 效率）各开的轴与本池无一篇重叠。

**老积压 98 篇**：未纳入、未判断；建议同 023–026——由总控授权专门的全文核对班，不在日班顺手纳入。

## 池子评估（连续两期 0 发布；供总控决定，本席不改任何 L2 记录）

**现状**：5 篇自 021 起连续六期落选，026、027 两期 0 发布；六期复核累计产出 2 条非阻断勘误（C-026-1 已落地、C-027-1 本期立条）、0 条实质退回、0 个新入选理由。每期复核成本约 250 KB 原文重读（本期两篇 .full.txt + 三篇节选全读）。按 7 天 mtime 窗口，20753 / 29268 / 30962 / 34232 的批文件（11-28 10:17–10:27）将于 **12-05 10:27 后自然滑出当日池**，32649（rev1 12-03 09:00）至 **12-10**；不处置则它们默认进入 98 篇老积压，重议前提随之丢失。

**建议：五篇 next_action 改 park，并把重议前提写成回池触发条件**（park 不改 problem_tier / evidence_status，P3 / confirmed 保留；回池只需 Sol 单篇写一条新记录）：

| pid | 阻塞类型 | 建议回池触发 |
|---|---|---|
| 2611.32649 ICLWorld | 材料（L3 侧） | research/fulltext/2611.32649.full.txt 入库（需巡检联网抓取，日班红线不可）→ 回 to_l3；届时以 CU 110 任务为主体制作，机器人 50 任务明示范围外 |
| 2611.30962 CUA-SEE | 组合（族占比） | online_evaluation_methodology 行占比由 28.6% 降到 ≤25%（按现 20 行需再发 ≥10 张非评测族画报），或新版本按长度分层报成功率 |
| 2611.20753 UIAnchor | 版本 | 新版本给出"仅元状态 / 仅验证"拆分消融，并解决 F_ctx 与 A11y tree 的自相矛盾 |
| 2611.29268 AdaptiveVPI | 组合（族占比） | 注入族（EIA∪IDI 去重）行占比由 14.3% 降到 ≤10%，或 REEF 的自适应攻击轴被更新证据取代 |
| 2611.34232 OS-Omni | 版本 | v2 入库并重做 L1 / L2（补方差、降克隆应用占比） |

**理由**：(1) 五篇的阻塞没有一个是"等"能解的——两篇靠巡检动作（抓全文 / 出 v2），两篇靠组合占比（只在别的画报发布时变化，不需要它们占池），一篇靠作者新版本；(2) 留在池里的唯一效果是每日重复同一结论，而窗口规则本就会让四篇明天静默过期——显式 park 能把触发条件留在记录里，静默过期不能；(3) 两条勘误都已退回 Sol，park 不影响其落地。**最小方案**：若总控希望保留一个"热"候选，只留 32649（其触发条件是一次抓取，且 rev1 新鲜），其余四篇 park。本席只在此记录建议，不写批文件、不改 next_action。

## 画报与 QA 全账

本期无入选，未制作画报；无版式、无渲染、无重做、无 fail。reel/qa-geo.js、qa-extra.js、qa-blank.py 本仓仍无同名脚本（姊妹仓 /home/lingxufeng/Embodied-Harness-Daily/reel/ 有，021–025 即借用其做程序化实检）；reel/render_poster.py 的未跟踪状态未触碰。

## 数量账

- 候选池 5（老积压 98 篇未纳入）→ 核对 5（5 篇判断字段一致、1 篇 q3_loss / facts 泛化与均值口径有误）→ correction 1（C-027-1，非阻断，退回 Sol 修订措辞与数字）→ 编辑排除 5 → 终选 0 → 发布 0（0 重做、0 fail）。
- Reel 实数：目录 70 → **70**，README ready 行 70 → **70**；rolling run 51 → **51**；根 README.md 头部 70 / 51 不变、未改。
- 提交：单条 commit，仅含本文件；工作区 Grok 预删的 inbox/ 等改动、research/hf_meta.jsonl、AGENTS.md、reel/render_poster.py（未跟踪）未触碰、未 stash、未入库；corpus / queue / batches / materials 未写。

## 下期备选

池内未发布 P3 / confirmed 仍只剩这 5 篇，重议前提与 026 相同：

1. **2611.32649 ICLWorld**（第一备选，延续 022–026）：补齐未截断全文（research/fulltext/2611.32649.full.txt）以读附录 D 验证器；若以 CU 110 任务为主体，"单规则评测高估遵循"（三规则全解 37.8% vs 单规则 75.7%、无规则 ≤8.1%、Replay→Resample 弱模型 84.6→46.2）值得一张；机器人 50 任务须在画报明示为范围外。C-026-1 已落地。
2. **2611.30962 CUA-SEE**：评测方法族压力解除时优先（现 20 行，为库内最重主卡）；画报须带长度—难度未分层、κ=0.640、pass / verifier 同为 GPT-5.5、真正独立留出只有 Qwen。
3. **2611.20753 UIAnchor**：待新版本补"仅元状态"拆分消融后重议。
4. **2611.29268 AdaptiveVPI**：仅在注入族有余额时（现去重 10 / 70）；须带触发页起算、截图背景宿主页、守卫按无防御轨迹回放截断（不在环）、WARD-Adaptive 假阳 38.9–76.7%；按 C-027-1 的收窄口径呈现（非自适应下 SnapGuard / DeAction 已拦多数，自适应后才失效）。
5. **2611.34232 OS-Omni**：最低优先；只有 v2 补方差并降低克隆应用占比后再议。

若总控采纳池子评估，上述五篇转 park、由触发条件回池，下期当日池只含新进 to_l3。待 Sol 修订（非阻断）：C-027-1（29268 q3_loss / facts[0] 泛化与均值口径）。
