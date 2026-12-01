# QA 记录 — 2611.34466 EgoUseBench

**结论：程序化实检通过（pending_visual_qa）。** 本期执行模型 glm-5.4[1m] 无图像输入，未"看图"；以下为对最终渲染结果的程序化实检。重做 0、fail 0。

## 版式
- 炭黑 + 琥珀 / 灰绿 / 珊瑚"拆账台"风：1600×3772 单页；三设置机制图（含式 (1) 可接受集移动与三类更新芯片）+ 落差瀑布（CU→Offline→Online）+ 逐模型 7 行表 + 子类 Δ 发散条网格（9 子类 + 总体 × 6 模型 + 均值）+ 三条件小多图（Arrival / Retention / Cue）+ Figure 5 / Table 4 双注 + 失败分类三条 + 边界卡。与近三期六张（深蓝灰道闸三轨、淡紫灰坐标纸、麻布经纬管线、冷灰蓝工程蓝图、象牙白酒红深井双路、浅薄荷石油绿观测级联）骨架与配色均不同。

## 渲染
- google-chrome headless（playwright，/usr/bin/google-chrome），viewport 1600×1000、device_scale_factor 1、full_page 截图 → poster.png 1600×3772；page.pdf 同尺寸 → 单页（pdfinfo Pages 1，1200×2829.12 pt）。
- 字体：本机 Noto Sans CJK SC（系统字体，无 @font-face、无外部字体）；pdffonts 为 NotoSansCJKsc-Bold / NotoSansCJKsc-Regular，另有 NotoSansMath-Regular 与 NotoSans-Regular 作系统回退（数学符号 𝒢、⁻、⁺、⟶、⁽¹⁾）；渲染期间远程请求 0。
- PDF 文本层：pdftotext 可抽出中文（6,785 字符），eyebrow 与标题行文本正确。
- assets/render-check.json 记录全部读数（仅本地）。

## 程序化实检（终版 R5）
QA 脚本：姊妹仓 /home/lingxufeng/Embodied-Harness-Daily/reel/{qa-geo.js, qa-extra.js, qa-blank.py}（qa-geo.js 的 vw/vh 常量按本画布 1600×3772 替换后注入；本仓无同名脚本，未复制入库，同 selection-021/022），加本地补充（SVG 文字两两重叠 / 越出 svg / 越出所在面板 / 深色条内标签是否在实心矩形内 / 元素是否越出 body 内容盒 / PNG 四边像素边距）。
- qa-geo：bodySW/SH = 1600/3772，docSW/SH = 1600/3772，overW = 0、overH = 0；wide = []；7 个 [data-qa] 块（mech 528–1077 / waterfall 1093–1631 / models 1093–1631 / subtype 1647–2286 / cond 2302–2882 / failure 2898–3243 / bounds 3259–3693）边界均在画布内，contentBottom 3741 ≤ 3772。
- qa-extra：clipped = []；overlaps = []（waterfall 与 models 为左右双栏）；fonts Noto Serif / Sans CJK SC 均可用。
- 本地补充：5 个 SVG 共 222 个 <text>，两两无重叠、无越出 svg、无越出所在面板、越出 body 内容盒（右界 1544）= []；深色条内标签 5 个均在实心矩形内（终版均 []）。
- qa-blank（1600×3772 PNG）：content_bottom 3740（99.2%），无 ≥60px 空带。
- PDF 栅格复检：pdftoppm 40dpi → 667×1572，content_bottom 1557（99.0%），无 ≥60px 空带。
- PNG 四边像素边距（相对 body 背景色）：左 56 / 右 56 / 上 54 / 下 31。

## 生产期迭代（判终版前的产出调整，如实记录，不计重做）
1. R1：两个 1448 宽 SVG 被放进 716 宽半栏（横向溢出 124px、画布高 4389）、mech / failure 的 viewBox 高度不足、waterfall 摘要注越出、subtype 表头与模型名同高相撞、+41.7 / −25.0 标签相撞、pdffonts 解析取错列 → cond 改全宽三栏（模型名独立行、条满宽），Figure 5 / Table 4 注并入 cond 面板底部，failure 改全宽，各 viewBox 按内容加高，subtype 标签在宽条内置、窄条外置。
2. R2：剩 cond (c) 的 "30.0" 与面板底注重叠 → viewBox 加 32px；画布按 contentBottom 收口。
3. R3：几何读数全部干净。
4. R4：事实精确化 5 处（见 SOURCE.md 修正记录：Refresh–Replace"唯一一致变差"→"平均降幅最大"；Cued 不能断言为默认；9.2% 分母措辞；CI / Table S7 归属；Linking 归类）后重渲，几何仍干净。
5. R5：新增"元素越出 body 内容盒"与 PNG 四边像素边距检查，发现 grid2 的 1fr 列被表格 min-content 撑宽、右面板伸到 1598（右边距 1px）→ 表格字号 16.5→14.5、内边距收紧、grid 子项 min-width:0；画布 3800→3772 收口；四边 56/56/54/31。终版 bad = []。

## 数字核对
画报全部数值与 research/fulltext/2611.34466.txt 及 SOURCE.md 映射一致；六模型均值与各 Δ 为本席按表复算并在画报上标明；未引用附录数值（Table S7、Figure 6 图体等未缓存）。边界卡带齐 L2 保留意见：Clarify 为 oracle 回复（R02 fails）、每条件单次运行、子集过小、本地克隆站、gpt-6-luna 判失败、Execution Adaptation 无占比、与 GlassGround 的分工。

遗留观察：无。视觉 QA 待有图像能力的席位复核（pending_visual_qa）。
