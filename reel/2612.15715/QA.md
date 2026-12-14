# QA 记录 — 2612.15715 ProvDOM（逐元素执行来源：DOM 不记“谁改了什么”）

**结论：程序化实检通过（pending_visual_qa）。** 本期执行模型 glm-5.4[1m] 无图像输入，未"看图"；以下为对最终渲染结果的程序化实检与逐项对原文。**重做 0、fail 0**（判终版前的画布预检与措辞修订不计重做，迭代记录见文末）。

## 首检项

1. **数字表逐项对原文**（制图后、判终版前，按 SOURCE.md 数字表）：
   - 自动对账：assets/number_audit.py 把 PDF 文本层里的数字逐个到 research/fulltext/2612.15715.txt 定位。终版 94 个不同取值：85 个原文可定位；定位不到的 9 个 = 8 个前导零格式归一（原表写作 00.0 / 03.3 / 06.6 / 03.5 / 01.8 / 07.7 / 01.7 / 03.4 / 04.8，画报统一为一位小数 0.0 / 3.3 / 6.6 / 3.5 / 1.8 / 7.7 / 1.7 / 3.4 / 4.8）+ 1 个库内画报编号 2612.14401（边界卡“读法”里的对轴引用）。SOURCE.md B 节的派生数（61 / 72、37 / 72、57 / 72、56 / 72、58 / 72、54 / 72、4 / 7）均能按算式重算，画报标“反推”。
   - A 节定位：脚本把 SOURCE.md A 节列出的全部数值到缓存做字符串定位（含前导零归一），105 个不同取值、缺失 0（脚本报的 3 个"缺失"是千分位写法 1,024 / 2,700 / 2,722，缓存原文同为带逗号写法，实际可定位）。
   - Table 2 逐格：生成器的 7 行 × 9 格（4 攻击 × ASR / TSR + 良性 TSR）共 63 格按“ASR / TSR”到缓存 Table 2 逐格比对，0 不一致；Table 3 WebArena 3 行 × 5 档共 15 格到缓存 Table 3 逐格比对，0 不一致。
   - 口径核对：Table 2 每格是 ASR / TSR、末列是良性 TSR（无攻击）；“每种防御的攻击指标只在配对良性运行成功的运行上计算”写在表注与边界卡；主表左色条区分对照（无防御、UCM）/ 标签只给模型看（Annotate）/ 系统按标签执行，与 Table 2 标题“缩进行只变处理策略、provenance 信任边界不变”一致；GQ+Rel. 的 ASR 写“与 GQ 相当（原文称 comparable）”，不写成“上升”。翻译按原文：provenance 译“来源 / 执行来源”、resolved origin 保留原词、In-Page State Forgery 保留原词、restricted reader 译“受限 reader”、withhold 译“扣留”、mask 译“遮蔽”、relevance 译“相关性”；UCM 作译者名保留缩写，作者名 Nikolić 因字体缺 ć（U+0107）改写为“按页面结构赋信”，SOURCE.md 保留原名。
   - 结果：数字项 0 错误。画报未使用任何缓存外数字；§2.3、§3、§5、附录 D / E、Figures 1 / 3 / 4 与 §6 末句未缓存，画报注明。
2. **DOM 溢出 / 交叠**：qa-geo overW = 0、overH = 0、wide = []；qa-extra clipped = []、overlaps = []；元素越出 body 内容盒 = []；HTML 文字块两两重叠 = []；非页脚元素未压页脚（footerGap = 0；边界卡底 2622 < 页脚顶 2638）。
3. **文字裁切**：qa-extra clipped = []；SVG 文字无越出所在 svg、无越出所在面板；pdftotext 抽出的文本无断词（poster.html 里的 201 个拉丁 / 数字 token 在 PDF 文本层里全部完整；83 段 ≥8 字中文串逐段完整）。
4. **像素边距与空白带**：PNG 四边相对底色 #f1e6d2 的边距 左 56 / 右 56 / 上 40 / 下 36；PNG content_bottom 2668（画布高的 98.6%），无 ≥60px 空带；PDF 栅格（pdftoppm 40dpi，667×1128）content_bottom 1110（98.4%），无空带。
5. **PDF 文本层**：单页 1200×2028.96 pt；pdftotext 可抽出 5,173 字符（中文 1,746）；pdffonts 仅 NotoSansCJKsc-Bold / NotoSansCJKsc-Regular（均嵌入、带 Unicode 映射）；eyebrow、论文原题行与标题行文本正确。
6. **图内示意元素的几何相交**：3 个 SVG 共 174 个 <text>，两两无重叠、无越出 svg、无半进半出实心矩形；形状越出 svg = []。机制图的三个节点行、三枚流水线芯片与两枚箭头，右栏五条策略与药丸标签，主表 28 个 ASR 色格 + 28 个 TSR 小字 + 7 根良性条，token 变化三根条与零轴、Table 3 的 15 根条，均不交叠。
7. **字体**：系统字体 Noto Sans CJK SC（无 @font-face、无外部字体）；CDP 逐节点统计只出现 Noto Sans CJK SC（4,933 字形）；fontTools 查 Regular / Bold cmap 缺字 0；文字—底色对比度抽样 185 项、0 低对比。
8. **联网**：渲染期间远程请求 0。

## 版式
- "赭石出处账簿"：羊皮纸底 #f1e6d2；顶部深褐圆角横幅 #3d2416（左侧砖红竖边；eyebrow、论文原题、两行标题，白字、琥珀与浅杏强调）；下方米白卡方角、左侧 5px 青色内嵌竖条；边界卡换砖红竖条。语义色全篇固定：青 #1f6f6b = 系统按 provenance 执行 / 第一方写入，砖红 #b5352a = 第三-party改写 / 高 ASR，赭 #a86f14 = 标签只给模型看 / 中档 ASR，石板蓝 #4f5d78 = 对照 UCM / 流水线芯片，灰 = 无防御。1600×2705 单页；eyebrow 下单列一行论文原题（不缩写）。
- 骨架：深褐横幅 → 问题 / 做法两段 + 三枚元信息标签 → 机制图（左：三个 DOM 节点各带 created_by / edited_by（示意）+ P(v) 公式 + PageGraph → origin → 节点三枚芯片；右：五种只改用法的处理策略，各带“只给模型看 / 系统执行”药丸）+ IFC 与执行来源之别一行 → Table 2 七行 × 四攻击的 ASR 色格 + TSR 小字 + 良性 TSR 条 + 三行表注 → 相关性面板（token 变化三根条 + 开销三行 | Table 3 WebArena 三行 × 五档条）→ 边界与保留六条 → 页脚。
- 与近三期不雷同：028 为灰绿审计记录纸、冷灰车间工单、暗夜余晖深色；029 为黄黑警示带分镜板、淡藕白四联检票票根；030 为深青闸机室、浅草纸训练台、冰蓝方格纸——羊皮纸底 + 深褐横幅 + 节点来源标签账簿 + 七行色格表均未出现过。

## 渲染
- google-chrome headless（playwright，/usr/bin/google-chrome），viewport 1600×1000、device_scale_factor 1、full_page 截图 → poster.png 1600×2705；page.pdf 同宽 → 单页 1200×2028.96 pt。
- 先跑本仓 reel/render_poster.py（未跟踪，只运行未改）：PNG / PDF 产出、pdfPages 1、contentBottom 2669 ≤ 2705；其 overflow（按 1500px 视口量 1600px 画布，全宽元素一律被标）与 fontOK（按 document.fonts 判，系统字体恒为空）两项对本画布不适用，读数原样存 assets/render-check.render_poster.json（仅本地）。再用本地 harness 以同一浏览器、同一设置重渲并做全套检查；**终版 PNG / PDF 来自后一次**（md5 前 12 位：png 6350beebd499、pdf cf01ef38c89e）。
- QA 脚本：姊妹仓 /home/lingxufeng/Embodied-Harness-Daily/reel/{qa-geo.js, qa-extra.js, qa-blank.py}（vw/vh 按 1600×2705 替换后注入；本仓无同名脚本，未复制入库），加本地补充（SVG 文字两两重叠 / 越出 svg / 半进半出实心矩形 / 形状越出 svg / 越出所在面板 / HTML 文字块两两重叠 / 元素越出 body 内容盒 / 非页脚元素是否压页脚 / PNG 四边像素边距 / PDF 栅格空带 / 对比度抽样 / CDP 逐节点字体 / cmap 缺字）。生成期另有保守字宽估计（终版 0 条超宽警告）。harness 与 number_audit 为本地工具，沿用上期目录副本，受 .gitignore 忽略。

## 程序化实检（终版，2705）
- qa-geo：overW = 0、overH = 0；wide = []；4 个 [data-qa] 块（mech 598–1112 / table 1128–1792 / rel 1808–2244 / bounds 2260–2622；左右 56–1544）边界均在画布内，contentBottom 2669 ≤ 2705，非页脚元素底 = 2622，页脚顶 = 2638。
- qa-extra：clipped = []；overlaps = []；fonts Noto Serif / Sans CJK SC 均可用。
- 本地补充：3 个 SVG 共 174 个 <text>，两两无重叠、无越出 svg、无半进半出实心矩形；形状越出 svg = []；越出所在面板 = []；HTML 文字块两两重叠 = []；越出 body 内容盒 = []。
- qa-blank（1600×2705 PNG）：content_bottom 2668（98.6%），无 ≥60px 空带。
- PDF 栅格复检：pdftoppm 40dpi → 667×1128，content_bottom 1110（98.4%），无 ≥60px 空带。
- PNG 四边像素边距：左 56 / 右 56 / 上 40 / 下 36。
- 对比度抽样 185 项 0 低对比；逐节点字体仅 Noto Sans CJK SC（4,933 字形）；cmap 缺字 0；远程请求 0。
- 汇总：BAD 各项全部为空 / 0。

## 迭代记录（全量，如实；均不计重做）
1. R1（body 2650）：内容溢出（实需约 2843）；1 项低对比（“GQ + 相关性过滤”标签落在负向条的青色底上，对比 2.41）；cmap 缺字 1（U+0107 ć，来自“Nikolić”）；footerGap 31——排查发现是 SVG 文本里未转义的 `<a id=buy>` / `<span class=price>` 被当成真实元素注入（标签文字没有渲染、还把一个 <a> 元素算进非页脚底）。
2. R2：标签改为左对齐、零轴右移并缩短比例；去掉作者名改“按页面结构赋信”；节点标签用 esc() 转义 → 几何与对比度全部通过，contentBottom 2651；body 2880 下底部出现 229px 空带 → 改 body 2690（R3）→ 通过。
3. 定稿前措辞修订（同一轮）：机制图左栏标题补“节点内容为本席示意”；Quarantine 一行改为“不可信内容经受限 reader（GPT-5.4 mini）代查（§2.3 未缓存）…”（首版改长后折成三行触发断言，缩回两行）；表注“ASR 不降反略升”改为“与 GQ 相当（原文称 comparable）”；Table 2 数字统一为一位小数。改后表格面板多一行、contentBottom 2669（body 2690 时下边距 21）→ body 2705，先跑 render_poster.py（留档）再以 harness 同设置重渲 → 通过（读数见上）。
4. 数字表首检（number_audit + A 节定位 + Table 2 / Table 3 逐格脚本）：0 错误；唯一发现是格式归一（前导零）与千分位写法，已在 SOURCE.md 记录。
