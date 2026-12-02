# QA 记录 — 2611.41659 Time to Ground（SS-E / H-GATE）

**结论：程序化实检通过（pending_visual_qa）。** 本期执行模型 glm-5.4[1m] 无图像输入，未"看图"；以下为对最终渲染结果的程序化实检。重做 0、fail 0。

## 版式
- 米白 + 墨黑 + 信号红 / 钟蓝"计时评分卡"：1600×2708 单页；H-GATE 时间尺 + 六个示例分 + SS-E 构成条与采集 / 标注 / 审查 / 人类时间四步 → 五基准人类 vs 表中最佳点图（Acc 空心圈 / H-GATE 红点 / 人类蓝点）→ 12 个配置 Acc-S→Acc 双层条 + 失败机制 / 等待干预侧栏 → thinking 三对哑铃 + 放大与预算注 + GPU 表 → 边界卡。与近三期四张（冷灰蓝工程蓝图、象牙白酒红深井双路、浅薄荷石油绿观测级联、炭黑琥珀拆账台）及本期 2611.38080（暖纸双尺）、2611.39728（墨青轨道）骨架与配色均不同。

## 渲染
- google-chrome headless（playwright，/usr/bin/google-chrome），viewport 1600×1000、device_scale_factor 1、full_page 截图 → poster.png 1600×2708；page.pdf 同尺寸 → 单页（pdfinfo Pages 1，1200×2031.12 pt）。
- 字体：本机 Noto Sans CJK SC（系统字体，无 @font-face、无外部字体）；pdffonts 为 NotoSansCJKsc-Bold / NotoSansCJKsc-Regular，另有 NotoSans-Regular 作系统回退（ᵢ、→、≤ 等符号）；渲染期间远程请求 0。
- PDF 文本层：pdftotext 可抽出中文（6,278 字符），eyebrow 与标题行文本正确。
- assets/render-check.json 记录全部读数（仅本地）。

## 程序化实检（终版）
QA 脚本：姊妹仓 /home/lingxufeng/Embodied-Harness-Daily/reel/{qa-geo.js, qa-extra.js, qa-blank.py}（qa-geo.js 的 vw/vh 常量按本画布 1600×2708 替换后注入；本仓无同名脚本，未复制入库），加本地补充（SVG 文字两两重叠 / 越出 svg / 文字半进半出实心矩形 / 形状越出 svg / 越出所在面板 / HTML 文字块两两重叠 / 元素越出 body 内容盒 / 非页脚元素是否压到页脚 / PNG 四边像素边距），另加文字—底色对比度抽样（每段文字 bbox 内最常见色 vs 文字色，WCAG 对比度 < 2.2 判低；184 项 0 低对比）。
- qa-geo：overW = 0、overH = 0；wide = []；5 个 [data-qa] 块（metric 609–1017 / cross 1033–1367 / gap 1383–1755 / compute 1771–2127 / bounds 2143–2624）边界均在画布内，contentBottom 2671 ≤ 2708，非页脚元素底 2640 = 页脚顶。
- qa-extra：clipped = []；overlaps = []；fonts Noto Serif / Sans CJK SC 均可用。
- 本地补充：4 个 SVG 共 163 个 <text>，两两无重叠、无越出 svg、无半进半出实心矩形；形状越出 svg = []；越出所在面板 = []；HTML 文字块两两重叠 = []；越出 body 内容盒（右界 1544）= []。
- qa-blank（1600×2708 PNG）：content_bottom 2670（98.6%），无 ≥60px 空带。
- PDF 栅格复检：pdftoppm 40dpi → 667×1129，content_bottom 1111（98.4%），无 ≥60px 空带。
- PNG 四边像素边距（相对 body 背景色）：左 56 / 右 56 / 上 55 / 下 37。

## 生产期迭代（判终版前的画布预检调整，如实记录，不计重做）
1. R1（body 3500）：metric 面板"专家参考 hᵢ"标签左越界、示例分行越出、构成条内长句压到右段、审查说明越出 svg 右缘 51px；cross 面板右注模型名越出右缘至 1655、"Acc 96.5" 与右注相撞；gap 面板末行标签与脚注相撞；compute 面板左图刻度尺按 100 → 850px 画进右块、与右表相撞；底部空带 851px。
2. R2：重写四个 SVG（示例分改两列六格、构成条只放数字、右注列留 252px、Acc > 80 时标签左置、左图 scale 3.4 且延迟 / Acc 另起行、脚注拆行）。
3. R3：gap 侧栏两行各越出 8–10px → 缩短；body 2708 收口。
4. R4（终版）：逐行复核 Table 2 后改正三处"最高模型"与一处 Table 3 GPU 归属（见 SOURCE.md 修正记录），重渲几何仍干净，bad = []；对比度抽样 0 低对比。

## 数字核对
画报全部数值与 research/fulltext/2611.41659.txt 及 SOURCE.md 映射一致；示例分、各差值与反超 / 落后点数为本席复算并在画报上标明；未引用未缓存材料（§2、§4.4–4.5、附录 A–L）。边界卡带齐 L2 保留意见与 C-025-1 勘误。

遗留观察：无。视觉 QA 待有图像能力的席位复核（pending_visual_qa）。
