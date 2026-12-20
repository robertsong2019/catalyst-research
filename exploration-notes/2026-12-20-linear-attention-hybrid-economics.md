# 线性注意力与混合架构经济学：把 KV Cache 从账本上删掉（3:1 的收敛）

**日期：** 2026-12-20（晚间深度研究）
**一句话：** 2025-09 Qwen3-Next（36 GDN + 12 full）与 2025-10 Kimi Linear（20 KDA + 7 MLA）互相不引用地收敛到 3:1 混合比例，2026 年 Qwen3.5/3.6/3.8、Ling、Olmo-Hybrid 全面跟进——固定大小递归状态替换 75% 的注意力层，KV cache 削减 75%、1M 上下文 decode 吞吐 6×；理论侧 Zoology/MQAR 早已证明 recall gap 是叠加记忆的信息论属性而非训练不足；serving 侧的隐藏账单是 prefix cache 必须从"单平面 KV slab"重写成"KV 平面 + 状态 checkpoint 链"的双平面设计。

## 时间线（1992 谱系 → 2026 主流化）

- **1992** Schmidhuber fast weight programmers：外积写、读出即用——线性注意力的祖先
- **1960/2021** Widrow delta 规则（Adaline 时代）→ Schlag/Irie/Schmidhuber《Linear Transformers Are Secretly Fast Weight Programmers》= DeltaNet（先擦后写）
- **2020** Katharopoulos《Transformers are RNNs》线性注意力首现；**2020** GPT-3 论文埋下伏笔：已用"alternating dense and locally banded sparse attention"（为训练算力，非 serving 内存）
- **2023-12** Zoology/MQAR（ICLR 2024）：70M attention > 1.4B Hyena（AR），门控卷积宽度须随序列长度线性增长；混合可收 97.4% 差距
- **2024-03** Jamba（AI21）：首个生产级 Mamba+attention+MoE 混合；**2024** Gemma 2 1:1 SWA 交替；Mamba-2 SSD 把 SSM 与线性注意力统一成矩阵形式
- **2024-12** GDN 论文（Yang/MIT + Kautz/Hatamizadeh/NVIDIA, ICLR 2025）：门控 delta 规则统一 Mamba2 与 DeltaNet + WY 分解 chunkwise 内核；flash-linear-attention 库开源
- **2025-01** MiniMax-Text-01：456B/A45.9B，Lightning 7:1，原生 1M（外推 4M NIAH 近满）；**2025-06** MiniMax-M1：100K 生成长度只用 R1 约 25% FLOPs
- **2025-03** Gemma 3：5:1（窗口从 4096 缩到 1024）；**2025-08** gpt-oss：1:1，SWA 窗口仅 128 + 可学习 attention sink，64Q/8KV GQA
- **2025-07** 系统性混合分析（arXiv 2507.06457）：72 个模型（340M/1.3B × 5 档比例），3:1–6:1 推荐
- **2025-09** Qwen3-Next-80B-A3B：48 层 = [GDN×3, full×1]×12，原生 262k；**2025-10** Michalak 等：剪光 attention 头 recall 塌到 0%，15% 稀疏头即够
- **2025-10** Kimi Linear（arXiv 2510.26692）：48B/A3B，20 KDA + 7 MLA，**公平对比下首次全面超越 full attention**（含 RL 场景），KV -75%、1M decode 6×；KDA = 通道级细粒度门控的 GDN 扩展
- **2026-02** Qwen3.5-397B-A17B（45+15 GDN 进入主线）；Qwen3.6-27B（48+16）；Ling-2.6-flash（28+4）；AI2 Olmo-Hybrid（4B-35B, 3:1）
- **2026-05** zolotukhin：Qwen3-Next GDN 击穿本地引擎刚建好的 prefix cache → 双平面缓存方案
- **2026-11** Lindqvist/Orvieto（arXiv 2611.32969）：线性注意力 recall 容量 ≈ 随状态大小线性增长，LM 规模单层可从 16k 上下文取回数千条关联
- **2026-12** arXiv 2612.28608：对 KV cache/递归状态/conv 窗口分别干预，混合模型事实召回主要靠少数 softmax 层
- **2026** GDN-2：标量门控解耦为通道级 erase/write 双门，统一 GDN 与 KDA
- EMNLP 2026：预训练 Transformer → 混合架构的蒸馏路径（免 from-scratch 训练）

## 核心概念（5 个）

### 1. 线性注意力 = 关联记忆
去掉 softmax 分母后 k/v 的结合律恢复：先算 K^T V 再乘 Q，历史聚合移出 query 路径——**"linear" 指的是这个，不是模型变成线性模型**。自回归下退化为递推：写 S_t = S_{t-1} + v_t k_t^T，读 o_t = S_t q_t。状态是固定大小的 d×d 矩阵，**64k token 和 64 token 的状态一样大**。复杂度：prefill Θ(L²d)→Θ(Ld²)，decode 每步 Θ(Ld)→Θ(d_k·d_v)。代价藏在"superposed"：n 条关联叠加在同一矩阵里，**读出必然碰到每一条曾经写入的东西**——干扰不是近似误差、不是 kernel 不准、不是训练不足，是加法记忆的数学必然（DeltaNet 博客引 Eagleman："The enemy of memory is not time; it's other memories"）。

### 2. 门控 + delta 规则 = 橡皮擦与改写笔
两条改进谱系在 GDN 汇合：Mamba2 的数据依赖标量门控 α_t（快速全局擦除，但不能选择性更新单个 kv）× DeltaNet 的 delta 规则（先预测"这条 key 现在的 value 是什么"，把误差写回去 = 精确替换单条关联，但缺全局清空）。GDN = α_t→0 变纯擦除、α_t→1 变纯 delta。KDA（Kimi）把每头一个标量门细化到**每通道一个衰减**；GDN-2 再解耦 erase/write 双门。NIAH@4K：GDN 92.2% vs DeltaNet 18.6% vs Mamba2 56.2%。chunkwise 训练靠 WY 表示（Householder 积写成 identity + low-rank）保持 tensor-core 友好，FLA 实验里 GLA 在序列 ≥1K 已快过 FlashAttention-2 且差距随长度拉大。

### 3. MQAR / recall gap：理论天花板
Zoology（ICLR 2024）的多查询关联回忆任务形式化了差距：attention 以常数宽度解 MQAR；门控卷积的模型宽度须随序列长度线性增长——**70M attention 打赢 1.4B Hyena**。2026-11 的容量研究给出工程换算：正确取回的关联数 ≈ 随递归状态大小线性增长（状态布局和参数量影响很小），LM 规模单层可从 16k 上下文取回数千条关联。这解释了 3:1 为什么够：**每层召回容量够大，但精确逐位 recall（复制、精确改写）只有 softmax 层做得到**——Michalak：剪光 attention 头 recall 塌 0%，15% 稀疏头即恢复。

### 4. 3:1 混合：分工而非折中
生产配方 = 多数便宜层搬运运行摘要 + 少数昂贵层做精确查找。系统性研究（72 模型）：**LM 质量在 24:1→纯线性的所有比例上几乎平坦，recall 在 3:1 以下显著恶化**——膝点是 recall 的膝点不是 perplexity 的。比例谱系本身就是上下文长度声明：gpt-oss 1:1（SWA 128 窗，128k 上下文）、Gemma 3 5:1（1k 窗）、Qwen 3:1（262k）、Kimi 3:1（1M）、MiniMax/Ling 7:1（1M）、Nemotron-H 1:11（Mamba 为主）。越长的目标上下文，越激进的线性占比——和 cache line 大小是工作集声明同理。反直觉发现：单独跑分最强的线性骨干（GDN）杂交后未必最强，HGRN2@6:1 曾反超 1.2pp。

### 5. 双平面 prefix cache（serving 侧的隐藏账单）
GDN 状态是"所有先前 token 的函数"，不对应任何可复用的前缀 KV slab——**单平面 prefix cache 命中后线性层仍要从头重算**。解法（zolotukhin）：缓存维护两个平面，KV slab（attention 层）+ 状态 checkpoint 链（线性层），共享同一 radix-tree 键；命中后找最近 checkpoint 重放到当前位置再算新 token，**replay 代价被 checkpoint 间隔 C 界住而非 prompt 长度**。逐出策略跨平面同步。物理账（Qwen3-Next 实测配置）：12 个 full 层 BF16 = 24 KiB/token（FP8 减半），262k 全上下文 6 GiB；36 个 GDN 层固定状态 74 MiB 且**必须保 FP32**；对照 Qwen3-32B dense 同上下文 64 GiB。

## 关键洞察（6 条）

1. **这是一次分工收敛而非精度突破**：Qwen 与 Kimi 在 2025Q4/2026Q1 互不引用地落在 3:1，后续 Ling/Olmo/Qwen3.5-3.8 全线跟进——如同 128-byte cache line，收敛发生在经济学层（带宽/内存/HBM 单价）而不是论文层。判断一个架构改动是否会主流化，看第二个独立到达的团队。
2. **recall gap 是叠加记忆的信息论属性，训练救不了**：固定大小加法记忆里 read 必然拖出全部 write 的贡献；delta 规则（1960 年 Widrow 的 lineage）把"写坏一条"变成"改写一条"，门控把"全忘"变成"可控遗忘"，但容量仍 ≈ 线性于状态大小。三条谱系（Mamba2/DeltaNet/二者杂交）最终都撞到同一面墙——所以答案不是"更好的线性层"而是"留 1/4 softmax 层"。
3. **decode 侧收益与基础设施成本极度不对称**：6× decode@1M、75% KV 削减、25% FLOPs@100K 生成、Nemotron-H 47B 比 72B dense 快 2.9×——这些是模型卡会写数字；而 prefix cache 双平面重写、FP32 状态、chunkwise kernel 生态（flash-linear-attention/vLLM 适配）、蒸馏或重训——这些是不写在模型卡上的账。**便宜的路又一次修在别人院子里**（十二月弧线第 N 次出现：模型侧收益，基础设施侧买单）。
4. **prefix cache 抽象从"匹配 token 序列保留 KV slab"升级为"两个平面的 checkpoint 链 + 有界重放"**——与 11-25 checkpoint/replay、12-15 RadixAttention 笔记连成同一条弧线：**序列模型的 serving 历史 = 反复重新发明操作系统**（虚拟内存→工作集→需求分页→双平面缓存+checkpoint 回放）。
5. **"留多少 softmax"是 cache 层级语句，不是准确率语句**：LM 困惑度对所有比例几乎无感，recall 在 3:1 以下陡降——正如 CPU 设计者不会问"要不要 cache"，只问"几级、每级多大"。混合比例谱（1:1→3:1→7:1→1:11）随目标上下文长度单调激进，读作**各家对"长上下文到底卖不卖得动"的下注记录**。
6. **对 agent 栈的直接影响是 prompt 形状**：长共享 system prompt + 多轮短 turn 的 agent workload，恰是状态 checkpoint 最省的场景（checkpoint 打在 system prompt 边界，replay≈0）；反之大量分叉 conversation 的多租户树共享会退化到 checkpoint 间隔 C 的粒度（KV 侧是 token 级 radix 共享）。**换混合模型前先看自己的 prompt 分布长什么样**——这决定省下的 75% 能兑现多少。

## 数字速查

| 数字 | 来源 |
|---|---|
| KV cache -75% / decode 6×@1M / 48B-A3B | Kimi Linear arXiv:2510.26692 |
| 24 KiB/token（12 full 层 BF16）；262k = 6 GiB vs dense 64 GiB | Qwen3-Next 配置实测 |
| GDN 固定状态 74 MiB（36 层 × 2 MiB，FP32） | 同上 |
| NIAH@4K：GDN 92.2% / DeltaNet 18.6% / Mamba2 56.2% | GDN ICLR 2025 |
| 70M attention > 1.4B Hyena；混合收 97.4% 差距 | Zoology ICLR 2024 |
| 100K 生成 ≈ R1 25% FLOPs；64K <50% | MiniMax-M1 |
| Nemotron-H 47B 比 Qwen2.5-72B 快 2.9×（长上下文） | NVIDIA Nemotron-H |
| 混合比推荐 3:1–6:1；LM 平坦、recall 3:1 下陡降 | arXiv:2507.06457（72 模型） |
| 剪光 attention 头 recall→0%；15% 头即恢复 | Michalak et al. 2025-10 |
| recall 容量 ≈ 线性于状态大小；单层@16k 数千条关联 | arXiv:2611.32969 |
| GLA 序列 ≥1K 快过 FlashAttention-2 | FlashLinearAttention |
| HySparse 80B MoE：49 层仅 5 层 full ≈ 10× KV 削减 | arXiv:2602.03560 |
| M1 API：$0.55/M 输入、$2.20/M 输出（1M 窗） | aiblogly |

## 主要来源（25+）

论文：Kimi Linear 2510.26692；Gated Delta Networks ICLR 2025（2412.06464）；Zoology 2312.04927；Eliciting Recall Capacity 2611.32969；A Systematic Analysis of Hybrid Linear Attention 2507.06457；How Hybrid LMs Use Attention and Recurrent State 2612.28608；HySparse 2602.03560；EMNLP 2026 Hybrid Distillation；Michalak et al. 2025。
模型卡/技术报告：Qwen3-Next、Kimi Linear、MiniMax-Text-01/M1、gpt-oss（GPT-3 论文原文佐证交替稀疏）、Gemma 2/3、Nemotron-H、Jamba、Ling-2.6-flash、Olmo-Hybrid、Qwen3.5/3.6。
分析/工程：zolotukhin.ai prefix cache 双平面；Sebastian Raschka hybrid attention gallery + From GPT-2 to gpt-oss；Firmus KV cache 混合模型表；setloop Qwen3-Next 张量级账单；chriswirz GDN 评述；知乎 GDN 原理与代码（Qwen 从业者视角）；axk51013 线性注意力 recall 极限推导；FlashLinearAttention 库；vLLM Qwen3-Next writeup。

## Next Actions（可落地）

1. **自托管选型判据**：统计自己 workload 的上下文分布——若 ≥64k 占比高，Qwen3-Next/Kimi Linear 类混合模型的 KV 节省才兑现；≤16k 且 prefix 命中率高时 dense + RadixAttention 仍可能更便宜。用 `vLLM --max-model-len` 分档实测，别信模型卡营销数字。
2. **本地引擎改造**（若维护推理栈）：prefix cache 上双平面——KV slab + 状态 checkpoint 链共享 radix 键、间隔 C 设在 system prompt 边界、逐出跨平面同步。
3. **追踪蒸馏路径**：EMNLP 2026 的 Transformer→混合蒸馏意味着存量 fine-tune 可平移，2026 上半年值得重估自建模型升级成本。
4. **观察 GDN-2/KDA 通道级门控**：write policy 仍在快速演化（通道级 erase/write 双门），类似缓存替换策略的 Belady 时刻——谁先做对 learnable eviction 谁吃掉剩余差距。
5. **读论文时的过滤器**：只报 LM 困惑度不报 MQAR/RULER 的线性注意力论文可以降权——混合比例的所有真相都在 recall 曲线里。

（笔记完。弧线位置：十二月推理经济学系列第 17 篇——带宽（prefix cache）→ 逐出（KV）→ 计算（spec/MoE）→ 硬件（magnitude）→ 语言（naming）→ **架构（本篇）**：把"存不存"的账本问题换成"摘要 vs 查找"的分工问题。）
