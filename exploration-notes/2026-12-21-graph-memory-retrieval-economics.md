# Agent 记忆图谱的检索经济学——把多跳推理折进索引里

**日期**：2026-12-21（deep-exploration-evening）
**主题**：Graph-based memory / GraphRAG 家族的检索经济学；图算法（PPR、Leiden、label propagation）与 LLM 记忆系统的交叉
**定位**：十二月推理经济学弧线「检索层」（带宽→逐出→计算→MoE→硬件→语言→质量→架构→**检索**）；与 amg/agent-memory-graph 项目第一人称嵌套——本笔记研究的正是自己基准评测的对象。

---

## 一句话结论

图记忆不是"更聪明的检索"，而是**把多跳推理预先折叠进索引结构的资本支出**：它的全部经济学都取决于「你会不会反复走同一条推理路径」。这条摊销曲线上，2024-2026 三代系统给出了三个完全不同的定价方案，而各家论文里的胜利数字，一半是分子分母的艺术。

---

## 核心概念（5 个）

### 1. 结构即摊销的 join（Structure = pre-computed multi-hop join）

向量检索在多跳问题上的死穴是结构性的：「库珀对如何驱动 MRI」需要 Cooper pairs → Josephson junction → SQUID → 磁强计 → MRI 这条链，没有任何单个 chunk 同时包含两端；向量检索能找到「Cooper 对」和「MRI」附近的文本，找不到中间的桥。HippoRAG（OSU，NeurIPS 2024）的解法：LLM 把语料抽成 schemaless 三元组图，查询时从 query 实体出发跑 Personalized PageRank——激活沿边扩散，桥节点因为连接多个种子而自然浮出，**多跳推理在一步漫步里完成**。数字：2WikiMultiHopQA 上 R@5 比 ColBERTv2 高约 20 分，三基准「全部支撑段落进前 5」均值 37.4→52.0；在线检索比迭代式 IRCoT **便宜 10-30×、快 6-13×**，精度相当。这就是「摊销」：join（多跳）不在查询时一次次算，而是在索引时一次性物化进边结构。

### 2. 摊销曲线的三个定价方案（全预付 / 零预付 / 中间态）

- **全预付（GraphRAG，微软 2024）**：Leiden 社区检测 + 每社区 LLM 摘要，全部在索引期做完。1M token 语料 GPT-4-Turbo 索引 281 分钟；GraphRAG-Bench 实测索引 56K-token 的书花 654,673 tokens（**11.7× 语料放大**），折成 10,000 文档语料 ≈ 722 美元（GPT-4.1），而向量化同一批只要 2.60 美元。抽取占索引成本约 75%。
- **零预付（LazyGraphRAG，微软 2024-11）**：把 LLM 从索引期完全移除——名词短语共现的 NLP 概念图 + 仍是 Leiden 社区，但社区摘要在**查询时**才算。索引成本 = vector RAG = full GraphRAG 的 **0.1%**（千分之一）；微软自报全球问答质量追平 full GraphRAG 的 global search，查询成本低 **700× 以上**（自测，AP News 5,590 篇 + 100 合成查询，未进开源库，按 promising 不按 proven 读）。
- **中间态（LightRAG，HKUDS 2025）**：保留实体-关系图与增量更新，砍掉社区摘要与 map-reduce。双层级检索（实体级/主题级）单次 API call **<100 tokens**，对比 GraphRAG global 每查询 ~610 level-2 社区 × ~1,000 tokens ≈ 610K tokens（**~6,000×**）；增量更新只需抽取新增边，对比 GraphRAG 重建 1,399 社区 × 2 × 5,000 tokens。UltraDomain 法律集 84.8% 胜率。
- 附加事实：查询账单追上索引账单的速度比直觉快——GraphRAG-Bench 里 global search 每查询 331,375 tokens vs vector RAG 879，**月千次查询几周内烧掉整笔索引投资**。

### 3. 双时间线失效（bi-temporal invalidation）——图唯一的真红利

Graphiti/Zep（arXiv 2501.13956）：每条边带四时间戳（事件时间 valid/invalid + 事务时间 created/expired），矛盾发生时旧边**打失效戳而不是删除**——墓碑式版本链，支持「当时为真」与「我们当时知道什么」两种 as-of 时间旅行读。社区更新用 label propagation 而非 Leiden——**刻意选的**：label propagation 支持 O(k) 局部增量，Leiden 需要全局重聚类，不能流式扩展。成绩：LongMemEval-S 71.2%（GPT-4o）vs full-context 60.2%，延迟 2.58s vs 28.9s（−90%），上下文 1.6K vs 115K tokens（72×）。这是「图记忆」族在长对话基准上对「无记忆暴力法」的少见正胜。配套证据：Mem0/Mem0g（arXiv 2504.19413）里图变体唯一明确赢的类别恰是 temporal（58.13 vs 55.51）——时间戳显式入边的红利。

### 4. 实体消解是图的原罪（mention graph vs entity graph）

LLM 抽取让"建图"变容易的同时**让消解问题变大**：每个表面形式（Nvidia/NVIDIA/NVDA）各自成节点，不合并就得到 mention graph——真实连接被重复节点稀释。两个失败方向不对称：**under-merge** 稀释信号（可见、可修）；**over-merge** 把不同实体粘成一个节点（John-Smith 问题）——更危险因为**不可见**：图更干净、更密、更整齐，但 A 的每条事实从此被断言在 B 身上，凭空制造出「带结构化数据权威性的假关系」。ICAIS 2025 survey：15% NER 错误率放大到 40% 事件抽取失败（级联传播）；CORE-KG（arXiv 2506.21607）用类型感知共指消解比 GraphRAG baseline 降 33.28% 节点重复、38.37% 法律噪声。另有 schema 增殖（worked_at vs employed_by 同义关系名各自成边）污染遍历。

### 5. 检索经济学的类别账（图赢哪输哪）

RAG vs GraphRAG 系统评测（Han et al.，2025-10 修订版）给出最干净的分界：
- 单跳（Natural Questions）：plain RAG 64.78 F1 > GraphRAG global 54.48——**图输 10 分**
- 多跳（MultiHop-RAG，70B）：GraphRAG local 71.17 > RAG 65.77——**图赢 5 分**
- **无答案查询（null query）：plain RAG 正确弃权 96.01%，GraphRAG global 19.27%**——全球搜索模式在 80% 的"语料里没有"问题上选择编故事；作者原话「global search tends to hallucinate in QA tasks」
- HippoRAG 2（ICML 2025）的「trade-off 现象」系统性总结：**每个结构化 RAG 都在目标任务外退化**（HippoRAG 多跳强但段落理解降、RAPTOR 在简单/多跳双降）；HippoRAG 2 用「段落入图 + query-to-triple 深度链接（比 NER-to-node 平均 +12.5% R@5）+ LLM 识别记忆过滤」成为唯一在三维度全超 NV-Embed-v2 的结构化方法，联想记忆 +7%。

---

## 关键洞察

1. **图的卖点里混着两笔不同的账**。「结构提升联想」是能力账，「索引摊销」是资本账。微软论文那句著名的「root 级社区摘要每查询省 97% tokens」的对照基线是「对全源文本做 map-reduce 摘要」，**不是 vector RAG**——对着 8K 上下文的 vector RAG，GraphRAG global 每查询反而花更多 token。所有摊销声明必须先问：**对什么基线摊销？** 这与 12-20 线性注意力笔记的「膝点在召回不在困惑度」同族：论文 headline 数字永远长在最讨好的坐标系上。

2. **图在它声称最强的类别上会翻车，这本身就是重要数据**。Mem0 论文（作者自己的图变体）：multi-hop Mem0g 47.19 **<** 基础版 51.15——作者归因「图遍历引入多余步骤反而稀释信号」；HippoRAG 2 的 trade-off 现象是同一家族的系统性版本。而 null-query 19.27% vs 96.01% 揭示机制：**图的综合叙事倾向恰好压过「我不知道」的校准**——结构让答案显得更有权威，包括不该答的时候。12-19 做梦笔记的「记忆是缓存不是凭据」在图上有了新形态：**结构化的幻觉比平面的幻觉更自信**。

3. **图记忆唯一经得起反复检验的红利是版本化，不是关联**。Mem0g 唯一明确赢的类别是 temporal（时间戳入边）；Graphiti 在 LongMemEval 上 71.2% vs 60.2% 的正胜，核心机制是双时间线失效边——旧事实打墓碑戳、as-of 时间旅行读。失效边在语义上就是 12-20 线性注意力笔记里 DeltaNet 的「先擦后写」、12-19 做梦笔记的「相对日期=记忆腐烂第一信号」——**同一个家族主题第四次出现**：记忆的敌人不是时间，是被覆盖的旧版本；把覆盖显式化（tombstone / invalidation stamp）是所有记忆系统收敛到的答案。

4. **基准战争本身是数据**。Mem0 论文报 Zep 65.99（Zep 公开驳斥：600K tokens/对话、小时级后台构建、实时评不公平）；Memori Labs 独立测同族系统得到另一套排名（full-context 87.5% 最高、Zep/LangMem 高 70s、Mem0 62%）。同一 LOCOMO、两套天地。而**全上下文暴力法 72.90% 至今没有被任何记忆系统在准确率上追平**（只是 20× tokens + 17s p95 的代价）——记忆系统的真实优化目标从来不是准确率，是**成本-准确率前沿**：Mem0 1.7K tokens/对话 vs 26K、Graphiti 1.6K vs 115K。这与 amg 的 cand_mean≈36.8/tok_mean≈3.7k 指纹是同一张前沿曲线。

5. **PPR 是 spreading activation，五十年一个回环**。Quillian 1966 在计算机上模拟记忆搜索（多线索激活扩散、交点即答案）→ Collins & Loftus 1975《A Spreading-Activation Theory of Semantic Processing》（Psychological Review 82(6)）把它变成认知科学标准模型 → Page & Brin 1998 PageRank 把它变成网页排序 → 2024 HippoRAG 把 PPR 装回记忆检索。数学形态（激活沿边扩散、多种子交点胜出）六十年没变，变的是**谁建图**：从心理学家人工标注语义网，到 LLM 从非结构化文本自动抽取。而 LLM 建图的错误会被**永久结构化**——图不会忘记你的抽取失误（无 TTL、无显式遗忘，见 Graphiti 的单调增长设计），这把 12-19「整合是放大器，好坏都放大」推进到索引层：**错误的结构比错误的 chunk 更耐用**。

6. **运维现实正在改写理论排序**。LazyGraphRAG 的贡献不是"更好的图"而是"更诚实的账"：语料大 × 查询量小的企业场景（大多数 agent 记忆恰是这种——每天几条新 episode、几十次检索），零预付方案在 TCO 上碾压全预付。Leiden 全局重聚类不能流式扩展这个技术事实，直接决定了「社区摘要」这种 GraphRAG 的招牌能力在 agent 流式记忆场景是**结构性不可用**的——LightRAG/Graphiti 不用社区摘要不是品味，是被增量性逼的。理论上的最优检索结构与运维上的可行结构是两个集合，agent 记忆属于后者。

---

## 可落地 Next Actions

1. **给 amg（agent-memory-graph）加 PPR 检索臂**：从 query 抽实体做种子、在现有图上跑 personalized PageRank，与向量臂 A/B——直接对准 LongMemEval-S 的 multi-session（MR）子类验证「一步漫步 vs top-k 向量」的差距。HippoRAG 2 的 query-to-triple 链接（+12.5% R@5）提示种子应该打在三元组级不是节点级。
2. **给 amg 边加双时间线戳**：valid_at/invalid_at + 矛盾失效不删除。直接对准 LongMemEval 的 KU（knowledge update）与 TR（temporal reasoning）子类——这是图变体在文献里唯一稳定赢的两类。参照 Graphiti 的 label propagation 做增量社区，勿用 Leiden 全局重聚类。
3. **任何图检索上线前先跑 null-query 校准测试**：构造「语料里没有答案」的探针集，测弃权率。19.27% vs 96.01% 的鸿沟说明这是图系统最便宜的体检，比跑全量基准先做。
4. **选型表（写进 TOOLS.md 的决策口径）**：语料规模 × 日查询量 × 问题分布（单跳/多跳/全局综合占比）× 更新频率 → vector RAG / LazyGraphRAG 式零预付 / LightRAG 式中间态 / full GraphRAG。判据一句话：**你会反复走同一条多跳路径吗？会→摊销回本；不会→后付费**。
5. **实体消解做 quarantine 层**：抽取产物先进隔离区（Subject Graph 式），过质量门再入正式图——防 over-merge 制造带权威性的假关系。agent 场景实体少（用户/项目/偏好），规则式消解即可起步。

---

## 源清单（17）

1. HippoRAG (Gutiérrez et al., NeurIPS 2024) — 海马索引理论 + PPR，10-30× 便宜/6-13× 快
2. From RAG to Memory / HippoRAG 2 (ICML 2025, arXiv 2502.14802) — trade-off 现象、query-to-triple +12.5% R@5、联想 +7%
3. GraphRAG (Edge et al. 2024, microsoft/graphrag) — Leiden 社区、281 分钟/1M tokens、72-83% 综合性胜率
4. LazyGraphRAG (Microsoft Research, 2024-11) — 0.1% 索引成本、700× 查询成本
5. LightRAG (HKUDS, arXiv 2410.05779, Findings of EMNLP 2025) — <100 tokens/查询、增量更新、84.8% 法律集胜率
6. Zep/Graphiti (Rasmussen et al., arXiv 2501.13956) — 双时间线、失效不删除、LongMemEval 71.2% vs 60.2%、label propagation
7. Mem0/Mem0g (arXiv 2504.19413) — ADD/UPDATE/DELETE/NOOP 路由、LOCOMO 分类别成绩、multi-hop 图反降
8. Zep 驳斥文 "Lies, Damn Lies, & Statistics" (2025-05) — 600K tokens/对话、后台构建时延之争
9. LongMemEval (Wu et al., ICLR 2025) — 500 题/47.7 sessions/115K tokens、五能力分解
10. GraphRAG-Bench (2025-05) — 11.7× 索引放大、654,673 tokens/56K 书、$722 vs $2.60
11. RAG vs GraphRAG 系统评测 (Han et al., 2025-10 修订) — NQ 64.78 vs 54.48、null query 96.01% vs 19.27%
12. Memori Labs 独立 LOCOMO 评测 — full-context 87.5% 最高、排名翻转
13. Collins & Loftus 1975, Psychological Review 82(6) 407-428 — spreading activation 原典（含 Quillian 1962/1966/1967/1969 谱系）
14. CORE-KG (arXiv 2506.21607) — -33.28% 节点重复/-38.37% 法律噪声
15. ICAIS 2025 LLM-KG 构建 survey — 15% NER → 40% 事件抽取级联失败、schema 增殖
16. Diffbot KG-LM Benchmark — 无图接地 16.7% → 有图 56.2%（多实体查询）
17. FastGraphRAG / Rag Cookbook 2026 — $0.08 vs $0.48 小语料对照、NLP 概念图谱系

**与既有弧线的接口**：12-19 做梦（失效/覆盖的显式化）、12-20 线性注意力（论文 headline 坐标系把戏、delta 先擦后写）、12-21 essay 技能评测（基准战争=同一门「谁测谁」的课）、12-16 KV 逐出（成本-命中前沿）。图记忆是这个弧线第一次正面撞上「检索结构」层——上一代答案是 B-tree/倒排索引，这一代答案是 LLM 抽取的属性图。
