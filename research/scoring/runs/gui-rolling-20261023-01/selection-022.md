# selection-022 — gui-rolling-20261023-01 增量轮（日班单席）

日期：2026-11-29 · 执行模型：**glm-5.4[1m]**（实际执行模型，单席串行，不冒称提示词模板中的 Opus 5.5；无图像输入） · 仓库：cua-architecture-radar · 规则：problem-core-v1.1

## 候选池与核对（9 篇，P3/confirmed/to_l3，批文件 mtime 7 天内，reel/<pid>/ 均不存在）

池即 selection-021 让位的 9 篇。**2611.20488 EVIDENT / 2611.20772 DroidPrefill 已在 selection-017 发布，不得重选、不计入候选**（reel/ 目录与 commit 6083c69 在库）。**老积压 99 篇默认不纳入**：本期未纳入——9 篇在窗候选已足以填满 ≤3 席，且任何积压篇纳入都需新的全文核对，超出本班预算；未对积压篇做任何判断。

| pid | 论文 | L2 批次 | 核对材料 | 缓存缺口 | 结论 |
|---|---|---|---|---|---|
| 2611.23946 | How Complete Must an Environment Be | inc-l2-57 | 节选缓存 | §2、§5.1 后半、§5.2、§6、附录 A–C | **入选，发布** |
| 2611.23257 | StatePortal 深层状态检查点合成 | inc-l2-57 | 节选缓存 | §6、附录 A/B | **入选，发布** |
| 2611.33760 | GlassGround 相机观测 grounding | inc-l2-58 | 节选缓存 | 补充材料 §8.3/§9.4/§12、Tab. 9、Fig. 12 | **入选，发布** |
| 2611.20753 | UIAnchor 两阶段解析＋meta-controller | inc-l2-59（.full.txt 未截断） | 全文 | — | 机制重复压力＋归因混杂 |
| 2611.29268 | AdaptiveVPI 自适应注入攻击基准 | inc-l2-57 | 节选缓存 | 附录 8–10 | 同族第 9 张压力＋证据边界 |
| 2611.30962 | CUA-SEE 自演化评测 | inc-l2-60（.full.txt 未截断） | 全文 | — | 评测方法族压力＋长度—难度混淆 |
| 2611.32649 | ICLWorld 上下文规则学习基准 | inc-l2-58 | 节选缓存 | §4 后半、附录 D | 半数任务机器人＋F2 同轴 |
| 2611.34232 | OS-Omni 跨平台基准 | inc-l2-58 | 节选缓存 | 附录 | 无新轴 |
| 2611.34466 | EgoUseBench 第一人称演化基准 | inc-l2-58 | 节选缓存 | 补充材料 | 核心归因有争议 |

核对方法：逐篇把 L2 的 problem_tier / q1–q4 / 主卡 / 卡锚 / facts / subcard_checks 与缓存全文逐项对照。20753 与 30962 用 .full.txt（未截断 HTML 全文，仅本地）；其余 7 篇只有节选缓存，按缓存可定位段落核对，缓存缺口如上表如实记录，未声称读过缺失部分。

**核对零 correction**：9 篇 L2 字段与缓存逐项一致，未发现 L2 实质错误，无 C-022-N 条目，不退回 Sol。一处非实质性观察（不改判断、不记 correction）：23257 L2 biggest_gap 写"Start 有效率仅 30.1–50.3%"，这是三个注册模型下播种行的范围；若含扩展行（gemini 上 CUA Agent w/ Checkpoint 51.9%）上限为 51.9%，"多数 hook 恢复态未过隐藏 Start oracle"的结论不变。

实数复核：reel/ 目录 63 个、README ready 行 63、git 已跟踪 poster.png 63，三处对齐后再写新值（见数量账）。

## 编辑判断与终选理由

**入选 3（机制 / 覆盖面优先，不按数值排序）：**

- **2611.23946 How Complete（F2/F1 · judgment · challenges_barrier；verifiable_execution_reward / exploration_driven_task_synthesis）**：研究判断"环境该多完整、沿哪个维度裁"——奖励与数据覆盖须完整、可裁的是功能。机制证据：(1) 单路径奖励把合法成功推成负优势：同一组七条同为 3 步的成功里，六条编辑表路径各得 −0.354、唯一长按参考路径 +2.475，原生目标奖励下七条均 +0.354（§4.1），整表 −10.53（191 vs 240/465，Table 1）；(2) 过滤无关记录三档均低于 Full 且损失全在训练内模板（Table 2）；(3) 关闭可裁功能反而 +4.52（261/465，Table 3），净 +21 全来自环境从未改动的 71 个模板（101→128/213），被裁任务本身 97→96、未见模板 42→37（§4.3.2 Fig. 2）；(4) 解释机制：响应平均下 episode 曝光正比于 T_i·A_i，episode 平衡 w_i = C/T_i（§5.1 Eq. 2–3）。**为何本期解除 021 的"同卡同模拟器去重"**：MobileWeave 已发布且不在本期池内；二者"同卡"不"同题"——MobileWeave 研究任务结构（依赖链接）对 SFT 的作用，本文研究 RL 训练环境的三个完整度维度，训练范式、机制、结果轴均不同，共用 MobileGym 只是实验场。**与 63 张 ready 的重复压力**：库内无一张讨论"训练环境该怎么建"；verifiable_execution_reward 已有 3 张（2508.00935 声明/执行双通道、2611.23860 任务合成、2611.29847 护栏奖励），轴均不同；exploration_driven_task_synthesis 已有 3 张（2610.33907 采集器、2403.08140 自举示范、2611.23860 依赖链接），本文的"环境完整度"是新轴。画报如实带上：§5.2 平衡实验与 §6 MobileGym-Lite（55.48 vs 51.61）不在缓存，只按摘要/引言/结论定性呈现并明示；单模型 Qwen3-VL-4B-Instruct、单模拟器；V_x 自身假阳/假阴未报；只裁奖励集合不裁转移 T。
- **2611.23257 StatePortal（F2/F0 · judgment · open_failure；verifiable_execution_reward / online_evaluation_methodology；B 类收录部分为 DeepStateBench 与合取 oracle）**：研究判断"深层状态测试应以检查点播种替代像素前缀、以程序态 ∧ 视觉合取 oracle 替代单一程序态检查"。机制证据：(1) 同一像素动作空间下 GUI agent 冷启动 Start 7.8% / E2E 0%（408.3k token），播种合成检查点后 36.6% / 10.4%（CI [4.9, 16.6]，163.8k），McNemar-Holm p ≤ 0.00195（§5.1.1 Table 2，1,647 注册试验）；(2) 合取 oracle 的单调性——视觉只能把程序态通过下调为失败、不能上调；judge qwen3-vl-flash 对两盲标 VLM 共识严格准确率 96.0%（κ=0.9173）、假接受 3.39%、假拒绝 4.88%；80 个不改任何程序态字段的受控视觉故障程序态全放行、视觉拒 77（96.25%，CI [91.25, 100]）（§4.3）；(3) 冻结检查点 1,361 次重放 98.90% 复现、中位 422 ms、零模型调用（§5.1.2）；(4) 11 个注册测试漏掉的真实 issue 上 8 个可比任务分离 7 个（§5.2）。**与 63 张 ready 的重复压力**：库内无软件测试 / 检查点合成画报；合取 oracle 直接对应 verifiable_execution_reward 卡的"截图盲态"与"执行检查器即真值"障碍，与 SGV（2507.11662 轨迹验证器过头）、GUITestScape（2605.29532 Reach/Trigger/Detect + judge 校准）不同轴。画报如实带上：StatePortal 本身（读源码 + hook 交付动作，27.5%）不是 GUI agent；GUI agent 证据只有 0→10.4%（CI 宽）；播种后 Start 到达率 30–52%；视觉 oracle 单 judge、200 样本校准；61 任务多为游戏；真实缺陷仅 11 issue。
- **2611.33760 GlassGround（F3 · judgment · new_bottleneck；high_resolution_target_localisation / online_evaluation_methodology）**：研究判断"截图 grounding 可代表物理 grounding"被推翻，且落差在像素来源不在几何。机制证据：(1) 配对构造——每张原生截图全屏显示在原手机上再由 4 种可穿戴设备 × 4 种光照拍摄，GUI 状态/指令/目标固定（§3.4）；(2) 中间观测把 46.3 点落差拆开：Clean 94.8 → Resized 85.4 → Warped 77.7 → Physical 48.5，Warped→Physical 29.2 远大于前两步 9.4 / 7.7；按两条维度对照，像素来源 29.2–31.7 pp vs 呈现方式 14.7–17.1 pp（§4.3）；(3) 截图排名不代表相机排名：极差 4.3 → 16.3 pp，Qwen3.8-27B 垫底→第一、Muse 第二→最后（Table 1）；(4) **C07 卡假设的直接反例**：ReGround 48.5→59.4 但 Warped→Physical 差距 29.2 vs 30.5（"local zooming does not address the main difficulties"），几何矫正到 Oracle 63.1 仍低 Clean 约 31 点（§4.4）；(5) PairDistill +9.4 / +12.2，迁移到未见设备 +8.7 / +13.9、未见 OS +8.9 / +12.1，剔除 AMEX 同名应用后 +9.2 / +12.0，叠加放大 69.6 / 64.4 未封口（§6）。**与 63 张 ready 的重复压力**：与 text-pixels（2611.22722）同属 F3 观测模态落差家族，但轴不同（截图 vs 相机，而非文本 vs 像素），且机制增量明确（中间观测分解 + 卡级反例 + 排除几何解释）；PointerBench（2610.31274）是单步 grounding 的粒度轴，本文是观测条件轴。offline 证据等级按 PROFILE"grounding 组件按定位任务的主张评价，不因没有完整在线 agent 一律扣分"接受，画报明示单步静态。**为何本期解除 021 的"同轴重复"排除**：本期池内 6 篇 benchmark/评测类中，ICLWorld 与 EgoUseBench 的重叠/争议更重（见排除理由），GlassGround 是唯一同时有配对分解、卡级反例与跨设备/OS 迁移证据的一篇；在"≤3、机制/覆盖面优先"下，它比再排一篇评测方法族基准更能补库内空白。

**排除 6（编辑排除，不改 L2）：**

- **2611.20753 UIAnchor**：能力主张成立但机制重复压力大——structured_screen_observation 已有 5 张（Malva、CANDID、Accessibility Debt、DroidPrefill、text-pixels）、agent_loop_context_control 已有 7 张；唯一新信号（LSPosed hook 的 toast / 瞬态元状态）恰是与 Table 4–6 基线不可比的混杂，消融去掉的是整个 meta-controller、无"仅元状态"拆分；架构部件合计 +7.7（解析器 +3.4、MC +4.3）小于训练贡献（GRPO 较 SFT 同管线 +15.4）；内部数字不一致（L4 增益 31.5/16.6 vs 16.7；MobileTask 54.9 vs 61.1；§5.2.1 "via accessibility tree" vs "no A11y tree"）。若 Sol 补"仅元状态"拆分可重议。
- **2611.29268 AdaptiveVPI**：判断成立（非自适应集只测下界：SnapGuard 15.9→80.6、DeAction-CUA 60.9→88.3），但 environmental_injection_attacks 已是在库第 8 张以上同族画报，自适应攻击轴 REEF（2610.41272）已覆盖；证据边界重：宿主页为网站截图背景 + 本地渲染弹窗、episode 从触发页起算（C30/C33 fails）、主评测单模型 Qwen3-VL-8B、检测器/守卫按无防御轨迹回放截断评测、纳入的防御不含隔离类。
- **2611.30962 CUA-SEE**：自演化评测（任务/诊断/验证器共演化）机制尚可，但评测方法族 HAL 已连续五期因同族压力排除，本期不破例；长度—难度混淆未解除（宏分 60.6→47.5 伴步数 27.4→39.3，未按长度分层、未报预算耗尽率）；验证器—人工一致率 84.0%（κ=0.640）且 pass/verifier 同为 GPT-5.5、正文不拆假阳/假阴；真正独立留出的只有 Qwen。评测族压力解除时为该族首选。
- **2611.32649 ICLWorld**："识别规则≠依规则行动"（三规则版本全解仅 37.8% vs 单规则 75.7%，CU 侧）与三规则版本 + 无规则对照（≤8%）设计有价值，但 160 任务中 50 个为机器人（不在本仓收录范围），headline 98%/20% 为机器人侧数字；计算机使用 110 任务为自建 web/OS 应用经 UIverse 渲染；验证器细节在未缓存附录 D；"单规则评测高估遵循"与在库 F2"成功≠理解"轴（TuringSpace 可猜/漏答案、EVIDENT 表面成功、2307.13854 终态 vs 轨迹）同族。记为本期**第一备选**。
- **2611.34232 OS-Omni**："单平台强≠通用"（Linux 超人类、iOS/macOS 落后 25+）可用，但 60% 任务在自建 Open 系列克隆应用、跨平台工作流仅 12 条（每条 8.3 点）、Table 1 单次运行无方差、错误四类为定性无计数；机制上是"更大的基准"，相对在库评测类无新轴。
- **2611.34466 EgoUseBench**：new_bottleneck（物理上下文 → 数字任务）成立，但核心归因有争议——六模型均值 CU 86.1 / Offline 64.2 / Online 63.4，22.7 点损失中 21.9 来自 CU→Offline（第一人称请求 grounding），执行中演化在汇总上只再掉 0.8；Clarify 回复为固定 oracle 答案（R02 fails）；每条件单次运行；网站为本地克隆。其主损失轴与 GlassGround 同为"第一人称观测 grounding"，而后者有配对分解与 10 模型对照。记为本期**第二备选**。

**benchmark / 评测类 6 篇与已有 benchmark 类 ready 的轴重叠**（29268 / 30962 / 32649 / 33760 / 34232 / 34466）：在库 benchmark/评测类 ready 的主轴已有——评测效度（2307.13854 终态 vs 轨迹、2508.00935 声明 vs 动作）、judge/验证器校准（2404.06474、2507.11662、2605.29532）、"成功率不等于所声称的能力"（2611.20488 表面成功、2611.25387 可猜/漏答案、2610.37567 时钟、2611.11971 外壳×模型）、单步 grounding 粒度（2610.31274）、观测模态（2611.22722）、信息来源（2610.34735）、攻击基准（2610.41272、2611.04879、2611.04393、2611.16693）。逐一对照：AdaptiveVPI ↔ REEF（自适应攻击 + 规则判定）同轴；CUA-SEE ↔ 评测方法论族（HAL 连续五期）；ICLWorld ↔ "成功≠理解"轴；OS-Omni ↔ 无新轴；EgoUseBench ↔ 新轴但主损失落在第一人称 grounding；GlassGround ↔ 观测模态轴，但带新的中间观测分解、C07 反例与排除几何解释——6 篇中只有它同时满足"轴可区分 + 证据受控 + 卡级反例"，故只纳入它一篇。

## 画报与 QA 全账

| pid | 版式 | 画布 | 终版程序化读数 | 预检调整（不计重做） | 重做 | fail |
|---|---|---|---|---|---|---|
| 2611.23946 | 冷灰蓝工程蓝图纸：POMDP 构建者蓝图条＋三维度裁法三栏＋Table 1–3 合并账本＋优势反转组 / Fig. 2 分组双栏＋响应曝光与 episode 平衡条＋边界卡 | 1700×2460 | contentBottom 2423 / overW·overH 0 / wide [] / clipped [] / overlaps [] / svg 重叠·越界·越出矩形 [] / 空带 0 / 远程请求 0 / PDF 1 页 / 文本层可抽出 | 画布加高 1 次；蓝图条文字与框重叠修正 1 次；字形回退修正 1 次（∝/⌈⌉/ℓ/₀）；措辞修正 1 处（"GRPO 式"→"组内归一"） | 0 | 0 |
| 2611.23257 | 象牙白＋酒红深井双路：像素前缀阶梯 vs 检查点直落＋检查点来源侧栏＋三接口配置条＋合取 ∧ 门电路＋校准卡＋Table 2 全表＋复用 / 真实缺陷双栏＋边界卡 | 1700×2975 | contentBottom 2938 / 其余同上全空 | 画布加宽 1 次（1600→1700）、加高 2 次；SVG 重排 1 次；长句缩短 3 处；字形回退修正 1 次（ĉ/ẑ） | 0 | 0 |
| 2611.33760 | 浅薄荷＋石油绿观测级联：配对构造四步流程＋四段观测级联条＋十模型哑铃图＋ReGround / 矫正双栏＋PairDistill 阶梯表＋边界卡 | 1600×2592 | contentBottom 2564 / 其余同上全空 | 画布调整 1 次；哑铃图轴标签与说明重叠修正 1 次；级联图背景矩形加高 1 次；长句缩短 1 处；口径精确化 1 处 | 0 | 0 |

QA 方法：本模型无图像输入，不能"看图"。按姊妹仓既有脚本（/home/lingxufeng/Embodied-Harness-Daily/reel/qa-geo.js、qa-extra.js、qa-blank.py；qa-geo 的 vw/vh 常量按各画布替换后注入；本仓无同名脚本，未复制入库）在终版渲染结果上实检：qa-geo 溢出/越界、qa-extra 文字裁切/重叠/字体、qa-blank 空带，另加本地 SVG 文字重叠/越界/越出所在矩形检查、远程请求计数、pdffonts 与 pdftotext 文本层检查；三张终版读数全部干净，PDF 栅格复检亦无空带。三份 QA.md 均如实写"程序化实检通过、pending_visual_qa"。预检阶段的画布调整、SVG 重排与字形修正均在宣告终版之前，按既有惯例不计重做；如实记录于各 QA.md。字体为本机 Noto Sans CJK SC 系统字体（无 @font-face、无外部字体；pdffonts 仅 NotoSansCJKsc-Regular/Bold，无回退字体）。渲染脚本为本期临时脚本（/tmp/s022/render.py，未入库）；本仓 reel/render_poster.py 的未提交改动未触碰。

## 数量账

- 候选池 9（另 2 篇已发布不计；老积压 99 篇未纳入）→ 核对一致 9（0 correction）→ 编辑排除 6 → 终选 3 → 发布 3（0 重做、0 fail）。
- Reel 实数：目录 63 → **66**，README ready 行 63 → **66**；rolling run 44 → **47**；根 README.md 头部 63/44 → 66/47。
- 提交：单条 commit，仅含本期产出路径（三张 poster 的 PNG/PDF/SOURCE/QA、reel/README.md、README.md、本文件）；poster.html 与 assets/ 受既有 .gitignore 忽略仅存本地；工作区 Grok 预删的 inbox/ 等改动、research/hf_meta.jsonl、AGENTS.md、reel/render_poster.py 未触碰、未 stash、未入库。

## 下期备选

1. **2611.32649 ICLWorld**（第一备选）：若计算机使用侧的验证器附录 D 可补读、且能以 CU 110 任务为主体重呈现，"单规则评测高估遵循"值得一张；机器人半数需在画报明示为范围外。
2. **2611.34466 EgoUseBench**（第二备选）：若按"汇总损失主要是第一人称 grounding、演化特有损失集中在 Refresh–Replace / Wake-up 子类"收窄口径，可作为 F2 纠偏画报；Clarify 为 oracle 答复须带上。
3. **2611.30962 CUA-SEE**：评测方法族连续压力解除时优先；画报须带长度—难度未分层与同家族验证器。
4. **2611.20753 UIAnchor**：待 Sol 补"仅元状态"拆分消融后重议。
5. **2611.23946 How Complete**：已发布；若 research/fulltext 补齐 §5.2/§6，可在下次修订时把平衡实验数值与 Lite 构建补入画报（无需重选）。
