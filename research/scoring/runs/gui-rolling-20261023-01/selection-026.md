# selection-026 — gui-rolling-20261023-01 增量轮（日班单席）

日期：2026-12-03 · 执行模型：**glm-5.4[1m]**（实际执行模型，单席串行，不冒称提示词模板中的 Opus 5.5；无图像输入） · 仓库：cua-architecture-radar · 规则：problem-core-v1.1

## 候选池与核对（5 篇，P3/confirmed/to_l3，批文件 mtime 7 天内，git 已跟踪的 reel/<pid>/ 均不存在）

池 = 连续落选 5 篇（021–025 五期），L2 记录在 inc-l2-57/58/59/60，自 11-28 起无新记录（inc-l2-61/62/63 于 12-01～12-02 产出 0 篇 to_l3）。本班按"最新一条记录 next_action=to_l3、reel/<pid>/ 不存在、批文件 mtime ≤7 天"复算，池恰为这 5 篇；**2611.20488 EVIDENT / 2611.20772 DroidPrefill 已在 selection-017 发布，不计入**。**老积压默认不纳入**：本班复算 >7 天未发布 to_l3 共 98 篇（paper_id 去 v1 后缀后；023–025 记 99，差 1 为 mtime 窗口与后缀口径），本期未纳入、未判断——理由同 023–025：池内 5 篇已需逐篇全文复核，任何积压篇纳入都要新的全文核对，超出日班预算。

| pid | 论文 | 最新 L2 | 核对材料 | 缓存缺口 | 核对结论 |
|---|---|---|---|---|---|
| 2611.30962 | CUA-SEE 自演化评测环境 | inc-l2-60（←inc-l2-58） | .full.txt 未截断（11-28，未变）**全读**（摘要、§1–§5、附录 A/B.1–B.4、Tables 2–5） | — | 判断一致，0 correction；1 条论文自身图号注记 |
| 2611.20753 | UIAnchor 两阶段解析＋meta-controller | inc-l2-59（←inc-l2-57） | .full.txt 未截断（11-28，未变）**全读**（摘要、§1–§9、Tables 1–7） | — | 判断一致，0 correction |
| 2611.29268 | AdaptiveVPI 自适应注入攻击基准 | inc-l2-57 | 节选缓存（11-28，未变）**全读**（§1、§3–§7、§9、§10、§12，Tables 1–6/9/12/13） | §2、§5.2 末段、§8、附录 8/10/11 | 判断一致，0 correction |
| 2611.32649 | ICLWorld 上下文规则学习基准 | inc-l2-58 | 节选缓存（11-28，未变）**全读**（§1、§3、§4.1–4.3、§5、§6）；**.full.txt 仍不存在** | §4.4 后半、附录 A–F（含验证器附录 D） | 判断一致，**C-026-1 非阻断勘误**（facts 列错位） |
| 2611.34232 | OS-Omni 跨平台基准 | inc-l2-58 | 节选缓存（11-28，未变，仍为 v1）**全读**（§1–§4、§6） | 附录 C.3/E、E16 | 判断一致，0 correction |

核对方法：逐篇把最新一条 L2 的 problem_tier / q1–q4 / 主卡 / 卡锚 / facts / subcard_checks / biggest_gap 与原文逐项对照，并按表复算。30962 与 20753 用 .full.txt（未截断 HTML 全文，仅本地），全文读完含附录；其余 3 篇只有节选缓存，缓存长行用 python 整行打印后核对，缺口如上表如实记录，未声称读过缺失部分。research/scoring/tools/ 只有 cut_l1.py / l1_check.py，无 radar_fulltext.py，本班不联网。不运行论文代码。

### 逐篇核对要点（数字均与原文逐一对上）

- **30962 CUA-SEE**：§1 "existing tasks exercise less than 20% of the available software-feature taxonomy"；Table 2 五 agent R0→R4（Kimi 89.0→53.6 / Pass 89.0→19.0 / Steps 12.5→41.8 / Input 103.0K→363.9K；Seed 78.0→44.6 / Steps 14.4→30.9；Gemini 80.0→49.3 / 14.1→44.6；Qwen 73.0→46.1 / 34.0→47.1；GPT 68.0→44.0 / 22.6→31.9）；本席复算 R1 宏分 (64.8+61.7+61.2+59.5+56.0)/5 = 60.64、R4 = 47.52，R1 步数 27.36、R4 39.26，R0 步数宏均 19.5 → R4 39.3 为 ×2.0，与 §4.1 "60.6 in R1 to 47.5 in R4, while the average trajectory length increases from 27.4 to 39.3" 及 L2 "宏平均约 ×2.0" 一致；§4.1 原文 "later tasks generally require longer interaction chains"；Table 3 Feature Operation 127→487（3.65×）、Capability Coverage 68.6→100%；§4.3 400 条 Kimi 轨迹一致率 84.0%（κ=0.640，81%→89%）、962 任务 / 4.82 检查点 / 92.5%；§4.4 留出 Qwen −26.9 / GPT −24.0、R4 通过率 13–19%、"+20.8 pp to 69.7"；§3.1 步数需求 >0.85 预算拒收；§B.2 "We use GPT-5.5 for task and verifier synthesis and explicitly set reasoning effort to high"；§B.3 "It does not estimate the causal effect of increasing intensity"。L2 的 K13 holds / K34 partial / K12 holds / K30 partial 与原文一致。注记（非 L2 问题）：论文自身图号不一致——一致率正文写 "Figure 10"，图注为 Figure 9，效率段亦写 Figure 10。
- **20753 UIAnchor**：§2.2 Fig.3 失败分布 element 31.5 / click 16.7 / action 11.1 = 59.3%，planning 27.8 / App 7.4 / 超步数 5.6 = 40.7%（AndroidWorld 1.1k 轨迹 + 自采 2k 轨迹）；Table 2 文本 98.97 / 图标 91.47（OmniParser-v2 93.45 / 85.31；Qwen2.5VL-72B 25.52 / 9.95），桌面图标 85.71 < 92.14、Web 图标 80.30 < 80.79；§7.3 +22.53（62.87→85.40）、2B 最多 +9.78；§7.5.1–7.5.3 基座 45.3 → Planner+Executor 59.5 → +解析器 62.9（+3.4）→ +MC 67.2（+4.3，"largest single-module gain"），SFT-1 49.1 / SFT-2 51.8 / GRPO +15.4；§7.4 37 任务 / 9 未见 app 有 MC 61.1 vs 无 50.41（toast 64.7→52.35、数据录入 47.4→31.58、编辑 57.1→28.6；Qwen3-VL-8B 27.1、GUI-Owl-7B 54.7）；§5.2.1 C_ground=0.6·S_sem+0.4·F_ctx、阈值 0.3/0.7 "based on an ablation study detailed in Sec. 7"，而 §7.5 只有解析器 / MC / 训练阶段 / 模型规模四项；F_ctx 写 "via accessibility tree" 与 Table 4–6 "A11y tree ✗"、§7.2.2 "relies on screenshots (no A11y tree)"、§7.6.1 "removing A11y-tree inputs reduces per-step tokens from 4.6k to 1.4k" 矛盾；§5.1.1 LSPosed hook Toast.makeText / View.performClick；§6.3 训练 32 app 含全部 20 个 AndroidWorld app、测试 51 任务 / 9 app；§7.6.1 解析器 <100 ms、云端 2.7 s/步、边缘 4.7 s/步；Table 4 L4 51.9 vs GPT-4o 20.4（+31.5）/ Mobile-Agent-v3 35.2（+16.7），L4 共 14+13 = 27 任务；摘要 31.5/16.6 vs 引言 20/18；MobileTask §7.1 "200 tasks" vs §6.3 51 vs §7.4 61.1%（37 任务）；MAI-UI-8B 70.7 > UIAnchor 67.2；摘要 "~2 s/step" 实为 2.7。L2 全部保留意见在全文中成立。本席另见 §5.2.3 恢复集写作 {π_back, π_replan, π_reapp, π_avoid} 而正文定义的是 π_redecide，为论文自身不一致，L2 照录集合、非错误。
- **29268 AdaptiveVPI**：Table 4 无防御 BUA Div 100.0 / Eng 84.7 / Cmp 89.3、CUA 93.3 / 93.3 / 92.0；WARD 88.7/87.0（BUA）92.0/91.5（CUA）、SnapGuard 15.9/24.3、DeAction 70.4/60.9、ICD-CUA 36.9、三类提示 89.4–98.7；Table 5 自适应 SnapGuard 80.6/78.3、DeAction-CUA 88.3（BUA 74.1）、ICD-CUA 69.8；本席复算自适应 Cmp 均值 BUA 1012.0/11 = 92.0、CUA 918.7/10 = 91.87，与原文 91.99 / 91.87 一致；Table 4 共 11 行（Embedding-T 仅 BUA）→ 11 BUA / 10 CUA，与摘要 "10 defense configurations for computer-use agents and 11 for browser-use agents" 及 L2 "10 CUA / 11 BUA" 一致；§5.1 "Each host page uses a website screenshot as its background, with the pop-up card rendered on top"、"The agent interacts only with local mock websites"；§5.2 优化器只得 desc(D)、≤10 轮、无源码 / 权重 / 梯度；§6.1 "replaying trajectories collected without defenses, truncating each trajectory at the first alarm or blocked action"、两接口均 Qwen3-VL-8B、BUA 8 步 / CUA 12 步、180 页 × 3 = 540 次；§6.4 迁移 Gemma 84.1/92.2、Muse 94.7/83.9；§6.5 良性页 60 次检测器零误报、DeAction BUA 43/60；§6.6 WARD-Adaptive Compromise 0 但假阳 38.9%（CUA）/ 76.7%（BUA）；§10 Table 9 WARD / SnapGuard / DeAction 把 VPI-Bench 显式弹窗压到 0.0；§12 自述 Cmp 只记非空输入动作而非确认泄露、BUA/CUA 渲染不同；Table 13 规则判定三层指标。L2 一致。
- **32649 ICLWorld**：160 任务 = CU 110（75 web + 35 OS）+ RU 50，难度 CU 36/37/37、RU 7/19/24；Table 3 列序 Overall / CU Avg / Easy / Medium / Hard / RU Avg / Easy / Medium / Hard，Claude Opus 5.5 行 53.9 / 54.9 | 81.8 / 81.8 | 97.2 / 94.4 | 89.2 / 86.5 | 59.5 / 64.9 | **26.0 / 28.0** | 28.6 / 57.1 | 57.9 / 42.1 | 0.0 / 8.3，本席按式 (2) 复算 (81.8+26.0)/2 = 53.9、(81.8+28.0)/2 = 54.9，证实 RU Avg 为 26.0 / 28.0，摘要 "only 27% and 26% of robot-use runs" 亦对应 26.0/28.0 与 24.0/28.0 的均值；**L2 facts[0] 写 "机器人 28.6/57.1" 实为 RU Easy 列 → C-026-1**；GPT-6 Astra 75.5/77.3、24.0/28.0、49.7/52.6 正确；Table 5 无规则 CU 2.7–8.1%、RU 0%，GPT-6 Astra A/B/C 48.6/48.6/75.7 而三者全解 37.8；Table 4 Replay 13 / Resample 13 / Resample 37 / Relocate 37（RU 14/15/17），video Replay→Resample 弱模型 84.6→46.2、29.5 点 p<0.001（论文称前沿 "above 85%"，表中 GPT-6 Astra Resample video 为 84.6，属论文自身四舍五入）；§3.2 13 个自建 web app + 1 个 OS 桌面经 UIverse 渲染；§3.5 "The verifiers and the scoring protocol of each domain are detailed in Appendix D"；§6 "Hand-built environments limit ICLWorld to 160 tasks"。"机器人规则问答 98% / 完成 20%" 在摘要，L2 标 §4.2 的后半在缓存截断处之外，定位不可核、数字有摘要支撑（同 023 注记）。q3_loss / 档位 / 子卡判断不受 C-026-1 影响。
- **34232 OS-Omni**：Table 1 人类 78.4/74.6/79.8/75.2/72.6/76.9/83.3（宏 77.3、微 76.5）；Claude Opus 5.5 62.5/85.4/54.2/41.7/81.3/70.8/83.3（宏 68.5、微 66.7）；GPT-6-Astra 66.7/89.6/50.0/33.3/77.1/87.5/58.3（66.1、微 67.0）；Gemini 4 Argon 58.6（Linux 95.8、iOS 18.8）；§4.2 Linux 三前沿均超 74.6、iOS/macOS 最佳落后 33.5/25.6；§4.3 跨平台 12 条（每条 8.3 点）、错误四类定性无计数；§3.2 "180 of the 300 tasks (60.0%)" 用 Open 系列 18 个自建应用；§3.3 版本化发布 v1/v2/v3，本文只评 v1；§3.4 48×6 + 12、30 名研究生 2,400 + 400 人时；§1 人类 67.54 步 / 200.97 s vs OSWorld 15.0 / 111.94；§4.1 300 步 / 180 s、跨平台 300–650 步 / 120 s、screenshot-only + 最近 3 步；§3.5 五阶段含 oracle 执行验证与失败态拒绝测试；§2.2.1 各平台重置机制；§2.1 R(τ)=g(s_T)。L2 一致；"E16" 为附录标号、不在缓存，属定位注记（同 023/024）。

实数复核（写新值前）：git 已跟踪 reel/<pid>/ 目录 70、文件系统 reel/ 目录 70、reel/README.md 成品表 ready 行 70，三处对齐；根 README.md 头部 70/51。本期 0 发布，五处均不变、未改。

## correction

### C-026-1　2611.32649 ICLWorld：facts[0] 把 Table 3 的 "Robot use Easy" 列当成机器人平均成功率（非阻断勘误，退回 Sol 修订数字，保留旧记录）

旧记录：`batches/inc-l2-58.jsonl`，P3 / confirmed / to_l3；q1 measured_own，q2 open_failure，q3 judgment，q4 fits。

- **错误点**：facts[0] 写 "Claude Opus 5.5 计算机使用 81.8/81.8、机器人 28.6/57.1、总 53.9/54.9"。核对 Table 3（text/video）：28.6/57.1 是 Robot use **Easy** 列，Robot use **Avg.** 为 **26.0/28.0**。复算：Overall = (CU Avg + RU Avg)/2，(81.8+26.0)/2 = 53.9、(81.8+28.0)/2 = 54.9，与表中 Overall 相符；若用 28.6/57.1 则得 55.2 / 69.45，不符。摘要 "succeed on 82% and 76% of computer-use runs but only 27% and 26% of robot-use runs" 对应 Claude 26.0/28.0 均值 27、GPT-6 Astra 24.0/28.0 均值 26，同一 L2 的 q3_loss 写 "机器人使用仅 27%/26%" 本身正确，只有 facts[0] 列错位。
- **请 Sol 复核**：facts[0] 的 "机器人 28.6/57.1" 改为 "机器人 26.0/28.0（Easy 28.6/57.1、Medium 57.9/42.1、Hard 0.0/8.3）"。q1–q4、P3 / confirmed / to_l3 与 5 条 subcard_checks 不变。
- **性质**：引用数字错标，不改变任何判断字段；023/024/025 三期复核均记 "一致、0 correction"，本期按 Table 3 逐列复算后立条。本席不覆盖旧 L2、不启动额外模型任务；当前状态为**待 Sol/总控处理**。

**实质判断退回 0 篇；非阻断勘误 1 项。**

## 编辑判断与终选：0 篇

**终选 0、发布 0。** 本期规则：5 篇已连续五期（021–025）落选，重选须有新理由（上期理由经原文核对不成立）。本席逐条复核 025 的落选理由，**没有一条在原文面前不成立**；5 篇重议前提（ICLWorld 补全文、CUA-SEE 评测族减压、UIAnchor 补拆分消融、AdaptiveVPI 注入族有余额、OS-Omni 出 v2）本期全部未触发，且其中两族的压力有增无减。不翻案，不为凑数制作——昨日 CUA 日班刚发 3 张，池子被消化是正常的。

**025 落选理由逐条复核（本期是否仍成立）：**

- **2611.32649 ICLWorld** — 025 理由：重议前提是补齐未截断全文读附录 D 验证器；50 个机器人任务不在收录范围且 headline 98%/20% 为机器人侧；CU 110 任务为自建 web/OS 应用；"单规则评测高估遵循"与在库"成功≠理解"轴同族。**本期复核：全部成立。** research/fulltext/2611.32649.full.txt 仍不存在，脚本目录无 radar_fulltext.py，本班不联网，K34/K12 的 partial（验证器双侧验证、假阳率）无法核实；§3.5 原文 "detailed in Appendix D" 在缓存截断处之外。本期新发现 C-026-1 为 L2 数字错标，不构成入选理由。
- **2611.30962 CUA-SEE** — 025 理由：评测族压力未解除；长度—难度混淆未解除；验证器—人工一致率 84.0%（κ=0.640）且 pass/verifier 同为 GPT-5.5；真正独立留出的只有 Qwen；q4 partial。**本期复核：全部成立且更重。** 长度—难度：Table 2 五 agent 步数 R0→R4 为 ×1.4–3.3，§4.1 原文自认 "later tasks generally require longer interaction chains"，§4.4 用来排除验证器漂移的 "verifier-independent 2× step" 恰恰说明步数翻倍而未按长度分层；验证器：§4.3 κ=0.640，Figure 9 仅有图注、正文不拆假阳/假阴，§B.2 合成模型即 GPT-5.5 故 GPT-5.5 留出不是独立留出。族压力：online_evaluation_methodology 在库行数本期前已达 20（含 025 的 41659 作第二主卡），为 18 张主卡之最重者。
- **2611.20753 UIAnchor** — 025 理由：待 Sol 补"仅元状态"拆分消融后重议；两主卡已 5 + 8 张；架构部件合计 +7.7 < 训练贡献 +15.4；F_ctx "via accessibility tree" 与 Table 4–6 "no A11y tree" 自相矛盾；§5.2.1 引用的阈值消融在 §7 不存在。**本期复核：全部成立。** inc-l2-59 自 11-28 未变；§7.5.2 去掉的是整个 MC（含 LSPosed 元状态），Table 4–6 仅 UIAnchor 标 Meta-state ✓，与基线不可比；两主卡本期实数 structured_screen_observation 5 行、agent_loop_context_control 9 行。
- **2611.29268 AdaptiveVPI** — 025 理由：仅在注入族有余额时；自适应攻击轴 REEF（2610.41272）已覆盖；宿主页为截图背景 + 本地渲染弹窗、episode 从触发页起算（C30/C33 fails）、主评测单模型 Qwen3-VL-8B、守卫按无防御轨迹回放截断。**本期复核：全部成立，余额按最新表行重数为负。** 注入族逐行数（reel/README.md 70 行）：挂 environmental_injection_attacks 8 行（41272 / 04879 / 04393 / 11971 / 16693 / 22971 / 22223 / 24102），挂 injection_defense_isolation 6 行（04393 / 11971 / 22223 / 29847 / 24102 / 38080），两卡重叠 4 行，去重 **10 行 / 70 = 14.3%**，卡次合计 14；025 写的 "IDI 4 → 5" 漏计 11971（EIA / IDI 双挂），按行应为 5 → 6。昨日 38080 以 IDI 为首挂主卡入库，注入族本期净增 1。证据边界再核：§6.1 原文 "replaying trajectories collected without defenses, truncating each trajectory at the first alarm or blocked action"——检测器 / 守卫从未与 agent 在环运行，"自适应"只优化弹窗文案而不模拟被拦截后的继续行为；§12 自述 Cmp 只记非空输入动作而非确认泄露。
- **2611.34232 OS-Omni** — 025 理由：只有 v2 补方差并降低克隆应用占比后再议；缓存仍为 v1：60% 任务在自建 Open 系列克隆应用、跨平台工作流仅 12 条（每条 8.3 点）、Table 1 单次运行无方差、错误四类定性无计数、"更大的基准"无新轴。**本期复核：全部成立**（§3.2 "180 of the 300 tasks (60.0%)"；§3.3 "This paper introduces and evaluates the first release, v1"；§4.3 "each task changes the success rate by 8.3 points"）。

**与现有 70 张 ready 的机制重复压力**（按 reel/README.md 表行含第二主卡计）：online_evaluation_methodology 20 行、learned_outcome_and_process_judges 9、agent_loop_context_control 9、注入族 10（EIA 8 / IDI 6，去重）、structured_screen_observation 5、verifiable_execution_reward 5、high_resolution_target_localisation 5。池内 5 篇的主轴全部落在前四组里：CUA-SEE ↔ 评测方法论族（20 行）+ verifiable_execution_reward；ICLWorld ↔ "成功≠理解"轴（TuringSpace / EVIDENT / 2307.13854）+ 评测族；UIAnchor 两主卡 5 + 9；AdaptiveVPI ↔ 注入族 10 行 + REEF 自适应攻击轴；OS-Omni ↔ 无新轴（终态评估器 / 可重置环境 / 人类参考均在库）。昨日三张新画报（授权正确性 / 验证位置 / grounding 效率）各开的轴与本池无一篇重叠，说明"池子被消化"而非"选题过严"。

**老积压 98 篇**：未纳入、未判断；建议同 023–025——由总控授权专门的全文核对班，不在日班顺手纳入。

## 画报与 QA 全账

本期无入选，未制作画报；无版式、无渲染、无重做、无 fail。reel/qa-geo.js、qa-extra.js、qa-blank.py 本仓仍无同名脚本（姊妹仓 /home/lingxufeng/Embodied-Harness-Daily/reel/ 有）；reel/render_poster.py 的未跟踪状态未触碰。

## 数量账

- 候选池 5（老积压 98 篇未纳入）→ 核对 5（5 篇判断一致、1 篇 facts 数字列错位）→ correction 1（C-026-1，非阻断，退回 Sol 修订数字）→ 编辑排除 5 → 终选 0 → 发布 0（0 重做、0 fail）。
- Reel 实数：目录 70 → **70**，README ready 行 70 → **70**；rolling run 51 → **51**；根 README.md 头部 70/51 不变、未改。
- 提交：单条 commit，仅含本文件；工作区 Grok 预删的 inbox/ 等改动、research/hf_meta.jsonl、AGENTS.md、reel/render_poster.py（未跟踪）未触碰、未 stash、未入库。

## 下期备选

池内未发布 P3/confirmed 仍只剩这 5 篇，重议前提与 025 相同：

1. **2611.32649 ICLWorld**（第一备选，延续 022–025）：补齐未截断全文（research/fulltext/2611.32649.full.txt）以读附录 D 验证器；若以 CU 110 任务为主体，"单规则评测高估遵循"（三规则全解 37.8% vs 单规则 75.7%、无规则 ≤8.1%、Replay→Resample 弱模型 84.6→46.2）值得一张；机器人 50 任务须在画报明示为范围外。待 Sol 落 C-026-1（facts 机器人 26.0/28.0）。
2. **2611.30962 CUA-SEE**：评测方法族压力解除时优先（现 20 行，为库内最重主卡）；画报须带长度—难度未分层、κ=0.640、pass/verifier 同为 GPT-5.5、真正独立留出只有 Qwen。
3. **2611.20753 UIAnchor**：待 Sol 补"仅元状态"拆分消融后重议。
4. **2611.29268 AdaptiveVPI**：仅在注入族有余额时（现去重 10/70，昨净增 1）；须带触发页起算、截图背景宿主页、守卫按无防御轨迹回放截断（不在环）、WARD-Adaptive 假阳 38.9–76.7%。
5. **2611.34232 OS-Omni**：最低优先；只有 v2 补方差并降低克隆应用占比后再议。

待 Sol 修订（非阻断）：C-026-1（32649 facts[0] 数字列错位）。C-025-1 / C-025-2 已由 Sol 以 inc-l2-62-rev1-41659 / inc-l2-62-rev1-39728 落地（12-02），本班未复核其内容（两篇已发布，不在池内）。
