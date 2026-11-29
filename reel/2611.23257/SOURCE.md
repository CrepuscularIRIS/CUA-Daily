# SOURCE — 2611.23257 StatePortal

- 论文：*StatePortal: Agentic Checkpoint Synthesis for Testing Deep States in Interactive Software*，arXiv 2611.23257v1。
- 核对材料：research/fulltext/2611.23257.txt（节选缓存：摘要、§1–§5（含 Table 2 校准段、§5.1、§5.2 前半）、§7；§6 相关工作与附录 A/B 不在缓存，无 .full.txt）。L2 记录：inc-l2-57（P3 / confirmed / to_l3；q1 measured_own，q2 open_failure，q3 judgment，q4 fits；supersedes inc-l1-103）。
- 本期核对（selection-022）：L2 字段、两条 facts、6 条 subcard_checks 与缓存逐项一致，无 correction。L2 biggest_gap 已写明 StatePortal 本身不是 GUI agent（B 类收录部分为 DeepStateBench 与合取 oracle）。
- 全部数字为作者报告，未复现；画报上的"两条路到 Start"、合取 ∧ 门均按正文文字绘制，非原文图。

## 机制 / 设计
| 画报内容 | 原文定位 |
|---|---|
| 深层状态 = 需要长交互历史的状态；成本跨提交复现；自渲染引擎无元素树；像素 agent O(n) 次决策且误差累积 | 摘要；§1 |
| 输入 (u, R)：自然语言功能测试用例 + 只读源码；输出检查点 ĉ = (τ, η, ẑ, V, α, A)；hook = 每应用一次绑定的状态转移接口；能力契约 Σ = h(R, B) 不含逐测试状态与隐藏判据 | §2 Task Definition |
| 有界 ReAct 探索 ≤16 轮、每轮 ≤1 次仓库查询（list_dir / grep / read_file）；引用须指向访问过的文件 | §3.1 |
| 恢复策略 τ / 载荷 η / 语义 Start ẑ；预测断言 A 不影响验收 | §3.2–3.3 |
| Onboarding：每应用 5 例验证（2 例留出）；gpt-5.6-sol 下 10/10 应用无人工干预（3 现有 API / 3 扩展机制 / 4 测试门控入口），5.49M token、2,838 s；独立复现 6.07M token ≈ $7；每试验只评一个候选、至多一次结构修复 | §3.4 |
| Valid_Start：恢复态与声明 Start 一致、运行时健康、帧就绪、save-restorable 需经保存/重载往返；隐藏 Start oracle 通过后再查 Valid_Trans | §2 |
| DeepStateBench：61 任务 / 10 应用（7 游戏 46 任务 + JupyterLab、LibreOffice、Blender 15 任务）；10.9M 行、5 语言族、6 渲染栈；6 个应用无 DOM/a11y 树 | §4、§4.1 |
| 任务来源三段机械管线 + 改写；四道门；61 个 oracle 构建参考解两次程序态资格运行全通过（122/122，Table 27） | §4.2 |
| 合取 oracle：O_prog ∧ O_vis；Start 门程序态先、视觉后（运行时暂停截帧），Goal 门再查两通道；单调性：O_vis 只能下调不能上调；O_prog=Fail 时跳过视觉调用（附录 B.11）；视觉规则容忍良性非确定性 | §4.3 |
| 校准：judge qwen3-vl-flash；两名盲标 VLM（glm-5.3-flash、doubao-seed-2-1-turbo）+ claude-sonnet-5 仲裁；200 样本 = 40 基态 × 5 变体；GLM/Doubao 一致 199/200（κ=0.9896）；Qwen 严格准确率 96.0%（κ=0.9173）、假接受 3.39%、假拒绝 4.88%；80 个程序态不可见故障视觉拒 77（96.25%，CI [91.25, 100]） | §4.3 Cross-VLM calibration |

## 结果
| 画报内容 | 原文定位 |
|---|---|
| 三配置定义：Agent S3 冷启动 / Agent S3 w/ Checkpoint（隔离状态构造）/ StatePortal（隔离执行接口）；61 任务 × 3 决策模型 × 种子 0–2 = 1,647 注册试验（549/配置）；扩展行（CUA Agent / ScaleCUA、gpt-6-astra）n=183 不并入 | §5.1.1 |
| Table 2 全部行（terra 8.7/0.0/302.0 · 30.1/47.3/14.2/96.6 · 30.6/80.4/24.6/51.6；gemini 7.1/0.0/554.3 · 47.0/24.4/11.5/181.4 · 50.3/70.7/35.5/115.1；kimi 7.7/0.0/368.6 · 32.8/16.7/5.5/213.4 · 34.4/65.1/22.4/153.5；astra 21.3/0.0/248.9 · 48.1/29.5/14.2/162.6 · 48.1/63.6/30.6/135.7） | §5.1.1 Table 2 |
| 汇总：S3 Start 7.8% / E2E 0% / 408.3k；S3 w/ Ckpt 36.6% / 10.4%（CI [4.9, 16.6]）/ 163.8k；StatePortal 38.4% / 27.5%（CI [19.3, 36.1]）/ 106.7k；McNemar Holm 后 p ≤ 0.00195；每完成试验请求 42.4 → 16.2 → 7.4；恢复 1–3 s；17.1 点 E2E 差 | §5.1.1 正文 |
| Delegated：Start 43.9% vs 38.4%，Goal|Start 55.2% vs 71.6%（差 16.4，CI [7.0, 25.9]），E2E 24.2% vs 27.5% | §5.1.1；Table 22 |
| 重放：112 检查点 / 8 profile × 5–13 次 × 2 环境 = 1,361 次；98.90% 复现（CI [96.8, 100]）；含 29 个被接受检查点全部 328 次；中位 422 ms；1 个不一致、1 个一致但异于原判定（附录 B.24）；累计 token 首轮即低于两种 S3 配置（terra 51.6k vs 302.0k / 96.6k） | §5.1.2 |
| 真实缺陷：11 个有合并修复、无 F2P 测试的 issue（6 JupyterLab / 3 Luanti / 2 OpenRA）；440 格（各 88）→ 分析 430；8 个可比任务分离 7 个 | §5.2；Table 3 |

## 修正记录（制稿期）
- 初稿用 ĉ / ẑ 表示检查点与语义 Start，二者不在 Noto Sans CJK SC 字形集内，终版改为 c / z，含义在括号内逐项列出。
- 画报未引用 §6 与附录 A/B 的任何内容；"附录 B.11 / B.24 / Table 22 / Table 27" 为正文引用的定位，未核对附录原文。
