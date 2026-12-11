# QA 记录 — 2612.04217 ShellOrScreen（能力缺口定位：情境在电脑里，请求不说）

**结论：程序化实检通过（pending_visual_qa）。** 本期执行模型 glm-5.4[1m] 无图像输入，未"看图"；以下为对最终渲染结果的程序化实检与逐项对原文。**重做 0、fail 0。**

## 首检项

1. **数字表逐项对原文**（制图后、判终版前，按 SOURCE.md 数字表）：
   - 自动对账：assets/number_audit.py 把 PDF 文本层里的数字逐个到 research/fulltext/2612.04217.txt 定位。终版 131 个不同取值：125 个原文可定位；定位不到的 6 个 = SOURCE.md B 节的派生数 +23.9（67.9 − 44.0）、39.1（37.5 + 1.6）、±6.4 点（√(0.25 / 61)）、±2.4 点（√(0.25 / 61 / 7)），另两个是阶梯纵轴的刻度标签"80"与 15:00 / 22:00 里的"00"（原文写 3pm / 10pm，画报按 24 小时制换算，§4.3）——脚本重算一致，刻度与时刻不是数据。
   - A 节定位：脚本把 SOURCE.md A 节列出的全部数值到缓存做字符串定位，131 个不同取值、缺失 0。
   - Table 2 逐格：脚本把 SOURCE.md 抄录的 15 行 × 6 格按原顺序在 Table 2 抽取窗口内逐个命中（15 / 15 行）；四组按任务数换回整数题数，之和 = 总成功题数（15 / 15 行一致，如 GPT-5 mini 9 + 3 + 1 + 3 = 16 = 207 × 7.7%）。缓存抽取文本在 4 行里多出 5 个"0"token（Gemini 4 Argon、GPT-5.4、DeepSeek-V4.1 Flash 的"进行中的活动"，GPT-5 mini 的"用途与约定 / 进行中的活动"），按加权与整数题数反解，见 SOURCE.md B 节。
   - 口径核对：Table 2 = 15 个模型 × 207 题（总成功率 / SWS / 四组任务通过率）；提示实验 = 7 个模型 × 61 个任务（每个模板取 1 个），两套分母不混写；"无引导 37.5%"是提示实验基线（摘要），不是 Table 2 的 15 模型均值。翻译按原文：unguided 译"无引导"、reminder 译"提醒"、facts 译"事实"、meaning 译"真意"；shell 保留原词、screen 译"屏幕"；ongoing activities 译"进行中的活动"、SWS（step-weighted success）保留缩写；"参考路线通过 207/207"对应 reference trajectory passes all 207 tasks。
   - 结果：数字项 0 错误。逐句核对定性陈述时改了 4 处措辞（见迭代记录第 3、4 步），均为收窄或补注，不涉及数字。
   - 画报未使用任何缓存外数字；提示实验 7 个模型的完整名单与逐臂值（附录 C、Fig. 4）未缓存，画报只用 7 模型均值与正文点名的两个端点。
2. **DOM 溢出 / 交叠**：qa-geo overW = 0、overH = 0、wide = []；qa-extra clipped = []、overlaps = []；元素越出 body 内容盒 = []；HTML 文字块两两重叠 = []；非页脚元素未压页脚（边界卡底 3395 < 页脚顶 3411）。
3. **文字裁切**：qa-extra clipped = []；SVG 文字无越出所在 svg、无越出所在面板；pdftotext 抽出的文本无断词（poster.html 里的 212 个拉丁 / 数字 token 在 PDF 文本层里全部完整；113 段长中文串逐段完整）——本地折行函数按空格或汉字断行，不切拉丁词与数字。
4. **像素边距与空白带**：PNG 四边相对底色 #e9eef5 的边距 左 56 / 右 56 / 上 54 / 下 36；PNG content_bottom 3441（画布高的 98.9%），无 ≥60px 空带；PDF 栅格（pdftoppm 40dpi，634×1450）content_bottom 1432（98.8%），无空带。
5. **PDF 文本层**：单页 1140×2609 pt；pdftotext 可抽出 5,758 字符（中文 2,611）；pdffonts 仅 NotoSansCJKsc-Bold / NotoSansCJKsc-Regular（均嵌入、带 Unicode 映射）；eyebrow 与标题行文本正确。
6. **图内示意元素的几何相交**：6 个 SVG 共 245 个 <text>，两两无重叠、无越出 svg、无半进半出实心矩形；形状越出 svg = []。任务解剖的屏幕框、四级阶梯的柱与增量标注、通道规则面板的两枚指针与刻度轴、主表色块、2×2 决策卡与文字均不交叠。
7. **字体**：系统字体 Noto Sans CJK SC（无 @font-face、无外部字体）；CDP 逐节点统计只出现 Noto Sans CJK SC（5,453 字形）；fontTools 查 cmap 缺字 0；文字—底色对比度抽样 259 项、0 低对比。
8. **联网**：渲染期间远程请求 0。

## 版式
- "冰蓝方格纸 + 四级阶梯"：冰蓝方格纸底 #e9eef5（细网格线），白卡；墨蓝字 #16233b。四个提示臂在全篇固定配色：无引导 = 石板灰蓝 #5b6b85、提醒 = 砖橙 #e05a33、事实 = 青 #137d7d、真意 = 赭金 #b9821f。1520×3478 单页。eyebrow 下单列一行论文原题（不缩写）。
- 骨架：问题 / 做法两段 + 元信息条（207 任务 · 61 模板；主表与提示实验两套口径）→ 任务解剖（请求 + 电脑上四类已备好的事实与任务数）→ 四级信息阶梯（四根柱、三段增量标注）→ 通道规则指针（+1.6 / −3.5 对 ±2.4 点的噪声带）→ 主表（15 行 × 6 列色块，失分集中在"进行中的活动"）→ 该问的时候问了吗（2×2 决策卡）→ 失败的形状（三张卡）→ 边界与保留 → 页脚。
- 与近三期不雷同：027 零发布；028 为灰绿审计记录纸、冷灰车间工单、暗夜余晖深色；029 为黄黑警示带分镜板（浅麦黄）、淡藕白四联检票票根——方格纸底与阶梯骨架均未出现过。

## 渲染
- google-chrome headless（playwright，/usr/bin/google-chrome），viewport 1520×1000、device_scale_factor 1、full_page 截图 → poster.png 1520×3478；page.pdf 同宽 → 单页 1140×2609 pt。
- 先跑本仓 reel/render_poster.py（未跟踪，只运行未改）：PNG / PDF 产出、pdfPages 1、contentBottom 3442 ≤ 3478；其 overflow（按 1500px 视口量 1520px 画布，全宽元素一律被标）与 fontOK（按 document.fonts 判，系统字体恒为空）两项对本画布不适用，读数原样存 assets/render-check.render_poster.json（仅本地）。再用本地 harness 以同一浏览器、同一设置重渲并做全套检查；**终版 PNG / PDF 来自后一次**。
- QA 脚本：姊妹仓 /home/lingxufeng/Embodied-Harness-Daily/reel/{qa-geo.js, qa-extra.js, qa-blank.py}（vw/vh 按 1520×3478 替换后注入；本仓无同名脚本，未复制入库），加本地补充（SVG 文字两两重叠 / 越出 svg / 半进半出实心矩形 / 形状越出 svg / 越出所在面板 / HTML 文字块两两重叠 / 元素越出 body 内容盒 / 非页脚元素是否压页脚 / PNG 四边像素边距 / PDF 栅格空带 / 对比度抽样 / CDP 逐节点字体 / cmap 缺字）。生成期另有保守字宽估计（终版 0 条超宽警告）。

## 程序化实检（终版 R5）
- qa-geo：overW = 0、overH = 0；wide = []；7 个 [data-qa] 块（anatomy 488–862 / ladder 878–1340 / rules 1356–1676 / table 1692–2317 / ask 2333–2703 / fail 2719–2967 / bounds 2983–3395；左右 56–1464）边界均在画布内，contentBottom 3442 ≤ 3478，非页脚元素底 = 3395，页脚顶 = 3411。
- qa-extra：clipped = []；overlaps = []；fonts Noto Serif / Sans CJK SC 均可用。
- 本地补充：6 个 SVG 共 245 个 <text>，两两无重叠、无越出 svg、无半进半出实心矩形；形状越出 svg = []；越出所在面板 = []；HTML 文字块两两重叠 = []；越出 body 内容盒 = []。
- qa-blank（1520×3478 PNG）：content_bottom 3441（98.9%），无 ≥60px 空带。
- PDF 栅格复检：pdftoppm 40dpi → 634×1450，content_bottom 1432（98.8%），无 ≥60px 空带。
- PNG 四边像素边距：左 56 / 右 56 / 上 54 / 下 36。
- 对比度抽样 259 项 0 低对比；逐节点字体仅 Noto Sans CJK SC；cmap 缺字 0；远程请求 0。
- 汇总：BAD 各项全部为空 / 0。

## 迭代记录（全量，如实；均不计重做）
1. R1（body 3400）：contentBottom 3412 > 3400、下边距不足；通道规则面板 4 处 SVG 文字相交（副标题与指针刻度标签纵向重叠 4px；刻度"45"与轴说明相交）→ 副标题上移、刻度标签下移到基线 106、轴说明移到刻度下方；画布按内容底 + 36 重定为 3448。
2. R2（body 3448）：几何全部通过。随后通读 PDF 文本层，发现 6 处断词（GPT-6.1 Sol（m/edium）、Claude C/ode、15:0/0、DeepSeek-V4.1 Flas/h、Claude Opu/s、延误—/—）——折行库是较早的 2612.12163 版本，会切拉丁 / 数字 token。
3. R3：换入 2612.11116 的 posterlib.py（不切 token）后重排；同时改 4 处措辞（非几何）：通道规则面板补一句噪声带（单模型 207 题标准误约 ±3.5 点、61 题约 ±6.4 点、7 模型均值约 ±2.4 点，标"本席"）；"何时问"面板里本席转述去掉引号、不冒充原文；阶梯面板标题定为"缺口在哪一级：四级信息阶梯（§4.5）"；读法卡标明"本席读法"。重渲通过，203 个 token 完整。
4. 数字表首检（number_audit + A 节定位 + Table 2 逐格脚本）0 错误；顺带在元信息条与主表副标题各补一句"缓存内每题 / 每格只有一次运行" → R4：通过。
5. R5（终版）：按“论文标题照原文不缩写”，在 eyebrow 下补一行论文原题 Shell or Screen? Benchmarking Personal Assistant Agents on a Computer in Use；画布按内容底 + 36 重定为 3478；对终版跑一次 render_poster.py（留档）并以 harness 同设置重渲 → 通过（读数见上；token 212 个完整，number_audit 131 / 125 / 6 不变）。

遗留观察：无。视觉 QA 待有图像能力的席位复核（pending_visual_qa）。
