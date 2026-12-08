# QA 记录 — 2612.07265 Confidently Wrong（grounding verifier 合理性偏差审计）

**结论：程序化实检通过（pending_visual_qa）。** 本期执行模型 glm-5.4[1m] 无图像输入，未"看图"；以下为对最终渲染结果的程序化实检。重做 0、fail 0。

## 版式
- 灰绿"审计记录纸"：浅灰绿底 + 白卡 + 深绿 / 砖红 / 橙 / 芥末四色标 1600×2760 单页。骨架：探针示意（截图上 ①–④ 标记 + 四来源图例）→ 现成 verifier 接受率五条 + 文本 / 图标 margin 对 → Table 2 五 grounder × 六领域热力表 → 四节点负例阶梯（零样本 → 现成 → 易负例控制 → 重训）→ 三栏（工作点 / 自参照信号 / 纠正闸门条）→ 边界卡。与近三期（025 暖纸双尺、墨青提交边界轨道、米白计时评分卡；024 炭黑琥珀拆账台）及本期另两张（车间工单、暗夜余晖）骨架与配色均不同。

## 渲染
- google-chrome headless（playwright，/usr/bin/google-chrome），viewport 1600×1000、device_scale_factor 1、full_page 截图 → poster.png 1600×2760；page.pdf 同尺寸 → 单页（pdfinfo Pages 1，1200×2070 pt）。
- 先用本仓 reel/render_poster.py 渲染一次（PNG / PDF 产出、pdfPages 1、contentBottom 2712 ≤ 2760；其 overflow / fontOK 两项按 1500px 视口与 document.fonts 判定，对 1600px 画布与系统字体不适用，读数存 assets/render-check.render_poster.json 仅本地），再用本地 harness 以同一浏览器、同一设置重渲并做全套检查；终版 PNG / PDF 来自后一次，两次设置相同。
- 字体：本机 Noto Sans CJK SC（系统字体，无 @font-face、无外部字体）；pdffonts 仅 NotoSansCJKsc-Bold / NotoSansCJKsc-Regular；渲染期间远程请求 0。
- PDF 文本层：pdftotext 可抽出中文（6,536 字符），eyebrow 与标题行文本正确。

## 程序化实检（终版）
QA 脚本：姊妹仓 /home/lingxufeng/Embodied-Harness-Daily/reel/{qa-geo.js, qa-extra.js, qa-blank.py}（qa-geo.js 的 vw/vh 常量按本画布 1600×2760 替换后注入；本仓无同名脚本，未复制入库），加本地补充（姊妹仓 021–025 同款 harness：SVG 文字两两重叠 / 越出 svg / 文字半进半出实心矩形 / 形状越出 svg / 越出所在面板 / HTML 文字块两两重叠 / 元素越出 body 内容盒 / 非页脚元素是否压到页脚 / PNG 四边像素边距 / PDF 栅格空带），另加文字—底色对比度抽样（每段文字 bbox 内最常见色 vs 文字色，WCAG < 2.2 判低；247 项 0 低对比）与生成期字宽估计（保守估算 + 自动折行，终版 0 条超宽警告）。
- qa-geo：overW = 0、overH = 0；wide = []；5 个 [data-qa] 块（probe 607–1171 / natural 1187–1535 / cause 1551–1877 / gate 1893–2387 / bounds 2403–2665）边界均在画布内，contentBottom 2712 ≤ 2760，非页脚元素底 = 页脚顶 2681。
- qa-extra：clipped = []；overlaps = []；fonts Noto Serif / Sans CJK SC 均可用。
- 本地补充：4 个 SVG 共 219 个 <text>，两两无重叠、无越出 svg、无半进半出实心矩形；形状越出 svg = []；越出所在面板 = []；HTML 文字块两两重叠 = []；越出 body 内容盒 = []。
- qa-blank（1600×2760 PNG）：content_bottom 2711（98.2%），无 ≥60px 空带。
- PDF 栅格复检：pdftoppm 40dpi → 667×1150，content_bottom 1128（98.1%），无 ≥60px 空带。
- PNG 四边像素边距（相对 body 背景色）：左 56 / 右 56 / 上 55 / 下 48。

## 生产期迭代（判终版前的画布预检调整，如实记录，不计重做）
1. R1（body 3000）：生成器字宽估计偏窄，18 行文字越过所在卡片 / 列右缘（最大 19px），自然分布面板 1 行与 gate 面板 1 行越出 svg 右缘；5 处 SVG 文字两两相交（"真值 96.7" 标签 vs "margin / 15.2"、刻度"0.5" vs AUROC 说明）；底部空带 306px。
2. R2：改保守字宽估计（≥U+2000 的符号按 1em）+ 段落自动折行；margin 标签右移、AUROC 说明下移；body 2800 → 仍有 4 行行尾标点溢出 1–15px、margin 标签与数字 4px 相交；底部空带 88px。
3. R3：折行预留一个字宽；"真值 / 次峰"并入左标签、数字下移；body 2760。重渲几何干净，BAD = []；对比度抽样 0 低对比。
4. R4（终版）：逐行通读 PDF 文本层后改正标题口径——V_miss 是"错误预测被拒率"，R3 标题误写成"错误漏过率 36.6%→86.1%"（方向相反），改为"错误预测被拒率（V_miss）36.6%→86.1%"；重渲几何不变（contentBottom 2712），BAD = []。

## 数字核对
画报全部数值与 research/fulltext/2612.07265.txt 及 SOURCE.md 映射一致；"pooled V_miss 36.6% 即接受 63.4%"为本席复算并在画报标明；未引用未缓存材料（§2、§4.2–4.3、Tab. 17–19 只以"未缓存"提及）。边界卡带齐 L2 保留意见。

遗留观察：无。视觉 QA 待有图像能力的席位复核（pending_visual_qa）。
