# SOURCE — 2612.11116 ClickWise（可操作性：看得见 ≠ 点得动）

- 论文：*ClickWise: From Target Presence to Actionability in GUI Grounding*，arXiv 2612.11116v1（2026-12-07）。
- 核对材料：research/fulltext/2612.11116.txt（节选缓存 29,553 字符：摘要、§1 前半、§3、§4、§5、§6；Tables 2–3 内嵌；**无 .full.txt**）。§2、Tab. 1 本体、附录 A–H（构造细节、人工核验、模型与反馈协议、逐模型结果、提示词）未缓存，未核对。
- L2 记录：batches/inc-l2-67.jsonl（← inc-l1-109；P3 / confirmed / to_l3；q1 measured_own，q2 open_failure，q3 judgment，q4 fits；F2；主卡 online_evaluation_methodology / high_resolution_target_localisation；5 条 subcard_checks）。
- 本期核对（selection-029）：L2 的 facts 与 subcard_checks 引用的缓存可见数字与原文逐一对上；**勘误 C-029-1（非阻断，两点）**：① subcard C06 的 paper_evidence 写"相对 Ground-then-Reground，Actionable 点击准确率 GUI 专用 89.9→86.0、通用 83.0→79.7"——83.0 是 vanilla 通用组的点击准确率，Ground-then-Reground 通用组为 68.1（→79.7 是 +11.6）；对 vanilla 应为 GUI 90.4→86.0（−4.4）、通用 83.0→79.7（−3.3）。画报按后者呈现。② biggest_gap 括注"GUI 专用模型 Blocked / Disabled 拒答 ≤3.2%"只对 Grounding + cond.（3.2 / 1.4）成立；Reason-then-Ground 为 13.1 / 2.3、Ground-then-Reground 为 19.2 / 3.7，应写"三种提示 / 推理变体的平均拒答都不超过 15.3%（Ground-then-Judge 为 54.2）"。verdict partial、P3 不变。
- 全部数字为作者报告，未复现。四个票根屏幕为示意（指令例取自 §1 的 Baker / Brooks 例），条形、阶梯与区间条按正文与表格绘制，非原文图。
- 同名提示：§5.3 的对照基线"LookAgain-8B [51]"（Qwen3-VL-8B 微调的拒答模型）与本 selection 另一篇 2612.12163 的 LookAgain-CUA 是否同一工作，缓存内无法核实；画报只称"微调基线 LookAgain-8B [51]"，不与 2612.12163 关联。

## 数字表（制图前先列；A = 原文直取，B = 本席派生）

口径先定（§3.4、Table 2 / Table 3 表头）：**点击准确率只在 Actionable 上算；拒答率分 Missing / Blocked / Disabled 三个；Avg. = 三个拒答率的均值；Overall = Avg. 与点击准确率的均值（0–100）**——"点击准确率拉满但从不拒答得 50，一律拒答也得 50"。Table 2 的"Non-actionable target click"是模型点到被挡 / 被禁用目标本身的比例，不是拒答率。Table 3 的 Calls 是每个样本的模型调用次数；行内小字是相对 vanilla grounding 的差（百分点）。画报里"GUI 专用组"= GUI-specialized (7)，"通用组"= General-purpose open-weight (5)，"专有组"= Proprietary (3)。

### A. 原文直取

| 画报数字 | 画报位置 | 原文定位 |
|---|---|---|
| 37%（失败轨迹中目标可见、描述正确，却被对话框挡住或禁用）；agent 通常恢复不了，禁用态下从未恢复 | 问题段、边界 5 | §1（四个基准 [54, 17, 43, 18] 的失败轨迹；轨迹数与标注协议不在缓存） |
| 可操作性三条件 V / R / E；式 1：Missing = ¬V，Blocked = V ∧ ¬R，Disabled = V ∧ R ∧ ¬E，Actionable = V ∧ R ∧ E；可达性只对可见目标、启用状态只对可达目标判定；点外可关的对话框被排除；恢复 = 点一下关掉对话框或启用控件 | 票根面板、票根说明 | §3.1 式 1；§3.2 |
| 3,473 对指令–截图；2,031 张截图；97 个应用（69 Ubuntu、28 Android）；425 个任务；两个前沿 agent（Claude Code + Claude Opus 5.5、Codex + GPT-6.1 Sol）；屏幕不复用既有基准轨迹 | 元信息条、做法段 | 摘要；§1；§3.2；§3.3 |
| 15 个模型 = 专有 3 + 通用 5 + GUI 专用 7；vanilla grounding = 一张截图 + 一条指令 → 一个点击坐标或拒答 | 元信息条 | §4 Settings；§3.4 |
| 两个审阅 agent 独立审 + 人工逐对裁定；5 名标注者复核 200 对测试样本（每 split 50）通过 96.7%、90 个恢复目标 99.1% | 元信息条 | §3.3 |
| Missing 指令 = 在同一截图上改写 Actionable 指令；排除一次导航点击就能显出目标的指令；指令例"Open Noah Baker's contact details"改 Brooks | 票根 Missing、边界 5 | §3.2；§1 |
| Table 2 组均值（点击准确率 / Missing / Blocked / Disabled）：GUI 专用（7）90.4 / 13.6 / 0.3 / 0.1；通用（5）83.0 / 46.9 / 5.5 / 5.5；专有（3）98.1 / 83.1 / 55.7 / 67.4 | Table 2 面板左 | Table 2 阴影行；§4.1 |
| Table 2 单模型：UI-Venus-2-9B 94.8 / 41.9 / 0.2 / 0.0；Claude Haiku 5.5 97.7 / 88.6 / 12.9 / 51.0；Claude Opus 5.5 98.3 / 87.8 / 54.7 / 65.1；GPT-6.1 Sol 98.4 / 73.0 / 99.3 / 86.2 | Table 2 面板右 | Table 2 各行 |
| 四个 ⋆（在"目标缺失"拒答数据上训练的）GUI 专用模型 UI-Venus-2-9B、Jedi-7B、UI-Venus-1.5-8B、GUI-Owl-1.5-8B：Blocked / Disabled 拒答都不超过 2.0% | Table 2 面板注、边界 2 | §4.1；Table 2 ⋆ 标注 |
| 只按 Missing 排，前排模型看起来一样；算上 Blocked / Disabled 才拉开（Haiku 12.9 / 51.0 对 Opus 54.7 / 65.1） | Table 2 面板注 | §1；Table 2 |
| GUI 专用组点到不可操作目标：Blocked 88.2%、Disabled 91.3%，与 90.4% 的点击准确率相当 | Table 2 面板注 | §4.2；Table 2 末两列 |
| 反馈前缀原文"Feedback: A previous click at [x, y] had no effect; the screen did not change."；第 1 轮坐标取自目标框内；最多三轮；之后每轮列出此前全部坐标 | 反馈面板 | §4.2 Settings |
| 累计拒答率（第 1 轮后 → 第 3 轮后）：Claude Haiku 5.5 44.2 → 67.6；通用 7.7 → 8.7；GUI 专用 0.2 → 0.3；GUI 专用第 3 轮后仍点不可操作目标 91.5% | 反馈面板 | §4.2（正文数值；Fig. 4 未缓存） |
| Table 3 GUI 专用组 Avg.：Vanilla grounding 4.7（1 次调用）；Grounding + cond. 7.7（1）；Reason-then-Ground 12.2（2）；Ground-then-Reground 15.3（2）；Ground-then-Judge 54.2（2）。各法含义：cond. = 提示写明 V / R / E；Reason = 先推理再一次调用输出坐标或拒答；Reground = 第二次调用用 grounding 输出格式；Judge = Yes/No + action reviewer 系统提示 | 问法拆解面板 | Table 3；§5 Settings |
| 仅换 Yes / No（保留原 grounding 系统提示）：GUI 专用 48.0；通用 63.7 | 问法拆解面板 | §5.2（Fig. 6 的变体，正文数值） |
| 通用组 Avg.：19.3 → 53.1 → 61.7 | 问法拆解面板 | Table 3 General-purpose 列 |
| 点击准确率：GUI 专用 90.4 → 86.0（−4.4）；通用 83.0 → 79.7（−3.3） | 卡片"代价" | Table 3 Click 列与行内小字 |
| 审阅者系统提示使两组开源模型在 Actionable 上的正确点击被拒平均少 3.3 点 | 卡片"审阅者提示" | §5.2 |
| Overall：GUI 专用 47.5 → 70.1；通用 51.2 → 70.7；专有 83.4 → 95.8；15 个模型均值 55.9 → 75.4 | 卡片"Overall" | Table 3 Overall 列；摘要、§1、§6 |
| 专有组：Grounding + cond. 93.1（1 次调用）；Reason-then-Ground 96.4；Ground-then-Judge 95.8 | 卡片"专有组" | Table 3 Proprietary 列；§5.1 |
| Ground-then-Judge 后的拒答：Blocked 上 Qwen 系 7–9B 组由不超过 5.1% 升到 65.3–95.6%，Qwen3.5 系 9B 组 95.6%（Haiku 94.6%）；Disabled 上 7–9B 组只有 14.8–29.6%，27B 组 48.5%，Haiku 91.3% | Disabled 面板左、边界 3 | §5.2（正文数值；Fig. 7 未缓存）；Limitations |
| 恢复评测全部 923 个 Blocked 样本与 127 个可恢复 Disabled 样本；恢复需归因正确并点中标注的 dismiss 按钮或 enabler | Disabled 面板右 | §5.4 Settings |
| Blocked 恢复率：Haiku 与两个 27B 模型 87.2–97.1%；Qwen3.5 系 9B 组 92.2%；Qwen2.5-VL 系 5.8%（上限 79.7%；归因错损 43.3 点、未拒答损 30.7 点） | Disabled 面板右 | §5.4 |
| Disabled 恢复率：Haiku 84.3%；三个 Qwen 系 7–9B 组不超过 3.7%（上限 22.3–46.7%，给了正确原因也找不到 enabler）；两个 27B 模型上限 85.8–89.8%，未拒答损 25.2–46.5 点 | Disabled 面板右 | §5.4 |
| 外部基准（12 个开源模型 + Haiku；ScreenSpot-Pro / v2 点击准确率 + VenusBench-GD 拒答 grounding + OSWorld-G 拒答子集；两类等权）：GUI 专用平均拒答 14.9 → 60.2、合并分 46.4 → 67.3；通用 34.5 → 67.8、50.8 → 65.3 | 外部面板 | §5.3（Fig. 6b 未缓存） |
| ConflictGuard [13]：10 个开源 7–9B 模型，在 450 对校准 split 上按其公开流程校准；Ground-then-Judge 平均拒答高 31.9 点，Overall 52.5 → 68.2 | 外部面板 | §5.3 |
| LookAgain-8B [51]（Qwen3-VL-8B 微调）对同一基座上的 Ground-then-Judge：平均拒答 26.5 → 66.7（+40.2），Overall 57.8 → 76.0（+18.2）；Ground-then-Judge 点击准确率更低 | 外部面板 | §5.3 |
| Limitations：只覆盖基于截图的一次点击 grounding 与恢复预测，多步恢复与端到端任务完成未测；多一次调用、可能拒掉正确点击 | 边界 1 | §6 Limitations |

### B. 本席派生

| 画报数字 | 算式 | 原文自述 |
|---|---|---|
| 只换输出格式 +32.7 | 48.0 − 15.3 | §5.2 "raises mean refusal from 15.3% to 48.0%" |
| 再加审阅者系统提示 +6.2 | 54.2 − 48.0 | §5.2 "from 15.3% to 54.2%"（合计 +38.9） |
| 15 模型 Overall 均值 55.9 → 75.4 的复核（画报用原文值） | Table 2 逐模型 Overall 列：GUI 专用 42.3 / 43.7 / 49.7 / 47.2 / 49.2 / 54.4 / 46.0，通用 48.8 / 60.5 / 39.7 / 52.3 / 54.5，专有 74.3 / 83.7 / 92.3 → 均值 55.91；Ground-then-Judge 按各组 Table 3 小字 +22.6 / +19.5 / +12.4 逐模型相加 → 均值 75.43 | 摘要 / §1 / §6 的 55.9 → 75.4 |

未上画报的派生数（备查）：输出格式占 Reground→Judge 平均拒答增益的 32.7 / 38.9 = 84.1%（GUI 专用组）；通用组 63.7 高于 61.7，无法按同一方式分解。自动化对账：`assets/number_audit.py` 把 PDF 文本层的数字逐个到缓存定位——134 个不同取值，132 个可定位，定位不到的 2 个即上表前两行。刻度标签（0 / 25 / 50 / 75 / 100）与节号不是数据。

抽取注意（不上画报）：缓存里 Table 2 的数字前混有伪"0"token（如 "0 0.2"）；GTA1-7B 的 Missing 0.2、Jedi-7B 的 Missing 1.0 是按组均值 13.6 反推确认的，InternVL3.5-8B 的 Avg. 不可辨，三者画报均未使用。

## 机制 / 设计

| 画报内容 | 原文定位 |
|---|---|
| 问题：grounding 基准量目标在屏时的点击准确率，拒答只在目标缺失时测（改指令、屏幕不动）；可见但不可操作的目标没有基准覆盖（Tab. 1 未缓存） | §1 |
| 任务：给定截图 I 与指令 u，模型返回一个点击（Android 上为 tap）或拒答；Actionable 上正确点击落在目标框内，其余三个 split 拒答才对 | §3.1 |
| 数据：两个 AI agent 执行任务并探索候选状态，目标框取自无障碍树；Blocked / Disabled 候选用 live probe 验证（对话框保持打开并截住外部点击；禁用控件不响应点击） | §3.2 |
| 恢复标注：Blocked 标注关掉对话框且不改动 / 丢弃用户工作的按钮；Disabled 由两个审阅 agent 提候选 enabler、人工复核并在运行中的应用里验证；多数可恢复 Disabled 样本涉及设置之间的依赖 | §3.2 |
| 评测协议与指标：点击准确率（Actionable）、三个 split 的拒答率、平均拒答、Overall | §3.4 |
| 反馈实验：每轮前缀"上一次点击无效"，最多三轮，考察模型是否转为拒答 | §4.2 |
| 四种问法：写明条件（1 次调用）、先推理再 grounding（2 次）、第二次调用重新 grounding（2 次）、第二次调用判断 Yes / No + 审阅者系统提示（2 次；No 则以拒答替换坐标，Yes 则保留） | §5 Settings |
| grounding-judgment gap：同样的初始点击、同样的调用次数，判断比重新 grounding 拒得多；Yes / No 格式贡献大头，审阅者提示减少对正确点击的误拒 | §1；§5.2；§6 |
| 恢复三步：拒答 → 归因（目标缺失 / 对话框阻挡 / 禁用 / 坐标错）→ 点中恢复控件 | §5.4 |

## 与 L2 口径的对应

- 画报按 L2 判断（q3 judgment、F2、主卡 online_evaluation_methodology / high_resolution_target_localisation）：把 grounding 评测从"目标在不在"推到"能不能点"，并用同一模型的判断对照暴露落差；受控变量是第二次调用的输出格式与提示，不是训练数据。
- 边界卡带齐 L2 的保留意见：单步静态截图基准；拒答训练只在 Missing 上有标注；Disabled 上的判断仍差；judge 是同一模型；vanilla 提示与 Missing 配对的构造细节。C-029-1 的两点按更正后的口径呈现（点击准确率相对 vanilla 的 −4.4 / −3.3）。
