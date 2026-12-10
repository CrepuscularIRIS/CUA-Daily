# QA 记录 — 2612.12163 LookAgain-CUA（观察边界：何时该再看一眼）

**结论：程序化实检通过（pending_visual_qa）。** 本期执行模型 glm-5.4[1m] 无图像输入，未"看图"；以下为对最终渲染结果的程序化实检与逐项对原文。**重做 1（数字表首检项发现 1 处数字错误，改后通过）、fail 0。**

## 首检项

1. **数字表逐项对原文**（制图后、判终版前，按 SOURCE.md 数字表）：
   - 自动对账：`assets/number_audit.py` 把 PDF 文本层里的数字逐个到 research/fulltext/2612.12163.txt 定位。终版 143 个不同取值：121 个原文可定位；22 个定位不到 = SOURCE.md B 节 21 个派生数（逐条写算式并用脚本重算）+ 1 个"95%"（出自 L2 记录、附录未缓存，画报已注明"不列数字、本席未复核"）。
   - 口径核对：Table 1 / Table 3 列序 SR / QR / Calls（模型调用 M）/ L（工具派发）/ Chunk（分块率）/ Ops/call / In / Out / USD；Table 2 列序 SR / QR / Calls / **Chunk / L**。成本条取 USD 列（不是 In 列）；"调用"= M、"派发"= L、"分块率"= 至少含两个完整操作的调用占比（§5 Metrics）。翻译按原文：dispatch 译"派发"、model call 译"调用"，未混用。
   - **发现并改正（判 fail → 触发本张唯一一次重做）**：3×3 网格"BoundaryTrace-SFT + 任务奖励"格的 RL 增量误写 +8.03，应为 55.12 − 47.00 = **+8.12**（+8.03 是成本感知 RL 格的值）。
   - 同一轮修改内逐句核对画报的定性陈述，再改 3 处：① 边界卡 6 原列举"Table 5–12、B.2–B.4、D.1–D.4"，其中 Table 12 与 B.2–B.4 缓存内没有 → 改为只点名缓存正文提到的 Appendix A、Table 5、Section D.1–D.4、Table 11；② 边界卡 4 原写"但桌面应用与评测器同分布"，缓存内无此陈述 → 删去，改为"缓存内未见 RL 任务与 OSWorld 题目的关系说明"；③ 右栏原写"以'成功终止'收尾的块，还须由这些证据证明任务已经完成"，所依句在缓存内被截断 → 改为缓存可见的"块也可以以'有证据支持的终止'收尾，或停在示范结束处"。
   - 同一轮内写 SOURCE.md 派生表时重算，发现 1 处舍入错误并改正："×2 调用少 33.6%"应为 **33.7%**（(24.01 − 15.93) / 24.01 = 33.65%）。
   - 终版复检：数字表 A 节逐项在缓存可定位，B 节 21 个派生数脚本重算全部一致；画报未使用任何缓存外数字。
2. **DOM 溢出 / 交叠**：qa-geo overW = 0、overH = 0、wide = []；qa-extra clipped = []、overlaps = []；元素越出 body 内容盒 = []；HTML 文字块两两重叠 = []；非页脚元素未压页脚（边界卡底 3749 < 页脚顶 3765）。
3. **文字裁切**：qa-extra clipped = []；SVG 文字无越出所在 svg、无越出所在面板；pdftotext 抽出的文本无断词（R4 前出现过 ST/ART、Though/t、B/oundaryTrace-SFT 断词，已按词边界预折行）。
4. **像素边距与空白带**：PNG 四边相对底色 #f5ecd2 的边距 左 56 / 右 56 / 上 54 / 下 34；PNG content_bottom 3795（画布高的 99.1%），无 ≥60px 空带；PDF 栅格（pdftoppm 40dpi，667×1597）content_bottom 1579（98.9%），无空带。
5. **PDF 文本层**：单页 1200×2873.04 pt；pdftotext 可抽出 6,746 字符（中文 2,721）；pdffonts 仅 NotoSansCJKsc-Bold / NotoSansCJKsc-Regular（均嵌入、带 Unicode 映射）；eyebrow 与标题行文本正确。
6. **图内示意元素的几何相交**：5 个 SVG 共 230 个 <text>，两两无重叠、无越出 svg、无半进半出实心矩形；形状越出 svg = []。分镜里的截图帧、操作芯片、边界药丸、警示带与文字均不交叠。
7. **字体**：系统字体 Noto Sans CJK SC（无 @font-face、无外部字体）；CDP 逐节点统计只出现 Noto Sans CJK SC（6,345 字形）；fontTools 查 cmap 缺字 0；文字—底色对比度抽样 244 项、0 低对比。
8. **联网**：渲染期间远程请求 0。

## 版式
- "黄黑警示带分镜板"：浅麦黄底 #f5ecd2，黑 / 黄斜纹 = 保留的观察边界；钴蓝 #1d4e9e = BoundaryTrace 车道、锈红 #b5401e = Base、沙棕 #8a6a2f = Origin-SFT。1600×3830 单页。
- 骨架：问题 / 做法两段 → 分镜（调用 j 的 START 截图帧 + 三操作芯片 ①②③ + 两枚"可去除的观察边界"药丸 + 停止记录 → 警示带 → 调用 j+1 结果帧 + ④；右栏 Definition 1 (i)–(iv)、两道障碍、证据的两种用途、动机自测）→ 七枚流水线芯片 → Table 1 的 3×3 网格（成功率大数字 + 质量率 + 成本条 + RL 增量注）→ 九系统调用 / 派发双条 → Table 2 双条 + 奖励读法卡 + Table 3 散点 → 边界卡 6 条 → 页脚。
- 与近三期不雷同：026 / 027 零发布；028 为灰绿审计记录纸（07265）、冷灰车间工单（07560）、暗夜余晖深色（05190）——本张的斜纹警示带分镜与暖黄底均未出现过；与本期另一张（11116，淡藕白四联票根）骨架、配色不同。

## 渲染
- google-chrome headless（playwright，/usr/bin/google-chrome），viewport 1600×1000、device_scale_factor 1、full_page 截图 → poster.png 1600×3830；page.pdf 同宽 → 单页 1200×2873.04 pt。
- 先跑本仓 reel/render_poster.py（未跟踪，只运行未改）：PNG / PDF 产出、pdfPages 1、contentBottom 3796 ≤ 3830；其 overflow（按 1500px 视口量 1600px 画布，全宽元素一律被标）与 fontOK（按 document.fonts 判，系统字体恒为空）两项对本画布不适用，读数原样存 assets/render-check.render_poster.json（仅本地）。再用本地 harness 以同一浏览器、同一设置重渲并做全套检查；**终版 PNG / PDF 来自后一次**。
- QA 脚本：姊妹仓 /home/lingxufeng/Embodied-Harness-Daily/reel/{qa-geo.js, qa-extra.js, qa-blank.py}（vw/vh 按 1600×3830 替换后注入；本仓无同名脚本，未复制入库），加本地补充（SVG 文字两两重叠 / 越出 svg / 半进半出实心矩形 / 形状越出 svg / 越出所在面板 / HTML 文字块两两重叠 / 元素越出 body 内容盒 / 非页脚元素是否压页脚 / PNG 四边像素边距 / PDF 栅格空带 / 对比度抽样 / CDP 逐节点字体 / cmap 缺字）。生成期另有保守字宽估计（终版 0 条超宽警告）。

## 程序化实检（终版）
- qa-geo：overW = 0、overH = 0；wide = []；6 个 [data-qa] 块（story 535–1155 / pipe 1171–1359 / grid 1375–2103 / calls 2119–2689 / ablate 2705–3371 / bounds 3387–3749；左右 56–1544）边界均在画布内，contentBottom 3796 ≤ 3830，非页脚元素底 = 3749，页脚顶 = 3765。
- qa-extra：clipped = []；overlaps = []；fonts Noto Serif / Sans CJK SC 均可用。
- 本地补充：5 个 SVG 共 230 个 <text>，两两无重叠、无越出 svg、无半进半出实心矩形；形状越出 svg = []；越出所在面板 = []；HTML 文字块两两重叠 = []；越出 body 内容盒 = []。
- qa-blank（1600×3830 PNG）：content_bottom 3795（99.1%），无 ≥60px 空带。
- PDF 栅格复检：pdftoppm 40dpi → 667×1597，content_bottom 1579（98.9%），无 ≥60px 空带。
- PNG 四边像素边距：左 56 / 右 56 / 上 54 / 下 34。
- 对比度抽样 244 项 0 低对比；逐节点字体仅 Noto Sans CJK SC；cmap 缺字 0；远程请求 0。
- 汇总：BAD 各项全部为空 / 0。

## 迭代记录（全量，如实）
**判终版前的画布预检与文字修订（不计重做）：**
1. R1（body 3600）：成本条误取输入 token 列致条宽约 158 万 px（overflow / wide / 越出内容盒）；10 处 SVG 文字相交（网格"严格成功率"标签 vs 大数字；"价格 ×0.5" vs "去调用价"）；2 处半进半出（<pattern> 内矩形的假阳性；"Origin-SFT 43.95" 压在钴蓝条上，同时低对比 1.98）；Table 2 / 3 面板左栏空致 70px 空带（3093–3162 行）；contentBottom 3771 > 3600。
2. R2：成本条改取 USD 列；格内文字下移；×0.5 标签移到点右上；警示纹改画多边形；参照标签移到条上方；左栏加"奖励读法（§5）"卡 → 只剩 contentOverH。
3. R3：body 3830；芯片 ②③ 的证据按原文对齐（②= 任务指令 + ① 的确定性效果；③ 原文未逐条列引用，如实注明）；删去不在缓存的"每配置只训练一次"事实陈述，改为注明出自 L2 记录、未复核 → 程序化检查通过。
4. R4：流水线芯片描述按词边界预折行；调用面板负号统一 U+2212 → 通过（contentBottom 3771、下边距 59）。随后跑 render_poster.py 并以 harness 重渲。

**数字表首检（判终版后的第一道复核）→ 判 fail（数字项 1 处）→ 重做第 1 轮（本张唯一一次）：**
5. R5：改 +8.03 → +8.12；边界卡 6 与 2 去掉缓存外的附录编号 → 渲染通过（contentBottom 3796、下边距 34）。同轮内逐句核对定性陈述，发现上文首检项 1 的 ②③ 两处 → 再改。
6. R6：渲染通过。
7. 同轮内写 SOURCE.md 派生表时重算，发现 33.6% → 33.7% 的舍入错误 → 改。R7：渲染通过。
8. 对 R7 终版再跑一次 render_poster.py（留档）并以 harness 同设置重渲（内容与 R7 相同）：各项读数见上，通过。

重做后通过：发布 1。遗留观察：无。视觉 QA 待有图像能力的席位复核（pending_visual_qa）。
