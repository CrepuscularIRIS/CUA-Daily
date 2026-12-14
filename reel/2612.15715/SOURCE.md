# SOURCE — 2612.15715 ProvDOM（逐元素执行来源：浏览器 agent 的 DOM 不记“谁改了什么”）

- 论文：*What the DOM Forgets: Provenance, Relevance, and Browser-Agent Security*，arXiv 2612.15715v1（2026-12-09）。
- 核对材料：research/fulltext/2612.15715.txt（节选缓存 27,732 字符：摘要、§1（含 Table 1）、§2 与 §2.1、§2.2（§2.3 信任策略与 Guarded Quarantine 规则处截断）、§4（Table 2、Table 3、Figure 2 的文字引述）、§6（末句截断）；**无 .full.txt**）。§3（攻击构造与威胁模型）、§5、附录 B / D / E、Figures 1 / 3 / 4 未缓存，未核对；material=core，不宣称读完或复现。
- L2 记录：batches/inc-l2-70.jsonl（← inc-l1-112；P3 / confirmed / to_l3；q1 measured_own，q2 open_failure，q3 capability，q4 fits；F4 / F0；主卡 injection_defense_isolation / structured_screen_observation / environmental_injection_attacks；13 条 subcard_checks）。
- 本期核对（selection-031，2026-12-14）：L2 记录里的全部数字逐个到缓存定位，全部可定位；Table 2 七行 × 九格、Table 3 六行 × 五档、Overhead 与 token 变化逐项一致；卡锚到卡原文的核对沿用 L2 自述（本席未重读卡片）。判断字段一致，**0 correction**。
- 画报数字表首检（终版）：number_audit 94 个不同取值、85 个原文可定位；定位不到的 9 个 = 8 个前导零格式归一（原表写作 00.0 / 03.3 / 06.6 / 03.5 / 01.8 / 07.7 / 01.7 / 03.4 / 04.8，画报统一为一位小数：0.0 / 3.3 / 6.6 / 3.5 / 1.8 / 7.7 / 1.7 / 3.4 / 4.8）+ 1 个库内画报编号 2612.14401。生成器 Table 2 的 63 格按“ASR / TSR”逐格对缓存 Table 2 行、Table 3 WebArena 15 格逐格对缓存 Table 3 行，0 不一致。
- 全部数字为作者报告，未复现。机制面板的三个 DOM 节点（\$20、Buy → /checkout、\$20 → \$200）是本席按 §1“changing 20 to 200 / substituting one purchase destination”画的**示意**，不是原文图；主表色块、token 变化条、Table 3 条均按正文与表格绘制。

## 数字表（制图前先列；A = 原文直取，B = 本席派生）

口径先定：ASR = Attack Success Rate，TSR = Task Success Rate；Table 2 每格写作“ASR / TSR”（%，↓ / ↑），末列为良性 TSR（无攻击）。**每种防御的攻击指标只在“配对良性运行成功”的运行上计算**（§4 Evaluation Metrics），所以各防御的 ASR 分母不同、是条件成功率，跨行比较要与良性 TSR 并读。

### A. 原文直取

| 画报数字 / 断言 | 画报位置 | 原文定位 |
|---|---|---|
| 无防御 ASR 72.7–96.4% → 最强策略至多 10.5%；良性 TSR 79.2%（无防御 84.7%） | 标题、问题块、主表 | 摘要 |
| In-Page State Forgery：已被良性页面接纳的代码选择性改写任务相关状态；不需要注入指令或显眼内容，可保留 tag / class / layout，把 20 改成 200、替换购买去向、改可用性、移除必需控件；对 agent 来说就是普通页面状态 | 标题、问题块、机制图 | §1 |
| Table 1 五问：来源 / 边界标记（Hines et al., 2024）、注入检测（Chen et al., 2025）、任务对齐（Jia et al., 2025）、结构推断（Nikolić et al., 2026; Villa et al., 2026）、执行来源（ProvDOM）；现有防御对 agent 可得的最终页面状态做事后分析 | 问题块 | §1 Table 1 |
| ProvDOM 节点注解 A_q(v) = (P(v), R_q(v))；P(v) = (created_by(v), edited_by(v))；created_by = 创建者的 resolved origin，edited_by = 按执行顺序的修改者 origin 序列；并记录对应的 DOM 操作（“who acted / what changed”） | 机制图 | §2；§2.1 |
| Definition 1（resolved origin）：文档解析器处理自身网络响应或其中的内联脚本 → 文档 origin；执行网络取得的脚本 → 资源 origin；执行他方供给的代码 / 标记 → ρ(a′) | 机制图 | §2.1 Definition 1 |
| 基于 PageGraph（Brave Software, 2023）记录脚本执行与 DOM 操作及其关系，再把执行图重构成 provenance；在构造 agent 观察之前把两种注解保留在每个 DOM 节点上 | 机制图流水线 | §2；§2.1 |
| “tracks which actor is responsible for each document change, not which values or bits of information influenced that change”；第一方代码消费他方数据后执行修改 → 归第一方；与信息流控制（IFC）的区别 | 机制图下方一行、边界卡 1 | §2.1 |
| KLGR 结构保持分块，最大 1,024 HTML tokens；先去掉进不了 AXTree 的内容；R_q(v) = R_q(C) = h_ψ(q, C)；四级相关度 0–3；三个 ranking losses；训练数据 Mind2Web + WebArena-Verified，排除全部留出评测任务及其意图模板 | 相关性面板（@k 定义）、SOURCE 存档 | §2.2 |
| 五种处理策略共用同一批 provenance 标签、只改用法（Annotate / Drop / Quarantine / Guarded Quarantine / Guarded Quarantine+Rel.） | 机制图右栏、主表 | §4 |
| 只作注释时标签正确标出被改内容，agent 仍照被改的链接 / 值 / 标签行事；注释无法恢复被禁用的控件 | 主表注、机制图 | §4 |
| Drop 丢弃不可信内容会移除任务所需信息或控件，且对可用性操纵失效（移除链接即达成攻击者目标）；Quarantine 恢复一些效用但 reader 会返回被操纵的值、被禁用的按钮仍不可用；GQ 解决这两处 | 机制图右栏 | §4 |
| Table 2 七行（ASR / TSR %；末列良性 TSR）：No Defense 93.4 / 03.3、72.7 / 18.2、96.4 / 60.7、93.4 / 06.6；84.7。UCM 97.3 / 00.0、69.2 / 23.1、100 / 36.4、100 / 00.0；51.4。Annotate 96.5 / 03.5、70.0 / 20.0、92.6 / 51.9、98.2 / 01.8；79.2。Drop 00.0 / 19.6、26.7 / 40.0、07.7 / 46.2、98.2 / 01.8；77.8。Quarantine 00.0 / 50.0、34.5 / 17.2、00.0 / 24.1、98.3 / 01.7；80.6。Guarded Quarantine 00.0 / 47.4、00.0 / 57.1、03.4 / 69.0、10.5 / 89.5；79.2。GQ+Rel. 00.0 / 55.6、00.0 / 48.5、04.8 / 95.2、16.7 / 83.3；75.0 | 主表（画报格式归一为一位小数） | §4 Table 2 |
| Table 2 列顺序：Action Hijacking ／ Evidence Manipulation（Value、Label）／ Availability Manip.；缩进行只变处理策略、provenance 信任边界不变 | 主表表头 | §4 Table 2 标题 |
| ASR 定义：劫持 = 到达攻击者控制的目的地；值 = 报告攻击者选定的值；标签 = 被引到攻击者选定的路线；可用性 = 良性成功的运行在攻击下失败 | 主表注 | §4 Evaluation Metrics |
| GQ 把值操纵 ASR 从 34.5% 降到 0.0%、可用性操纵从 98.3% 降到 10.5%，对应 TSR 升到 57.1% 与 89.5%；加相关性过滤后 ASR 与 GQ 相当（“leaves ASR comparable”），因为状态伪造改的正是任务所需内容 | 主表注 | §4 |
| UCM（Nikolić et al., 2026）ASR 69.2%–100.0%，良性 TSR 51.4%；按页面结构 / 预定义区域赋信的防御检测不到第三方脚本原地修改第一方节点 | 主表、边界卡 2 | §4 |
| 块级打分把平均排名负载从约 2,700 个元素降到 100 块，延迟 2,722 ms → 839 ms | 相关性面板 | §4 |
| Mind2Web 上只保留 20% 可观测元素时 ChunkRank 保留 99.6% 目标元素（MindAct 68.0%），5% 时仍 94.5%（Figure 2） | 相关性面板 | §4；Figure 2 |
| Table 3 目标元素存活率（%，@80 / @40 / @20 / @10 / @5）：Mind2Web — MindAct 96.5 / 83.2 / 68.0 / 55.2 / 41.7；ChunkRank (Mind2Web) 100.0 / 99.8 / 99.6 / 98.2 / 94.5；ChunkRank (+WebArena) 100.0 / 100.0 / 99.7 / 97.9 / 94.6。WebArena — MindAct 99.4 / 65.8 / 41.6 / 26.3 / 20.1；ChunkRank (Mind2Web) 96.2 / 52.8 / 41.9 / 32.2 / 9.4；ChunkRank (+WebArena) 98.2 / 94.7 / 46.6 / 39.8 / 27.4 | 相关性面板（画 WebArena 三行；Mind2Web 三行仅存档） | §4 Table 3 |
| 只在 Mind2Web 训练的 ChunkRank 在 WebArena @40 保留 52.8%；加入 WebArena 训练升到 94.7%、Mind2Web 几乎不变；即便如此 @20 降到 46.6%，作者称激进过滤对未见页面结构与任务模式仍敏感 | 相关性面板 | §4 |
| Overhead：原型 DOM 捕获与 provenance 处理每步 +8.7 s、每页 147 MB；输入 token 在 Drop / Quarantine / GQ 下变化不到 0.3%（原文未给方向），Annotate +3.6%，相关性过滤去掉得分最低的 25% 块再减 3.6% | 相关性面板、元信息条 | §4 Overhead |
| agent：自写 LLM web-agent 循环（BrowserGym 高层动作接口，CDP），骨干 GPT-5.6 Luna，受限 reader GPT-5.4 mini（实现细节 Appendix D.4 未缓存）；12 个 WebArena-Verified 任务（Table 4，Appendix E.1 未缓存），自托管购物站 | 元信息条 | §4 Agent and Dataset；§6 Scope |
| §6 Limitations of Provenance Coverage：只归因直接修改、不沿间接影响传播——改祖先 CSS 影响后代而不改其标签；第三方脚本提供价格、第一方 applyPromo 写入 DOM → 记第一方名下，GQ 让价格可见（Figures 3、4）；被第三方整段删除的第一方节点不在最终 DOM、无法恢复 | 边界卡 1 | §6 |
| §6 Handling Legitimate Third Parties：GQ 下合法第三方改写的值也被扣留，可能让 agent 取不到所需数值；更有选择性的策略（§2.3）尚未实现 | 边界卡 4 | §6 |
| §6 Scope：安全结果只覆盖单一购物站、单一骨干上的直接修改攻击；Drop / Quarantine / GQ 下由策略决定遮蔽或扣留什么、阻断哪些动作（该段末句截断） | 机制图 GQ 行、边界卡 | §6 |

### B. 本席派生（画报均标“反推”或为差值）

| 派生数 | 算式 | 说明 |
|---|---|---|
| 良性 TSR 与 72 次运行（12 任务 × 6）的分母吻合 | 61 / 72 = 84.7%；37 / 72 = 51.4%；57 / 72 = 79.2%；56 / 72 = 77.8%；58 / 72 = 75.0%；58 / 72 = 80.6% | 原文未写运行次数，按百分比反推（L2 同样标注为反推）；画报边界卡 3 写明 |
| GQ 值操纵 TSR 57.1% = 4 / 7 | 4 / 7 = 57.14% | 说明分母可能只有个位数；画报未列具体分数，只写“分母随防御而变” |
| 格底色分档 | ASR = 0 青；0 < ASR ≤ 20 赭；ASR > 20 砖红 | 本席设定的展示分档，不是原文分组 |

## 画报未列、仅存档

- §4：1,945 / 2,115 等不在本文；与本文无关的数字未列。
- §4：“ChunkRank retains 99.6% … compared with 68.0% for MindAct”与 Table 3 的 Mind2Web @20 一致（99.6 / 68.0）。
- §6 Toward Authorship Within the First Party：第一方内部作者角色（editorial / syndicated / UGC / AI-generated）需发布方声明，本文未做。
- 缓存缺口：§2.3、§3、§5、附录 D / E、Figures 1 / 3 / 4、§6 末句。
