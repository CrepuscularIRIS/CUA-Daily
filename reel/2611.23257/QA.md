# QA 记录 — 2611.23257 StatePortal

**结论：程序化实检通过（pending_visual_qa）。** 本期执行模型 glm-5.4[1m] 无图像输入，未"看图"；以下为对最终渲染结果的程序化实检。重做 0、fail 0。

## 版式
- 象牙白 + 酒红"深井双路"风：1700×2975 单页纵幅；到达 Start 的两条路（像素前缀阶梯 vs 检查点直落）+ 检查点来源侧栏 + Start 之后三接口配置条 + 合取 ∧ 门电路 + Table 2 全表（按模型分组、E2E 内嵌条）+ 复用 / 真实缺陷双栏 + 边界卡。与近三期及本期另两张（冷灰蓝工程蓝图、浅薄荷观测级联）版式不同。

## 渲染
- google-chrome headless（playwright 1.62），viewport 1700×1000、device_scale_factor 1、full_page 截图 → poster.png 1700×2975；page.pdf 同尺寸 → 单页（pdfinfo Pages 1，1275.12×2232 pt）。
- 字体：本机 Noto Sans CJK SC（系统字体，无 @font-face、无外部字体）；pdffonts 仅 NotoSansCJKsc-Bold / NotoSansCJKsc-Regular；渲染期间远程请求 0。
- PDF 文本层：pdftotext 可抽出中文（4,822 字符），标题行与 eyebrow 文本正确。
- assets/render-check.json 记录全部读数（仅本地）。

## 程序化实检（终版）
QA 脚本同 2611.23946/QA.md（姊妹仓 qa-geo.js / qa-extra.js / qa-blank.py + 本地 SVG 文字与矩形检查），vw/vh 按本画布 1700×2975 替换。
- qa-geo：bodySW/SH = 1700/2975，docSW/SH = 1700/2975，overW = 0、overH = 0；wide = []；6 个 [data-qa] 块（paths 422–986 / oracle 1002–1394 / results 1410–2291 / replay 2307–2584 / defect 2307–2584 / bounds 2600–2890）边界均在画布内，contentBottom 2938 ≤ 2975。
- qa-extra：clipped = []；overlaps = []（replay 与 defect 为左右双栏）；fonts Noto Serif / Sans CJK SC 均可用。
- 本地补充：2 个 SVG 共 55 个 <text>，两两无重叠、无越出 svg、无越出所在矩形（终版均 []）。
- qa-blank（1700×2975 PNG）：content_bottom 2937（98.7%），无 ≥60px 空带。
- PDF 栅格复检：pdftoppm 40dpi → 709×1240，content_bottom 1222（98.5%），无 ≥60px 空带。

## 生产期迭代（判终版前的产出调整，如实记录，不计重做）
1. R1（画布 1600×2900，SVG 按 1534 宽绘制）：SVG 越出面板右侧 13px（scrollWidth 1613）、contentBottom 2948 > 2900；合取校准框内 3 行文字越出框/越出 svg；"播种后 Start" 行宽出矩形 15px；onboarding 行宽出 10px → 画布改 1700 宽、SVG 0 加高 14px、SVG 1 重排为 282 高（右框 9 行）、三处长句缩短。
2. R2：全部几何读数干净；字形检查发现 ĉ / ẑ 回退到 NotoSans-Regular，底部空带 102px → 改为 c / z，画布 3040 → 2975。
3. R3：bad = []，判终版。

## 数字核对
画报全部数值与 research/fulltext/2611.23257.txt 及 SOURCE.md 映射一致；§6 与附录 A/B 未缓存，未引用。边界卡带齐 L2 指出的限定：StatePortal 非 GUI agent、GUI agent 证据仅 0→10.4%（CI 宽）、Start 到达率 30–52%、视觉 oracle 单 judge 200 样本校准、61 任务多为游戏、真实缺陷 11 issue / 8 可比、onboarding 应用级成本。

遗留观察：无。视觉 QA 待有图像能力的席位复核（pending_visual_qa）。
