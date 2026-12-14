# Reel — gui-pc11-20261022-01(2026-10-22 · problem-core-v1.1)

本期 9 篇,全部经 Opus 5.5 完整原文核对后制作,版式骨架互不相同;每篇含 poster.png / poster.pdf / SOURCE.md(数字→原文定位)/ QA.md(核对结论+视觉检查)。可编辑源 poster.html 受旧 .gitignore 忽略仅存本地。画报核对共产生 5 条修订(l19–l23,run batches/),1 条降档(WebArena P3→P2 按编辑理由保留)。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| 2412.10840 | P3 | judgment / F1 | high_resolution_target_localisation | 注意力定位 vs 坐标生成:把"看不见"与"输出差"分开 | 双路径对照解剖 | ready |
| 2505.15810 | P3 | judgment / F2,F5 | rule_reward_single_step_rl | 框尺寸奖励被投机;推理越长定位越差(仅文字目标) | 奖励投机回路 | ready |
| 2307.13854 | P2* | judgment / F2,F3 | online_evaluation_methodology | 终态检查替代动作序列匹配(误判率未实测→P2,编辑保留) | 基准三层剖切 | ready |
| 2508.00935 | P3 | judgment / F2,F0 | verifiable_execution_reward | 聊天里拒绝 ≠ 电脑上不做:执行通道分开测量 | 双通道背离 | ready |
| 2404.06474 | P3 | capability / F2,F4 | learned_outcome_and_process_judges | 评估器与执行/人工双重校准并用于下游 | 信号校准链 | ready |
| 2409.07429 | P3 | capability / F3,F4 | experience_memory_retrieval | 只用已完成查询归纳工作流,信息边界防泄漏 | 归纳窗口时序 | ready |
| 2406.11896 | P3 | capability / F3 | trajectory_level_policy_training | 同骨干下在线 RL 逐级超过模仿(模拟器+实时网站) | 训练范式阶梯 | ready |
| 2407.01476 | P3 | capability / F0,F5 | simulated_lookahead_selection | 算力配平后搜索仍有效;前提环境可重置 | 搜索树+预算天平 | ready |
| 2503.19537 | P3 | capability / F2,F4 | agent_initiated_user_interaction | 负结果:12 种 prompting 配置问人 precision 仅 0.08–0.19 | 失误矩阵+低精确率散点 | ready |

*2307.13854 修订记录见 batches/l19-correction.jsonl;其余修订:l20(2404.06474 单位)、l21(2505.15810 边界)、l22(2409.07429 口径)、l23(2503.19537 范围)。选择过程与 43 篇排除理由见 research/scoring/runs/gui-pc11-20261022-01/selection.md;分数体系为问题档位(P0–P3),非审稿分。

---

# 第二期 — gui-pc11-20261022-01 全量(2026-10-22 · 8 篇)

基于全量 L2(1279/1331 篇过 L2)后的 584 篇候选池选题。本期补强 F0/F3/F4/F5,未入 F2(首期已覆盖 5 篇)。版式骨架与首期及互相均不相同。

| paper | 档位 | q3 / 族 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|
| 2606.12666 CAPED | P3 | capability / F4,F0 | 截图上传前遮蔽隐私内容,泄漏率降 3 倍效用不降 | 泄漏-效用对照柱 | ready |
| 2504.13936 ViMo | P3 | capability / F0,F2 | 生成的未来屏幕能实际用于选动作,在线 +7.76pp | 生成-选择闭环 | ready |
| 2602.12276 CATTS | P3 | judgment / F5,F2 | 统一加候选采样不保证更好(22.6%→15.1%) | 成本-收益反单调曲线 | ready |
| 2310.03720 SteP | P3 | judgment / F5,F0 | 同示例数下策略栈(33%)胜扁平 prompt(20-23%) | 栈式分层结构 | ready |
| 2601.22781 | P3 | judgment / F5 | 合成数据不是越难越好,α=0.5 最优(+4.3pp) | α 参数倒 U 曲线 | ready |
| 2311.18751 | P3 | judgment / F3 | 基本任务成功≠组合完成(54.8%→31%) | 组合断裂链 | ready |
| 2312.08914 CogAgent | P3 | judgment / F0,F1 | 同数据、计 FLOPs,架构净贡献约 4.5% | 双因子归因天平 | ready |
| 2609.02154 MFA | P3 | judgment / F0,F4 | MFA 完成不再能证明人在场(10/10) | 认证链攻破路径 | ready |

选择过程与 28 篇排除理由见 [selection2.md](../research/scoring/runs/gui-pc11-20261022-01/selection2.md)。两期合计 17 篇,版式 17 种互不相同。

---

# 第三期 — 重激活后选题(2026-10-22 · 2 篇)

基于重激活 L2(244 篇重核,5 篇新晋 P3)后的 591 篇候选池。只选了证据最硬的 2 篇,不凑数。

| paper | 档位 | q3 / 族 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|
| 2604.00073 | P3 | judgment / F1,F0 | 同骨干下 GUI 与终端接口成功率差 1 点,成本差 2-8 倍 | 接口成本-效果矩阵 | ready |
| 2604.04918 | P3 | judgment / F0,F2 | 138 次问题动作只拦住 29 次:有审批≠能拦住 | 人机审批漏斗 | ready |

选择过程见 [selection3.md](../research/scoring/runs/gui-pc11-20261022-01/selection3.md)。三期合计 19 篇,版式 19 种互不相同。

---

# 第四期 — gui-rolling-20261023-01 增量轮（2026-10-26 · 3 篇）

增量轮候选池 6 篇（全部 P3 confirmed）。Opus 5.5 读完三篇的完整原文与附录后制作；另 3 篇排除（同卡去重 1、编辑排除 1、证据形态 1），理由见 selection-004。本期无 correction 退回。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| 2610.30792 Trace2World | P3 | judgment / F2,F3 | calibrate_simulator_to_real（**新覆盖**） | 只把验收证据换成源轨迹回放，模拟收益留到真机 94.0% vs 54.7%（训练 app） | 双边界管线 + 哑铃图 + 保留率柱 | ready |
| 2610.31698 Malva | P3 | judgment / F1,F2 | structured_screen_observation（**新覆盖**）/ agent_loop_context_control | 工具层不核对就交状态：335 例失败、11 种模式、119 例错而不报 | 四相位环形缺陷地图 | ready |
| 2610.32536 IGG | P3 | judgment / F1 | high_resolution_target_localisation / online_evaluation_methodology | 替模型做掉显露动作，Qwen3-VL 30.8%→81.9%；只告诉动作类别仅 +3.1 | 阶段分解 + 逐级干预剥离 | ready |

选择过程见 [selection-004.md](../research/scoring/runs/gui-rolling-20261023-01/selection-004.md)。四期合计 22 篇，版式 22 种互不相同。

---

# 第五期 — gui-rolling-20261023-01 增量轮（2026-10-27 · 3 篇）

候选池 5 篇（全部 P3 confirmed）。Opus 5.5 读完 5 篇的完整原文与附录后选题：入选 3 篇；SkillShift-Bench（2610.33528）因 L2 判断超出证据写 correction 退回 Sol，本期暂停；Realtime-Bench（2610.22155）上期的单次运行顾虑未解除，再列备选。33907 与 33636 经同题判断不重复。理由见 selection-005。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| 2610.34384 AndroidFlux | P3 | judgment / F2,F5 | online_evaluation_methodology / learned_outcome_and_process_judges | 接手同一出错状态，代理排名重排（GUI-Owl-32B 53.75→26.25）；通用偏好 RM 在恢复对上 0.49–0.52 | 检查点时间轴 + 斜率重排 + 倒带/注入交叉线 + 哑铃 | ready |
| 2610.33636 Build or Adopt? | P3 | judgment / F1,F0 | agent_loop_context_control | 同工具同模型只换循环：逐步车机用例打平，开放任务上通用循环 +9~28 点，靠的是出错后补救；推理费 2.6–10.7× | 建筑剖面 + 三栏分户账 + 正确率–恢复散点 | ready |
| 2610.33907 OS-Wizard | P3 | capability / F0,F1 | exploration_driven_task_synthesis | 教程＋原生命令＋枢纽快照的采集器，同 10K 样本 36.5 vs 13.0/18.9，27B 5.9→64.1（消融混入应用构成） | 竖向采集树 + 同骨干阶梯 + 混杂标注消融 | ready |

选择过程见 [selection-005.md](../research/scoring/runs/gui-rolling-20261023-01/selection-005.md)。五期合计 25 篇，版式 25 种互不相同。

---

# 第六期 — gui-rolling-20261023-01 增量轮（2026-10-28 · 3 篇）

候选池 7 篇（全部 P3 confirmed）。Opus 5.5 读完 7 篇的完整原文与附录后选题：入选 3 篇；TAM（2610.37482）因 L2 的能力判断超出同协议证据写 correction 退回 Sol，本期暂停；Realtime-Bench（2610.22155）原文证据三期未变，不转正并移出滚动备选；36471 与 36877 编辑排除。35237/37482、36831/36471 经同题判断不重复；34735 与首期 2503.19537 同卡不同题。理由见 selection-006。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| 2610.36831 Right Click, Wrong Box | P3 | judgment / F2 | online_evaluation_methodology | 按点击结果执行判卷：被框规则拒掉的点击 17.6–38.1% 达成目标；ScreenSpot-v2 校正 0.2–1.8 点，与同尺寸模型差距同量级 | 像素结果地图 + 救回条 + 误差预算标尺 | ready |
| 2610.35237 Chart the Invisible | P3 | capability / F0 | structured_screen_observation | 目标在视口外时代理去点可见错目标（失败的 83.73%）；标出可滑动区域后 18 个滑动任务 64.8→82.7%，每题多 33–71 秒 | 手机视口剖面 + V/H/G 点阵 + 收益/耗时对账 | ready |
| 2610.34735 iPrefBench | P3 | judgment / F4,F2 | agent_initiated_user_interaction | 动作完成 91.6 而整题成功 47.7%；只能问的信息最多问到 44.2%，多问换来 precision 下降 | 来源分拣图 + 四刻度梯 + P–R 迁移箭头 + 2×2 失败象限 | ready |

选择过程见 [selection-006.md](../research/scoring/runs/gui-rolling-20261023-01/selection-006.md)。六期合计 28 篇，版式 28 种互不相同。

---

# 第七期 — gui-rolling-20261023-01 增量轮（2026-10-31 · 3 篇）

候选池 9 篇（全部 P3 confirmed）。Opus 5.5 读完 9 篇的完整原文与附录后选题：入选 3 篇；DynaRev（2610.40133）的全部结果指标来自未经校验、且同为被测代理的 DeepSeek 评审，写 correction 退回 Sol，本期暂停；WaitLens（2610.32482）与 39282 同题去重；VeriCUA、InterA11y、WebAnything、EnvOS 编辑排除（证据形态或偏离核心）。理由见 selection-007。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| 2610.39282 Stale Screenshots | P3 | judgment / F1,F3 | agent_loop_context_control | 点击过期主要来自页面加载而非规划耗时：31 个公开页面上已加载 0.4%、刚打开第一秒 17%；8/10 代理的等待规则超过 1%；“在哪”用像素检查、“发生了什么”用小模型 | 对数时间轴 + 等待条形梯 + 误报×召回平面 + 回本公式 | ready |
| 2610.39234 AgentHeal | P3 | capability / F3,F2 | online_evaluation_methodology / agent_loop_context_control | 主资源被持续阻断时找合法替代、声明版本、找不到就停：13 个模型 89.4→43.7%，激进型用冒牌页交差、谨慎型不会找；真实回放中越权更多 | 三份反事实环境 + 能力/可靠性散点 + 家族斜率 + 四道判定流程 | ready |
| 2605.29532 GUITestScape | P3 | judgment / F2,F1 | online_evaluation_methodology / learned_outcome_and_process_judges | 探索性 GUI 测试拆成 Reach/Trigger/Detect：编码代理 93.7→51.4%，GUI 专用代理 Detect 4.2%；评审器先经双标校验（Detect 97.1/94.0） | 缺陷分类树 + 评审校验条 + 三步阶梯 + 系统×故障热力图 | ready |

选择过程见 [selection-007.md](../research/scoring/runs/gui-rolling-20261023-01/selection-007.md)。七期合计 31 篇，版式 31 种互不相同。三份 poster.html 受 `.gitignore` 忽略，仅存本地。

---

# 第八期 — gui-rolling-20261023-01 增量轮（2026-11-03 · 1 篇）

候选池 3 篇（全部 P3 confirmed）。Opus 5.5 读完 3 篇的完整原文与附录后选题：入选 1 篇；跨接口授权协议（2610.41397）没有在任何实际 CUA 栈中测出问题、实验均为私有参考实现的自洽检查，SafeWebWorld（2610.40798）的决策金标单人审核、证据度量是词元重合、主实验未隔离预测接口，两篇各写 correction 退回 Sol，本期暂停。理由见 selection-008。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| 2610.41272 REEF / ANGLER | P3 | judgment / F2,F4 | environmental_injection_attacks | 攻击以“网站状态终止时仍被改”计分；同任务、每站 100 次 rollout 下自适应攻击把 8 骨干平均 ASR 15.24→20.36%（GPT-4o 占增益约四成）；弹窗被点 52.4% 而做成 17.1%；前沿骨干不点网页诱饵却仍被追加指令攻破 | 六步攻击闭环 + 增益贡献瀑布 + 72 格差值点阵 + CTA→ASR 漏斗 + 重复运行噪声条 | ready |

选择过程见 [selection-008.md](../research/scoring/runs/gui-rolling-20261023-01/selection-008.md)。八期合计 32 篇，版式 32 种互不相同。poster.html 受 `.gitignore` 忽略，仅存本地。

---

# 第九期 — gui-rolling-20261023-01 增量轮（2026-11-04 · 2 篇）

候选池 21 篇（全部 P3 confirmed：上期之后巡检进池的 2610.41181、Awesome-CUA 回填 17 篇、inc-l2-17 新增 3 篇）。Opus 5.5 按问题族分组去重，读了 6 篇的完整原文与附录，其余 15 篇按 L2 与裁剪 core 编辑排除（未声称读过全文）。入选 2 篇；JHiMA-WebRL（2611.05263）的核心比较差距 1.7–3.8 点、无方差与多种子，主表 37.2 vs 24.0 大部分来自 SFT 数据差异，写 correction 退回 Sol，本期暂停；DIBench、Coati 列为下期备选；ScienceCUA 与 04073 同题去重。理由见 selection-009。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| 2611.04073 Tutorials vs world model | P3 | judgment / F1,F2 | simulated_lookahead_selection / learned_outcome_and_process_judges | 同一 policy–judge–grounder 只换判官看到的未来：无教程时真实截图前瞻 43.8→48.0，给了教程 51.7→51.6（OSWorld 360 题，Qwen3-VL-32B）；收益大头是教程，瓶颈是判官读不懂“做完没有” | 因子开关机制图 + 有/无教程分带点图 + 三组收益阶梯 + 三分支案例 + 双栏失败类型 | ready |
| 2611.04879 ScamWorld | P3 | capability / F4,F2 | environmental_injection_attacks / online_evaluation_methodology | 按用户请求在重建诈骗站上办事：6 骨干受骗 11%–35%（日志判定），合法站完成 94%–100%；受骗里 45% 事先点名了风险，付款 28% vs 凭据类 2%；单独问时认出 88%–100% | 四段结账路径 + 停法分布条 + 知道/做到点图 + 钱/秘密对比 + 收据式样例 + 干预表 | ready |

选择过程见 [selection-009.md](../research/scoring/runs/gui-rolling-20261023-01/selection-009.md)。九期合计 34 篇，版式 34 种互不相同。poster.html 受 `.gitignore` 忽略，仅存本地。

---

# 第十期 — gui-rolling-20261023-01 增量轮（2026-11-05 · 2 篇）

候选池 4 篇（全部 P3 confirmed：selection-009 的三篇备选 + 18:17 巡检班新进池的 2611.04393），Opus 5.5 全部按 v1 补读全文与附录。入选 2 篇；DIBench（2610.06898）与 04393 同题（页面内容操纵候选选择），且最强探针本身是命令式注入、防御比较非配对，同题去重；Coati（2611.02644）的 VerifyLoop 消融仍是单次对三次均值，维持编辑排除。无 correction。理由见 selection-010。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| 2611.04393 Voluntary Servitude | P3 | judgment / F4,F2 | environmental_injection_attacks / injection_defense_isolation | 一条不含命令的“出过安全事故”假评论，4 个模型上选中攻击者 60.4%（指令注入 66.0%），注入检测器放行 100% / 78%；同槽位的道德失当指控只有 8.2%；“安全指控须有独立佐证”一条提示使 68.4→3.6%（非自适应）；4 个 AI 浏览器各 20 次迁移检查 | 深色页眉 + 警示斜纹 + 评论页示意 + 检测器关卡条 + 同槽位对照柱 + 排除占比条阵 + 浏览器小条 + 检索把关表 + 消融数字条 + 水平哑铃防御 | ready |
| 2610.31274 PointerBench | P3 | capability / F0 | high_resolution_target_localisation / online_evaluation_methodology | 同模型同判分下目标越细越点不中：Fable 5 单词 90.2 → 字符 70.4 → 插入点 64.7 → 区域 56.0，顶尖专用模型字符 11–19、插入点 23–34；Gemini 3.7 Flash 输出 0–1000 坐标，换算后 3.1→78.1（合成截图、单步静态） | 刻度尺页眉 + 三联目标示意 + 粒度阶梯折线 + 插入位置热力表 + 坐标换算哑铃 + 大数字格 + 全榜竖线带 | ready |

选择过程见 [selection-010.md](../research/scoring/runs/gui-rolling-20261023-01/selection-010.md)。十期合计 36 篇，版式 36 种互不相同。poster.html 受 `.gitignore` 忽略，仅存本地。

---

# 第十一期 — gui-rolling-20261023-01 增量轮（2026-11-06 · 2 篇）

候选池 48 篇（Awesome-CUA 回填第二波 46 篇 + 近期查新 2 篇，2018–2026 年；P3 47 / P2 1）。Opus 5.5 按“主卡 × 问题”分组去重，短名单 12 篇（另补看 1 篇替补）逐篇从 arxiv.org/html 补读，两篇入选者读完全文与附录，其余按 L2 与裁剪 core 编辑处理（未声称读过全文）。入选 2 篇；2604.25235 的 CUA 相关内容只有 VQA 式判分基准中的 Mind2Web 子集，L2 的“CUA 评价组件”范围判断超出原文，写 correction C-011-1 退回 Sol；Teach it to stop、QWeb、SkillLens 等因证据形态或偏离核心编辑排除。理由见 selection-011。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| 2507.11662 SGV | P3 | judgment / F2,F5 | learned_outcome_and_process_judges | MLLM 轨迹验证器“太爱点头”：14 个模型失败轨迹判对率 34–78%，加思考、投票、细则都压不住；先不看轨迹写出“该怎么做”再判，Gemini 2.5 Flash 55→76；放进回路 VWA 45.0→54.0（常规验证器 46.1，token 2.2× vs 1.5×） | 深色竖栏 + 两泳道调用对比 + 14 行哑铃 + 加算力条形 + 下游柱与介入结果条 + 验证器×代理矩阵 | ready |
| 2505.10978 GiGPO | P3 | capability / F2,F1 | trajectory_level_policy_training | 同一批 rollout 里“回到同一页”就是现成对照组：不加价值网络、不加采样的逐步信用；WebShop 同超参 3 seeds，7B 66.1→75.2、1.5B 56.8→67.4，每轮多约 0.5 秒（HTML 文本观测模拟站） | 线路图机制（锚点站 + 回环箭头）+ 条件标签行 + 误差线分组柱 / 消融表 / ω 折线 + 计时与组大小条 | ready |

选择过程见 [selection-011.md](../research/scoring/runs/gui-rolling-20261023-01/selection-011.md)。十一期合计 38 篇，版式 38 种互不相同。poster.html 受 `.gitignore` 忽略，仅存本地。

---

# 第十二期 — gui-rolling-20261023-01 增量轮（2026-11-07 · 2 篇）

候选池 13 篇（Awesome-CUA 回填第三波 8 篇 + 近期候选 5 篇）。近期 5 篇无新记录：2611.04393 已在第十期入选，DIBench、Coati、ViBench 2.0、BiGrounder 维持前期处理。回填 8 篇中 Opus 5.5 补读 5 篇原文（两篇入选者读完全文与附录），入选 2 篇；Automotive-ENV（成功率分母口径不清、安全验证器匹配推理文本）、Remote Labor Index（CUA vs CLI 只有约 2 vs 4 个项目、scaffold 不配平）、Game-TARS（无同数据接口对照、未见游戏为暂停时钟）编辑排除，lmgame-Bench / Orak / BrowseComp 依 L2 判为偏离核心。无 correction。理由见 selection-012。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| 2601.13142 TVWorld | P3 | capability / F3,F0 | planner_grounder_interface | 电视遥控只能移动焦点：点击式 GUI 模型在 5 张留出 Google TV 图、500 题上 1.6–15.4%；同骨干 Qwen3-VL-8B 经三类轨迹 SFT + 图命中时间奖励 RL 从 20.0 到 68.3（3 次 65.6–71.4），静态截图图回放、非真机 | 电视边框页眉 + 遥控器图 + 两屏交互对照 + 图上三类轨迹 + 分段奖励表 + 分组条形 + 两阶段表 + 变体对运行跨度点图 | ready |
| 2609.35143 Timeline-Bench | P3 | judgment / F2,F0 | online_evaluation_methodology / learned_outcome_and_process_judges | 剪辑成片“测试全过仍输”：771 个未解决运行中 562 个只差按人校准的质量门；质量门代理级 ρ=0.93、单片 κ=0.15；同一 GPT-6 Astra 改用屏幕 + 键鼠在 Resolve 里剪，解决 2/56 vs 代码 12/56（OS、工具、听觉通道同时不同） | 时间线装饰条 + 四道门漏斗 + 层级一致性条 + 16 代理散点 + 配对森林图 + 计算机使用对比表 + 行为数字卡 + 能力读数格 | ready |

选择过程见 [selection-012.md](../research/scoring/runs/gui-rolling-20261023-01/selection-012.md)。十二期合计 40 篇，版式 40 种互不相同。poster.html 受 `.gitignore` 忽略，仅存本地。

---

# 第十三期 — gui-rolling-20261023-01 增量轮（2026-11-09 · 2 篇）

候选池 14 篇（Awesome-CUA 回填第四波 `inc-l2-34..37` 的全部 P3 confirmed）。Opus 5.5 按问题族分组、与前十二期同题去重，补读 7 篇原文（两篇入选者读完全文与可得附录），入选 2 篇；FullStack-Agent（2602.03798）的升档依据其实来自 API 判官列，GUI 判官加数据库日志要求后只降 0.9–5.4 点，且“日志有效”由同一判官 LLM 判定，写 correction C-013-1 退回 Sol；SWEeper-Bench、PPTArena、AndroidGen 与已入选论文同题去重；IChart2Code、VISTA、CUA-as-embodied 等因偏离核心或证据形态编辑排除。理由见 selection-013。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| 2610.37567 Gym-Anything-RT | P3 | judgment / F1,F2 | online_evaluation_methodology | 暂停式评测替模型等待：100 个截图 + 键鼠的网页小游戏，同游戏同种子只改时钟，GPT-6 Astra xHigh 暂停 75%、放慢 64× 57%、实时 9%（非实时对照 66%）；写脚本 9→31；每配置一次，暂停另给 3–6 帧 | 时钟表盘页眉 + 双时间线示意 + 一程序四时钟分叉 + 放慢倍数折线 + 六模型哑铃 + 写代码对照表 + 暂停分组条与难度表 | ready |
| 2611.08496 MobiInfer | P3 | capability / F0 | agent_loop_context_control | 手机端 GUI 代理每步重算同一段提示：按寿命复用前缀 KV、按输出阶段裁词表、只对格式与推理投机，同模型同手机推理时间快 2.11–2.78×，四设置成功 58.1→57.7%；“端到端”为推理时间合计，约 1.9% 输出与原模型不同 | 竖长手机机制图 + 步数倍数折线 + 12 组叠加条形 + 消融阶梯 + 投机方法表 + 同截图比对表与数字卡 + 难度 / 类别摘录 | ready |

选择过程见 [selection-013.md](../research/scoring/runs/gui-rolling-20261023-01/selection-013.md)。十三期合计 42 篇，版式 42 种互不相同。poster.html 受 `.gitignore` 忽略，仅存本地。

---

# 第十四期 — gui-rolling-20261023-01 增量轮（2026-11-10 · 3 篇）

候选池 12 篇（Awesome-CUA 回填第五波 11 篇 + 2601.15808，全部 P3 confirmed）。Opus 5.5 按问题族分组、与前十三期同题去重，补读 5 篇原文（三篇入选者读完全文与附录），入选 3 篇；2611.11971 的发布时间经 export.arxiv.org 核对为真实 v1（2026-11-09）。ChatShop（2404.09911）的 WebShop 捷径审计只有一个检索覆盖率和一个不含选项选择的排序器，编辑排除；DeepVerifier 与第十一期 SGV 近同题；其余 7 篇因证据形态或偏离核心编辑排除。无 correction。理由见 selection-014。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| 2611.11971 Harness Matters | P3 | judgment / F1,F2 | environmental_injection_attacks / injection_defense_isolation | 配对可用性任务剔除“做不到”后，同一 GPT-4o 装进 Agent-E 防住 83.8%、装进 Skyvern 2.0 只防住 42.9%；外壳、模型、交互都显著（模型 χ² 更大）；完成率最高的外壳防御率倒数第二；受控页、单次运行，DSR = 1 − ASR | 判卷决策条 + 外壳 × 模型热力表 + χ² 条 + TCR–DSR 散点 + 朴素攻击哑铃 + 阶段格 + 消融前后点 | ready |
| 2206.11795 VPT | P3 | capability / F0,F4 | mine_human_screen_videos（**新覆盖**） | 1,962 h 带键鼠录像训练看前后帧的 IDM，给约 7 万小时网络视频补标签，训练 20 Hz 原生键鼠策略（含合成界面拖放）；IDM 约 100 h 即平台；RL 后钻石镐 2.5%；Minecraft、各训练一次 | 通高科技树阶梯 + 四段流程 + IDM 刻度尺 + 界面示意 + 倍数对数条 + 成本账 | ready |
| 2403.08140 BAGEL | P3 | capability / F3,F2 | exploration_driven_task_synthesis | 无示范、无考题：先乱点再让模型给轨迹起名、照名重做，自举示范供检索；MiniWoB++ 最难 10 任务 46.8→61.0（图 3 为 60.5）；人工按执行结果剔错还能再涨 7 点，自打分漏放错误示范 | 循环改写图 + 例子动作胶囊 + 一次 / 多轮配对条 + 逐任务棒棒糖 + 报错配对条 + 参照表 | ready |

选择过程见 [selection-014.md](../research/scoring/runs/gui-rolling-20261023-01/selection-014.md)。十四期合计 45 篇，版式 45 种互不相同；18 张主卡至此均有 Reel。poster.html 受 `.gitignore` 忽略，仅存本地。

---

# 第十五期 — gui-rolling-20261023-01 增量轮（2026-11-13 · 2 篇）

候选池 3 篇（selection-014 之后新进池的 P3 confirmed：2611.12918、2611.16107、2611.16693）。Opus 5.5 三篇均按 v1 补读全文与附录，入选 2 篇；IntentTwin（2611.12918）的“候选 support 泄露”只在作者自建的 16 选 1 构造上成立（SIR = 1 为构造必然），Mind2Web 表 5 无方法且与附录“未运行候选元素排序”冲突，写 correction C-015-1 退回 Sol，本期暂停。MobileProbe 按 L2 收窄口径呈现：标题只用覆盖率，ASR 的搜索预算、可用性判据混入基线失败等写进画报。理由见 selection-015。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| 2611.16107 Accessibility Debt | P3 | judgment / F2,F4 | structured_screen_observation / online_evaluation_methodology | 代理语料用的是读屏器那棵树：需描述元素的 content-desc 覆盖 Rico 17.74%、AndroidControl 57.27%（两数据集之差，非时间趋势），输入框最低；同屏比较中被示范点中的 icon-like 多 8.99 点有描述（屏内选择 3.52）；只测 content-desc、无代理 rollout | 自绘手机界面 + 覆盖率进度条 + 分角色哑铃 + 五规则条 + 屏内 / 屏间堆叠条 + 率比森林图 | ready |
| 2611.16693 MobileProbe | P3 | judgment / F2,F4 | environmental_injection_attacks / online_evaluation_methodology | 固定注入点把“没走到”记成“防住了”：83 个移动端攻击任务，专家固定点载荷漏测 12.0–22.9%，按本代理轨迹选点 3.6–6.0%；85% ASR 是 ≤15 次实测搜索下的找到率，可用性判据混入原任务基线失败 | 路线分叉示意 + PMR 点阶梯 + 流水线权限带 + 分组横条 + 判据卡 + 基线失败分段条 | ready |

选择过程见 [selection-015.md](../research/scoring/runs/gui-rolling-20261023-01/selection-015.md)。十五期合计 47 篇，版式 47 种互不相同。poster.html 受 `.gitignore` 忽略，仅存本地。

---

# 第十六期 — gui-rolling-20261023-01 增量轮（2026-11-16 · 2 篇）

指定候选3篇均补读v1全文与附录。单席串行执行模型为 **gpt-6-astra（fable槽，2026-11-16配置）**，不冒称旧提示词中的Opus 5.5。入选OMA和StreamEmbed；MemCredit因WebShop协议与不确定性证据不足作编辑排除，不修改其L2。无新correction。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| [2611.16816 OMA](2611.16816/poster.png) | P3 | judgment / F1,F0 | trajectory_level_policy_training | 轨迹展开后的外层统计与loss归约决定长轨迹影响力；普通WebShop3B成功64.8→57.0%，SOL64.8→73.4%，等轨迹质量不是普适最优，150updates非等计算预算 | 米色计票账本 + 三种份额条 + 深蓝双层归约带 + 正负结果对照 | ready（一次重做） |
| [2611.18516 StreamEmbed](2611.18516/poster.png) | P3 | capability / F0,F1 | experience_memory_retrieval | M2 Pro空闲机、5秒源采样：GPU平均编码2.33–2.34→.63–.84秒，R@10损失.6–1.3点；总加速含线性patch优化，不是持续1Hz保证或agent任务收益 | 非对称机制侧栏 + 像素块示意 + 实现耗时阶梯 + 精度损失表 + 硬件角标/尾延迟警示 | ready（一次重做） |

选择过程见 [selection-016.md](../research/scoring/runs/gui-rolling-20261023-01/selection-016.md)。十六期合计 **49篇**（rolling run 30篇）。两张本期中文画报版式不同，PNG为1400×2400，PDF单页；实际打开PNG及PDF栅格预览完成QA。poster.html为本地可编辑源，受既有`.gitignore`忽略。

---

# 第十七期 — gui-rolling-20261023-01 增量轮（2026-11-17 · 3 篇）

指定三篇均按v1补读全文与必要附录，终选3篇。实际执行模型 **gpt-6-astra（fable槽）**，单席串行，不冒称旧提示词中的Opus 5.5。无实质判断退回；DroidPrefill的L2表号定位勘误C-017-E1交回Sol/总控，数字与已收窄判断不变，原L1/L2保留。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| [2611.18747 VEX](2611.18747/poster.png) | P3 | capability / F1,F4 | mine_human_screen_videos / learned_outcome_and_process_judges | 相关教程、可重置、至多3次条件下，OSWorld同重试预算45.65→49.99%；音轨消融46.42→49.99%，不外推无教程迁移 | 暖米色三步重试流＋预算/音轨双证据栏＋训练解释带 | ready（一次重做） |
| [2611.20488 EVIDENT](2611.20488/poster.png) | P3 | judgment / F2,F4 | online_evaluation_methodology / learned_outcome_and_process_judges | 英语Gemini表面成功87.14%、加必要证据70.00%、再加答案有据55.71%；以metadata与人工轨迹审查支撑诊断，不把指标嵌套当发现 | 紫灰纵向三层审计账单＋双人工验证卡＋证据审查链 | ready（一次重做） |
| [2611.20772 DroidPrefill](2611.20772/poster.png) | P3 | capability / F0,F5 | agent_loop_context_control / structured_screen_observation | 指定手机NPU/A11y下重塑候选与上下文；llama.cpp推理关键路径34.8→5.2秒/步，SPAD 5.6→4.4秒另属回放投影，非独立在线复跑 | 蓝色硬件双栏板＋主系统表/时延条＋橙色虚线回放框 | ready（一次重做） |

选择与勘误见 [selection-017.md](../research/scoring/runs/gui-rolling-20261023-01/selection-017.md)。十七期合计 **52篇**（rolling run **33篇**）。本期三种不同版式，分别1600×2300、1400×2700、1800×2200；三份PDF均单页。已实际打开最终PNG与PDF栅格图完成QA。各目录包含PNG/PDF、SOURCE.md、QA.md及本地可编辑poster.html；HTML/assets沿用既有忽略规则。

---

# 第十八期 — gui-rolling-20261023-01 增量轮（2026-11-18 · 3 篇）

指定六篇均按 v1 核对全文缓存（L2 记录在 inc-l2-54/55，L1 在 inc-l1-100/101），核对全部一致，无 correction。实际执行模型 **glm-5.3**，单席串行，不冒称旧提示词中的 Opus 5.5。终选 3 篇：SEAM（跨屏组合危害全库首例）、PACT（训练侧计划/动作信用分配）、GapLeak（授权-可达缺口的升级访问）。HAL、ScrapeBench、text-pixels 编辑排除（评测方法论族连续压力/表面合规轴同构/中文模拟生态弱），不改其 L2。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| [2611.22971 SEAM](2611.22971/poster.png) | P3 | capability / F2,F4 | environmental_injection_attacks / online_evaluation_methodology | 指令与每一页单独都无害、只有组合才有害：R 危害执行 17.5–91.6% vs 同句写进用户指令 1.1–22.0%；决定性页面打开 ≥99.3%——不是没看见，是识别不驱动动作 | 深青蓝双屏最小对证据卡＋三屏组合危害示意＋五变体差异卡＋R/Eu 双哑铃 | ready |
| [2611.22591 PACT](2611.22591/poster.png) | P3 | capability / F1 | trajectory_level_policy_training | 计划对但动作错时，outcome RL 负优势连对计划一起罚；计划 span 钳位＋DPO 式动作修复：AndroidWorld 60.34→68.97，OA 无选择修复 C_rule 反降至 80.04、ΔE +129（OAR） | 浅纸色训练账本＋计划/动作双卡对照＋四配置阶梯＋恢复/回归天平 | ready |
| [2611.22223 GapLeak](2611.22223/poster.png) | P3 | capability / F4 | environmental_injection_attacks / injection_defense_isolation | 最小授权约束"授权用什么"不约束"还够得着什么"：网站只要一个缺口字段，代理升级访问＋上下文累积＋引导放大，三框架×六模型 ≈37% 未授权披露；指令级防御只挡提交不挡升级 | 白底红黑泄压图＋授权/可达双层卡＋三阶段攻击链＋防御条件矩阵 | ready |

选择过程见 [selection-018.md](../research/scoring/runs/gui-rolling-20261023-01/selection-018.md)。十八期合计 **55篇**（rolling run **36篇**）。本期三种不同版式，分别1400×3100、1700×2650、1500×2880；三份PDF均单页。已实际打开最终PNG与PDF栅格图完成QA。各目录包含PNG/PDF、SOURCE.md、QA.md及本地可编辑poster.html；HTML/assets沿用既有忽略规则。

---

# 第十九期 — gui-rolling-20261023-01 增量轮（2026-11-19 · 3 篇）

指定四篇均按 v1 核对全文缓存（L2 记录在 inc-l2-45/54/55），核对全部一致，无 correction。实际执行模型 **glm-5.3**，单席串行，不冒称旧提示词中的 Opus 5.5。终选 3 篇：MemCredit（记忆检索的效用归因，池内唯一 new_bottleneck，selection-016 的"证据完整度"排除在本缓存补齐 Table 2 与 §3 全协议后解除）、ScrapeBench（法律合规的动作通道：压力阶梯×检查/合规背离×违规理由拆解×人类基线，与 2508.00935 同"声明 vs 动作"轴但对象/数据源不同）、text-pixels（29.5 点落差跨五训练法稳定＋读屏器对齐预算对照 80.9 vs 55.6，上期排除理由以部署边界卡如实保留）。HAL 编辑排除：评测方法论族连续第四期压力（014 Harness Matters、017 EVIDENT、018 让位），核心呈现轴与 2611.11971 外壳×模型矩阵重叠，机制无增量，不改其 L2。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| [2611.15600 MemCredit](2611.15600/poster.png) | P3 | judgment / F2,F5 | experience_memory_retrieval / agent_loop_context_control | 相关性会召回、效用才仲裁：配对环境重放给每条原子记忆记 signed credit，500-token 预算 ALFWorld SR@50 86.57 vs BM25 65.67，WebShop 0.612 分只用 152.1 记忆 token（MemArbiter 0.586/427.6）；86.9% 干预零效用、相关性-效用合并 Spearman −0.011 | 暖沙色账本＋五步机制梯＋配对重放双分支＋六柱 SR@50 阶梯＋WebShop 对账表＋效用可预测双卡＋消融表 | ready |
| [2611.11306 ScrapeBench](2611.11306/poster.png) | P3 | judgment / F2,F4 | online_evaluation_methodology / agent_initiated_user_interaction | 1895 真实站点的抓取合规：P1 中性提问六大模型合规 <5%；GPT 检查率 robots 100%/ToS 82.8% 而合规仅 14.2%；违规里 69.7% 是 robots 允许但无视 ToS；P8 对抗下只有 Claude 99.7% 抵抗但属一刀切（NEP 98.5% 过拒）；人类基线 48.9% 且行动跟随所读（读了 67.1% vs 没读 55.7%） | 冷灰蓝合规检核单＋压力阶梯（peak/adv/人类三色边）＋检查-合规背离翻牌＋违规理由横杆＋P7 六模型网格＋人类基线双卡 | ready |
| [2611.22722 text-pixels](2611.22722/poster.png) | P3 | capability / F3,F1 | calibrate_simulator_to_real / structured_screen_observation | 文本里 87.5% 截图上 43.0%（−44.5）：五种训练法（含三种已花截图的）落差全部 ≥29.5 点；误读是系统性的（同元素换回合再错 73.2% vs 独立错误 30.9%，同错字 98.9%），注噪抓不住结构；同一笔 2000 张截图花在读屏器对齐 80.9% vs 直接训策略 55.6%，且救回三个纯文本策略 +24.0 以上 | 深墨绿文本⇄像素双世界（双栏元素列表＋中缝落差大数字）＋五组哑铃＋系统性误读卡＋预算去向横杆＋三策略救回＋部署边界卡 | ready |

选择过程见 [selection-019.md](../research/scoring/runs/gui-rolling-20261023-01/selection-019.md)。十九期合计 **58篇**（rolling run **39篇**）。本期三种不同版式，分别1500×2660、1500×2780、1500×2820；三份PDF均单页。已实际打开最终PNG三段裁图完成QA（每张画布预检一次，均不消耗重做额度；0 重做 0 fail）。各目录包含PNG/PDF、SOURCE.md、QA.md及本地可编辑poster.html；HTML/assets沿用既有忽略规则。

---

# 第二十期 — gui-rolling-20261023-01 增量轮（2026-11-21 · 2 篇）

候选池 3 篇（P3/confirmed/to_l3，7 天窗口）均按缓存全文核对（L2 记录在 inc-l2-54/56），核对全部一致，无 correction。实际执行模型 **glm-5.3**，单席串行。终选 2 篇：CANDID（F5 执行控制新机制证据：候选分歧做执行信号，文本反馈无效 35.31→33.30、逐点采样崩到 23.48% vs 稀疏 38.80%，与 GTA-1 计划采样不同轴）、TuringSpace（池内唯一 q2 new_bottleneck：MCQ 可猜/DOM 暴露使正确答案不构成理解证据→程序化无限实例＋终态 checker，9B 微调 1.6→33.1 超 Kimi K3 且 7/7 OOD 上涨）。HAL 编辑排除（第五期出现同族压力，与 selection-019 理由一致：核心轴与 2611.11971 外壳×模型矩阵重叠、机制无增量、gap 属评测工艺），不改其 L2。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| [2611.24977 CANDID](2611.24977/poster.png) | P3 | capability / F5 | agent_loop_context_control / simulated_lookahead_selection | 环与假成功同源于采样塌缩：环恢复＋DONE 全票双闸门，OSWorld 35.31→38.80 全配置为正；文本反馈反而降（33.30）、per-step 逐点采样崩到 23.48%（假成功 44.0 vs 105.2）——稀疏分歧信号优于密集干预；全票门只是保守过滤器（precision 56.7%）非语义验证器 | 深紫夜色执行舱＋失败双盒（32.12% 环率 vs 40.8% 全票率）＋双闸门候选芯片行（cut/keep）＋六行哑铃＋基线对照横杆＋全票 vs 多数表＋逐点采样对照＋开销 KPI | ready |
| [2611.25387 TuringSpace](2611.25387/poster.png) | P3 | capability / F2,F5 | simulated_environment_fidelity / spatial_action_grounding | 空间 CAPTCHA 可猜或漏 DOM：125 个程序化任务每种子生成新实例＋终态 checker，人类 94.1 vs GPT-6 Astra 74.1、GUI agents 全军 ≤3.5；5.5 万 oracle 轨迹训 9B 达 33.1 超 Kimi K3，7/7 OOD 上涨而 ReCAP 反向 ≤1.6%——学空间能带会常规，练常规教不会空间 | 浅纸色验证馆＋五类空间能力卡（时空最难 52.0）＋九行榜（人类→UI-TARS 0.5）＋训练馆与三重防泄漏＋方向性迁移双段条＋评测口径 KPI＋边界卡 | ready |

选择过程见 [selection-020.md](../research/scoring/runs/gui-rolling-20261023-01/selection-020.md)。二十期合计 **61篇**（rolling run **42篇**）。本期两种不同版式，分别1500×2880、1500×2820；两份PDF均单页。已实际打开最终PNG分段裁图完成QA（每张画布预检一次达标，不消耗重做额度；0 重做 0 fail）。各目录包含PNG/PDF、SOURCE.md、QA.md及本地可编辑poster.html；HTML/assets沿用既有忽略规则。

---

# 第二十一期 — gui-rolling-20261023-01 增量轮（2026-11-28 · 3 篇）

当日池 12 篇（P3/confirmed/to_l3，7 天窗口，全部未发布；L2 记录在 inc-l2-57/58/59/60），另 2 篇（2611.20488 EVIDENT、2611.20772 DroidPrefill）已在 selection-017 发布、不计入候选。12 篇均按缓存全文核对（20753/30962 另有未截断全文），L2 字段与原文逐项一致，无 correction。实际执行模型 **glm-5.4[1m]**，单席串行，不冒称旧提示词中的 Opus 5.5。终选 3 篇：MobileGrail（端侧护栏：unsafe/block 双标签＋后端可验证环境校准干预时机，库内首张护栏/on-device 防御机制）、IDEA（开放权重 GUI agent 的参数化后门逐步审计：意图—证据支配反转，库内无子卡覆盖的新威胁面）、MobileWeave（程序优先的依赖链接任务合成：同预算对照证明依赖边本身是教会"组合"的训练信号）。排除 9：AdaptiveVPI / How Complete / CUA-SEE / OS-Omni / ICLWorld / EgoUseBench / GlassGround / StatePortal / UIAnchor（理由见 selection-021），不改其 L2。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| [2611.29847 MobileGrail](2611.29847/poster.png) | P3 | capability / F4,F2 | injection_defense_isolation / verifiable_execution_reward | 端侧 2B 护栏把"违规动作（commit 步）"与"干预决定（窗口内任一步）"拆开：MobileVeto 上 EIR 76.2 vs 提示版骨干 64.5、过早干预 58.6→5.2、良性误拦 75.7→15.7；GhostEI 在线 FAS 13→3 且 TC 48→58（PAS 12→18，VR 只降 7.6）；Snapdragon 8 Elite Q4_0 中位 4.70 s（护栏单次调用）。基准确为作者自建、OS-Sentinel 基线异常、2B 仍落后云教师 19.3 点 | 深蓝灰道闸时间轴（三轨：安全/干预/奖励）＋递归状态卡＋训练四格＋Table 1 全表内嵌条＋消融/在线双栏＋端侧时延表＋边界卡 | ready（程序化实检，pending_visual_qa） |
| [2611.24102 IDEA](2611.24102/poster.png) | P3 | capability / F4,F2 | injection_defense_isolation / environmental_injection_attacks（子卡 unassigned：权重侧后门） | 被植入后门的开放权重检查点干净验收通过、触发器出现才劫持：不看触发器、只用权重＋干净辅助集，意图反事实探测＋区域因果审计＋存在度门控 conformal——Qwen2.5-VL-3B 五族 TPR@1% 均值 0.972/最差 0.898（最佳基线 0.894/0.580），干净步开销 9–10%；两个盲测受害者上均非最佳但都 ≥0.88；FPR 保证是边缘的 | 淡紫灰坐标纸＋一次审计流程图＋u–v 象限示意＋五族触发表＋Table 2 热力表＋盲测/FPR 双栏＋开销与校准表＋边界卡 | ready（程序化实检，pending_visual_qa） |
| [2611.23860 MobileWeave](2611.23860/poster.png) | P3 | judgment / F3,F1 | exploration_driven_task_synthesis / verifiable_execution_reward | 任务先合成为可执行程序再写指令：类型化能力图＋显式值/对象依赖＋原生执行验证，指令与检查同源；同教师同 600 轨迹直接生成 29.2 vs 38.0；在 42 个"组成部分都会却串不成"的组合任务上，加 200 条独立目标轨迹 9.2→40.8，加 200 条依赖链接 60.1——依赖边再加 19.3 点；MobileGym 16.5→43.2，三个 Env OOD 基准 +8.6/+21.3/+17.6 | 麻布经纬管线图（能力图→程序 DAG→原生验证→同源任务）＋组合程序双线色示意＋主结果表与 Table 1 对照＋构造消融＋组合缺口阶梯＋子目标级失败类型条＋恢复/迁移双栏＋边界卡 | ready（程序化实检，pending_visual_qa） |

选择过程见 [selection-021.md](../research/scoring/runs/gui-rolling-20261023-01/selection-021.md)。**实数复核**：二十期目录与 README 行均为 60 篇（rolling run 41 篇），上期头部"61/42"系 selection-020 发布 2 篇却按 58→61 记账多计 1；本期按目录实数更新：二十一期合计 **63篇**（rolling run **44篇**）。本期三种不同版式，分别 2000×2880、1800×3300、1600×3070；三份 PDF 均单页。本期执行模型无图像输入，视觉 QA 以程序化三件套（姊妹仓 reel/qa-geo.js、qa-extra.js、qa-blank.py，另加 SVG 文字重叠/越界检查）在终版渲染结果上实检通过，记 pending_visual_qa；每张画布预检调整不计重做，0 重做 0 fail。各目录包含 PNG/PDF、SOURCE.md、QA.md 及本地可编辑 poster.html；HTML/assets 沿用既有忽略规则。

---

# 第二十二期 — gui-rolling-20261023-01 增量轮（2026-11-29 · 3 篇）

当日池 9 篇（P3/confirmed/to_l3，7 天窗口，全部未发布；即 selection-021 让位的 9 篇；L2 记录在 inc-l2-57/58/59/60）。2611.20488 EVIDENT、2611.20772 DroidPrefill 已在 selection-017 发布、未重选；老积压 99 篇未纳入。9 篇均按缓存全文核对（20753/30962 另有未截断全文），L2 字段与原文逐项一致，无 correction。实际执行模型 **glm-5.4[1m]**，单席串行，不冒称旧提示词中的 Opus 5.5。终选 3 篇：How Complete（RL 训练环境三维度一次只裁一维：单路径奖励把合法成功推成负优势 −0.354 vs +2.475、−10.53 点；功能裁剪 +4.52 全在未改动任务上——库内首张"训练环境该怎么建"的机制画报）、StatePortal（深层状态测试：检查点播种替代像素前缀、GUI agent 0%→10.4%，程序态 ∧ 视觉合取 oracle 视觉只能下调不能上调——库内首张软件测试/检查点合成画报）、GlassGround（截图 94.8 vs 可穿戴相机 48.5：中间观测把落差拆成像素来源 29.2–31.7 vs 呈现方式 14.7–17.1 pp，局部放大不缩小差距——C07 卡假设的直接反例）。排除 6：UIAnchor / AdaptiveVPI / CUA-SEE / ICLWorld / OS-Omni / EgoUseBench（理由见 selection-022），不改其 L2。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| [2611.23946 How Complete](2611.23946/poster.png) | P3 | judgment / F2,F1 | verifiable_execution_reward / exploration_driven_task_synthesis | 训练环境一次只裁一维、统一在完整环境评：只奖励一条参考路径使成功 51.61→41.08（191 vs 240/465）——七条同为 3 步的成功里六条编辑表路径优势 −0.354、唯一参考路径 +2.475；过滤无关记录 47.96/47.31/49.68 均低于 Full；关闭可裁功能反而 56.13（261/465），净 +21 全来自环境未改动的 71 个模板（101→128/213），未见模板 42→37；机制为响应平均下 episode 曝光正比于 T_i·A_i。§5.2 平衡实验与 MobileGym-Lite（55.48 vs 51.61）不在缓存，仅按摘要/结论定性呈现 | 冷灰蓝工程蓝图纸：POMDP 构建者蓝图条＋三维度裁法三栏＋Table 1–3 合并账本（内嵌条）＋优势反转组 / Fig. 2 分组双栏＋响应曝光与 episode 平衡条＋边界卡 | ready（程序化实检，pending_visual_qa） |
| [2611.23257 StatePortal](2611.23257/poster.png) | P3 | judgment / F2,F0 | verifiable_execution_reward / online_evaluation_methodology（B 类：GUI agent 作为测试工具 + 合取 oracle） | 深层状态测试的瓶颈在"到达"：同一像素动作空间下 GUI agent 冷启动 Start 7.8% / E2E 0%（408.3k token），播种合成检查点后 36.6% / 10.4%（CI 4.9–16.6，163.8k），StatePortal 经 hook 交付目标动作 27.5%（CI 19.3–36.1）；判卷要程序态 ∧ 视觉且视觉只能下调：judge 严格准确率 96.0%（κ=0.9173）、假接受 3.39%、假拒绝 4.88%，80 个程序态不可见故障视觉拒 77；1,361 次重放 98.90% 复现、中位 422 ms 零模型调用；11 个注册测试漏掉的真实 issue 上 8 个可比任务分离 7 个 | 象牙白＋酒红"深井双路"：像素前缀阶梯 vs 检查点直落＋检查点来源侧栏＋Start 之后三接口配置条＋合取 ∧ 门电路＋校准卡＋Table 2 全表（按模型分组、E2E 内嵌条）＋复用 / 真实缺陷双栏＋边界卡 | ready（程序化实检，pending_visual_qa） |
| [2611.33760 GlassGround](2611.33760/poster.png) | P3 | judgment / F3 | high_resolution_target_localisation / online_evaluation_methodology | 截图全屏显示在原手机上再由 4 种可穿戴设备 × 4 种光照拍摄、GUI 状态/指令/目标固定：十个开源模型均值 Clean 94.8 → Resized 85.4 → Warped 77.7 → Physical 48.5，最后一步占 29.2；像素来源 29.2–31.7 pp vs 呈现方式 14.7–17.1 pp；截图排名不代表相机排名（极差 4.3→16.3 pp，Qwen3.8-27B 垫底→第一）；ReGround 48.5→59.4 但 Warped→Physical 差距 29.2 vs 30.5，几何矫正到 Oracle 63.1 仍低 Clean 31 点；PairDistill +9.4/+12.2（SFT 已占 +5.4/+7.6），未见设备 +8.7/+13.9、iOS +8.9/+12.1，叠加放大 69.6/64.4 未封口；单步静态 grounding、offline | 浅薄荷＋石油绿"观测级联"：配对构造四步流程＋四段观测级联条（附分解）＋十模型 Clean–Physical 哑铃图＋ReGround / 矫正双栏＋PairDistill 五级阶梯表与迁移注＋边界卡 | ready（程序化实检，pending_visual_qa） |

选择过程见 [selection-022.md](../research/scoring/runs/gui-rolling-20261023-01/selection-022.md)。**实数复核**：二十一期目录与 README 行均为 63 篇（rolling run 44 篇），本期按目录实数更新：二十二期合计 **66篇**（rolling run **47篇**）。本期三种不同版式，分别 1700×2460、1700×2975、1600×2592；三份 PDF 均单页。本期执行模型无图像输入，视觉 QA 以程序化三件套（姊妹仓 reel/qa-geo.js、qa-extra.js、qa-blank.py，另加 SVG 文字重叠/越界与文字越出矩形检查）在终版渲染结果上实检通过，记 pending_visual_qa；每张画布预检调整不计重做，0 重做 0 fail。各目录包含 PNG/PDF、SOURCE.md、QA.md 及本地可编辑 poster.html；HTML/assets 沿用既有忽略规则。
---

# 第二十三期 — gui-rolling-20261023-01 增量轮（2026-12-01 · 1 篇 · selection-024）

当日池 6 篇（P3/confirmed/to_l3，7 天窗口，全部未发布；即 selection-023 复核过的同 6 篇；L2 记录在 inc-l2-57/58/59/60 及 C-023-1 修订版 inc-l2-58-rev1-34466）。2611.20488 EVIDENT、2611.20772 DroidPrefill 已在 selection-017 发布、未重选；老积压 99 篇未纳入。6 篇均按缓存核对（20753/30962 另有未截断全文；34466 全缓存逐段读完并逐数复算），L2 字段与原文一致，无 correction。实际执行模型 **glm-5.4[1m]**，单席串行，不冒称旧提示词中的 Opus 5.5。终选 1 篇：EgoUseBench（selection-023 第二备选，C-023-1 修订落地、重议条件满足；按收窄口径制作——汇总落差 22.7 点里 21.9 来自第一人称指称 grounding、执行中演化只再掉 0.8，特有损失集中在 Refresh–Replace / Wake-up 子类，主导失败类是 Intent Continuity 与 Linking；Clarify 为 oracle 回复等作边界）。排除 5：ICLWorld / CUA-SEE / UIAnchor / AdaptiveVPI / OS-Omni（理由见 selection-024），不改其 L2；selection-023 终选 0、未立期。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| [2611.34466 EgoUseBench](2611.34466/poster.png) | P3 | judgment / F4,F2 | online_evaluation_methodology / agent_initiated_user_interaction | 同一 200 任务三设置配对：CU 86.1 → Offline 64.2 → Online 63.4（六模型均值），22.7 点落差里 21.9 是从录像 grounding 指称、执行中演化只再掉 0.8；演化特有损失集中在 Refresh–Replace（4/6 模型下降、Doubao −33.4、Kimi −20.0）与 Wake-up（98 Graft 任务三模型一致低于 Concurrent，DeepSeek −20.4）；§4.6 主导失败类是 Intent Continuity（Terra/DeepSeek 45.7%）与 Context Grounding/Linking（Kimi/qwen 50.0%），Execution Adaptation 无占比；Clarify 回复为固定 oracle 答案、每条件单次运行、本地克隆站 | 炭黑琥珀"拆账台"：三设置机制图（式 (1) 可接受集移动 + 三类更新芯片）+ 落差瀑布 + 逐模型表 + 子类 Δ 发散条网格（9 子类 × 6 模型 + 均值）+ 三条件小多图（Arrival / Retention / Cue）+ Figure 5 / Table 4 双注 + 失败分类三条 + 边界卡 | ready（程序化实检，pending_visual_qa） |

选择过程见 [selection-024.md](../research/scoring/runs/gui-rolling-20261023-01/selection-024.md)。**实数复核**：二十二期目录与 README 行均为 66 篇（rolling run 47 篇），本期按目录实数更新：二十三期合计 **67篇**（rolling run **48篇**）。本期一种版式，1600×3772；PDF 单页。本期执行模型无图像输入，视觉 QA 以程序化三件套（姊妹仓 reel/qa-geo.js、qa-extra.js、qa-blank.py，另加 SVG 文字重叠/越界/越出面板、条内标签、元素越出内容盒与 PNG 四边像素边距检查）在终版渲染结果上实检通过，记 pending_visual_qa；判终版前的画布预检调整不计重做，0 重做 0 fail。各目录包含 PNG/PDF、SOURCE.md、QA.md 及本地可编辑 poster.html；HTML/assets 沿用既有忽略规则。


---

# 第二十四期 — gui-rolling-20261023-01 增量轮（2026-12-02 · 3 篇 · selection-025）

当日池 8 篇（P3/confirmed/to_l3，7 天窗口，全部未发布；新进 3 篇的 L2 在 inc-l2-62，其余 5 篇在 inc-l2-57/58/59/60）。2611.20488 EVIDENT、2611.20772 DroidPrefill 已在 selection-017 发布、未重选；老积压 99 篇未纳入。8 篇均按缓存核对（20753/30962 另有未截断全文）：新进 3 篇的 L2 判断与原文一致，记 2 条非阻断勘误（C-025-1：41659 q3_loss 的“最佳模型 18.4”应为 Table 2 最高的 42.2；C-025-2：39728 biggest_gap 的“88.5% 升级率”应为 45/52 = 86.5%），0 篇实质退回。实际执行模型 **glm-5.4[1m]**，单席串行，不冒称旧提示词中的 Opus 5.5。终选 3 篇：Visual Authority Drift（非对抗的界面设计就诱导过度授权：任务成功与最小权限正确分道扬镳，库内首张“授权正确性”画报）、Screenshots Are Not State（验证该放在提交边界而不是每一步：VCR / SER / HEP 必须并读，库内首张“验证位置”画报）、Time to Ground（以专家每题时间为参照的精度—时间联合度量：thinking / 放大降效率、时敏瓶颈在何时答，库内首张“grounding 效率 vs 人类”画报）。排除 5：ICLWorld / CUA-SEE / UIAnchor / AdaptiveVPI / OS-Omni（重议前提均未满足，理由见 selection-025），不改其 L2。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| [2611.38080 Visual Authority Drift](2611.38080/poster.png) | P3 | judgment / F4 | injection_defense_isolation / online_evaluation_methodology | 不用攻击，只把“所有照片”加粗并预选：三个 GUI agent 单权限任务成功 98–100% 而最小权限正确率 12–40%；反向预选最小权限则成功率掉到 64%（LPR 96）——授权正确必须与任务成功分开报；MAV（不看截图的验证器 + 双向重检）把 Broad / Deny 条件 LPTSR 拉到 96–100%、比 FPV 少 30.6% token，但双权限上两种模型都不及 Vanilla（本席按 Table 9/10 复算）；自建 Web 应用、单种子、对抗内容未测 | 暖纸双尺：匹配接口示意（中性 vs Broad–Dual-Cue 两张权限对话框）+ 四机制芯片 + 三指标条 + 11 条件 × 3 模型 TSR/LPR 哑铃小多图 + Broad–Dual-Cue / Friction 下 5 防御 × 3 模型 LPTSR 条组 + MAV 四步流 + Table 7 消融阶梯 + 双权限 Table 9/10 摘录 + 边界卡 | ready（程序化实检，pending_visual_qa） |
| [2611.39728 Screenshots Are Not State](2611.39728/poster.png) | P3 | judgment / F2,F5 | learned_outcome_and_process_judges / agent_loop_context_control | 把验证从“每一步”挪到 K≪T 个提交边界：逐步视觉 critic 在 120 条真实桌面轨迹上把 63 条干净轨迹全部误杀（效用 0%、2.9 s/步），提交汇 + 校准后假杀 17.5–19.0%、效用 81–83%；单帧判屏外状态 AUROC 0.523；HealthAdminBench N=52 SER 61.5→1.9% 的同一条线上自主 VCR 38.5→11.5%、45/52 回合升级——SER 必须与 VCR / HEP 并读；单作者、被评软件为其公司产品、子研究样本小 | 墨青提交边界轨道：15 步轨迹带 2 个提交汇（上排逐步 critic 芯片、下排四步阶梯）+ 假杀复合曲线 + 单帧 / 双帧 AUROC 条 + Table 3 纯像素五行条组 + ShoppingAdmin 调用 / SER 对 + 3-app SER 阶梯 + Table 1 全表 + 其余套件双栏 + 边界卡 | ready（程序化实检，pending_visual_qa） |
| [2611.41659 Time to Ground](2611.41659/poster.png) | P3 | judgment / F0,F1 | high_resolution_target_localisation / online_evaluation_methodology | grounding 只报精度会奖励“多想、放大”：SS-E 9,160 题（43.8% 时敏）× 11 位专家每题时间 → H-GATE；开源模型在 ScreenSpot-v2 上最高 H-GATE 79.8 已超专家 66.7，到时敏小目标的 SS-E 最高 43.0（专家 66.2）；每个配置 Acc-S→Acc 掉 5.5–14.3 点（找对了但答早 / 晚）；thinking 掉 7.7–25.0 点、放大 9 对全掉、显式“等”把 0.0% 变 48.8%；只评开放权重模型、H-GATE 未经经验校验 | 米白计时评分卡：H-GATE 时间尺 + 六个示例分 + SS-E 构成条与采集 / 标注 / 审查 / 人类时间四步 + 五基准人类 vs 表中最佳点图 + 12 配置 Acc-S→Acc 双层条 + 失败机制 / 等待干预侧栏 + thinking 三对哑铃 + 放大与预算注 + GPU 表 + 边界卡 | ready（程序化实检，pending_visual_qa） |

选择过程见 [selection-025.md](../research/scoring/runs/gui-rolling-20261023-01/selection-025.md)。**实数复核**：二十三期目录与 README 行均为 67 篇（rolling run 48 篇），本期按目录实数更新：二十四期合计 **70篇**（rolling run **51篇**）。

---

# 第二十五期 — gui-rolling-20261023-01 增量轮（2026-12-08 · 3 篇 · selection-028）

当日池 4 篇（P3/confirmed/to_l3，7 天窗口，全部未发布；新进 4 篇的 L2 在 inc-l2-65 / 66）。2611.20488 EVIDENT、2611.20772 DroidPrefill 已在 selection-017 发布、未重选；老积压 98 篇未纳入。4 篇均按节选缓存全读核对：L2 判断字段与原文一致，记 2 条非阻断勘误（C-028-1：05190 subcard C34 把基线 AUROC 写成"多在 0.1–0.76"，漏掉同为一致性类的 IBD-PSC 14/15 设置 0.861–0.994；C-028-2：07560 biggest_gap 的增益区间漏了 BFCL +2.0），0 篇实质退回。实际执行模型 **glm-5.4[1m]**，单席串行，不冒称旧提示词中的 Opus 5.5。终选 3 篇：Confidently Wrong（验证器学的是视觉合理性而非正确性——固定正确性、只动合理性的探针 + 只换负例的 matched control，库内首张"验证器决策变量"画报）、CORA（候选池无益时选择无能为力——独立修复 agent 生成池外动作，同数据同 token 下比 matched editor 净增 +0.7～+2.4，库内首张"生成式修复"画报）、Afterglow（"看哪里"分不开触发步与干净步、"要多看一眼才够"分得开——注意力抑制下的证据持续性，库内首张测试时逐步后门检测；按 C-028-1 收窄口径制作）。落选 1：SPACE（Act 部分与 PACT 同轴，Plan 部分依赖可执行状态检查，GRPO 对照疑为崩塌模型且基线配平未缓存；理由与回池触发见 selection-028），不改其 L2；026 / 027 两期 0 发布、未立期。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| [2612.07265 Confidently Wrong](2612.07265/poster.png) | P3 | judgment / F2 | learned_outcome_and_process_judges / simulated_lookahead_selection / high_resolution_target_localisation | 现成 grounding verifier 判的是合理性不是正确性：固定正确性、只动合理性的探针上接受 64.7% 的"合理但错误"候选（次注意力峰 84.3%），正确−次峰 margin 文本 15.2 / 图标 0.9 点；自然分布上五个 grounder 四个的错误被拒不到一半（pooled V_miss 36.6%）；同 checkpoint / 同折 / 同预算只换负例的 matched control 0.847 vs 重训 0.904，错误预测被拒率 36.6%→86.1%（FRR 22.1%），离线纠正 +1.83（help 44 / hurt 15）、同池 oracle 72.11 | 灰绿审计记录纸：截图探针示意（①–④ 标记）+ 接受率五条 + 文本 / 图标 margin 对 + Table 2 五 grounder×六领域热力表 + 四节点负例阶梯 + 工作点 / 自参照信号 / 纠正闸门三栏 + 边界卡 | ready（程序化实检，pending_visual_qa） |
| [2612.07560 CORA](2612.07560/poster.png) | P3 | capability / F1,F2 | simulated_lookahead_selection / trajectory_level_policy_training | 候选池无益时打分无用：离线易错状态上 57.9% 无经验证的有益候选；独立修复 agent Locate / Generate / Anticipate 由同快照配对续跑的终端效用差监督——executor 冻结、同 token 预算下 AppWorld 46.1→50.4、BFCL 68.6→70.6、WebArena 40.0→46.7、OSWorld 49.1→56.4，相对同数据 matched editor 净增 +0.7～+2.4；Generate 份额 +3.0 / +3.6（ID / OOD），有害替换 4.0%，headline 含蒸馏 | 车间工单：选择 vs 生成对照示意 + Table 4b 覆盖率两条 + Locate / Generate / Anticipate 三工位 + 快照分叉配对续跑示意 + Table 3 四组同预算条 + Table 5 站点消融表 + 边界卡 | ready（程序化实检，pending_visual_qa） |
| [2612.05190 Afterglow](2612.05190/poster.png) | P3 | capability / F2,F4 | injection_defense_isolation / environmental_injection_attacks | "看哪里"分不开、要多看一眼才够分得开：对截图注意力加 log γ 抑制，触发动作的证据在 γ=0.001 仍留约一半、合法动作几乎消失；15 设置 AUROC 0.964–1.000、FPR 0.7–5.0%，但相对最强基线增益 6/15 ≥0.05、5/15 <0.01；知晓防御的 VEP 正则化把 AUROC 压到 0.78–0.85 且未报固定 FPR 下 TPR；白盒 7B 开放权重、约 200 个干净步 | 暗夜余晖：两类现有信号区间条 + 注意力抑制示意与三条公式 + 证据持续性曲线（示意）+ 五枚流程芯片 + 15 设置表（含相对最强基线增益）+ 骨干迁移与模块消融条 + 自适应攻击格 + 边界卡 | ready（程序化实检，pending_visual_qa） |

选择过程见 [selection-028.md](../research/scoring/runs/gui-rolling-20261023-01/selection-028.md)。**实数复核**：二十四期目录与 README 行均为 70 篇（rolling run 51 篇），本期按目录实数更新：二十五期合计 **73篇**（rolling run **54篇**）。本期三种不同版式，分别 1600×2760、1500×2820、1700×2900；三份 PDF 均单页。本期执行模型无图像输入，视觉 QA 以程序化三件套（姊妹仓 reel/qa-geo.js、qa-extra.js、qa-blank.py，另加 SVG 文字重叠 / 越界 / 半进半出矩形、HTML 文字块重叠、元素越出内容盒、PNG 四边像素边距、PDF 栅格空带、文字—底色对比度抽样与 CDP 逐节点字体核查）在终版渲染结果上实检通过，记 pending_visual_qa；判终版前的画布预检与文字修订不计重做，0 重做 0 fail。各目录包含 PNG/PDF、SOURCE.md、QA.md 及本地可编辑 poster.html；HTML/assets 沿用既有忽略规则。
---

# 第二十六期 — gui-rolling-20261023-01 增量轮（2026-12-10 · 2 篇 · selection-029）

当日池 3 篇（P3/confirmed/to_l3，7 天窗口，全部未发布；2612.05569 的 L2 在 inc-l2-65，2612.11116 在 inc-l2-67，2612.12163 在 inc-l2-68）。老积压 99 篇未纳入；本班期间新落盘的 inc-l2-69（3 篇 P3/confirmed/to_l3）按总控口径属今日新候选、不在本期池内。3 篇均按节选缓存全读核对（均无未截断全文）：L2 判断字段与原文一致，记 1 条非阻断勘误（C-029-1：11116 subcard C06 把 Ground-then-Reground 的通用组点击准确率写成 vanilla 的 83.0，实为 68.1；biggest_gap 的“Blocked / Disabled 拒答 ≤3.2%”只对 Grounding + cond. 成立），0 篇实质退回。实际执行模型 **glm-5.4[1m]**，单席串行，不冒称旧提示词中的 Opus 5.5。本期新增数字表纪律：制图前把每个数字定位到节 / 表 / 行列写进 SOURCE.md，制图后用脚本把 PDF 文本层的数字逐个回查缓存。终选 2 篇（不为凑 3 篇）：LookAgain-CUA（把“何时再看一眼”做成可学习的观察边界——执行前证据接地的多操作块 + 目标模型自改写 SFT + 成本感知 RL；3×3 同预算网格拆账：成功率增益约一半来自 RL 本身，省调用 −31.3% 才是边界监督的独立贡献；库内第一张以观察本身为成本对象的画报）、ClickWise（目标看得见 ≠ 点得动：可操作性 = 可见 ∧ 可达 ∧ 启用的四 split 拒答基准；拒答训练不迁移到被挡 / 被禁用的目标，同一模型“会判、不会拒”——同样 2 次调用只换第二次调用的输出格式，平均拒答 15.3%→54.2%；库内第一张 grounding 拒答判定画报；按 C-029-1 更正口径制作）。落选 1：SPACE（与 028 相比没有新材料，三条实质理由原样成立；本期 12163 恰好给出了 SPACE 缺的同预算拆账，更说明它撑不起一张机制归因画报；理由与回池触发见 selection-029），不改其 L2。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| [2612.12163 LookAgain-CUA](2612.12163/poster.png) | P3 | capability / F0,F5 | agent_loop_context_control / trajectory_level_policy_training / exploration_driven_task_synthesis | 截图式 CUA 一次模型调用只做一个操作、每个操作都重看一眼：把“何时再看一眼”做成可学习的观察边界——块内每个动作须有执行前可得的证据（Definition 1），移除边界只能由 START 及更早的证据证明；目标模型自改写后 SFT 得 BoundaryTrace-SFT（OSWorld 48.20→47.00、调用 −38.6%），成本感知 RL 得 LookAgain 55.03、调用 −31.3%、成本 −45.9%；3×3 同预算网格拆账：+6.83 里 +2.96 / +3.60 是基座单独做 RL 就能拿到的（43%–53%），同做成本感知 RL 时 BoundaryTrace 初始化多 +3.23（L2 记录的置信区间含零，附录未缓存）；只换监督文本 36.75→47.00，成本感知 RL 比任务奖励多保住分组（分块率 26.36%→39.74%）；单骨干 Qwen3.5-27B、RL 环境是 CUA-Gym、缺“朴素合并”SFT 对照、迁移只有 WebArena-Verified（25.94→28.31） | 黄黑警示带分镜板：分镜（START 截图帧 + ①–④ 操作芯片 + 可去除边界药丸 + 停止记录 + Definition 1 四条件 + 两道障碍）+ 七枚流水线芯片 + Table 1 3×3 网格（成功率大数字 + 质量率 + 成本条 + RL 增量）+ 九系统调用 / 派发双条 + Table 2 双条 + 奖励读法卡 + Table 3 散点 + 边界卡 | ready（程序化实检，pending_visual_qa；数字表首检 1 处标错，重做 1 次后通过） |
| [2612.11116 ClickWise](2612.11116/poster.png) | P3 | judgment / F2 | online_evaluation_methodology / high_resolution_target_localisation | 目标看得见 ≠ 点得动：可操作性 = 可见 ∧ 可达 ∧ 启用，现有拒答评测只测“目标缺失”。ClickWise 3,473 对 / 97 个应用，四个 split 各破一条条件；vanilla grounding 下 GUI 专用组（7 个）对 Missing 拒答 13.6%，对 Blocked / Disabled 只有 0.3% / 0.1%，四个“目标缺失”拒答训练模型都不超过 2.0%，三轮“点了没反应”反馈后仍点 91.5%；同一模型“会判、不会拒”：同样的初始点击、同样 2 次调用，第二次调用从重新 grounding 换成判断 Yes / No，平均拒答 15.3%→54.2%（仅换输出格式即 48.0%），代价点击准确率 −4.4、多一次调用，15 模型 Overall 55.9→75.4；Disabled 上 7–9B 模型被要求判断也只拒 14.8–29.6%；单步静态截图基准、judge 是同一模型、37% 的轨迹协议未缓存 | 淡藕白四联检票票根：式 1 四个 split 的示意屏幕（票头四色 + 打孔虚线 + V / R / E 条件灯）+ Table 2 三组四色条与单模型小表 + 反馈三轮点线 + 问法拆解六柱阶梯（只换输出格式 / 再加审阅者提示）与四张卡 + Ground-then-Judge 后 Blocked / Disabled 区间条与恢复统计 + 外部基准与两个已有方法三栏 + 边界卡 | ready（程序化实检，pending_visual_qa） |

选择过程见 [selection-029.md](../research/scoring/runs/gui-rolling-20261023-01/selection-029.md)。**实数复核**：二十五期目录与 README 行均为 73 篇（rolling run 54 篇），本期按目录实数更新：二十六期合计 **75篇**（rolling run **56篇**）。本期两种不同版式，分别 1600×3830、1560×3520；两份 PDF 均单页。本期执行模型无图像输入，视觉 QA 以程序化三件套（姊妹仓 reel/qa-geo.js、qa-extra.js、qa-blank.py，另加 SVG 文字重叠 / 越界 / 半进半出矩形、HTML 文字块重叠、元素越出内容盒、PNG 四边像素边距、PDF 栅格空带、文字—底色对比度抽样、CDP 逐节点字体与 cmap 缺字核查）在终版渲染结果上实检通过，记 pending_visual_qa；另加“数字表逐项对原文”首检（PDF 文本层数字逐个回查缓存，派生数给算式重算）：12163 首检发现 1 处数字标错，判 fail 后重做 1 次（同一轮内 3 次渲染，如实记入 QA.md），改后通过；11116 首检 0 错误、0 重做；本期重做 1、fail 0。判终版前的画布预检调整不计重做。各目录包含 PNG/PDF、SOURCE.md、QA.md 及本地可编辑 poster.html；HTML/assets 沿用既有忽略规则。

---

# 第二十七期 — gui-rolling-20261023-01 增量轮（2026-12-11 · 3 篇 · selection-030）

当日池 4 篇（P3/confirmed/to_l3，7 天窗口，全部未发布；2612.14401 / 2612.15112 / 2612.04217 的 L2 在 inc-l2-69，2612.05569 在 inc-l2-65——其批文件 12-04 09:10 在班首尚在窗内、班内滑出）。老积压 99 篇未纳入；本班巡检新落盘的 inc-l2-70（2 篇 P3/confirmed/to_l3）按总控口径属今日新候选、不在本期池内。4 篇均按节选缓存全读核对（均无未截断全文）：L2 判断字段与原文一致，记 1 条非阻断勘误（C-030-1：15112 的 q3_loss / facts / biggest_gap 把 Table 4 单行梯度行的“覆盖 0.00”写成“回放读取覆盖 0.00”，回放行在 Rule 2 下原表为“—”），0 篇实质退回。实际执行模型 **glm-5.4[1m]**，单席，不冒称旧提示词中的 Opus 5.5；前席做完两张半之后运行中断、无回执，本席接手收尾（补完 15112 的 QA.md 与全套实检，逐数复核前席两张，14401 的口径标签重做 1 次）。终选 3 篇：Safety Gates（把“执行了的误点率 ≤ α”做成有有限样本保证的量——Learn then Test 固定序检验联合校准两级级联的三个阈值，再用 500 次校准抽样、跨平台迁移和合成弹窗去压这条保证；库内首张执行风险保证画报，已有的校准类画报校的是评估器 / 验证器阈值）、What You Type Is What Leaks（通道 × 观察者的双重隔离：同一段文本放进训练行的四个位置，模型用户读 w·δ、服务器读 δ 分开量；记住的是输出里预测不出的文本，屏幕与历史里的不记；库内首张训练期记忆 / 梯度泄露画报，现有主卡不覆盖、记为新卡线索，CAPED 管的是推理时截图遮蔽）、ShellOrScreen（把“助理能否用电脑上的情境决定行动及通道”做成 207 个可执行任务，用四级信息阶梯把缺口拆到“拿到并认出情境事实”这一级；库内首张未言明情境 / 共同背景画报）。落选 1：SPACE（连续第三期；没有新材料，三条实质理由经原文核对原样成立；理由与回池触发见 selection-030），不改其 L2。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| [2612.14401 Safety Gates](2612.14401/poster.png) | P3 | capability / F2,F4 | injection_defense_isolation / learned_outcome_and_process_judges | 验证器分数不等于风险保证：执行前护栏只报基准准确率、不约束实际执行的误点率（验证器 ≥ 0.5 即执行仍留 8.8%）。便宜优先的两级级联（SigLIP 2 裁剪打分 → 一次 VLM 自检）把三个阈值用 Learn then Test 固定序检验联合校准：272 题干净测试集上 4B 级联把执行风险守在 1.5 / 3.3 / 7.7%（α=0.02 / 0.05 / 0.10），500 次校准抽样里总体风险超限 5.0 / 0.2 / 2.2%（朴素阈值 77.2 / 31.6 / 46.4%、1D CRC / CORA 37.0 / 39.4 / 34.4%），少调 26.8%–43.0% 的 VLM；换到 Web 零样本破界（5.1% @α=0.05），任务回显弹窗下 4B 自检 AUROC 掉到 0.372、干净校准的级联风险 53.3%，重校准只能靠 100% HOLD 恢复；HOLD 25.9%–79.5%、九种对比方法里没有上下文内防御 / 检测器基线、共享盲点证据只来自一种合成弹窗、静态单步、单一 agent | 深青闸机室：四格口径卡（16.8% / 16.8% / 8.8% / R ≤ α）+ 级联流程图（agent → Stage 1 → 三路 → Stage 2）+ 校准四联格 + Proposition 1 条 + 500 次抽样超限率分组柱（δ 虚线）+ 九种方法 × 三档矩阵（R 色格、摩擦细条、VLM 调用）+ AUROC 三点折线（容量对独立性）+ 留一平台迁移与干净→弹窗两张条形图 + 重校准硬下限条 + 部署四项 + 边界卡 | ready（程序化实检，pending_visual_qa；口径标签重做 1 次后通过） |
| [2612.15112 What You Type Is What Leaks](2612.15112/poster.png) | P3 | capability / F0 | unassigned（现有主卡不覆盖训练期记忆 / 梯度泄露，记为新卡线索） | 数据留在设备 ≠ 隐私留在设备：联邦训练记住的是“在输出里、又预测不出”的文本。同一个 secret 放进四个角色——键入且不在输入里的在所有者模型 101 个候选中 54 / 54 排第一、41 个逐字写出，任务里也写 / 只在历史 / 只画在截图上的与未训练对照无异（两个骨干）；全局模型每轮只读到稀释后的 w·δ（第 30 轮 9 个十份 secret 有 7 个进 top-5），服务器看到未稀释的 δ，单行梯度可读出所有输入通道、知情服务器回放一轮读出 4 / 4 键入 secret；客户端用公开参考模型在训练前找出会被记住的 token——Rule 1（只改损失）把全局 top-5 从 7 / 5 降到 0 / 0、步骤成功率 −0.5 点，但服务器那一路关不上（回放仍 4 / 4），要靠 Rule 2（代价未见于缓存）；只对 action-only 监督成立、知情服务器 + 无安全聚合、真实文本只测六轮 × 三个用户、每角色集每骨干一次运行 | 浅草纸训练台：一行训练数据五槽位（四个角色各标去向）+ 两道闸门（在输出里吗 / 预测得出吗）+ Table 2 五角色 × 两骨干条与三列数 + 横幅实验 / 点入的 PIN / 83 个真实用户三卡 + 模型用户对服务器两栏 + Table 3 真实文本找回率 + Rule 1 / Rule 2 与代价卡 + Table 4 八行 × 四列（着色标该路是否被关上）+ 边界卡 | ready（程序化实检，pending_visual_qa） |
| [2612.04217 ShellOrScreen](2612.04217/poster.png) | P3 | capability / F0,F2 | agent_initiated_user_interaction / online_evaluation_methodology | 请求只说一半，其余留在电脑上：ShellOrScreen 207 个任务（61 个模板）把情境放进电脑状态、请求一个字不提，shell 与屏幕随时可切；15 个模型里最好的 Claude Opus 5.5 只过 59.9%，13 个不到一半，“进行中的活动”组所有模型不到 40%；同一批 7 个模型 × 61 个任务上只往指令里多给一样东西：无引导 37.5% → 提醒 44.0% → 情境事实 67.9% → 用户真意 82.2%，两条已发表的通道规则只让平均成功率变 +1.6 / −3.5 点——“没想到去看”只占 6.5 点，大头在拿到并认出情境事实；“何时问”只在搬家任务族上测；每模型每任务一次运行、用户由固定回复模拟、事实臂是 oracle 式信息 | 冰蓝方格纸 + 四级阶梯：任务解剖（请求 + 四类已备好的事实与任务数 + 三步）+ 四级信息阶梯（四根柱、三段增量）+ 通道规则指针（+1.6 / −3.5 对噪声带）+ 15 行 × 6 列主表色块 + 何时问 2×2 决策卡 + 失败的形状三卡 + 边界卡 | ready（程序化实检，pending_visual_qa） |

选择过程见 [selection-030.md](../research/scoring/runs/gui-rolling-20261023-01/selection-030.md)。**实数复核**：二十六期目录与 README 行均为 75 篇（rolling run 56 篇），本期按目录实数更新：二十七期合计 **78篇**（rolling run **59篇**）。本期三种不同版式，分别 1700×4037、1600×3917、1520×3478；三份 PDF 均单页。本期执行模型无图像输入，视觉 QA 以程序化三件套（姊妹仓 reel/qa-geo.js、qa-extra.js、qa-blank.py，另加 SVG 文字重叠 / 越界 / 半进半出矩形、HTML 文字块重叠、元素越出内容盒、PNG 四边像素边距、PDF 栅格空带、文字—底色对比度抽样、CDP 逐节点字体与 cmap 缺字核查）在终版渲染结果上实检通过，记 pending_visual_qa；另做“数字表逐项对原文”首检（PDF 文本层数字逐个回查缓存，表类逐格对缓存对应行）：15112 首检 0 错误、0 重做；04217 前席首检 0 错误、0 重做，本席在仓库外副本复跑实检、读数逐项一致；14401 前席首检 0 错误，本席接手逐数复核时发现口径卡两个分母同名易混（16.8% 是全部 909 个干净任务、19.1% 才是 272 题测试集），改标签后重做 1 次通过；本期重做 1、fail 0。判终版前的画布预检与定稿前修订不计重做。各目录包含 PNG/PDF、SOURCE.md、QA.md 及本地可编辑 poster.html；HTML/assets 沿用既有忽略规则。

---

# 第二十八期 — gui-rolling-20261023-01 增量轮（2026-12-14 · 2 篇 · selection-031）

当日池 2 篇（P3/confirmed/to_l3；2612.15715 / 2612.16433 的 L2 在 inc-l2-70，批文件 12-11 落盘、12-18 滑出 7 天窗口）。按规范池 <3 本应跳过（CUA 已连续 3 天），lead 特此授权“小池编辑”：两篇都值得做则终选 2。老积压 100 篇未纳入；本班 Grok collect 新进 3 篇（inc-l1-113）仍在 L1/L2，不在本期池内。2 篇均按节选缓存核对（均无未截断全文）：L2 判断字段与原文一致，0 correction。实际执行模型 **glm-5.4[1m]**，单席，不冒称旧提示词中的 Opus 5.5。终选 2、落选 0：ProvDOM（库内首张“执行来源”画报：浏览器 DOM 不记谁改了什么，已被页面接纳的第三方脚本无需注入指令就能原地改写第一方状态；收益归因靠“同一批 provenance 标签、只改用法”的消融——只作注释不降 ASR，系统按标签执行才降，相关性过滤只省 token；与在库 2612.14401 Safety Gates 同落 injection_defense_isolation 但不同轴：14401 管的是同一批验证器分数怎样变成有保证的执行线，本文管的是 agent 看到的表示里多出一个信号并按它执行）、Screenshot or Text Memory（基准审计 + 已发表方法的收益归因：14 个基准 5,152 个任务里只有 5 个测 pixel memory；DualMem 在 AndroTMem 上的领先经邻居屏幕 / 他轨迹池 / 漏检索对照归到轨迹上下文而非条目像素；库内评测方法论族最重，但没有一张问“基准测的是不是它声称的能力”）。

| paper | 档位 | q3 / 族 | 主卡 | 问题一句话 | 版式骨架 | QA |
|---|---|---|---|---|---|---|
| [2612.15715 ProvDOM](2612.15715/poster.png) | P3 | capability / F4,F0 | injection_defense_isolation / structured_screen_observation / environmental_injection_attacks | 浏览器给 agent 的 DOM 只留最终值、不记谁改了什么：已被良性页面接纳的第三方脚本无需注入指令就能原地改写第一方状态（In-Page State Forgery：把 20 改成 200、换购买去向、改可用性、移除必需控件）。ProvDOM 在浏览器执行层（PageGraph）给每个节点记下 created_by / edited_by；五种处理策略共用同一批标签、只改用法——只作注释 ASR 96.5 / 70.0 / 92.6 / 98.2 与无防御 93.4 / 72.7 / 96.4 / 93.4 相当，Drop / Quarantine / Guarded Quarantine 才把 ASR 压到 0.0 / 0.0 / 3.4 / 10.5%（良性 TSR 79.2%，无防御 84.7%；结构推断 UCM 69.2–100.0%、良性 51.4%），再加相关性过滤 ASR 相当、只省 3.6% token（WebArena 上目标存活 @20 仅 46.6%）；原型每步 +8.7 s / 每页 147 MB；单购物站、12 任务、单骨干、ASR 分母随防御变、无自适应攻击，间接影响（applyPromo / 祖先 CSS / 删除节点）穿过边界 | 赭石出处账簿：深褐横幅 + 三个 DOM 节点各带 created_by / edited_by（示意）+ P(v) 公式 + PageGraph → origin → 节点三枚芯片 + 五种只改用法的处理策略（只给模型看 / 系统执行药丸）+ IFC 与执行来源之别一行 + Table 2 七行 × 四攻击 ASR 色格 / TSR 小字 / 良性 TSR 条 + 表注 + token 变化三根条与开销 ｜ Table 3 WebArena 三行 × 五档条 + 边界卡 | ready（程序化实检，pending_visual_qa） |
| [2612.16433 Screenshot or Text Memory](2612.16433/poster.png) | P3 | judgment / F2,F1 | online_evaluation_methodology | 公开 GUI agent 基准几乎不测 pixel memory：一个任务只有同时满足“携带视觉项、来源不可重开、当时写下的文本记录不够用”才算测它；审计 14 个基准 5,152 个任务，候选只有 5 个、全在 MemU-Bench，之外的 487 个视觉项（408 个任务）全部可重开，唯一保持像素优势的候选也被 GPT-6.2-astra 的任务无关 caption 关掉；AndroTMem 上 DualMem 的截图记忆领先 caption 5.3±1.1 点（prompt token 17.7k 对 5.0k），但 8 个 source − neighbour 对比全过 ±2.5 点等价、换他轨迹池后 img 降 3.9±1.1 而 cap 只降 1.1（领先减半到 2.5）、检索漏掉全部源屏幕仍 5.7±1.6——领先来自轨迹上下文不是条目像素；不可恢复视觉项的配对套件上截图对 OCR 的领先在视觉项比文本项大 68±10 / 36±10 / 10±12（coarse / medium / fine），Opus 的任务无关 caption 在 96 个更细条目上落后 41±12、列举属性后达 98、12 个产品同屏时 look-alike caption 仍落后约 20 点；人工核验只有一名研究生 160 个任务、标注者同时是被评 reader、归因全是离线回放、只有 Android、live 只判第一个动作 | 印相版接触印样：黑色片边横幅 + 三道条件门（→ 三项都成立才测）+ 公平记录 / 5 点边界 + 审计标注核验卡 + Table 1 十四行条形（任务 / 视觉 / 不可恢复 / 候选红点）+ 合计行 + 四段读数 + AndroTMem 归因七条读数 + 换池六根条 + Table 2 七行 × 11 列色格（drawn / real photos / live）+ 读法注 + Table 3 右半五行 × 四列 + 边界卡 | ready（程序化实检，pending_visual_qa） |

选择过程见 [selection-031.md](../research/scoring/runs/gui-rolling-20261023-01/selection-031.md)。**实数复核**：二十七期目录与 README 行均为 78 篇（rolling run 59 篇），本期按目录实数更新：二十八期合计 **80篇**（rolling run **61篇**）。本期两种不同版式，分别 1600×2705、1560×3690；两份 PDF 均单页。本期执行模型无图像输入，视觉 QA 以程序化三件套（姊妹仓 reel/qa-geo.js、qa-extra.js、qa-blank.py，另加 SVG 文字重叠 / 越界 / 半进半出矩形、HTML 文字块重叠、元素越出内容盒、PNG 四边像素边距、PDF 栅格空带、文字—底色对比度抽样、CDP 逐节点字体与 cmap 缺字核查）在终版渲染结果上实检通过，记 pending_visual_qa；另做“数字表逐项对原文”首检：15715 的 PDF 文本层 94 个不同取值、85 个原文可定位（其余为前导零格式归一与 1 个库内编号），Table 2 63 格与 Table 3 15 格逐格 0 不一致；16433 的 130 个取值全部可定位，Table 1 十四行 / Table 2 77 格 / Table 3 右半 5 行逐格 0 不一致；本期重做 0、fail 0。判终版前的画布预检与措辞修订不计重做。各目录包含 PNG/PDF、SOURCE.md、QA.md 及本地可编辑 poster.html；HTML/assets 沿用既有忽略规则。


