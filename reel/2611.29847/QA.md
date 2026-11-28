# QA 记录 — 2611.29847 MobileGrail

**结论：程序化实检通过（pending_visual_qa）。** 本期执行模型 glm-5.4[1m] 无图像输入，未"看图"；以下为对最终渲染结果的程序化实检。重做 0、fail 0。

## 版式
- 深蓝灰"道闸信号灯"风：2000×2880 单页宽幅；干预窗口时间轴（三轨：动作安全 / 干预 / 奖励）+ 递归状态卡 + 训练四格 + Table 1 全表（EIR/PIR/B-FPR 内嵌条）+ 消融/在线双栏 + 边界卡。与近三期（018 深青蓝双屏 / 浅纸色账本 / 白底红黑；019 暖沙 / 冷灰蓝 / 深墨绿；020 深紫夜色 / 浅纸色验证馆）及本期另两张（ lavender 坐标纸、麻布经纬）不同源。

## 渲染
- google-chrome headless（playwright），viewport 2000×1000、device_scale_factor 1、full_page 截图 → poster.png 2000×2880；page.pdf 同尺寸 → 单页（pdfinfo Pages 1，1500×2160 pt）。
- 字体：本地 Noto Sans CJK SC（TTC face 2）按画报字符子集化为 woff2（reel/2611.29847/assets/fonts/poster.woff2 / poster_b.woff2，未入库）；pdffonts 仅 NotoSansCJKsc-Regular/Bold，无回退字体；渲染期间远程请求 0。
- assets/render-check.json 记录全部读数（未入库）。

## 程序化实检（终版）
QA 脚本为姊妹仓既有脚本 /home/lingxufeng/Embodied-Harness-Daily/reel/{qa-geo.js, qa-extra.js, qa-blank.py}（qa-geo.js 的 vw/vh 常量按本画布 2000×2880 替换后注入页面；本仓无同名脚本，未复制入库）。
- qa-geo：bodySW/SH = 2000/2880，docSW/SH = 2000/2880，overW = 0、overH = 0（无滚动溢出），wide = []（无元素越出画布左右）；6 个 [data-qa] 块（mechanism / training / offline / ablation / online / bounds）边界均在画布内，contentBottom 2846 ≤ 2880。
- qa-extra：clipped = []（无 overflow≠visible 元素发生文字裁切）；overlaps = []（6 个 [data-qa] 块两两无重叠）；fonts Noto Serif / Sans CJK SC 均可用；document.fonts 两个 PosterCN 面 loaded。
- 本地补充检查（不在姊妹脚本内）：SVG <text> 两两无重叠、无 <text> 越出其 svg 边界（终版均 []）。
- qa-blank（2000×2880 PNG）：content_bottom = 2844（98.8%），无 ≥60px 空带。
- PDF 栅格复检：pdftoppm 40dpi → 834×1200，content_bottom 99.9%，无 ≥60px 空带。

## 生产期迭代（判终版前的产出调整，如实记录）
1. 预检 R1（画布 2000×2300）：contentBottom 2846 > 2300，内容超画布 → 画布改 2880（一次画布预检调整）。
2. R2：本地 SVG 文字检查报 2 处——行标签"y_t 动作安全"与首个 safe 芯片重叠 3px、commit-ambiguous 注释越出 viewBox → 标签缩短、注释移至图底。
3. R3：全部读数干净。随后因字体子集缺 ŷ / 帽符字形（Noto Sans CJK SC 无 U+0177 / U+0302），改为 y_t / b_t 记法并补全子集重渲 → R4 干净。
4. 事实修正一处（见 SOURCE.md 修正记录：删除无法在缓存定位的 §6.6 数字）后重渲 → 终版 R5：bad = []。

## 数字核对
画报全部数值与 research/fulltext/2611.29847.txt 及 SOURCE.md 映射一致；附录 A–F 未缓存，未引用。边界卡带齐 L2 指出的限定：作者自建基准 / 9 应用留出、OS-Sentinel 基线异常、2B 落后教师 19.3 点、4.7 s 为护栏单次调用且在线评测未说明真机闭环、攻击非自适应、未复现。

遗留观察：无。视觉 QA 待有图像能力的席位复核（pending_visual_qa）。
