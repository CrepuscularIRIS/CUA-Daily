# QA 记录 — 2612.16433 Screenshot or Text Memory（公开基准几乎不测 pixel memory）

**结论：程序化实检通过（pending_visual_qa）。** 本期执行模型 glm-5.4[1m] 无图像输入，未"看图"；以下为对最终渲染结果的程序化实检与逐项对原文。**重做 0、fail 0**（判终版前的画布预检与符号修订不计重做，迭代记录见文末）。

## 首检项

1. **数字表逐项对原文**（制图后、判终版前，按 SOURCE.md 数字表）：
   - 自动对账：assets/number_audit.py 把 PDF 文本层里的数字逐个到 research/fulltext/2612.16433.txt 定位。终版 130 个不同取值、130 个原文可定位、定位不到 0。SOURCE.md B 节没有派生数值（只有列标签推定、色格分档与条形比例三项说明）。
   - A 节定位：脚本把 SOURCE.md A 节列出的全部数值到缓存做字符串定位，149 个不同取值、缺失 0（脚本报的 1 个"缺失"是 −5 的负号写法：缓存写作连字符 -5，实际可定位）。
   - 表类逐格：生成器 Table 2 的 7 行 × 11 列共 77 格按行对缓存 Table 2，0 不一致；Table 3 右半 5 行 × 4 列对缓存，0 不一致；Table 1 十四行（任务 / carried / 视觉 / 不可恢复 / 候选）逐行对缓存 Table 1 一致（脚本正则命中 12 行，OSWorld 2.0 与 Windows Agent Arena 两行因名称含空格 / 前缀重名由本席逐数核对：108 / 94 / 45 / 3 / 0 与 154 / 23 / 2 / 0 / 0），且五列各自求和 = 合计行 5,152 / 2,282 / 424 / 18 / 5（生成器断言）。
   - 口径核对：Table 2 是“三个 8B–9B 模型合并、chance 25%”，live 列与回放列分开标；Table 3 右半是“Opus 读自己的记录”，与左半“三个 8B–9B 读一条源记录”分开标；DualMem 的“领先”（img 对 cap / OCR）与“下降”（换池后 img / cap 各自）分开标；± 一律写成原文的对称半宽。L2 保留的“Table 2 live 三列表头错位、列标签不能完全确定”，本席按表头词序与每行 11 个数值推定为 Text / Coarse / Medium，并写进边界卡 5。翻译按原文：pixel memory 保留原词、carried 译“携带”、unrecoverable 译“不可恢复”、fair record 译“公平记录”、delayed reveal 译“延迟揭示”、replay 译“回放”、neighbour 译“邻居屏幕”、other-trajectory pool 译“他轨迹池”、task-blind caption 译“任务无关 caption”、task-aware note 译“任务相关 note”、look-alike 保留原词、nameability 译“可命名度”；脚注符号原表 ∗（U+2217）字体缺字，改用 *（SOURCE.md 记录）。
   - 结果：数字项 0 错误。画报未使用任何缓存外数字；§2、§6、§5 “Real photos” 之后、Appendices C / D / E / H 未缓存，画报注明。
2. **DOM 溢出 / 交叠**：qa-geo overW = 0、overH = 0、wide = []；qa-extra clipped = []、overlaps = []；元素越出 body 内容盒 = []；HTML 文字块两两重叠 = []；非页脚元素未压页脚（footerGap = 0；边界卡底 3605 < 页脚顶 3621）。
3. **文字裁切**：qa-extra clipped = []；SVG 文字无越出所在 svg、无越出所在面板；pdftotext 抽出的文本无断词（poster.html 里的 277 个拉丁 / 数字 token 在 PDF 文本层里全部完整；91 段 ≥8 字中文串逐段完整）。
4. **像素边距与空白带**：PNG 四边相对底色 #eef0f2 的边距 左 56 / 右 56 / 上 40 / 下 38；PNG content_bottom 3651（画布高的 98.9%），无 ≥60px 空带；PDF 栅格（pdftoppm 40dpi，650×1538）content_bottom 1519（98.8%），无空带。
5. **PDF 文本层**：单页 1170×2767.92 pt；pdftotext 可抽出 6,787 字符（中文 2,338）；pdffonts 仅 NotoSansCJKsc-Bold / NotoSansCJKsc-Regular（均嵌入、带 Unicode 映射）；eyebrow、论文原题行与标题行文本正确。
6. **图内示意元素的几何相交**：4 个 SVG 共 282 个 <text>，两两无重叠、无越出 svg、无半进半出实心矩形；形状越出 svg = []。三道条件门与箭头、审计十四行的任务条 / 视觉条 / 琥珀块 / 红点与右侧三列数、换池六根条与零轴、Table 2 的 11 列分组头 + 77 个色格、Table 3 右半表头与 20 个格，均不交叠。
7. **字体**：系统字体 Noto Sans CJK SC（无 @font-face、无外部字体）；CDP 逐节点统计只出现 Noto Sans CJK SC（6,423 字形）；fontTools 查 Regular / Bold cmap 缺字 0；文字—底色对比度抽样 294 项、0 低对比。
8. **联网**：渲染期间远程请求 0。

## 版式
- "印相版接触印样"：冷灰相纸底 #eef0f2；顶部黑色横幅 #141414（上下各一条 #2a2a2a 的片边条，eyebrow、论文原题、两行标题，白字、琥珀强调）；下方白卡方角、左侧 5px 靛色内嵌竖条；边界卡换砖红竖条。语义色全篇固定：琥珀 #c07210 = 截图 / 像素记忆 / 不可恢复项，靛 #2f3f8f = 文本记录（OCR / caption / note）与视觉项条，青 #17756d = 探针有效的读数，灰 #6b7078 = 无历史 / 近 chance，砖红 #b23a2e = 候选。1560×3690 单页；eyebrow 下单列一行论文原题（不缩写）。
- 骨架：黑色片边横幅 → 问题 / 做法两段 + 三枚元信息标签 → 三道条件门（条件 (1)(2)(3) → “三项都成立才测”）+ 公平记录与 5 点边界两段 + 审计标注核验卡 → Table 1 十四行条形（任务 / 视觉 / 不可恢复 / 候选）+ 合计行 + 四段读数 → AndroTMem 归因（左：七条读数；右：换池六根条 + 三段注）→ Table 2 的 7 行 × 11 列色格（drawn / real photos / live 三组）+ 读法注 + Table 3 右半五行 × 四列 + 两段注 → 边界与保留六条 → 页脚。
- 与近三期不雷同：028 为灰绿审计记录纸、冷灰车间工单、暗夜余晖深色；029 为黄黑警示带分镜板、淡藕白四联检票票根；030 为深青闸机室、浅草纸训练台、冰蓝方格纸；本期另一张（15715）是羊皮纸底 + 深褐横幅的来源账簿——冷灰相纸 + 黑色片边横幅 + 十四行审计条形 + 11 列色格表均未出现过。

## 渲染
- google-chrome headless（playwright，/usr/bin/google-chrome），viewport 1560×1000、device_scale_factor 1、full_page 截图 → poster.png 1560×3690；page.pdf 同宽 → 单页 1170×2767.92 pt。
- 先跑本仓 reel/render_poster.py（未跟踪，只运行未改）：PNG / PDF 产出、pdfPages 1、contentBottom 3652 ≤ 3690；其 overflow（按 1500px 视口量 1560px 画布，全宽元素一律被标）与 fontOK（按 document.fonts 判，系统字体恒为空）两项对本画布不适用，读数原样存 assets/render-check.render_poster.json（仅本地）。再用本地 harness 以同一浏览器、同一设置重渲并做全套检查；**终版 PNG / PDF 来自后一次**（md5 前 12 位：png 9915f07cae32、pdf d23c20e92998）。
- QA 脚本：姊妹仓 /home/lingxufeng/Embodied-Harness-Daily/reel/{qa-geo.js, qa-extra.js, qa-blank.py}（vw/vh 按 1560×3690 替换后注入；本仓无同名脚本，未复制入库），加本地补充（同 15715）。生成期另有保守字宽估计（终版 0 条超宽警告）。harness 与 number_audit 为本地工具，沿用上期目录副本，受 .gitignore 忽略。

## 程序化实检（终版，3690）
- qa-geo：overW = 0、overH = 0；wide = []；5 个 [data-qa] 块（rule 593–1031 / audit 1047–1791 / dual 1807–2325 / suite 2341–3177 / bounds 3193–3605；左右 56–1504）边界均在画布内，contentBottom 3652 ≤ 3690，非页脚元素底 = 3605，页脚顶 = 3621。
- qa-extra：clipped = []；overlaps = []；fonts Noto Serif / Sans CJK SC 均可用。
- 本地补充：4 个 SVG 共 282 个 <text>，两两无重叠、无越出 svg、无半进半出实心矩形；形状越出 svg = []；越出所在面板 = []；HTML 文字块两两重叠 = []；越出 body 内容盒 = []。
- qa-blank（1560×3690 PNG）：content_bottom 3651（98.9%），无 ≥60px 空带。
- PDF 栅格复检：pdftoppm 40dpi → 650×1538，content_bottom 1519（98.8%），无 ≥60px 空带。
- PNG 四边像素边距：左 56 / 右 56 / 上 40 / 下 38。
- 对比度抽样 294 项 0 低对比；逐节点字体仅 Noto Sans CJK SC（6,423 字形）；cmap 缺字 0；远程请求 0。
- 汇总：BAD 各项全部为空 / 0。

## 迭代记录（全量，如实；均不计重做）
1. R1（body 3400）：内容溢出（实需约 3638）；审计面板 SVG 内标题与表头标签重叠（ox 220 / oy 9）；脚注符号 ∗（U+2217）不在字体 cmap，Chrome 回退到 Noto Sans Math（2 个字形）；另有 1 条字宽警告（表头脚注说明过长）。
2. R2：表头下移 14px、脚注说明缩短；∗ 改为 * → 几何、字体、对比度全部通过，contentBottom 3652（body 3675 时下边距 23）→ body 3690，先跑 render_poster.py（留档）再以 harness 同设置重渲 → 通过（读数见上）。
3. 数字表首检（number_audit + A 节定位 + Table 1 / 2 / 3 逐格脚本）：0 错误；唯一发现是 ∗ 的符号替换与 −5 的负号写法，已在 SOURCE.md 记录。
