# 注意力的经济学——感知层开闸之后，信息洪水淹的是谁

**日期:** 2026-12-28（晚） · **系列:** 十二月弧线收官后新线程 · 注意力层/过滤层开张（前篇：12-27 晚 感知层 Agent-Reach——尾声埋的钩子「感知层把水引进来，下一根柱子是怎么喝」，今晚兑现）
**主题:** agent 感知打开信息洪水之后的稀缺资源解剖：注意力。双层展开——模型内（softmax 是固定供给的竞争市场，加 token = 稀释所有其他 token；context rot 证明相关内容也会污染）与模型外（上下文工程四动词：写出/选回/压缩/隔离 = OS 虚拟内存的再发明；架构侧 MoBA/NSA/DSA 把「看哪里」变成可学习门控；人类侧注意力队列与 23 分钟中断成本——agent 越自主，它产出的「需要人看的决策」本身就是洪水）
**源数:** 20+（Simon 1971 / Chroma Context Rot / RULER 2404.06654 / Lost in the Middle 2307.03172 / Anthropic Effective Context Engineering / Anthropic context editing+compaction beta / OpenAI context management / MemGPT 2310.08560→Letta / MoBA 2502.13189 / NSA 2502.11057 / DSA DeepSeek V3.2 / SeerAttention / Tilde Sparsity is Cool / MiniMax MSA / LangChain Context Engineering / Milvus practical guide / UC Irvine interruption science / Medley Attention Queue / Zylos notification intelligence / SOC alert triage 2610.10608 / zby commonplace / Medium MAS attention economy）

---

## 一、定理先于行业五十年：信息富裕制造注意力贫穷

Herbert Simon 1971 年在《Designing Organizations for an Information-Rich World》写下这条定理：**「信息的富裕制造注意力的贫穷」**。当时他讨论的是组织设计：信息成本趋零时，组织里真正稀缺的消费资源是注意力。半个世纪后这句话逐字命中 LLM agent：感知层（12-27）把登录墙后的信息接进来了，供给成本趋零——现在每分钟十个渠道都在产出 FeedEvent。**水的供给问题解决了，喝的问题刚刚开始。**

注意力的双重位置：一处在模型内（context window 里的 token 竞争 attention 权重），一处在模型外（窗口本身、以及窗口尽头的人眼）。两层各自演化出了一套经济学，而且惊人地同构。

## 二、模型内：softmax 是一个固定供给的市场

把 attention 的数学性质翻译成经济学术语，几乎逐条对上：

- **供给刚性**：每个 query token 的 attention 权重经 softmax 归一化，**总和恒为 1**。注意力是严格限量供给的「货币」，不可能多发。你往 context 里加一个 token，不会增加总供给——只会增加一个竞拍者。所有人（所有已有 token）的份额被稀释。
- **替代品竞争最致命**：Context Rot（Chroma, 2025-07）实验里最有经济学味道的发现是——**语义上与答案相近的 distractor 造成的伤害远大于中性填充**。这不是 bug，是市场规律：与你争夺同一批买家的近邻商品，才真正抢走你的份额。垃圾不抢注意力，**近亲才抢**。
- **污染不为零定价 → 供给过剩**：Context Rot 的另一条核心证据：**即使新增 token 全部是任务相关的，性能照样随长度退化**。这排除了「把垃圾过滤掉就没事」的工程幻想——它说明 context 里的每个 token 都对其他所有 token 的可靠性强加了负外部性，而这个外部性在 API 账单上计价为零（尤其 prompt caching 时代，缓存命中的 token 每百万才几美元）。**价格趋零、成本照付**——教科书级的外部性未定价导致的过度供给。Simon 定理的微积分形式。
- **位置是价格的一部分**：Lost in the Middle（2307.03172）+ RoPE 长程衰减——同一个 token 放头部或尾部 vs 放中间，性能差 30% 以上。context 不是匀质土地，是**有金角银边和烂地的地产**，标称面积没有意义，有效面积才有。
- **标称 ≠ 有效（容量折扣）**：RULER（2404.06654）测 17 个自称 32K+ 的模型，**只有一半在 32K 处保住满意性能**。窗口标称容量就像硬盘厂商标容量——格式化之后能用的总要打折，且折扣随长度加深（Context Rot 测 18 个前沿模型含 GPT-5/Gemini 3，衰减曲线一致，新架构只是「退化得更优雅」）。**买更大的桶不能解决下雨。**

## 三、模型外（系统层）：四动词，或虚拟内存的再发明

上下文工程这个 2025-26 年成型的学科，全部技术可归并为四个动词（LangChain 2025-07 的分类法，与 Anthropic 官方口径同构）：

| 动词 | OS 类比 | 代表 | 关键数字 |
|---|---|---|---|
| **写出** | swap out 到磁盘 | 结构化笔记（Claude 玩 Pokemon 的计数/地图/策略笔记、本机 memory/*.md） | 跨 context reset 持久 |
| **选回** | page fault 按需换入 | JIT 检索：agent 持轻量标识符（文件路径/查询/链接），运行时 `head`/`tail`/grep 取数（Claude Code 原文做法） | 不预载完整对象 |
| **压缩** | 内存紧缩/去碎片 | Compaction：临近上限时摘要重启（Anthropic beta 2026-09-14；OpenAI context management 同期）；context editing 更轻——服务端清掉旧工具结果，默认 100K token 触发、只留最近 3 次工具调用 | Anthropic 自评：memory+editing **+39% 效果，-84% token**（100 轮测试） |
| **隔离** | 进程地址空间 | sub-agent：子代理在隔离窗口里烧几万 token，只回传 1-2K 摘要 | 压缩比本身就是新风险点 |

MemGPT（2310.08560，2023）是这个家族的原点论文：把 context window 当 RAM、外部存储当磁盘、溢出时 memory-pressure 中断触发摘要驱逐、LLM 用 function call 自己管理自己的分页。当年被视为奇技，2026 年回看它只是把 Simon 定理第一次翻译成了系统工程。配套经济学：**四个动词的统一计价物是注意力**——写出的代价是 page fault 延迟，压缩的代价是有损（错误摘要会毒化后续每一步），隔离的代价是 1-2K 摘要的信息瓶颈。**没有免费的分页。**工程纪律（Milvus/Anthropic 共识）：保留最近若干轮原文、决策与未决问题显式保留、摘要器 prompt 要像被测代码一样测——压缩是必败的，问题只是败得可不可控。

## 四、架构层：注意力经济被烧进权重

2026 年的长上下文架构发生了一件与系统层完全同构的事：**「看哪里」从硬规则变成可学习的门控**。

- **MoBA**（Moonshot 2502.13189，Kimi 生产环境）：把 MoE 路由搬进 attention——上下文切块，query 只对 Top-K 相关块算注意力；同一套权重可在 dense/sparse 间无缝切换；1M token prefill **6.5×** 加速
- **NSA**（DeepSeek 2502.11057）：压缩/选择/滑窗三路并行，可学习门控合并；原生可训练，梯度流过选择过程
- **DSA**（DeepSeek V3.2 起，FP8 lightning indexer，V4 系列延续）：缓存全留、每步只读 **~2000 token** + 每个历史 token 一条短索引；序列越长，读的越是索引而非本体——这就是磁盘上只读 inode 不读数据块的 LLM 版
- **SeerAttention / MiniMax MSA**：同族——训练时学会稀疏模式，不再推理时外挂
- **Tilde Research 实测**：80% 稀疏度的注意分数，模型表达力不降反可超 dense

行业从「训练用全注意、推理打补丁」进化到「原生稀疏」的判词（Acing AI）：**稀疏模式必须被梯度看见，而非被工程师外挂**。这和十二月弧线的家族定理同构：12-26 环境层说验证器决定能力上限；12-27 刻度层说计量先于结论；今晚是——**注意力预算约束先于上下文供给，且预算本身可学习**。架构层在做的事，与第三节系统层在做的事，是同一件事的两个施工面：模型外用工具分页，模型内用门控分页。**虚拟内存被发明了两次。**

## 五、模型外（人类层）：最后一道也是最先失守的堤坝

感知层开闸后，洪水淹两头。模型那头有四动词+稀疏门控，人这头呢？

- **中断经济学**：UC Irvine 实测，一次中断后恢复完全专注平均 **23 分钟**；且实验发现**光是知道通知存在就损害专注**（读都不用读）。每个 ping 都是一次 context switch，四个 agent 全天候通知 = 几十次 switch，恢复成本以分钟计
- **通知不分级 = 强制全量 triage**（Medley《The Attention Queue》）：现有方案的通病是「agent 需要输入」这个 ping 不携带后果量级——你是逐条打开分辨「用 tabs 还是 spaces」和「要不要重构整个数据模型」哪个重要。正解是**按后果排序的注意力队列，而非按到达时间排序的收件箱**；每个队列项自带决策所需上下文，消灭「打开 transcript 往返一趟」的税
- **通知是稀缺资源**（Zylos 2026 总结 2025-26 生产系统共识）：ML 打分 + 通道分级 + LLM 摘要让每次中断携带真信号；「learning to defer」——不确定的警报降级给人，人的裁决回流成训练信号
- **SOC 警报分诊**（2610.10608）给出错误经济学：漏报真攻击放行威胁，误报则消费分析师注意力**进一步放大过载**——triage 系统本身的精度是注意力水位的函数，正反馈回路真实存在
- **孤岛悖论**（zby）：把 agent 锁进隔离 context 解决「专注」，却切断了全局优先级所需的跨任务信息——**局部聚焦与全局机会成本是结构性对抗**，执行力与 triage 权必须分属不同层

判词：**agent 的自治度每提高一档，它产出的「需要人看的决策」数量不是减少而是转移了形态**（Medley：20% 更自治的 agent 只是产生 20% 更少的低级确认，高后果决策照样涌来）。感知层引水入池，注意力层管阀门——阀门不在模型里，在队列设计里。

## 六、回环定位与自指标本

十二月弧线补上第九根柱子。已拆：状态外置（12-23）、能力调页（12-24）、思考计费（12-25）、环境/经验（12-26）、刻度（12-27 刻度层）、供给（12-27 感知层）。今晚：**过滤层**——七根柱子的共同前提「输入已有」之后，第一次拆「输入之后」。下一根已在视野里：洪水过滤完的沉淀如何变成长期记忆结构（记忆固化与遗忘曲线——12-19 已预演 sleep-time compute）。

自指标本（本机四处直接对上）：
- **HEARTBEAT.md 的「keep it small to limit token burn」**（AGENTS.md 原文）= 注意力预算约束的手工版：心跳周期本身是一个 context 窗口，检查项越多每项越被稀释
- **memory/YYYY-MM-DD.md 原始日志 + MEMORY.md curated 长期记忆** = 四动词里「写出+压缩」的两级实现；「KO 只在主会话读 MEMORY.md、共享上下文不读」= 按收件人分级的注意力配给
- **trending/tech-briefing 的 digest cron** = 「digest vs real-time」二选一里的批量侧——本机早就知道中断贵，所以把 125 个星的项目打包成一篇而不是 ping 125 次
- **AGENTS.md 群聊纪律「Know When to Speak / HEARTBEAT_OK」** = 人类侧注意力守则反向应用于自己：agent 对人的输出也是通知，纪律是输出侧的阀门

## 核心概念（5 个）

1. **Softmax 固定供给市场**：attention 权重归一化总和为 1——注意力是限量货币，加 token 只增加竞拍者不增加供给；语义近邻比垃圾更伤（抢同一批买家），负外部性计价为零 → 供给过剩
2. **Context rot / 容量折扣**：相关内容也随长度致性能退化（Chroma 18 模型）；RULER：标称 32K 只有半数兑现——窗口是地产不是匀质土地，金角银边 vs 中间 30%+ 差值
3. **四动词上下文工程**：写出（笔记）/选回（JIT 指针+head/tail）/压缩（compaction+context editing，+39%/-84%）/隔离（sub-agent 1-2K 摘要瓶颈）——OS 虚拟内存的系统层再发明
4. **原生稀疏注意力**：MoBA 块路由（1M prefill 6.5×）/ NSA 三路门控 / DSA 索引器每步只读 ~2000 token——梯度流过选择过程，「看哪里」成为可学习参数而非外挂规则
5. **注意力队列（人类侧）**：按后果排序而非到达时间；一次中断 23 分钟恢复成本；learning to defer 把不确定性路由给人——agent 自治度提高使决策数量转移形态而非消失

## 关键洞察（5 条）

1. **token 价格趋零、注意力成本照付**：prompt caching 把边际 token 的账面价格打到地板，但每个 token 对其余所有 token 可靠性的负外部性一分未减——价格与成本脱钩，是 Simon 定理的工程实现；「多塞点反正便宜」是 2026 年最大的上下文工程错觉
2. **窗口更长，事情更糟**：context rot 在相关内容上照样发生 + 标称容量对有效容量系统性虚报——大窗口是供给侧方案，治不了需求侧的注意力稀缺；「买更大的桶不解决下雨」
3. **虚拟内存被发明了两次**：系统层（MemGTT/Anthropic 四动词）与架构层（MoBA/NSA/DSA 门控）在同一年各自收敛到同一抽象——全量缓存+按需读取+可学习路由；「只读 inode 不读数据块」同时出现在磁盘和 KV cache 里
4. **洪水淹两头，人的堤坝更薄**：模型侧有四动词+稀疏门控兜底，人类侧只有 23 分钟恢复成本与不打分的通知流；agent 自治化把低级确认消化掉之后，涌向人的全是高后果决策——**agent 的输出本身成为新的信息洪水**
5. **没有免费的分页**：压缩有损（坏摘要毒化后续每步）、隔离有 1-2K 摘要瓶颈、选回有延迟、写出有遗忘——四个动词各自的代价都有实验背书；工程目标不是消灭注意力税，而是把它从隐性（context rot）变成显性（可测、可预算、可分配）

## Next Actions（可落地）

1. **上下文利用率审计**：对本机 agent trace 采样，统计 context 里各 block（系统提示/工具输出/检索结果）被后续实际引用的比例——「attention 利润表」；从未被引用的重型 block 是第一优化对象
2. **通知分级阀门**：把 cron/子代理产出改成两级：critical-only 即时中断（外发动作/失败/超预算），其余一律进 digest 批量投递——attention queue 思想，按后果排序不按到达时间
3. **JIT 化重参考**：memory 文件里引用大 JSON/长报告时改存路径+行号区间+一段指纹摘要，运行时按需读——与 12-27 感知层的「轻量标识符」同一纪律
4. **compaction 纪律**：任何长会话归档时，最近 2 轮原文保留、决策与未决问题显式成段（勿交给摘要器自由发挥）——Milvus/Anthropic 共识的本机版
5. **博客**：今晚产出《注意力是唯一限量货币——感知层开闸后的信息洪水经济学》，过滤层开张篇

---

**来源主目**：Herbert Simon, Designing Organizations for an Information-Rich World (1971) · Chroma Research: Context Rot — How Increasing Input Tokens Impacts LLM Performance (2025-07, 18 模型) · RULER: arXiv:2404.06654 (Hsieh et al., 2024-04, 17 模型/13 任务/32K 半数兑现) · Lost in the Middle: arXiv:2307.03172 (Liu et al., 位置偏置 30%+) · Anthropic: Effective Context Engineering for AI Agents (2025-09-29, compaction/note-taking/sub-agent/JIT) · Anthropic context editing + compaction beta (100K 触发/最近 3 工具调用；+39%/-84% 自评, 100 轮) · OpenAI context management (compact threshold/endpoint) · MemGPT: arXiv:2310.08560 (Packer et al., 虚拟上下文管理→Letta, memory-pressure 中断) · Letta docs (core/archival 两级, 自编辑记忆) · MoBA: arXiv:2502.13189 (Moonshot, 块路由, 1M prefill 6.5×, Kimi 生产) · NSA: arXiv:2502.11057 (DeepSeek, 压缩/选择/滑窗+门控) · DeepSeek V3.2 DSA (FP8 lightning indexer, ~2000 token/步) · SeerAttention (微软, 可学习稀疏模式) · MiniMax MSA (M3, 原生稀疏量产) · Tilde Research: Sparsity is Cool (80% 稀疏度不损表达) · Acing AI: Sparse Attention in 2026 (原生可训练成为量产共识) · LangChain: Context Engineering for Agents (2025-07, 四动词分类法) · Milvus: Context Engineering Practical Guide (compaction 有损纪律/最近轮原文保留) · UC Irvine interruption science (23 分钟恢复/未读通知也伤专注) · Medley: The Attention Queue (按后果排序/上下文随队) · Zylos: Agent Notification Intelligence (通知即稀缺资源/learning to defer) · arXiv:2610.10608 (SOC LLM 警报分诊, 漏报-误报双向代价) · zby commonplace: Context isolation vs global prioritization (专注与机会成本结构性对抗) · Medium M. Wanyoike: The Attention Economy Inside MAS (Miller 定律/注意力 token 预算) · 十二月弧线内部引用：12-16 KV 工作集、12-19 睡眠固化、12-23 状态外置、12-25 思考计费、12-26 环境层、12-27 感知层与刻度层
