# selection-024 — gui-rolling-20261023-01 增量轮（日班单席）

日期：2026-12-01 · 执行模型：**glm-5.4[1m]**（实际执行模型，单席串行，不冒称提示词模板中的 Opus 5.5；无图像输入） · 仓库：cua-architecture-radar · 规则：problem-core-v1.1

## 候选池与核对（6 篇，P3/confirmed/to_l3，批文件 mtime 7 天内，reel/<pid>/ 均不存在）

池与 selection-023 相同的 6 篇，唯一变化是 2611.34466 的 L2 已按 C-023-1 修订（inc-l2-58-rev1-34466.jsonl，2026-11-30）。**2611.20488 EVIDENT / 2611.20772 DroidPrefill 已在 selection-017 发布，不得重选、不计入候选**。**老积压 99 篇默认不纳入**：本期未纳入——池内已有重议条件满足的篇目，积压篇纳入需新的全文核对，超出本班预算；未对积压篇做任何判断。

| pid | 论文 | 最新 L2 | 核对材料 | 缓存缺口 | 核对结论 |
|---|---|---|---|---|---|
| 2611.34466 | EgoUseBench 第一人称演化基准 | inc-l2-58-rev1-34466（←inc-l2-58） | 节选缓存 **全读**（§1 前半、§3、§4、§5） | §1 贡献 (ii)(iii) 截断、§2 缺、Figure 6 图体与全部附录 | **rev1 与原文逐数一致，0 correction** |
| 2611.30962 | CUA-SEE 自演化评测环境 | inc-l2-60（←inc-l2-58） | .full.txt 未截断 | — | 关键数字定位一致，0 correction |
| 2611.20753 | UIAnchor 两阶段解析＋meta-controller | inc-l2-59（←inc-l2-57） | .full.txt 未截断 | — | 关键数字定位一致，0 correction |
| 2611.29268 | AdaptiveVPI 自适应注入攻击基准 | inc-l2-57 | 节选缓存 | §5.2 末段、附录 8/10/11 | 关键数字定位一致，0 correction |
| 2611.32649 | ICLWorld 上下文规则学习基准 | inc-l2-58 | 节选缓存 | §4.3.2 后半、§4.4 后半、附录 A–F（含验证器附录 D） | 关键数字定位一致，0 correction |
| 2611.34232 | OS-Omni 跨平台基准 | inc-l2-58 | 节选缓存 | 附录 C.3/E、E16 | 关键数字定位一致，0 correction |

核对方法：(1) **34466**——把 rev1 的 q3_loss / facts / 6 条 subcard_checks / biggest_gap 与缓存逐段对照，并按表复算：Table 2 六模型均值 CU 86.08 / Offline 64.17 / Online 63.42，CU→Online 22.67 中 21.92 来自 CU→Offline、Offline→Online 0.75；Refresh–Replace 四降两平（Gemini −6.7 / Doubao −33.4 / DeepSeek −6.7 / Kimi −20.0；Terra、qwen 持平）；Graft–Replace 均值 +7.2、Clarify–Position 均值 +12.5（原文"largest average gain"）；Table 3a Arrival 98 任务三模型 Wake-up 均低（−8.2 / −20.4 / −15.3）；Table 3b/3c 全部数字；§4.6 Intent 45.7% / Linking 50.0%（Linking 占 CU 失败 90.2%）/ State Control 9.2% / Execution Adaptation 无占比；§3.3 "The reply is fixed rather than generated from the question"、20/30 步、8 s/步；§3.4 N(x_T)=N(g)、"Both paths earn the same score"；§4.1 每条件单次运行、40 任务双审 90%；§4.5 Figure 5 46 对 × 3 次、Table 4 93 任务 Gemini 77.4 / DeepSeek 40.9；结论段 "sometimes"。缓存缺口与 rev1 所记一致。(2) 其余 5 篇——缓存与 L2 自 selection-023 全文核对后均未变（mtime 11-17 / 11-28），本期对 facts、q3_loss、subcard_checks 引用的每个数字做定位核对（30962 / 20753 用 .full.txt：OSWorld <20%、Table 2 Kimi 89.0→53.6、84.0% / κ=0.640、962 / 4.82 / 92.5%、60.6→47.5 伴 27.4→39.3、"does not estimate the causal effect"；UIAnchor 59.3%、98.97/91.47、85.71<92.14、+22.53、45.3 基座、GRPO +15.4、50.41 / 52.35 / 31.58 / 28.6、"detailed in Sec. 7"、32 app 含 20 AndroidWorld、51 任务 / 9 app、<100 ms / 2.7 s、Table 4 GPT-4o L4 20.4、MAI-UI-8B 70.7；29268 截图背景 + 本地 mock、≤10 轮、Qwen3-VL-8B、8/12 步、Table 4/5 全部、Table 6 WARD-Adaptive 假阳 38.9 / 76.7、DeAction 43/60、Table 9/13；32649 160=110+50、75 web/35 OS、Table 3、Table 4、84.6→46.2、98%/20%、"Hand-built environments limit ICLWorld to 160 tasks"、Appendix D；34232 Table 1 全部、180/300 60%、48×6+12、67.54 步、300/180 s、300–650/120 s、"three most recent interaction steps"、oracle 验证与失败态拒绝测试），全部一致。34232 的 "E16" 为附录标号、不在缓存，属定位注记非判断错误，与 023 处理一致。不联网、不运行论文代码。

实数复核（写新值前）：git 已跟踪 reel/<pid>/ 目录 66、文件系统 reel/ 目录 66、reel/README.md 成品表 ready 行 66，三处对齐。

## correction

**实质判断退回 0 篇；非阻断勘误 0 项。** C-023-1 已由 Sol 以 inc-l2-58-rev1-34466 落地，本期核对修订版与原文一致，关闭。

## 编辑判断与终选：1 篇

**终选 1、发布 1（2611.34466 EgoUseBench）。** 6 篇在 selection-022 全部落选、selection-023 复核后维持 0 篇；本期规则是重选须有新理由。逐篇看：

- **2611.34466 EgoUseBench — 入选。** 新理由成立：023 给的重议条件"待 Sol 按 C-023-1 收窄 q3_loss 后"已满足，且收窄后的口径反而让这张画报更值得做——它的核心是一个**判断**而非一个分数：摘要"低 26.3%"里 21.9/22.7 点是"从录像里认出用户指的是什么"的 grounding 损失，执行中演化在汇总上只再掉 0.8；演化特有的损失只在子类里可见（Refresh–Replace 四降两平、Wake-up 三模型一致低于 Concurrent、14.6% 的更新到达时网站已满足旧请求）；而 §4.6 量化的主导失败类是 Intent Continuity（Terra/DeepSeek 45.7%）与 Context Grounding/Linking（Kimi/qwen 50.0%），论文自己在结论里点名的"找到有效新选项却保留过时选择"（Execution Adaptation）没有任何占比。机制覆盖面：三设置同任务配对 + 式 (1) "可接受集随信息移动而网站状态保留" + Arrival / Retention / Cue 单变量消融，在库 67 张里没有同一轴；agent_initiated_user_interaction 主卡此前只有 3 张（2503.19537、2610.34735、2611.11306），Clarify 型"代理主动索取信息、回复为固定 oracle"是卡片 R02 失效条件最直接的实例。证据形态的薄弱处（每条件单次运行、子类最小 5 任务、Clarify 为 oracle、gpt-6-luna 判失败、演化特有证据薄）全部写进边界卡与标题读法，不借画报放大。与 GlassGround 的分工：那张讲 UI 元素在截图 vs 相机像素下的静态 grounding，本张讲"录像中的实物指称 → 网站条目"与执行中演化，不讲截图 / 相机。
- **2611.32649 ICLWorld — 落选（继续第一备选）。** 022/023 的重议前提是补齐未截断全文（research/fulltext/2611.32649.full.txt）以读附录 D 验证器；本期该文件仍不存在、本班不联网，K34/K12 的 partial（验证器双侧验证、假阳率）无法核实。其余 022 理由全部仍成立：50 个机器人任务不在收录范围且 headline 98%/20% 为机器人侧；CU 110 任务为自建 web/OS 应用经 UIverse 渲染；"单规则评测高估遵循"与在库"成功≠理解"轴（TuringSpace / EVIDENT / 2307.13854）同族。无新理由，不翻案。
- **2611.30962 CUA-SEE — 落选。** 重议条件"评测族压力解除时"未触发：online_evaluation_methodology 主卡本期前已有 17 张 ready，022 又发 How Complete（第二张卡 verifiable_execution_reward 同卡）；长度—难度混淆未解除（宏分 60.6→47.5 伴步数 27.4→39.3，未按长度分层）；验证器—人工一致率 84.0%（κ=0.640）且 pass/verifier 同为 GPT-5.5；真正独立留出的只有 Qwen；q4 仍为 partial。
- **2611.20753 UIAnchor — 落选。** 重议条件"待 Sol 补'仅元状态'拆分消融后重议"未满足（inc-l2-59 自 11-28 未变）；structured_screen_observation 5 张、agent_loop_context_control 8 张；架构部件合计 +7.7 < 训练贡献 +15.4；F_ctx "via accessibility tree" 与 Table 4–6 "no A11y tree" 自相矛盾、§5.2.1 引用的阈值消融在 §7 不存在。
- **2611.29268 AdaptiveVPI — 落选。** "仅在注入族有余额时"——environmental_injection_attacks 8 张 + injection_defense_isolation 5 张，自适应攻击轴 REEF（2610.41272）已覆盖；宿主页为截图背景 + 本地渲染弹窗、episode 从触发页起算（C30/C33 fails）、主评测单模型 Qwen3-VL-8B、守卫按无防御轨迹回放截断。
- **2611.34232 OS-Omni — 落选。** "只有 v2 补方差并降低克隆应用占比后再议"——缓存仍为 v1：60% 任务在自建 Open 系列克隆应用、跨平台工作流仅 12 条（每条 8.3 点）、Table 1 单次运行无方差、错误四类定性无计数、"更大的基准"无新轴。

**与现有 ready 的机制重复压力**：online_evaluation_methodology 主卡本期前 17 张、agent_initiated_user_interaction 3 张。EgoUseBench 的两张主卡里前者压力重，但其呈现轴（三设置配对拆分 grounding vs 执行中演化；可接受集随信息移动；Arrival / Retention / Cue 单变量）在库内无同轴——最近的是 GlassGround（静态观测 grounding，像素来源 vs 呈现方式）、AgentHeal（资源被阻断后找替代，harness 注入故障而非用户意图演化）、Stale Screenshots（观测过期时序，像素级）；三者对象与机制均不同。落选 5 篇的轴则都能对应到已有轴：ICLWorld ↔ "成功≠理解"轴；CUA-SEE ↔ 评测方法论族 + verifiable_execution_reward；UIAnchor 两主卡已 5 + 8 张；AdaptiveVPI ↔ REEF；OS-Omni ↔ 无新轴。

**老积压 99 篇**：未纳入、未判断；建议同 023——由总控授权专门的全文核对班，不在日班顺手纳入。

## 画报与 QA 全账

- 制作 1 张：reel/2611.34466/{poster.html, poster.pdf, poster.png, SOURCE.md, QA.md}，中文，炭黑琥珀"拆账台"版式（1600×3772，PDF 单页 1200×2829.12 pt）：三设置机制图 + 式 (1) 可接受集移动 + 三类更新芯片 / 落差瀑布 / 逐模型表 / 子类 Δ 发散条网格（9 子类 + 总体 × 6 模型 + 均值）/ 三条件小多图 / Figure 5 与 Table 4 双注 / 失败分类三条 / 边界卡。与近三期六张（道闸三轨、坐标纸、麻布经纬、工程蓝图、深井双路、观测级联）骨架与配色均不同。字体本机 Noto Sans CJK SC，无外部字体，远程请求 0。
- 程序化实检（终版）：qa-geo overW/overH = 0、wide = []；qa-extra clipped / overlaps = []；5 个 SVG 222 个 text 两两无重叠、无越出 svg / 面板 / body 内容盒；深色条内标签均在实心矩形内；PNG 四边像素边距 56 / 56 / 54 / 31；qa-blank PNG 与 PDF 栅格均无 ≥60px 空带（content_bottom 99.2% / 99.0%）；pdftotext 6,785 字符。记"程序化实检通过、pending_visual_qa"。
- 工具链：渲染与检查用本仓 reel/render_poster.py 同一 chrome / playwright 路径（自写航架 reel/2611.34466/assets/qa_harness.py，仅本地）；qa-geo.js / qa-extra.js / qa-blank.py 本仓仍无同名脚本，按 021/022 先例直接调用姊妹仓 /home/lingxufeng/Embodied-Harness-Daily/reel/ 的脚本（vw/vh 替换后注入），未复制入库。
- 生产期迭代：判终版前 5 轮预检调整（R1 版式尺寸错算、R2 一处标签重叠、R3 几何干净、R4 事实精确化 5 处、R5 发现 grid2 的 1fr 列被表格 min-content 撑宽导致右边距 1px 并修正），不计重做；**0 重做、0 fail**。
- 制稿期事实修正 5 处（见 SOURCE.md）：Refresh–Replace 由"唯一一致变差"改为原文口径"平均降幅最大"（Graft–Refine 六模型均降但幅度小）；Cued 不能断言为默认条件（Table 3 底纹缓存不可见，仅 §3.3 明确 Compressed 为默认）；9.2% 的分母措辞；CI / Table S7 归属；Linking 归类。

## 数量账

- 候选池 6（另 2 篇已发布不计；老积压 99 篇未纳入）→ 核对 6（6 篇一致）→ correction 0（C-023-1 已落地关闭）→ 编辑排除 5 → 终选 1 → 发布 1（0 重做、0 fail）。
- Reel 实数：目录 66 → **67**，README ready 行 66 → **67**；rolling run 47 → **48**；根 README.md 头部 66/47 → **67/48**。
- 提交：单条 commit，仅含 reel/2611.34466/{poster.png, poster.pdf, SOURCE.md, QA.md}、reel/README.md、README.md、本文件；工作区 Grok 预删的 inbox/ 等改动、research/hf_meta.jsonl、AGENTS.md、reel/render_poster.py（未跟踪）未触碰、未 stash、未入库。poster.html 与 assets/ 受既有 .gitignore 忽略，仅存本地。

## 下期备选

1. **2611.32649 ICLWorld**（第一备选，延续 022/023）：重议前提不变——补齐未截断全文（research/fulltext/2611.32649.full.txt）以读附录 D 验证器；若以 CU 110 任务为主体，"单规则评测高估遵循"（三规则全解 37.8% vs 单规则 75.7%、无规则 ≤8.1%、Replay→Resample 弱模型 84.6→46.2）值得一张；机器人 50 任务须在画报明示为范围外。
2. **2611.30962 CUA-SEE**：评测方法族压力解除时优先；画报须带长度—难度未分层、κ=0.640、pass/verifier 同为 GPT-5.5、真正独立留出只有 Qwen。
3. **2611.20753 UIAnchor**：待 Sol 补"仅元状态"拆分消融后重议。
4. **2611.29268 AdaptiveVPI**：仅在注入族有余额时；须带触发页起算、截图背景宿主页、守卫按无防御轨迹截断、WARD-Adaptive 假阳 38.9–76.7%。
5. **2611.34232 OS-Omni**：最低优先；只有 v2 补方差并降低克隆应用占比后再议。
