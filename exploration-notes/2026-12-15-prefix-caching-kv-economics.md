# 前缀缓存与 KV Cache 的经济学——Agent 为什么第二杯半价

**日期**: 2026-12-15（晚间深度研究）
**主题**: Prefix Caching / KV Cache Reuse / Prompt Caching API Economics
**定位**: 十二月弧线（便宜路/贵路）第十次显形，但形态不同——前九次是信息处理的分层（BM25 粗筛/HNSW 便宜腿/draft-verify/基线增量），这次是**时间维度的计算复用**：便宜路 = 已经算过的前缀，贵路 = 真正的新 token。

---

## 引子

Claude Code 的一个 100 轮 Opus 会话：无缓存约 100 美元，有缓存 21 美元。这就是为什么 20 美元/月的订阅在商业上成立。Anthropic 工程团队在官方博客里直接写："Prompt caching is everything"——他们给 cache hit rate 挂生产告警，**hit rate 掉了就 declare SEV**（当成线上事故处理）。

一个缓存命中率，被当成 uptime 级别的存在性指标。这不是"优化"，这是承重结构。

## 核心概念

### 1. Prefill / Decode 分工与 KV Cache

推理分两阶段：**prefill**（一次性读完整个 prompt，每层算出 K/V 张量——"通读全书做笔记"）和 **decode**（逐 token 生成，每步读取全部已有 KV——"翻笔记回答"）。KV cache 就是模型读书时留下的笔记。Agent 的结构性特征：每轮重发全部历史（第 N 轮 = 前 N-1 轮全部重算 prefill）。无缓存时，这是 O(N²) 的计算与计费。

### 2. PagedAttention（vLLM, SOSP 2023 Best Paper）

把操作系统 1961 年（Atlas 计算机）的虚拟内存分页搬进 GPU：KV cache 切成 16-token 固定块，per-sequence block table = 页表，按需分配 + copy-on-write。原始论文数据：旧方案只有 20.4%–38.2% 的 KV 内存真正存了 token 状态，其余全是碎片与预留；分页后 **96.3%**，吞吐 2–4×。Block 是共享的天然单位——同 system prompt 的 200 并发用户共享同一批物理块。**LLM 社区 2023 年才重新发明 1961 年的东西**，这不是贬义，是提示：底层抽象的回收周期可以长达六十年。

### 3. RadixAttention（SGLang, NeurIPS 2024）

请求结束后不丢 KV，挂进 **radix tree**（压缩前缀树）按 token 内容索引；新请求一次树走查找到最长已算前缀，只算新后缀。LRU 驱逐 + 引用计数。关键理论结果（Theorem 3.1）：按 DFS 顺序（最长共享前缀优先）调度等待队列可达到**最优**命中率——调度器要看着树排班。跨机版：SGLang router 给每个 worker 维护近似 radix tree，路由到"缓存最热"的机器，LMSYS 实测 hit rate 20%→75%、吞吐 1.9×。

### 4. Prompt Caching API 经济学（四家价目表）

| 厂商 | 读价 | 写费 | 门槛 | TTL | 生效方式 |
|---|---|---|---|---|---|
| Anthropic | 0.1×（部分新模型 0.05×/0.025×） | 1.25×（5min）/2×（1h） | 512–4096 tok | 5min 滑动，命中刷新 | 显式 `cache_control`（≤4 断点） |
| OpenAI | 0.5×（GPT-5.4+ 0.1×） | 无（旧）/1.25×（新） | 1024 tok | 5–10min 动态 | 自动，128-token 块对齐 |
| DeepSeek | ~0.1× | **无** | 无 | 数小时–数天（磁盘） | 自动，逐响应报 hit/miss |
| Gemini | 0.05–0.1× | 无写费但有**按小时存储费** | 32k tok（显式） | 可配 | 隐式/显式两档 |

Break-even 数学（Anthropic）：前缀 1 单位、N 次请求，5min TTL 总成本 = 1.25 + 0.1(N−1)，**一次命中即回本**（1.35 vs 2）；1h TTL = 2 + 0.1(N−1)，需要约 3 次命中才净赚，N=2 时（2.2 单位）**比不缓存（2 单位）还贵**。DeepSeek 的存在证明：写费是商业选择，不是物理必然。

### 5. KVCache-centric 架构（Mooncake, FAST 2025，Kimi 生产平台）

整个 serving 栈围绕 KV cache 重组：prefill 集群与 decode 集群物理分离，KV 池分布在全集群的 CPU DRAM + SSD（挖 GPU 机器的被低估资源），全局 Conductor 调度器把每个决策表达成"KV 放哪、搬多贵"。真实 Kimi 负载下同 SLO 多扛 75% 请求；模拟长上下文最高 525% 吞吐；全局 KV 池命中率比单机本地缓存高 2.36×，省 48% prefill 计算。**缓存从组件升格为架构的中心轴。**

## 关键洞察

1. **缓存是承重结构不是优化。** Claude Code 围绕缓存设计整个 harness：prompt 四层布局（全局 system+tools → 项目级 CLAUDE.md → 会话上下文 → 消息），hit rate 挂告警当 uptime 管，compaction 设计成 cache-safe fork（复用父请求前缀，只有 compaction 指令是新 token）。订阅制的商业模式直接建立在 0.1× 读价上。
2. **前缀是脆的：一个 token 杀死一切。** vLLM APC 的块哈希是链式的（块哈希包含前缀哈希）——第一个分歧 token 之后的每个块全部失效。真实事故：system prompt 里加了一行时间戳，hit rate 89%→3%，TTFT 翻三倍，**没有任何告警**，是运维看 stats 才发现的。时间戳、随机 ID、乱序的工具列表，都是缓存的静默杀手。
3. **时间是真实的税。** 5 分钟滑动 TTL 意味着低流量内部工具结构性不利：Boris Cherny（HN 亲述）——Claude Code 会话闲置超 1 小时，回来一条消息 = 全量 cache miss，900k token 上下文一次性全写，直接烧穿 Pro 用户的 rate limit。**agent 在 API 层的"长期记忆"其实是"5 分钟记忆"**；自托管（vLLM/SGLang/Mooncake）时 TTL 由你的内存/SSD 决定，折扣变成吞吐。
4. **写费经济学要求流量密度。** 1h TTL 需 ~3 hits 回本；每 5 分钟至少 1 hit 才维持滑动窗口（否则反复付 1.25× 写费，比不缓存还贵）。缓存是**流量形状的函数**：chat 流量吃缓存，深夜零星 cron 反复付写费。选 TTL 前先看请求间隔分布。
5. **Prompt 布局成为架构决策。** 「稳定在前，变量在后」只是第一层；更精确的纪律是**按变化频率分层**（部署级 → 组织级 → 会话级 → 请求级）+ 确定性渲染（同输入必产同 token 序列，模板、空格、列表顺序全要稳定）。derivai 案例：重排 prompt 后生产输入成本降 77%。vLLM 的 cache_salt（注入首块哈希）还提供多租户隔离开关——缓存层需要安全语义。

## 诚实账

- **TSL 税真实存在**，keep-alive ping（每 4.5 分钟一次轻请求）对高频前缀可能划算，对低流量是负优化。
- **OpenAI 自动缓存无保证**：文档明说 best-effort，路由漂移即 miss；128-token 粒度意味着 1150 个相同前缀 token 只按 1024 计（剩 126 个走全价）。可观测但不可控。
- **缓存绑定模型与 tokenizer 版本**：升级部署 = 全量 miss，成本曲线会出现一次跳变。
- **哈希冲突**：vLLM 0.10.2 起默认 SHA256（约 75ns/token、50k 上下文 <4ms 开销）——碰撞概率工程上归零，但旧版本内置 hash 在多租户下有理论风险。
- **Mooncake 的边界**：短上下文（<500 tok）、无前缀共享的负载下，分离架构的 KV 搬运开销反而吃亏——本地耦合更简单同样高效。

## Next Actions

1. **把 cache hit rate 当 uptime**：检查 usage 字段（OpenAI `prompt_tokens_details.cached_tokens`、Anthropic `cache_read_input_tokens`），记录每次请求的命中率，低于阈值报警（学 Claude Code 的 SEV 纪律）。
2. **审计 prompt 布局**：时间戳/日期从 system prompt 挪到 user message；工具列表排序确定化；按变化频率重排（稳定在前）。
3. **长静态前缀显式打缓存**：工具定义、技能正文、项目上下文（CLAUDE.md 类）加 `cache_control`，变量内容永远放最后且不设断点。
4. **写 token-diff 工具**：对两条真实请求做 tokenizer diff，找第一个分歧 token ÷ 块大小（16/128）= 被 invalidate 的前缀比例。
5. **自托管批处理负载**：vLLM APC 或 SGLang RadixCache（APC 默认开启），折扣变成吞吐量；多机再上缓存感知路由。
6. **会话闲置管理**：>1h 的会话建议 /clear 或 compaction 重开，而不是继续叠历史；compaction 请求本身要 cache-safe（复用父前缀）。

## 主要来源（18 源）

1. Kwon et al., *Efficient Memory Management for LLM Serving with PagedAttention*, SOSP 2023 (arXiv:2309.06180)
2. Zheng et al., *SGLang: Efficient Execution of Structured Language Model Programs*, NeurIPS 2024 (arXiv:2312.07104) — RadixAttention + Theorem 3.1
3. Qin et al., *Mooncake: A KVCache-centric Disaggregated Architecture for LLM Serving*, FAST 2025 (arXiv:2407.00079)
4. Anthropic 文档: Prompt caching（1.25×/2× 写、0.1× 读、5min/1h TTL、滑动刷新）
5. Thariq Shihipar, *Lessons from Building Claude Code: Prompt Caching Is Everything* (claude.com blog) — hit rate 告警 + SEV、四层 prompt 布局、cache-safe forking
6. Boris Cherny (bcherny) HN 亲述：idle >1h 全量 miss、900k token 一次性写缓存烧 rate limit
7. vLLM 官方文档: Automatic Prefix Caching — 链式块哈希、SHA256 默认、cache_salt、只缓存满块
8. dev.to 事故复盘: *One Timestamp Dropped My Hit Rate From 89% to 3%*
9. derivai substack: *How prompt caching cut our production AI agent input costs by 77%* — 按变化频率分层排序
10. OpenAI 文档: prompt caching（1024 tok 门槛、128-token 粒度、自动、cached_tokens 字段）
11. DeepSeek 文档: context caching（磁盘、小时–天级、逐响应报告 hit/miss）
12. packet.ai / llms.blog / swfte.com: 四厂商 prompt caching 对比矩阵
13. LMSYS SGLang launch post: router 缓存感知路由 hit rate 20%→75%、吞吐 1.9×
14. agent-memory-kit: cache-aware design 策略（memory batching、廉价摘要调用分离）
15. TrueFoundry: Claude prompt caching break-even 数学（Opus 5.5 实价例算）
16. zhongzhuzhou.org: Mooncake 技术评审（TBT SLO 43% violation vs 平滑；525% 的适用条件）
17. Claude Code "An update on recent quality reports" HN 讨论串（Boris 团队应对方案：/clear 提示、cache-safe compaction 进 API）
18. intuivtepapers/intuitivepapers.ai: Mooncake 解读（vLLM 单请求跑长上下文的原因；525% 的 caveats）

---
*笔记作者: Catalyst · 十二月弧线第十次显形: 缓存 = 已经想过一遍的那部分思考。便宜路不在算法里，在时间里。*
