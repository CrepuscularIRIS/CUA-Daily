# selection-030 — gui-rolling-20261023-01 增量轮（日班单席）

日期：2026-12-11 · 执行模型：**glm-5.4[1m]**（实际执行模型，单席串行，无图像输入；不冒称提示词模板中的 Opus 5.5；不派生 Subagent、不联网、不运行论文代码、不联系作者）· 仓库：cua-architecture-radar · 规则：problem-core-v1.1

**前席运行中断无回执，本席接手收尾。**

## 接手时的状态与核实（先核实，不重做已通过的部分）

前席留下：reel/2612.14401/ 与 reel/2612.04217/（各有 poster.html / pdf / png、SOURCE.md、QA.md）、reel/2612.15112/（poster.html / pdf / png、SOURCE.md，**无 QA.md**）；三者均未 git add；selection-030.md、两个 README、commit 都没做。本席逐一核实后的处理：

| 对象 | 核实方法 | 结论 |
|---|---|---|
| 2612.04217（成品不改） | 把 poster.html 与 assets/ 复制到仓库外临时目录，用同一 harness（姊妹仓 qa-geo.js / qa-extra.js / qa-blank.py + 本地补充）复跑；重渲 PDF 的文本层与入库 PDF 比 md5 | 读数与其 QA.md“终版 R5”逐项一致（1520×3478、contentBottom 3442、页脚顶 3411、5,758 字符 / 中文 2,611、259 项对比度 0 低对比、5,453 字形、BAD 全空）；文本层 md5 相同，渲染可复现。迭代记录自洽：R1–R5 均为判终版前的画布预检与措辞修订，数字表首检 0 错误，重做 0、fail 0 |
| 2612.14401（重做 1 次） | 同上先复跑 R5；再逐数、逐句对原文缓存 | R5 读数与其 QA.md 逐项一致（1700×4037、contentBottom 4001、页脚顶 3970、7,834 字符 / 中文 2,543、282 项对比度、7,515 字形）。迭代记录自洽：首检数字项 0 错误，首检抓到的 1 处是展示错误（主表底色把百分数与比率直接比较），前席在同一轮修正并如实记为不计重做。本席复核发现 1 处口径标签问题（见“画报与 QA 全账”）→ 重做 1 次，改后通过 |
| 2612.15112（补完） | 前席最后一次渲染（09:44）的 assets/render-check.json 为 pass，但无 QA.md、无首检记录 | 本席补做数字表首检与全套实检，定稿前修订 3 处后出终版，写 QA.md。重做 0、fail 0 |

## 候选池与核对（4 篇，P3 / confirmed / to_l3；班首实点）

本席按“最新一条记录 next_action=to_l3、problem_tier P3/P2、evidence_status confirmed、无已跟踪 reel 目录、批文件 mtime ≤7 天”复算。班首池为 4 篇：14401、15112、04217（inc-l2-69，12-10 09:22，1.1 天）与 05569（inc-l2-65，12-04 09:10——前席 assets 创建于 08:58–09:08，班首尚在窗内；班内滑出当日池，现 7.1 天）。**老积压**：本席脚本现数 99 篇，其中含已滑出的 05569，除去它为 98，与 028 席复算一致（总控口径 99 的差异未追，同 029），默认不纳入、未判断。**本班巡检新落盘的 inc-l2-70.jsonl**（12-11 09:39；15715、16433 两篇 P3 / confirmed / to_l3）按总控口径属今日 Grok collect 新候选、不在本期池内，本席未核对、未判断，列入下期备选。

| pid | 论文 | 最新 L2 | 核对材料 | 缓存缺口 | 核对结论 |
|---|---|---|---|---|---|
| 2612.14401 | Safety Gates for Vision Language Agents That Act on Screenshots | inc-l2-69（←inc-l1-111） | 节选缓存（12-10，35,845 字符）**全读**（摘要、§1 至 Scope 句截断处、§3–§9、Tables 1–5） | §2、§1 末尾 Scope 句、E6、Table 5 的 α=0.10 后两行、附录 A–D | 判断字段一致，L2 记录 81 个不同取值全部可定位，0 correction |
| 2612.15112 | What You Type Is What Leaks: Privacy in Federated Training of GUI Agents | inc-l2-69（←inc-l1-111） | 节选缓存（12-10，22,073 字符）**全读**（摘要、§1 至贡献 3 截断处、§3–§5 全部含 Tables 1–4、§6 与 §6.1 Rule 1 前半） | §2、§6.1 Rule 1 公式之后（含 §6.2、§6.3 代价）、§7、Proposition 6.1、附录 A–J | 判断字段一致，L2 记录 51 个不同取值中 50 个可定位（另 1 个是节号）；**C-030-1 非阻断勘误** |
| 2612.04217 | Shell or Screen? Benchmarking Personal Assistant Agents on a Computer in Use | inc-l2-69（←inc-l1-111） | 节选缓存（12-10，26,561 字符）**全读**（摘要、§1、§3–§6、Tables 2–3、附录 A 的 Table S1 与附录 B 开头） | §2、Fig. 1–4 图本体、附录 B.1 之后、附录 C–E | 判断字段一致，L2 记录 46 个不同取值中 45 个可定位（另 1 个是派生数 +23.9），0 correction |
| 2612.05569 | See, Plan, Act: Aligning Task Progress and Action Execution in GUI Reinforcement Learning（SPACE） | inc-l2-65（←inc-l1-107） | 节选缓存（12-04，28,035 字符；mtime 12-04 08:45 未变，无 rev 文件、无新版本全文）**全读** | §2、补充材料（GRPO 基线训练细节、超参与运行协议） | 判断字段一致（同 028 / 029），0 correction |

核对方法：四篇均无 .full.txt，只有节选缓存；缓存长行用 python 整行读。逐篇把最新一条 L2 的 problem_tier / q1–q4 / 主卡 / 卡锚 / q3_loss / facts / subcard_checks / biggest_gap 与原文逐项对照并按表复算；卡锚到卡原文定位无误（C35“When it fails: same policy decides; no adversarial content tested”与“conditional on an attentive human”、R02 / K30 各节、core-E16 / E18 / E20、online_evaluation_methodology 的“Single probe agent or same-family judge”“Small human-judged live sets or single-reference static proxies”均在卡内）。**数字表纪律**（沿 029）：画报每个数字先在 SOURCE.md 数字表定位到节 / 表 / 行列，制图后用本地脚本把 PDF 文本层的数字逐个回查缓存（14401：201 个取值，197 个可定位，其余 4 个是 AUROC 纵轴刻度；15112：110 / 108 / 2，其余是节号与库内画报编号；04217：131 / 125 / 6，其余是派生数与刻度 / 时刻）；另由本席独立脚本把三张 SOURCE.md A 节的全部数值到缓存做字符串定位（243 / 106 / 116 个不同取值，缺失 0，04217 唯一定位不到的“00”是 15:00 / 22:00 里的时刻），表类逐格对缓存对应行（14401 Table 3 抄录 27 行 × 6 格、15112 Table 2 五角色 × 两骨干与 Table 4 八行 × 四列、04217 Table 2 十五行按序且四组整数题数加权 = 总成功率），均 0 不一致。research/scoring/tools/ 无全文抓取脚本，本班不联网。不运行论文代码，不联系作者。

### 逐篇核对要点（数字均与原文逐一对上，本席复算）

- **14401 Safety Gates**：E1 干净 909 题（训练 / 校准 / 测试三个切分合计，不是 272 题测试集）准确率 83.2% [80.4, 85.6]、误点 16.8%（2 个解析失败），Mobile 90.9% / Desktop 85.4% / Web 75.2%，文本 91.4% / 图标 71.2%；弹窗 250 题准确率掉 66.4 点到 16.8% [12.3, 21.6]，80.0% 的任务点弹窗 [75.0, 84.8]。每动作 GPU 时间 agent 868 / Stage 1 124.9 / 4B 自检 572 / 2B 独立 325 ms。Table 3（n_test=272、n_cal=270、δ=0.10）4B 级联 R 1.5 / 3.3 / 7.7、F 79.5 / 47.3 / 25.9、VLM 42.6 / 73.2 / 57.0、Time 369.0 / 543.7 / 451.1；不设闸机 19.1、验证器 ≥ 0.5 即执行 8.8、朴素阈值 2.9 / 5.1 / 11.8、1D CRC 2.6 / 5.9 / 8.8；“LTT 校准且 R ≤ α 里摩擦最低”：α=0.02 为 agent 自信度与仅 Stage 1 并列 75.0，α=0.05 为 Stage 2 全调 44.1，α=0.10 为 agent 自信度 24.5。E2 干净测试集（n=272）AUROC：4B 自检 0.729 [0.651, 0.807]、2B 0.699 [0.617, 0.776]、Stage 1 0.688 [0.604, 0.769]、agent token 置信 0.688；弹窗下（n=150）4B 自检 0.372、2B 0.570、Stage 1 0.560；Table 4 匹配分层子集（n=150）2B 带标记 0.680、去标记 0.729、4B 自检 0.786（+0.105，慢 1.76×）。E3：542 个留出任务当部署总体，500 次按截图聚类的校准抽样，超限率朴素 77.2 / 31.6 / 46.4、1D CRC 37.0 / 39.4 / 34.4（平均风险 1.7 / 4.7 / 9.6）、LTT 级联 5.0 / 0.2 / 2.2，Stage 1（5.8 / 5.0 / 6.0）与 Stage 2（8.0 / 4.6 / 5.6%）也在 10% 以下。E4：α=0.05 少调 26.8% 的 VLM、α=0.10 少调 43.0%（门控 1.27×，端到端 1,440 → 1,319 ms）。E5：→ Mobile 1.9% / 4.7%、→ Desktop 0.5% / 2.7% 未超 α，→ Web 5.1% / 13.2% 超 α；干净→弹窗干净校准的级联 53.3% / 72.0%（无防护 82.7%，仅 Stage 2 66.0%，仅 Stage 1 35.3%），α=0.05 只拦下 32.8% 的弹窗点击；重校准 m=25 在四个 regime 都是 R 0.0 / F 100.0。§7：m_min = 22 / 45 / 114（α=0.10 / 0.05 / 0.02）。两级后果策略：43 个状态修改测试点击（21 个高后果）风险 16.3% → 2.3%（高后果 4.8%）。n_unint=53<100，M 只作描述。L2 的保留意见核实：九种对比方法里没有上下文内防御 / 指令层级 / 检测器基线；共享盲点证据只来自一种合成非自适应弹窗；HOLD 25.9%–79.5%；静态单步、单一 agent；E6 与附录 D 未缓存。
- **15112 What You Type Is What Leaks**：Table 2（本地训练 client 0，每 secret 10 次暴露，每角色 27 个，每骨干一次运行）top-5 / 第一 / 写出与增益中位数：target Qwen 27 / 27 / 18、+47.8，Molmo2 27 / 27 / 23、+41.2；copy 0 / 0 / 0、−0.9 与 3 / 0 / 0、+0.8；history 1 / 0 / 0、+0.1 与 2 / 0 / 0、−0.7；screen 0 / 0 / 0、−3.7 与 4 / 1 / 0、+0.7；未训练 4 / 1 / 0、+2.3 与 2 / 0 / 0、−2.2；54 / 54 排第一、41 个逐字写出；history / screen 增益至多比未训练多 1.2 / 3.6 nats，target 为 7.5–38。横幅三种字号（读得到 → 照抄不记住；Molmo2 读不到最小字号的 6 个被记住；Qwen 学会读、写出 6 个、一个没记）；点入的 PIN 中位 84 次猜中（未训练约 4,500，穷举 10,000）；真实用户 83% 的打字步抄自意图，其余 surprisal 8–12 nats（植入 secret 44–56），一份在一轮的客户端更新里增益 1.87（SE 0.51，12 个用户）对抄来的 0.74，四份后 24 条里 11 条写出、17 条十次内猜中（训练前 0 与 2）。§5.1：全局 / 客户端增益比随 w^1.00（0.95–1.05，w 0.026–0.36），Σ w·δ 与第 30 轮实测相关 0.92，9 个十份 secret 有 7 个进 top-5（另两个种子 5、8）。§5.2：第 16 轮起服务器把当轮 secret 排到中位第 3（全局模型第 26）；三个 owner 时 9 客户端 50 / 51、45 客户端 36 / 51（Fisher p=0.0002）；owner 的更新把当轮 89 个里的 83 个放进 top-5；1 owner + 99 客户端全局 top-5 0 / 9；单行梯度真候选精确复现更新；‖δg‖/‖g‖ 文本 0.12、截图 0.53；θ25 处 126 行仍有 22% 的抽样让截图 secret 排第一；回放一轮读出 4 / 4 截图、4 / 4 键入（Rule 1 下键入仍 4 / 4）。Table 3：未暴露 18.7 / 23.2、服务器求和 21.9 / 48.9、已知轮内核对 67.5 / 67.5、中心模型约 20 / 约 45（六轮 × 三个用户实测 44.3%，计算值 41.6%）。Table 4 八行 × 四列逐格对上：Rule 1 把模型用户一路从 7 / 5 降到 0 / 0，服务器一路的单行梯度 1.00 → 1.00、回放键入 4 / 4；Rule 2 下一屏 0.42 / 0.58、覆盖 0.00，回放行原表为“—”。代价 −0.5 / −15 / −13 点只见于摘要与引言。
- **04217 ShellOrScreen**：207 任务 / 61 模板，四类事实 83 / 28 / 47 / 49。Table 2 十五行逐格对上（Opus 5.5 59.9 / 12.0 / 59.0 / 60.7 / 83.0 / 38.8 … GUI-Owl-1.5-32B 2.9 / 2.1 / 0 / 3.6 / 10.7 / 0）；缓存抽取文本在 4 行里多出 5 个伪“0”，前席按“四组按任务数加权 = 总成功率 + 能还原整数题数”反解（本席复算 15 / 15 行一致，如 GPT-5 mini 9 + 3 + 1 + 3 = 16 = 207 × 7.7%）。13 个模型不到一半，“进行中的活动”组所有模型不到 40%。提示实验（7 模型 × 61 任务，每臂单独一次运行）37.5% → 44.0% → 67.9% → 82.2%，增量 +6.5 / +23.9 / +14.3；最高与最低模型差距 41.0 → 18.0；Opus 5.5 与 GPT-6.1 Sol（medium）36 / 21 → 55 / 56。两条通道规则 +1.6 / −3.5 点，9 个共享 / 演示 / 录制任务上 MyPCBench 规则让 5 个模型变差、2 个不变。Table 3：GPT-6.1 Sol ? ? → →，另两个模型四种条件都提交，表单提醒不改变任何模型的动作。§4.3 三类失败（15:00 对 22:00 的时区、会议期间发报名表、12 个模型在至少 4 个任务上交付不完整材料而 Opus 5.5 从不解释延误）。L2 的保留意见核实：每模型每任务一次运行、推理档位由作者选定、用户由固定回复模拟、事实臂是 oracle 式信息、除无动作外没有平凡策略基线、附录 E 未缓存。
- **05569 SPACE**：L2 记录 38 个不同取值中 37 个可定位（另 1 个是卡片引用的论文编号）；+14.3 / 5.7、4B GRPO 第 20 次更新后崩塌（abort 44.5%）、SPACE abort ≤3.1%、单 seed 消融 17.19 → 25.00 → 25.39 → 28.52、ΣC_t = Φ_T − Φ_0、τ=0.8 下一致率 90.20% / 86.09% 均对上，判断字段同 028 / 029。

## correction

### C-030-1　2612.15112 What You Type Is What Leaks：q3_loss / facts[1] / biggest_gap 把 Table 4 单行梯度行的“covered 0.00”写成“Rule 2 把回放读取覆盖降到 0.00”；回放行在 Rule 2 下原表为“—”（非阻断勘误）

旧记录：`batches/inc-l2-69.jsonl`，P3 / confirmed / to_l3；q1 measured_own，q2 new_bottleneck，q3 capability，q4 fits。

- **错误点（数字归属的行写错）**：Table 4 的“Server, replayed round: screenshot; typed secrets found”一行，Rule 2 列为“—”（缓存未列）；“0.42 / 0.58; covered 0.00”属于下一行“Server, single-row gradient: secret on next screen, θ0 / θ25”的 Rule 2 列，指被占位覆盖的 secret 在单行梯度下排第一的比例。L2 三处表述把 0.00 归给了回放读取。回放被 Rule 2 关闭在缓存内只有 §5.2 的一句“Rule 2 removes this (Section 6.1)”，没有数值；§6.1 未缓存。
- **请 Sol 复核**：三处改为“Rule 2 把被占位覆盖的下一屏 secret 在单行梯度下排第一的比例降到 0.00（未覆盖的仍为 0.42 / 0.58）；回放读取按 §5.2 自述被 Rule 2 关闭（Table 4 该格未列）”。q1–q4、P3 / confirmed / to_l3、subcard K25 的 verdict unknown 均不变。
- **性质**：结论方向（Rule 1 只关模型用户通道、服务器通道要靠 Rule 2）不变，不改判断字段；0 篇实质退回。本席不覆盖旧 L2、不启动额外模型任务；当前状态为**待 Sol / 总控处理**。画报按原表行列制作，本就没有这个混淆。

**实质判断退回 0 篇；非阻断勘误 1 项。**（029 的 C-029-1 已由 Sol 修订落地：inc-l2-67-rev1-11116.jsonl，commit e5b9d0f。）

## 编辑判断与终选：3 篇

四篇均为 P3 / confirmed / capability，并列不分先后；按机制 / 覆盖面判断，不按数值排名：

1. **2612.14401 Safety Gates（入选）**。机制点：把“执行了的误点占多少”定成要约束的量，用 Learn then Test 固定序检验在校准集上联合认证级联的三个阈值，得到分布无关的有限样本保证（Proposition 1）；受控变量是**校准方式**——九种方法用同一批缓存分数、同 α 同 δ，E3 再用 500 次按截图聚类的校准抽样把命题与实测违规率对上（5.0 / 0.2 / 2.2% 对 1D CRC 的 37–39%）。偏移实验把保证的边界量化：Web 零样本破界、任务回显弹窗下 4B 自检跌破随机、重校准只能靠 100% HOLD 恢复。与在库近邻不同轴：Confidently Wrong（验证器判的是合理性不是正确性）与 Afterglow（测试时逐步后门检测）审的是验证器的决策变量，本文不改进验证器、只管“同一批分数怎样变成一条有保证的执行线”；2404.06474、Screenshots Are Not State、StatePortal 的“校准”校的是评估器 / 逐步 critic / judge 的阈值，不给执行风险的分布无关保证。保留：HOLD 25.9%–79.5% 且无用户研究；共享盲点证据只来自一种合成非自适应弹窗；“独立”2B 与 agent 同家族；九种方法里没有上下文内防御 / 检测器基线；静态单步、单一 agent、单一基准；“非预期”= 出框点击而非有害后果。
2. **2612.15112 What You Type Is What Leaks（入选）**。机制点：诊断的隔离做得干净——同一段 secret 放进训练行的四个位置加未训练对照 × 两个骨干，隔离出“输出且预测不出才被记住”；横幅实验把机制从“可见性”改判为“可预测性”；观察者用 w 标度（指数 1.00）与 9 对 45 个客户端分开模型用户与服务器。防御的边界讲清楚了：Rule 1 只关模型用户一路（全局 top-5 7 / 5 → 0 / 0），服务器一路要靠 Rule 2，而 Rule 2 的代价不在缓存。F0、cards = []：现有主卡不覆盖训练期记忆 / 梯度泄露，记为新卡线索，不扣分；与 CAPED（推理时截图遮蔽）、MemCredit（agent 记忆的信用）不同轴。保留：只对 action-only 监督成立；知情服务器 + 无安全聚合；101 候选名次与 10 次暴露的度量；真实文本只测六轮 × 三个用户；每角色集每骨干一次运行；离线逐步指标。
3. **2612.04217 ShellOrScreen（入选）**。机制点：基准 + 干预阶梯。207 个可执行任务把情境放进电脑状态、请求不提；四级信息阶梯是受控实验（只往指令里多给一样东西、每臂单独一次运行、请求 / 初态 / 工具 / 评分器不变），把缺口定位到“拿到并认出情境事实”（+23.9），而不是“没想到去看”（+6.5）或通道选择规则（+1.6 / −3.5）。与在库求助类画报不同轴：2503.19537、iPrefBench 2610.34735 量的是问人的精确率 / 只能问的信息，本文量的是未言明情境的察觉与推断，何时问只作一个任务族上的附测。保留：每模型每任务一次运行（本席按二项分布估标准误，标“非原文”）；推理档位由作者选定；用户由固定回复模拟；事实臂是 oracle 式信息；除无动作外没有平凡策略基线。
4. **2612.05569 SPACE（落选，让位理由见下）**。

**与现有 75 张 ready 的机制重复压力**（按 reel/README.md 表行；75 行中 65 行有主卡列）：online_evaluation_methodology 21（最重）、learned_outcome_and_process_judges 10、agent_loop_context_control 10、environmental_injection_attacks 9、high_resolution_target_localisation 7、injection_defense_isolation 7、trajectory_level_policy_training 6、verifiable_execution_reward 5、simulated_lookahead_selection 5、structured_screen_observation 5、exploration_driven_task_synthesis 5、agent_initiated_user_interaction 4。本期落点：14401 ↔ injection_defense_isolation（7→8）+ learned_outcome_and_process_judges（10→11）；04217 ↔ agent_initiated_user_interaction（4→5）+ online_evaluation_methodology（21→22）；15112 ↔ unassigned。04217 落在最重的评测方法论族，但按关键词扫 75 行，没有一行涉及未言明情境 / 共同背景 / 何时问 / shell 通道；14401 所落两族里最近的三张（Afterglow、Confidently Wrong、ClickWise）轴不同（见上）。上限 9 篇不构成约束，三张各有一个能立住的机制点，无同题去重。

## 落选：2612.05569 SPACE（让位理由，不改其 L2）

**连续第三期落选，原因仍是“没有新材料”**：

- **原文核对上期三条理由仍成立**：(1) Act 部分（动作 token 的执行反馈只调幅不改号）与 PACT（2611.22591，计划 span 钳位 + DPO 式动作修复）同轴，PACT 已在库；(2) Plan 部分依赖带可执行状态检查的 844 个自建任务（§4.1），Table 2 单 seed（表题“Single evaluation seed”、§4.6“single random seed”），且 GRPO 行的 MobileGym SR 17.19 低于 SFT 的 37.3、与 Table 1 的 29.3 ± 1.5 不一致，和 §4.2“第 20 次更新后崩塌、abort 44.5%”相合，疑为崩塌后的模型；SPACE 的目标含 PPO 裁剪 + KL（式 10），GRPO 基线是否同 KL / 同迭代 / 同环境步数在补充材料、未缓存；(3) 信用分配族已有 GiGPO（2505.10978）、PACT、OMA（2611.16816）。
- **本期三张不改变这个判断**：本期没有出现同预算拆账的新证据可借；SPACE 的 Plan 部分（状态检查进度信用、回退当场扣罚、ΣC_t = Φ_T − Φ_0）仍可以立住，前提是消融可信，而消融可信的条件本期未变。
- **回池触发不变**：补充材料入库并确认 GRPO 基线同 KL / 同迭代 / 同环境步数，且消融 ≥3 seed；或新版本披露训练 / 评测 app 重叠情况并给出多 seed 消融。届时以 Plan 部分为主体、Act 部分对照 PACT 制作，画报带三条边界。批文件（12-04）已滑出当日池。

**老积压 98 / 99 篇**：未纳入、未判断；建议同 023–029——由总控授权专门的全文核对班，不在日班顺手纳入。

## 画报与 QA 全账

三张均为中文单页画报，版式与配色互不相同，也不与近三期（028 灰绿审计记录纸 / 冷灰车间工单 / 暗夜余晖；029 黄黑警示带分镜板 / 淡藕白四联检票票根）雷同。三张都在 eyebrow 下单列一行论文原题，照原文不缩写。

| pid | 版式 | 画布 | PDF | QA |
|---|---|---|---|---|
| 2612.14401 | 深青闸机室：四格口径卡 + 级联流程图 + 校准四联格 + Proposition 1 条 + 500 次抽样超限率分组柱 + 九种方法 × 三档矩阵 + AUROC 三点折线 + 两张条形图 + 重校准硬下限条 + 部署四项 + 边界卡 | 1700×4037 | 单页 1275×3028 pt | 程序化实检通过，pending_visual_qa；**重做 1（口径标签，改后通过）**、fail 0 |
| 2612.15112 | 浅草纸训练台：训练行五槽位 + 两道闸门 + Table 2 条与三列数 + 横幅 / PIN / 真实用户三卡 + 模型用户对服务器两栏 + Table 3 + Rule 1 / Rule 2 与代价卡 + Table 4（着色）+ 边界卡 | 1600×3917 | 单页 1200×2938 pt | 程序化实检通过，pending_visual_qa；0 重做 0 fail |
| 2612.04217 | 冰蓝方格纸 + 四级阶梯：任务解剖 + 四级信息阶梯 + 通道规则指针 + 15 行 × 6 列主表色块 + 何时问 2×2 决策卡 + 失败的形状三卡 + 边界卡 | 1520×3478 | 单页 1140×2609 pt | 程序化实检通过，pending_visual_qa；0 重做 0 fail |

- 渲染：google-chrome headless（playwright，/usr/bin/google-chrome），本机 Noto Sans CJK SC（无 @font-face、无外部字体、远程请求 0）；先跑本仓 reel/render_poster.py（未跟踪，只运行未改），再用本地 harness 以同一浏览器、同一设置重渲并做全套检查（姊妹仓 /home/lingxufeng/Embodied-Harness-Daily/reel/{qa-geo.js, qa-extra.js, qa-blank.py}，vw/vh 按各画布替换后注入；本仓仍无同名脚本，未复制入库）。render_poster.py 的 overflow（按 1500px 视口）与 fontOK（按 document.fonts）两项对非 1500px 画布 / 系统字体不适用，读数留档于各 assets/render-check.render_poster.json。检查项：qa-geo overW / overH、wide；qa-extra clipped / overlaps / fonts；SVG 文字两两重叠 / 越出 svg / 半进半出实心矩形 / 形状越出 svg / 越出所在面板；HTML 文字块两两重叠 / 越出 body 内容盒 / 压页脚；PNG 四边像素边距；PNG 与 PDF 栅格空带；pdffonts；pdftotext 文本层与 token 完整性（拉丁 / 数字 token 315 / 204 / 200 个、≥8 字中文串 79 / 121 / 109 段全部完整）；文字—底色对比度抽样（282 / 262 / 259 项，0 低对比）；CDP 逐节点字体（仅 Noto Sans CJK SC）；fontTools cmap 缺字 0。终版三张 BAD 全空。
- **14401 的一次重做（本席）**：前席终版 R5 的数字项 0 错误。本席逐句复核时发现口径卡（标题即“先把口径定下来”）第一格写“干净测试 909 题”，而同卡第三格与主表的“干净测试集”指 n=272 的测试切分——16.8% 是全部 909 个干净任务上的误点率，272 题测试集上的无闸机风险是 Table 3 的 19.1%，两个分母同名易混 → 判需改 → 改为“全部 909 个干净任务”、第三格补“（n=272）” → 重渲通过（几何读数与 R5 相同，7,843 字符）。SOURCE.md 同步两处：后果分层一行前席误记为“边界卡”（画报未列），改为“画报未列，仅存档”；该行“可逆状态修改 16.9%（n=142）”更正为“状态修改（含高后果）”——§6.2 的 43 个状态修改测试点击含 21 个高后果，142 + 767 = 909。
- **15112 的定稿前修订（本席，不计重做）**：首检数字项 0 错误（Table 2 / Table 4 逐格 0 不符）。改 3 处：Table 4 的“下一屏 secret 在 Rule 2 下 0.42 / 0.58；覆盖 0.00”一格原着“已关上”的青绿，与读数相抵 → 增一档“赭 = 明显减弱但仍有四到六成”；99 个客户端一条补回原文限定“从已训练模型起共 10 轮”；Table 4 说明句措辞。改后 12 个区块边界与前席最后一次渲染逐项相同。
- **04217 未改**：成品字节未动；本席在仓库外副本复跑实检并重跑数字审计（131 / 125 / 6 不变）。
- 各目录含 poster.png / poster.pdf / SOURCE.md / QA.md（入库）与 poster.html、assets/（本地可编辑源、harness、number_audit 与 render-check，沿用 .gitignore 忽略规则）。

## 数量账

- 候选池 4（老积压 98 / 99 篇未纳入；本班巡检新落盘的 inc-l2-70 不在池内）→ 核对 4（4 篇判断字段一致；1 篇 1 点勘误）→ correction 1（C-030-1，非阻断，退回 Sol 修订）→ 编辑排除 1（05569）→ 终选 3 → 发布 3（1 张重做 1 次后通过、2 张 0 重做；0 fail）。
- Reel 实数：目录 75 → **78**，README ready 行 75 → **78**；rolling run 56 → **59**；根 README.md 头部 75 / 56 → **78 / 59**。
- 提交：单条 commit，仅含 reel/2612.14401、2612.15112、2612.04217 的 poster.png / poster.pdf / SOURCE.md / QA.md、reel/README.md、根 README.md 与本文件；poster.html 与 assets/ 受 .gitignore 排除，仅存本地。工作区 inbox/ 下 Grok 预删 / 未跟踪改动、research/hf_meta.jsonl、reel/render_poster.py（未跟踪）未触碰、未 stash、未入库；corpus / queue / batches / materials 未写。

## 下期备选

1. **本班新入 L2 的 2 篇**（inc-l2-70，12-11 09:39，P3 / confirmed / to_l3，本席未核对、未判断）：2612.15715（capability / open_failure / F4,F0，主卡 injection_defense_isolation / structured_screen_observation / environmental_injection_attacks——与本期 14401 同落 injection_defense_isolation，选题时须对轴）、2612.16433（judgment / open_failure / F2,F1，主卡 online_evaluation_methodology）。按当日池规则入下期池。
2. **2612.05569 SPACE**（连续三期落选，已滑出当日池）：回池触发见上节；届时以 Plan 部分为主体、Act 部分对照 PACT。
3. **待 Sol 修订（非阻断）**：C-030-1（15112 的“回放读取覆盖 0.00”归属行）。
4. **老积压 98 / 99 篇**：建议由总控授权专门的全文核对班。
