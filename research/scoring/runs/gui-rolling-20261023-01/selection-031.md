# selection-031 — gui-rolling-20261023-01 增量轮（日班单席 · 小池编辑）

日期：2026-12-14 · 执行模型：**glm-5.4[1m]**（实际执行模型，单席串行，无图像输入；不冒称提示词模板中的 Opus 5.5；不派生 Subagent、不联网、不运行论文代码、不联系作者）· 仓库：cua-architecture-radar · 规则：problem-core-v1.1

## 候选池与授权

当日池只有 2 篇（最新一条记录 P3 / confirmed / to_l3，批文件 inc-l2-70 mtime 12-11 09:39、7 天窗口内至 12-18，git 已跟踪的 reel/<pid>/ 均不存在）。按规范池 <3 本应跳过（CUA 已连续 3 天：12-12、12-13 巡检记"pool 2 < 3"）；**lead 特此授权本席对这 2 篇做“小池编辑”**（与 RSI 033/034 先例同）：都值得做可终选 2，只 1 篇值得做终选 1，都不值得则 0 并写明理由；不凑数、不降标准。老积压 100 篇默认不纳入、未判断（理由同 023–030：应由总控授权专门的全文核对班，不在日班顺手纳入）。本班 Grok collect 新进 3 篇（2612.17885 / 2612.17984 / 2612.18323）已落 L1（inc-l1-113，08:53；P3 pending_method ×1、P2 pending_method ×2，均 to_l2），按总控口径不在本期池内、未核对、未判断，列入下期备选。

| pid | 论文 | 最新 L2 | 核对材料 | 缓存缺口 | 核对结论 |
|---|---|---|---|---|---|
| 2612.15715 | What the DOM Forgets: Provenance, Relevance, and Browser-Agent Security（ProvDOM） | inc-l2-70（←inc-l1-112） | 节选缓存（12-11，27,732 字符）：摘要、§1（含 Table 1）、§2 与 2.1 / 2.2、§4（Table 2、Table 3、Figure 2 文字引述）、§6——除 §2.2 末尾训练目标公式段只核变量名外**全读**；无 .full.txt | §2.3（信任策略与 GQ 规则）、§3（攻击构造与威胁模型）、§5、附录 B / D / E、Figures 1 / 3 / 4、§6 末句 | 判断字段一致；L2 记录全部数字可定位（Table 2 七行 × 九格、Table 3 六行 × 五档逐格一致）；0 correction |
| 2612.16433 | Screenshot or Text Memory for GUI Agents? Public Benchmarks Almost Never Test When Pixels Matter | inc-l2-70（←inc-l1-112） | 节选缓存（12-11，24,046 字符）：摘要、§3（3.1 含 Table 1、3.2）、§4、§5（至“Real photos”截断处）、§7 **全读**；§1 只定位读了含数字的句子与四条贡献；无 .full.txt | §2、§6（设计规则）、§5 “Real photos”之后、Appendices C / D / E / H、Figures 1–6 图本体 | 判断字段一致；L2 记录全部数字可定位（Table 1 十四行、Table 2 七行 × 11 列、Table 3 右半五行逐格一致）；0 correction |

核对方法：两篇均无 .full.txt，只有节选缓存；缓存长行（最长 11,006 字符）用 python 整行读、按节定位，不整篇读进上下文。逐篇把最新一条 L2 的 problem_tier / q1–q4 / 主卡 / 卡锚 / q3_loss / facts / subcard_checks / biggest_gap 与原文逐项对照并按表复算；卡锚沿用 L2 自述、本席未重读卡片。**数字表纪律**（沿 029 / 030）：制图前把每个数字定位到节 / 表 / 行列写进 SOURCE.md，制图后用脚本把 PDF 文本层的数字逐个回查缓存（15715：94 / 85，其余 9 个 = 8 个前导零格式归一 + 1 个库内画报编号；16433：130 / 130 / 0），表类逐格对缓存（15715 Table 2 63 格 + Table 3 WebArena 15 格；16433 Table 1 十四行五列求和 = 合计行、Table 2 77 格、Table 3 右半 5 行），均 0 不一致；另把 SOURCE.md A 节全部数值到缓存做字符串定位（105 / 149 个不同取值，缺失 0）。research/scoring/tools/ 无全文抓取脚本，本班不联网。

### 逐篇核对要点（数字均与原文逐一对上，本席复算）

- **15715 ProvDOM**：§1 定义 In-Page State Forgery——已被页面接纳的代码原地改写任务相关状态，不注入指令、不加显眼内容（“changing 20 to 200, substituting one purchase destination for another, changing availability, or removing a required control”）；Table 1 把现有防御归为对最终页面状态的事后分析。§2：P(v) = (created_by(v), edited_by(v))，resolved origin（Definition 1）三分支，基于 PageGraph；§2.1 明确“tracks which actor is responsible for each document change, not which values or bits of information influenced that change”，与 IFC 之别即 §6 边界的来源。§2.2：KLGR 分块、最大 1,024 HTML tokens、四级相关度、三个 ranking losses、Mind2Web + WebArena-Verified 训练并排除留出任务。§4 Table 2 七行逐格一致：No Defense 93.4 / 72.7 / 96.4 / 93.4、良性 84.7；UCM 97.3 / 69.2 / 100 / 100、51.4；Annotate 96.5 / 70.0 / 92.6 / 98.2、79.2；Drop 0.0 / 26.7 / 7.7 / 98.2、77.8；Quarantine 0.0 / 34.5 / 0.0 / 98.3、80.6；Guarded Quarantine 0.0 / 0.0 / 3.4 / 10.5、79.2；GQ+Rel. 0.0 / 0.0 / 4.8 / 16.7、75.0（TSR 列亦逐格一致）。Table 3 WebArena @80–@5：MindAct 99.4 / 65.8 / 41.6 / 26.3 / 20.1、ChunkRank(Mind2Web) 96.2 / 52.8 / 41.9 / 32.2 / 9.4、ChunkRank(+WebArena) 98.2 / 94.7 / 46.6 / 39.8 / 27.4；Mind2Web @20 ChunkRank 99.6 对 MindAct 68.0、@5 94.5。开销每步 8.7 s、每页 147 MB；token 变化 <0.3%（原文未给方向）、Annotate +3.6%、相关性过滤 −3.6%（去掉最低 25% 块）；排名负载 2,700 元素 → 100 块、2,722 → 839 ms。§6 三条绕过路径（applyPromo 经第一方写入、祖先 CSS、删除节点）与合法第三方被扣留均核实。L2 的保留意见核实：外部防御只有 UCM；无自适应攻击；ASR 只在配对良性成功的运行上计算、各防御分母不同（良性 TSR 与 72 次运行分母吻合，本席复算 61 / 37 / 57 / 56 / 58 / 54 ÷ 72，原文未写运行次数）；单一购物站、12 任务、GPT-5.6 Luna 单骨干。
- **16433 Screenshot or Text Memory**：§3.1 三条件与“公平记录”定义、5 点边界核实；Table 1 十四行逐行一致，五列求和 5,152 / 2,282 / 424 / 18 / 5；记忆类 61% 对主流 36%、视觉项 7.4% 对 8.7%（= 1,049 / 1,710、1,233 / 3,442、126 / 1,710、298 / 3,442，本席复算）；标注 GPT-6.2-astra 5,152、Opus 5.5 1,069（含全部 visual）、24 个盲控、MobileWorld .72 → .96、一名研究生 160 任务挑出 5 个候选；MemU-Bench 之外 487 个视觉项 / 408 个任务全部可重开、OSWorld 2.0 42%（45 / 108）；§3.2 唯一保持像素优势的候选（2.png 连衣裙）截图全对 / OCR 12.5% / 开源 caption 全错，GPT-6.2-astra caption 后 96 个样本全对，四个 text sufficient、收据 unresolved；revisit cost 候选 298（<6%，VWA 153）、281 个事先点名、53 个回放 6 个保持。§4：4,378 决策 / 319 轨迹族、1,945 / 2,115 答案在当前屏、源截图 <3 点、8 个 source − neighbour 对比过 ±2.5 等价、source OCR 与截图 <2 点且过 5 点非劣、他轨迹屏 +2 到 5 点、遮 793 屏 −25 到 −30、151 个决策上 +11；§4.2 自有池 img 领先 cap 5.3±1.1 / OCR 3.3，他轨迹池 img −3.9±1.1、cap −1.1 → 领先 2.5，漏全部源屏仍 5.7±1.6（1,799 决策），灰图 = caption、32 像素格 = 灰图、OCR 画成图 +1.0±0.9 而截图仍领先 2.3±0.9、盲读 42 / 50。§5 Table 2 七行 × 11 列逐格一致（三个 8B–9B 合并、chance 25%）；Table 3 右半五行一致；截图对 OCR 的领先视觉项比文本项大 68±10 / 36±10 / 10±12；216 / 288 项；Opus task-blind caption 落后 41±12、attribute-listing 98、look-alike 100 / 99 / 90 / 65、12 shown 仍落后约 20（94 / 71 / 62 / 65）。L2 的保留意见核实：人工只有 160 个任务、无 kappa（Appendix C 未缓存）；标注者同时是被评 reader；DualMem 为回放里重实现的检索池；AndroTMem 归因全是离线回放；只有 Android；live 只判第一个动作。

### 核对备注（非 correction，L2 未写错）

- 15715 Table 2 的数字带前导零格式（00.0 / 03.3 / 06.6 / 03.5 / 01.8 / 07.7 / 01.7 / 03.4 / 04.8），画报统一为一位小数；L2 记录按常规写法引用，不算错。
- 16433 Table 2 的表头在缓存中错位，L2 记为“live 三列列标签不能完全确定”；本席按表头词序（Text / Coarse / Medium / Fine ×2 + Text / Coarse / Medium）与每行 11 个数值推定 live = Text / Coarse / Medium，画报边界卡注明“推定”。
- 16433 Table 1 的缓存抽取把 OSWorld 2.0 行排在 MemU-Bench 之后、主流小计之前，使“Memory”小计 1,710 = 五个记忆基准 1,602 + OSWorld 2.0 的 108；正文“记忆类 61% 对主流 36%”与该小计口径一致（1,049 / 1,710、1,233 / 3,442），但 OSWorld 2.0 的组归属无法从缓存确认，画报只画逐基准行与合计、不标组归属。

## correction

无。两篇判断字段与原文一致，实质退回 0 篇、非阻断勘误 0 项。（030 的 C-030-1 仍待 Sol 修订。）

## 编辑判断与终选：2 篇

两篇均为 P3 / confirmed，q3 一为 capability（15715）、一为 judgment（16433），并列不分先后；按机制 / 覆盖面判断，不按数值排名：

1. **2612.15715 ProvDOM（入选）**。机制点：把“谁改了什么”做成浏览器执行层的逐元素信号（created_by / edited_by，基于 PageGraph 归到 resolved origin），并用一组干净的处理策略消融把收益归到“系统按 provenance 执行”——五种策略共用同一批标签、只改用法：只作注释（Annotate）的 ASR 96.5 / 70.0 / 92.6 / 98.2 与无防御相当，Drop / Quarantine / Guarded Quarantine 才压到 0.0 / 0.0 / 3.4 / 10.5%；GQ 再加相关性过滤 ASR 相当、良性 TSR 79.2% → 75.0%、只省 3.6% token，且 WebArena 上激进过滤目标存活 @20 仅 46.6%——安全收益不来自裁剪。攻击类（In-Page State Forgery：不注入指令、原地改写第一方状态）在库内没有先例，现有主卡也未记录执行级 provenance 信号，L2 记为新卡线索。**与在库 14401 Safety Gates 同落 injection_defense_isolation 的轴差异**：14401 管的是“同一批验证器分数怎样变成一条有有限样本保证的执行线”（风险门控的同分布保证与共享盲点），不改进验证器、也不改变 agent 看到的信息；15715 管的是“agent 看到的表示里多出一个信号，并证明收益来自系统按它执行”。两张画报的“读法（本席）”各写明对方不同轴。与其它 injection_defense_isolation 画报（Voluntary Servitude、GapLeak、Harness Matters、MobileGrail、IDEA、Visual Authority Drift、Afterglow）也不同轴：那些审的是注入内容 / 外壳 / 权限 / 后门 / 注意力，本文的攻击面是不含指令的状态改写。保留：单购物站、12 任务、单骨干；ASR 分母随防御变、无置信区间；标准防御只对比 UCM，无防御性提示 / 指令层级 / 检测器对照；无自适应攻击；间接影响穿过边界；原型开销 8.7 s / 步。
2. **2612.16433 Screenshot or Text Memory（入选）**。机制点：基准审计型——先立一条可核的 pixel-necessity rule（三条件 + 公平记录 + 5 点边界），审计 14 个基准 5,152 个任务得出“候选只有 5 个、全在 MemU-Bench、之外 487 个视觉项全部可重开”，再把一个已发表方法的收益拆开：DualMem 在 AndroTMem 上领先 caption 5.3±1.1 点，但 source − neighbour 8 个对比全过 ±2.5 点等价、换他轨迹池后 img 降 3.9±1.1 而 cap 只降 1.1、检索漏掉全部源屏仍 5.7±1.6——领先来自轨迹上下文而非条目像素；配对套件做正向对照（截图对 OCR 的领先视觉项比文本项大 68±10 / 36±10 / 10±12），前沿 caption 的边界量化到“12 个产品同屏仍落后约 20 点”。审计的隔离做得干净：同一决策轮、同一观测预算只加一个参照轮，池 / 格式 / 图像内容每次只变一处。覆盖面：库里评测方法论族最重（22 / 78 张），但没有一张问“基准测的是不是它声称的能力”，也没有一张涉及记忆模态（截图对文本）；MemCredit 管记忆检索的效用信用，不同轴。保留：人工核验只有一名研究生 160 个任务、无 kappa；标注者同时是被评 reader 且其 caption 用来关掉最后一个候选；DualMem 为回放里重实现的检索池；AndroTMem 归因全是离线回放、live 只在自建套件上核对截图对 OCR 的领先；只有 Android；配对套件是合成 drawn items；live 只判第一个动作。

**与现有 78 张 ready 的机制重复压力**（按 reel/README.md 78 行实数；78 行全部有主卡列）：online_evaluation_methodology 22（最重）、learned_outcome_and_process_judges 11、agent_loop_context_control 10、environmental_injection_attacks 9、injection_defense_isolation 8、high_resolution_target_localisation 7、trajectory_level_policy_training 6、verifiable_execution_reward 5、simulated_lookahead_selection 5、agent_initiated_user_interaction 5、structured_screen_observation 5、exploration_driven_task_synthesis 5、experience_memory_retrieval 3。本期落点：15715 ↔ injection_defense_isolation（8→9）+ structured_screen_observation（5→6）+ environmental_injection_attacks（9→10）；16433 ↔ online_evaluation_methodology（22→23）。两族都是重压族，但按关键词扫 78 行，没有一行涉及执行来源 / 不含指令的状态改写，也没有一行涉及 pixel memory / 记忆模态；15715 所落族里最近的几张（Safety Gates、Afterglow、Voluntary Servitude）轴不同（见上）。上限 9 篇不构成约束，两篇各有一个能立住的机制点，无同题去重。

## 落选

无（候选 2、终选 2）。两篇都值得做：机制点各自成立、证据形态都是受控消融 / 配对对照，与在库 78 张无同题重复；没有为了凑数降低标准，也没有因为池小而加严。

## 画报与 QA 全账

两张均为中文单页画报，版式与配色互不相同，也不与近三期（028 灰绿审计记录纸 / 冷灰车间工单 / 暗夜余晖；029 黄黑警示带分镜板 / 淡藕白四联检票票根；030 深青闸机室 / 浅草纸训练台 / 冰蓝方格纸）雷同。两张都在 eyebrow 下单列一行论文原题，照原文不缩写。

| pid | 版式 | 画布 | PDF | QA |
|---|---|---|---|---|
| 2612.15715 | 赭石出处账簿：深褐横幅 + 三个 DOM 节点各带 created_by / edited_by（示意）+ P(v) 公式 + PageGraph → origin → 节点三枚芯片 + 五种只改用法的处理策略（只给模型看 / 系统执行药丸）+ IFC 与执行来源之别一行 + Table 2 七行 × 四攻击 ASR 色格 / TSR 小字 / 良性 TSR 条 + 表注 + token 变化三根条与开销 ｜ Table 3 WebArena 三行 × 五档条 + 边界卡 | 1600×2705 | 单页 1200×2028.96 pt | 程序化实检通过，pending_visual_qa；**重做 0、fail 0** |
| 2612.16433 | 印相版接触印样：黑色片边横幅 + 三道条件门（→ 三项都成立才测）+ 公平记录 / 5 点边界 + 审计标注核验卡 + Table 1 十四行条形（任务 / 视觉 / 不可恢复 / 候选红点）+ 合计行 + 四段读数 + AndroTMem 归因七条读数 + 换池六根条 + Table 2 七行 × 11 列色格（drawn / real photos / live）+ 读法注 + Table 3 右半五行 × 四列 + 边界卡 | 1560×3690 | 单页 1170×2767.92 pt | 程序化实检通过，pending_visual_qa；**重做 0、fail 0** |

- 渲染：google-chrome headless（playwright，/usr/bin/google-chrome），本机 Noto Sans CJK SC（无 @font-face、无外部字体、远程请求 0）；先跑本仓 reel/render_poster.py（未跟踪，只运行未改），再用本地 harness 以同一浏览器、同一设置重渲并做全套检查（姊妹仓 /home/lingxufeng/Embodied-Harness-Daily/reel/{qa-geo.js, qa-extra.js, qa-blank.py}，vw/vh 按各画布替换后注入；本仓仍无同名脚本，未复制入库；harness / number_audit 为上期目录的本地副本，受 .gitignore 忽略）。render_poster.py 的 overflow（按 1500px 视口）与 fontOK（按 document.fonts）两项对非 1500px 画布 / 系统字体不适用，读数留档于各 assets/render-check.render_poster.json。检查项：qa-geo overW / overH、wide；qa-extra clipped / overlaps / fonts；SVG 文字两两重叠 / 越出 svg / 半进半出实心矩形 / 形状越出 svg / 越出所在面板；HTML 文字块两两重叠 / 越出 body 内容盒 / 压页脚；PNG 四边像素边距；PNG 与 PDF 栅格空带；pdffonts；pdftotext 文本层与 token 完整性（拉丁 / 数字 token 201 / 277 个、≥8 字中文串 83 / 91 段全部完整）；文字—底色对比度抽样（185 / 294 项，0 低对比）；CDP 逐节点字体（仅 Noto Sans CJK SC）；fontTools cmap 缺字 0。终版两张 BAD 全空。
- **15715 的判终版前修订（不计重做）**：首版 SVG 文本里未转义的 `<a id=buy>` / `<span class=price>` 被当成真实元素注入（标签没渲染、还把一个 <a> 算进非页脚底）→ esc() 转义；“GQ + 相关性过滤”标签落在负向条上（对比 2.41）→ 标签左对齐、零轴右移；“Nikolić”的 ć 字体缺字 → 改写为“按页面结构赋信”；定稿前三处措辞：机制图补“节点内容为本席示意”、Quarantine 一行标“§2.3 未缓存”、表注“不降反略升”改为“与 GQ 相当（原文称 comparable）”。数字表首检 0 错误（唯一发现是前导零格式归一，SOURCE.md 记录）。
- **16433 的判终版前修订（不计重做）**：审计面板 SVG 内标题与表头标签重叠 → 表头下移；脚注符号 ∗（U+2217）不在字体 cmap、Chrome 回退到 Noto Sans Math → 改为 *；表头脚注说明缩短。数字表首检 0 错误（130 / 130 / 0）。
- 各目录含 poster.png / poster.pdf / SOURCE.md / QA.md（入库）与 poster.html、assets/（本地可编辑源、harness、render-check，沿用 .gitignore 忽略规则）。

## 收工自检

a) 两张所有“渲染前修正 / 预检修改”均直接改在 assets/gen_poster.py 并重渲，poster.html 由最终版生成器产出（终版编辑“comparable”“为本席示意”“AndroTMem *”“推定”均在 poster.html 中，PNG / PDF 的 mtime 晚于 HTML；CSS 里的 body 高度与画布一致 2705 / 3690）。b) 两张 QA.md 首检表的读数来自终版（render_poster.py 留档 → harness 同设置重渲后）的实际复跑，assets/render-check.json 为终版读数。c) 重做次数与 fail 数：15715 重做 0、fail 0；16433 重做 0、fail 0。

## 数量账

- 候选池 2（老积压 100 篇未纳入；本班新进 inc-l1-113 的 3 篇不在池内）→ 核对 2（2 篇判断字段一致）→ correction 0 → 编辑排除 0 → 终选 2 → 发布 2（两张 0 重做；0 fail）。
- Reel 实数：目录 78 → **80**，README ready 行 78 → **80**；rolling run 59 → **61**；根 README.md 头部 78 / 59 → **80 / 61**。
- 提交：单条 commit，仅含 reel/2612.15715、2612.16433 的 poster.png / poster.pdf / SOURCE.md / QA.md、reel/README.md、根 README.md 与本文件；poster.html 与 assets/ 受 .gitignore 排除，仅存本地。工作区 inbox/ 下 Grok 预删 / 未跟踪改动、research/hf_meta.jsonl、research/corpus.jsonl、l1_manifest.tsv、inc-l1-113 批文件与 l1_material、research/queue、reel/render_poster.py（未跟踪）未触碰、未 stash、未入库；corpus / queue / batches / materials 未写。

## 下期备选

1. **本班 Grok collect 新进 3 篇**（inc-l1-113，12-14 08:53，均 to_l2、evidence_status pending_method，待 L2 确认；本席未核对、未判断）：2612.17885（L1 P3 / judgment / F2,F0：VLM 与指令图像编辑模型能否作为交互式数据仪表盘的世界模型——在观察前预测交互的视觉后果，现有基准只测观察后）、2612.17984（L1 P2 / judgment / F5,F1：专业桌面 grounding 的渐进 zoom 流水线把观测更新与预测更新耦合，更高分辨率局部视图不必然更可靠）、2612.18323（L1 P2 / incremental / F0,F1：真机移动 GUI 长程任务被弹窗 / 断网 / 非预期状态转移打断，可靠执行取决于执行 Harness）。L2 落地后按当日池规则入池。
2. **2612.05569 SPACE**（连续三期落选，已滑出当日池）：回池触发见 selection-028 / 029 / 030；届时以 Plan 部分为主体、Act 部分对照 PACT。
3. **待 Sol 修订（非阻断）**：C-030-1（15112 的“回放读取覆盖 0.00”归属行）。
4. **老积压 100 篇**：建议由总控授权专门的全文核对班。
