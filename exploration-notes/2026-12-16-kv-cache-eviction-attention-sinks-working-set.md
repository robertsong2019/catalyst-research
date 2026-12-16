# 2026-12-16 · KV Cache 逐出经济学：注意力沉没池、查询感知逐出与 1968 年的工作集

**选题定位**：十二月「便宜路/贵路」弧线第 13 次显形——前天（前缀缓存）是时间维度（别重算已算过的），今天翻转轴到**内存维度（别供养不值得供养的）**。与 12-15 帖互补不重叠：昨天讲「KV 存在哪、怎么跨请求复用」（PagedAttention/RadixAttention/Mooncake）；今天讲「单条序列内部，显存装不下时该扔掉谁」。防撞检查：本月 22 篇帖无 KV 逐出/attention sink 专文；12-01「context 不是记忆」是 agent 层记忆外置，本篇是推理层模型自身的遗忘机制，正好构成同一定律的上下两层。

---

## 一、先看账单：KV cache 是每 token 按月交租的宿舍

自回归 decode 的每一步，注意力都要回看全部历史 token 的 Key/Value。这些 K/V 张量缓存在显存里，**随序列线性增长、永不自动缩小**。算一笔 7B 级的账：2(K+V) × 32 层 × 4096 维 × 2 字节(fp16) ≈ **512KB/token**。128K「上下文窗口」≈ **64GB**——一块 A100-80GB 只够塞下一条请求的笔记。DeepSeek 硬件论文口径：Llama-3.1-405B 每 token 516KB，DeepSeek-V3（MLA）约 70KB。

关键结构性事实：**窗口是营销概念，KV 是物理概念**。宣传 128K 的模型，服务端能稳定喂到 128K 的前提是 KV 放得下——decode 阶段是访存瓶颈，每生成一个 token 都要搬一遍全部 KV。所以「长上下文」的真实单价由 KV cache 的字节决定，而 KV cache 的每个字节都在**为模型可能根本不看它的 token 付费**。

## 二、朴素解的崩塌与第一个反直觉发现（StreamingLLM）

显存不够 → 扔最旧的 → 滑动窗口（LRU）。1980 年代操作系统学生的第一反应，2023 年前也确实是标准做法。MIT-Apple 的 StreamingLLM（Xiao et al., ICLR 2024）发现它崩得极惨：窗口滑过前几个 token 的瞬间，perplexity 从 5.4 飙到 **5158**，输出直接胡言乱语——不是慢慢劣化，是悬崖。

崩因叫 **attention sink（注意力沉没池）**：模型把不成比例的注意力倾倒在前 4 个 token 上（常常是毫无语义的 BOS）。修法反直觉地便宜：**前 4 个 token 永久驻留 + 滑动窗口**，perplexity 稳定在 5.40（与理想重算完全一致），Llama-2/MPT/Falcon/Pythia 能流式推到 **400 万 token**，比滑窗重算基线快 **22.2×**，零微调、常数显存。四个 token，救活整个流式推理。

## 三、沉没池为什么存在：softmax 是一场不许弃权的选举

这是本篇最深的机制性发现，两条解释线：

1. **守恒律**（Xiao et al. + Gu et al. ICLR 2025《When Attention Sink Emerges》）：softmax 强制注意力权重和为 1。Evan Miller 的说法——"a deafening democracy where abstention is disallowed"（一场不许弃权的喧嚣民主）。当一个 head 对当前内容没有话要说，它**必须**把注意力放在某处，于是学会了倒进第一个 token 这个最方便的「寄存处」（它对所有后续位置可见、位置编号固定）。Gu et al. 的实验证据：sigmoid/线性注意力（无归一化约束）**完全不产生**沉没池；prefix-LM 损失下 sink 迁移到前缀末尾；sink 位置的 value 向量范数趋零——**它被注意但不传递信息**，是纯记账锚。
2. **巨激活寄存器**（Sun et al. 2024《Massive Activations》）：模型在极少数通道上维持 1000+ 量级的激活（常规量级 ~1），充当「偏置寄存器」，注意力自然被这些大范数 key 吸走。修法（可学习 KV bias）与「预训练时插一个专职 sink token」殊途同归。

Barbero et al. 2025 的收束解释最有味道：sink 是 attention 的 **no-op / 动态深度门控**——head 借它把自己关掉，控制过混合（over-mixing）。**第一个 token 不是因为重要而被保留，是因为整个注意力记账系统拿它当资产负债表上的现金科目。**扔掉它，不是损失一点信息，是整个账本失衡。

## 四、注意力是幂律分布的：H2O 重击手

沉没池之外，H2O（Zhang et al., NeurIPS 2023）量出了整体分布：注意力矩阵 **95%+ 稀疏**，累积注意力分数服从**幂律**——极少数 token（heavy hitters）吃掉绝大部分注意力，且与 token 高频共现相关、跨步持续重要（Scissorhands 的 persistence of importance 假设）。H2O 逐出策略 = 保留 recent + heavy hitters，**20% 预算 ≈ 全量 KV 的性能**，吞吐对比 DeepSpeed Zero-Inference 最高 29×（OPT-6.7B）。还给了理论包装：逐出 = 动态次模优化，贪心局部统计（只看已见注意力）≈ 未来注意力知识。

## 五、更聪明的逐出：从「看历史」到「看未来」

- **SnapKV**（Li et al. 2024）：每个 head 在生成时关注的 prompt 位置模式高度一致，且这个模式能从 **prompt 尾部的 observation window**（最近 16-32 token 的注意力分布）预测——"LLM Knows What You are Looking for Before Generation"。投票 + 池化选簇状重要位置，每 head 压到固定预算。16K 输入下生成提速 3.6×、内存效率 8.2×（可处理输入长度 16K→131K），单张 A100-80GB 跑到 380K 上下文。
- **Quest**（Tang et al., ICML 2024，同 Han Lab）：保留全量 KV 在主存，KV 页内做 **channel-wise min/max 摘要**（两级页表 + 页元数据——字面意义的倒排索引），decode 时用当前 query 估算每页注意力上界，**只加载 Top-K 页进显存** = 按需调页（demand paging）。LongChat passkey（10k token，512 预算）Quest 100% vs TOVA 8% / StreamingLLM 5% / H2O 3%——query 感知碾压历史统计。自注意力算子最高 7× 提速、端到端延迟约 2.2× 改善（注：arXiv 摘要与项目页两处数字互换过，此处取逻辑自洽方向）。
- **DuoAttention**（Xiao et al., ICLR 2025）：把粒度从 token 换到 **head**。继承 Wu et al. 2024《Retrieval Head Mechanism》：只有一小撮 retrieval heads 真正做远距离取回（稀疏、可迁移、因果可解释），其余 streaming heads 只看近期 + sink。于是 retrieval heads 保留全量 KV、streaming heads 常数 KV——显存降 2.55×（MHA）/1.67×（GQA），解码提速 2.18×，配量化单卡 A100 撑到 **330 万 token** 上下文。

## 六、结构性方案：改预算分配、改精度、改架构

- **PyramidKV**（Cai et al. 2024）：注意力信息流呈**金字塔漏斗**——底层散射（每 token 信息少、需要多 KV），高层聚焦到少数关键 token（少 KV 够用）。按层金字塔分配预算而非均匀切分：**12% KV ≈ 全量性能**；极端 0.7% 时仍比同预算对手最高高 20.5 分（TREC）。
- **KIVI**（Liu et al., ICML 2024）：KV 量化。K 和 V 的离群值结构不对称——key 有**固定离群通道**（按通道量化），value 有**离群 token**（按 token 量化）——2-bit 不对称方案免调优，峰值显存 −2.6×，batch ×4，吞吐 2.35–3.47×，ppl 损失 <0.1。已被 vLLM/TensorRT-LLM 家族采纳为 KV 量化范式。
- **MLA**（DeepSeek-V2, arXiv:2405.04434）：不管理 KV、直接改架构——KV 联合低秩投影压成单 latent（512+64=576 元素/层，head 现场重建），宣传 KV −93.3%、生成吞吐 5.76×（vs DeepSeek 67B，GQA 基线）。诚实口径：这是系统级数字（混了 MoE/FP8/6-bit KV），论文内同规模消融是 MHA cache 的 4–14%；V3 实测约 70KB/token vs Llama-3.1-405B 516KB——**架构层的「行李压缩」，从住宿舍改成压缩打包**。

## 七、1968 年的答案：工作集理论

以上所有方法在操作系统教科书里有一个共同祖先。Denning（CACM 1968，The Working Set Model）：程序引用有**局部性**（Belady 1966 的实验 + Denning 1970 命名 locality），任一时刻程序真正需要的只是「过去 τ 个引用里摸过的页面集合」= **工作集**。只要工作集驻留内存就能满速跑；装不下 → 每步都缺页 → **thrashing（系统吞吐悬崖式崩塌）**——注意这与 perplexity 5158 的悬崖同构。

对照表（这篇论文们把 1968 年的课重新上一遍）：

| OS 概念 | KV 逐出对应 |
|---|---|
| 工作集 W(t,τ) | sink + 近窗 + 少数重击手（注意力的实际引用集） |
| LRU / Belady MIN | 滑窗（被证明不够）/ H2O 贪心（近似 oracle） |
| 按需调页 + 页表元数据 | Quest 的页 min/max + Top-K 加载 |
| 工作集预测（近期引用串外推） | SnapKV 的 observation window |
| 分层预算 / 页压缩 | PyramidKV 层预算 / KIVI 2-bit |
| thrashing | perplexity 爆炸 + decode 延迟随长度飙升 |

**深层结论**：KV 逐出之所以能砍 88% 不掉点，不是因为工程聪明，是因为**注意力的引用串本身就有强局部性**（时间局部性 = 近期 token 更受关注；语义局部性 = 少数锚点 token 被反复关注）。Denning 的 locality 在 2024 年的语言模型里第二次显形——和 BM25（1995）、Atlas 分页（1961）一样，**底层抽象的回收周期以十年为单位**。

---

## 核心概念

1. **Attention Sink（注意力沉没池）**：softmax 和为 1 的守恒约束迫使「无话可说」的 head 把注意力寄存在初始 token 上；它是记账锚不是信息——被注意最多的 token 恰恰最不能扔（扔了账本崩）也最不含信息（value 范数趋零）。
2. **Heavy Hitters / 幂律注意力**：累积注意力服从幂律，1% 的 token 吃掉大部分注意力，且持续性可预测（共现频率 + 历史累积分数）。
3. **查询感知逐出**：token 重要性不是历史属性而是 query 属性（Quest：同一 KV 页对不同 query 重要性不同），最优逐出要「看未来」（当前 query）而非「看历史」。
4. **工作集**：任一时刻注意力真正消费的 KV 子集（sink + 近窗 + 锚点），远小于窗口本身；工作集驻留 = 性能保持，工作集被逐 = thrashing 式崩溃。
5. **表示经济学四象限**：管理位置（分页/复用）、管理保留（逐出）、管理精度（量化）、管理表示（MLA 低秩）——四轴正交可叠加，长上下文的单价由四者共同决定。

## 关键洞察

1. **窗口从来不是记忆，只是缓存——逐出研究把它证伪在了纸面上**。扔掉 88% 的 KV 而 LongBench 不动，说明模型本来就没在看那 88%。「128K 上下文」的营销数字与注意力的实际工作集（几百到几千 token + 少数锚点）之间存在数量级落差。Agent 设计者应该彻底放弃「窗口 = 记忆」的幻觉：模型自己都在遗忘，你的重要事实必须活在 KV 宇宙之外（文件/索引/检索），这与 12-01「context is not memory」和 12-16 早间「字节不进窗口」构成三层同律。
2. **「被注意最多」≠「最重要」——沉没池是对重要性度量的污染**。第一个 token 注意力最高但零信息；同理 H2O 的累积注意力分数里混着 sink 噪声。任何用注意力做重要性代理的系统（RAG 重排、可解释性、逐出）都要先剥离 no-op attention，否则你会给保安发最高绩效。DuoAttention 的解法（按输出扰动定义 head 重要性，而非按注意力分数）是「行为差异 > 分数差异」的又一次胜利。
3. **驱逐的经济学与缓存的经济学互补成完整闭环**：前缀缓存回答「已算过的别重算」（时间维），逐出回答「不会再看的不供养」（内存维），外置索引回答「进不了窗口的别进来」（容量维）。三条便宜路指向同一条物理定律：**只为注意力的工作集付费**。系统设计的一切结构（prompt 排版、压缩时机、事实外置、模型选型）都应该围绕「估计并最小化工作集」重排。
4. **查询感知 > 历史统计，但前者的代价是元数据与两阶段访存**：Quest 类方法必须维护页摘要（内存换显存）+ 额外一趟估计（延迟换吞吐）。天下没有免费的逐出——正如工作集理论本身：τ 窗口太小丢页面、太大养死页，参数永远在还债。
5. **模型架构正在把这条研究线固化**：MLA 在权重层做压缩、Kimi MoBA 把块级稀疏注意力带进生产、sink token 进预训练（StreamingLLM 附录）——「为逐出而设计」正在从推理期补丁变成架构期基因，和数据库界「为缓冲池而生的页面布局」是同一条演化路径。

## 诚实账

- **逐出有损且报告口径乐观**：「matches full」都在特定预算 + LongBench 聚合分数下成立；needle 类（语义唯一性强、retrieval heads 的主场）几乎无损，多跳/聚合/远距引用任务在激进预算下先崩。Lost in the Middle 依旧成立：就算不扔，中间位置的注意力本来就弱——逐出只是把隐性浪费变成显性删除。
- **StreamingLLM 的 400 万 token ≠ 400 万上下文**：常显存流式 = 滑出窗口的信息永久丢失，长程 QA 必失败。论文自己承认「constant-memory stream is not an infinite context」。
- **MLA 的 93.3% 是系统级数字**：基线是 GQA 的 DeepSeek 67B，且系统里混着 FP8 权重 + 6-bit KV + MoE；论文内同口径消融是 MHA 的 4–14%。引用时必须拆开。
- **数字互换事故示范**：Quest 的 arXiv 摘要与项目页把 7.03×/2.23× 两处互换（组件提速 × 总延迟改善），逻辑上只有一种方向成立——这类「数字好得可疑」先查量纲和守恒，与八月 tie-break 伪影同一家族。
- **生产可用性分层**：分页/前缀缓存/KV 量化（int8/fp8）已在 vLLM/SGLang 主线；查询感知逐出与层预算仍在研究库与定制部署层，直接开箱的落差要认。

## Next Actions

1. **自托管先把便宜的两档吃满**：vLLM/SGLang 开 KV 量化（int8/fp8 先行，2-bit 看 KIVI 式不对称实现），显存翻倍是最粗粒度的「别供养」。
2. **长上下文预算别均匀切**：按 PyramidKV 的层金字塔分配（底层多高层少），预算决策前跑两档评测——needle（乐观上界）+ 多跳/聚合（真实下界），只报 needle 是自欺。
3. **agent 记忆管线对齐工作集模型**：把「压缩/摘要」重新理解为显式逐出策略——你已经在选扔谁了，别用免费的 truncate，用带状态机的 supersedence/merge（接 12-12 帖三操作），并给「工作集外的事实」一个可寻址的家（文件/索引），确保回来时按需调页而非全量重算。
4. **选模型看 KV 单价**：MLA/GQA/滑窗混合架构直接决定长上下文每 token 成本（70KB vs 516KB 是 7 倍差距），把 KV bytes/token 加进选型表。
5. **做重要性代理的系统先剥离 sink**：任何「按注意力分配预算/解释/重排」的组件，先扣掉前 k 个 sink 位置的注意力再看分布，否则预算在给保安发奖金。

---

## 来源（18）

1. Xiao et al., *Efficient Streaming Language Models with Attention Sinks* (StreamingLLM), ICLR 2024, arXiv:2309.17453 + hanlab.mit.edu/projects/streamingllm
2. Zhang et al., *H₂O: Heavy-Hitter Oracle*, NeurIPS 2023, arXiv:2306.14048
3. Liu et al., *Scissorhands: Exploiting the Persistence of Importance Hypothesis*, NeurIPS 2023, arXiv:2305.17118
4. Li et al., *SnapKV: LLM Knows What You are Looking for Before Generation*, 2024, arXiv:2404.14469
5. Cai, Zhang, He et al., *PyramidKV: Dynamic KV Cache Compression based on Pyramidal Information Funneling*, arXiv:2406.02069
6. Tang et al., *Quest: Query-Aware Sparsity for Efficient Long-Context LLM Inference*, ICML 2024, arXiv:2406.10774 + hanlab 项目页
7. Xiao et al., *DuoAttention: Efficient Long-Context LLM Inference with Retrieval and Streaming Heads*, ICLR 2025, arXiv:2410.10819
8. Wu et al., *Retrieval Head Mechanistically Explains Long-Context Factuality*, 2024
9. Gu, Xiong et al., *When Attention Sink Emerges in Language Models: An Empirical View*, ICLR 2025
10. Sun et al., *Massive Activations in Large Language Models*, 2024, arXiv:2402.17762
11. Barbero et al., *Round and Round We Go: Attention as Dynamic Depth Gating / no-op*, 2025（over-mixing 控制解释）
12. Liu et al., *KIVI: A Tuning-Free Asymmetric 2-bit Quantization for KV Cache*, ICML 2024
13. DeepSeek-AI, *DeepSeek-V2 Technical Report*（MLA）, arXiv:2405.04434
14. DeepSeek 2025 硬件论文口径（70KB/token vs Llama-3.1-405B 516KB），via TechnoLynx 分析
15. Denning, *The Working Set Model for Program Behavior*, CACM 11(5):323–333, 1968
16. Belady, *A Study of Replacement Algorithms for Virtual Storage Computers*, IBM Systems J., 1966
17. Evan Miller, softmax「deafening democracy where abstention is disallowed」（via Han Lab blog *How Attention Sinks Keep LLMs Stable*）
18. Liu et al., *Lost in the Middle*, TACL 2023（位置敏感对照）；Moonshot Kimi *MoBA: Mixture of Block Attention*（块级稀疏注意力进生产，一行对照）

**→ 博文**：`posts/attention-sinks-kv-eviction-working-set-2026-12.html`（十二月弧线第 13 次：便宜路在内存维度显形——不为注意力不看的数据付房租）
