# QA 记录 — 2611.39728 Screenshots Are Not State（CommitJIT）

**结论：程序化实检通过（pending_visual_qa）。** 本期执行模型 glm-5.4[1m] 无图像输入，未"看图"；以下为对最终渲染结果的程序化实检。重做 0、fail 0。

## 版式
- 墨青底 + 薄荷（VERIFIED）/ 杏（ABSTAIN）/ 玫红（静默错误）"提交边界轨道"：1600×3400 单页；15 步轨迹带 2 个提交汇的机制图（上排逐步 critic 芯片、中排轨迹、下排四步阶梯）→ 复合曲线 + 单帧 / 双帧 AUROC 条 → Table 3 纯像素五行条组 → ShoppingAdmin 调用 / SER 对 + 3-app SER 阶梯 → Table 1 全表 + 定义 / 读法 → 其余套件双栏 → 边界卡。与近三期四张（冷灰蓝工程蓝图、象牙白酒红深井双路、浅薄荷石油绿观测级联、炭黑琥珀拆账台）及本期 2611.38080（暖纸双尺）骨架与配色均不同；深色底与 020 / 021 相近，但骨架（横向轨迹带 + 提交汇阶梯）为库内首见。

## 渲染
- google-chrome headless（playwright，/usr/bin/google-chrome），viewport 1600×1000、device_scale_factor 1、full_page 截图 → poster.png 1600×3400；page.pdf 同尺寸 → 单页（pdfinfo Pages 1，1200×2550 pt）。
- 字体：本机 Noto Sans CJK SC（系统字体，无 @font-face、无外部字体）；pdffonts 为 NotoSansCJKsc-Bold / NotoSansCJKsc-Regular，另有 NotoSans-Regular 作系统回退（↑、↓、✓ 等符号）；渲染期间远程请求 0。
- PDF 文本层：pdftotext 可抽出中文（7,966 字符），eyebrow 与标题行文本正确。
- assets/render-check.json 记录全部读数（仅本地）。

## 程序化实检（终版）
QA 脚本：姊妹仓 /home/lingxufeng/Embodied-Harness-Daily/reel/{qa-geo.js, qa-extra.js, qa-blank.py}（qa-geo.js 的 vw/vh 常量按本画布 1600×3400 替换后注入；本仓无同名脚本，未复制入库），加本地补充（SVG 文字两两重叠 / 越出 svg / 文字半进半出实心矩形 / 形状越出 svg / 越出所在面板 / HTML 文字块两两重叠 / 元素越出 body 内容盒 / 非页脚元素是否压到页脚 / PNG 四边像素边距）。
- qa-geo：overW = 0、overH = 0；wide = []；7 个 [data-qa] 块（track 652–1082 / props 1098–1470 / table3 1486–1820 / step 1836–2158 / triad 2174–2655 / other 2671–2847 / bounds 2863–3318）边界均在画布内，contentBottom 3365 ≤ 3400，非页脚元素底 3334 = 页脚顶。
- qa-extra：clipped = []；overlaps = []；fonts Noto Serif / Sans CJK SC 均可用。
- 本地补充：4 个 SVG 共 161 个 <text>，两两无重叠、无越出 svg、无半进半出实心矩形；形状越出 svg = []；越出所在面板 = []；HTML 文字块两两重叠 = []；越出 body 内容盒（右界 1544）= []；表格 7 列无溢出。
- qa-blank（1600×3400 PNG）：content_bottom 3364（98.9%），无 ≥60px 空带。
- PDF 栅格复检：pdftoppm 40dpi → 667×1417，content_bottom 1400（98.8%），无 ≥60px 空带。
- PNG 四边像素边距（相对 body 背景色）：左 56 / 右 56 / 上 55 / 下 35。

## 生产期迭代（判终版前的画布预检调整，如实记录，不计重做）
1. R1（body 3400）：track 面板的阶梯按 5 个纵向盒叠放算到 y=414 超出 viewBox、右侧说明行越出 svg 右缘 69px、"1 − (1 − ε)^T" 标签越出、"轨迹 τ（T 步）"标签与 t1 盒相撞；step 面板 100% 刻度与 "SER 95.5%" 越出右缘、"SER 27.3%" 与 "完成率 13.6%" 相撞。
2. R2：track 改为横向四步阶梯、右侧说明移入阶梯脚注；step 右图 x0 左移、scale 4.2→4.6、完成率标签下移；阶梯盒内长行仍越出 330 宽盒、脚注超出 viewBox。
3. R3：阶梯盒文案拆成 ≤ 27 字的三行、盒高 92→108、viewBox 300→358；body 3400 收口；几何全部干净。
4. R4（终版）：写 SOURCE.md 时逐数复核一遍，无事实改动；终版渲染 bad = []。

## 数字核对
画报全部数值与 research/fulltext/2611.39728.txt 及 SOURCE.md 映射一致；86.5%、Kα 三值与 ε = 0.01 标注为本席复算并在画报上标明；未引用未缓存材料（§3.3 末段、§4.4 后半、§5、附录）。边界卡带齐 L2 保留意见（C18 / K16 partial、基线 FP/FN 未报、零演示失效）与本席补充（利益关联、样本量、并发挂载误杀）。

遗留观察：无。视觉 QA 待有图像能力的席位复核（pending_visual_qa）。
