# QA 记录 — 2612.15112 What You Type Is What Leaks（训练期隐私：记住的是键入，不是所见）

**结论：程序化实检通过（pending_visual_qa）。** 本期执行模型 glm-5.4[1m] 无图像输入，未"看图"；以下为对最终渲染结果的程序化实检与逐项对原文。**重做 0、fail 0**（数字表首检 0 错误；定稿前修订 3 处，不计重做）。

**接手说明**：前席做完了 SOURCE.md、poster.html 与一次通过几何检查的渲染（09:44，assets/render-check.json 记 pass：1600×3917、7,593 字符 / 中文 3,048、11 个 SVG 242 个 text、四边 56 / 56 / 34 / 36、对比度 262 项 0 低对比、7,256 字形），随后运行中断，QA.md 未写。前席的渲染次数与中间修订不可考，本席不代为补记；以下首检、修订与终版读数均为本席实做。

## 首检项

1. **数字表逐项对原文**（按 SOURCE.md 数字表；缓存为节选，长行用 python 整行读）：
   - 自动对账：assets/number_audit.py 把 PDF 文本层里的数字逐个到 research/fulltext/2612.15112.txt 定位。终版 110 个不同取值：108 个原文可定位；定位不到的 2 个不是数据——"6.2"是边界卡里的节号（§6.2），"2606.12666"是库内画报 CAPED 的编号。
   - A 节定位：独立脚本把 SOURCE.md A 节 25 行的全部数值到缓存做字符串定位，106 个不同取值、缺失 0。B 节两个派生数（41 = 18 + 23；17 = 9 + 8）按算式重算一致。
   - Table 2 逐格：从生成器取出 5 个角色 × 2 个骨干的（进 top-5 / 排第一 / 写出 / 增益），到缓存 Table 2 按角色标签后逐个按序比对，0 不符。
   - Table 4 逐格：从生成器取出 8 行 × 4 列共 32 格，在缓存 Table 4 对应行的窗口内按序比对，0 不符。口径按原表：回放一行在 Rule 2 下是"—"（缓存未列），"覆盖 0.00"属于"单行梯度 · 下一屏上的 secret"一行；"1.00 注c"是构造使然、并未运行；0 / 0 注b 另有 5 次只改损失的运行。
   - 口径核对：名次类指标的分母是 101 个候选、每个角色集 27 个 secret；"每行 27 个 secret 分三组（另有 45 个未训练）"与"每 secret 10 次暴露"分开标；Table 2 是本地训练 client 0，Table 4 另有 FingerTip 上一次 central pass；Table 3 的真实文本找回率"按 §5 的实测率推算"，只有"已知轮内核对候选"另有六轮 × 三个用户的小样本实测 44.3%（计算值 41.6%），画报两者并排并注明。翻译按原文：memorise 译"记住"、typed output 译"键入输出"、copy 译"照抄"、written out 译"逐字写出"、gain 译"增益"、surprisal 保留原词、owner / secret / central pass / pass 保留原词、honest-but-curious 保留原词、covered 译"覆盖"。
   - 结果：数字项 0 错误。画报未使用任何缓存外数字；§2、§6.1 Rule 1 公式之后（含 §6.2、§6.3 代价）、§7、Proposition 6.1 与附录 A–J 未缓存，画报逐处注明。
2. **DOM 溢出 / 交叠**：qa-geo overW = 0、overH = 0、wide = []；qa-extra clipped = []、overlaps = []；元素越出 body 内容盒 = []；HTML 文字块两两重叠 = []；非页脚元素未压页脚（边界卡底 3834 < 页脚顶 3850）。
3. **文字裁切**：qa-extra clipped = []；SVG 文字无越出所在 svg、无越出所在面板；pdftotext 抽出的文本无断词（poster.html 里的 204 个拉丁 / 数字 token 在 PDF 文本层里全部完整；121 段 ≥8 字中文串逐段完整）。
4. **像素边距与空白带**：PNG 四边相对底色 #f1f4e8 的边距 左 56 / 右 56 / 上 34 / 下 36；PNG content_bottom 3880（画布高的 99.1%），无 ≥60px 空带；PDF 栅格（pdftoppm 40dpi，667×1633）content_bottom 1615（98.9%），无空带。
5. **PDF 文本层**：单页 1200×2938.08 pt；pdftotext 可抽出 7,623 字符（中文 3,070）；pdffonts 仅 NotoSansCJKsc-Bold / NotoSansCJKsc-Regular（均嵌入、带 Unicode 映射）；eyebrow、论文原题行与标题行文本正确。
6. **图内示意元素的几何相交**：11 个 SVG 共 242 个 <text>，两两无重叠、无越出 svg、无半进半出实心矩形；形状越出 svg = []。训练行的五个槽位与角色标注、两道闸门与箭头、Table 2 的十组条与数值标签、横幅示意与 PIN 小键盘（10 个键）、真实用户四卡、模型用户 / 服务器两块、Table 3 四行、Rule 1 / Rule 2 两卡与代价卡、Table 4 的 8 行 × 4 列，均不交叠。
7. **字体**：系统字体 Noto Sans CJK SC（无 @font-face、无外部字体）；CDP 逐节点统计只出现 Noto Sans CJK SC（7,286 字形）；fontTools 查 cmap 缺字 0；文字—底色对比度抽样 262 项、0 低对比。
8. **联网**：渲染期间远程请求 0。

## 版式
- "浅草纸训练台"：浅草绿纸底 #f1f4e8，白卡方角、顶边 3px 色条；墨紫字 #2a2430。语义色全篇固定：梅红 #8a2d5e = 被记住 / 仍泄露，青绿 #4f7a4b = 不被记住 / 该路被关上，赭 #a8731a = 服务器视角 / 代价 / 减弱但仍有残留，石板蓝 #44598a = 模型用户视角，灰 = 未训练对照。1600×3917 单页；eyebrow 下单列一行论文原题（不缩写）。
- 骨架：问题 / 做法两段 + 四枚元信息条 → 一行训练数据的五个槽位（四个角色各标去向）+ 两道闸门（在输出里吗 / 预测得出吗）→ Table 2 五角色 × 两骨干的条与三列数 → 横幅实验 / 点入的 PIN / 83 个真实用户三卡 → 模型用户（w·δ 稀释）对服务器（未稀释 + 读输入）两栏 → Table 3 真实文本找回率 + Rule 1 / Rule 2 与代价 → Table 4 八行 × 四列（着色标该路是否被关上）→ 边界与保留 → 页脚。
- 与近三期不雷同：028 为灰绿审计记录纸、冷灰车间工单、暗夜余晖深色；029 为黄黑警示带分镜板（浅麦黄）、淡藕白四联检票票根；本期另两张是深青闸机室（薄荷灰底 + 深青横幅）与冰蓝方格纸 + 四级阶梯——浅草绿纸底、训练行槽位与"两道闸门"骨架均未出现过。

## 渲染
- google-chrome headless（playwright，/usr/bin/google-chrome），viewport 1600×1000、device_scale_factor 1、full_page 截图 → poster.png 1600×3917；page.pdf 同宽 → 单页 1200×2938.08 pt。
- 先跑本仓 reel/render_poster.py（未跟踪，只运行未改）：PNG / PDF 产出、pdfPages 1、contentBottom 3881 ≤ 3917；其 overflow（按 1500px 视口量 1600px 画布，全宽元素一律被标）与 fontOK（按 document.fonts 判，系统字体恒为空）两项对本画布不适用，读数原样存 assets/render-check.render_poster.json（仅本地）。再用本地 harness 以同一浏览器、同一设置重渲并做全套检查；**终版 PNG / PDF 来自后一次**。
- QA 脚本：姊妹仓 /home/lingxufeng/Embodied-Harness-Daily/reel/{qa-geo.js, qa-extra.js, qa-blank.py}（vw/vh 按 1600×3917 替换后注入；本仓无同名脚本，未复制入库），加本地补充（SVG 文字两两重叠 / 越出 svg / 半进半出实心矩形 / 形状越出 svg / 越出所在面板 / HTML 文字块两两重叠 / 元素越出 body 内容盒 / 非页脚元素是否压页脚 / PNG 四边像素边距 / PDF 栅格空带 / 对比度抽样 / CDP 逐节点字体 / cmap 缺字）。生成期另有保守字宽估计（终版 0 条超宽警告）。

## 程序化实检（终版）
- qa-geo：overW = 0、overH = 0；wide = []；12 个 [data-qa] 块（row 489–898 / gates 489–895 / channels 914–1724 / banner 1740–2137 / pin 1740–2109 / real 1740–2132 / users 2153–2493 / server 2153–2473 / t3 2509–2855 / rules 2509–2889 / t4 2905–3445 / bounds 3461–3834；左右 56–1544）边界均在画布内，contentBottom 3881 ≤ 3917，非页脚元素底 = 3834，页脚顶 = 3850。
- qa-extra：clipped = []；overlaps = []；fonts Noto Serif / Sans CJK SC 均可用。
- 本地补充：11 个 SVG 共 242 个 <text>，两两无重叠、无越出 svg、无半进半出实心矩形；形状越出 svg = []；越出所在面板 = []；HTML 文字块两两重叠 = []；越出 body 内容盒 = []。
- qa-blank（1600×3917 PNG）：content_bottom 3880（99.1%），无 ≥60px 空带。
- PDF 栅格复检：pdftoppm 40dpi → 667×1633，content_bottom 1615（98.9%），无 ≥60px 空带。
- PNG 四边像素边距：左 56 / 右 56 / 上 34 / 下 36。
- 对比度抽样 262 项 0 低对比；逐节点字体仅 Noto Sans CJK SC；cmap 缺字 0；远程请求 0。
- 汇总：BAD 各项全部为空 / 0。

## 修订记录（本席，如实）
1. 接手核对：通读 PDF 文本层逐句对原文缓存，并跑上面三项脚本（number_audit、A 节定位、Table 2 / Table 4 逐格）→ 数字项 0 错误，首检通过，不触发重做。
2. 定稿前修订 3 处（不计重做）：(a) Table 4"下一屏上的 secret 排第一"一格在 Rule 2 下是 0.42 / 0.58、被覆盖的 0.00——原着色把它涂成"该路被关上"的青绿，与读数"要到 Rule 2 才降到 0.42 / 0.58"相抵 → 增一档"赭 = 明显减弱但仍有四到六成"并改图例；(b) 99 个客户端那一条补回原文的限定"从已训练模型起共 10 轮"；(c) Table 4 说明句"除非注明为一个种子"改为"除非另注均为一个种子"，"给两个值时"改为"给两个值处"。
3. 终版：改后重生成，12 个区块的边界与前席最后一次渲染逐项相同（画布仍 1600×3917、contentBottom 3881，只有那一格的着色与三处文字变了），先跑 render_poster.py（留档）再以 harness 同设置重渲 → 通过（读数见上）。poster.html 改前改后的文本差分只有这三处。

遗留观察：无。视觉 QA 待有图像能力的席位复核（pending_visual_qa）。
