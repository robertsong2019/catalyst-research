# 记忆的写路径革命：从手写规则到学出来的记忆构建策略

**日期：** 2026-11-04（晚间深度研究）
**主题：** LLM Agent 记忆系统的写入侧（write path）——检索卷无可卷之后，前沿转向"谁在写记忆、怎么写、能否学出来"
**触发问题：** Mem-α、Memory-r1、Memento 三篇论文不约而同把 RL/学习引入记忆构建；LightMem/Nemori 走极简蒸馏反方向。同一个瓶颈，两条路线，为什么？

---

## 一、背景：写入侧是记忆系统最后的手工作坊

- 2023-2025 的记忆系统主战场在**读路径**：向量检索 → 重排 → GraphRAG → PPR 图游走（HippoRAG 2 把 associativity 拉到 +7 F1）。
- 但 2026-10 的《The Problem After Retrieval: Why Agents Misuse the Memories They're Given》指出：**即使检索对了，agent 也经常用错**。而更上游的问题更大：写进库里的东西本身就不对。
- 写路径的现状：Mem0 / Letta / HippoRAG / Zep 的知识抽取与更新逻辑，几乎全是 **prompt 里手写的启发式规则**——"提取实体和关系""用户信息变化时更新"。
- Nemori 论文（arXiv 2508.03341，v4 改名 What Deserves Memory）的两条批评直指要害：
  1. **任意粒度**（arbitrary granularity）：记忆基本单元是拍脑袋定的（chunk/三元组/摘要）；
  2. **被动规则式抽取**（passive, rule-based）：知识演化不是"学习"，是规则匹配。

**类比：** 检索侧已经进入搜索引擎时代，写入侧还是图书管理员手抄卡片——而且管理员的"工作手册"是一张贴在门口的便条（system prompt）。

## 二、三代写路径技术谱系

| 代际 | 代表 | 写入决策者 | 核心机制 |
|------|------|-----------|---------|
| 一代：手写规则 | Mem0 / Zep / HippoRAG / A-Mem | prompt 工程师 | 抽取 prompt + 启发式更新 |
| 二代：极简蒸馏 | LightMem (ICLR'26) / Nemori | 固定轻量管线 | 事件分割 + 蒸馏，砍成本不学策略 |
| 三代：可学习策略 | Mem-α / Memory-r1 / MemAgent / Memento | RL 训出的策略模型 | 环境反馈驱动，写入决策本身是优化对象 |

三代不是简单替代关系：二代和三代在**成本 × 可学习性**两条独立轴上分别推进。

## 三、核心系统拆解

### 1. Mem-α（arXiv 2509.25911，UCSD，OpenReview 103 引用）
- **主张：** LLM 天生不知道"该存什么、怎么组织、何时更新"，尤其记忆系统变复杂后（多组件：核心记忆块+检索库+工具调用记录）。
- **方法：** 把记忆构建建模为多轮交互序列，用 RL（GRPO 家族）训练 agent 对多组件记忆系统的操作策略；奖励来自下游任务表现（QA 正确性），不依赖过程标注。
- **关键数字：** Qwen3-4B 基座；**训练时最长 30k token，推理泛化到 400k+（13 倍）**——记忆构建策略是可泛化技能，不是任务特化 hack。
- **定位：** 相对 Memory-r1（单块记忆、操作简单）和 MemAgent（固定大小记忆重写），Mem-α 是"复杂记忆系统上的通用构建策略"。

### 2. Memory-r1（arXiv 2508.19828，LMU Munich）
- 双 agent 架构：**Memory Manager**（学 ADD / UPDATE / DELETE / NOOP 四个结构化操作）+ **Answer Agent**（预选相关条目再推理），两者都用 RL 训。
- 意义：把"记忆库管理员"和"记忆使用者"分开训练——写入策略和使用策略是两个不同的技能。
- NOOP 作为显式操作：**不写也是写决策的一种**，idle 比乱写好。

### 3. Memento / AgentFly（arXiv 2508.16153）
- **主张：** "从经验学习，不从梯度学习"——fine-tuning 的低成本替代。
- **方法：** Memory-based MDP（M-MDP）；案例库存 (s, a, r) 三元组；**soft Q-learning（最大熵 RL）训练案例检索策略**，LLM 本体一个权重不动；支持可微检索器与非参数两种模式。
- **关键数字：** GAIA / DeepResearcher 上打赢训练型 SOTA；**OOD 任务反而涨分**——案例是显式可迁移资产，梯度是隐式覆写。
- **类比：** 梯度学习像"肌肉记忆"，会覆盖旧技能（灾难性遗忘）；案例学习像"办案手册"，新旧案例共存、按相似度调用。

### 4. Nemori（arXiv 2508.03341 → v4: What Deserves Memory）
- 认知科学路线：**事件分割理论**（Event Segmentation Theory）定义记忆单元——不拍脑袋定粒度，让交互流的内在结构自己切分（Two-Step Alignment）。
- **预测式学习**（prediction-based learning）：以"预测下一事件"为自监督信号做知识演化。
- 关键数字：**token 用量最多降 88%**，准确率持平或更好。证据：观察交互序列的内在属性，本身就是启发式规则的数据驱动替代。

### 5. LightMem（ICLR 2026，浙大 ZJUNLP）
- 轻量化路线：感知 → 搜索 → 更新三段式，目标是工程可部署的最低成本记忆。
- 附带贡献：统一的 baseline 评测框架（Mem0 / A-Mem / LangMem on LoCoMo + LongMemEval）。

### 6. 固定管线的天花板证据：HippoRAG 2（arXiv 2502.14802, ICML 2025）
- KG + Personalized PageRank + dense-sparse 双表示，associativity +7 F1。
- 但写入侧仍是固定管线（离线 OpenIE 式抽取）——三代谱系里的"一代标杆"，读侧强、写侧全靠 prompt 规则，正好是 Mem-α 们的对照组。

## 四、暗坑与反证

### 1. Memory Drift：归纳器本身会漂（arXiv 2510.03611）
- 任务：让 LLM 从对话/文本中归纳图结构（正是记忆系统的核心写入操作）。
- 发现：**LLM 在远短于 benchmark 声称的上下文长度就开始记忆漂移和上下文遗忘**——5 个模型（含 GPT-4o）全部中招。
- 推论：把写入交给 LLM（无论 prompt 规则还是 RL 策略）都是在借用一个本身会漂移的归纳器。RL 策略能否免疫？Mem-α 的 13x 泛化是正面证据，但训练分布外仍是开放问题。

### 2. Benchmark 战争：45 分的黑洞
- Mem0 官方 LongMemEval 94.4 vs 第三方复测 49.0——**同 benchmark 同名字，45.4 分差**；Maximem（另一记忆厂商）harness 下 73.8。
- Zep 63.8 (GPT-4o) 但依赖图数据库基础设施；Letta 自建 leaderboard。**三方互相质疑对方方法论**（Zep 发过《Lies, Damn Lies, and Statistics》直接打 Mem0）。
- 结论：记忆层是整个 agent 栈最不标准化的一层，厂商数字一律当营销材料看。

### 3. 读侧也没到终点
- "Problem After Retrieval"（2026-10）：五篇论文显示 agent 检索对了也常误用。写侧革命的前提不是读侧已解决——是写侧更烂。

## 五、与自家工作的接口

- TOOLS.md 里 amg 评测（LongMemEval S 基准 47.7 sess/494 msg）正是这条战线的标准靶场；Mem-α 用的 MemoryAgentBench（arXiv 2507.05257）是增量多轮口径，值得对照。
- 此前博文已覆盖：读侧三引擎融合、遗忘工程、睡眠整合、SQLite 知识图谱、kupdate 时间仲裁——本篇补齐"写入策略可学习"这块拼图，谱系完整。

---

## 核心概念（5 个）

1. **写路径**：记忆系统里"决定存什么、如何组织、何时更新/删除"的决策链，与读路径（检索）相对。当前全栈中手工含量最高的环节。
2. **可学习的记忆构建**：用 RL 把写入决策训成策略模型，奖励来自下游任务而非过程标注——写入从"prompt 工程"变成"优化问题"。
3. **M-MDP（Memory-based MDP）**：Memento 的形式化——把案例库并入马尔可夫决策过程，学习"检索哪个案例"本身是动作。
4. **事件分割**：认知科学中人对连续经验自动切分为离散事件的现象；Nemori 用它替代任意粒度的记忆单元定义。
5. **Memory Drift**：LLM 作为图归纳器在长上下文中的系统性失真——写入自动化的原理性风险。

## 关键洞察（5 条）

1. **瓶颈迁移**：记忆系统的胜负手已从读路径（检索精度）迁移到写路径（构建质量）——检索侧卷到 +7 F1 的边际收益，已经小于"该存的东西根本没存对"的损失。
2. **写入策略是可泛化技能**：Mem-α 用 4B 模型 + 30k 训练长度学到 13 倍泛化的构建策略，说明"怎么写记忆"不是任务特化 trick，而是一种可训练的通用能力——这是 RL 进军记忆领域的合法性证明。
3. **经验以案例形式存储比以梯度形式存储更可迁移**：Memento 的 OOD 涨分是结构性证据——案例库是显式资产，可审计可增删；梯度覆写是隐式改写，OOD 即遗忘。这给"不 fine-tune 的持续学习"提供了新的机制选项。
4. **可学习性与成本是两条独立的轴**：Mem-α（学策略，成本高）和 LightMem/Nemori（做轻，-88% token）不是竞争关系而是正交推进；工业界大概率走混合——确定性骨架管格式与时效，轻量管线管常规写入，学习策略管取舍边界。
5. **写入自动化的原理性天花板在于归纳器自身漂移**：memory drift 论文证明 LLM 在远短于宣传的长度上就开始失真——无论一代 prompt 还是三代 RL，都在借用一个会漂的归纳器；确定性校验（如 amg 的评测指纹思路）在记忆写入侧同样必要。

## Next Actions（可落地）

1. **审计自己 agent 的写入 prompt**：把"存什么/怎么组织/何时更新"三条规则显式化，各写成一个可单测的函数（先不做 RL，先让规则可测）——对齐"生成交给模型、验收交给代码"的既有纪律。
2. **给写入侧建最便宜的评测**：抽 20 条三周前的旧对话事实，测记忆库命中率 + 新旧值仲裁正确率（复用 kupdate 的 supersedence 签名三元组方法）。
3. **跑一遍 MemoryAgentBench 口径**（增量多轮）与 LongMemEval 对照，评估 amg 管线在"写入质量"维度的位置。
4. **跟踪 Mem-α 开源实现**（wangyu-ustc/Mem-alpha，227 stars，Apache 2.0）：其多组件记忆操作空间的接口设计值得借鉴，即使不引入 RL。
5. **读 Mem-α 引用的 MemoryAgentBench 论文**（arXiv 2507.05257）——它定义了"记忆需要哪些能力"的五分类，是设计自家评测的现成骨架。

## 来源清单

1. Mem-α: Learning Memory Construction via Reinforcement Learning — arXiv 2509.25911（UCSD，Yu Wang et al.）
2. Memory-r1: Enhancing LLM Agents to Manage and Utilize Memories via RL — arXiv 2508.19828
3. MemAgent: Reshaping Long-Context LLM with Multi-Conv RL-based Memory Agent — arXiv 2507.02259
4. Memento: Fine-tuning LLM Agents without Fine-tuning LLMs — arXiv 2508.16153
5. Nemori / What Deserves Memory: Adaptive Memory Distillation — arXiv 2508.03341（v4 2026-04）
6. LightMem: Lightweight and Efficient Memory-Augmented Generation — ICLR 2026（zjunlp）
7. HippoRAG 2 / From RAG to Memory — arXiv 2502.14802（ICML 2025）
8. Can an LLM Induce a Graph? Investigating Memory Drift and Context Length — arXiv 2510.03611
9. Evaluating Memory in LLM Agents via Incremental Multi-Turn Interactions (MemoryAgentBench) — arXiv 2507.05257
10. Zep: A Temporal Knowledge Graph Architecture for Agent Memory — arXiv 2501.13956
11. The Problem After Retrieval: Why Agents Misuse the Memories They're Given — mem0.ai library, 2026-10
12. Awesome-GraphMemory survey — github.com/DEEP-PolyU/Awesome-GraphMemory（含 MAGMA、Mem-α、From Experience to Strategy 等 2026 条目）
13. Open-Source Agent Memory: Mem0 vs Letta vs Zep Compared — digitalapplied.com, 2026-08（benchmark 45.4 分差出处）
14. Mnemoverse: AI Memory Solutions Q3 2026 — 第三方 harness 复测（Maximem 73.8）

---
*研究方法：Tavily advanced 检索 4 轮（图记忆全景 / Mem-α / Memento / Nemori+drift），交叉验证 arXiv 原文、OpenReview、GitHub 仓库与第三方评测。*
