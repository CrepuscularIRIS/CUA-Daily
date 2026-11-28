# QA 记录 — 2611.23860 MobileWeave

**结论：程序化实检通过（pending_visual_qa）。** 本期执行模型 glm-5.4[1m] 无图像输入，未"看图"；以下为对最终渲染结果的程序化实检。重做 0、fail 0。

## 版式
- 麻布米黄"经纬织线"风：1600×3070 单页；管线图（应用实现 → 能力图 → 程序 DAG → 原生执行验证 → 同源任务）+ 组合程序示意（值边 / 对象边双线色）+ 主结果表与 Table 1 对照 + 任务构造消融 + 组合缺口阶梯（9.2 → 40.8 → 60.1）+ 子目标级失败类型条 + 恢复 / 迁移双栏 + 边界卡。与近三期及本期另两张不同源。

## 渲染
- google-chrome headless（playwright），viewport 1600×1000、device_scale_factor 1、full_page → poster.png 1600×3070；page.pdf 同尺寸 → 单页（pdfinfo Pages 1，1200×2303 pt）。
- 字体：本地 Noto Sans CJK SC 子集 woff2（assets/fonts/，未入库）；pdffonts 仅 NotoSansCJKsc-Regular/Bold；远程请求 0。

## 程序化实检（终版）
QA 脚本：/home/lingxufeng/Embodied-Harness-Daily/reel/{qa-geo.js, qa-extra.js, qa-blank.py}（vw/vh 替换为 1600×3070）。
- qa-geo：bodySW/SH = docSW/SH = 1600/3070，overW = 0、overH = 0，wide = []；7 个 [data-qa] 块（pipeline / main / construction / gap / recovery / transfer / bounds）均在画布内，contentBottom 3028 ≤ 3070。
- qa-extra：clipped = []、overlaps = []、fonts 均可用、PosterCN 两面 loaded。
- 本地补充：SVG <text> 无两两重叠、无越界（终版 []）。
- qa-blank（1600×3070 PNG）：content_bottom = 3026（98.6%），无 ≥60px 空带。
- PDF 栅格复检（pdftoppm 40dpi）：667×1280，content_bottom 98.4%，无空带。

## 生产期迭代（判终版前，如实记录）
1. 预检 R1（画布 1600×2600）：内容超画布（contentBottom 3122）；SVG 文字重叠 2 处、越界 7 处（管线首框文字宽于框、阶梯图坐标超出 svg 右界、右侧注释过长）；qa-blank 报两条空带（792–905、2269–2359，均为 SVG 内部留白）→ 重排三个 SVG 的框宽 / 坐标 / 注释，SVG 高度收紧，画布改 3100。
2. R2：底部 73px 空带 → 画布改 3070。
3. R3：干净。随后补全字体子集（s₀→s0）并修正边界措辞（2,198 → 可定位表述）→ R4 终版：bad = []。

## 数字核对
画报全部数值与 research/fulltext/2611.23860.txt 及 SOURCE.md 映射一致；Table 2 在缓存中为扁平化文本、分组列不可靠，分组数字按 §4.3 正文引用。边界卡带齐：MobileGym 为 Task OOD、检查器假阳/假阴未量化、教师≠策略、缺口分组仅 42 任务、AndroidWorld 仍低于同规模模型、未复现。

遗留观察：无。视觉 QA 待有图像能力的席位复核（pending_visual_qa）。
