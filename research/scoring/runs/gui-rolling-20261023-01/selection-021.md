# selection-021 — gui-rolling-20261023-01 增量轮（日班单席）

日期：2026-11-28 · 执行模型：**glm-5.4[1m]**（实际执行模型，单席串行，不冒称提示词模板中的 Opus 5.5；无图像输入） · 仓库：cua-architecture-radar · 规则：problem-core-v1.1

## 候选池与核对（12 篇，P3/confirmed/to_l3，7 天窗口，全部未发布）

任务提示最初列了 14 个 pid；其中 **2611.20488 EVIDENT** 与 **2611.20772 DroidPrefill** 已在 selection-017 发布（reel/2611.20488/、reel/2611.20772/ 目录已入库，commit 6083c69），本班是误当旧账重复深核（inc-l2-57 对 20488、inc-l2-59 对 20772 补齐全表）。二者不得重选、不计入候选；lead 已于班中更正池为 12 篇。inc-l2-59 补齐的 Table 1（Medium+Hard 仅 +3.6/+1.8）与在库画报"＋24.6 仅 Easy split"的限定一致，在库成品无需改动。

| pid | 论文 | L2 批次 | 全文核对 | 结论 |
|---|---|---|---|---|
| 2611.23860 | MobileWeave 程序优先的依赖链接任务合成 | inc-l2-57 | 一致（§3–§5；附录 A–F 不在缓存） | **入选，发布** |
| 2611.24102 | IDEA GUI agent 步级后门审计 | inc-l2-57 | 一致（§3–§5＋统计量筛选附录节；其余附录不在缓存） | **入选，发布** |
| 2611.29847 | MobileGrail 端侧移动 GUI 护栏 | inc-l2-57 | 一致（§3–§6；附录 A–F 不在缓存） | **入选，发布** |
| 2611.23946 | How Complete Must an Environment Be | inc-l2-57 | 一致（§5.1 机制段与 §6 Lite 构建不在缓存） | 同卡同模拟器去重（让位 MobileWeave） |
| 2611.29268 | AdaptiveVPI 自适应注入攻击基准 | inc-l2-57 | 一致 | 同族重复压力＋证据边界 |
| 2611.23257 | StatePortal 深层状态测试 | inc-l2-57 | 一致 | 主体非 GUI agent（B 类） |
| 2611.32649 | ICLWorld 上下文规则学习基准 | inc-l2-58 | 一致（§4 后半与附录 D 不在缓存） | 评测方法族压力＋半数任务为机器人 |
| 2611.33760 | GlassGround 相机观测 grounding | inc-l2-58 | 一致 | 单步 grounding / offline 等级＋F3 同轴重复 |
| 2611.34232 | OS-Omni 跨平台基准 | inc-l2-58 | 一致 | 评测方法族压力 |
| 2611.34466 | EgoUseBench 第一人称演化基准 | inc-l2-58 | 一致 | 评测方法族压力＋核心归因有争议 |
| 2611.20753 | UIAnchor 两阶段解析＋meta-controller | inc-l2-59（.full.txt 未截断） | 一致 | 归因混杂＋同卡覆盖＋内部数字不一致 |
| 2611.30962 | CUA-SEE 自演化评测 | inc-l2-60（.full.txt 未截断） | 一致 | 评测方法族压力＋长度—难度混淆未解除 |

**核对零 correction**：12 篇 L2 字段（problem_tier / q1–q4 / 主卡 / 卡锚 / facts）与缓存全文逐项一致，未发现 L2 实质错误，无 C-021-N 条目，不退回 Sol。

实数复核：reel/ 目录 60 个、README ready 行 60、git 已跟踪 60（上期头部记 61/42，系 selection-020 发布 2 篇却按 58→61 记账多计 1；rolling run 实数 41 = 60 − 19）。

## 编辑判断与终选理由

**入选 3：**

- **2611.29847 MobileGrail（F4/F2 · capability · new_bottleneck；injection_defense_isolation / verifiable_execution_reward）**：库内首张"学习型运行时护栏"机制画报（README 中 护栏/guardrail/端侧 0 次出现）。核心轴"unsafe（commit 步）与 block（干预窗口）拆成两个标签"：单一 unsafe 标签要么把准备动作判违规、要么只在 commit 才拦；用 32 个后端逐步验证效果的应用把"哪一步真的违规"变成可监督、可做 RL 奖励的信号（窗口内奖励 0、漏 commit 罚两倍）。证据链完整：Table 1 同骨干 2B 提示版 64.5 EIR / 58.6 PIR / 75.7 B-FPR → SFT＋GRPO 76.2 / 5.2 / 15.7；GRPO 校时机跨 held-out 应用成立（PIR 12.7→5.9）而 EIR 增益集中 seen（+9.3 vs +3.0）；35 对 anchor–twin 上完整状态判对 22 对、去任务上下文只剩 7 对；在线 GhostEI FAS 13→3 且 TC 48→58。与在库同主卡画报（Voluntary Servitude、Harness Matters、GapLeak、SEAM 均为攻击侧/评测侧）不同轴；与 2604.04918"人工审批≠拦住"的关系是：拦截不依赖人、附反馈让 agent 继续。重复压力：environmental_injection_attacks / injection_defense_isolation 已有 4 张，故画报把重心放在护栏机制与训练信号而非注入攻击面。
- **2611.24102 IDEA（F4/F2 · capability · new_bottleneck；子卡 unassigned）**：库内无任何权重侧后门画报（后门/backdoor 0 次），是现有卡未覆盖的新威胁面（供应链：开放权重检查点干净验收通过、触发器出现才劫持）。机制轴"意图—证据支配反转"：改写指令看决策状态动不动（意图尺度）、消区域看动多大（证据尺度），各自与同一存在度下的干净律比较，任一侧即报警，存在度门控＋split-conformal 给出有限样本 FPR 上界。证据：五族 TPR@1% 均值 0.972 / 最差 0.898 vs 最佳基线 0.894 / 0.580；消融清楚——u 单独 Grounding 0.435、v 单独 Blend 0.178、可抵消的 u+v 0.485，强结果靠"任一侧"规则（max(u,v) 0.971 ≈ ρ 0.972）；干净步开销 9–10%，审计只跑在 3% 的步上。与 MobileGrail 同为 F4 防御但对象不同（模型权重 vs 运行时动作）。画报如实带上：统计量看过五族后定稿、两个盲测受害者上均非最佳（筛查 0.998 / log-ratio 0.948）、FPR 保证是边缘的、单 3B 骨干、需白盒与约 400 条干净步。
- **2611.23860 MobileWeave（F3/F1 · judgment · open_failure；exploration_driven_task_synthesis / verifiable_execution_reward）**：核心研究判断"子目标间的显式依赖本身是教会组合的训练信号"，有同轨迹数、不共享原子任务的受控对照：在 42 个"每个组成部分都能单独完成却串不成"的组合任务上，加 200 条独立目标轨迹 9.2→40.8，加 200 条依赖链接轨迹 60.1，依赖再加 19.3 点；失败类型上"子目标之间"的错误（对象绑定 75→30、交接 126→69）主要随依赖下降。与在库同主卡画报不同机制：OS-Wizard（2610.33907，教程＋原生命令采集器）与 BAGEL（2403.08140，自举示范）是数据采集/自标注，本文是任务结构合成＋指令与检查同源（K13 holds）；三个 Env OOD 基准 +8.6/+21.3/+17.6 给出跨环境证据。画报带齐：MobileGym 为 Task OOD（同模拟器）、C_P 假阳/假阴未量化、教师≠策略、缺口分组仅 42 任务、AndroidWorld 仍低于同规模模型。

**排除 9（编辑排除，不改 L2）：**

- **2611.23946 How Complete Must an Environment Be**：与 MobileWeave 同两张主卡、同模拟器 MobileGym（环境完整性三维度：奖励/数据/特征覆盖），属"同题去重"。保留 MobileWeave 的理由：问题更清楚、证据更完整（q4 fits、L1 核对点全有受控证据）；23946 的机制段 §5.1 在缓存截断、§6 MobileGym-Lite 构建缺失，头条"Lite 55.48 vs Full 51.61"只能在摘要/引言读到，路径奖励假阴性（−10.53，优势符号反转 −0.354 vs +2.475）与 F0 增益全来自未修改模板（101→128/213，未见模板 42→37）虽真实可核，但不足以支撑一张不依赖未缓存小节的画报。记为本期第一备选。
- **2611.29268 AdaptiveVPI**：判断成立（非自适应集只测下界：SnapGuard 15.9→80.6、DeAction-CUA 60.9→88.3），但 environmental_injection_attacks 已是在库第 4 张以上同族画报（Voluntary Servitude / Harness Matters / GapLeak / SEAM），机制轴（自适应攻击循环＋规则判定三层指标）与 SEAM/GapLeak 的攻击面分析相近；证据边界也重：宿主页为网站截图背景＋本地渲染弹窗（§5.1 原文"uses a website screenshot as its background"），episode 从触发页起算（C30/C33 失败条件存在），主评测单模型 Qwen3-VL-8B，检测器按回放截断评测，纳入的防御不含隔离类。记为本期第二备选。
- **2611.23257 StatePortal**：L2 已判主体不是 GUI agent——StatePortal 本身（读源码＋hook 交付动作，27.5%）是软件测试工具，CUA 收录的是 B 类部分（DeepStateBench 与合取 oracle）；GUI agent 能力证据只有 0%→10.4%（CI [4.9,16.6]），Start 有效率 30.1–50.3%。
- **2611.34466 EgoUseBench**：new_bottleneck 成立但核心归因有争议——三设置均值 CU 86.1 / Offline 64.2 / Online 63.4，Offline≈Online 说明摘要"低 26.3%"（相对降幅）主要是第一人称 grounding 损失而非执行中演化；Clarify 回复为固定 oracle 答案（R02 fails）；每条件单次运行；本地克隆站点。评测方法族第 N 次压力下不入选。
- **2611.34232 OS-Omni**："单平台强≠通用"（Linux 超人类、iOS/macOS 落后 25+）是可用的判断，但 60% 任务在自建克隆应用、跨平台工作流仅 12 条（每条 8.3 点）、Table 1 单次运行无方差，仍是评测方法族基准画报。
- **2611.32649 ICLWorld**："识别规则≠依规则行动"（规则问答 98% vs 完成 20%）与三规则版本设计（全解仅 37.8%）有价值，但 160 任务中 50 个为机器人（不在本仓收录范围），计算机使用 110 任务为自建 web/OS 应用经 UIverse 渲染，验证器细节在未缓存附录 D；且 headline 的 98%/20% 是机器人侧数字。
- **2611.30962 CUA-SEE**：自演化评测（任务/诊断/验证器共演化）机制新颖度尚可，但长度—难度混淆未解除（宏分 60.6→47.5 伴步数 27.4→39.3，未按长度分层）；验证器—人工一致率 84.0%（κ=0.640）且 pass/verifier 同为 GPT-5.5；在线评测方法族 HAL 已连续五期因同族压力排除，本期不破例。
- **2611.33760 GlassGround**：单步 grounding、EVIDENCE.md 证据等级 offline；"截图 94.8 vs 相机 48.5"与在库 text-pixels（2611.22722，文本 87.5 vs 截图 43.0）同属 F3 观测模态落差轴；相机图像由"手机全屏显示截图后手持拍摄"构造。
- **2611.20753 UIAnchor**：q4 partial——架构部件合计 +7.7（解析器 +3.4、meta-controller +4.3）小于训练贡献（GRPO 较 SFT 同管线 +15.4），L4 对比混合骨干/训练集/LSPosed 元状态（仅 UIAnchor 有该信号，F4）；内部数字不一致（L4 增益 31.5/16.6–16.7 vs 引言 20/18；MobileTask 54.9 vs 61.1 vs 测试集 51 任务）；主卡 structured_screen_observation / agent_loop_context_control 已有 Malva、CANDID 等覆盖。

**缓存缺口处理**：MobileWeave Table 2 在缓存中为扁平化文本、分组列不可靠，画报分组数字按 §4.3 正文引用；IDEA Table 1 的 13 基线逐族数值被截断，只引用正文的均值/最差族与 Table 2 变体行；MobileGrail L2 biggest_gap 中的"§6.6 微调实验"不在缓存，画报删除该引用。三处均已在 SOURCE.md 修正记录注明。

## 画报与 QA 全账

| pid | 版式 | 画布 | 终版程序化读数 | 预检调整 | 重做 | fail |
|---|---|---|---|---|---|---|
| 2611.29847 | 深蓝灰道闸时间轴＋递归状态卡＋Table 1 内嵌条＋消融/在线双栏 | 2000×2880 | contentBottom 2846 / overW·overH 0 / wide [] / clipped [] / overlaps [] / svg [] / fontOK / PDF 1 页 / 空带 0 / 远程请求 0 | 画布加高 1 次；SVG 文字修正 1 次；字体子集补全 1 次；事实修正 1 处 | 0 | 0 |
| 2611.24102 | 淡紫灰坐标纸＋审计流程图＋u–v 象限＋Table 2 热力表＋盲测/FPR 双栏 | 1800×3300 | contentBottom 3279 / 其余同上全空 | 画布调整 2 次；SVG 重排 1 次；半宽卡改全宽 1 次；字体子集补全＋补全截断句 1 次 | 0 | 0 |
| 2611.23860 | 麻布经纬管线图＋组合程序双线色＋缺口阶梯＋失败类型条 | 1600×3070 | contentBottom 3028 / 其余同上全空 | 画布调整 2 次；三个 SVG 重排 1 次；字体子集补全＋边界措辞 1 次 | 0 | 0 |

QA 方法：本模型无图像输入，不能"看图"。按姊妹仓既有脚本（/home/lingxufeng/Embodied-Harness-Daily/reel/qa-geo.js、qa-extra.js、qa-blank.py；qa-geo 的 vw/vh 常量按各画布替换后注入；本仓无同名脚本，未复制入库）在终版渲染结果上实检：qa-geo 溢出/越界、qa-extra 文字裁切/重叠/字体、qa-blank 空带，另加本地 SVG 文字重叠/越界与远程请求检查；三张终版读数全部干净，PDF 栅格复检亦无空带。三份 QA.md 均如实写"程序化实检通过、pending_visual_qa"。预检阶段的画布加高与 SVG 文字修正均在宣告终版之前，按既有惯例不计重做；如实记录于各 QA.md。字体为本地 Noto Sans CJK SC woff2 子集（pdffonts 仅 NotoSansCJKsc-Regular/Bold，无回退字体）。渲染工具为本期临时脚本（/tmp，未入库）。

## 数量账

- 候选池 12（另 2 篇已发布不计）→ 核对一致 12（0 correction）→ 编辑排除 9 → 终选 3 → 发布 3（0 重做、0 fail）。
- Reel 实数：60 → **63**；rolling run：41 → **44**（reel/README.md 新增第二十一期并注明上期头部多计 1；根 README.md 头部 61/42 → 63/44）。
- 提交：单条 commit，仅含本期产出路径（三张 poster 的 PNG/PDF/SOURCE/QA、reel/README.md、README.md、本文件）；工作区 Grok 预删的 inbox/ 等改动与 research/hf_meta.jsonl 未触碰、未 stash、未入库。
