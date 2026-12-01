# SOURCE — 2611.34466 EgoUseBench

- 论文：*EgoUseBench: Benchmarking Computer-Use Agents under Evolving First-Person Contexts*，arXiv 2611.34466v1（2026-11-25）。
- 核对材料：research/fulltext/2611.34466.txt（节选缓存：摘要、§1 前半、§3、§4、§5；**无 .full.txt**）。§1 贡献 (ii)(iii) 在 "(i) Ego Use…" 处截断、§2 相关工作整节缺失、Figure 6 图体与全部附录（Table S7、轨迹分析与失败判定细则、UI-TARS-1.5-7B、复审标准、完整动作接口、replay pace）未缓存，未核对。
- L2 记录：batches/inc-l2-58-rev1-34466.jsonl（C-023-1 修订版；P3 / confirmed / to_l3；q1 measured_own，q2 new_bottleneck，q3 judgment，q4 fits；supersedes inc-l2-58#2611.34466）。
- 本期核对（selection-024）：rev1 的 q3_loss、两条 facts、6 条 subcard_checks 与缓存逐项一致，无新 correction。
- 全部数字为作者报告，未复现。画报上的三设置机制图、可接受集移动图、落差瀑布、子类 Δ 网格、三条件条、失败分类条均按正文与表格文字绘制，非原文图；**六模型均值与各 Δ 为本席按 Table 2 / Table 3 相减或等权平均复算**（表中标"本席复算"）。

## 机制 / 设计
| 画报内容 | 原文定位 |
|---|---|
| 三设置：Computer-Use 按显式指令、给已解析的最终需求文本、禁提问；Offline 执行前给完整录像 + 原始请求；Online 执行中连续观测、需求按计划到达、可提问 | §1；§4.3 RQ2 |
| 同一 200 任务，网站 / 起始态 / 浏览器动作 / 步数上限 / 终目标固定；Clarify 回复在两个 Ego 设置都可用 | §4.3 |
| 式 (1)：新证据或修订请求改变可接受集 𝒢 而网站状态 x 不变，(x,𝒢⁻)⟶(x,𝒢⁺)；Graft / Refresh 同时验证两套集合以区分"初始错误"与"更新后失效" | §3.1；§3.2 Validation (1) |
| Refresh：Replace 使早先选择失效、Retain 仍有效；Graft：Refine / Augment / Replace / Drop；Clarify：Position / Sequence / Variant | §3.1 |
| Table 1 任务数：Refine 73 / Augment 47 / Replace 14 / Drop 8 / Refresh Replace 15 / Retain 15 / Position 12 / Sequence 11 / Variant 5 = 200；主评测 142 Graft / 30 Refresh / 28 Clarify | §4.2 Table 1；§4.1 |
| Online 293 = 主 200 + 组合 93；Offline 200；CU 200；共 693；来源 Ego2Web / CaptainCook4D / HD-EPIC / EgoOops / EgoLife / HoloAssist / EgoSchema | §1；§3.2；§4.5 |
| 判分式 (3)：N(x_T)=N(g)，g∈𝒢⁽¹⁾；忽略顺序与包装等价；中间错误不计；"等后续更新再选"与"先选再改"同分；用轨迹对照更新到达步与首次选择步 | §3.4 |
| 每步推进 8 s 源录像，1 fps、通常 4 帧拼一图；保留开场批次与最近两批；默认 Compressed 0.5 fps；主评测 20 步、组合 30 步 | §3.3 Input |
| Concurrent：Graft 后续请求随其 onset 批次到达（图 2 在第 4 步）；Wake-up：agent 已完成则待机，后续请求到达后以同一网站状态恢复，待机不耗步 | §3.3 Delivery |
| Clarify 首问返回人工审核的固定回复，"The reply is fixed rather than generated from the question"；提问消耗决策步 | §3.3 Questions |
| 网站为本地克隆 Amazon / YouTube / Google Maps，BM25 检索；BrowserGym 动作接口；6 模型 | §3.3 Websites；§4.1 |
| 任务质量双人审核 40 任务（32 主 + 8 组合），双方接受 90%；独立 Coding Agent 先解再核；Qwen3.5-Flash 做开发与捷径筛查 | §4.1；§3.2 Validation (3) |

## 结果
| 画报内容 | 原文定位 |
|---|---|
| Table 2 逐模型 CU / Offline / Online：Terra 94.0/84.0/87.0；Gemini 89.5/76.5/76.0；Doubao 92.0/76.5/75.0；DeepSeek 89.0/66.0/62.5；Kimi 77.5/40.5/39.0；qwen3.5-27b 74.5/41.5/41.0 | §4.3 Table 2 |
| 六模型均值 86.1 / 64.2 / 63.4（本席复算 86.08 / 64.17 / 63.42）；CU→Online 22.7 点中 21.9 来自 CU→Offline，Offline→Online 0.8；摘要"低 26.3%" = 22.7/86.1 | §4.3 Figure 4a 文字；摘要；§1 末段 |
| "两个 Ego 设置在六个模型上都低于 CU"；Offline→Online 只有 Terra 上升（+3.0，本席复算） | §4.3 |
| 子类 Δ（Offline→Online，本席按 Table 2 相减）：Refresh–Replace Terra 0 / Gemini −6.7 / Doubao −33.4 / DeepSeek −6.7 / Kimi −20.0 / qwen 0，均值 −11.1；"四模型下降、无一上升"、"Refresh–Replace 平均降幅最大" | §4.3 Table 2 及文字 |
| Graft–Replace 平均上升（本席 +7.2）；Clarify–Position 平均升幅最大（本席 +12.5）；Clarify–Position 相对 CU 在两个设置都是降幅最大的子类 | §4.3 |
| Table 3a Arrival（98 Graft 任务）Concurrent / Wake-up：Terra 89.8/81.6、DeepSeek 73.5/53.1、Kimi 44.9/29.6；三模型 Concurrent 均更高；DeepSeek 在 Concurrent 成功而 Wake-up 失败的大多数任务里"找到有效新答案却保留过时选择" | §4.4 Table 3a |
| Table 3b Retention（47 任务）Full / Compressed / Summarized：Terra 85.1/89.4/85.1、DeepSeek 57.4/63.8/48.9、Kimi 42.6/36.2/48.9；"更多视觉历史并不恒定更好" | §4.4 Table 3b |
| Table 3c Cue（30 Refresh 任务）Silent / Cued / Cued + facts：Terra 83.3/86.7/86.7、DeepSeek 43.3/50.0/56.7、Kimi 26.7/26.7/30.0；警报小幅提升或持平，描述对 DeepSeek/Kimi 有进一步增益但也会引入错误（DeepSeek 在 Replace 升、Retain 降） | §4.4 Table 3c |
| Figure 5：46 对任务、每版 3 次；合并两请求（25 对）vs 插入中间请求（21 对）；插入使均值不变或更高，合并可升可降；多出的请求可能促成修正也可能套错目标；部分差异在重复运行中反转 | §4.5 |
| Table 4：93 组合任务（30 步）Gemini 77.4 / DeepSeek 40.9；补充轨迹：选了新露出的条目而不解析最初指称，或搜修订后的目标却留着过时选择 | §4.5 Table 4 |
| §4.6：604 条合格失败轨迹（Terra / DeepSeek / Kimi / qwen3.5-27b，三设置），gpt-6-luna 判定、人处理无定论案例；四类 Context Grounding / Intent Continuity / Execution Adaptation / State Control and Verification；Linking 占 CU 失败 90.2%，为 Kimi/qwen 在两个 Ego 设置的主导类、占其 Online 失败 50.0%；Intent 为 Terra/DeepSeek 主导、占其 Online 失败 45.7%；State Control and Verification 占 Online 失败 9.2%；Execution Adaptation 仅描述无占比；六主模型 14.6% 的 Graft/Refresh 更新到达时网站已满足初始请求而需改动 | §4.6 |
| 结论段："they sometimes find a valid new option while retaining earlier choices" | §5 |

## 与 L2 口径的对应
- 画报按 rev1 的收窄口径：汇总落差 21.9/22.7 来自 CU→Offline 第一人称指称 grounding；执行中演化的特有损失只在子类（Refresh–Replace 4/6 下降、Wake-up 3/3 低于 Concurrent、14.6% 需修订的更新）；§4.6 量化主导类是 Intent Continuity（45.7%）与 Context Grounding/Linking（50.0%），Execution Adaptation 无占比。
- 边界卡带齐 R02 fails（Clarify 为 oracle 回复）、每条件单次运行、本地克隆站、gpt-6-luna 判失败、子集过小（K24 partial）等 L2 保留意见。

## 修正记录（制稿期）
- 初稿把 Refresh–Replace 写成"Online 相对 Offline 唯一一致变差的子类"；核对发现 Graft–Refine 六模型均降（−1.3 ~ −6.9），改为按原文口径"平均降幅最大的子类"。
- 初稿写"默认条件为 Compressed、Cued"；缓存中 Table 3 的底纹不可见，只有 §3.3 明确 Compressed 为默认，改为"历史策略默认为 Compressed，Table 3 以底纹标默认条件、缓存中不可见"。
- 9.2% 的主语由"四模型"改为"Online 失败（§4.6 分析集）"（原文未写明分母为四模型）。
- "Linking 为 Context Grounding 子类"改为"Linking 与 Perception errors 归在此类"（按原文段落结构）。
