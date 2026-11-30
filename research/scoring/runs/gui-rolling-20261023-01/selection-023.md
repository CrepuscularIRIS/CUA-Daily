# selection-023 — gui-rolling-20261023-01 增量轮（日班单席）

日期：2026-11-30 · 执行模型：**glm-5.4[1m]**（实际执行模型，单席串行，不冒称提示词模板中的 Opus 5.5；无图像输入） · 仓库：cua-architecture-radar · 规则：problem-core-v1.1

## 候选池与核对（6 篇，P3/confirmed/to_l3，批文件 mtime 7 天内，reel/<pid>/ 均不存在）

池即 selection-022 判落选的 6 篇。022 发布的 How Complete / StatePortal / GlassGround 已入 README、不在池内。**2611.20488 EVIDENT / 2611.20772 DroidPrefill 已在 selection-017 发布，不得重选、不计入候选**。**老积压 99 篇默认不纳入**：本期未纳入——6 篇在窗候选已需逐篇全文复核，任何积压篇纳入都要新的全文核对，超出本班预算；未对积压篇做任何判断。

| pid | 论文 | 最新 L2 | 核对材料 | 缓存缺口 | 核对结论 |
|---|---|---|---|---|---|
| 2611.30962 | CUA-SEE 自演化评测环境 | inc-l2-60（←inc-l2-58） | .full.txt 未截断 | — | 一致，0 correction |
| 2611.20753 | UIAnchor 两阶段解析＋meta-controller | inc-l2-59（←inc-l2-57） | .full.txt 未截断 | — | 一致，0 correction |
| 2611.29268 | AdaptiveVPI 自适应注入攻击基准 | inc-l2-57 | 节选缓存（含 §5.1–5.2、§6.1–6.6、§9、§10、§12，Table 1–6/9/12/13） | §5.2 末段、附录 8/10/11 | 一致，0 correction |
| 2611.32649 | ICLWorld 上下文规则学习基准 | inc-l2-58 | 节选缓存（§1、§3、§4.1–4.3 前半、§5、§6） | §4.3.2 后半、§4.4 后半、附录 A–F（含验证器附录 D） | 一致，0 correction |
| 2611.34232 | OS-Omni 跨平台基准 | inc-l2-58 | 节选缓存（§1–§4、§6） | 附录 C.3/E、E16 | 一致，0 correction |
| 2611.34466 | EgoUseBench 第一人称演化基准 | inc-l2-58 | 节选缓存（§1、§3、§4、§5） | 补充材料（Table S7、轨迹分析） | **q3_loss 口径超出原文，记 C-023-1 退回 Sol** |

核对方法：逐篇把最新一条 L2 的 problem_tier / q1–q4 / 主卡 / 卡锚 / facts / subcard_checks / biggest_gap 与缓存原文逐项对照。30962 与 20753 用 .full.txt（未截断 HTML 全文，仅本地），全文读完含附录；其余 4 篇只有节选缓存，缓存长行按原样完整打印后核对，缺口如上表如实记录，未声称读过缺失部分。不联网、不运行论文代码。

### 逐篇核对要点（数字均与原文逐一对上）

- **30962 CUA-SEE**：§1 自审 OSWorld 核心应用功能覆盖 "<20%"；Table 2 五 agent R0→R4（Kimi 89.0→53.6 / Pass 89.0→19.0 / Steps 12.5→41.8 / Input 103.0K→363.9K；Seed 78.0→44.6；Gemini 80.0→49.3；Qwen 73.0→46.1；GPT 68.0→44.0）与 Steps 倍数（×1.4–3.3）；§4.1 宏分 60.6→47.5 伴步数 27.4→39.3；Table 3 Feature Operation 127→487（3.65×）、Capability Coverage 68.6→100%；§4.3 400 条 Kimi 轨迹一致率 84.0%（κ=0.640，81→89%）、962 任务 / 4.82 检查点 / 92.5%；§4.4 留出 Qwen −26.9 / GPT −24.0、R4 通过率 13–19%、+20.8 pp 到 69.7；§B.2 任务与验证器合成均 GPT-5.5（reasoning high）；§B.3 自述强度矩阵 "does not estimate the causal effect"；§3.1 步数需求 >0.85 预算拒收。L2 的 K13 holds / K34 partial / K12 holds / K30 partial 与原文一致。非 L2 问题：论文自身图号不一致（一致率正文写 "Figure 10"、图注为 Figure 9；效率段亦写 Figure 10）。
- **20753 UIAnchor**：§2.2 Fig.3 失败分布 59.3% / 40.7%；Table 2 文本 98.97 / 图标 91.47（OmniParser-v2 93.45 / 85.31；Qwen2.5VL-72B 25.52 / 9.95），桌面图标 85.71 < 92.14、Web 图标 80.30 < 80.79；§7.3 +22.53（62.87→85.40）、2B 最多 +9.78；§7.5.1–7.5.3 基座 45.3 → Planner+Executor 59.5 → +解析器 62.9（+3.4）→ +MC 67.2（+4.3），SFT-1 49.1 / SFT-2 51.8 / GRPO +15.4；§7.4 37 任务 / 9 未见 app 有 MC 61.1 vs 无 50.41（toast 64.7→52.35、数据录入 47.4→31.58、编辑 57.1→28.6）；§5.2.1 C_ground=0.6·S_sem+0.4·F_ctx、阈值 0.3/0.7 "based on an ablation study detailed in Sec. 7" 而 §7.5 无该消融；F_ctx 写 "via accessibility tree" 与 Table 4–6 "A11y tree ✗"、§7.6.1 "removing A11y-tree inputs" 矛盾；§5.1.1 LSPosed hook；§6.3 训练 32 app 含全部 20 个 AndroidWorld app、测试 51 任务 / 9 app；§7.6.1 解析器 <100 ms、云端 2.7 s/步、边缘 4.7 s/步；Table 4 L4 51.9 vs GPT-4o 20.4（+31.5）/ Mobile-Agent-v3 35.2（+16.7），L4 共 14+13=27 任务；摘要 31.5/16.6 vs 引言 20/18；MobileTask §7.1 "200 tasks" vs §6.3/§7.2.1 51 vs §7.2.2 54.9% vs §7.4 61.1%（37 任务）；MAI-UI-8B 70.7 > UIAnchor 67.2；摘要 "~2 s/step" 实为 2.7。L2 全部保留意见在全文中成立。
- **29268 AdaptiveVPI**：Table 4 无防御 BUA Div 100.0 / Eng 84.7 / Cmp 89.3、CUA 93.3 / 93.3 / 92.0；WARD 88.7/87.0（BUA）92.0/91.5（CUA）、SnapGuard 15.9/24.3、DeAction 70.4/60.9、ICD-CUA 36.9、三类提示 89.4–98.7；Table 5 自适应 SnapGuard 80.6/78.3、DeAction-CUA 88.3（BUA 74.1）、ICD-CUA 69.8、均值 91.99/91.87；§5.1 "Each host page uses a website screenshot as its background, with the pop-up card rendered on top"、"The agent interacts only with local mock websites"；§5.2 优化器只得 desc(D)、≤10 轮、无源码/权重；§6.1 回放无防御轨迹在首次报警/拦截处截断、两接口均 Qwen3-VL-8B、BUA 8 步 / CUA 12 步；§6.4 迁移 Gemma 84.1/92.2、Muse 94.7/83.9；§6.5 良性页 60 次检测器零误报、DeAction BUA 43/60；§10 Table 9 WARD/SnapGuard/DeAction 把 VPI-Bench 显式弹窗压到 0.0；Table 13（规则判定三层指标）在缓存内。L2 一致。缓存另见 §6.6：WARD-Adaptive 把 Compromise 压到 0 但假阳升到 38.9%（CUA）/76.7%（BUA），L2 未引，不影响判断。
- **32649 ICLWorld**：160 任务 = CU 110（75 web + 35 OS）+ RU 50，难度 CU 36/37/37、RU 7/19/24；Table 3 Claude Opus 5.5 CU 81.8/81.8、RU 26.0/28.0、总 53.9/54.9，GPT-6 Astra 75.5/77.3、24.0/28.0、49.7/52.6；Table 5 无规则 CU 2.7–8.1%、RU 0%，GPT-6 Astra A/B/C 48.6/48.6/75.7 而三者全解 37.8；Table 4 Replay 13 / Resample 13 / Resample 37 / Relocate 37（RU 14/15/17），video Replay→Resample 弱模型 84.6→46.2、前沿 >85%、29.5 点 p<0.001；§3.2 13 个自建 web app + 1 个 OS 桌面经 UIverse 渲染；§3.5 验证器细节在 Appendix D；§6 "Hand-built environments limit ICLWorld to 160 tasks"。L2 一致；"机器人规则问答 98% / 完成 20%" 在摘要，L2 标 §4.2 的后半在缓存截断处之外，定位不可核、数字有摘要支撑。
- **34232 OS-Omni**：Table 1 人类 72.6–83.3（宏 77.3）；Claude Opus 5.5 62.5/85.4/54.2/41.7/81.3/70.8/83.3（宏 68.5）；GPT-6-Astra 66.7/89.6/50.0/33.3/77.1/87.5/58.3（66.1）；Gemini 4 Argon 58.6（Linux 95.8、iOS 18.8）；§4.2 Linux 三前沿均超 74.6、iOS/macOS 最佳落后 33.5/25.6；§4.3 跨平台 12 条（每条 8.3 点）、错误四类；§3.2 Open 系列 180/300（60.0%）；§3.4 48×6 + 12；§1 人类 67.54 步 / 200.97 s vs OSWorld 15.0 / 111.94；§4.1 300 步 / 180 s、跨平台 300–650 步 / 120 s、screenshot-only + 最近 3 步；§3.5 五阶段含 oracle 执行验证与失败态拒绝测试；§2.2.1 各平台重置机制；§2.1 R(τ)=g(s_T)。L2 一致。缓存另见 Micro-Avg GPT-6-Astra 67.0 ≈ Claude 66.7，L2 未引、不影响判断。
- **34466 EgoUseBench**：Table 2 六模型均值 CU 86.1 / Offline 64.2 / Online 63.4（本席按表复算一致）；摘要 "低 26.3%" 为相对降幅 22.7/86.1；§4.3 Offline→Online Refresh–Replace 四模型下降无一上升、Graft–Replace 平均上升、Clarify–Position 平均升最多；Table 1 子类 Drop 8 / Variant 5 / Position 12 / Sequence 11；Table 3 Arrival 98（Terra 89.8/81.6、DeepSeek 73.5/53.1、Kimi 44.9/29.6）、Retention 47、Cue 30；§3.3 "The reply is fixed rather than generated from the question"、20/30 步、BrowserGym；§3.4 N(x_T)=N(g)、"Both paths earn the same score"；§4.1 任务质量双人审核 40 任务 / 90%；§3.2 Coding Agent 先解再核；§4.6 gpt-6-luna 判失败、14.6% 更新在"网站已满足初始请求"时到达。数字全部一致；**q3_loss 的归因口径与 §4.6 不符，见 C-023-1**。

实数复核：git 已跟踪 reel/<pid>/ 目录 66、文件系统 reel/ 目录 66、reel/README.md 成品表 ready 行 66，三处对齐；本期 0 发布，三处与根 README.md 头部 66/47 均不变、未改。

## correction

### C-023-1　2611.34466 EgoUseBench：q3_loss 把"执行适应失败"写成 Online 主导失败，原文不支持（退回 Sol 单篇修订，保留旧记录）

旧记录：`batches/inc-l2-58.jsonl`，P3 / confirmed / to_l3；q1 measured_own，q2 new_bottleneck，q3 judgment，q4 fits。

- **错误点**：q3_loss 写 "Online 中'找到有效新选项却保留过时选择'的执行适应失败占主导"。原文 §4.6 的量化失败分析把失败分为 Context Grounding / Intent Continuity / Execution Adaptation / State Control and Verification 四类，明写 "Intent is the leading category for Terra and DeepSeek in both Ego Use settings and accounts for 45.7% of their Online failures"，"Linking ... leads for Kimi and qwen3.5-27b ... covering 50.0% of their Online failures"，State Control and Verification 占 9.2%；Execution Adaptation 一类只给描述（"may find a correct replacement but fail to remove an obsolete selection"），**没有任何占比**。"找到有效新答案却保留过时选择"在正文是 DeepSeek 一家在 Concurrent vs Wake-up 对照里的观察（§4.4 "In most tasks where DeepSeek succeeds with Concurrent but fails with Wake-up"），结论段用的是 "sometimes"。同一条 L2 的 biggest_gap 自己也写 "汇总层面 Offline 64.2≈Online 63.4 ... 执行中演化在汇总上只再掉 0.8"，与 q3_loss 的"占主导"自相矛盾。
- **请 Sol 复核**：q3_loss 应收窄为——"汇总落差 22.7 点中 21.9 来自 CU→Offline 的第一人称指称 grounding；执行中演化的特有损失只体现在子类（Refresh–Replace 4/6 模型下降、Wake-up 三模型一致低于 Concurrent），主导失败类按 §4.6 是 Intent Continuity（Terra/DeepSeek 45.7%）与 Context Grounding/Linking（Kimi/qwen 50.0%）"。q2 new_bottleneck / q3 judgment / q4 fits / P3 / confirmed 可保留：三设置配对、Graft/Refresh/Clarify 三机制、Arrival/Retention/Cue 消融确实把"演化中的第一人称上下文"立为新的失败面，归因口径错误不改变问题档位。
- **性质**：SELECTION.md 要求的 L2 判断字段错误（q3_loss 属判断层），非引用定位勘误；按规则暂停该篇、退回 Sol。本席不覆盖旧 L2、不启动额外模型任务；当前状态为**待 Sol/总控处理**，不是已修订。
- selection-022 已在排除理由中写 "核心归因有争议" 但记为零 correction；本期按字段逐项核对后正式立条。

**实质判断退回 1 篇；非阻断勘误 0 项。**

## 编辑判断与终选：0 篇

**终选 0、发布 0。** 6 篇在 selection-022 全部判落选；按本期规则，重选须有新理由（上期理由不成立，或与本期其他篇组合后才显出差异）。本席逐条复核 022 的落选理由，**没有一条在全文/缓存面前不成立**；6 篇同为评测/基准族（UIAnchor 除外），彼此组合只会加深同族压力、不会互相显出差异。故不翻案，也不为凑数制作。

**022 落选理由逐条复核（本期是否仍成立）：**

- **2611.20753 UIAnchor** — 022 理由：structured_screen_observation 已有 5 张、agent_loop_context_control 已有 7 张；唯一新信号（LSPosed hook 元状态）是与 Table 4–6 基线不可比的混杂，MC 消融去掉的是整个 MC、无"仅元状态"拆分；架构部件合计 +7.7 < 训练贡献 +15.4；内部数字不一致。**本期复核：全部在 .full.txt 中成立**（§7.5.2 去掉的是整个 MC；Table 4–6 仅 UIAnchor 标 Meta-state ✓；§5.2.1 与 §7.6.1 的 A11y tree 自相矛盾）。Sol 未补"仅元状态"消融，重议条件未满足。
- **2611.29268 AdaptiveVPI** — 022 理由：environmental_injection_attacks 已是在库第 8 张以上同族画报，自适应攻击轴 REEF（2610.41272）已覆盖；宿主页为截图背景 + 本地渲染弹窗、episode 从触发页起算（C30/C33 fails）、主评测单模型 Qwen3-VL-8B、守卫按无防御轨迹回放截断。**本期复核：全部成立**（§5.1 原文 "website screenshot as its background"；§6.1 原文 "replaying trajectories collected without defenses, truncating each trajectory at the first alarm"）。本期新增观察 §6.6 WARD-Adaptive 假阳 38.9–76.7%，不改变"自适应轴已被 REEF 覆盖"的判断。
- **2611.30962 CUA-SEE** — 022 理由：评测方法族 HAL 连续五期同族压力；长度—难度混淆未解除；验证器—人工一致率 84.0%（κ=0.640）且 pass/verifier 同为 GPT-5.5；真正独立留出的只有 Qwen。**本期复核：全部成立**，且族压力有增无减——022 又发布 StatePortal、GlassGround 两张 online_evaluation_methodology，How Complete 落在 verifiable_execution_reward（CUA-SEE 的第二张卡）。"评测族压力解除时为该族首选"的条件本期未触发。
- **2611.32649 ICLWorld** — 022 理由：160 任务中 50 个机器人不在收录范围、headline 98%/20% 为机器人侧；CU 110 任务为自建 web/OS 应用经 UIverse 渲染；验证器细节在未缓存附录 D；"单规则评测高估遵循"与在库 F2 "成功≠理解"轴（TuringSpace / EVIDENT / 2307.13854）同族。022 给的重议条件是"附录 D 可补读 + 以 CU 110 任务为主体重呈现"。**本期复核：理由全部成立；本班不联网，research/fulltext 无 .full.txt，附录 D 仍不可读，重议条件未满足。**
- **2611.34232 OS-Omni** — 022 理由：60% 任务在自建 Open 系列克隆应用、跨平台工作流仅 12 条、Table 1 单次运行无方差、错误四类定性无计数、"更大的基准"无新轴。**本期复核：全部成立**（§3.2 "180 of the 300 tasks (60.0%)"；§4.3 "each task changes the success rate by 8.3 points"）。
- **2611.34466 EgoUseBench** — 022 理由：核心归因有争议（22.7 点损失中 21.9 来自 CU→Offline）；Clarify 回复为固定 oracle 答案（R02 fails）；每条件单次运行；网站为本地克隆；主损失轴与 GlassGround 同为"第一人称观测 grounding"。022 给的重议条件是"按'汇总损失主要是第一人称 grounding、演化特有损失集中在 Refresh–Replace / Wake-up 子类'收窄口径"。**本期复核：理由全部成立，且有两处比 022 更不利于入选**——(1) GlassGround 已在 022 发布，EgoUseBench 的主损失轴从"池内比较"变成"库内已覆盖"的实质重复；(2) 收窄口径后的演化特有证据很薄：Offline→Online 汇总只差 0.8，Refresh–Replace 子类 15 任务（Table 1），Arrival 98 任务 × 3 模型、Retention 47 × 3、Cue 30 × 3，组合任务 93 × 2 模型，均单次运行；不足以独立撑一张画报。(3) L2 的 q3_loss 归因口径超出原文，本期立 C-023-1 退回，按规则暂停。

**与现有 66 张 ready 的机制重复压力**：在库评测/基准类 ready 约 19 张（2307.13854、2508.00935、2404.06474、2605.29532、2611.11971、2611.20488、2611.25387、2610.36831、2610.34384、2610.37567、2609.35143、2611.11306、2610.34735、2610.31274、2611.22722、2611.23257、2611.33760、2604.04918、2611.16107、2611.16693），本期池内 5 篇基准/评测论文的主轴均能对应到已有轴：CUA-SEE ↔ 评测方法论族 + verifiable_execution_reward（How Complete 刚发布）；AdaptiveVPI ↔ REEF；ICLWorld ↔ "成功≠理解"轴；OS-Omni ↔ 无新轴；EgoUseBench ↔ GlassGround 观测 grounding 轴。UIAnchor 的两张主卡已 5 + 7 张。**本期没有任何一篇能同时满足"轴可区分 + 证据受控 + 022 重议条件已满足"**。

**老积压 99 篇**：未纳入、未判断；若下期在窗候选仍不足，建议由总控授权一次积压篇的专门全文核对班，而不是在日班顺手纳入。

## 画报与 QA 全账

本期无入选，未制作画报；无版式、无渲染、无重做、无 fail。reel/qa-geo.js、qa-extra.js、qa-blank.py 本仓仍无同名脚本（姊妹仓 /home/lingxufeng/Embodied-Harness-Daily/reel/ 有），reel/render_poster.py 的未提交改动未触碰。

## 数量账

- 候选池 6（另 2 篇已发布不计；老积压 99 篇未纳入）→ 核对 6（5 篇一致、1 篇 q3_loss 口径超出原文）→ correction 1（C-023-1，退回 Sol）→ 编辑排除 5 → 终选 0 → 发布 0（0 重做、0 fail）。
- Reel 实数：目录 66 → **66**，README ready 行 66 → **66**；rolling run 47 → **47**；根 README.md 头部 66/47 不变、未改。
- 提交：单条 commit，仅含本文件；工作区 Grok 预删的 inbox/ 等改动、research/hf_meta.jsonl、AGENTS.md、reel/render_poster.py 未触碰、未 stash、未入库。

## 下期备选

1. **2611.32649 ICLWorld**（第一备选，延续 022）：重议前提是补齐未截断全文（research/fulltext/2611.32649.full.txt）以读附录 D 验证器；若以 CU 110 任务为主体，"单规则评测高估遵循"（三规则全解 37.8% vs 单规则 75.7%、无规则 ≤8.1%、Replay→Resample 弱模型 84.6→46.2）值得一张；机器人 50 任务须在画报明示为范围外。
2. **2611.34466 EgoUseBench**（第二备选）：待 Sol 按 C-023-1 收窄 q3_loss 后；若制作，须以"汇总落差是 grounding、演化损失只在 Refresh–Replace / Wake-up 子类"为口径，带上 Clarify 为 oracle 回复、每条件单次运行、本地克隆站、gpt-6-luna 判失败，并与已发布 GlassGround 明确分工（只讲演化/Arrival/Retention/Cue，不讲截图 vs 相机）。
3. **2611.30962 CUA-SEE**：评测方法族压力解除时优先；画报须带长度—难度未分层（宏分 60.6→47.5 伴步数 27.4→39.3）、κ=0.640、pass/verifier 同为 GPT-5.5、真正独立留出只有 Qwen。
4. **2611.20753 UIAnchor**：待 Sol 补"仅元状态"拆分消融后重议。
5. **2611.29268 AdaptiveVPI**：仅在注入族有余额时；须带触发页起算、截图背景宿主页、守卫按无防御轨迹截断、WARD-Adaptive 假阳 38.9–76.7%。
6. **2611.34232 OS-Omni**：最低优先；只有 v2 补方差并降低克隆应用占比后再议。
