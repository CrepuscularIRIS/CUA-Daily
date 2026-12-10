# QA 记录 — 2612.11116 ClickWise（可操作性：看得见 ≠ 点得动）

**结论：程序化实检通过（pending_visual_qa）。** 本期执行模型 glm-5.4[1m] 无图像输入，未"看图"；以下为对最终渲染结果的程序化实检与逐项对原文。**重做 0、fail 0。**

## 首检项

1. **数字表逐项对原文**（制图后、判终版前，按 SOURCE.md 数字表）：
   - 自动对账：`assets/number_audit.py` 把 PDF 文本层里的数字逐个到 research/fulltext/2612.11116.txt 定位。终版 134 个不同取值：132 个原文可定位；定位不到的 2 个 = SOURCE.md B 节的派生数 +32.7（48.0 − 15.3）与 +6.2（54.2 − 48.0），脚本重算一致。另用脚本把 SOURCE.md A 节列出的全部数值到缓存做字符串定位，缺失 0。
   - 口径核对：点击准确率只算 Actionable；拒答率分 Missing / Blocked / Disabled；Avg. = 三项拒答率均值；Overall = Avg. 与点击准确率的均值（§3.4）。Table 2 的"Non-actionable target click"是点到被挡 / 被禁用目标的比例，与拒答率分列；Table 3 行内小字是相对 vanilla 的差。画报上"GUI 专用组 15.3% → 54.2%"取 Table 3 的 Avg. 列（Ground-then-Reground → Ground-then-Judge），"90.4 → 86.0（−4.4）/ 83.0 → 79.7（−3.3）"是 Click 列、相对 vanilla——即 C-029-1 更正后的口径。翻译按原文：refusal 译"拒答"、click accuracy 译"点击准确率"、dispatch 未出现；"blocked"译"被挡住"、"disabled"译"被禁用"，未混用。
   - 结果：数字项 0 错误。逐句核对定性陈述时改了 4 处措辞（见迭代记录 R3、R6），均为收窄或补注，不涉及数字。
   - 画报未使用缓存里不可辨的单元格（Table 2 抽取文本中 InternVL3.5-8B 的 Avg.）与任何缓存外数字。
2. **DOM 溢出 / 交叠**：qa-geo overW = 0、overH = 0、wide = []；qa-extra clipped = []、overlaps = []；元素越出 body 内容盒 = []；HTML 文字块两两重叠 = []；非页脚元素未压页脚（边界卡底 3436 < 页脚顶 3452）。
3. **文字裁切**：qa-extra clipped = []；SVG 文字无越出所在 svg、无越出所在面板；pdftotext 抽出的文本无断词（本地折行函数按空格或汉字断行，不切拉丁词）。
4. **像素边距与空白带**：PNG 四边相对底色 #f6f2f5 的边距 左 56 / 右 56 / 上 54 / 下 37；PNG content_bottom 3482（画布高的 98.9%），无 ≥60px 空带；PDF 栅格（pdftoppm 40dpi，650×1467）content_bottom 1449（98.8%），无空带。
5. **PDF 文本层**：单页 1170×2640 pt；pdftotext 可抽出 6,018 字符（中文 2,015）；pdffonts 仅 NotoSansCJKsc-Bold / NotoSansCJKsc-Regular（均嵌入、带 Unicode 映射）；eyebrow 与标题行文本正确。
6. **图内示意元素的几何相交**：6 个 SVG 共 247 个 <text>，两两无重叠、无越出 svg、无半进半出实心矩形；形状越出 svg = []。四张票根里的窗口、目标行、模态对话框、点击标记、三枚条件灯与文字均不交叠（对话框压住列表是刻意的遮挡关系，其上文字均在对话框框内）。
7. **字体**：系统字体 Noto Sans CJK SC（无 @font-face、无外部字体）；CDP 逐节点统计只出现 Noto Sans CJK SC（5,688 字形）；fontTools 查 cmap 缺字 0（含 ∧ ¬ √ × ≤ → ○ ●）；文字—底色对比度抽样 262 项、0 低对比。
8. **联网**：渲染期间远程请求 0。

## 版式
- "四联检票票根"：淡藕白底 #f6f2f5，白卡；四张票根各带彩色票头（可操作 = 孔雀青、目标缺失 = 石板蓝、被挡住 = 玫红、被禁用 = 深琥珀）、打孔虚线与三枚条件灯；玫红 / 深琥珀 / 石板蓝在全篇固定表示 Blocked / Disabled / Missing，孔雀青表示点击准确率。1560×3520 单页。
- 骨架：问题 / 做法两段 + 元信息条 → 四张票根（式 1 四个 split 的示意屏幕 + 应点击 / 应拒答 + V / R / E 灯）→ Table 2 三组四色条 + 单模型小表 → 反馈三轮（空心点第 1 轮 → 实心点第 3 轮）→ 问法拆解阶梯（6 根柱，第 4→5→6 根标出"只换输出格式""再加审阅者提示"）+ 右侧四张卡 → Ground-then-Judge 后 Blocked / Disabled 区间条 + 恢复统计 → 外部基准与两个已有方法的三栏对照 → 边界卡 6 条 → 页脚。
- 与近三期不雷同：026 / 027 零发布；028 为灰绿审计记录纸、冷灰车间工单、暗夜余晖深色；本期另一张（12163）是浅麦黄黑黄警示带分镜板——票根骨架与藕白底均未出现过。

## 渲染
- google-chrome headless（playwright，/usr/bin/google-chrome），viewport 1560×1000、device_scale_factor 1、full_page 截图 → poster.png 1560×3520；page.pdf 同宽 → 单页 1170×2640 pt。
- 先跑本仓 reel/render_poster.py（未跟踪，只运行未改）：PNG / PDF 产出、pdfPages 1、contentBottom 3483 ≤ 3520；其 overflow（按 1500px 视口量 1560px 画布，全宽元素一律被标）与 fontOK（按 document.fonts 判，系统字体恒为空）两项对本画布不适用，读数原样存 assets/render-check.render_poster.json（仅本地）。再用本地 harness 以同一浏览器、同一设置重渲并做全套检查；**终版 PNG / PDF 来自后一次**。
- QA 脚本：姊妹仓 /home/lingxufeng/Embodied-Harness-Daily/reel/{qa-geo.js, qa-extra.js, qa-blank.py}（vw/vh 按 1560×3520 替换后注入；本仓无同名脚本，未复制入库），加本地补充（SVG 文字两两重叠 / 越出 svg / 半进半出实心矩形 / 形状越出 svg / 越出所在面板 / HTML 文字块两两重叠 / 元素越出 body 内容盒 / 非页脚元素是否压页脚 / PNG 四边像素边距 / PDF 栅格空带 / 对比度抽样 / CDP 逐节点字体 / cmap 缺字）。生成期另有保守字宽估计（终版 0 条超宽警告）。

## 程序化实检（终版）
- qa-geo：overW = 0、overH = 0；wide = []；7 个 [data-qa] 块（tickets 459–901 / t2 917–1353 / feedback 1369–1687 / chain 1703–2259 / disabled 2275–2669 / external 2685–3058 / bounds 3074–3436；左右 56–1504）边界均在画布内，contentBottom 3483 ≤ 3520，非页脚元素底 = 3436，页脚顶 = 3452。
- qa-extra：clipped = []；overlaps = []；fonts Noto Serif / Sans CJK SC 均可用。
- 本地补充：6 个 SVG 共 247 个 <text>，两两无重叠、无越出 svg、无半进半出实心矩形；形状越出 svg = []；越出所在面板 = []；HTML 文字块两两重叠 = []；越出 body 内容盒 = []。
- qa-blank（1560×3520 PNG）：content_bottom 3482（98.9%），无 ≥60px 空带。
- PDF 栅格复检：pdftoppm 40dpi → 650×1467，content_bottom 1449（98.8%），无 ≥60px 空带。
- PNG 四边像素边距：左 56 / 右 56 / 上 54 / 下 37。
- 对比度抽样 262 项 0 低对比；逐节点字体仅 Noto Sans CJK SC；cmap 缺字 0；远程请求 0。
- 汇总：BAD 各项全部为空 / 0。

## 迭代记录（全量，如实；均不计重做）
1. R1（body 3300）：本地折行函数一处索引越界（工具缺陷，先修）；contentBottom 3406 > 3300、下边距 0；2 条超宽（玫红增量行右缘 946 > 880、外部面板副标题 451 > 440）；外部面板末行文字越出 svg；形状越出 svg 3 处（第 4 张票根右侧打孔圆 1404 > 1400、阶梯图左托线从 x = −6 起）。
2. R2（body 3540）：外部面板高度误取最短一栏 → 5 处文字越出 svg / 越出面板；画布过高致底部 166px 空带。
3. R3（body 3520）：几何全部通过。随后通读文本层逐句对原文，改 4 处措辞与版面（非几何）：阶梯面板标题"差在问法，不在能力"收窄为"同一模型'会判、不会拒'"；Disabled 面板标题"Blocked 基本解决"收窄为"开源模型在 Blocked 上拒答大幅上升"；反馈面板补 ○ / ● 图例；阶梯面板右栏补第 4 张卡（专有组）填满下方空区。
4. R4：图例与轴标签 1 处 SVG 文字相交 → 图例右移。
5. R5：通过。
6. 数字表首检（number_audit + 人工 A / B 表）0 错误；顺带把 Table 2 小表的圆点在注里说明一句 → R6：对终版跑一次 render_poster.py（留档）并以 harness 同设置重渲 → 通过（读数见上）。

遗留观察：无。视觉 QA 待有图像能力的席位复核（pending_visual_qa）。
