# SOURCE — 2612.07560 CORA（独立修复 agent）

- 论文：*Learning an Independent Repair Agent from Counterfactual Rollouts*，arXiv 2612.07560v1（2026-12-04）。
- 核对材料：research/fulltext/2612.07560.txt（节选缓存：摘要、§1、§3.1–3.3 开头、§4.1–4.5、§5、Tables 1–5；Table 4 本体与 Fig. 1–6 只有正文描述；**无 .full.txt**）。§2 相关工作、§3.3 末尾、§4 末尾、补充材料未缓存，未核对。
- L2 记录：batches/inc-l2-66.jsonl（P3 / confirmed / to_l3；L1 为 P2 / asserted，L2 改判 q1 measured_own 升 P3；q2 open_failure，q3 capability，q4 fits；主卡 simulated_lookahead_selection / trajectory_level_policy_training）。
- 本期核对（selection-028）：problem_statement / q1–q4 / q3_loss / facts[0–1] / 7 条 subcard_checks 引用的数字与缓存原文逐一对上；**勘误 C-028-2（非阻断）**：L2 biggest_gap 写"相对 executor 的 +4.3～+7.3 中约三分之二可由同数据的 editor 取得"，BFCL 的增益是 +2.0（70.6 − 68.6），不在该区间；四设置为 +4.3 / +2.0 / +6.7 / +7.3，editor 占比 72% / 65% / 66% / 67%（本席复算）。档位 / q3 / q4 不变。
- 全部数字为作者报告，未复现。画报上的"选择 vs 生成"示意、快照分叉续跑示意、同预算条、Table 5 表均为按正文与表格绘制，非原文图；"vs Editor / vs Exec / editor 占比"为本席按 Table 3 复算。

## 机制 / 设计
| 画报内容 | 原文定位 |
|---|---|
| 两条现有路线的局限：重训 executor 把纠错与解题耦合（修复数据窄、易过拟合、新失败要再更新）；critic / verifier 只给 executor 或搜索产生的候选打分，候选池无益时无法供给，也不定位关键状态（Fig. 1） | §1 |
| 问题形式化：固定 executor π₀ 给默认动作 a⁰；修复 agent 观察 (h, a⁰)，保留或以 schema-valid 的 a* 替换；π₀ 从执行后的观测继续；在线不用可恢复的 x 与未来反事实结果 | §3 |
| Locate：对 K∈{0,1,2,4} 预测修复过程增益 B̂_K、不确定度、token 成本 Ĉ_K；K* = argmax[(B̂_K − q·ŝ) − ρ·Ĉ_K]，K*=0 保留默认；held-out 族标定残差分位数 | §3.1 式 1 |
| Generate：采样至多 K* 个完整、可 schema 校验的替代动作，去掉 executor 的计划→动作转换轮；Anticipate 可全部否决 | §3.1 |
| Anticipate：μ_i = g(h,aⁱ) − g(h,a⁰)、Δ_i = μ_i − q·s_i；即时出错风险过滤 p_θ(h,a) ≤ min(p_max, p_θ(h,a⁰)+δ_r)；只派发 Δ_i 最大且 > κ 的可行候选 | §3.1 式 2 |
| 配对反事实续跑：678 源任务、10,080 条基础配对续跑；同一快照与上下文，默认或候选动作后由固定 executor 续跑 M_b=3（OSWorld 2）次；Δ^π = E[R·x,aⁱ,π] − E[R·x,a⁰,π]；default-vs-default 估计噪声带 ε_R；正例 8 次新续跑确认且置信下界 > ε_ver；候选先来自 executor top-ranked 动作，无益时 Qwen3.8-Max 提案替换末位槽（每个未解决检查点至多一次教师调用）；error cues 只用于离线采样 | §3.2 式 3–4 |
| 过程级标签：无教师回退下评估真实 Generate–Anticipate 过程（含拒绝与回退）得 B_K；四折 family-disjoint（fit / validation / calibration / test），交叉拟合 | §3.2 式 5 |
| 训练：Locate 用高斯 NLL + Huber；Generate 只模仿 D₊；Anticipate 用增益 / 排序 / 错误 + 动作—效应匹配（效用加权） | §3.3 式 6 |

## 结果
| 画报内容 | 原文定位 |
|---|---|
| Table 4(b)：无教师回退时 42.1% 的训练状态有经验证的有益候选；Qwen3.8-Max 提案替换末位后 50.6%（训练数据质量，不是在线教师访问） | §4.3 |
| Table 3（executor 冻结、同 token 预算）：AppWorld TGC ≈300k：Exec 46.1 / Critic 48.1 / Editor 49.2 / CORA 50.4；BFCL ≈225k：68.6 / 69.5 / 69.9 / 70.6；WebArena SR ≈296k：40.0 / 42.6 / 44.4 / 46.7；OSWorld SR ≈826k：49.1 / 51.6 / 54.0 / 56.4；所有 critic 对照拿同一套配对反事实数据 | §4.2 Table 3 |
| 模型：工具任务 Qwen2.5-14B GRPO executor + Qwen3-8B 修复 agent；WebArena Qwen3-VL-4B（Holo2-4B 后训练）、OSWorld GUI-Owl-1.5-4B-Instruct；各自的 4B 修复 agent 从对应 checkpoint 复制后独立训练；共享任务清单、种子、停止限制、动作 schema；受控变体无蒸馏；在线 token 含提案 / Locate 成本，不含离线教师与验证 | §4.1 |
| Table 5 WebArena（Qwen3-VL-4B）：ID 812 任务 / OOD 764 单站任务；ID All：Executor 40.0、editor 44.4、w/o Locate 44.9、w/o Generate 43.7、w/o Anticipate 44.4、full 46.7；OOD All：40.2 / 42.6 / 43.2 / 41.4 / 42.0 / 45.0；各站点列值见表 | §4.5 Table 5 |
| Locate 成本账：Always propose 51.1% @ 430k vs CORA 50.4% @ 300k（+43% token 换 0.7）；error-triggered 334k、有害替换 6.0% vs 300k、4.0% | §4.4；§4.3 Table 4(a) |
| 动作—效应匹配（Table 2）：无匹配 WebArena 45.3 / OSWorld 54.9；uniform Match+Rank 46.0 / 55.6；Match only 46.4 / 56.0；Rank only 46.2 / 55.8；full 46.7 / 56.4；(b) TGC 49.9 / 50.2 / 50.1 / 50.4，Regret 0.094 / 0.087 / 0.090 / 0.080 | §4.2 Table 2 |
| Table 1 headline（含蒸馏、与已发表方法比较不受控）：7B AppWorld 23.3 → 26.8（Best 42.9 → 47.5）；14B 46.1 → 51.6 / 64.7 → 71.3；30B 48.7 → 55.4 / 76.6 → 81.1；WebArena 4B 41.0（Holo2-4B）→ 46.7；OSWorld 4B 48.2（GUI-Owl-1.5-4B）→ 56.4 | §4.1 Table 1 |

## 与 L2 口径的对应
- 画报按 L2 判断（q3 capability）：候选池缺有益动作是选择类方法的前提失效；独立 Generate 有受控增量，但净增有限、需第二个模型。边界卡带齐 L2 保留意见（headline 不受控、单 executor、有害替换 4.0%、可恢复快照、AppWorld / BFCL 非 GUI）。
- "相对 executor 的增益约三分之二由 editor 取得"按 C-028-2 更正后的四设置口径呈现。
