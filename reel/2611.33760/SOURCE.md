# SOURCE — 2611.33760 GlassGround

- 论文：*GlassGround*（可穿戴相机观测下的 GUI grounding 基准与 PairDistill），arXiv 2611.33760v1。
- 核对材料：research/fulltext/2611.33760.txt（节选缓存：摘要、§1–§7、§8 开头、§13 开头；补充材料表 Supp. §8.3 / §9.4 / §12 / Tab. 9 / Fig. 12 不在缓存，无 .full.txt）。L2 记录：inc-l2-58（P3 / confirmed / to_l3；q1 measured_own，q2 new_bottleneck，q3 judgment，q4 fits；supersedes inc-l1-103）。
- 本期核对（selection-022）：L2 字段、两条 facts、4 条 subcard_checks 与缓存逐项一致，无 correction。
- 全部数字为作者报告，未复现；画报上的配对构造流程、观测级联条、十模型哑铃图按 Table 1 与 §4.3 文字绘制，非原文图。

## 机制 / 设计
| 画报内容 | 原文定位 |
|---|---|
| 干净观测 I_c = O_c(s) 为原生截图；物理观测 I_p = O_p(s; φ) 为同一状态显示在物理屏上由可穿戴设备拍摄的自我中心图像 | §3（问题定义） |
| 每张原生截图全屏显示在原手机上再拍摄，保证所有配对观测 GUI 内容一致 | §3.4 Preserving GUI content |
| 4 可穿戴设备 × 4 观看条件；目标区域经屏幕单应迁移（YOLO11n-pose 检测角点、保留透视几何多边形）；角点人工校正；交叉复审 ≤ 0.16 pp | §3.4；§3.5 |
| 536 状态 / 102 应用（303 iOS + 233 Android）/ 3,250 任务；8,576 张物理图像 → 52,000 任务–观测实例；每任务 1 干净 + 16 物理观测 | §3.5 Benchmark Statistics |
| 人工审核每个候选（目标有效性、可点击性、指令清晰度、框精度） | §3.3 |
| 模型只看相机图 + 指令，不给配对截图；评测为单步 point-in-polygon | §3；§13 |
| Resized = 缩放到 Physical 中的目标面积；Warped = 单应投影加入透视畸变与真实背景；Rectified（Oracle / Auto 角点）；ReGround 至多 1 次额外调用 | §4.3；§4.4 |

## 结果
| 画报内容 | 原文定位 |
|---|---|
| 十开源模型均值 Clean 94.8 → Resized 85.4 → Warped 77.7 → Physical 48.5；Clean→Resized 9.4、Resized→Warped 7.7、Warped→Physical 29.2；像素来源 29.2–31.7 pp vs 呈现方式 14.7–17.1 pp；各模型落差 36.1–56.2 pp | §4.2 观察 1、4；§4.3 |
| Table 1 十行（MAI-UI-8B 95.45/45.80；GUI-Owl-1.5-8B 92.37/44.28；GUI-Owl-1.5-32B 95.17/49.07；KV-Ground-8B 94.15/47.93；UI-Venus-2-9B 95.94/55.13；UI-Mate-27B 96.46/49.77；Holo3.1-35B-A3B 94.52/46.78；Indeed-UI-32B 95.78/50.28；Muse Glimmer-30B 95.97/39.76；Qwen3.8-27B 92.15/56.04；开源均值 94.80/48.48） | §4.2 Table 1 |
| 截图极差 4.3 pp → 相机 16.3 pp；Qwen3.8-27B 垫底→第一、Muse 第二→最后；Muse 与 UI-Venus Clean 同约 96%，Physical 39.8 vs 55.1；闭源 Claude Sonnet 5.5 97.2→70.3、GPT-6 Luna 95.8→58.4、Jev 1.14 83.6→16.5（落差 26.9–67.1） | §4.2 观察 2；Table 1 |
| ReGround：Physical 48.5→59.4，Clean→Warped 差距 17.1→5.0，Warped→Physical 29.2 vs 30.5（"local zooming does not address the main difficulties"） | §4.4 观察 6 |
| Auto 矫正 63.0 vs Oracle 63.1（单次调用）；留出状态上 Auto 接近 Oracle（Supp. §9.4） | §4.4 |
| Table 2：UI-Venus 55.13 → 60.49 → 61.83 → 64.07 → 64.48；MAI-UI 45.80 → 53.44 → 54.30 → 57.17 → 57.96（Base / SFT / SFT+Aug / PD / PD+Aug，3 seeds）；去掉尺度增广降 5.1 / 6.4 | §6.1 Table 2 |
| 训练数据：AMEX Android 截图显示在手机上固定 rig 重拍，4,636 对、76,224 目标、4 种设备–光照；推理不用截图 | §5.1 |
| 迁移：全部 16 个设备–光照组合高于 Base；Aria Gen 2 / Galaxy XR 62.4→71.0（+8.7）、49.5→63.4（+13.9）；iOS +8.9 / +12.1（Android +10.0 / +12.3）；剔除 AMEX 同名应用（7,600 图 / 46,432 实例）后 +9.2 / +12.0；叠加局部放大 69.6 / 64.4 未封口 | §6.2；摘要 |
| 设备/条件：Quest 3 最高、Outdoor-Sun 最难；Claude Sonnet 5.5 在 Aria Gen 1 室内 59–66%（开源均值约 20%） | §4.2 观察 3（Supp. Tab. 9 不在缓存） |
| 限定：单步静态 grounding、不评估交互序列；仅智能手机屏；Warped→Physical 成像因素未分解 | §7；§13 |

## 修正记录（制稿期）
- 初稿把"目标对齐再加 +2.7 / +3.7"写作紧接 SFT 之后，终版注明为 PD+Aug − SFT+Aug（两侧都含尺度增广），与 Table 2 一致。
- 设备/条件名称按正文观察 3 列出（Aria Gen 1 / Aria Gen 2 / Galaxy XR / Quest 3；Indoor-Lamp / Indoor-Dark / Outdoor-Shade / Outdoor-Sun），画报以中文转写。
