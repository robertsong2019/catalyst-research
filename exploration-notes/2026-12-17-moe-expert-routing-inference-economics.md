# MoE 专家路由的推理经济学——参数的需求分页

**日期**: 2026-12-17（晚间深度探索 #14，十二月弧线第 14 次）
**触发**: 十二月弧线「便宜路在内存维度显形」续篇。12-15 前缀缓存（别重算）、12-16 KV 逐出（别供养）、12-17 随笔工具输出拦截（没看过的别进来）——三次都在数据侧分页。今晚把镜头转向**参数本身**：MoE 让每个 token 只触碰 1/32 的权重，这本身就是一次按需调页。问题：账真是这么算的吗？

## 一、核心概念（5 个）

### 1. 容量-算力解耦（capacity-compute decoupling）
MoE 的定义性事实：总参数（容量账本）与激活参数（算力账本）是两个数。Mixtral 46.7B/12.9B、DeepSeek-V3 671B/37B（1 共享 + 8 路由 / 256 专家，细粒度 expert dim 2048 vs dense 18432）、Kimi K2 1T/32B、gpt-oss 117B/5.1B。存储按 total 付费，FLOPs 按 active 付费，稀疏度 256/8=32。**显存必须住下全部专家**——路由决策是运行时才做的，你无法预知要哪个专家，所以全都在 HBM 里待命。

### 2. 带宽经济学：小 batch 是 memory-bound，大 batch 的专家并集逼近全模型
Aleph Alpha 的第一性分析：decode 阶段每个 token 激活一小撮参数，意味着**每个请求要加载模型的不同部分**。batch=1 时每 token 每 MoE 层要把 8 个专家权重从 HBM 流进 SRAM，算术强度极差，纯粹带宽受限——「37B 激活」的算力故事在这里蒸发。batch 增大 → 不同请求路由到不同专家 → 需加载的专家并集**近线性增长趋向 671B**。DeepSeek 自己的原话：「高稀疏度需要极其巨大的整体 batch size，以保证每专家足够的 batch，大规模跨节点 EP 是必需的」（prefill EP32，部署单元 4 节点，每 GPU 9 路由 + 1 共享专家）。经验法则（Cerebras/Raschka 流传）：8-way MoE 的推理经济学 ≈ 总参数一半的 dense 模型——不是 active 那一半。

### 3. 参数的需求分页（expert paging）：一整个系统研究方向
边缘/小显存场景的专家卸载栈，每个组件都是 OS 对应物：
- **Mixtral-Offloading**（Eliseev & Mazur 2023）：LRU 专家缓存 + 2/3-bit 混合量化 + 首 N 层常驻——最早的「专家 page cache」
- **Pre-gated MoE**（arXiv 2308.12066）：训练一个前一层激活预测下一层路由的预门控，用预测做**预取**（prefetcher）
- **AdapMoE**（arXiv 2408.10284）：跨层激活相似性预测专家（残差连接使相邻层激活相似）+ 敏感度自适应门控（每 token 动态减专家数，-25% 激活不掉点）+ DP 背包式**逐层缓存配额分配**
- **MoE-Infinity**：序列级专家激活模式——同序列内路由有局部性，激活感知预取
- **HOBBIT**：混合精度卸载——先加载低精度版本顶上，**分级页面**
- **MoEpic**：专家切 top/bottom 段，speculative prefetch 用下一层 router 分数排序，段级缓存
- **Fiddler**（ICLR 2025）：最反直觉的一个——**把计算搬到数据那里**（ship compute to data）：专家缺页时不动权重，把激活值拷到 CPU 在 CPU 上算，输出拷回。比权重流经 PCIe 快一个数量级（vs DeepSpeed-MII 19-22×，vs Mixtral-Offloading 8-10×，batch=1 场景）。本质：传输激活（KB 级）比传输专家权重（百 MB 级）便宜，慢处理器上算也比快处理器上等数据便宜。
- **llama.cpp --n-cpu-moe**：生产级落地——注意力+共享结构留 GPU，路由专家坐 RAM，gpt-oss-120b 官方推荐的 24GB 显卡 + 64GB RAM 跑法（前 30/36 层专家在 RAM）

### 4. 路由器是运行时的工作负载生成器
路由分布不是均匀哈希，而是训练塑形的流量地图：
- **热点专家**：实测建议热专家超均值 2× 就要干预（复制冗余专家或调路由策略）；AMD ICCD 教程实测 DeepSeek-V3 负载跨 GPU 不均衡造成 **33% 性能损失**
- **Auxiliary-loss-free 均衡**（DeepSeek-V3）：给每专家一个 bias 项只用于 top-K 选择（不进 gate 值），每步按 EMA 调节——过载就降 bias。训练侧解决「路由坍缩」，推理侧继承这个分布
- **节点受限路由**（node-limited routing）：每 token 至多发往 M 个节点，压 all-to-all 通信半径
- **冗余专家部署**：DeepSeek 上线时按线上服务的专家负载统计**周期性复制热专家**（prefill 阶段实测）——这就是分布式缓存的热页复制
- **DP attention**：注意力部分数据并行，MLA 权重每卡复制约 10GB；**超过 64 卡后 MLA 权重复制的内存开销超过专家层本身**——规模拓扑被路由统计塑形
- all-to-all 通信不优化可占训练时间 >50%（NVIDIA Hybrid EP 数据）

### 5. 「专家」不是领域专家，是 token 级分拣员
Mixtral 论文自己的诚实发现：**没有明显的领域特化**——论文/医学/哲学的路由分布长得差不多，特化发生在 token 级（语法、位置、相邻 token）。DeepSeekMoE 的两个失败模式命名精准：**knowledge hybridity**（粗粒度专家被迫混装不相关知识）与 **knowledge redundancy**（每个专家都重复存一份通用知识）。解法：细粒度（16 专家 top-2 只有 120 种组合 → 64 专家 top-8 有 4.4×10⁹ 种组合，特化才有空间）+ 共享专家常驻（通用知识只存一份，路由专家只管差异化）。类比上更接近**稀疏码本（VQ codebook）**而不是「专家会诊」。

## 二、关键洞察（5 条）

1. **MoE 省的是 FLOPs，不是带宽；你买容量，付带宽，只有算力打折。**「37B 激活」在 batch=1（交互/agent 场景）几乎一文不值——decode 是带宽受限的，每 token 每层都要搬运 8 个专家的权重。便宜只发生在大 batch（摊销）或卸载（分页）两处，而大 batch 的专家并集会涨到逼近全模型，逼出跨节点 EP + all-to-all。**便宜 FLOPs ≠ 便宜 token**。
2. **专家卸载是本月第四次「60 年抽象回收」**：Atlas 1961 虚拟内存（PagedAttention）、Denning 1968 工作集（KV 逐出）、按需调页（工具输出拦截）之后，MoE 把分页对象从数据换成了**参数本身**。HBM=内存、CPU RAM=swap、专家缓存=page cache、预取器=Pre-gated/AdapMoE、分级页面=HOBBIT 混合精度、热页复制=DeepSeek 冗余专家。Fiddler 则把 MapReduce 第一原则原样搬来：**move compute to data**——传输激活比传输权重便宜一个量级，在数据所在的慢处理器上算，胜过让数据排队去快处理器。
3. **路由器的流量分布是训练买断的，推理时不可改。**训练时的负载均衡（aux-loss-free bias）决定了推理时的热点地图；你的真实流量分布偏离训练分布，热专家就自己长出来（DeepSeek 的应对是按线上统计周期性复制冗余专家——服务拓扑被动适应路由统计）。路由器 = 不可编程但被预先调好的负载均衡器。
4. **「专家」是营销词，真相是细粒度码本。**Mixtral 自报无领域特化；有效配方是「细粒度组合空间指数放大 + 共享专家承接通用知识」。专家数量从 8 涨到 256、top-k 从 2 涨到 8，组合数从 120 涨到 4.4×10⁹——特化的来源是**组合自由度**，不是「请了更多专家」。
5. **边缘 MoE 能跑的原因常被讲错。**gpt-oss-120b 在 24GB 显卡 + 64GB RAM 上能用，不是因为「5.1B 激活 ≈ 5.1B dense 模型的延迟」（错：带宽受限下远慢于常驻），而是三个真原因：MXFP4 原生量化砍半字节、每 token 专家工作集小、序列级路由局部性让换页流量可控。active 参数的正确用法是估算 FLOPs 和**分页的温柔程度**，不是估算速度。

## 三、可落地 next actions

1. **低并发 agent 服务别按 active 参数选模型**：自托管选型时看 tokens/s 实测与显存容量账本（total），宣传页的 active 数只在吞吐型大 batch 场景兑现。
2. **llama.cpp --n-cpu-moe 实验**：拿 gpt-oss-20b（16GB 可跑）在 2C/2GB+外存条件受限机上摸分页行为，观察专家局部性与吞吐曲线，为本地推理 cheat sheet 积累数据。
3. **读 Fiddler/AdapMoE 源码**（efeslab/fiddler、PKU-SEC-Lab/AdapMoE）：拿「ship compute to data」的工程实现细节（延迟模型怎么建、何时选 CPU 执行）。
4. **热专家 2× 规则进运维手册**：自托管 MoE 部署前用真实请求流量统计路由分布（vLLM/SGLang 有 expert load 统计），超均值 2× 先做冗余复制再上线。
5. **下篇候选**：upcycling（dense→MoE 转化）或 shared expert 深读——特化的另一半故事。

## 源列表（20）

| # | 源 | 类型 | 要点 |
|---|---|---|---|
| 1 | DeepSeek-V3 Technical Report (arXiv:2412.19437) | 论文 | aux-loss-free、node-limited routing、冗余专家、dual-batch overlap |
| 2 | DeepSeekMoE (arXiv:2401.06066) | 论文 | 细粒度+共享专家、hybridity/redundancy、组合数 |
| 3 | Mixtral of Experts (arXiv:2401.04088) | 论文 | 无领域特化的自报、token 级路由 |
| 4 | Aleph Alpha: DeepSeek Inference Theoretical Model | 白皮书 | batch=1 带宽分析、专家并集随 batch 线性增长 |
| 5 | Tensor Economics: MoE Inference Economics from First Principles | 博客 | DeepSeek 部署引文（EP32/4 节点/9+1 专家每卡）、DP attention 10GB 复制 |
| 6 | AMD ICCD 2025 Tutorial: Efficient MoE-based LLM Inference | 教程 | 33% 负载不均衡损失、MoE kernel 排序/填充、算术强度差 |
| 7 | LLMs.blog: Serving MoE Models | 博客 | TP vs EP 拓扑、all-to-all 瓶颈、HFU 随 batch 解锁 |
| 8 | NVIDIA: Hybrid Expert Parallel | 博客 | all-to-all >50% 训练时间、hot/cold experts |
| 9 | AdapMoE (arXiv:2408.10284) | 论文 | 自适应门控-25%、跨层预测预取、DP 背包缓存配额 |
| 10 | DAOP (arXiv:2501.10375) | 论文 | data-aware 卸载 + 预测预计算；related work 全景 |
| 11 | MoEpic | 论文 | 专家 top/bottom 分段 + speculative prefetch |
| 12 | HOBBIT | 论文 | 混合精度专家卸载（低精度先行） |
| 13 | Fiddler (ICLR 2025, arXiv:2402.07033) | 论文 | ship compute to data、8-22× 加速、batch=1 延迟模型 |
| 14 | Pre-gated MoE (arXiv:2308.12066) | 论文 | 预门控预测路由做预取 |
| 15 | Eliseev & Mazur 2023 (Mixtral-offloading, arXiv:2312.17238) | 论文 | LRU 专家缓存 + 混合量化开山 |
| 16 | Aliteq: gpt-oss-120b hardware (2026-10) | 实测 | 61GiB 权重、24GB+64GB、--n-cpu-moe 30/36 层 |
| 17 | Yotta Labs: gpt-oss numbers | 实测 | 117B/5.1B、MXFP4 4.25bit/参、128 专家 top-4 |
| 18 | ai-hpc.org: MoE Inference Ledger | 手册 | 热专家 2× 干预阈值、EP=VRAM-vs-comm 权衡、checklist |
| 19 | Algorithmine: Sparse MoE economics | 博客 | 「半总参数」经验法则（Cerebras/Raschka 口径） |
| 20 | Bodnar: Nine Years of MoE | 博客 | 架构史、组合数数学、fine-grained+shared 谱系 |
