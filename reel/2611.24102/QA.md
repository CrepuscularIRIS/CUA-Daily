# QA 记录 — 2611.24102 IDEA

**结论：程序化实检通过（pending_visual_qa）。** 本期执行模型 glm-5.4[1m] 无图像输入，未"看图"；以下为对最终渲染结果的程序化实检。重做 0、fail 0。

## 版式
- 淡紫灰"审计坐标纸"风（40px 网格底）：1800×3300 单页；一次审计的流程图（①门 → ②ICP / ③RCA → ④干净律残差 → ⑤任一侧报警）+ u–v 象限示意 + 五族触发器表 + Table 2 热力表（8 变体 × 5 族）+ 盲测 / FPR 双栏 + 开销与校准 + 边界卡。与近三期及本期另两张不同源。

## 渲染
- google-chrome headless（playwright），viewport 1800×1000、device_scale_factor 1、full_page → poster.png 1800×3300；page.pdf 同尺寸 → 单页（pdfinfo Pages 1）。
- 字体：本地 Noto Sans CJK SC 子集 woff2（assets/fonts/，未入库）；pdffonts 仅 NotoSansCJKsc-Regular/Bold（初稿曾有 NotoSans / WenQuanYi 回退，源于 ₀₁₂ 与 < > 不在子集，已改为数字并修正子集脚本的实体解码）；远程请求 0。

## 程序化实检（终版）
QA 脚本：/home/lingxufeng/Embodied-Harness-Daily/reel/{qa-geo.js, qa-extra.js, qa-blank.py}（vw/vh 替换为 1800×3300）。
- qa-geo：bodySW/SH = docSW/SH = 1800/3300，overW = 0、overH = 0，wide = []；8 个 [data-qa] 块（setup / signature / mechanism / results / blind / fpr / cost / bounds）均在画布内，contentBottom 3279 ≤ 3300。
- qa-extra：clipped = []、overlaps = []、fonts 均可用、PosterCN 两面 loaded。
- 本地补充：SVG <text> 无两两重叠、无越界（终版 []）。
- qa-blank（1800×3300 PNG）：content_bottom = 3278（99.3%），无 ≥60px 空带。
- PDF 栅格复检（pdftoppm 40dpi）：750×1376，content_bottom 98.4%，无空带。

## 生产期迭代（判终版前，如实记录）
1. 预检 R1（画布 1800×2500）：内容超画布（contentBottom 3280）；SVG 文字重叠 6 处、越界 1 处（流程图框内行距、象限图标签与右侧说明框相撞、示意图题注越出 svg 底）→ 重排 SVG 字距与说明框位置，画布改 3320。
2. R2：读数干净，但 cost 卡位于半宽网格、右半空 → 改为全宽。
3. R3：底部 65px 空带 → 画布改 3300。
4. R4：干净。随后补全字体子集（h₀→h0）并补全说明框被截断的末句（0.981 / 0.907）→ R5 终版：bad = []。

## 数字核对
画报全部数值与 research/fulltext/2611.24102.txt 及 SOURCE.md 映射一致；Table 1 的 13 基线逐族数值在缓存中截断，画报只引用正文给出的 PCA 残差均值 / 最差族与 Table 2 变体行。边界卡带齐：单 3B 骨干、统计量非盲选定且盲测两个受害者上均非最佳、FPR 边缘保证、白盒前提与 ~400 干净步、未测自适应攻击、未复现。

遗留观察：无。视觉 QA 待有图像能力的席位复核（pending_visual_qa）。
