# 确定性的价格——temperature=0 的谎言与非确定性经济解剖

**日期:** 2026-12-27（晚） · **系列:** 十二月弧线收官后新线程 · 刻度层/计量层开张（前篇：12-27 晨 供给层、12-26 晚 环境层）
**主题:** 「temperature=0 就是确定性」这一行业默认假设的完整解剖：浮点非结合律 × 动态批处理 → batch invariance、脆弱 token 与蝴蝶效应、MoE 双重不确定性、on-policy RL 的暗中降级、确定性作为可选 SKU 的定价表（batch-invariant kernels / verify-rollback / padding / margin 门控）、评测统计学正解——把计量本身的误差变成一等公民
**源数:** 25+（Thinking Machines "Defeating Nondeterminism" / He et al. 2408.04667 / 2506.09501 LayerCast / LLM-42 SOSP26 2601.17768 / CoRun 2608.14376 / MarginGate 2605.30218 / TP-size 2511.17826 / 2406.10229 / Spark-LLM-Eval 2603.28769 / 2509.09705 / Taming Bitwise 2609.11356 / Megatron bitwise 笔记 / vLLM+SGLang 官方文档 / PyTorch 2.16 Reproducibility / PyTorch DevTools 演讲 / OpenAI cookbook seed / Judgment Drift / floswald / phonism / hidekazu-konishi / marclvr MoE ×2 / Spheron / Modular handbook / emergent.sh）

---

## 一、现象层：同一个 prompt 的 80 种答案

把行业默认信念「temp=0 = 可复现」放进实验，三个不同层面的数字都说不：

- **自家 vLLM**（Thinking Machines Lab 实验）：Qwen3-235B-A22B、temperature=0、非思考模式，同一 prompt 采 1000 次 completions——得到 **80 种不同答案**，最常见的一种只出现 78 次。纯 greedy 解码，输出不重复
- **API 侧**（He et al. 2408.04667，v5 2025-04）：5 个主流 LLM × 8 任务 × 10 runs，全部配置成"确定性"——**精度波动最高 15%，最好与最差 run 的差距最高 70%**；字符串级几乎从不一致（TARr@10 低），解析出答案后好一些（TARa@10 高）——**不稳定的是文本层，致命的是下游解析层**。与圈内人分享后得到一句定性：非确定性或许是高效利用算力（**输入缓冲区里混合多请求**）的本质属性，"短期内不会消失"
- **判定漂移**（Judgment Drift 实测）：7 项判定任务，gpt-4o 在 harness 默认（temp 未设→1.0）下 4/7 不可复现；显式 temp=0 降到 2/7；**加 top_p=0.1 零改善，加 top_k=1 强制 greedy 也一个都救不回来**——Sonnet 4.6 剩 1/7。若只有最高概率 token 被选中仍会翻，说明**非确定性发生在采样之前的 forward pass 里**
- **官方口径**：OpenAI 文档自己写 seed 是 "best effort"——同 seed 同参数同 system_fingerprint 也只承诺"mostly"，实测社区报告 85-95% 复现率；Anthropic 干脆不暴露 seed 参数。**API 的确定性从来不是合同条款，是许愿**

## 二、根因：不是随机数，是「邻居」

排除法先杀掉一个流行假说：**GPU 并发/线程调度/atomicAdd 不是主因**。单卡、固定 batch size 下同一输入反复推理，输出 bit 级一致——主流 kernel（cuBLAS GEMM、RMSNorm warp reduction、FlashAttention tile）的 reduction 顺序对固定形状是固定的。

真正的因果链是：

**浮点加法不满足结合律**（(a+b)+c ≠ a+(b+c)）× **reduction 树的形状是 batch size 的函数** = 同一请求的数值结果取决于当时谁跟它合批。

- kernel 的 tiling/分块策略按并行度自选：batch 小时把 reduction **split 到多个核**提高占用率——分组方式一变，求和顺序变，末位变
- 服务端**连续批处理（continuous batching）**按在途负载动态组批——负载对用户是非确定的。TM 的合成判词：**"把 kernel 不变的性质（batch size）与该性质的非确定性（服务器负载）复合，得到的就是非确定性系统"**
- 所以**你的输出可以因为别人的请求恰好同时到达而改变**——prompt 字节一致、seed 一致都救不了，因为 seed 固定的是 logits 之后的 RNG，而 logits 之前的世界已经动了
- **这不是 GPU 专利**：CPU、TPU 服务端同样存在此来源（换硬件不解决问题）；反过来，换 GPU 型号、换 TP 数、换 batch 形状、换 kernel 后端（PyTorch SDPA 各后端间不保证 bitwise 一致）、换引擎版本，每个都是独立的非确定源

术语化：**batch invariance**——对 batch 中任意样本 x_i，输出 y_i = K'(x_i) 只依赖 x_i 自身，与邻居无关。标准 kernel 实现普遍不满足。根因不在算法，在**性能优化与确定性在同一颗 kernel 里互斥**：追求吞吐就要按形状自适应分块，追求确定就要钉死一棵 reduction 树。

## 三、误差传播的物理学：翻转稀疏，放大指数

微小的末位差怎么变成完全不同的回答？两层机制：

- **脆弱 token**：当 top-1 与 top-2 的 logit 差（margin）小于累计数值误差（~80 层 × 10⁻⁷ 量级），argmax 翻转。实测翻转是**稀疏**的：MarginGate（2605.30218）测五个模型，同步解码步的翻转率 **0.3-1.3%**（Llama-3.1-8B 在 MATH500 上 0.48%）；K/V 表示在翻转前保持平坦，**低 margin 暴露了几乎全部翻转风险**
- **蝴蝶效应**：自回归生成的每一步以自己的输出为下一步的输入——第一个翻转 token 之后整条生成轨迹分岔。2506.09501 给出最重的实测：DeepSeek-R1-Distill-Qwen-7B（bfloat16 + greedy），仅因 GPU 数量/型号/评测 batch size 不同，**精度波动最高 9%，回答长度差最高 9,000 个 token**——推理模型最惨，因为早期 token 的舍入差会**级联进整条思维链**

两个工程推论：(1) **margin 是免费的翻转风险探测器**（logprobs 顺手可得）；(2) 想从计算精度侧根治，代价是把算的全过程升 FP32——LayerCast（2506.09501）的折中方案是**权重存 16-bit、计算全 FP32**，内存效率与数值稳定兼得。

## 四、MoE：数值 + 结构双重不确定性，外加隐私通道

MoE 把问题乘了个系数：

- **路由翻转**：gating 分数接近时数值扰动改变 TopK 选择——token 走不同的专家，输出路径性分岔；**专家容量（capacity）溢出丢 token** 时，谁被丢取决于批内竞争，又一层批耦合
- **训练-推理路由不一致**：同条件下重复 forward pass 专家选择可分岔；对 RL 是硬伤——on-policy 要求 rollout 与训练同策略，路由漂移直接污染 logprob 口径
- **co-tenancy 隐私通道**（Yona et al.）：Expert-Choice 路由 + 容量限制下，与受害者同批的攻击者可通过**自己哪些 token 被丢弃**反推受害者 prompt——非确定性不只是可靠性问题，还是信息泄漏面。修法方向：dropless / token-choice / 打乱批内顺序加随机性

## 五、RL 侧的暗中降级：on-policy 变 off-policy

被非确定性伤得最深的是 RL 训练：

- SGLang 官方文档原话：**"推理结果的不确定性会把 on-policy RL 暗中变成 off-policy RL"**——训练的策略与产生数据的策略悄悄不再一致，这是**正确性问题**而不只是噪声
- vLLM：**"RL 已被证明会放大 trainer 与 sampler 间的微小数值错配，导致非确定且不稳定的训练行为"**
- 结构形态（2511.17826）：训练引擎常用 FSDP（TP=1），rollout 引擎为吞吐用多卡 TP——**TP 数不一致 → 同一 token 的 logprob 系统性错配**；该论文专门做了跨 TP size 的确定性推理
- 训练侧同族问题（Megatron Core bitwise-deterministic 笔记）：万亿参数一步做万亿次浮点 reduction，顺序常由"谁先到"决定（atomic add、autotuner 的选择、集合通信到达序）——loss spike 无法复现、断点续跑与原跑漂移、A/B 测试读不出来。修复是一个**三层 CI**：recipe 级 --deterministic-mode（拒绝已知非确定路径而非静默运行）、kernel 级字节比对、模块级跨并行策略比对——**验证用 tensor hash 不用打印的 loss**（loss 相同时梯度低位仍可能不同）

## 六、修复家族定价表：确定性是一个 SKU

2025-09 TM 开源 batch-invariant-ops（FlexAttention/RMSNorm/MatMul 三件套 + vLLM demo）之后，修复演化成四条路线，各有价签：

| 路线 | 代表 | 价格 | 适用 |
|---|---|---|---|
| **全局 batch-invariant kernels** | TM batch-invariant-ops → vLLM `VLLM_BATCH_INVARIANT=1`（beta）、SGLang `--enable-deterministic-inference` | SGLang 实测均值 **-34.35% 吞吐**（24.4-46.0%）；TM 原版报告 **-61.5%**，CUDA graphs 找回约 2.8×；vLLM Llama-3-70B 因确定性 AllReduce **>80% 退化**；TM 自测 Qwen3-8B 26s→55s（优化 attention 后 42s） | 全量要确定性的服务（RL rollout/审计） |
| **选择性 verify-rollback** | LLM-42（SOSP 2026） | 观察到"一致状态下下一个 token 大概率一致"→ 快路径非确定解码 + 固定形状验证重放，只对要确定性的请求付费：**1/9 请求要确定性时吞吐 1733 tok/s，距非确定基线仅 3%**，比 SGLang-det 高 37%；90K 请求实证 | 混合负载（少数请求要确定性） |
| **形状控制/padding** | CoRun（2608.14376） | 发现大多数 kernel 其实 **position-invariant**（输出只随输入总形状变）→ 固定形状 + padding 即可确定性，无需特制 kernel；逐项开销：MatMul 组 +8.61-19.16ms、attention +13.97ms、RMSNorm 仅 +0.20ms；端到端确定性契约用自回归归纳法证明 | 想复用存量 kernel 的引擎 |
| **margin 门控验证** | MarginGate | 翻转稀疏（0.3-1.3%）且 margin 可预测 → 高 margin 步走 BF16 快路，**只验证低 margin 步**（FP32 重放），确认错配就修复当前 K/V 列 | 已有高精度校验路径的系统 |
| **编译器级定序** | PyTorch deterministic reduction ordering（eager 与 torch.compile 间 bitwise 等价） | 实测 **BF16 ~98% / FP32 ~94% 性能**——最便宜的一档；限制：只管 reduction 顺序，不管跨后端/跨硬件 | 训练侧与编译管线的可复现 |

配套经济事实：**两个确定性实现彼此也不 bitwise 相等**（tile 形状即算术，Taming Bitwise 2609.11356）——"确定性"必须指定到实现与环境（硬件+版本+拓扑），vLLM 文档明确只在同硬件同版本内承诺复现；autotuner 在数百配置里选不出哪些彼此 bitwise 一致，因为速度与一致是两套度量。

经济学总结：**合批是 GPU 吞吐的心脏，合批与确定性天然相斥**——所以确定性注定被定价为可选 SKU（flag / per-request / per-step），而非默认。修复家族的演化方向一致：**从全局税（换 kernel 全体变慢）走向按需计费（谁的请求要确定性谁付）**——LLM-42 按请求、MarginGate 按步、CoRun 按形状。

## 七、评测的统计学欠账

行业默认是"报一个分数"。方差证据说这是欠账：

- 2406.10229（10 个不同 seed 的完整预训练 × 210 checkpoints）：**seed 方差、bootstrap CI、单调性**三层度量——单点分数掩盖的决策噪音，在开发期同样存在
- 单 run 评测一个非确定系统**在统计上无意义**（Future AGI / floswald 共同结论）；floswald 面向经济学期刊提出**报告标准**：固定 prompt 后仍有四类非确定源（采样 RNG / 服务端批 / 后端版本 / 模型快照），论文与复现包应逐项声明
- Spark-LLM-Eval（2603.28769）示范工程化：每个指标带 bootstrap CI，模型比较带配对检验；**内容寻址的响应缓存**（Delta Lake）让迭代指标定义不必重跑推理——统计严谨与评测成本可以兼得
- 2506.09501 的反直觉建议：**资源够就别用 greedy 单 run**，改非零温度多次采样报均值+方差——把"确定性幻觉"换成"分布诚实"
- 判定级正解（Judgment Drift / AI playbook 共识）：**按语义等价验收，不按字节等价**；同义词丰富的散文天然比枚举约束的输出分岔得多

## 八、回环定位与自指标本

十二月弧线把账本记完了：环境=出题人、验证器=判卷人、供给=工具从哪来。今晚问的是**刻度本身**——温度计的 0 度是不是真的 0 度。这是显示层 bug 家族（08-24/08-25/09-03）的终极形态：**这次不稳定的不是报表，是测量仪**。

自指标本（照例，三处直接对上）：
- amg 的 **PYTHONHASHSEED=7 + 指纹三件套**（data_sha256/data_file/pythonhashseed 进 report config）= "确定性必须钉到环境元组"的最小手工版
- **「跨 run 差异 <5 题一律视为噪声，逐 qid 归因才算数」**（C527b 起的永久纪律）= margin 门控思想的手工版——翻转稀疏所以先算噪声带，低于带不动结论
- **C527b tie-jitter 家族**（管线内未播种 random. 导致同分 tie-break 抖动）= 本机版"seed 固定的是 logits 之后的 RNG"——钉 hash seed ≠ 钉住一切，与"seed 修不了 logits"同一条定理
- 未做的：本机评测从未量化过**重复运行方差基线**（见 next actions 第 1 条）；也没有记录 top1/top2 margin 做翻转预警

---

## 核心概念（5 个）

1. **Batch invariance（批不变性）**：y_i = K'(x_i) 只依赖样本自身；标准 kernel 不满足——tiling/reduction 策略随 batch size 变化，× 服务端负载非确定（连续批处理）= 系统级非确定。CPU/TPU 同源
2. **脆弱 token 与蝴蝶效应**：top1-top2 margin 小于累计数值误差（~L×10⁻⁷）时 argmax 翻转；翻转稀疏（0.3-1.3% 解码步）但经自回归反馈指数放大——R1 级推理模型实测 9% 精度差 / 9000 token 长度差
3. **确定性税与按需计费**：batch-invariant kernels 全局 -34~62% 吞吐（合批吞吐与确定性相斥是结构性矛盾）；修复演化方向 = 从全局税到选择性计费（LLM-42 按请求 3% 距离 / MarginGate 按步 / CoRun 按形状）
4. **on-policy 暗中降级**：rollout 非确定性使"训的策略=生数据的策略"悄悄失守（SGLang/vLLM 官方定性），TP-size 错配（训练 FSDP=1 vs rollout 多卡）是结构形态——RL 不稳定里有相当一块是数值基建问题
5. **单次评测的统计学欠账**：固定 prompt 后仍有四类非确定源；单 run 分数是无 CI 的点估计；正解 = 多 run 均值 + bootstrap CI + 配对检验 + 语义等价验收

## 关键洞察（5 条）

1. **随机性从来不在你以为的地方**：temp=0 关掉的是采样 RNG，但 logits 本身已是服务器负载的函数——**你的输出可以被别人的请求改变**；seed 固定的是 logits 之后的随机数，不是 logits 之前的世界。top_k=1 都救不回的翻票，说明非确定发生在 forward pass 里
2. **确定性与吞吐是同一枚硬币**：合批（co-mingling）是 GPU 经济学的核心，圈内人明说非确定性是高效算力利用的本质——所以确定性被市场定价为**可选 SKU**而非默认；四个修复家族的共同演化方向就是把全局税改按需计费
3. **检测比预防便宜一个数量级**：翻转稀疏且 margin 可预测——与其全程付 34% 税换 batch-invariant kernel，不如监控 logit margin 只验证脆弱步。amg 的"<5 题差异=噪声"纪律是这个思想的先验手工版
4. **RL 是非确定性的最大受害者兼放大器**：on-policy 被暗中变 off-policy 是正确性事故不是统计噪音；MoE 路由漂移 + TP 错配 + 训练侧 atomics/autotuner 三路夹击——训练稳定性问题里有相当比例其实是数值基建问题（Megatron 三层 CI 是工业答案）
5. **评测要还统计学欠账**：temp=0 单 run 报分数是行业陋习——精度方差 9-15% 的量级下，不少榜单名次差距落在噪声带内；bootstrap CI + 显著性检验应成标配，响应缓存把统计严谨的成本压到可承受

## Next Actions（可落地）

1. **重复运行方差基线**：amg/本机评测管线加一步——同一评测固定 seed+batch 形状跑 3-5 次，量化 per-benchmark 方差带，写进 report config 指纹（与 PYTHONHASHSEED 同级）；此后所有"提升 X 分"结论必须先过噪声带
2. **外部 API 评测改统计口径**：N=5 采样报均值±极差；差异 < 方差带不给结论——把「跨 run 差异<5 题视为噪声」从经验规则升级为报告制度（floswald 报告标准的本机版）
3. **margin 日志**：评测管线顺手记录 top1/top2 logit margin（vLLM logprobs 已可得），低裕度题打翻转风险标——MarginGate 思想的手工版，成本近零
4. **自托管确定性开关预案**：若 amg 未来上 RL 微调，评估 vLLM `VLLM_BATCH_INVARIANT=1` / SGLang `--enable-deterministic-inference` 的 ~34% 税是否可接受，或按 LLM-42 思路只对训练轨迹类请求开确定性
5. **博客**：今晚产出《temperature=0 的谎言——LLM 推理的非确定性经济学》，刻度层开张篇

---

**来源主目**：Thinking Machines Lab: Defeating Nondeterminism in LLM Inference（2025-09，He et al.）· batch-invariant-ops（GitHub）· He et al. arXiv:2408.04667 v5（Non-Determinism of "Deterministic" LLM Settings，TARr/TARa）· arXiv:2506.09501 v2（Numerical Sources of Nondeterminism，LayerCast，R1 9%/9000 token）· LLM-42: arXiv:2601.17768（SOSP 2026，verified speculation，selective determinism，90K 请求）· CoRun arXiv:2608.14376（position invariance，padding，逐算子开销）· MarginGate arXiv:2605.30218（稀疏翻转 + margin 门控验证）· arXiv:2511.17826（跨 TP size 确定性，训练-推理错配）· arXiv:2609.11356（Taming Bitwise Behavior，tile 即算术，≤20% 成本）· arXiv:2509.09705（小模型重复试测一致性）· arXiv:2406.10229（Quantifying Variance in Evaluation Benchmarks，10 seeds/210 checkpoints）· Spark-LLM-Eval arXiv:2603.28769（bootstrap CI + 响应缓存）· vLLM batch invariance 文档 + VLLM_BATCH_INVARIANT（beta，2026-09）· SGLang Deterministic Inference 文档（34.35% 实测，seed 42，GRPO 场景）· PyTorch 2.16 Reproducibility notes（SDPA 跨后端不保证 bitwise）· PyTorch DevTools 2026 演讲：Deterministic Reduction Ordering（eager/compile bitwise 等价，98%/94%）· Megatron Core Bitwise-Deterministic Pretraining 阅读笔记（三层 CI，root-cause 目录）· OpenAI Advanced Usage / Cookbook: Reproducible outputs with the seed parameter（best effort + system_fingerprint）· Judgment Drift（shuji-bonji，top_k=1 实测）· floswald: Randomness in LLMs（四类源+报告标准）· phonism LLM Notes 根因分析（脆弱 token 1-5% 估计，中文版同站）· hidekazu-konishi: Reproducible LLM Inference 综述 · marclvr MoE blog（Yona et al. co-tenancy 攻击）· Spheron: vLLM Batch Invariance（34.35%/61.5%/2.8×/CUDA graphs）· Modular LLM Inference Handbook: Deterministic inference · Future AGI: Non-Deterministic LLM Prompts 2026（复现阶梯）· emergent.sh: Deterministic LLM Inference Across GPU Generations, Vendors · Medium siddhantg314: Defeating nondeterminism in practice（vLLM V1 工程细节）
