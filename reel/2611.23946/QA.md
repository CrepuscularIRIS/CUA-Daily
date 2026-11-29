# QA 记录 — 2611.23946 How Complete Must an Environment Be

**结论：程序化实检通过（pending_visual_qa）。** 本期执行模型 glm-5.4[1m] 无图像输入，未"看图"；以下为对最终渲染结果的程序化实检。重做 0、fail 0。

## 版式
- 冷灰蓝"工程蓝图纸"风：1700×2460 单页宽幅；POMDP 构建者蓝图条 + 三维度裁法三栏（奖励/数据/特征，各带对应实践与结果）+ Table 1–3 合并账本（内嵌条、红/绿标行）+ 机制双栏（优势反转组 / Fig. 2 分组）+ 响应曝光与 episode 平衡条 + 边界卡。与近三期（019 暖沙账本 / 冷灰蓝合规检核单 / 深墨绿双世界；020 深紫夜色执行舱 / 浅纸色验证馆；021 深蓝灰道闸 / 淡紫灰坐标纸 / 麻布经纬）不同源；与本期另两张（象牙白 + 酒红的"深井双路"、浅薄荷 + 石油绿的"观测级联"）版式不同。

## 渲染
- google-chrome headless（playwright 1.62），viewport 1700×1000、device_scale_factor 1、full_page 截图 → poster.png 1700×2460；page.pdf 同尺寸 → 单页（pdfinfo Pages 1，1275.12×1844.88 pt）。
- 字体：本机 Noto Sans CJK SC（系统字体，无 @font-face、无外部字体）；pdffonts 仅 NotoSansCJKsc-Bold / NotoSansCJKsc-Regular，无回退字体；渲染期间远程请求 0。
- PDF 文本层：pdftotext 可抽出中文（4,059 字符），标题行与 eyebrow 文本正确。
- assets/render-check.json 记录全部读数（assets/ 受 .gitignore 忽略，仅本地）。

## 程序化实检（终版）
QA 脚本为姊妹仓既有脚本 /home/lingxufeng/Embodied-Harness-Daily/reel/{qa-geo.js, qa-extra.js, qa-blank.py}（qa-geo.js 的 vw/vh 常量按本画布 1700×2460 替换后注入；本仓无同名脚本，未复制入库），加本地补充检查（SVG 文字两两重叠 / 越出 svg / 越出所在矩形）。
- qa-geo：bodySW/SH = 1700/2460，docSW/SH = 1700/2460，overW = 0、overH = 0；wide = []；6 个 [data-qa] 块（design 386–888 / results 904–1372 / adv 1388–1768 / partition 1388–1768 / weight 1784–2094 / bounds 2110–2375）边界均在画布内，contentBottom 2423 ≤ 2460。
- qa-extra：clipped = []；overlaps = []（adv 与 partition 为左右双栏，x 范围不交）；fonts Noto Serif / Sans CJK SC 均可用。
- 本地补充：4 个 SVG 共 81 个 <text>，两两无重叠、无越出 svg、无越出所在矩形（终版均 []）。
- qa-blank（1700×2460 PNG）：content_bottom 2422（98.5%），无 ≥60px 空带。
- PDF 栅格复检：pdftoppm 40dpi → 709×1025，content_bottom 1007（98.2%），无 ≥60px 空带。

## 生产期迭代（判终版前的产出调整，如实记录，不计重做）
1. R1（画布 1700×2750）：contentBottom 2393，底部空带 357px → 画布改 2460；顶部蓝图条的长说明文字与三个框重叠（ox 110/142/111）→ 说明文字下移为独立两行、三栏整体下移 36px。
2. R2：字形检查发现 ∝ / ⌈⌉ / ℓ / ₀ 不在 Noto Sans CJK SC 内（PDF 回退到 NotoSans-Regular / NotoSansMath-Regular）→ 改写为"正比于""向上取整"L_it / s_0。
3. R3：全部读数干净。补加"文字越出所在矩形"检查后 R4 仍干净。
4. 事实修正一处（"GRPO 式"→"组内归一"，见 SOURCE.md）后重渲 → 终版 R5：bad = []。

## 数字核对
画报全部数值与 research/fulltext/2611.23946.txt 及 SOURCE.md 映射一致；§2、§5.1 后半、§5.2、§6 与附录未缓存，未引用其数值（平衡实验与 Lite 仅按摘要/引言/结论定性陈述并在画报注明）。边界卡带齐 L2 指出的限定：单模型单模拟器、V_x 自身错误率未报、只裁奖励集合不裁 T、F0 未见模板为负、Lite 数字仅见摘要。

遗留观察：无。视觉 QA 待有图像能力的席位复核（pending_visual_qa）。
