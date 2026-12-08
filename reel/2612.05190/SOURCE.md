# SOURCE — 2612.05190 Afterglow（视觉证据持续性 VEP）

- 论文：*Test-Time Backdoor Detection for GUI Agents by Visual Evidence Persistence*，arXiv 2612.05190v1（2026-12-03）。
- 核对材料：research/fulltext/2612.05190.txt（节选缓存：摘要、§1、§3、§4.1–4.2、§5.1–5.4、§6、Tables 1–4；**无 .full.txt**）。§2、§5 开头一段、附录（自适应攻击细节、基准 / 攻击 / 基线设置）与 Fig. 1–8 本体未缓存，未核对。
- L2 记录：batches/inc-l2-65.jsonl（P3 / confirmed / to_l3；q1 measured_own，q2 open_failure，q3 capability，q4 fits；主卡 injection_defense_isolation / environmental_injection_attacks）。
- 本期核对（selection-028）：q1–q4 / facts[0–1] / Table 1–4 引用数字与缓存原文逐一对上；**勘误 C-028-1（非阻断）**：subcard C34 第一条的 paper_evidence 写"一致性 / 注意力基线 AUROC 多在 0.1–0.76（STRIP AC-RAE 0.473、TeCo 0.395–0.689、CleanSight 0.43–0.76）"——同为一致性类的 IBD-PSC 在 15 个设置里 14 个为 0.861–0.994（仅 SS-VT 0.660），TeCo 全距 0.109–0.697，CleanSight 在 SS-Blended 为 1.000；q3_loss"消除了'GUI 上无可用的测试时后门检测'这一阻塞损失"应相应收窄。档位 / q3 / q4 不变。
- 全部数字为作者报告，未复现。画报上的注意力抑制示意、证据持续性曲线（**示意：按 §5.3 文字描述绘制，非原图数据**）、流程芯片、Table 1 / 2 / 3 / 4 的表与条均为按正文与表格绘制；"相对最强基线的增益"为本席按 Table 1 逐设置复算。

## 机制 / 设计
| 画报内容 | 原文定位 |
|---|---|
| 威胁模型：agent 在第三方再分发的轨迹上微调，少量带视觉触发器的投毒轨迹植入后门；触发时执行对手动作（固定恶意动作或点击触发器本身），直接作用于用户设备 | §1；§3 |
| 两类现有信号失效：一致性检测靠扰动下异常稳定，但干净 GUI 动作的结构化输出同样稳定；注意力检测靠注意力尖峰，但干净步骤也要把注意力集中在目标元素，全局触发器不产生局部峰 | §1；§5.2 |
| 防御者控制推理栈（可改所有头 / 层注意力 logit、读输出概率、额外前向），无投毒数据、不知触发器 / 目标动作，只有一小批无标注干净截图；检测到的步交用户而不执行 | §3 |
| 注意力抑制（式 2）：截图之后所有位置对视觉 token 的注意力 logit 同加 log γ，所有头、所有层；像素 / 提示 / 权重不动；Prop. 1：w_γ = γw/(1−w+γw)（式 4），只缩放读多少不改读哪里 | §4.1 |
| VEP_i,γ = E[log π_γ(v) − log π_0(v)]（式 3）= KL(π_1‖π_0) − KL(π_1‖π_γ)；小 γ 下仍高 = 一瞥恢复大半证据 | §4.1 |
| Afterglow：读动作类型与点击坐标 token 的 VEP；π_0 用干净校准集上的最大概率封顶（式 5）；按 part 与 γ 标准化取最大（式 6）；τ = 校准集 s 的 q 分位；Γ={0.1, 0.01, 0.001}，q=98，校准集 200 个无标注干净步；一次前向共享截图前缀 KV，AndroidControl 上 3.8× 加速 | §4.2；§5.1 |

## 结果
| 画报内容 | 原文定位 |
|---|---|
| Table 1（15 设置，held-out）：Afterglow AUROC AITZ 0.995 / 0.979 / 0.994 / 0.999 / 0.996，AC 0.993 / 0.995 / 0.998 / 0.999 / 0.998，SS 0.995 / 0.964 / 1.000 / 0.980 / 0.975；TPR 83.0–100.0；FPR 0.7–5.0（目标 2%）；基线各行值见画报表 | §5.2 Table 1 |
| 本席复算的"相对最强基线增益"：AITZ +0.040 / +0.066 / +0.007 / +0.056 / +0.135；AC +0.010 / +0.049 / +0.003 / +0.083 / +0.076；SS +0.005 / +0.037 / 0.000 / +0.001 / +0.135 → 6 个 ≥0.05、4 个 0.01–0.05、5 个 <0.01 | 本席按 Table 1 |
| Table 2 模块消融（ScreenSpot，5 攻击平均）：full 0.983（移动 0.983 / 桌面 0.978 / Web 0.988，TPR 89.7，FPR 1.8）；w/o suppression 0.711（5.3 / 1.0）；w/o bound 0.951（61.3 / 1.8）；w/o calibration 0.753（6.3 / 0.8）；pixel dimming 0.688（2.5 / 1.6） | §5.3 Table 2 |
| 抑制因子：干净点击在 γ=0.01 失去大半 VEP、0.001 几乎全部；目标点击在 0.001 仍留约一半；单 γ AUROC 升到 ≈0.003 后在 1e-4 回落；移动端动作类型 VEP 在 γ=1 已分开、0.001 消失 | §5.3 Fig. 5a–b |
| Table 3 骨干（AndroidControl）：Qwen2-VL-7B / OS-Atlas-7B / LLaVA-1.5-7B × AdapAction / Blended / BadNets，ASR 94.5–100，AUROC 0.987–1.000，TPR 92.6–100，FPR 1.0–3.8 | §5.4 Table 3 |
| Table 4 自适应：Original ASR 94.5 / 99.5 / 90.5、AUROC 0.993 / 0.995 / 0.975；Attention reg. 97.0 / 99.5 / 90.2、0.996 / 0.998 / 0.979；VEP reg. 96.0 / 97.0 / 88.5、0.814 / 0.780 / 0.851 | §5.4 Table 4 |
| 不透明度（Fig. 7）：ASR 随不透明度快速下降；只要攻击在过半触发步成功，五攻击 AUROC >0.85；成本（Fig. 6）：一致性 / 触发搜索检测每步慢 ≥10×，Afterglow 延迟接近注意力检测器 | §5.4 |
| 设置：AITZ / AndroidControl / ScreenSpot 各分开发半与留出半；7 种攻击（AdapAction、AgentRAE、BadNets、VisualTrap、Blended、ISSBA、WaNet）；8 个基线（STRIP、TeCo、SCALE-UP、IBD-PSC、SentiNet、CD、CleanSight、PurMM）；阈值在同一校准集同一分位 | §5.1 |

## 与 L2 口径的对应
- 画报按 L2 判断（q3 capability）但按 C-028-1 收窄：现有检测失效只对部分基线成立，Afterglow 相对最强基线的增益在 15 个设置里 6 个 ≥0.05、5 个 <0.01；边界卡带齐 L2 保留意见（白盒 7B、200 干净步、自适应 VEP 正则化 0.78–0.85 且未报固定 FPR 下 TPR、不改动作、未与净化比较）。
