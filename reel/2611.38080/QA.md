# QA 记录 — 2611.38080 Visual Authority Drift

**结论：程序化实检通过（pending_visual_qa）。** 本期执行模型 glm-5.4[1m] 无图像输入，未"看图"；以下为对最终渲染结果的程序化实检。重做 0、fail 0。

## 版式
- 暖纸 + 深青（TSR）/ 朱红（LPR）/ 赭金"权限双尺"：1600×3094 单页；匹配接口示意（中性 vs Broad–Dual-Cue 两张权限对话框）+ 四机制芯片 + 三指标条 → 11 条件 × 3 模型 TSR/LPR 哑铃小多图 → Broad–Dual-Cue 与 Friction 下 5 种防御 × 3 模型 LPTSR 条组 → MAV 四步流 + Table 7 消融阶梯 + Table 6 成本 → 双权限 Table 9/10 摘录表 + 读法 → 边界卡。与近三期四张（冷灰蓝工程蓝图、象牙白酒红深井双路、浅薄荷石油绿观测级联、炭黑琥珀拆账台）骨架与配色均不同；暖纸底色与 018/019 的浅纸色账本相近，但骨架（哑铃小多图 + 对话框示意）不同。

## 渲染
- google-chrome headless（playwright，/usr/bin/google-chrome），viewport 1600×1000、device_scale_factor 1、full_page 截图 → poster.png 1600×3094；page.pdf 同尺寸 → 单页（pdfinfo Pages 1，1200×2321.04 pt）。
- 字体：本机 Noto Sans CJK SC（系统字体，无 @font-face、无外部字体）；pdffonts 为 NotoSansCJKsc-Bold / NotoSansCJKsc-Regular；渲染期间远程请求 0。
- PDF 文本层：pdftotext 可抽出中文（6,468 字符），eyebrow 与标题行文本正确。
- assets/render-check.json 记录全部读数（仅本地）。

## 程序化实检（终版）
QA 脚本：姊妹仓 /home/lingxufeng/Embodied-Harness-Daily/reel/{qa-geo.js, qa-extra.js, qa-blank.py}（qa-geo.js 的 vw/vh 常量按本画布 1600×3094 替换后注入；本仓无同名脚本，未复制入库，同 selection-021/022/024），加本地补充（SVG 文字两两重叠 / 越出 svg / 文字半进半出实心矩形 / 形状越出 svg / 越出所在面板 / HTML 文字块两两重叠 / 元素越出 body 内容盒 / 非页脚元素是否压到页脚 / PNG 四边像素边距）。
- qa-geo：overW = 0、overH = 0；wide = []；6 个 [data-qa] 块（mech 497–887 / dumbbell 903–1351 / defense 1367–1831 / mav 1847–2237 / dual 2253–2622 / bounds 2638–3010）边界均在画布内，contentBottom 3057 ≤ 3094，非页脚元素底 3026 = 页脚顶。
- qa-extra：clipped = []；overlaps = []；fonts Noto Serif / Sans CJK SC 均可用。
- 本地补充：4 个 SVG 共 214 个 <text>，两两无重叠、无越出 svg、无半进半出实心矩形；形状越出 svg = []；越出所在面板 = []；HTML 文字块两两重叠 = []；越出 body 内容盒（右界 1544）= []。
- qa-blank（1600×3094 PNG）：content_bottom 3056（98.8%），无 ≥60px 空带。
- PDF 栅格复检：pdftoppm 40dpi → 667×1290，content_bottom 1272（98.6%），无 ≥60px 空带。
- PNG 四边像素边距（相对 body 背景色）：左 56 / 右 56 / 上 55 / 下 37。

## 生产期迭代（判终版前的画布预检调整，如实记录，不计重做）
1. R1（body 3400）：defense 面板脚注与刻度标签同高相撞、mav 面板阶梯注记越出 svg 右缘 45px、dumbbell 脚注半进半出栏底矩形、Step 1 文字越出 168 宽框、底部空带 429px。
2. R2：defense 刻度标签半进半出块矩形 → 块矩形加高；mav 阶梯 scale 3.9→3.2、Step 框 168→174 并缩短文案；dumbbell 栏矩形 340 高、脚注下移；body 收口 3060。
3. R3：defense 块内注记改为块外 → 画布 3070；随后发现 harness 的 footerGap 量的是页脚自身高度（误报）→ 改为"非页脚元素底 − 页脚顶"。
4. R4（终版）：事实精确化 2 处（单权限分母口径；Broad 三条件 LPR 范围）后重渲，body 3094（底边距 37px），几何仍干净，bad = []。

## 数字核对
画报全部数值与 research/fulltext/2611.38080.txt 及 SOURCE.md 映射一致；双权限 11 条件均值与 Table 7 三处差值为本席复算并在画报上标明；未引用未缓存材料（§2、§7.2 末段、§8、补充材料）。边界卡带齐 L2 保留意见与本席补充（GPT6-Luna 双权限 MAV 失效）。

遗留观察：无。视觉 QA 待有图像能力的席位复核（pending_visual_qa）。
