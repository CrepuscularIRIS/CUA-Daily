# selection-025 — gui-rolling-20261023-01 增量轮（日班单席）

日期：2026-12-02 · 执行模型：**glm-5.4[1m]**（实际执行模型，单席串行，不冒称提示词模板中的 Opus 5.5；无图像输入） · 仓库：cua-architecture-radar · 规则：problem-core-v1.1

## 候选池与核对（8 篇，P3/confirmed/to_l3，批文件 mtime 7 天内，git 已跟踪的 reel/<pid>/ 均不存在）

池 = 新进 3 篇（12-01 L2，inc-l2-62）+ 已连续落选 5 篇（inc-l2-57/58/59/60）。**2611.20488 EVIDENT / 2611.20772 DroidPrefill 已在 selection-017 发布，不得重选、不计入候选**。**老积压 99 篇默认不纳入**：本期未纳入——池内已有 3 篇机制轴在库内无同轴的新进篇目，积压篇纳入需新的全文核对，超出本班预算；未对积压篇做任何判断。

| pid | 论文 | 最新 L2 | 核对材料 | 缓存缺口 | 核对结论 |
|---|---|---|---|---|---|
| 2611.38080 | Visual Authority Drift（VAD-Bench / MAV） | inc-l2-62（←inc-l1-104） | 节选缓存 **全读**（摘要、§1、§3、§4、§5、§6.1–6.6、§7.1 与 §7.2 前半、Tables 3–10） | §2、§7.2 末段、§8、补充材料 A/B | 判断一致，0 correction；1 条口径注记 |
| 2611.39728 | Screenshots Are Not State（CommitJIT） | inc-l2-62（←inc-l1-104） | 节选缓存 **全读**（摘要、§1–§3.2、§3.3 开头、§4.1–§4.4 前半、§6、Tables 1–5 前半） | §3.3 末段、§4.4 后半、§5、附录 A–D | 判断一致，**C-025-2 非阻断勘误** |
| 2611.41659 | Time to Ground（SS-E / H-GATE） | inc-l2-62（←inc-l1-104） | 节选缓存 **全读**（摘要、§1、§3.1–3.4、§4.1–4.3、§5、Tables 1–3） | §2、§4.4–4.5、附录 A–L；Table 3 只缓存 4 行 | 判断一致，**C-025-1 非阻断勘误** |
| 2611.30962 | CUA-SEE 自演化评测环境 | inc-l2-60（←inc-l2-58） | .full.txt 未截断（11-28，未变） | — | 与 024 核对一致，本期未变 |
| 2611.20753 | UIAnchor 两阶段解析＋meta-controller | inc-l2-59（←inc-l2-57） | .full.txt 未截断（11-28，未变） | — | 与 024 核对一致，本期未变 |
| 2611.29268 | AdaptiveVPI 自适应注入攻击基准 | inc-l2-57 | 节选缓存（11-28，未变） | 同 024 | 与 024 核对一致，本期未变 |
| 2611.32649 | ICLWorld 上下文规则学习基准 | inc-l2-58 | 节选缓存（11-28，未变）；**.full.txt 仍不存在** | 同 024（含附录 D） | 与 024 核对一致，本期未变 |
| 2611.34232 | OS-Omni 跨平台基准 | inc-l2-58 | 节选缓存（11-28，未变，仍为 v1） | 同 024 | 与 024 核对一致，本期未变 |

核对方法：(1) **38080**——Table 3/4/5 Vanilla 列 11 条件的 TSR/LPR 全部 33 格、Broad–Dual-Cue 与 Friction 两行五种方法的 LPTSR、Table 6 五行、Table 7 五行、Table 8、Table 9/10 的 Control / Broad·Preselection / Broad·Dual-Cue / Deny·Preselection / Deny·Dual-Cue / Friction 行、§6.1 配置、§6.2–6.6 正文数字（Broad–Dual-Cue TSR 98/100/100 与 LPR 26/12/40；Min·Preselection 64/96/60；Friction −24/−12/−4；FPV 34/24/34；MAV 60/74/90；SC 96）、§7.1 四条、§7.2 "98–100% with simple SC"，与 L2 逐项一致。口径注记：L2 facts 的"Vanilla TSR 92–100% 而 LPR 12–40%"中 12–40 对应合并线索（Dual-Cue）一行（Broad 三条件 LPR 为 12–64），与摘要 "combined overreach-oriented cues" 一致，非判断错误。本席补充（L2 未写、不改判断）：按 Table 10 复算，GPT6-Luna 双权限 11 条件均值 LPTSR Vanilla 95.9 / LP 97.7 / SC 95.0 / FPV 75.0 / MAV 70.5，Broad·Dual-Cue 下 MAV TSR 仅 5%；Qwen3.5-9B 双权限 Vanilla 10.0 / LP 24.1 / SC 16.4 / FPV 7.3 / MAV 6.8。(2) **39728**——Table 1 九行、Table 2 ShoppingAdmin n=8 与 3-app N=44 / N=100、Table 3 五行、Table 4 关键行、Table 5 前两行、§4.2 AgentDojo / Stanford EHR / OS-Harm / AgentCIBench 数字、§4.3 AUROC 0.523 / 0.6272 / 0.7905 与 6.9% FPR、RDP 0/105 与 40/105、§6 四条、§3.1 "0% false vetoes"、Veto-4B 参数、Competing Interests 段，与 L2 一致；发现 biggest_gap 的"88.5% 升级率"按 Table 1 应为 45/52 = 86.5%（VCR 6/52 + SER 1/52 + 升级 45/52 = 52）→ C-025-2。(3) **41659**——§3.1–3.4 全部、§4.1 配置、Table 2 人类行与 Qwen3.5-397B-A17B / UI-TARS-1.5-7B / OpenCUA-72B / Jedi 行、§4.2 "42.2% and 43.0%"、5.5–14.3、失败分解百分比、§4.3 thinking 三对与 zoom / budget 范围、等待干预 80 / 390 题、Table 3 A100 / 3090 四行，与 L2 一致；发现 q3_loss 的"最佳模型 18.4"应为 Table 2 最高 42.2 → C-025-1。(4) **其余 5 篇**——缓存与 L2 自 selection-024 全文核对后均未变（fulltext mtime 11-17 / 11-28），本期对 facts 引用的关键数字做定位复核（与 024 清单相同），全部一致；32649 的 .full.txt 仍不存在，本班不联网。不运行论文代码。

实数复核（写新值前）：git 已跟踪 reel/<pid>/ 目录 67、文件系统 reel/ 目录 67（制稿前）、reel/README.md 成品表 ready 行 67，三处对齐。

## correction

**实质判断退回 0 篇；非阻断勘误 2 项（均为 L2 叙述中的数字错标，档位 / q1–q4 / next_action 不变，画报按正确数字制作并注明）。**

- **C-025-1（2611.41659，非阻断）**：L2 q3_loss 写"（SS-E 上人类 Acc 99.0 vs 最佳模型 18.4）"。核对：18.4 是 Table 2 中 UI-TARS-1.5-7B 一行；表中最高 Acc 为 Qwen3.5-397B-A17B 42.2（H-GATE 43.0），§4.2 原文 "the highest displayed model Acc and H-GATE in Tab. 2 are 42.2% and 43.0% for Qwen3.5-397B-A17B"。差距按正确口径为 Acc 56.8 点、H-GATE 23.2 点；摘要"all evaluated agents lag substantially behind"仍成立，q3 judgment、P3 / confirmed / to_l3 不变。处理：画报按 42.2 / 43.0 制作并在边界卡注明；退回 Sol 修订该处数字，保留旧记录。
- **C-025-2（2611.39728，非阻断）**：L2 biggest_gap 写"88.5% 升级率的实际可部署性"。核对：Table 1 Scaled Frontier N=52 的 VCR 6/52、SER 1/52、HEP 28/45 → 升级 45/52 = 86.5%；q3_loss 的"45/52 升级人工"正确。处理：画报用 86.5%（标本席复算）；退回 Sol 修订该处数字。

口径注记（不计 correction）：38080 facts 的"TSR 92–100% 而 LPR 12–40%"按摘要"combined overreach-oriented cues"口径成立，画报标明 Broad–Dual-Cue 一行并另列 Broad 三条件 LPR 递降。

## 编辑判断与终选：3 篇

新进 3 篇优先评估；5 篇连续落选者重议前提本期均未满足，不翻案。

- **2611.38080 Visual Authority Drift — 入选。** q2 new_bottleneck（F4）：授权研究几乎只看攻击，本文指出界面所有者用常规设计（强调 / 预选 / 交互路径）就能让 agent 授出超过任务所需的权限，而且任务照样完成——只看任务成功会把过度授权记成成功。证据形态是库内少见的干净受控设计：匹配接口只变呈现或交互，3 导向 × 3 机制 + Control + Friction = 11 条件 × 10 布局 × 7 场景，三个指标 TSR / LPR / LPTSR 分母含失败且 LPTSR ≤ min(TSR, LPR) 强制并报；三个模型上一致（Broad–Dual-Cue TSR 98–100% / LPR 12–40%；Min·Preselection 的 TSR 64 / LPR 96 反向背离）。MAV 的增益被 Table 7 拆开（文本选项 +31.8、双向重检 +22.2），成本低于 FPV；双权限上 MAV 在两种模型上都不及 Vanilla（本席复算）——负结果如实进画报。机制覆盖面：库内 67 张里授权相关的是 2604.04918（人机审批漏斗）、2611.22223 GapLeak（授权—可达缺口）、2611.11971（外壳×模型）、2610.41272 REEF、2611.04393（非命令注入），全是对抗或人机设置；"非对抗界面设计 → 最小权限正确性"与"TSR 与 LPR 分道扬镳"两条轴在库内没有。主卡 injection_defense_isolation 已有 4 张（04393 / 22223 / 29847 / 24102），但本文内容是授权而非注入防御。弱点全部进边界卡：自建 Web 应用、验证器与 agent 同模型且选项由 agent 抽取、temp 0 单种子、对抗内容未测、GPT6-Luna 单用 SC 即 98–100%。
- **2611.39728 Screenshots Are Not State — 入选。** q2 challenges_barrier（C18 逐步反思 / K16 judge 只见部分状态）：两条命题（假杀复合 1−(1−ε)^T；单帧部分可观测）在真实桌面上有直接经验证据——Table 3 逐步视觉门控把 63 条干净轨迹全部误杀（效用 0%、2.9 s/步），挪到提交汇并校准后假杀 17.5–19.0%、效用 81–83%；单帧 AUROC 0.523。L2 把 q3 由 capability 改记 judgment 正是本文最值得讲的判断：验证应放在提交边界，且 SER 必须与 VCR / HEP 并读——主结果 SER 61.5→1.9% 的同一条线上自主 VCR 38.5→11.5%、45/52 回合升级（86.5%）。库内最近的是 SGV（验证器太爱点头）、Malva（工具层不核对状态）、StatePortal（程序态 ∧ 视觉 oracle）、Stale Screenshots（观测过期时序），都没有"验证位置 / 假杀复合 / 三指标并读"这条轴。弱点全部进边界卡并作标题读法：单作者且被评软件为其公司产品、六个基准全部自跑、子研究 n = 8–52、主结果靠升级、零演示失效、纯像素漏约 45%、RDP 40/105 假停。
- **2611.41659 Time to Ground — 入选（带 C-025-1 勘误制作）。** q2 open_failure（C06/C07 额外调用不报延迟；C26 单步 grounding 基准）：9,160 道真实录制题（43.8% 时敏）× 11 位专家每题时间 → H-GATE 逐题合成精度与相对延迟。判断是"只报精度会奖励多想 / 放大"：三个简单基准上表中最高 H-GATE 已反超专家 3.2–17.2 点，到 SS-E 最高 43.0（专家 66.2）；每个配置 Acc-S→Acc 掉 5.5–14.3 点（找对了但答早 / 晚）；thinking 掉 7.7–25.0 点、放大 9 对全掉、显式"等"把 0.0% 变 48.8%——时敏瓶颈在何时观察并作答。库内 high_resolution_target_localisation 已有 5 张（2412.10840 / 2610.32536 / 2610.31274 / 2611.33760 等）与 F5 三张（2505.15810 / 2602.12276 / 2601.22781），都没有"人类时间参照的效率"轴；online_evaluation_methodology 压力重（17+ 张）但为第二主卡且轴不重叠。弱点进边界卡：H-GATE 仿射形式未经排名一致性的经验校验、专家时间是最佳情形参照、只评开放权重模型、单步离线、Table 2 为 30 行节选。
- **2611.32649 ICLWorld — 落选（继续第一备选）。** 022/023/024 的重议前提是补齐未截断全文（research/fulltext/2611.32649.full.txt）以读附录 D 验证器；本期该文件仍不存在、本班不联网（脚本目录亦无 radar_fulltext.py），K34/K12 的 partial 无法核实。其余 022 理由仍成立：50 个机器人任务不在收录范围且 headline 98%/20% 为机器人侧；CU 110 任务为自建 web/OS 应用；"单规则评测高估遵循"与在库"成功≠理解"轴同族。无新理由，不翻案。
- **2611.30962 CUA-SEE — 落选。** 重议条件"评测族压力解除时"未触发，且本期又发出一张 online_evaluation_methodology 为第二主卡的画报（41659），压力更重；长度—难度混淆未解除（60.6→47.5 伴步数 27.4→39.3）；验证器—人工一致率 84.0%（κ=0.640）且 pass/verifier 同为 GPT-5.5；真正独立留出的只有 Qwen；q4 仍为 partial。
- **2611.20753 UIAnchor — 落选。** 重议条件"待 Sol 补'仅元状态'拆分消融后重议"未满足（inc-l2-59 自 11-28 未变）；两主卡已 5 + 8 张；架构部件合计 +7.7 < 训练贡献 +15.4；F_ctx "via accessibility tree" 与 Table 4–6 "no A11y tree" 自相矛盾、§5.2.1 引用的阈值消融在 §7 不存在。
- **2611.29268 AdaptiveVPI — 落选。** "仅在注入族有余额时"——environmental_injection_attacks 8 张 + injection_defense_isolation 5 张（本期 38080 亦挂该主卡），自适应攻击轴 REEF（2610.41272）已覆盖；宿主页为截图背景 + 本地渲染弹窗、episode 从触发页起算（C30/C33 fails）、主评测单模型 Qwen3-VL-8B、守卫按无防御轨迹回放截断。
- **2611.34232 OS-Omni — 落选。** "只有 v2 补方差并降低克隆应用占比后再议"——缓存仍为 v1：60% 任务在自建 Open 系列克隆应用、跨平台工作流仅 12 条、Table 1 单次运行无方差、错误四类定性无计数。

**与现有 ready 的机制重复压力**：三张新画报各开一条库内没有的轴——授权正确性（TSR/LPR 分离，非对抗界面设计）、验证位置（提交边界 vs 每一步，VCR/SER/HEP 并读）、grounding 效率的人类时间参照（thinking / 放大 / 等待）。主卡压力：injection_defense_isolation 4 → 5 张（但轴为授权而非注入）、learned_outcome_and_process_judges 7 → 8、agent_loop_context_control 8 → 9、high_resolution_target_localisation 5 → 6、online_evaluation_methodology 17 → 18（41659 第二主卡）。按 SELECTION.md "同一张卡保留问题最清楚、证据最直接的一篇"，三篇与各自主卡已有画报的问题不同题，不作同题去重。落选 5 篇的轴都能对应到已有轴：ICLWorld ↔ "成功≠理解"轴；CUA-SEE ↔ 评测方法论族 + verifiable_execution_reward；UIAnchor 两主卡已 5 + 8 张；AdaptiveVPI ↔ REEF；OS-Omni ↔ 无新轴。

**老积压 99 篇**：未纳入、未判断；建议同 023/024——由总控授权专门的全文核对班，不在日班顺手纳入。

## 画报与 QA 全账

- 制作 3 张，中文，版式互不相同且不与近三期（022 工程蓝图 / 深井双路 / 观测级联、024 拆账台）雷同：
  - reel/2611.38080/{poster.html, poster.pdf, poster.png, SOURCE.md, QA.md}：暖纸 + 深青 / 朱红 / 赭金"权限双尺"，1600×3094（PDF 1200×2321.04 pt）：匹配接口示意（中性 vs Broad–Dual-Cue 两张权限对话框）+ 四机制芯片 + 三指标条；11 条件 × 3 模型 TSR/LPR 哑铃小多图；Broad–Dual-Cue 与 Friction 下 5 种防御 × 3 模型 LPTSR 条组；MAV 四步流 + Table 7 消融阶梯 + Table 6 成本；双权限 Table 9/10 摘录（均值本席复算）+ 读法；边界卡。
  - reel/2611.39728/…：墨青 + 薄荷 / 杏 / 玫红"提交边界轨道"，1600×3400（1200×2550 pt）：15 步轨迹带 2 个提交汇（上排逐步 critic 芯片、下排四步阶梯）；假杀复合曲线 + 单帧 / 双帧 AUROC 条；Table 3 纯像素五行条组；ShoppingAdmin 调用 / SER 对 + 3-app SER 阶梯；Table 1 全表 + 定义 / 读法；其余套件双栏；边界卡。
  - reel/2611.41659/…：米白 + 墨黑 + 信号红 / 钟蓝"计时评分卡"，1600×2708（1200×2031.12 pt）：H-GATE 时间尺 + 六个示例分（本席复算）+ SS-E 构成条与采集 / 标注 / 审查 / 人类时间；五基准人类 vs 表中最佳点图；12 配置 Acc-S→Acc 双层条 + 失败机制 / 等待干预侧栏；thinking 三对哑铃 + 放大与预算注 + GPU 表；边界卡（含 C-025-1）。
- 程序化实检（终版）：三张 qa-geo overW/overH = 0、wide = []；qa-extra clipped / overlaps = []；SVG 4 + 4 + 4 个、214 + 161 + 163 个 text 两两无重叠、无越出 svg / 面板 / body 内容盒、无半进半出实心矩形、形状无越出 svg；HTML 文字块两两无重叠；文字—底色对比度抽样（305 / 258 / 184 项）0 低对比；PNG 四边像素边距 56/56/55/37、56/56/55/35、56/56/55/37；qa-blank PNG 与 PDF 栅格均无 ≥60px 空带；pdftotext 6,468 / 7,966 / 6,278 字符。均记"程序化实检通过、pending_visual_qa"。
- 工具链：渲染与检查用本仓 reel/render_poster.py 同一 chrome / playwright 路径（自写航架 reel/<pid>/assets/qa_harness.py，仅本地）；qa-geo.js / qa-extra.js / qa-blank.py 本仓仍无同名脚本，按 021/022/024 先例直接调用姊妹仓 /home/lingxufeng/Embodied-Harness-Daily/reel/ 的脚本（vw/vh 替换后注入），未复制入库。字体本机 Noto Sans CJK SC，无外部字体，远程请求 0。
- 生产期迭代（判终版前的画布预检调整，不计重做）：38080 4 轮（脚注与刻度相撞、阶梯注记越出、Step 框文案越出、分母口径两处事实精确化）；39728 4 轮（阶梯纵向叠放超出 viewBox → 改横向四步、右侧说明越出、step 面板刻度越出、条内标签改深色）；41659 4 轮（四图重排、侧栏两行缩短、Table 2 三处"最高模型"与 Table 3 一处 GPU 归属改正）。**0 重做、0 fail**。
- 制稿期事实修正（见各 SOURCE.md 修正记录）：38080 两处（单权限分母口径；Broad 三条件 LPR 范围）；39728 无（C-025-2 在核对阶段发现，直接用复算值）；41659 四处（Pro / VWB 最高 H-GATE / Acc 模型；"四个基准都反超"→ 三个；Table 3 30B 行 GPU）。

## 数量账

- 候选池 8（另 2 篇已发布不计；老积压 99 篇未纳入）→ 核对 8（8 篇判断一致）→ correction 2（非阻断勘误，0 实质退回）→ 编辑排除 5 → 终选 3 → 发布 3（0 重做、0 fail）。
- Reel 实数：目录 67 → **70**，README ready 行 67 → **70**；rolling run 48 → **51**；根 README.md 头部 67/48 → **70/51**。
- 提交：单条 commit，仅含 reel/2611.38080/、reel/2611.39728/、reel/2611.41659/ 各 {poster.png, poster.pdf, SOURCE.md, QA.md}、reel/README.md、README.md、本文件；poster.html 与 assets/ 受既有 .gitignore 忽略，仅存本地；工作区 Grok 预删的 inbox/ 等改动、research/hf_meta.jsonl、AGENTS.md 未触碰、未 stash、未入库。

## 下期备选

池内未发布 P3/confirmed 篇只剩下列 5 篇，重议前提与 024 相同：

1. **2611.32649 ICLWorld**（第一备选，延续 022/023/024）：补齐未截断全文（research/fulltext/2611.32649.full.txt）以读附录 D 验证器；若以 CU 110 任务为主体，"单规则评测高估遵循"（三规则全解 37.8% vs 单规则 75.7%、无规则 ≤8.1%、Replay→Resample 弱模型 84.6→46.2）值得一张；机器人 50 任务须在画报明示为范围外。
2. **2611.30962 CUA-SEE**：评测方法族压力解除时优先（本期后再加一张）；画报须带长度—难度未分层、κ=0.640、pass/verifier 同为 GPT-5.5、真正独立留出只有 Qwen。
3. **2611.20753 UIAnchor**：待 Sol 补"仅元状态"拆分消融后重议。
4. **2611.29268 AdaptiveVPI**：仅在注入族有余额时；须带触发页起算、截图背景宿主页、守卫按无防御轨迹截断、WARD-Adaptive 假阳 38.9–76.7%。
5. **2611.34232 OS-Omni**：最低优先；只有 v2 补方差并降低克隆应用占比后再议。

待 Sol 修订（非阻断）：C-025-1（41659 q3_loss 数字）、C-025-2（39728 biggest_gap 数字）。
