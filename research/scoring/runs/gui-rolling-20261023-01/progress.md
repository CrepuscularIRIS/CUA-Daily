# gui-rolling-20261023-01 进度

## 2026-10-23 巡检班（首班）

- 本班无可评分新增：inbox 两个候选（2026-10-22-0955 LBYL、2026-10-22-1552 IGG）均为 GitHub-only（arxiv: null）。
- 已做 arXiv API 标题精确+关键词两级检索（ti:"..." 与 all: AND 组合），均无命中 → 暂无对应论文，保留在 inbox 待 Grok 后续收集补 arXiv ID；不评 repo-only 条目。
- 下班巡检：新 inbox 候选照常处理；这两个 ID 若在 corpus 出现对应论文即可按常规流程评。

（本 run 目录预建，首批 L1 批次落此 run。）

## 2026-10-24 巡检班（第二班）

- 新增：8 候选（inbox/2026-10-23-0356，ingest 入库 7，1 篇已在 corpus；corpus 1331→1338），run.md 本班补建。另 2 个 GitHub-only 候选（LBYL、IGG）arXiv 标题复检仍无命中，继续留 inbox 待关联。
- L1：inc-l1-01 7/7 完成（材料 6 abstract_intro + 1 abstract）。assessed 5 / out_of_scope 2。档位 P3×4 / P2×1 / null×2。
- L2：预算 2（=max(2, 20%×7 取整)），inc-l2-01 2/2 完成：2610.30181v1、2610.30573v1 均 P3 / pending_material / to_l2（q1=measured_own，q4=partial）。
- 漏检抽查：2×10%=0.2→0，无名额（audit 池已记录待后续班次）。
- L2 缺口（写入记录）：两篇全文缓存尾部截断（2610.30573 §4.5 截断、缺 Table 3(a)；2610.30181 缺 judge 校准/访问隔离对照材料）→ pending_material，进补材料队列，不隐性淘汰。
- 注：本 run 的 paper_id 带 v1 后缀（worker 沿用 inbox 版本写法），corpus 键为裸 ID；后续班次统一用裸 ID，L1/L2 记录内已自洽。

## 2026-10-24 08:43 每日 Opus 判断

- 新增 confirmed P3：0 篇（2 篇 P3 均 pending_material，全文截断待补）→ 本轮跳过 Reel。补材料后 Sol 重核，确认后再进选题。

## 2026-10-25 08:43 每日 Opus 判断

- 新增 confirmed P3：0 篇（2 篇 P3 维持 pending_material，10-25 06:17 重抓 v1 全文无变化）→ 跳过。

## 2026-10-25 18:17 巡检班

- 无 arXiv 新候选。Grok 恢复收集：新增 2 个 GitHub-only 候选（2026-10-24-2155 Occlusion-Aware Observations、2026-10-25-0356 Dynamic web-agent reliability），arXiv 标题检索均无命中 → 留 inbox 待关联。待关联累计 5 个。

## 2026-10-26 08:43 每日 Opus 判断 + 漏网补评

- 新增 confirmed P3：0 篇 → 跳过。夜间巡检漏了 inbox/2026-10-25-0952 的 1 篇 arXiv 候选（2610.22155），本班补入库并入 inc-l1-02 评 L1；L2 预算已用满（2/2），结果为 to_l2 则排队。

## 2026-10-27 补跑班（fetch 盲区修复后）

- 盲区说明：2026-10-24/25/26 巡检未先 git fetch，漏掉 Grok 直推远端的收集；本班补齐 fetch-first（cron 提示词已修）。
- 新增：4 篇（inbox/2026-10-26-0358 → queue/2026-10-26-1230，corpus 1338→1342）。
- L1：inc-l1-03 4/4 完成（P3×3 / P2×1，全 assessed）。
- 预算修订：run.md 2026-10-27 增量轮声明——每班 = 本班 to_l2 全部 + 遗留 high ≤5。
- L2：inc-l2-02 8/8 完成（本班 4 + 遗留 4）。**6 篇 P3/confirmed/to_l3**（31698/32223/32536/22155/30792v1/31274v1）；31712 P2/confirmed/park；31307v1 P3/pending_experiment（记忆隔离/等预算/标签可靠性阻塞）。子卡 44 项：holds 14 / partial 20 / unknown 7 / fails 2（Malva 被诊断系统违反条件，非诊断失败）/ challenged 1。
- 漏检抽查：欠账未清（本班预算 8×10%=0.8→0）。
- 下一步：明早每日 Opus 班 CUA 新增 confirmed P3=6 ≥3 → 首次选题。

## 2026-10-27 12:17 巡检班

- 新增：1 篇（inbox/2026-10-27-0356 → queue/2026-10-27-0516，corpus 1342→1343）。入库前遇 arXiv API 429/超时，15 分钟退避后成功；教训：inbox mv 只挂入库成功之后（本轮已两度误挪并恢复）。
- L1：inc-l1-04 1/1 完成（P3/pending_method/to_l2）。
- L2：inc-l2-03 1/1 完成（本班预算 = 新 to_l2 全部；high 遗留 0）：2610.35823 P3/pending_experiment/to_l2（q4=partial；K13/K34/K16/C17/K30 共 13 项：holds 5 / partial 7 / unknown 1）。阻塞：跨站数据隔离、合法替代轨迹、等预算对照、§3.2 与 §4.4 数据生成模型文述不一致。暂不送 L3。
- 31307v1 维持 pending_experiment 待 v2 对照材料。漏检抽查欠账：0.1×1=0.1，累计至 0.2。

## 2026-10-27 18:17 巡检班

- 新增：6 篇（inbox/2026-10-27-0954 → queue/2026-10-27-1048，corpus 1343→1349）。入库一次路径拼接失误（queue 文件名重复前缀），cut_l1 重跑成功，inbox 移动仍挂在成功之后。
- L1：inc-l1-05 6/6 完成（P3×5 / P2×1，全 assessed）。
- L2：inc-l2-04 6/6 完成（本班 to_l2 全部）。**4 篇 P3/confirmed/to_l3**（33528/33907/34384/33636）；34959 P2/confirmed/park；34634 L2 判 out_of_scope/exclude（纯业务 API actor，无 GUI/浏览器操作面——L1 遗留核对项落定，非误排除）。子卡 33 项：holds 10 / partial 13 / fails 2 / unknown 2 / NA 6。
- 漏检抽查：0.6→0 名额，欠账累计 ~0.8。
- to_l3 池：Realtime-Bench（上期备选）+ 本班 4 = 5 篇 ≥3 → 明早 Opus 班选题（第五期）。

## 2026-10-28 08:43 每日 Opus 判断（第五期选题 + correction 落档）

- 新增 confirmed P3：5 篇 ≥3 → 第五期选题。终选 3 篇（34384 AndroidFlux 失败恢复重排 / 33636 Build-or-Adopt 循环对照 / 33907 OS-Wizard 合成训练数据），3 张全过 QA（2–3 轮渲染修复，历史在 QA.md）；22155 第三次列备选（v3 仍未解除单 run 顾虑，但 Paused vs Token 36–40 点差远超 Wall Clock 三次极差，范围收窄后站得住）。见 selection-005.md。累计 25 张。
- Correction（33528 SkillShift-Bench：Q1"测到技能可执行性问题"超出证据）已退回 Sol 修订：inc-l2-04-rev1-33528.jsonl → **P2/pending_experiment/park**（q1_basis=asserted、q4=partial；四点接受+一点部分接受并纠正 SD 表述——Tgt 增益 1.46pp 实际略大于两组 SD；补 q2_prior=Kara et al. 2026 WAREX；q2_open 维持 open_failure）。原记录保留。
- to_l3 池：22155（第三期连续备选）。

## 2026-10-28 12:17 巡检班

- 新增：4 篇（inbox/2026-10-27-1550 → queue/2026-10-27-1648，corpus 1349→1353）。
- L1：inc-l1-06 4/4 完成（assessed 3 / oos 1——2610.35215 无 GUI/浏览器操作面证据；P3×2 / P2×1）。
- L2：inc-l2-05 3/3 完成（本班 to_l2 全部）。**2 篇 P3/confirmed/to_l3**（35237 探索依赖任务规划诊断、34735 persona 个性化——限单 persona/mock iOS）；34724 P3/pending_experiment（WebShop 指标为部分匹配 reward 非成功率；model-only 消融同时移除记忆与 replay 缺隔离证据）。子卡 23 项：holds 4 / partial 12 / fails 1 / unknown 4 / NA 2。
- 漏检抽查：0.3→0 名额，欠账累计 ~1.1。
- to_l3 池：22155（三连备选）+ 本班 2 = 3 篇 ≥3 → 明早第六期选题。

## 2026-10-28 18:17 巡检班

- 无 arXiv 新候选。Grok 新收 2 个 GitHub-only 候选（Doppelganger Screens、Stale Screens/Now），arXiv 标题检索无命中 → 留 inbox 待关联。待关联累计 7 个。

## 2026-10-28 06:17 巡检班

- 新增：6 篇（inbox/2026-10-28-1002 → queue/2026-10-28-1050，corpus 1353→1359）。
- L1：inc-l1-07 6/6 完成（P3×5 / P2×1，全 assessed）。
- L2：inc-l2-06 6/6 完成（本班 to_l2 全部）。**4 篇 P3/confirmed/to_l3**（36471/36831/36877/37482，各带收窄边界）；37093 P3/pending_experiment（LLM judge 无独立校验、等预算/种子证据缺）；36874 P2/park。子卡 34 项：holds 4 / partial 18 / fails 2 / unknown 3 / challenged 2 / NA 2。
- 漏检抽查：0.6→0 名额，欠账累计 ~1.7。
- to_l3 池：22155（三连备选）+ 35237 + 34735 + 本班 4 = 7 篇 ≥3 → 今晨 Opus 班第六期选题。

## 2026-10-29 08:43 每日 Opus 判断（第六期选题 + correction 落档）

- 新增 confirmed P3：7 篇 ≥3 → 第六期选题。终选 3 篇（36831 点击结果评分偏差 / 35237 离屏滑动诊断 / 34735 iPrefBench），3 张均三审通过（渲染历史在 QA.md）；**22155 三期未满足转正条件（重复运行/web 子集），从备选名单除名**。见 selection-006.md。累计 28 张。
- Correction（37482："capability, confirmed" 超出同协议证据）已退回 Sol 修订：inc-l2-06-rev1-37482.jsonl → **P3/pending_experiment/to_l2**（q4=partial；四点接受：12.0 出处不可追溯、同协议 State-only 不及 ConAct、领先依赖跨任务 Graph 且终局判定可回流、主比较单次无区间——SPA-Bench 段有两序列，措辞已限定）。原记录保留。
- to_l3 池：0（备选已清）。

## 2026-10-28 12:17 巡检班

- 新增：1 篇（2610.37255，RSI 仓今晨已评价的同文跨库收集；MiniWoB++ 浏览器实验判在 CUA 收录范围内，corpus 1359→1360）。
- L1：inc-l1-08 1/1 完成（P3/pending_method/to_l2）。
- L2：inc-l2-07 1/1 完成：37255 P3/pending_material/to_l2（q1=measured_own、q4=partial；钉定缓存截断缺 §5–6 与附录——上限求解条件、批量点击成本、等预算适配主实验、先前工作比较均无法核实）。子卡 K24/K29 共 10 项。跨库同文不共享结论，本仓独立判断。
- 漏检抽查：0.1→0 名额，欠账累计 ~1.8。
- to_l3 池：0（备选已清）。

## 2026-10-29 00:17 巡检班

- 新增：1 篇（inbox/2026-10-29-0405 → queue/2026-10-29-0447，corpus 1360→1361）。
- L1：inc-l1-09 1/1 完成（P3/pending_method/to_l2）。
- L2：inc-l2-08 1/1 完成：33702 P3/pending_material/to_l2（q1=measured_own、q4=fits 限离线受控诊断；阻塞：钉定缓存为裁剪 core 缺校准/成本实验与附录、首版日期记录冲突致先前工作未核；条件化版不能跨请求复用、AUROC≠校准）。子卡 C03/C06 共 12 项。
- 漏检抽查：0.1→0 名额，欠账累计 ~1.9。
- to_l3 池：0。

## 2026-10-29 06:17 巡检班

- 新增：2 篇（inbox/2026-10-29-0958 → queue/2026-10-29-1048，corpus 1361→1363）。
- L1：inc-l1-10 2/2 完成（P3×1 / P2×1，全 assessed）。
- L2：inc-l2-09 2/2 完成（本班 to_l2 全部）。**1 篇 P3/confirmed/to_l3**（32482 等待瓶颈与方法对齐——回放过早返回 15.64%，非安全部署确认）；33645 P2/park（grounding 增量改善）。子卡 C06/C07 共 10 项+1 NA。
- 漏检抽查：0.2→0 名额，欠账累计 ~2.1。
- to_l3 池：1 篇（32482）。

## 2026-10-29 08:43 每日 Opus 判断

- selection-006 后新增 confirmed P3：1 篇（32482）<3 → 跳过（22155 已除名）。37255/33702 均阻塞于材料。

## 2026-10-31 12:17 巡检班

- 新增：10 篇（inbox/2026-10-30-1223，ingest.py 入库 corpus→queue/2026-10-31-1052，材料 10/10 abstract_intro）。
- L1：inc-l1-11 10/10（全 assessed，to_l2 10 = high 8 / medium 2）。
- L2：inc-l2-10 10/10（本班 to_l2 全部；遗留 high 0）。**8 篇 P3/confirmed/to_l3**（37786/39234/39282/39488/40133/40246/40578/2605.29532）；39251 P2/park；39264 P2/pending_experiment/park（Q1→measured_own、Q3 收窄 incremental）。层级改判 0。
- 漏检抽查：名额 1（预算 10×10%）+ 欠账 2.1 补抽 2，但抽查池 0（遗留 park/needs_material 篇均无缓存全文，不自动下载）→ 欠账滚存 ~3.1。seed=20261031。
- to_l3 池：1（32482）+ 本班 8 = 9 篇 ≥3 → 明晨 Opus 班可做 selection。

## 2026-10-31 08:43 每日 Opus 判断（第七期选题 + C-007-1 落档）

- selection-006 后新增 confirmed P3：9 篇 ≥3 → 第七期选题。终选 3 篇（39282 陈旧截图点击错位 / 39234 AgentHeal 资源恢复 / 2605.29532 GUITestScape 开放集探索测试），各经多轮修复后过视觉 QA；32482（与 39282 同题证据更弱）/40578（弃权计失败）/39488/37786/40246 落选。见 selection-007.md。累计 31 张。
- Correction C-007-1（40133 DynaRev 未验证裁判循环）已退回 Sol 修订：inc-l2-10-rev1-40133.jsonl → P3→P2、pending_experiment、q3→incremental、q4→partial、park。原记录保留。
- 隔夜收集 +1 未评（06:17 巡检班丢失），12:17 班补。

## 2026-11-01 08:43 每日 Opus 判断

- selection-007 后新增 confirmed P3：0 篇 <3 → 跳过（40133 已经 correction 降档）。周末 arXiv 停更无新增。

## 2026-11-02 08:43 每日 Opus 判断

- selection-007 后新增 confirmed P3：0 篇 <3 → 跳过。隔夜收集 +5 待 12:17 巡检班入库评分。

## 2026-11-02 12:17 巡检班

- 新增：5 篇（inbox/2026-11-02-1324，ingest.py 入库→queue/2026-11-02-1749，材料 5/5 abstract_intro）。
- L1：inc-l1-12 5/5（全 assessed，to_l2 5 = high 4 / medium 1）。
- L2：inc-l2-11 5/5（本班 to_l2 全部；遗留 high 0）。**3 篇 P3/confirmed/to_l3**（41397/40798/41272）；40747 P3/pending_experiment/park（缺等数据量归因对照）；41432 P2/park。改判 0。
- 漏检抽查：名额 1（预算 5×10%）但池 0 → 欠账 ~3.1+1→~4.1 滚存。seed=20261102。
- to_l3 池：0 + 本班 3 = 3 篇 ≥3 → 明晨 Opus 班可做 selection。

## 2026-11-03 08:43 每日 Opus 判断（第八期选题 + C-008-1/2 落档，补跑）

- selection-007 后新增 confirmed P3：3 篇 ≥3 → 第八期选题。终选 1 篇（41272 ANGLER，主卡 environmental_injection_attacks 首张），第 3 次渲染过视觉 QA；累计 32 张。41397、40798 因 correction 暂停未制作。
- Correction C-008-1（41397 问题未在真实栈观察、自洽检查）已退回 Sol 修订：P3→P2、q1→measured_cited_unchecked、q3→incremental、q4→partial、pending_experiment/park。
- Correction C-008-2（40798 单人金标、词重叠指标、基率头条）已退回 Sol 修订：保留 P3/high，q4→partial、pending_experiment/park，q3 收窄为"预测式门控需隔离预测接口与族内对照"。

## 2026-11-04 08:43 每日 Opus 判断

- selection-008 后新增 confirmed P3：0 篇 <3 → 跳过。收集端自 11-02 晨无新产出；40747 归因对照与 40798 Llama 两表对账仍待补。

## 2026-11-04 18:17 巡检班（GitHub 查新首班）

- 查新来源：refs/lists 拉齐（Awesome-CUA→11-03、Awesome-GUI-Agents→11-01、GUI-Agents-Paper-List→10-29）→ 11 篇新候选（queue/2026-11-04-0033，材料 10 abstract_intro + 1 abstract）。
- L1：inc-l1-13 11/11（assessed 7，out_of_scope 4：32441/38174/40754/01860；to_l2 7 = high 3 / medium 4，含 needs_material 2）。
- L2：inc-l2-12 11/11（to_l2 7 + 排除抽查 4，欠账 4.1 清偿）。改判 1 篇 P2→P3（2611.03126）。**1 篇 P3/confirmed/to_l3**（2610.41181）；2605.28629、2611.03126 P3/pending_experiment/park；41998/3178/3634 pending_material（范围/章节待补）。抽查 4 篇排除全部维持（漏检改判 0）。
- 漏检抽查：seed=20261104，名额 1（预算 7×10%）+欠账 4.1 补抽 4，池 4 全抽；改判 0/4。
- to_l3 池：0 + 1 = 1 篇 <3 → 明晨 Opus 班暂不达标。

## 2026-11-05 06:17 巡检班（GitHub 查新·Awesome-CUA 回填大批）

- 查新来源：Awesome-CUA 11-03 public-source scan 目录扩充 → 129 篇回填候选（queue/2026-11-04-0601，材料 123 abstract_intro + 6 abstract）。工具事故与修复：批输入 TSV 因 l1_manifest 换行 bug 折行，全部重写后已核对（在跑 agent 均确认按修复版处理）。
- L1：inc-l1-14..20 七批 129/129（exclude 74 / to_l2 55 = high 43 + medium 12，needs_material 若干）。
- L2：inc-l2-13..16 四批 61/61（to_l2 55 全部 + 漏检抽查 6）。**17 篇 P3/confirmed/to_l3**（含 2611.02472/2611.02644/2611.03238 等）；16 篇 pending_experiment/park；14 篇 pending_material/park（范围/章节待补）；2 篇 P2/confirmed/park；12 篇排除（其中抽查样）。抽查 6 篇漏检改判 0。
- 漏检抽查：seed=20261105，名额 6（预算 55×10% 取整），池 26 抽 6。
- to_l3 池：1 + 17 = 18 篇 ≥3 → 今晨 Opus 班达标可做 selection。

## 2026-11-05 12:17 巡检班（GitHub 查新）

- 查新来源：Awesome-CUA 再更新 → 3 篇新候选（queue/2026-11-04-1148，材料 3/3 abstract_intro）；RSI EvoMap 更新无新 id；Embodied lists 无更新；三仓 inbox 均空。
- L1：inc-l1-21 3/3，**均 out_of_scope/exclude**（2606.30296/2610.06514/2611.05036 不属 CUA 收录口径，理由见批次记录）。无 to_l2，无 L2。
- to_l3 池：维持 18 篇 ≥3 → 今晨 Opus 班可做 selection-009。

## 2026-11-06 08:17 巡检班（收集端恢复）

- 新增：6 篇（inbox/2026-11-04-1321 5 篇 + GitHub 查新 2611.04785；queue 1750/1751，材料 6/6 abstract_intro）。
- L1：inc-l1-22 6/6（to_l2 4，exclude 2：04579、04785——理由见批次）。
- L2：inc-l2-17 4/4（to_l2 全部；遗留 high 0）。**3 篇 P3/confirmed/to_l3**（2611.04879/05263/04073）；2611.04142 P3/pending_experiment/park（前缀长度/阈值/早停待核）。改判 0。
- 漏检抽查：名额 0（预算 4×10%），欠账 ~0.4 滚存（池 49 可用）。seed=20261106。
- to_l3 池：18 + 3 = 21 篇 ≥3 → 今日 Opus 班达标。

## 2026-11-06 每日 Opus 判断（第九期选题 + C-009-1 落档）

- selection-008 后新增 confirmed P3：20 篇 ≥3 → 第九期选题。终选 2 篇（04073 教程 vs 世界模型瓶颈 / 04879 ScamWorld 代理受骗暴露），各第 3 次渲染过 QA；第 3 席空缺（其余候选均有去重/范围/证据/主卡重叠理由，不为凑数入选）；41181 主卡已覆盖+缓存截断落选；03238 与 04073 同题落选。备选：31274、DIBench 06898、Coati 02644。见 selection-009.md。累计 34 张。
- Correction C-009-1（05263 JHiMA-WebRL 无方差/头条差距归因错误）已退回 Sol 修订：P3→P2、q3→incremental、q4→partial、pending_experiment/park。原记录保留。

## 2026-11-05 18:17 巡检班（GitHub 查新）

- 查新来源：Awesome-CUA 再更新 → 1 篇新候选 2611.04393（queue/2026-11-05-0548，材料 1/1 abstract_intro）；RSI/Embodied lists 与三仓 inbox 均无新增。
- L1：inc-l1-23 1/1（P3/high/to_l2）。L2：inc-l2-18 1/1 → **P3/confirmed/to_l3**（附录与 60.4% 汇总口径、防御真实危险效用留 L3 核）。
- to_l3 池：21 - 02079 用后余量 + 1 ≈ 视 selection-009 消耗而定（selection-009 用 2 席，31274/06898/02644 仍为备选）。

## 2026-11-05 20:17 巡检班（GitHub 查新）

- 查新来源：Awesome-CUA + GUI-Agents-Paper-List 更新 → 4 篇新候选（queue/2026-11-05-1148，材料 4/4 abstract_intro）；三仓 inbox 空。
- L1：inc-l1-24 4/4（全 to_l2）。L2：inc-l2-19 4/4：**0 篇 to_l3**——05873 P3/pending_experiment/park（缺实现审计与 RQ5/Table X 原段）、06039 P3/pending_method/park（缺安全修复与诊断反馈实现段）、06544 与 06854 P2/confirmed/park（06854 由 P3 降档）。改判 1 篇 P3→P2。
- 漏检抽查：名额 0（预算 4×10%），欠账 ~0.4+0.8→~1.2 滚存（池 49）。seed=20261107。
- to_l3 池：维持（selection-009 后备选 31274/06898/02644 + 04393）。

## 2026-11-06 06:17 巡检班（GitHub 查新补）

- 查新来源：Awesome-CUA 更新 → 1 篇 2605.26079（queue/2026-11-05-1751，材料 1/1 abstract_intro）；inbox 空。
- L1：inc-l1-25 1/1（P3/high/to_l2，needs_material）。L2：inc-l2-20 1/1 → P3/q4=partial/**pending_material/park**（缓存缺 App. B/C/D 与完整 §5，GUI/browser 基准覆盖与两侧审计未确认）。
- to_l3 池：维持（备选 31274/06898/02644 + 04393）。

## 2026-11-07 每日 Opus 判断（第十期选题）

- selection-009 后新增 confirmed P3：4 篇 ≥3 → 第十期选题。终选 2 篇（04393 Voluntary Servitude 假评论操纵 / 31274 PointerBench 指针格式塌缩，上期备选），分别 6/7 轮渲染后过视觉 QA；无 correction（04393 L2 三项待核全部核清：60.4% 为四模型均值、附录样例无命令、防御真实代价未测）。06898 与 04393 同题去重、02644 消融不配对维持落选。见 selection-010.md。累计 36 张。

## 2026-11-07 巡检班（GitHub 查新·Awesome-CUA 回填第二波）

- 查新来源：Awesome-CUA 目录再扩充 → 271 篇回填候选（queue/2026-11-06-0014，材料 261 abstract_intro + 10 abstract）。
- L1：inc-l1-26..39 十四批 271/271（exclude 122 / to_l2 147 = high 96 + medium 71；needs_material 若干）。上游书目疑点：2208.02685 实为 ICLP 2022 论文集（疑似错配，已排除处理）；2604.14872 原文成功率 1000%/100% 矛盾（L2 已记）。
- L2：inc-l2-21..29 九批 166/166（to_l2 147 全部 + 漏检抽查 19，欠账 4.3 清偿）。**46 篇 P3/confirmed/to_l3**；49 篇 pending_material/park（老论文缓存缺章为主）；17 篇 pending_experiment；17 篇 P2/confirmed/park；37 篇排除（含抽查样）。抽查 19 篇范围漏检改判 0。
- 漏检抽查：seed=20261108，名额 15（预算 147×10%）+欠账 4 补抽，池 137 抽 19。
- to_l3 池：+46 篇 → 明晨 Opus 班大幅达标（候选众多，选题余地大）。

## 2026-11-06 20:17 巡检班（GitHub 查新）

- 查新来源：Awesome-CUA 更新 → 4 篇新候选（queue/2026-11-06-0549，材料 4/4 abstract_intro）；三仓 inbox 空。
- L1：inc-l1-40 4/4（to_l2 3，out_of_scope 1：06500 纯搜索 API/QA 无 GUI 操作面）。
- L2：inc-l2-30 3/3：**2 篇 P3/confirmed/to_l3**（05620/07765，Q1 改判 1 篇）；06075 park。
- 漏检抽查：名额 0（预算 3×10%），欠账 ~0.3 滚存（池 118 可用）。seed=20261109。
- to_l3 池：46 + 2 = 48 篇（回填池待明晨 Opus 班选题）。

## 2026-11-07 02:17 巡检班（GitHub 查新）

- 查新来源：Awesome-CUA 更新 → 1 篇 2610.14488（queue/2026-11-06-1148，材料 1/1 abstract_intro）；三仓 inbox 空。
- L1（单篇快通道 L1+L2）：inc-l1-41 1/1 → **out_of_scope/exclude**（验证 coding-agent 权限约束，无 GUI/browser 操作面，未构成 CUA 集成验证）；L2 按条件未执行。
- to_l3 池：维持 48。

## 2026-11-08 每日 Opus 判断（第十一期选题 + C-011-1 落档）

- selection-010 后新增 confirmed P3：48 篇（回填第二波为主）→ 第十一期选题。粗筛短名单 12 → 终选 2 篇（2507.11662 SGV 期望锚定轨迹核验 / 2505.10978 GiGPO 同页动作对比步级信用），各 4/6 轮渲染后过视觉 QA；第 3 席按证据不足空缺。见 selection-011.md。累计 38 张。
- Correction C-011-1（2604.25235 CUA 相关性）已退回 Sol 修订：**out_of_scope/exclude（P1）**——Mind2Web 398 条为 VQA 式答案评分，不涉轨迹/动作；C25/K16 六项检查改 NA。原记录保留。
- 备注未退回：GiGPO "<0.002%" 计算开销实为 ~0.15%（结论不变）；SGV 表 3A 与正文数字矛盾。

## 2026-11-08 12:17 巡检班（GitHub 查新·Awesome-CUA 回填第三波）

- 查新来源：Awesome-CUA 目录第三波扩充 → 104 篇回填候选（queue/2026-11-06-1800，材料 101 abstract_intro + 3 abstract）。
- L1：inc-l1-42..47 六批 104/104（exclude 87 / to_l2 17——第三波以范围外经典为主）。
- L2：inc-l2-31/32 两批 24/24（to_l2 17 全部 + 漏检抽查 7，欠账 5.3 清偿 5，余 ~1.0）。档位/范围改判 3 篇（含抽查纠偏 1 篇）。**8 篇 P3/confirmed/to_l3**（2504.12516/2505.15146/2506.03610/2509.21143/2510.23691/2510.26787/2601.13142/2609.35143）；7 篇 pending_material；3 篇 pending_experiment；6 篇 exclude。抽查 7 篇漏检晋级 0。
- 漏检抽查：seed=20261109，名额 2（预算 17×10%）+欠账 5 补抽，池 177 抽 7。
- to_l3 池：48 - 已选 + 5 ≈ 视 selection-011 消耗（已用 2 席）后约 46+5。

## 2026-11-07 14:17 巡检班（GitHub 查新）

- 查新来源：Awesome-CUA 更新 → 3 篇（queue/2026-11-07-0549，材料 3/3 abstract_intro）；三仓 inbox 空。
- L1（小批快通道 L1+L2）：inc-l1-48 3/3——2602.05156（机器人手接触结构）、2611.02752（HPC 代码优化）均 out_of_scope；2611.06939 P2/to_l2。
- L2：inc-l2-33 1/1——2611.06939 P2/pending_experiment/park（物理 GUI 机制对题但运行时 XML 来源不明，缺端到端自主测试；§4 缺章已从 arXiv 原站补读）。
- to_l3 池：维持（~53）。

## 2026-11-09 每日 Opus 判断（第十二期选题）

- selection-011 后新增候选 13 篇 ≥3 → 第十二期选题。终选 2 篇（2601.13142 TVWorld 方向键导航训练 / 2609.35143 Timeline-Bench 质量门盲区），各 6/3 轮渲染后过视觉 QA；第 3 席按证据标准空缺。读文排除 3 篇（Automotive-ENV 分母不明、Remote Labor 2-vs-4 项目混杂、Game-TARS 暂停时钟）；5 篇近期候选维持早前处理。无 correction（备注：TVWorld 消融单次运行、Timeline-Bench 的 Astra 兼任判官与 4 个被测 agent）。见 selection-012.md。累计 40 张。

## 2026-11-10 08:43 每日 Opus 判断

- selection-012 后新增 confirmed P3：0 篇 <3 → 跳过（wave-3 余量均已在 selection-012 读文落选）。

## 2026-11-11 巡检班（GitHub 查新·Awesome-CUA 回填第四波）

- 查新来源：Awesome-CUA 目录第四波扩充 → 436 篇回填候选（queue/2026-11-09-1242，材料 422 abstract_intro + 14 abstract）。上游书目疑点：2308.12345 实为宇宙学论文（错配，已按范围外处理）。
- L1：inc-l1-49..70 二十二批 436/436（exclude 372 / to_l2 64——第四波以范围外经典为主，中位年代 2015-2023）。
- L2：inc-l2-34..37 四批 71/71（to_l2 64 全部 + 漏检抽查 7）。**14 篇 P3/confirmed/to_l3**（2311.05657…2611.09847，逐篇见批次）；19 篇 pending_experiment；12 篇 pending_material；5 篇 P2/confirmed/park；19 篇 exclude。抽查 7 篇漏检 0（1 篇范围改判 + 1 篇优先级纠偏）。
- 漏检抽查：seed=20261111，名额 6（预算 64×10%）+欠账 1.0 补抽，池 418 抽 7。
- to_l3 池：+14 篇 → 今日 Opus 班达标。

## 2026-11-11 每日 Opus 判断（第十三期选题 + C-013-1 落档）

- selection-012 后新增 confirmed P3：14 篇 ≥3 → 第十三期选题。终选 2 篇（2610.37567 Gym-Anything-RT 实时时钟塌缩 / 2611.08496 MobiInfer 分阶段解码不降成功率），各第 3 次渲染过视觉 QA；第 3 席空缺。SWEeper/PPTArena/AndroidGen 同题去重等 12 篇落选。见 selection-013.md。累计 42 张。
- Correction C-013-1（2602.03798 FullStack-Agent P3 依据为 API 判列、GUI 判列仅降 0.9–5.4）已退回 Sol 修订：**P3→P2、q3→incremental、q4→partial、pending_experiment/park**（保留 B 类 GUI 交互验证组件收录；K12→NA、K16→partial）。原记录保留。

## 2026-11-12 06:17 巡检班（GitHub 查新）

- 查新来源：Awesome-CUA 更新 → 2 篇（queue/2026-11-09-1751，材料 2/2 abstract_intro）；inbox 空（收集端 11-09 仅覆盖 RSI/Embodied）。
- L1（小批快通道）：inc-l1-71 2/2——2609.35889（第三方代码审计）、2611.06866（GH/CI 日志数据集）均 out_of_scope；无 to_l2，无 L2。
- to_l3 池：维持（selection-013 后余量 + 备选）。

## 2026-11-10 14:17 巡检班（GitHub 查新 + arXiv 限流处置）

- 查新来源：Awesome-CUA 更新 → 21 篇（queue/2026-11-10-0648，材料 21/21 abstract_intro；入库经 6 次退避重试成功）；inbox 空。
- L1：inc-l1-72 21/21（to_l2 4，out_of_scope 17）。
- L2：inc-l2-39 4/4：**1 篇 P3/confirmed/to_l3**（2601.15808）；3 篇 pending_experiment/park（层级/成本归因、探索信息隔离、GUI 等精度效率待补）。改判 2 篇。
- 漏检抽查：名额 0（预算 4×10%），欠账 ~0.3+0.4→~0.7 滚存（池可用）。seed=20261113。
- to_l3 池：+1。

## 2026-11-10 20:17 巡检班（GitHub 查新·Awesome-CUA 回填第五波）

- 查新来源：Awesome-CUA 目录第五波扩充 → 282 篇回填候选（queue/2026-11-10-1213，材料 273 abstract_intro + 9 abstract）。上游误链新增 1 处：2412.09535（随机图数学论文）。
- L1：inc-l1-73..87 十五批 282/282（exclude 249 / to_l2 33）。
- L2：inc-l2-40/41 两批 36/36（to_l2 33 全部 + 漏检抽查 3）。**11 篇 P3/confirmed/to_l3**（2110.08653…2611.11971，逐篇见批次）；10 篇 pending_experiment；4 篇 pending_material；3 篇 P2/confirmed/park；8 篇 exclude。抽查 3 篇误排纠正 0。改判合计 13 篇。
- 漏检抽查：seed=20261114，名额 3（预算 33×10%）+欠账 0.7 补抽 0，池 630 抽 3。
- to_l3 池：+11 篇。2611.11971 发布时间/版本来源待核（L2 备注）。

## 2026-11-12 每日 Opus 判断（第十四期选题）

- selection-013 后新增 confirmed P3：12 篇 ≥3 → 第十四期选题。终选 3 篇（2611.11971 harness/后端防御差异 / 2206.11795 VPT——mine_human_screen_videos 主卡首张，18 张主卡全覆盖 / 2403.08140 BAGEL 自标注探索），各 4–5 轮渲染后过视觉 QA；2611.11971 身份核验为真实 v1（2026-11-09）。无 correction（三篇 L2 备注收窄已记 selection-014.md）。见 selection-014.md。累计 45 张。

## 2026-11-11 14:17 巡检班（GitHub 查新）

- 查新来源：Awesome-CUA 更新 → 1 篇 2611.02430（queue/2026-11-11-1149，材料 1/1 abstract_intro）；三仓 inbox 空。
- L1（单篇快通道）：inc-l1-88 1/1 → **out_of_scope/exclude**（实时语音 groundedness=对话事实一致性，非 GUI grounding，无 CUA 操作面）；L2 按条件未执行。
- to_l3 池：维持。

## 2026-11-13 08:43 每日 Opus 判断

- selection-014 后新增 confirmed P3：0 篇 <3 → 跳过（sel-014 已读文处理全部候选；隔夜收集 +18 待 12:17 巡检班）。

## 2026-11-13 12:17 巡检班

- 新增：5 篇（inbox/2026-11-11-1323，queue/2026-11-11-1750，材料 5/5 abstract_intro）。
- L1：inc-l1-89 5/5（全 to_l2）。L2：inc-l2-43 5/5。**1 篇 P3/confirmed/to_l3**（逐篇见批次）；14326 pending_material（缺关键附录，probe/测试隔离待核）；13457、14256 pending_experiment。
- 漏检抽查：名额 1（预算 5×10%）但池可用 0 → 欠账 ~0.7+0.5→~1.2 滚存。seed=20261116。
- to_l3 池：+1。

## 2026-11-14 08:43 每日 Opus 判断

- selection-014 后新增 confirmed P3：1 篇（2611.12918）<3 → 跳过。

## 2026-11-13 20:17 巡检班（GitHub 查新）

- 查新来源：Awesome-CUA 更新 → 7 篇（queue/2026-11-13-1151，材料 6 abstract_intro + 1 abstract）；三仓 inbox 空。
- L1：inc-l1-90 7/7（to_l2 5，exclude 2）。L2：inc-l2-44 6/6（含补抽 2507.11527，欠账 1.2 清偿 1，余 ~0.2）。改判 1 篇 P3→P2（15097 待材料）。**2 篇 P3/confirmed/to_l3**（16107/16693）；15097 pending_material、16744 pending_material（缺 judge 与 Web 动作评分协议）、14766 pending_experiment。抽查 2507.11527 漏检改判 0。
- 漏检抽查：seed=20261117。to_l3 池：+2。

## 2026-11-15 每日 Opus 判断（第十五期选题 + C-015-1 落档）

- selection-014 后新增 confirmed P3：3 篇 ≥3 → 第十五期选题。终选 2 篇（16107 无障碍树标注债语料审计 / 16693 MobileProbe 注入漏测率，4 处口径收窄记入 SOURCE.md），各 3/4 轮渲染后过视觉 QA。见 selection-015.md。累计 47 张。
- Correction C-015-1（12918 IntentTwin 泄露主张仅自建构造成立、表 5 方法缺失）落档：**P3→P2、q1→asserted、q2→unknown、q4→partial、pending_material/to_l2 留队**。原记录保留。

## 2026-11-15 12:17 巡检班

- 新增：5 篇（inbox/2026-11-13-1322，queue/2026-11-13-1750，材料 5/5 abstract_intro）。
- L1：inc-l1-91 5/5（全 to_l2）。L2：inc-l2-45 5/5。**2 篇 P3/confirmed/to_l3**（15600/16816）；3 篇 park（16961 缺同预算路由对照、17007 缺个性化独立实验、17167 缺 §3.3 与附录）。
- 漏检抽查：名额 1（预算 5×10%）池可用 0 → 欠账 ~0.2+0.5→~0.7 滚存。seed=20261118。
- to_l3 池：+2。

## 2026-11-14 14:17 巡检班（GitHub 查新）

- 查新来源：Awesome-CUA 更新 → 2 篇（queue/2026-11-14-0549，材料 2/2 abstract_intro）；三仓 inbox 空。
- L1（小批快通道）：inc-l1-92 2/2——1810.02890（自动驾驶仿真/真车）、2510.06135（搜索工具网页检索）均 out_of_scope；无 to_l2，无 L2。
- to_l3 池：维持。

## 2026-11-14 20:17 巡检班（GitHub 查新）

- 查新来源：Awesome-CUA 更新 → 1 篇 2608.18050（queue/2026-11-14-1148，材料 1/1 abstract_intro）；三仓 inbox 空。
- L1（单篇快通道）：inc-l1-93 1/1 → **out_of_scope/exclude**（混合格式文件工作区评测，无 GUI/浏览器操作面）；L2 按条件未执行。
- to_l3 池：维持。

## 2026-11-16 08:43 每日 Opus 判断

- selection-015 后新增 confirmed P3：2 篇（15600/16816）<3 → 跳过。

## 2026-11-15 14:17 巡检班（GitHub 查新）

- 查新来源：Awesome-CUA 更新 → 1 篇 2509.12159（queue/2026-11-15-0549，材料 1/1 abstract_intro）；三仓 inbox 空。
- L1（单篇快通道）：inc-l1-94 1/1 → **out_of_scope/exclude**（EfficientUICoder 截图→HTML/CSS 代码生成，无 GUI 操作闭环）；L2 按条件未执行。
- to_l3 池：维持 2。

## 2026-11-17 08:43 每日 Opus 判断

- selection-015 后新增 confirmed P3：2 篇（15600/16816）<3 → 跳过。

## 2026-11-16 14:17 巡检班（GitHub 查新）

- 查新来源：Awesome-CUA 更新 → 2 篇（queue/2026-11-16-0549，材料 2/2 abstract_intro）；三仓 inbox 空。
- L1（小批快通道）：inc-l1-95 2/2——2602.20196（工具网关/API 授权治理）、2610.04975（结构化工具域动态子目标授权）均 out_of_scope；无 to_l2，无 L2。
- to_l3 池：维持 2。

## 2026-11-16 20:17 巡检班（GitHub 查新）

- 查新来源：Awesome-CUA 更新 → 4 篇（queue/2026-11-16-1149，材料 4/4 abstract_intro）；三仓 inbox 空。
- L1（小批快通道）：inc-l1-96 4/4——17955/18514/18516 to_l2（P3/pending_method），18562 out_of_scope（真机操作）。
- L2：inc-l2-50 3/3——**1 篇 P3/confirmed/to_l3**（18516 StreamEmbed，范围收窄为指定硬件视觉索引吞吐瓶颈）；17955 pending_material（judge 校验附录缺）、18514 pending_material（缓存截断缺 probe/主实验）。
- to_l3 池：2 + 1 = 3 篇 ≥3 → 明晨 Opus 班达标。

## 2026-11-18 每日 Opus 判断（第十六期选题）

- selection-015 后新增 confirmed P3：3 篇 ≥3 → 第十六期选题。终选 2 篇（16816 OMA 长度控制负结果 / 18516 StreamEmbed 吞吐瓶颈，口径严格收窄），各重做一次后过视觉 QA；MemCredit 编辑排除（WebShop 复核细节/不确定性不足），不改 L2。无 correction。见 selection-016.md。累计 49 张。
- 执行模型记录：本起为 gpt-6-astra（fable 槽，2026-11-16 配置替代 claude-opus-5-5），已如实记入 selection-016.md。

## 2026-11-17 14:17 巡检班（GitHub 查新）

- 查新来源：Awesome-CUA 更新 → 1 篇 2607.27294（queue/2026-11-17-0549，材料 1/1 abstract_intro）；三仓 inbox 空。
- L1（单篇快通道）：inc-l1-97 1/1 → P3/high/to_l2。L2：inc-l2-51 1/1 → P3/q4=partial/pending_material/park（缺浏览器执行证据与危害分项统计，68% unsafe≠实际危害完成率）。
- to_l3 池：维持 0（上次 selection 后）。

## 2026-11-17 20:17 巡检班（GitHub 查新）

- 查新来源：Awesome-CUA + GUI-Agents-Paper-List 更新 → 5 篇（queue/2026-11-17-1149，材料 5/5 abstract_intro）；三仓 inbox 空。
- L1（小批快通道）：inc-l1-98 5/5（全 to_l2）。L2：inc-l2-52 5/5。**3 篇 P3/confirmed/to_l3**（18747 VEX / 20488 EVIDENT / 20772 DroidPrefill，口径均严格收窄）；20753 P3/pending_material（控制器与权限消融缺失）；18715 P2/pending_experiment。改判 1 篇 P2→P3（18747）。
- to_l3 池：0 + 3 = 3 篇 ≥3 → 明晨 Opus 班达标。

## 2026-11-19 每日 Opus 判断（第十七期选题）

- selection-016 后新增 confirmed P3：3 篇 ≥3 → 第十七期选题。终选 3/3（18747 VEX / 20488 EVIDENT / 20772 DroidPrefill，口径均按 L2 收窄呈现），各重做一次后过视觉 QA；无实质 correction；定位勘误 C-017-E1（DroidPrefill 全系统比较应引 Table 1）记录待下轮复核。见 selection-017.md。累计 52 张。执行模型 gpt-6-astra（fable 槽）。

## 2026-11-20 00:17 巡检班

- 新增：7 篇（inbox/2026-11-17-1311 3 篇 + GitHub 查新 4 篇；queue 1750/1810 合并为 inc-l1-99，材料 7/7 abstract_intro）。staging 期间合并 TSV 首版混入 tail 多文件头标记，已用 python 清理重写（7 行干净数据，agent 收到更正通知后按 7 篇处理）。
- L1：inc-l1-99 7/7（to_l2 3，out_of_scope 4）。L2：inc-l2-53 3/3——3 篇均 park（20145 缺同信息归因对照、18655 缺 Web 校准与风险-覆盖实验、21072 pending_material 版本冲突+GUI 机制不足）。改判 0。
- to_l3 池：维持（selection-017 后为 0）。

## 2026-11-18 06:17 巡检班

- 新增：112 篇（GitHub 查新，queue/2026-11-18-0819，材料 95 abstract_intro + 17 abstract）。ingest 前置发现一处 id 笔误（2603.101165）已当坏行忽略；l1_check 检出 2611.10843 q1_basis 非法枚举 measured_cited，已改为 measured_cited_unchecked 后复验通过。
- L1：inc-l1-100 112/112（assessed 9 全 to_l2，out_of_scope 103——100 篇旧文系 Awesome-CUA 维护者倾倒噪音 + 3 篇 CUA 邻近无 GUI 操作面）。L2：inc-l2-54 10/10（9 新 + 1 抽查 2406.09246 维持 exclude）。**2 篇 to_l3**：2611.11306 ScrapeBench（P3/confirmed）、2510.11977 HAL（P3/confirmed）；6 park（5 pending_experiment + 2603.12266 pending_material 缓存截断）；1 改判 q2（2611.06254 new_bottleneck→open_failure，q2_prior=HAL）。
- to_l3 池：+2。

## 2026-11-18 12:17 巡检班

- 新增：5 篇（GitHub 查新，queue/2026-11-18-1120，材料 5 abstract_intro）。
- L1：inc-l1-101 5/5（assessed 4 全 to_l2，1 OOS——2610.06964 SAGA 仅文本环境）。L2：inc-l2-55 4/4——**4 篇全部 to_l3**（GapLeak 2611.22223、PACT 2611.22591、text-pixels 2611.22722、SEAM 2611.22971，均 P3/confirmed，q4 由 partial 修正为 fits）。
- to_l3 池：+4（累计 6）。

## 2026-11-20 day shift (glm-5.3)
- Pool <3 (only 2510.11977 HAL remaining in 7d window); skipped per SOP.

## 2026-11-20 12:17 patrol (glm-5.3)
- Digest e9200c7 (+2 candidates): ingest 2 → L1 inc-l1-102 (2 to_l2: 24977 CANDID, 25387 TuringSpace)
- L2 inc-l2-56: 2/2 P3/confirmed/to_l3 (both cache-truncated sections noted in biggest_gap)
- 抽查 0 篇（2×10% 取整 0，欠账滚存）
- 池 to_l3 (7d) = 1 + 2 = 3

## 2026-11-22 day shift (glm-5.3)
- Pool (7d) = 1 (<3): only 2510.11977 HAL (editorial-passed twice). Skipped selection-021.

## 2026-11-28 补班（会话 11-23～11-28 中断；执行模型 glm-5.4[1m]）

- 入库 26 篇（inbox/2026-11-19-1315 未入库部分 8 + 11-24-1315 8 + 11-26-1308 10），corpus 4228→4254，queue/2026-11-28-1416；L1 材料 25 abstract_intro + 1 abstract。
- refs/lists 查新：差分脚本 id 过滤正则自 11-19 起写错恒为空，本班修正后重算，无未入库 id。
- L1 inc-l1-103（26 篇：to_l2 21 / park 2 / exclude 3——无 GUI 操作面：2611.24697、23716、27046）。
- L2 inc-l2-57（14）/ 58（12）：to_l3 11、park 11、to_l2 4。L2 推翻 L1：2611.23917、2611.28947、2611.31522 P3→P2；2611.31962 P2→P1；抽查篇 2611.24115 P1→P2（L1 称"缺网页实验"有误，§4.2 有闭环受控实验，但未到 P3）。
- 遗留 high 判定有误：2611.20488、2611.20753、2611.20772 实际已在 inc-l2-52 做过 L2（L1 合并批 inc-l1-98 后改写，按批文件 mtime 判"最新记录"把它们误当成未做），本班在 inc-l2-57 重复深核；20488、20772 维持 to_l3（均已发布），20753 由 park 改判 to_l3。队列脚本已改为"是否存在任何 L2 记录"判定。
- 补材料复核 inc-l2-59（20753、20772）、inc-l2-60（2611.30962）：读未截断全文（research/fulltext/<pid>.full.txt，本地）后均 P3/confirmed/to_l3。
- 本班 L2 终态（26 篇）：to_l3 14、park 11、to_l2 1（2611.32332 无 HTML 版仅摘要）；其中 20488、20772 已发布，新增可选题 12。
- 漏检抽查：seed 20261128，名额 2，池 2，抽中 2611.24115、2611.30983（均无 P3 漏检）。
- 当日池 to_l3（7 天窗口）= 12；老积压 99。

## 2026-12-01 patrol + day shift (glm-5.4[1m])
- Digest 91f28da (+16 candidates): ingest 16 → corpus 4254→4270 (queue/2026-12-01-1406); L1 inc-l1-104 16/16 (14 to_l2, 1 park 38462 vertical_port P1, 1 OOS 41879 综述)
- L2 inc-l2-61 (7): 0 to_l3; 35786/36290/36377/36988 P3/pending_experiment/park (架构 vs 数据未分离、离线评测、单次运行、SCM 未量化); 35506/35635 P3/pending_method/park (评分/匹配小节截断); 35800 P2/needs_material
- L2 inc-l2-62 (8): 3 P3/confirmed/to_l3 (38080 VAD-Bench, 39728 CommitJIT, 41659 ScreenSpot-Efficiency/H-GATE); 39550 P3→P2/incremental (6.4→43.0 是相对无 SFT 基座); 38462 audit 维持 P1/park; 39246/41263/41444 park
- 抽查 seed 20261201 → 2611.38462 维持 P1/park，无漏检
- Day shift selection-024: 2611.34466 EgoUseBench 发布 (C-023-1 收窄口径；ready 66→67)

## 2026-12-02 patrol + day shift (glm-5.4[1m])
- Digest 9780416 (+7 candidates): ingest 7 → corpus 4270→4277 (queue/2026-12-02-1448); L1 inc-l1-105 7/7 (6 to_l2, 1 park 00173 vertical_port P1)
- L2 inc-l2-63 (7): 0 to_l3; 00870 HybridSpec P3→P2/incremental (Q4 partial); 00985 Manina P2→P1/vertical_port (C05 本身 screenshot-only); 02298 WebRelay P3/pending_material/park (judge 人工核对与迁移表未缓存); 00802 WDM P3/pending_experiment/park (全离线轨迹审计); 01720 PéPITE P2/park (Q4 fits); 02456 InSite-Bench P3→OOS/exclude (无截图感知面，Bash+外部 API)
- 抽查 seed 20261202 → 2612.00173 维持 P1/park，无漏检
- Day shift selection-025: 38080/39728/41659 发布 (ready 67→70); C-025-1 (41659 最佳模型 Acc 18.4→42.2)、C-025-2 (39728 升级率 88.5%→86.5%) 修订落档

## 2026-12-03 patrol + day shift (glm-5.4[1m])
- Digest 9c8ed3d (+4 candidates): ingest 4 → corpus 4277→4281 (queue/2026-12-03-1345); L1 inc-l1-106 4/4 (全 to_l2)
- L2 inc-l2-64 (4): 0 to_l3; 02758 AgOS P3→P2/incremental/pending_material (三臂不能隔离路由器, 遥测为 motivational); 02927 CUAnything P3/pending_material/park (Q1 升 measured_own; 配对差距被步数上限混淆, 回放指标未缓存); 04357 GPL P3/pending_experiment/park (头条模型无同数据 SFT 对照); 02762 SparseGUI P2/park (非 vertical_port: 冻结骨干+复用索引器有消融, 但 DSA 未作基线)
- 抽查 floor(10%×4)=0，池 0
- Day shift selection-026: 0 发布 (5 篇连续五期落选, 理由复核成立); C-026-1 (32649 ICLWorld facts 机器人 Avg 26.0/28.0) 修订落档

## 2026-12-04 patrol + day shift (glm-5.4[1m])
- Digest 10ad494 (+5 candidates): ingest 5 → corpus 4281→4286 (queue/2026-12-04-1345); L1 inc-l1-107 5/5 (全 to_l2)
- L2 inc-l2-65 (5): 2 P3/confirmed/to_l3 (05569 SPACE See-Plan-Act 信用分配, 05190 Afterglow VEP 后门检测); 06078 HealthOpsBench P3→P1/vertical_port (模拟应用+检查器只换领域); 06285 FireAnt P3/pending_material/park (API 未暴露信息无完成路径, 端侧数字未缓存); 05094 FoveaFocus P2/park
- 抽查 floor(10%×5)=0，池 0
- Day shift selection-027: 0 发布 (5 篇连续六期落选); C-027-1 (29268 AdaptiveVPI q3_loss 仅 WARD 放行) 修订落档; 单席建议五篇转 park 并记回池触发条件（待总控执行）
- 采纳 selection-027 池子评估：五篇连续六期落选候选（32649/30962/20753/29268/34232）转 park、priority high→medium，P3/confirmed 与 q1–q4 不变，回池触发条件写入各条 revision_note（.full.txt 入库 / 新版本 / 族占比阈值）

## 2026-12-05 day shift (glm-5.4[1m])
- Pool (7d) = 2 (<3): only 2612.05569 SPACE / 2612.05190 Afterglow (both 12-04 L2). Skipped selection-028; no agent dispatched.

## 2026-12-06 day shift (glm-5.4[1m])
- Pool (7d) = 2 (<3): only 2612.05569 SPACE / 2612.05190 Afterglow (12-04 L2; no new collect 12-05/12-06). Skipped selection-028; no agent dispatched.

## 2026-12-07 patrol + day shift (glm-5.4[1m])
- Digest 432ab25 (+6 candidates): ingest 6 → corpus 4286→4292 (queue/2026-12-07-1345); L1 inc-l1-108 6/6 (5 to_l2, 1 park 07418 vertical_port P1)
- L2 inc-l2-66 (6): 2 P3/confirmed/to_l3 (07265 Confidently Wrong verifier 审计, 07560 CORA 独立修复 agent); 07271 MobileWorld-Safety P3/pending_experiment/park (语义验证器未对人工标注); 07418 PACE P1→P2/open_failure (抽查篇, LFS 有受控对照; 仍 park); 06972 P2/pending_material/park; 07780 P3→P2/incremental/park (与 Kodandaram 2026a 重叠, 是否 prior_solved 待 2026a 原文)
- 抽查 seed 20261207 → 2612.07418 改判 P1→P2（未升 L3）
- Day shift selection-028: 0 发布 (当日池 2 < 3, 跳过)

## 2026-12-08 patrol + day shift (glm-5.4[1m])
- Digest 0cd1a0c (+7 candidates, 2 updates): ingest 6 → corpus 4292→4298 (queue/2026-12-08); L1 inc-l1-109 6/6 (全 to_l2)
- L2 inc-l2-67 (6): 1 P3/confirmed/to_l3 (11116 ClickWise 拒答训练的 GUI 模型 Missing 拒答 41.9% vs Blocked/Disabled ≈0%, Ground-then-Judge 同模型二次调用 15.3→48.0); 11711 ADM P3/pending_material/to_l2 (Fig. 4 同数据对照未缓存); 08483 DeepWork P3/pending_material/to_l2 (检查器双向校验、§5/§7/§8 未缓存); 11614 WebArena-Drift/MemoryRepair P3→P2/incremental/park (修复增益与仅删陈旧记忆几乎相同); 08556 GUI-Geass P2/park (headline −40% token 不含选择器, 含后 −27~−39%); 08451 EffiMem P2/pending_experiment/park (录屏回放非闭环, 完成度 7.5–10% 地板)
- 抽查 floor(10%×6)=0，池 0
- Day shift selection-028 (a7c4696): 07265 Confidently Wrong / 07560 CORA / 05190 Afterglow 发布 (ready 70→73); 05569 SPACE 落选 (与在库 PACT 同轴, 回池触发已写入); C-028-1 (05190, d296631) / C-028-2 (07560, f03fcf7) 修订落档

## 2026-12-09 patrol + day shift (glm-5.4[1m])
- Digest bcfb2c9 (+4 candidates, 3 updates): ingest 3 → corpus 4298→4301 (queue/2026-12-09-1344); L1 inc-l1-110 3/3 (全 to_l2)
- L2 inc-l2-68 (3): 1 P3/confirmed/to_l3 (12163 LookAgain-CUA 观察边界: 成功率增益约半来自交互式 RL, 省调用 −31%/成本 −46% 全来自边界监督; RL 任务为 CUA-Gym 合成任务非 OSWorld 题); 13085 WebLinker P2/park (建图站点与评测同批, 基线同环境受控+人工审计); 12383 Forth-and-Back P2/park (归因未对人工根因验证, 此前已有 Who&When 等失败归因工作)
- 材料: 三篇 core; L2 席对 12163/13085/12383 的 §2/§4.3/附录经 arXiv HTML 在线补读（未写缓存, 已记入 biggest_gap）
- 抽查 floor(10%×3)=0，池 0

## 2026-12-10 patrol + day shift (glm-5.4[1m])
- Digest 3f1f2cd (+5 candidates): ingest 5 → corpus 4301→4306 (queue/2026-12-10-1344); L1 inc-l1-111 5/5 (全 to_l2)
- L2 inc-l2-69 (5): 3 P3/confirmed/to_l3 (14401 Safety Gates 同分布风险保证 500 次校准抽样、偏移下失效已量化; 15112 What You Type Is What Leaks 通道/观察者诊断隔离, Rule 1 只关模型用户通道、服务器通道须 Rule 2; 04217 ShellOrScreen 提醒臂 44.0% vs 事实 67.9% vs 真意 82.2%——缺口在情境事实与用户真意而非操作界面); 14921 SG-GRPO P2/park (零信号 72.0→88.2%, 增益中等、全离线); 14957 Whose Efficiency Counts P3→P2/incremental/park (scale/profile 分解仅为 reciprocal-duration 型恒等式)
- 抽查 floor(10%×5)=0，池 0
- Day shift selection-029: 当日池 3 篇 (12163/11116/05569), 进行中

## 2026-12-11 patrol + day shift (glm-5.4[1m])
- Digest 3d78280 (+3 candidates, 1 update): ingest 2 → corpus 4306→4308 (queue/2026-12-11-1414); L1 inc-l1-112 2/2 (全 to_l2)
- L2 inc-l2-70 (2): 2 P3/confirmed/to_l3 (15715 ProvDOM 收益归因到按 provenance 执行而非相关性过滤; 标准防御只对比 UCM、无针对防御本身的自适应攻击, 样本小且分母反推; 16433 截图 vs 文本记忆基准审计 归因对照基本把轨迹上下文与条目像素分开; 只有一名标注者); 入库遇 arXiv 429 并行三仓重试 9 次均失败 → 改串行+长退避后通过
- 抽查 floor(10%×2)=0，池 0
- Day shift selection-030: 当日池 4 篇 (14401/15112/04217/05569), 进行中

## 2026-12-12 patrol + day shift (glm-5.4[1m])
- 12-11 18:17 → 12-12 06:17 四班无 collect 提交、差分 0; inbox_unique=108, corpus 4308
- 当日池 2 篇 (15715 ProvDOM / 16433 截图 vs 文本记忆审计, 均 12-11 新进) <3 → 日班跳过; 两篇留池, 明日仍可在 7 天窗口内

## 2026-12-13 patrol + day shift (glm-5.4[1m])
- 12-12 12:17 → 12-13 06:17 四班无 collect 提交、差分 0; inbox_unique=108, corpus 4308
- 当日池 2 篇 (15715 ProvDOM / 16433 截图 vs 文本记忆审计, 12-11 新进) <3 → 日班跳过 (连续第 2 天); 两篇批文件 12-18 滑出 7 天窗口

## 2026-12-14 patrol + day shift (glm-5.4[1m])
- Digest 36ecf11 (+4 candidates, 1 update): ingest 3 → corpus 4308→4311 (queue/2026-12-14-1345); L1 inc-l1-113 3/3 (全 to_l2: 17885 DashWorld P3, 18323 ColorGUI / 17984 PACE P2 封顶)
- 当日池 2 篇 (15715/16433) <3, lead 授权小池编辑 → Day shift selection-031 (770a7ba): 发布 15715 ProvDOM、16433 Screenshot or Text Memory (重做 0), ready 78→80
- L2 inc-l2-71 (3): 17885 DashWorld P3/pending_material/to_l2 (评分机制 change facts E/T 分列 + preservation 分开计分 + Copy input 对照超出换域, 但 §3.6 judge 身份不可见); 18323 ColorGUI P2/park (整包对比无组件隔离, SOP 收益在 ORM 选出的任务上测得且 ORM 标签 ≥40% 假阳性); 17984 PACE P2/pending_experiment/park (无条件 zoom 掉点只靠被引, WSR 仲裁只多 +0.25/+1.04pp)
- 抽查 floor(10%×3)=0, 池 0

## 2026-12-15 → 12-17 outage + recovery (glm-5.4[1m])
- 12-15 06:17 ET 会话 native compaction 后 run_code 工具丢失; 12-15 06:17 → 12-17 06:17 共 12 班巡检 + 2 班日班无法执行; 期间未做任何写操作
- 12-17 08:45 经 REA capture_process_scenario 恢复: ff 拉齐, 差分 fresh 11
- 入库 +11 → corpus 4311→4322 (queue/2026-12-17-1353, rc=0); L1 材料已切 inc-l1-114 (11); **L1/L2 提取待子代理能力恢复**; 12-15/16 日班空过, 12-17 日班跳过 (池 0)

## 2026-12-18 patrol + day shift (glm-5.4[1m])
- Digest 94382cc (+6 candidates, 2 updates): ingest 6 → corpus 4322→4328; L1 材料已切 inc-l1-115 (6); L1 提取待子代理能力恢复
- 当日池 0 篇 → 日班跳过

## 2026-12-19 day shift (glm-5.4[1m])
- Digest 8b97efd (+1 candidate, 无 arXiv ID, 差分 0); 当日池 0 → 日班跳过; L1 积压 17 篇待子代理

## 2026-12-20 day shift (glm-5.4[1m])
- 无新 collect; 当日池 0 → 日班跳过; L1 积压 17 篇待子代理

## 2026-12-21 day shift (glm-5.4[1m])
- 无新 collect; 当日池 0 → 日班跳过; L1 积压 17 篇待子代理

## 2026-12-22 day shift (glm-5.4[1m])
- 无新 collect; 当日池 0 → 日班跳过; L1 积压 17 篇待子代理

## 2026-12-24 day shift + patrol (glm-5.4[1m])
- Digest 0be521a (+22, 12-23) + 8dd8fe6 (+8, 1 update, 12-24): ingest 23 → corpus 4328→4351; L1 材料已切 inc-l1-116 (23); 当日池 0 → 日班跳过; L1 积压 40 篇待子代理 (subagent/bash 绑定仍缺)

## 2026-12-25 day shift + patrol (glm-5.4[1m])
- Digest 96e4c00 (+6 candidates, 2 updates): ingest 6 → corpus 4351→4357; L1 材料已切 inc-l1-117 (6); 当日池 0 → 日班跳过; L1 积压 46 篇待子代理 (subagent/bash 绑定仍缺)

## 2026-12-26 day shift (glm-5.4[1m])
- 无新 collect; 当日池 0 → 日班跳过; L1 积压 46 篇待子代理 (subagent/bash 绑定自 12-15 缺失, 第 12 天)

## 2026-12-27 day shift (glm-5.4[1m])
- Digest; 当日池 0 → 日班跳过; L1 积压 46 篇待子代理 (subagent/bash 绑定自 12-15 缺失, 第 13 天)

## 2026-12-28 day shift + patrol (glm-5.4[1m])
- Digest b52f0fc (+4 candidates, 均无 arXiv ID, 差分 0); 当日池 0 → 日班跳过; L1 积压 46 篇待子代理 (subagent/bash 绑定自 12-15 缺失, 第 14 天)

## 2026-12-29 day shift + patrol (glm-5.4[1m])
- Digest 7be35e5 (+10 candidates, 2 updates): ingest 8 → corpus 4357→4365; L1 材料已切 inc-l1-118 (8); 当日池 0 → 日班跳过; L1 积压 54 篇待子代理 (subagent/bash 绑定自 12-15 缺失, 第 15 天)

## 2026-12-30 day shift + patrol (glm-5.4[1m])
- Digest 6cc6eb4 (+3 candidates, 3 updates): ingest 2 → corpus 4365→4367; L1 材料已切 inc-l1-119 (2); 当日池 0 → 日班跳过; L1 积压 56 篇待子代理 (subagent/bash 绑定自 12-15 缺失, 第 16 天)

## 2026-12-31 day shift + patrol (glm-5.4[1m])
- Digest b4d4085 (+10 candidates, 1 update): ingest 9 → corpus 4367→4376; L1 材料已切 inc-l1-120 (9); 当日池 0 → 日班跳过; L1 积压 65 篇待子代理 (subagent/bash 绑定自 12-15 缺失, 第 17 天)

## 2027-01-01 day shift + patrol (glm-5.4[1m])
- Digest 91dfd83 (+8 candidates, 1 update): ingest 8 → corpus 4376→4384; L1 材料已切 inc-l1-121 (8); 当日池 0 → 日班跳过; L1 积压 73 篇待子代理 (subagent/bash 绑定自 12-15 缺失, 第 18 天)
