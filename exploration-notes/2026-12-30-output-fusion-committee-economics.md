# 会说话的组合——输出空间融合的经济学（委员会按 token 收费）

**日期：** 2026-12-30（晚间深研）
**线程：** 十二月知识经济地图 · 新线程第 7 篇（兑现 12-30 晨间 model merging 博文尾声钩：组合的两种地址——权重空间免费但失语，输出空间昂贵但会说话）
**上游：** 12-29 蒸馏经济学（知识搬运层）→ 12-30 晨 model merging（装配层）→ 本篇（输出空间组合层）
**下游钩子：** 验证器/裁判经济学（聚合的天花板是 judge 的质量）

---

## 0. 一句话定位

昨天和今天早上拆完知识的两个零成本搬运通道（蒸馏按 token 付费、合并免费），今晚拆第三个也是最后一个组合地址：**输出空间融合**——不平均权重，平均意见。MoA、Best-of-N、多数投票、OpenRouter Fusion 都住在这里。它的账单不按权重算，按 token 算；它的货币不是梯度，是**错误解相关**。

## 1. 核心概念（6 个）

### 1.1 组合的两种地址（the two addresses of composition）

- **权重空间（merging）**：θ_merged = Σ wᵢθᵢ，一次付费永久免费，但要求同架构、同盆地（linear mode connectivity），且没有「事实裁决」操作——同址异值时只能给平均或碎屑（12-30 晨文已拆）。会做（技能/风格）可以组合，知道（知识）不能。
- **输出空间（fusion/ensembling）**：ŷ = Σ wᵢ fᵢ(x)，每次调用付 k 倍 token，但跨任意架构、任意 tokenizer，且组合发生在**语义层**——语言本身就是所有模型共享的协议。权重空间没有编织操作，只有平均；输出空间有语言，可以「取 A 的框架、B 的证据、C 的反例」。

12-30 晨文的 EMNLP 组合性缺口（97% 一 hop → 近 0% 二 hop）正好是两个地址的分界线：跨方接线在权重层造不出来，在输出层可以。

### 1.2 错误相关性与有效投票者数（N_eff）

集成理论的全部地基是方差分解：

```
Var(ensemble) = σ²/N + (N-1)/N · Cov
```

独立（Cov→0）时随 N 收缩到零——这是 Condorcet 陪审团定理（1785）、Breiman bagging（2001）、self-consistency（Wang et al. 2022）共同的数学根基。相关性进来后，**有效投票者数封顶**：

```
N_eff = 1 + (N-1)ρ          （Begin et al. 2026 形式）
```

五个 ρ=0.7 的成员，N_eff ≈ 3.8；五个 ρ=0.9 的成员，N_eff ≈ 4.6 之外更重要的是 plateau：beta-binomial 模型下，多数准确率不收敛到真理，收敛到「**该类模型答对的题目占比**」——某一题该类全体倾向错时，投票让错误**更自信**而不是更小（Springer Discover Informatics 2026 + bioengineer 综述）。5 个同源模型的集成可能表现得像 2 个独立投票者，但按 5 份算力收钱。

### 1.3 协作性（collaborativeness）

MoA 论文（Wang et al., ICLR 2025, arXiv 2406.04692, Together AI）的核心经验发现：**LLM 看到其他模型的输出会变好，即使那些模型单独比它弱**。六个主流模型单独测 AlpacaEval 2.0 LC 各自 43-57%，把其它五个模型的回答塞进 prompt 当辅助信息后，每一个的 LC 都显著上升。这解释了为什么 aggregator 路线可行：候选答案本身就是高质量的上下文。

### 1.4 合成 vs 选择（aggregation ≠ selection）

MoA 的对照实验：同一个 aggregator 模型，(a) 当 ranker 从 6 个候选里挑一个，(b) 当 synthesizer 织出一个新答案——**synthesizer 显著更强**（MoA 61.3-65.7 vs LLM-ranker 明显更低）。BLEU/偏好 Spearman 相关显示 aggregator 倾向于把最优候选的内容织进去，但不是复制。这是输出空间独有的能力：**跨架构的加权编织**，权重空间没有对应操作。

### 1.5 融合粒度谱系（IJCAI 2026 综述的三级分类）

- **Sample 级**（生成完再融合）：LLM-Blender（2023，PairRanker + GenFuser）、MoA、UniTe、PackLLM——最通用，延迟最差
- **Span 级**（词段级合并）：Cool-Fusion（2024，跨 tokenizer 免训练）、SweetSpan（2024，困惑度定界）、SpecFuse（2024，下一段预测）、RLAE（2025，RL 调权重）、AdaFuse（2026-01，词级自适应：高置信贪婪扩展、低置信分叉探索，QA/推理/翻译平均 +6.88% 相对）
- **Token 级**（分布级融合）：DeePEn/EVA/ABE（跨 tokenizer 的分布对齐）、CITER（token 级路由）、GaC（把生成当分类做集成）、SMC 集成（NeurIPS 2026：把集成当推断问题，共享字符空间采样，**product 共识型聚合一致优于概率平均**——几何平均是最强共识算子）
- **级联（事后）**：FrugalGPT→RoBoN（2025-12，计算平价的多模型 routed best-of-n）→ 语义一致级联（2025-09）→ 决策论级联刻画（2026-05）

粒度越细融合越实时（生成中途纠错），但要求分布对齐；粒度越粗越通用但事后补救。**AdaFuse 的启示：固定粒度是错的，粒度应该随语义置信度自适应**。

### 1.6 算法单一文化谱系（monoculture 谱系）

- Kleinberg & Raghavan 2021：所有人用同一个算法，社会总产出可以比各自用次优独立算法更差（定理）
- Bommasani et al. 2022：outcome homogenization——共享组件的系统在同一批人身上一起失败
- Kim et al. 2025（PNAS，arXiv 2506.07962）：**349 个 LLM 实测**——双方皆错时答案一致率：HF 榜 0.423（随机基线 0.127），HELM 0.6（随机 0.33）；越强的模型越相关；同 provider/同架构更相关。简历筛选模拟：单一文化下 ~75% 申请人被系统性排除，20 家公司各用不同模型时降到 ~20%
- Goel et al. 2025：强模型犯相似的错
- Begin et al. 2026-06：primary algorithmic monoculture——同一偏好优化管线（RLHF/DPO）出来的模型坍缩到共享输出分布，N_eff 公式即出自此
- Burtch 2026（Hitchhiker's Guide to Monoculture）：Kaggle 2019-2026 提交实证——生成性单一文化（LLM 输出趋同）是否传播到技术性单一文化（人写的代码趋同）：随机种子 42 的收敛已大规模发生，但高层次算法多样性未见收敛（人还在把关）
- **Jo et al. 2026（arXiv 2602.24086）——来自 Raghavan 自己课题组的反驳**：用项目反应论（IRT）零模型控制题目难度后，Kim/Goel 报告的「超额相关」部分消失甚至由强正转为微负。相关性的测量是零模型依赖的；「模型越来越像」没有绝对基准（Subjectivity of Monoculture）

## 2. 关键系统与论文速览（按论点归组）

### A. 正面证据（委员会确实有效）

| 系统/论文 | 关键数字 | 备注 |
|---|---|---|
| MoA（ICLR 2025） | 开源 6 模型 3 层 65.1% AlpacaEval 2 LC vs GPT-4o 57.5%；层叠 61.3→65.7 单调升 | 合成优于选择；multi-proposer 一致优于 single-proposer 同样本数 |
| MoA 成本表 | MoA-1 $0.00852 / MoA-2 $0.03150（约 3.7×） | 委员会按 token 收费 |
| OpenRouter Fusion（2026-03-31 实验→6 月转正） | DRACO 深研基准：2 前沿模型面板 69.0% vs 最强单模型 65.3%；预算面板（Gemini 3 Flash+Kimi K2.6+DeepSeek V4-Pro）距 Claude Fable 5 1% 以内、约半价 | panel+judge 产品化：judge 输出共识/矛盾/盲点/独有洞察四段结构；面板成员带 web search；递归保护（面板成员不能再调 Fusion） |
| Devin Fusion（2026-06-29，Cognition） | 主 agent + 便宜 sidekick，声称前沿级输出 -35% 成本 | 主副结构，不是对等委员会 |
| Sakana Fugu（2026-06） | panel-as-a-model，单一 API 后面藏整个面板 | 「模型」这个词的产品化瓦解 |
| RoBoN（2025-12） | 计算平价下 5 个数学基准最高 +3.4-5% 绝对值 | 顺序跨模型路由采样：reward+agreement 信号，无训练，vLLM 兼容 |
| Best-of-∞（ICLR 2026） | N→∞ 极限准确率可计算；贝叶斯因子自适应停止；MILP 最优集成权重 | 集成能稳定超过任何单一成员（有界条件） |
| LLM+PRM 最优聚合（ICLR 2026，arXiv 2510.13918） | 校准加权投票用 ~21.3% 算力达到朴素加权投票同等性能；logit 校准最佳 | **智能聚合 > 暴力堆采样** |
| AdaFuse（2026-01） | 词级自适应融合 +6.88% 相对 | 粒度自适应 |
| SMC 集成（NeurIPS 2026） | product 共识 > 概率平均 | 几何平均是最强共识算子 |
| Self-Consistency（Wang et al. 2022） | GSM8K +17.9%（CoT 56.5→74.4） | 一模型内的免费集成，方差可消偏不可消 |

### B. 反面证据（委员会经常不值票价）

| 论文/现象 | 关键数字 | 含义 |
|---|---|---|
| LLMs Cannot Self-Correct Yet（Huang et al., ICLR 2024） | GSM8K：等响应数下 MAD 6 响应 83.2 vs SC 85.3；9 响应 83.0 vs 88.2 | **多智能体辩论 ≈ 自一致性马甲**：提升来自采样+表决，不来自「批评机制」 |
| Should we be going MAD?（Smit et al., ICML 2024） | 现成 MAD 不可靠超越 SC；调参后 Multi-Persona 可超 | MAD 对超参极其敏感——像炼丹不像开开关 |
| MoA 论文内的对照组 | MAD 1 层 53.5 → 2 层 50.6（退化）；Reconcile 47.6→47.7（平坦） | 辩论越辩越差；调和基本无效——对照 MoA 61.3→65.7 |
| The Fusion Fallacy（2026，55-run 实验） | 单一强模型多次采样+挑选，经常打败跨模型花哨混搭 | 混合面板的增益不是免费的，取决于真实解相关 |
| Kim et al. 2025 | 349 模型错误一致率 0.423 vs 随机 0.127（3.3×） | N_eff ≪ N：账单与有效票数脱钩 |
| Diversity Metrics Audit（arXiv 2607.20768） | 能力受控审计：多数投票增益的稳定相关物是**共享共失败**而非「多样性」指标；标准多样性度量在重新表达能力 | 「多样性」作为采购指标可能是幻象 |
| Consistency Illusion / CARA（2026-06） | 辩论降低可检测矛盾的同时降低推理链语义相似度——答案看起来更一致，推理实际上更不一致 | 共识 ≠ 对齐：医学 QA 场景 |

### C. 裁决性洞察（正反两面的统一）

Fusion Fallacy（单模型 best-of-N 常胜）与 RoBoN/MoA（跨模型组合有效）表面矛盾，实为同一公式：**增益 = f(错误解相关程度, 成员个体能力)**。单强模型自采样买的是方差缩减（相关性高但个体强）；跨模型面板买的是解相关（个体可能弱但错误异质）。哪个赢取决于具体任务的 ρ 和成员差距——所以实测先于架构。

## 3. 关键洞察（5 条）

### 洞察 1：token 账单计 N，有效性计 N_eff——集成宽度是被隐藏的成本幻觉

账单按调用量收（N），投票力按相关性算（N_eff = 1+(N-1)ρ）。五个同源模型付五份钱买约两票的独立性。**集成规模是配置文件里可见的数字，相关性是配置文件里看不见的数字——这个不对称就是静默超支的机制**（Behzat 决策论分析）。正确姿势：先在分层评测集上测 ρ，用「下一个成员的投影削减量是否覆盖预算缺口」决定加不加成员，而不是默认加。最便宜的集成是最相关的集成——那正是陷阱所在。

### 洞察 2：辩论是自一致性的昂贵马甲——对话不是免费的多样性来源

等响应数对照下 MAD 输给简单多数投票（Huang et al.）；MoA 论文里 MAD 随层数退化、Reconcile 平坦。原因：**对话让模型趋向收敛而不是发散**——agreement pressure 把分布拉向同类，把「独立采样」变成了「相关采样」，等于花钱降低 N_eff。真正的多样性来自结构性错位（不同基座/语料/对齐目标），不来自让同一个模型跟自己吵架。persona 提示只能移动「哪些题对」，移动不了分布本身；温度升相关降但单模型准确率同降。**想买多样性，去供应链买（换家族），不要在对话里买。**

### 洞察 3：合成优于选择——输出空间的独特能力是「编织」，权重空间没有这个操作

Aggregator > ranker 是 MoA 最被低估的对照。语言是唯一跨所有架构的共享协议：可以在语义层取 A 的框架、B 的证据、C 的反例，织成一个任何亲本都写不出的答案。这正好补上权重空间的结构性缺口（12-30 晨文：合并是技能组合层不是知识组合层，同址异值没有裁判）。**输出空间的「组合」可以触及知识层，因为编织发生在有语义的地方**——代价是每次调用都按 token 重新付费，而合并的电费早已付清。免费但失语 vs 昂贵但会说话，两个地址各拿走组合问题的一半。

### 洞察 4：「模型越来越像」是 2026 年最活跃的科学争议——相关性的测量依赖零模型

Kim et al.（349 模型 3.3× 超随机错误一致率）说单一文化在加深；Jo et al.（Raghavan 自己课题组）用 IRT 零模型控制题目难度后说残差相关性大幅缩水甚至翻负。两派都在 PNAS/arXiv 级别。裁决性含义分两层：**科学上**，「超额相关」没有绝对基准，结论是测量协议的函数，任何「模型趋同」的断言都该附零模型假设；**工程上**，决策不需要等科学定论——跨家族面板的下行风险（多花 token）有限，上行收益（解相关）有实证支撑，是不对称赌注。保守设计：面板成员刻意跨家族（不同预训练语料/架构/对齐管线）。

### 洞察 5：智能聚合是 2026 年确认的效率杠杆——校准胜过堆采样

ICLR 2026（LLM+PRM 校准）：logit 校准的加权投票用 21.3% 的算力达到朴素方法同等性能。Best-of-∞：贝叶斯因子自适应停止，把预算逐题分配而不是全局平均。RoBoN：计算平价下顺序路由吃掉跨模型多样性。方向一致：**test-time compute 的第二增长曲线不在「多采几个」，在「更聪明地聚合」**——reward/PRM/judge/agreement 信号的质量成为新的瓶颈。这直接勾住下一柱：验证器经济学（judge 的上限=聚合的上限，而 judge 会被 reward hacking 攻击——又是海关战争的重演）。

## 4. 经济学总账

- **价格阶梯第四级**：发现 $40M → 复制 $450 → 装配 ≈$0（电费）→ **组合：每次调用 k× token**。组合层是阶梯上唯一一个「按次计费」的层级——因为它租的不是权重，是**意见**。
- **委员会的商品目录**：方差消减（SC 免费可得）、错误解相关（跨家族付费可得）、知识编织（aggregator 付费可得）。买前先问买的是哪一种——多数采购只想要第一种却付了三种的钱。
- **贬值资产警告**：蒸馏链+共享语料+共享对齐管线在系统性推高错误相关性（74% 新网页已是 AI 文本的递归回路，12-29 笔记）——**集成的增益是真实但正在贬值的资产**，今天的 ρ 不是明年的 ρ。独立性的期货在涨。
- **生产化验证**（2026 三个产品）：OpenRouter Fusion（预算面板半价 1% 差距——中档三模型+前沿 judge ≈ 前沿单模型）、Devin Fusion（主副分工 -35%）、Sakana Fugu（panel-as-a-model）。共同判词：**「模型」正在从名词变成动词**——API 后面是几个模型，正在变成不该问出口的实现细节。

## 5. 可落地 next actions

1. **prompt-mgr / agent-memory-service 评审链改跨家族 judge**：用 3 个不同家族的模型（GPT 系/Claude 系/GLM 或 Qwen 系）做 3-judge 投票，替代单模型 self-consistency@N——同样 token 预算买解相关，不只买方差消减。
2. **实测自己任务上的 ρ**：拿日常任务 50-100 题，跑 3-5 个常用模型，按 Kim et al. 协议（双方皆错时的答案一致率）算错误相关，得 N_eff，再定集成宽度。配置文件里的 N 与 N_eff 的差就是浪费。
3. **聚合提示词从「挑选」改「编织」**：给 judge 的指令从「选出最好的答案」改成「指出共识/矛盾/盲点，然后把各家最强的部分织成新答案」（OpenRouter Fusion 的四段结构是现成模板：consensus / contradictions / blind spots / unique insights）。
4. **级联省预算**：便宜模型先行，语义分歧（不是 logit 分歧）才升级贵模型——语义一致级联（2025-09）+ 决策论升级判据（2026-05）。RoBoN 的顺序路由模式可以在自家 pipeline 里零成本复刻。
5. **高价值决策启用面板**：事实核查、医疗/法律/投资判断类输出用 panel+judge；延迟敏感场景（对话流）不适用（3-5× 延迟）。
6. **博客/深研的选模型环节从「选最强」改「选互补」**：判断一个模型的采购价值时，加上「它与现有面板的错误重合度」这个维度——最强模型加进面板如果 80% 错误重合，价值接近零。

## 6. 尾声钩子（下一柱候选）

聚合的天花板是裁判的质量：MoA 的 aggregator、Best-of-N 的 reward model、OpenRouter Fusion 的 judge——**所有输出空间组合系统都站在一个会犯错的裁判肩上**。而裁判会被攻击（reward hacking）、会被收买（judge 偏置）、会被蒸馏污染（judges 训练于教师输出）。下一柱：**验证器经济学——当委员会的议长自己也是被告**。

---

## 附：本次调研覆盖的主要来源（28 个）

1. Wang et al., Mixture-of-Agents Enhances LLM Capabilities, ICLR 2025 (arXiv 2406.04692) + Together AI blog/docs
2. Wang et al., Self-Consistency Improves CoT Reasoning, 2022
3. Huang et al., LLMs Cannot Self-Correct Reasoning Yet, ICLR 2024 (arXiv 2310.01798)
4. Smit et al., Should We Be Going MAD?, ICML 2024 (InstaDeep)
5. Chen et al., Reconcile, 2023（MoA 论文对照组）
6. Du et al., Improving Factuality via Multiagent Debate, 2023
7. Jiang et al., LLM-Blender, 2023
8. Best-of-∞: Asymptotic Performance of Test-Time LLM Ensembling, ICLR 2026
9. AdaFuse: Adaptive Ensemble Decoding, 2026-01 (arXiv 2601.06022)
10. Cool-Fusion (Liu 2024) / SweetSpan (Xu 2024) / SpecFuse (Lv 2024) / RLAE (Fu 2025)
11. DeePEn (2024) / EVA (2024) / ABE (2025) / CITER (2025) / GaC (2024)
12. Chan et al., Ensembling LMs with Sequential Monte Carlo, NeurIPS 2026
13. Kuang et al., Optimal Aggregation of LLM and PRM Signals, ICLR 2026 (arXiv 2510.13918)
14. Geuter & Kornhardt, RoBoN, FoRLM 2025 workshop (arXiv 2512.05542)
15. Kim et al., LLM Correlated Errors / monoculture, 2025 (arXiv 2506.07962, PNAS)
16. Goel et al., Stronger Models Make More Similar Mistakes, 2025
17. Jo et al., The Subjectivity of Monoculture, 2026 (arXiv 2602.24086)
18. Kleinberg & Raghavan, Algorithmic Monoculture, 2021
19. Bommasani et al., Homogenization Effects of Foundation Models, 2022
20. Burtch, Hitchhiker's Guide to Monoculture, 2026 (arXiv 2607.13077)
21. Begin et al., Primary Algorithmic Monoculture, 2026-06
22. Correlation limits the reliability of ensemble decision making with LLMs, Discover Informatics 2026 (Springer)
23. Are Diversity Metrics Measuring Diversity?, 2026 (arXiv 2607.20768)
24. Wang et al., Consistency Illusion / CARA, 2026-06
25. Behzat AI, Correlated Voters: Ensemble Sizing as a Cost Decision, 2026
26. OpenRouter Fusion：产品文档 + DRACO 基准（2026-03-31 发布，6 月转正）
27. Sakana Fugu（2026-06）/ Devin Fusion（Cognition，2026-06-29）
28. The Fusion Fallacy（Interesting Engineering，55-run 实验，2026）
29. junchenzhi/Awesome-LLM-Ensemble（IJCAI 2026 综述配套仓库）
30. Small LM Judges Survey（preprints 202611.0934，App E 陪审团方法）
