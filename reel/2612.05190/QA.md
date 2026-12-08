# QA 记录 — 2612.05190 Afterglow（视觉证据持续性 VEP）

**结论：程序化实检通过（pending_visual_qa）。** 本期执行模型 glm-5.4[1m] 无图像输入，未"看图"；以下为对最终渲染结果的程序化实检。重做 0、fail 0。

## 版式
- "暗夜余晖"：深海军蓝底 + 深蓝卡 + 余晖橙 / 冷青 / 金 1700×2900 单页。骨架：两张现有信号卡（AUROC 区间条 + 失效原因）→ 注意力抑制示意 + 三条公式 + 一次前向卡 → 证据持续性曲线（示意）+ 五枚流程芯片 → 15 设置表（Afterglow / TPR / FPR / 最强基线 / 增益条）+ 骨干迁移 + 模块消融条 → 自适应攻击三组 ASR / AUROC 格 → 边界卡。与近三期（025 暖纸双尺、墨青轨道、米白评分卡；024 炭黑琥珀拆账台）及本期另两张（灰绿审计记录纸、车间工单）骨架与配色均不同（本期唯一深色画报）。

## 渲染
- google-chrome headless（playwright，/usr/bin/google-chrome），viewport 1700×1000、device_scale_factor 1、full_page 截图 → poster.png 1700×2900；page.pdf 同尺寸 → 单页（pdfinfo Pages 1，1275.12×2175.12 pt）。
- 先用本仓 reel/render_poster.py 渲染一次（PNG / PDF 产出、pdfPages 1、contentBottom 2841 ≤ 2900；其 overflow / fontOK 两项对非 1500px 内容 / 系统字体不适用，读数存 assets/render-check.render_poster.json 仅本地），再用本地 harness 以同一设置重渲并做全套检查；终版 PNG / PDF 来自后一次。
- 字体：本机 Noto Sans CJK SC（系统字体，无 @font-face、无外部字体）；pdffonts 仅 NotoSansCJKsc-Bold / NotoSansCJKsc-Regular（初版出现 NotoSansMath 与 WenQuanYiZenHei 系统回退，见迭代记录，终版已消除）；渲染期间远程请求 0。
- PDF 文本层：pdftotext 可抽出中文（6,368 字符），eyebrow 与标题行文本正确。

## 程序化实检（终版）
QA 脚本：姊妹仓 /home/lingxufeng/Embodied-Harness-Daily/reel/{qa-geo.js, qa-extra.js, qa-blank.py}（vw/vh 按 1700×2900 替换后注入；本仓无同名脚本，未复制入库），加本地补充（SVG 文字两两重叠 / 越出 svg / 半进半出实心矩形 / 形状越出 svg / 越出所在面板 / HTML 文字块两两重叠 / 元素越出 body 内容盒 / 非页脚元素是否压到页脚 / PNG 四边像素边距 / PDF 栅格空带），另加文字—底色对比度抽样（261 项 0 低对比）、生成期字宽估计（终版 0 条超宽警告）与 CDP CSS.getPlatformFontsForNode 逐文字节点字体核查（非 Noto 字体使用 0）。
- qa-geo：overW = 0、overH = 0；wide = []；5 个 [data-qa] 块（fail 578–994 / vep 1010–1526 / grid 1542–2156 / adaptive 2172–2516 / bounds 2532–2794）边界均在画布内，contentBottom 2841 ≤ 2900，非页脚元素底 = 页脚顶 2810。
- qa-extra：clipped = []；overlaps = []；fonts Noto Serif / Sans CJK SC 均可用。
- 本地补充：4 个 SVG 共 234 个 <text>，两两无重叠、无越出 svg、无半进半出实心矩形；形状越出 svg = []；越出所在面板 = []；HTML 文字块两两重叠 = []；越出 body 内容盒 = []。
- qa-blank（1700×2900 PNG）：content_bottom 2840（97.9%），无 ≥60px 空带。
- PDF 栅格复检：pdftoppm 40dpi → 709×1209，content_bottom 1207（99.8%），无 ≥60px 空带。
- PNG 四边像素边距（相对 body 背景色）：左 56 / 右 56 / 上 55 / 下 59。

## 生产期迭代（判终版前的画布预检调整，如实记录，不计重做）
1. R1（body 3400）：1 行超宽（一致性卡说明行超 45px）；4 处 SVG 文字两两相交（曲线标题 vs 纵轴标签、曲线说明两行 vs 流程标题、骨干表头 vs 首行数值）；1 个形状越出 svg（一次前向卡片底 412 > 408）；pdffonts 含 NotoSansMath 与 WenQuanYiZenHei 回退（𝒱、∼、‖、组合变音符 π̂ / π̄、下标 ₀ / ₁）；底部空带 611px。
2. R2：说明行折行、纵轴标签移入图内右上、流程下移、骨干表头改单行；去掉 𝒱 / ∼ / ‖ / 组合变音符；body 3000 → WenQuanYiZenHei 回退仍在（fontTools 核对 Noto Sans CJK SC cmap：缺 U+2080 / U+2081 下标）；底部空带 159px。
3. R3：下标 π₀ / π₁ 改写为 π_0 / π_1；body 2900。重渲几何干净，BAD = []；pdffonts 仅 NotoSansCJKsc；对比度抽样 0 低对比。
4. R4（终版）：逐行通读 PDF 文本层发现一致性卡说明行里未转义的 <point> 被当作标签吞掉（渲染成"CLICK ）"），改为实体转义；三张画报的 SVG 文本节点另做一次"标签样片段"扫描（0 处）；重渲几何干净（contentBottom 2841），BAD = []。

## 数字核对
画报全部数值与 research/fulltext/2612.05190.txt 及 SOURCE.md 映射一致；"相对最强基线的增益"为本席按 Table 1 逐设置复算并在画报标明（与 C-028-1 同口径）；证据持续性曲线按 §5.3 文字描述绘制并在图上标"示意、非原图数据"；未引用未缓存材料（§2、附录只以"未缓存"提及）。边界卡带齐 L2 保留意见。

遗留观察：无。视觉 QA 待有图像能力的席位复核（pending_visual_qa）。
