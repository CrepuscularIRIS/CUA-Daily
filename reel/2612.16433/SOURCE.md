# SOURCE — 2612.16433 Screenshot or Text Memory（公开基准几乎不测 pixel memory）

- 论文：*Screenshot or Text Memory for GUI Agents? Public Benchmarks Almost Never Test When Pixels Matter*，arXiv 2612.16433v1（2026-12-10）。
- 核对材料：research/fulltext/2612.16433.txt（节选缓存 24,046 字符：摘要、§1（含四条贡献）、§3（3.1 规则与审计、Table 1；3.2 回放协议、统计、五候选回放、revisit cost）、§4（Decisions、4.1、4.2）、§5（Table 2、Table 3、5.1 Design / Single-reference replay / Episode replay；在“Real photos”段截断）、§7；**无 .full.txt**）。§2、§6（设计规则）、§5 “Real photos” 段之后（live 回合数、5.2 的描述）、Appendices C / D / E / H、Figures 1–6 图本体未缓存，未核对；material=core，不宣称读完或复现。
- L2 记录：batches/inc-l2-70.jsonl（← inc-l1-112；P3 / confirmed / to_l3；q1 measured_own，q2 open_failure，q3 judgment，q4 fits；F2 / F1；主卡 online_evaluation_methodology；13 条 subcard_checks）。
- 本期核对（selection-031，2026-12-14）：L2 记录里的全部数字逐个到缓存定位，全部可定位；Table 1 十四行、Table 2 七行 × 11 列、Table 3 右半五行逐格一致；L2 对 Table 2 live 三列“表头错位、列标签不能完全确定”的保留，本席按表头词序（Text / Coarse / Medium / Fine ×2 + Text / Coarse / Medium）与每行 11 个数值推定为 live = Text / Coarse / Medium，记在边界卡。判断字段一致，**0 correction**。
- 画报数字表首检（终版）：number_audit 130 个不同取值、130 个原文可定位、定位不到 0；生成器 Table 2 的 77 格按行对缓存 Table 2、Table 3 右半 5 行对缓存，0 不一致；Table 1 十四行（任务 / carried / 视觉 / 不可恢复 / 候选）逐行对缓存 Table 1 一致，且五列各自求和 = 合计行 5,152 / 2,282 / 424 / 18 / 5。脚注符号原表用 ∗（U+2217，字体缺字），画报改用 *。
- 全部数字为作者报告，未复现。三道条件门、Table 1 条形、换池条形、Table 2 / 3 色格均按正文与表格绘制，非原文图；没有自造的示例项。

## 数字表（制图前先列；A = 原文直取，B = 本席派生）

口径先定：回放（replay）= 离线、teacher-forced，每种记忆只保留一种格式（screenshot / OCR / caption / note）；“三个 8B–9B 模型”= GUI-Owl-1.5 8B、UI-Venus-2 9B、Qwen3-VL-8B（跑全部协议）；除非另注，± 为 95% CI 的对称半宽，等价 / 非劣用双侧 90% CI。

### A. 原文直取

| 画报数字 / 断言 | 画报位置 | 原文定位 |
|---|---|---|
| DualMem（DMV-Bench）在 AndroTMem 上用截图 17.7 thousand prompt tokens、OCR 或 caption 只 5.0 thousand | 问题块 | §1 |
| pixel-necessity rule 三条件：(1) 携带项是视觉或混合项（含图片里的文字与屏幕位置）；(2) 来源不可恢复（任务中无法重开）；(3) 没有足够的公平文本记录——公平 = agent 看到来源时能写下：总包括 OCR 与任务无关 caption，任务相关 note 只在无延迟揭示时算；§3.2 把“足够”定成对截图与无历史的 5 点边界；条件 (3) 依赖写记录的模型 | 规则面板、边界卡 4 | §3.1 The pixel-necessity rule |
| 回放标签：pixel advantage = 截图胜过每种公平记录且下界高于 5 点；text sufficient = 某种公平记录对截图下界高于 −5、对无历史高于 5；其余 unresolved（memory-independent 项除外）；等价 ±2.5 点、非劣 5 点用双侧 90% CI | 规则面板 | §3.2 Statistics |
| 静态审计：条件 (1)(2) 由指令、设置、评测器文件（AndroTMem 另加轨迹）判定，只有 1 个 OSWorld 2.0 游戏因 gated assets 未定；八个主流基准 = 实时或模拟环境跑多步任务、公开任务与评测器、在 2025-01 至 2026-08 的 13 篇 GUI agent 报告里至少报过一次在线结果、≥100 引用 | 规则面板、元信息条 | §3.1 Static audit and annotation |
| GPT-6.2-astra 标注全部 5,152 个任务；Claude Opus 5.5 独立标注 1,069 个（含全部 GPT-6.2-astra 标为 visual 的任务）；两者一致认为 MemU-Bench 之外无候选、在 24 个盲控任务中恰好找出候选；分歧对照任务源码解决；MobileWorld 把工具返回与模拟用户回复当非屏幕项后 carried 一致率 .72 → .96；一名项目外研究生盲标 160 个任务、恰好挑出 5 个候选（Appendix C 未缓存） | 规则面板、边界卡 1 | §3.1 |
| Table 1（基准 / 任务 / carried / 视觉 / 不可恢复 / 候选）：MemGUI-Bench 128 / 114 / 10 / 0 / 0；MobileWorld † 201 / 110 / 11 / 3 / 0；AndroTMem ∗ 1,069 / 589 / 41 / 0 / 0；KnowU-Bench † 86 / 24 / 3 / 0 / 0；MemU-Bench 118 / 118 / 16 / 11 / 5；OSWorld 2.0 § 108 / 94 / 45 / 3 / 0；AndroidWorld ‡ 116 / 38 / 4 / 1 / 0；AndroidLab 138 / 7 / 1 / 0 / 0；OSWorld 369 / 111 / 16 / 0 / 0；Windows Agent Arena 154 / 23 / 2 / 0 / 0；WebArena 812 / 287 / 19 / 0 / 0；VisualWebArena 910 / 369 / 241 / 0 / 0；WebVoyager 643 / 344 / 15 / 0 / 0；Online-Mind2Web 300 / 54 / 0 / 0 / 0；合计 5,152 / 2,282 / 424 / 18 / 5（† 类；‡ 模板；∗ 数剪贴板项；§ 一局未定） | 审计面板 | §3.1 Table 1 |
| 审计结果：候选只有 5 个、全在 MemU-Bench；另 13 个不可恢复任务的条目是文字（如一次性验证码）；MemU-Bench 之外 408 个任务的 487 个视觉项全部可重开（含 VisualWebArena 可刷新页面、OSWorld 2.0 的 42%）；记忆类基准 61% 对主流 36% 的任务携带条目，含视觉项的任务 7.4% 对 8.7%；延迟揭示只在 MemU-Bench 与 3 个 MobileWorld 任务 | 审计面板 | §3.1 Audit results |
| 五候选回放（三个 8B–9B 模型）：只有一个对 OCR 与开源 caption 保持像素优势（哪张连衣裙照片被看过多次，取决于 2.png 的画廊视图）：截图每样本都对、OCR 12.5%、开源 caption 全错；GPT-6.2-astra 的任务无关 caption 描述画廊后三个模型答对全部 96 个样本；四个候选变为 text sufficient，“最后看过的收据”仍 unresolved | 审计面板 | §3.2；§1 贡献 1 |
| Revisit cost：超过一步的重访算不可恢复 → 候选 298（不到 6%，VisualWebArena 153 个），281 个事先点名或描述条目；放出轨迹的 53 个 VisualWebArena 候选回放只有 6 个保持像素优势（Qwen3-VL-32B 为 reader 时 1 个保持、另 1 个自己的 note 即够） | 审计面板、边界卡 4 | §3.2 Revisit cost |
| AndroTMem：DualMem 的截图记忆比 caption 强 5.3 点、prompt token 三倍多；4,378 个决策 / 319 个轨迹族（去掉答案已在指令或最近三步动作里的决策）；2,115 个带答案字符串的决策里 1,945 个答案就在当前屏幕的无障碍文本里；源 OCR 含答案的 182 个里只有 10 个当前屏没有、其中 9 个邻居屏也有 | 归因面板 | §4 Decisions；§4.1 |
| 单参照回放：源截图相对无历史在 8B–9B 模型上加不到 3 点；四个开源模型的 8 个 source − neighbour 对比（截图、OCR）都通过 ±2.5 点等价（90% CI）；source OCR 与截图相差不到 2 点、通过 5 点非劣（Holm 校正 p ≤ 0.0008）；source 与 neighbour 胜他轨迹屏幕 2 到 5 点（四个开源模型中的三个）；遮掉 793 个决策屏的答案文本后三个 8B–9B 模型平均掉 25 到 30 点而 source / neighbour 仍等价；151 个源 OCR 含答案的被遮决策上源截图 +11 点、源 OCR 几乎为 0；187 个决策 / 11 个带视觉项任务的轨迹族上无 source − neighbour 对比的 95% 区间全在 0 以上；GPT-6.2-astra 在 497 个可能需要源的决策上 +2.8±2.6 | 归因面板 | §4.1 |
| DualMem：按图像与 caption 相似度从检索池取前五屏，作 DualMem-img 截图或 DualMem-cap caption，本文另加 DualMem-OCR；自有轨迹池 img 领先 cap 5.3±1.1、领先 OCR 3.3；他轨迹池（中位 19 屏对 20）使 img 降 3.9±1.1、cap 只降 1.1 → 领先约减半到 2.5；灰图（内容为零的图像 token）与自有池 caption 持平，32 像素格平均后与灰图一样；同一段 OCR 画成图片比 OCR 文本高 1.0±0.9、截图仍领先 2.3±0.9；检索漏掉全部源屏幕时领先仍 5.7±1.6（1,799 个决策的答案不在任何检索屏 OCR 里）；DualMem-img 对而 OCR 错的 50 个决策里 42 个的答案由指令、最近动作与当前屏幕确定；跨应用池下对灰图的增益消失 | 归因面板 | §4.2 |
| 配对套件：四个模板（part、colour、chart、map pin）各有文本版与视觉版，共享模板 / 布局 / 问题 / 可命名度（coarse / medium / fine）；视觉项只在源屏出现一次且源屏不再返回，相关性在决策点名源屏标题时才揭示；差异按“只给源屏幕”校准（medium = 三个 8B–9B 仍达 90% 的最小差异，fine = 75%）；coarse 未达 80% 的模板排除（map pin），剩 216 / 288 项 | 套件面板注 | §5.1 Design |
| Table 2（准确率 %，三个 8B–9B 模型合并，chance 25%；来源回放隔 8 或 24 屏、live 隔 9 到 13 屏；live 只判决策页第一个动作、离开去搜索记 0）：列 = drawn Text / Coarse / Medium / Fine ｜ real photos Text / Coarse / Medium / Fine ｜ live Text / Coarse / Medium。No history 25 33 23 29 27 19 21 26 4 1 6；Last 4 screenshots 26 27 26 28 28 19 22 25 10 7 12；All screenshots 91 96 76 54 98 95 86 79 83 88 50；All OCR 81 24 26 32 95 22 24 25 72 12 17；All captions 79 75 30 37 94 78 53 39 76 83 40；Own task-aware notes 75 65 39 37 74 47 47 35 – – –；Retrieve 3 screenshots 98 100 88 66 100 98 91 88 – – –（表头在缓存中错位，列标签为本席推定） | 套件面板 | §5 Table 2 |
| Table 2 汇总 gap 8 与 24（源在过去四屏之外，只留最近四屏等于 chance）；截图对 OCR 的领先在视觉项上比文本项大 68±10（coarse）、36±10（medium）、10±12（fine）；源截图胜填充屏 43 到 83 点（视觉项、8B–9B 合并）；GPT-6.2-astra 从源截图答对全部 216 项、OCR 答对全部文本项但视觉项只 1%、无历史时 215 项要反馈 | 套件面板注 | §5.1 |
| Table 3 右半（Opus 读自己的记录，一条源记录、无填充、caption ≤150 词）：Finer drawn · Other（96 项）/ Product photos · One line（48 项）/ 12 shown / Memory items —— Source screenshot 95 / 100 / 94 / 94；Its task-aware note 90 / 99 / 92 / 71；Its task-blind caption 54 / 98 / 79 / 62；Attribute-listing caption 98 / – / – / –；Look-alike caption 100 / 99 / 90 / 65 | 套件面板 | §5 Table 3；§5.2；§7 |
| 96 个更细条目上 Opus 的任务无关 caption 落后截图 41±12 点，要求列举可度量属性后达 98；look-alike caption 在单一产品线 100 / 99 / 90 / 65，但源屏同屏 12 个产品时仍落后约 20 点（截图 94 / note 71 / task-blind 62 / look-alike 65），且 caption 的 token 多于截图 | 套件面板注、标题 | §1 贡献 3；§5.2；§7 |
| Table 3 左半（三个 8B–9B 读一条源记录）：Source screenshot 100 / 100 / 93 / 72；Opus 的 task-aware note 95 / 100 / 73 / 50；Opus 自读：源截图 100 / 100 / 100 / 100、task-aware note 100 / 100 / 97 / 97、task-blind caption 100 / 100 / 89 / 94 | 套件面板注（三模型两行） | §5 Table 3 |
| 开源模型四个（GUI-Owl-1.5 8B、UI-Venus-2 9B、Qwen3-VL-8B / 32B）+ 前沿两个（GPT-6.2-astra、Claude Opus 5.5）；每个协议跑三个 8B–9B 模型，Qwen3-VL-32B 跑 AndroTMem 一半任务与全部分析过的套件模板，GPT-6.2-astra 回放子集；caption 由 InternVL3.5-8B 生成（任务无关） | 元信息条 | §1；§3.2 Replay；§4.1 |
| 摘要 / 结论：MemU-Bench 五个不可恢复视觉任务没有一个对前沿任务无关 caption 保持像素优势；AndroTMem 上的增益反映轨迹上下文；配对套件上截图远胜 OCR 与无关屏幕、DualMem 的检索截图在视觉项上超过 caption；对 OCR 的领先在 Android 模拟器的 live agent 上保持 | 标题、问题块 | 摘要；§7 |

### B. 本席派生

| 派生项 | 依据 | 说明 |
|---|---|---|
| Table 2 live 三列 = Text / Coarse / Medium | 缓存表头词序 “Text Visual items Memory items Coarse Medium Fine ｜ items Coarse Medium Fine ｜ items Coarse Medium” 与每行 11 个数值 | L2 记为“不能完全确定”，本席推定并写进边界卡 5 |
| 色格分档 | ≥ 75 琥珀浅；40–74 靛浅；< 40 灰 | 本席设定的展示分档，不是原文分组 |
| Table 1 条形比例 | 任务条按 1,069 → 700 px 等比；视觉条叠加在下 | 示意比例，数字为准 |

## 画报未列、仅存档

- §4.1 “Of the 182 that show it in source OCR, only 10 lack it on the current screen, and 9 of those also show it on the neighbour.”（已存档于上表，未上画报）。
- §4.1 “screenshots lead OCR at both steps, by 3.8 points at the source and 2.3 at the neighbour”；“−1.5±2.0 over all masked decisions”；“−6.6±5.5 on the 151 masked decisions”。
- §5.1 “Source screenshots beat the filler for every open model and level, by 43 to 83 points”。
- §3.2 “Its label holds at 3- and 10-point margins”。
- 缓存缺口：§2、§6、§5 “Real photos” 之后、Appendices C / D / E / H、Figures 1–6。
