# QA 记录 — 2612.07560 CORA（独立修复 agent）

**结论：程序化实检通过（pending_visual_qa）。** 本期执行模型 glm-5.4[1m] 无图像输入，未"看图"；以下为对最终渲染结果的程序化实检。重做 0、fail 0。

## 版式
- "车间工单"：冷灰底 + 白卡 + 安全橙 / 工单蓝 / 青 1500×2820 单页。骨架：选择 vs 生成对照示意 + Table 4b 覆盖率两条 → Locate / Generate / Anticipate 三工位横排 + 在线部署条 → 快照分叉配对续跑示意 + 账本说明 → Table 3 四组同预算条（每组自带起点轴，差值看标签）→ Table 5 站点消融表 + Locate / 教师 / 效应匹配注 → 边界卡。与近三期（025 暖纸双尺、墨青轨道、米白评分卡；024 炭黑琥珀）及本期另两张（灰绿审计记录纸、暗夜余晖）骨架与配色均不同。

## 渲染
- google-chrome headless（playwright，/usr/bin/google-chrome），viewport 1500×1000、device_scale_factor 1、full_page 截图 → poster.png 1500×2820；page.pdf 同尺寸 → 单页（pdfinfo Pages 1，1125.12×2115.12 pt）。
- 先用本仓 reel/render_poster.py 渲染一次（PNG / PDF 产出、pdfPages 1、contentBottom 2775 ≤ 2820；其 overflow / fontOK 两项对非 1500px 内容 / 系统字体不适用，读数存 assets/render-check.render_poster.json 仅本地），再用本地 harness 以同一设置重渲并做全套检查；终版 PNG / PDF 来自后一次。
- 字体：本机 Noto Sans CJK SC（系统字体，无 @font-face、无外部字体）；pdffonts 为 NotoSansCJKsc-Bold / NotoSansCJKsc-Regular，另有 NotoSans-Regular 作系统回退（上标 ⁰ ¹ ² 等）；渲染期间远程请求 0。
- PDF 文本层：pdftotext 可抽出中文（5,978 字符），eyebrow 与标题行文本正确。

## 程序化实检（终版）
QA 脚本：姊妹仓 /home/lingxufeng/Embodied-Harness-Daily/reel/{qa-geo.js, qa-extra.js, qa-blank.py}（vw/vh 按 1500×2820 替换后注入；本仓无同名脚本，未复制入库），加本地补充（SVG 文字两两重叠 / 越出 svg / 半进半出实心矩形 / 形状越出 svg / 越出所在面板 / HTML 文字块两两重叠 / 元素越出 body 内容盒 / 非页脚元素是否压到页脚 / PNG 四边像素边距 / PDF 栅格空带），另加文字—底色对比度抽样（239 项 0 低对比）与生成期字宽估计（终版 0 条超宽警告）。
- qa-geo：overW = 0、overH = 0；wide = []；6 个 [data-qa] 块（premise 632–962 / triage 978–1274 / rollouts 1290–1632 / matched 1648–2062 / ablate 2078–2424 / bounds 2440–2728）边界均在画布内，contentBottom 2775 ≤ 2820，非页脚元素底 = 页脚顶 2744。
- qa-extra：clipped = []；overlaps = []；fonts Noto Serif / Sans CJK SC 均可用。
- 本地补充：5 个 SVG 共 207 个 <text>，两两无重叠、无越出 svg、无半进半出实心矩形；形状越出 svg = []；越出所在面板 = []；HTML 文字块两两重叠 = []；越出 body 内容盒 = []。
- qa-blank（1500×2820 PNG）：content_bottom 2774（98.4%），无 ≥60px 空带。
- PDF 栅格复检：pdftoppm 40dpi → 626×1176，content_bottom 1154（98.1%），无 ≥60px 空带。
- PNG 四边像素边距（相对 body 背景色）：左 56 / 右 56 / 上 55 / 下 45。

## 生产期迭代（判终版前的画布预检调整，如实记录，不计重做）
1. R1（body 3200）：几何干净（0 相交、0 越界），但内容只到 2429，底部空带 771px，内容偏薄。
2. R2：增加"前提"面板（选择 vs 生成示意 + Table 4b 42.1% → 50.6% 两条），body 2800 → 底部边距仅 25px。
3. R3（终版）：body 2820，边距 45px；重渲几何干净，BAD = []；对比度抽样 0 低对比。

## 数字核对
画报全部数值与 research/fulltext/2612.07560.txt 及 SOURCE.md 映射一致；"vs Editor / vs Exec / editor 占比 / Generate 份额"为本席按 Table 3 / Table 5 复算并在画报标明；未引用未缓存材料（§2、Fig. 5 数值只以"未缓存"提及）。边界卡带齐 L2 保留意见与 C-028-2 更正后的四设置口径。

遗留观察：无。视觉 QA 待有图像能力的席位复核（pending_visual_qa）。
