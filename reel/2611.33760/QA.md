# QA 记录 — 2611.33760 GlassGround

**结论：程序化实检通过（pending_visual_qa）。** 本期执行模型 glm-5.4[1m] 无图像输入，未"看图"；以下为对最终渲染结果的程序化实检。重做 0、fail 0。

## 版式
- 浅薄荷 + 石油绿"观测级联"风：1600×2592 单页；配对构造四步流程 + 观测级联四段条（Clean / Resized / Warped / Physical，附像素来源 vs 呈现方式分解）+ 十模型 Clean–Physical 哑铃图 + 推理期补救双栏（ReGround / 矫正）+ PairDistill 五级阶梯表与迁移注 + 边界卡。与近三期及本期另两张（冷灰蓝工程蓝图、象牙白酒红深井双路）版式不同。

## 渲染
- google-chrome headless（playwright 1.62），viewport 1600×1000、device_scale_factor 1、full_page 截图 → poster.png 1600×2592；page.pdf 同尺寸 → 单页（pdfinfo Pages 1，1200×1944 pt）。
- 字体：本机 Noto Sans CJK SC（系统字体，无 @font-face、无外部字体）；pdffonts 仅 NotoSansCJKsc-Bold / NotoSansCJKsc-Regular；渲染期间远程请求 0。
- PDF 文本层：pdftotext 可抽出中文（3,831 字符），标题行与 eyebrow 文本正确。
- assets/render-check.json 记录全部读数（仅本地）。

## 程序化实检（终版）
QA 脚本同 2611.23946/QA.md，vw/vh 按本画布 1600×2592 替换。
- qa-geo：bodySW/SH = 1600/2592，docSW/SH = 1600/2592，overW = 0、overH = 0；wide = []；7 个 [data-qa] 块（pair 447–703 / cascade 719–1153 / models 1169–1675 / reground 1691–1932 / rectify 1691–1932 / distill 1948–2235 / bounds 2251–2516）边界均在画布内，contentBottom 2564 ≤ 2592。
- qa-extra：clipped = []；overlaps = []（reground 与 rectify 为左右双栏）；fonts Noto Serif / Sans CJK SC 均可用。
- 本地补充：3 个 SVG 共 69 个 <text>，两两无重叠、无越出 svg、无越出所在矩形（终版均 []）。
- qa-blank（1600×2592 PNG）：content_bottom 2563（98.9%），无 ≥60px 空带。
- PDF 栅格复检：pdftoppm 40dpi → 667×1080，content_bottom 1066（98.7%），无 ≥60px 空带。

## 生产期迭代（判终版前的产出调整，如实记录，不计重做）
1. R1（画布 1600×2760）：contentBottom 2520，底部空带 240px → 画布改 2592；哑铃图坐标轴标签（40、50）与底部说明文字重叠（ox 14 / oy 16）→ 轴标签上移、说明下移、SVG 加高；级联图 Warped 行越出背景矩形（"77.7" / "−7.7" 越界）→ 背景矩形加高、Physical 条下移；设备条件行宽出矩形 21px → 改为中文四种光照。
2. R2：全部几何读数干净。
3. 事实精确化一处（对齐增益口径，见 SOURCE.md）后重渲 → 终版 R3：bad = []。

## 数字核对
画报全部数值与 research/fulltext/2611.33760.txt 及 SOURCE.md 映射一致；补充材料表未缓存，未引用其数值（仅引用正文对 Supp. §9.4 / Tab. 9 的转述并在边界卡注明）。边界卡带齐 L2 指出的限定：单步静态 grounding / offline、仅智能手机屏、相机图像为静态全屏显示的拍摄、成像因素未分解、PairDistill 增益中 SFT 占大头、闭源模型为分层子集。

遗留观察：无。视觉 QA 待有图像能力的席位复核（pending_visual_qa）。
