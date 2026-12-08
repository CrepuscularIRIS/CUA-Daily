# selection-028 — gui-rolling-20261023-01 增量轮（日班单席）

日期：2026-12-08 · 执行模型：**glm-5.4[1m]**（实际执行模型，单席串行，无图像输入；不冒称提示词模板中的 Opus 5.5；不派生 Subagent、不联网、不运行论文代码、不联系作者）· 仓库：cua-architecture-radar · 规则：problem-core-v1.1

## 候选池与核对（4 篇，P3/confirmed/to_l3，批文件 mtime 7 天内，git 已跟踪的 reel/<pid>/ 均不存在）

本席按"最新一条记录 next_action=to_l3、problem_tier P3/P2、evidence_status confirmed、无已跟踪 reel 目录、批文件 mtime ≤7 天"复算，池恰为 4 篇：07265、07560（inc-l2-66，12-07 09:16，1.0 天）、05569、05190（inc-l2-65，12-04 09:10，4.0 天）。**2611.20488 EVIDENT / 2611.20772 DroidPrefill 已在 selection-017 发布，不计入**。上一期（027）池内 5 篇已由总控 park（f6f2028），批文件亦已滑出 7 天窗口。**老积压**：本席复算 >7 天未发布 to_l3 为 98 篇（总控口径 99，027 复算亦为 98；差异未追），默认不纳入、未判断，理由同 023–027。本仓今天的 Grok collect 新候选仍在入库流程、未进 L2，不在池内。

| pid | 论文 | 最新 L2 | 核对材料 | 缓存缺口 | 核对结论 |
|---|---|---|---|---|---|
| 2612.07265 | Confidently Wrong：grounding verifier 合理性偏差审计 | inc-l2-66（←inc-l1-108） | 节选缓存（12-07，28,791 字符）**全读**（摘要、§1、§3.1–3.4、§4.1–4.2 开头、§5.1–5.5、§6、Tables 1–4） | §2、§4.2 训练细节以后、§4.3、补充材料 Tab. 17–19 | 判断字段一致，0 correction |
| 2612.07560 | CORA：独立修复 agent | inc-l2-66（←inc-l1-108，L2 由 P2/asserted 改判 P3） | 节选缓存（12-07，30,207 字符）**全读**（摘要、§1、§3.1–3.3 开头、§4.1–4.5、§5、Tables 1–5；Table 4 本体与 Fig. 1–6 只有正文描述） | §2 相关工作、§3.3 末尾、§4 末尾 | 判断字段一致，**C-028-2 非阻断勘误**（biggest_gap 增益区间漏 BFCL +2.0） |
| 2612.05569 | SPACE：See–Plan–Act 信用分配 | inc-l2-65（←inc-l1-107） | 节选缓存（12-04，28,129 字符）**全读**（摘要、§1、§3.1–3.4、§4.1–4.6、§5、Tables 1–2） | §2、补充材料（GRPO 基线训练细节） | 判断字段一致，0 correction |
| 2612.05190 | Afterglow：视觉证据持续性后门检测 | inc-l2-65（←inc-l1-107） | 节选缓存（12-04，32,514 字符）**全读**（摘要、§1、§3、§4.1–4.2、§5.1–5.4、§6、Tables 1–4） | §2、§5 开头一段、附录、Fig. 1–8 | 判断字段一致，**C-028-1 非阻断勘误**（subcard C34 基线 AUROC 范围与 q3_loss 泛化） |

核对方法：四篇均无 .full.txt，只有节选缓存；缓存长行用 python 整行读（wrap 后逐行核对）。逐篇把最新一条 L2 的 problem_tier / q1–q4 / 主卡 / 卡锚 / q3_loss / facts / subcard_checks / biggest_gap 与原文逐项对照并按表复算。research/scoring/tools/ 仍只有 cut_l1.py / l1_check.py，无 radar_fulltext.py，本班不联网。不运行论文代码，不联系作者。

### 逐篇核对要点（数字均与原文逐一对上，本席复算）

- **07265 Confidently Wrong**：Table 1 接受率——真值 93.4（文本 96.7 / 图标 87.9）、次注意力峰 84.3（81.5 / 87.0）、跨 grounder 63.4（64.5 / 62.4）、邻域扰动 52.3（53.2 / 51.4）、全部错误 64.7（65.3 / 64.0），margin 9.1 / 15.2 / 0.9；DiD 14.3（95% CI [7.5, 21.2]，bootstrap p<1e-4），配对 13.8 vs 0.0（差 13.8，CI [5.3, 22.6]）。Table 2 V_miss(0.5)：GUI-Actor 21.1、GUI-AIMA 13.5（CAD 9.2）、UGround 38.5、OS-Atlas 40.4、UI-TARS 53.8、Pooled 36.6；7,905 条预测 = 2,792 正确 + 5,113 错误。Table 3：现成 0.770 / 0.870 / 0.782 / 36.6 / 0.201 → 本文 0.801 / 0.904 / 0.853 / 86.1 / 0.174 / +1.83；DeLong p=3.4e-5；τ=0.5 FRR 22.1% / accept-accuracy 75.4%，τ=0.9 96.0 / 46.1 / 88.0；ECE 0.068→0.047；文本 0.915 / 图标 0.829；ScreenSpot-v2 零样本 0.826。§5.3 最自信一半 zoom-consistency 0.567、verifier 0.765（0.739–0.785）、一致性 0.728–0.757、按一致性切分自己最自信 1/4 掉到 0.496。§5.4 Table 4：61.54 → m=4 63.19（+1.64，40 / 14，p=5.4e-4）→ 扩池 63.38（+1.83，44 / 15，p=2.0e-4），oracle 72.11（+10.56）；同 gate 现成 −0.70、易负例 +0.13；τ∈[0.5, 0.95] +1.33～+1.96。§5.5 三种负例组成 0.9003–0.9038；易负例控制 0.847、接受次峰 62.7% vs 20.1%；§3.4 零样本 InternVL2.5-8B 0.643；§4.1 约 7,550 生成候选、2,920 进混合、8,440 训练对。注记：§5.4 "预设 τ=0.9 yields +1.64"对应 m=4 行，headline +1.83 是扩池行；hurt 定义为"正确基线被改成错"，L2 写"误拒仍在"属措辞，非错误。
- **07560 CORA**：Table 3（executor 冻结、同 token）AppWorld 46.1 / 48.1 / 49.2 / 50.4（≈300k）、BFCL 68.6 / 69.5 / 69.9 / 70.6（≈225k）、WebArena 40.0 / 42.6 / 44.4 / 46.7（≈296k）、OSWorld 49.1 / 51.6 / 54.0 / 56.4（≈826k）；本席复算 vs Editor +1.2 / +0.7 / +2.3 / +2.4，vs Exec +4.3 / +2.0 / +6.7 / +7.3。Table 5 WebArena（ID 812 / OOD 764）ID All：Executor 40.0、editor 44.4、w/o Locate 44.9、w/o Generate 43.7、w/o Anticipate 44.4、full 46.7；OOD：40.2 / 42.6 / 43.2 / 41.4 / 42.0 / 45.0。§4.4 Always propose 51.1%@430k vs 50.4%@300k；Table 4(a) 334k、有害 6.0% vs 300k、4.0%；Table 4(b) 42.1%→50.6%（正文）；Table 2 无匹配 45.3 / 54.9 → 全 46.7 / 56.4、Regret 0.094→0.080；§4.1 Qwen2.5-14B GRPO + Qwen3-8B 修复 agent、WebArena Qwen3-VL-4B、OSWorld GUI-Owl-1.5-4B；Table 1 OSWorld 48.2→56.4 含蒸馏。
- **05569 SPACE**：Table 1（AndroidWorld Pass@1 / MobileWorld / MobileGym SR / MobileGym++ SR）4B：SFT 33.3 / 17.9 / 25.9 / 15.0 → GRPO 28.4 / 4.3 / 17.2 / 9.9 → SPACE 50.3 / 17.4 / 27.5 / 21.9；9B：SFT 72.8 / 37.6 / 34.9 / 40.9 → GRPO 73.3 / 31.6 / 38.2 / 40.5 → SPACE 78.2 / 40.5 / 45.6 / 42.2；本席复算四基准均值增益 14.32 / 5.73（摘要 14.3 / 5.7）。§4.2 GRPO 第 20 次更新后崩塌、abort 44.5%，SPACE ≤3.1%；§4.3 失败轨迹进度锚点正优势率 53.3% / 41.4%，回退锚点负优势率 62.0→99.4% / 37.8→97.8%；§4.4 τ=0.8 一致率 90.20% / 86.09%、覆盖 77.90% / 81.74%；Table 2（单 seed）GRPO 17.19 / 30.11 / 11.63 / 25.13 → w/o progress 25.00 / 38.03 / 15.81 / 29.95 → w/o action 25.39 / 38.02 / 18.60 / 29.57 → 全部 28.52 / 42.33 / 25.12 / 37.52；§4.1 G=8、λ=3.0、ρ=0.8、κ=0.25、τ=0.8，844 任务 / 52 app / 276 多 app，MobileGym++ 与 SFT 数据同引 [54]；式 5 ΣC_t=Φ_T−Φ_0；式 10 PPO 裁剪 + KL。
- **05190 Afterglow**：Table 1 Afterglow AUROC 15 设置 0.964–1.000、TPR 83.0–100.0、FPR 0.7–5.0；Table 2 消融 full 0.983（TPR 89.7、FPR 1.8）/ w/o suppression 0.711 / w/o bound 0.951 / w/o calibration 0.753 / pixel dimming 0.688；Table 3 九个后门 agent AUROC 0.987–1.000；Table 4 原始 0.993 / 0.995 / 0.975 → 注意力正则 0.996 / 0.998 / 0.979 → VEP 正则 0.814 / 0.780 / 0.851（ASR 94.5→96.0、99.5→97.0、90.5→88.5）；§5.1 Γ={0.1, 0.01, 0.001}、q=98、200 个干净步。本席按 Table 1 逐设置复算相对最强基线的增益（见 C-028-1）。

实数复核（写新值前）：git 已跟踪 reel/<pid>/ 目录 70、文件系统 reel/ 目录 70、reel/README.md 成品表 ready 行 70，三处对齐；根 README.md 头部 70 / 51。

## correction

### C-028-1　2612.05190 Afterglow：subcard C34 把基线 AUROC 写成"多在 0.1–0.76"，漏掉同为一致性类的 IBD-PSC（14/15 设置 0.861–0.994）与 CleanSight 的 1.000；q3_loss"消除了阻塞损失"随之泛化（非阻断勘误，退回 Sol 修订措辞，保留旧记录）

旧记录：`batches/inc-l2-65.jsonl`，P3 / confirmed / to_l3；q1 measured_own，q2 open_failure，q3 capability，q4 fits。

- **错误点 1（paper_evidence 范围）**：subcard C34 第一条写"Table 1 中一致性 / 注意力基线 AUROC 多在 0.1–0.76（STRIP AC-RAE 0.473、TeCo 0.395–0.689、CleanSight 0.43–0.76）"。Table 1 实况：TeCo 全距 0.109–0.697（0.395–0.689 只是 RAE 两列）；CleanSight 0.430–1.000（SS-Blended 为 1.000，与 Afterglow 并列）；STRIP 0.337–0.905；SCALE-UP 0.072–0.894；**IBD-PSC（§5.1 明列为四个一致性检测器之一）0.660–0.994，15 个设置里 14 个 ≥0.86，只在 SS-VT 掉到 0.660**；触发搜索类 SentiNet 0.546–0.995、CD 0.670–1.000。作者正文亦写"even IBD-PSC performs poorly on SS-VT"（§5.2）。
- **错误点 2（q3_loss 泛化）**：q3_loss 写"消除了'GUI 上无可用的测试时后门检测'这一阻塞损失"。本席按 Table 1 复算 Afterglow 相对各设置最强基线的 AUROC 增益：AITZ +0.040 / +0.066 / +0.007 / +0.056 / +0.135，AC +0.010 / +0.049 / +0.003 / +0.083 / +0.076，SS +0.005 / +0.037 / 0.000 / +0.001 / +0.135——**6 个 ≥0.05、4 个 0.01–0.05、5 个 <0.01**；"best or joint-best in every setting"成立，但"现有检测都失效"只对 STRIP / TeCo / SCALE-UP 与两种注意力检测器成立。基线在标定阈值下的 TPR / FPR 未报告，工作点上的差距无法比较。
- **请 Sol 复核**：C34 第一条 paper_evidence 改为"STRIP 0.337–0.905、TeCo 0.109–0.697、SCALE-UP 0.072–0.894、CleanSight 0.430–1.000、PurMM 0.078–0.983 失效或不可靠；IBD-PSC 14/15 设置 0.861–0.994、SS-VT 0.660"，verdict 可维持 holds 但须写明"部分基线仍有效"；q3_loss 改为"相对最强基线 AUROC 增益 0～+0.135（6/15 ≥0.05、5/15 <0.01），SS-VT 类点击触发与注意力正则化下仍最佳"。q1–q4、P3 / confirmed / to_l3 不变。
- **性质**：证据范围与措辞泛化，不改变判断字段；0 篇实质退回。本席不覆盖旧 L2、不启动额外模型任务；当前状态为**待 Sol/总控处理**。画报按收窄口径制作。

### C-028-2　2612.07560 CORA：biggest_gap 的"相对 executor 的 +4.3～+7.3"漏了 BFCL 的 +2.0（非阻断勘误）

旧记录：`batches/inc-l2-66.jsonl`，P3 / confirmed / to_l3；q1 measured_own（L1 asserted → L2 改判），q2 open_failure，q3 capability，q4 fits。

- Table 3 四设置相对 executor 的增益为 +4.3 / **+2.0** / +6.7 / +7.3（AppWorld / BFCL / WebArena / OSWorld），L2 biggest_gap 写"+4.3～+7.3"把 BFCL 排除在区间外；"约三分之二可由同数据的 editor 取得"成立（editor 占 72% / 65% / 66% / 67%，本席复算）。
- **请 Sol 复核**：区间改为"+2.0～+7.3"。其余（含 L2 的 facts、7 条 subcard_checks）与原文一致；档位不变。

**实质判断退回 0 篇；非阻断勘误 2 项。**

## 编辑判断与终选：3 篇

四篇均为 P3 / confirmed；q3 上 07265 为 judgment、其余三篇为 capability，并列不分先后。按机制 / 覆盖面判断：

1. **2612.07265 Confidently Wrong（入选）**。机制：一个"正确性钉死、只动合理性"的受控探针把 verifier 的两种错法分开量；文本 / 图标 margin 的 DiD 把失效定位到"对的和错的长得像"；零样本对照 + 只换负例的 matched control 把缺陷归因到监督；并指出自参照可靠性信号在自己最自信的子集里失去分辨力。对准本仓核心问法"提升 / 信任来自哪里"用在验证器自身。GUI 原生（ScreenSpot-Pro 专业软件），证据硬（逐 grounder / 逐领域、bootstrap CI、按截图分折、零样本迁移）。保留：离线 +1.83、hurt 15、图标 0.829 不对称、Tab. 17–19 未缓存。
2. **2612.07560 CORA（入选）**。机制：先量前提（易错状态上 57.9% 的候选池无经验证的有益候选），再把"修复"做成独立 agent（Locate 学修复过程的可达收益 / Generate 生成池外动作 / Anticipate 预判相对默认的终端增益与风险），监督是同一快照分叉的配对续跑终端效用差；受控比较把 critic / editor 用同一套数据训练并同 token 预算，独立 Generate 的净增 +0.7～+2.4 如实呈现。库内无"生成 vs 选择"的修复机制画报。GUI 证据为 WebArena / OSWorld（AppWorld / BFCL 为工具调用），headline 含蒸馏，均作边界。
3. **2612.05190 Afterglow（入选，按 C-028-1 收窄口径制作）**。机制："看哪里"分不开触发步与干净步、"要多看一眼才够"分得开——对截图注意力加 log γ 抑制，看动作证据相对无截图基线的对数似然增益是否持续；白盒、需约 200 个干净步校准。与 021 的 IDEA（权重侧参数化后门的离线审计：意图反事实 + 区域因果审计 + conformal）同一威胁面，但部署点（执行前逐步检测 vs 部署前权重审计）、探测通道（注意力抑制下的证据持续性 vs 意图反事实）与信号均不同，是库内第一张"测试时逐步后门检测"。画报带齐：相对最强基线增益 6/15 ≥0.05、5/15 <0.01；VEP 正则化自适应攻击 0.78–0.85 且未报固定 FPR 下 TPR；仅 7B 开放权重。
4. **2612.05569 SPACE（落选，让位理由见下）**。

**与现有 70 张 ready 的机制重复压力**（按 reel/README.md 表行含第二主卡计）：online_evaluation_methodology 20 行（28.6%）、learned_outcome_and_process_judges 9、agent_loop_context_control 9、注入族 11（EIA 8 / IDI 6，去重 10；14.3%）、high_resolution_target_localisation 5、verifiable_execution_reward 5、structured_screen_observation 5、trajectory_level_policy_training 4、simulated_lookahead_selection 3。本期三张各落点：07265 ↔ LOAPJ（9→10）+ SLS（3→4）+ HRTL（5→6）；07560 ↔ SLS（→5）+ TLPT（4→5）；05190 ↔ IDI（6→7）+ EIA（8→9）。无一张落在最重的评测方法论族（20 行）。

**轴差异（总控点名的两处）**：
- *07265 与在库 verifier / judge 类*：SGV（2507.11662）是"轨迹验证器太爱点头"的判决宽松 + 先写"该怎么做"再判的提示级干预；EgoUseBench（2611.34466）的 Clarify 是 oracle 回复的评测设置，不涉及验证器；MemCredit（2611.15600）是记忆效用归因（配对重放给每条记忆记 signed credit）；ScrapeBench（2611.11306）是合规行为（检查 vs 合规）；Screenshots Are Not State（2611.39728）是验证该放在哪一步。07265 的轴是**验证器的决策变量**——它学到的其实是视觉合理性而非正确性，用"固定标签、只动干扰"的探针证明，并只换负例修复；F2 族内与上述各张不同题。
- *05569 与在库 RL 类*：见下节——一半同轴（Act ↔ PACT），一半不同轴但依赖可执行状态检查且有未解混淆。

## 落选：2612.05569 SPACE（让位理由，不改其 L2）

- **一半同轴**：Act 部分把 plan token 与 action token 的优势分开、用冻结 rollout 策略自判"动作是否完成计划"调幅（κ=0.25、τ=0.8），与 PACT（2611.22591："计划对但动作错时 outcome RL 连对计划一起罚"）同一轴，差别只在实现（重加权 vs 计划 span 钳位 + DPO 式修复）。
- **一半不同轴但带前提**：Plan 部分用可执行状态检查定义进度、按锚点向后衰减分配（ρ=0.8）、回退当场扣罚、ΣC_t=Φ_T−Φ_0（式 3–5），与 GiGPO（2505.10978，靠"回到同一页"的锚点状态分组）不同轴，但依赖带状态检查的 844 个自建训练任务（MobileGym++ 与 SFT 数据同引 [54]），属"训练环境该怎么建"一族的另一变体（How Complete 2611.23946 已占位）。
- **未解混淆**：Table 2 单 seed 消融里，去掉任一部件仍比 GRPO 高 7.8 / 8.2 点（MobileGym SR 25.00 / 25.39 vs 17.19），两部件各自贡献只有 3.52 / 3.13——GRPO 行很可能是崩塌后的模型（§4.2 第 20 次更新后崩塌），而 GRPO 基线是否同 KL / 同迭代 / 同环境步数在补充材料（未缓存）。headline 的 +14.3 均值含 4B 崩塌对照。L2 的 K20 partial 与 biggest_gap 已记，但不足以支撑一张"机制归因"画报。
- **族压力**：trajectory_level_policy_training 主卡 4 行 + GiGPO；信用分配族已有 GiGPO / PACT / OMA 三张。
- **回池触发**：补充材料入库并确认 GRPO 基线同 KL / 同迭代 / 同环境步数，且消融 ≥3 seed；或新版本披露训练 / 评测 app 重叠情况并给出多 seed 消融。届时以 Plan 部分（状态检查进度信用 + 回退扣罚 + 伸缩恒等式）为主体、Act 部分对照 PACT 制作。

**老积压 98 篇**：未纳入、未判断；建议同 023–027——由总控授权专门的全文核对班，不在日班顺手纳入。

## 画报与 QA 全账

三张均为中文单页画报，版式与配色互不相同，也不与近三期（025 暖纸双尺 / 墨青提交边界轨道 / 米白计时评分卡，024 炭黑琥珀拆账台；026 / 027 无发布）雷同：

| pid | 版式 | 画布 | PDF | QA |
|---|---|---|---|---|
| 2612.07265 | 灰绿"审计记录纸"：探针示意（截图上 ①–④ 标记）+ 接受率五条 + 文本 / 图标 margin 对 → Table 2 热力表 → 四节点负例阶梯 → 三栏（工作点 / 自参照信号 / 纠正闸门条）+ 边界卡 | 1600×2760 | 单页 1200×2070 pt | 程序化实检通过，pending_visual_qa；0 重做 0 fail |
| 2612.07560 | "车间工单"：选择 vs 生成对照示意 + Table 4b 两条 → Locate / Generate / Anticipate 三工位 + 部署条 → 快照分叉配对续跑示意 → Table 3 四组同预算条 → Table 5 站点消融表 + 注 + 边界卡 | 1500×2820 | 单页 1125.12×2115.12 pt | 同上 |
| 2612.05190 | "暗夜余晖"（本期唯一深色）：两类现有信号卡 → 注意力抑制示意 + 三条公式 + 一次前向卡 → 证据持续性曲线（示意）+ 流程芯片 → 15 设置表（含相对最强基线增益）+ 骨干迁移 + 模块消融条 → 自适应攻击三组格 + 边界卡 | 1700×2900 | 单页 1275.12×2175.12 pt | 同上 |

- 渲染：google-chrome headless（playwright，/usr/bin/google-chrome），本机 Noto Sans CJK SC（无 @font-face、无外部字体、远程请求 0）；先跑本仓 reel/render_poster.py，再用本地 harness 以同一设置重渲并做全套检查（姊妹仓 /home/lingxufeng/Embodied-Harness-Daily/reel/{qa-geo.js, qa-extra.js, qa-blank.py}，vw/vh 按各画布替换后注入；本仓仍无同名脚本，未复制入库；reel/render_poster.py 仍未跟踪、只运行未改）。检查项：qa-geo overW / overH、wide；qa-extra clipped / overlaps / fonts；SVG 文字两两重叠 / 越出 svg / 半进半出实心矩形 / 形状越出 svg / 越出所在面板；HTML 文字块两两重叠 / 越出 body 内容盒 / 压页脚；PNG 四边像素边距；PNG 与 PDF 栅格空带；pdffonts；pdftotext 文本层；文字—底色对比度抽样（247 / 239 / 261 项，0 低对比）；生成期保守字宽估计 + 自动折行（终版 0 条超宽）。终版三张 BAD = []，pdffonts 仅 NotoSansCJKsc（07560 另有 NotoSans-Regular 作上标回退）。
- 迭代（判终版前的画布预检与文字修订，如实记入各 QA.md，不计重做）：07265 R1–R4（字宽估计偏窄致 18 行超宽 + 5 处相交 + 306px 空带 → 保守估计 + 折行 → 预留字宽与标签移位 → 通读文本层改正标题 V_miss 口径）；07560 R1–R3（几何干净但 771px 空带 → 增"前提"面板 → 收口 2820）；05190 R1–R4（1 行超宽 + 4 处相交 + 1 形状越出 + NotoSansMath / WenQuanYi 回退 + 611px 空带 → 去特殊字形 → 下标改写 → 通读文本层补转义 <point>）。
- 各目录含 poster.png / poster.pdf / SOURCE.md / QA.md（入库）与 poster.html、assets/（本地可编辑源与 render-check，沿用 .gitignore 忽略规则）。

## 数量账

- 候选池 4（老积压 98 篇未纳入）→ 核对 4（4 篇判断字段一致；2 篇措辞 / 范围勘误）→ correction 2（C-028-1、C-028-2，均非阻断，退回 Sol 修订措辞）→ 编辑排除 1（05569）→ 终选 3 → 发布 3（0 重做、0 fail）。
- Reel 实数：目录 70 → **73**，README ready 行 70 → **73**；rolling run 51 → **54**；根 README.md 头部 70 / 51 → **73 / 54**。
- 提交：单条 commit，仅含 reel/2612.07265、2612.07560、2612.05190 的 poster.png / poster.pdf / SOURCE.md / QA.md、reel/README.md、根 README.md 与本文件；工作区 inbox/ 下 Grok 预删 / 未跟踪改动、research/hf_meta.jsonl、AGENTS.md、reel/render_poster.py（未跟踪）未触碰、未 stash、未入库；corpus / queue / batches / materials 未写。

## 下期备选

1. **2612.05569 SPACE**（第一备选）：回池触发见上节；以 Plan 部分（状态检查进度信用、回退当场扣罚、ΣC_t=Φ_T−Φ_0 使反复开关净信用为零）为主体，Act 部分对照 PACT；画报须带 GRPO 行疑为崩塌模型、单 seed 消融、训练 / 评测 app 重叠未知三条边界。批文件（12-04）12-11 后滑出当日池。
2. **待 Sol 修订（非阻断）**：C-028-1（05190 subcard C34 证据范围与 q3_loss）、C-028-2（07560 biggest_gap 增益区间）。
3. 今日 Grok collect 新候选入 L2 后，按当日池规则重算。
