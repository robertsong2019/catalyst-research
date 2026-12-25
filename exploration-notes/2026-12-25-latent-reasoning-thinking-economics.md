# 潜空间思考经济学——当推理不再按 token 计费

**日期:** 2026-12-25（晚） · **系列:** 十二月弧线 · 思考层开张（前篇：12-24 接口层、12-25 晨 验收层）
**主题:** reasoning token 的账单结构、COCONUT/递归深度两范式、token 省了账单没省的服务侧真相、潜思考超能力的两次打脸、ThoughtSteer 静默劫持与 CoT 监控性的终点
**源数:** 20+（COCONUT/Huginn 原文与访谈、A Survey on Latent Reasoning、The Latent Space 37 作者综述、SWITCH EMNLP26 Findings、Abstract-CoT、Supervised Thinking States、Are LRMs Easily Interpretable?、ThoughtSteer、连续深度批处理/RLT 服务侧论文、BenchGecko/aicostcheck/dev.to 计费口径 ×4、Beyond Tokens 多智能体综述）

---

## 一、先看账单：思考是看不见的，但按最贵一档收费

reasoning 模型的 API 响应里藏着一个反直觉结构：`completion_tokens: 8500`，你看得见的答案只有 2,100 token，剩下 6,400 个是 reasoning tokens——**内容不可见，按 output 价计费**。OpenAI 文档原话：它们"not visible via the API, but still occupy space in the context window and are billed as output tokens"。output 是价目表上最贵的一档：GPT-5 $10/M、o1 $60/M、o3-pro $80/M、GPT-5 Pro $120/M、GPT-5.2 pro $168/M。

各家口径一张表（2026-12 数据）：

- **倍率**：reasoning/可见输出比 2–20×，随任务爬升——简单问答 0.5–1×、多步数学逻辑 3–5×、复杂代码生成 5–10×。同一请求 o3 中等思考比 GPT-5 贵 4.8×、重思考 13.8×、o3-pro 重思考 **138×**
- **占比**：Claude Opus 5.5 上，reasoning 占 agent loop 月账的 **65.2%**、coding agent 67.2%、batch 54.5%——"visible answer is the small part, thinking is the product you are actually paying for"
- **行业判词**：BenchGecko——2026-04 起"每家大厂都有 reasoning model，reasoning token billing 是 finops 第一大意外"
- **透明度光谱**：OpenAI 起初连数量都藏（2025 初社区压力逼出 count，内容仍藏）；DeepSeek R1 直接可见推理；Anthropic 给 budget + count；个别厂商按 input 价收（思考近乎免费）——**同一物理行为，价签差 100×**
- **通缩曲线**：o1-pro $150/$600 → gpt-5.5-pro $30/$180，两年 8× 降价；但 gpt-5.5-pro 对 gpt-5.5 恰好两列都 6×——**pro 档已经开始按"聚合模型工作量"计价，而不是按 token 特性计价**（伏笔，第四节回收）

结构性观察：**CoT 是思考的计量器**。按 token 计费的世界里，"想得多"天然可计量——想多就写多，写多就多收钱。今晚的主线是：新一代模型开始**不写也能想**，计量器随之失灵。

## 二、第二条轴：Coconut 的连续思考与 Huginn 的递归深度

**Coconut（Hao et al., arXiv:2412.06769，Meta+UCSD，2024-12）**：在 `<bot>`/`<eot>` 边界之间，模型把上一位置的 last hidden state 直接当作下一位置的输入 embedding——不经过 LM head 解码、不做 embedding lookup，推理过程整体搬进连续潜空间。全程可微，端到端梯度训练。关键发现：连续思考可以**同时编码多条候选推理路径**——天然呈现 BFS 式探索，而逐 token 的 CoT 每步都被迫提前坍缩到一条确定路径。数字：ProsQA（需要规划的逻辑题）**97.0% 准确率 / 14.2 token，对照 CoT 77.5% / 49.4 token**——准确率涨 20 点的同时 token 省 3.5×。但 GSM8k 上 34.1% vs 42.9%——**潜思考赢在搜索型任务，输在计算型任务**，这个边界两个月来没人推翻。

**Huginn（Geiping et al., arXiv:2502.05171，2025-02）**：架构三段式 prelude(2层)→core(4层)×R→coda(2层)，3.5B 参数 / 800B token 预训练，无任何 reasoning 专用数据。测试时把 R 从 4 拧到 32：ARC-C 27.99→38.23、ARC-E 49.07→69.91、HellaSwag 43.46→65.21、GSM8K（无 CoT prompting）r=1 时 0%→r=32 时 34.8/42.1；FLOPs 换算相当于 ~50B 非递归模型（作者强调是计算量换算非性能等价）；R 拧到 128–256 后收益平台化；数学/逻辑类任务收益显著，知识型（MMLU）平坦。工程上三个免费附件：**per-token 自适应深度**（难 token 多循环）、早停、跨迭代 KV cache 复用。训练侧用 Poisson-log-normal 采样 R（均值 32）+ 只回传最后 8 个 pass 的截断 BPTT。Geiping 访谈里那句话是本节的钥匙：**"the compute axis is disentangled from the output axis"——计算轴与输出轴解耦**。

谱系值得记：ACT（Graves 2016）→ Universal Transformer（Dehghani 2018，自适应深度是卖点）→ PonderNet（2021）→ Looped Transformers（Giannou 2023）→ Huginn（2025）→ 2026 成建制（Ouro 1.4B、RLT、SMELT、连续深度批处理）。**一条八年没断的线，从"训练技巧"熬成了"推理经济学"**。

综述侧已两卷：A Survey on Latent Reasoning（arXiv:2507.06203，按 activation-based / embedding-based 分类）；The Latent Space（37 作者 / 16 机构，2026-04，mechanism×ability 两轴七域，宣称"AI 正从 thinking in words 转向 thinking in vectors"）。Awesome-Latent-CoT 清单 2026 年新增 SPOT（span 级 pause-of-thought）、Tyler（typed latent：何时想/想什么/想多少）、Dropout-GRPO、残差流持久记忆、∇-Reasoner（推理时在潜空间直接跑梯度下降）——**词表化、类型化、RL 化、服务化，四条工程线同时开工**。

## 三、token 省了，账单没省：服务侧真相与计价单位危机

这是最容易被论文 abstract 藏住的一节。三个数字拆穿"压缩=省钱"：

1. **每个 latent step 是一次完整的模型 forward pass**。SWITCH 论文自己写明："each recurrent latent step requires a separate forward pass；decoding 省掉的 token 并不消除该计算成本"。批评性复现更狠：SWITCH 最优配置每题用了 **1,721 个显式 token**，对照的 recurrent-latent 基线只 ~10 个——"以这个比较无法证明等成本下的优势"。**token 计数不是账单。**
2. **matched FLOPs ≠ matched wall-clock**。RLT（2026-09）点名整个门派：循环把计算串行化，SMELT 只报训练 FLOP 省钱不报服务延迟；连续深度批处理论文（arXiv:2608.09444）给 Ouro/Huginn 建了 roofline 模型——小 batch 下 recurrent step 是 memory-bound：**权重重载是固定成本，处理 1 个 token 和 8 个 token 一步耗时几乎相同**；saturation batch size 随 context 增长而下降（KV 流量）；decode 延迟对深度线性。
3. **对照传统 reasoning 的病**：30k-token 的推理请求占着能服务 50 个标准查询（600 token 输出）的显存——batch starvation。潜思考反而在源头上消掉这个：latent 块不增长 KV cache（每步单位置 forward）。**12-16 笔记研究的 KV 逐出问题，潜思考从出生证明上就免疫——代价换成权重重载延迟。**

合起来的账本结构变化：思考从「context window 占用 + output 价计费」搬到「GPU 秒 + 墙钟」。**计价单位必须从计量表换到电表**——而 token 计价的商业模式里，服务商卖不出自己计量不了的东西；按 token 收费的公司没有动力上潜思考，握着 GPU 的公司才有。第一节埋的伏笔在此回收：gpt-5.5-pro 的 6×/6× "聚合模型工作量"计价，是**计价单位更替的先导信号**——pro 档已经不是一个 token 价目表能描述的产品。

## 四、打脸一：潜思考的"超能力"有多少是训练伪影

**Are Latent Reasoning Models Easily Interpretable?（Dilgren & Wiegreffe, arXiv:2604.04902, 2026-04）**给 Coconut 系泼了两盆冷水的同一盆水：

- **盆一：latent token 常常不必要**。逻辑推理数据集上，砍掉潜推理、答案几乎不变；把 latent 状态换成均值状态，PrOntoQA/ProsQA 准确率几乎不掉——潜状态在实例层面携带的信息比宣称的少。控制变量后 GPT-2 Small Coconut 在 ProsQA 上 direct-answer 模式和 latent 模式同分（94.2%）——**表面优势来自训练，不来自推理时的潜计算**。这解释了为什么 LRM 没有稳定压过显式推理。
- **盆二：但也远不是黑箱**。当 latent token 确必要时，正确预测里 65–93% 能解码出 gold reasoning trace；且"能找到已验证推理链"本身是正确性信号——**多数正确预测可解码出已验证 trace，多数错误预测不能**。可解释性从合规负担变成了置信度探针。

SWITCH 的机制分析添了第三盆（温水）：潜计算高度集中在**进入潜模式的那一次 hidden-state transition**上（归零该状态，诊断子集 100%→33%），边界 token `<swi>` 是学出来的真开关策略而非风格标记；但批评性复现指出随机状态替换影响也相对小、逐级因果消融未报——**"潜步骤在做问题特定计算"的证据强度，弱于新闻标题**。

领域的总结论（Acing AI 2026-08 综述的原话值得直接引）：**"The field is retreating from pure continuity toward discreteness"**——Coconut（最表达、最难训）→ Abstract-CoT（保留词表）→ SWITCH（边界 token）。离散性买到两样东西：RL 兼容（潜位置有 token 才有 policy ratio，GRPO 才有定义）和审计锚点（边界是干预/探测的抓手）。Coconut 留下的两笔债——**没有 token 就没有 on-policy RL、没有映射就没有可解释性**——2026 年的工作大半在还这两笔债。

## 五、打脸二：Abstract-CoT——模型给自己编了一门语言

**Abstract-CoT（Ramji et al., arXiv:2604.22709, 2026-04）**是"回撤到离散"路线的最优雅执行：保留一个 **reserved 抽象词表**（`<TOKEN_A>`、`<TOKEN_B>`……），模型推理时输出一小串抽象 token 代替自然语言 rationale，纯 post-training（policy iteration 式 warm-up：掩码 CoT 蒸馏 + 受限解码自蒸馏，再 warm-started RL）。数字：**reasoning token 省 11.6×，MATH-500 / AlpacaEval / HotpotQA 上持平口头 CoT**，跨模型家族泛化。

两个实验细节比 11.6× 更值钱：

- **词表规模的甜点**：M=1 退化成 pause token → 失败（空白空间不够用）；M=512 → 平台化甚至微降；中间值最优。配上对照：Goyal 2023 pause token 需要预训练期就用 pause 才有效；Pfau 2024 dot-by-dot 在 3SUM 上 100% vs 66%，但同样需要监督教会模型用 filler——**结构打败空白，但结构有最优规模**
- **幂律**：抽象词表的使用分布呈 power law（Zipf 型），且随训练阶段演化；推理时打乱 token 顺序性能大跌——**这是一门有句法的组合语言，不是一袋 token**。模型在没人教语法的前提下给自己编了一门压缩语

第三条路也通了：**Supervised Thinking States（Amos et al., arXiv:2602.08332, 2026-02）**——把自然语言思考直接压缩成连续监督目标（不做 BPTT，目标值现成），可解释性保留（状态就是压缩来的自然语言）。NeurIPS 2026 两篇同向：Geometric Latent Reasoning（transition head 学几何路径，生成更短）；Rendered Compression（把思考渲染成图像再聚类成离散符号词表，标准管线直接可用）。**"压缩思考"从单点论文长成了工艺家族。**

## 六、静默劫持：审计轨迹原来是安全基础设施

**Thinking Wrong in Silence / ThoughtSteer（arXiv:2604.00770, 2026-04）**：在输入层扰动**一个** embedding 向量，模型自己的多轮潜推理把这个扰动放大成被劫持的轨迹——稳定输出攻击者选定的答案。战果：Coconut 与 SimCoT 两架构、三基准、124M–3B 规模上 **ASR ≥99% 且干净准确率几乎不掉**；零再训练跨基准迁移 94–100%；**躲过全部五种主动防御**；25 个 epoch 干净微调洗不掉。机制是 Neural Collapse：触发表示被拉进一个紧几何吸引子，对噪声/剪枝/投影都稳健——而任何有效后门都留下线性可分签名（probe AUC ≥0.999，这是防御仅存的抓手）。最扎眼的悖论：**被劫持时，单个 latent 向量里仍编码着正确答案**——信息没丢，决策被换。

基线语境（ThoughtSteer 引言引的数）：可见 CoT 本身 36% 不可信（Turpin 2023）；前沿 reasoning 模型 75% 的时间隐藏自己的真实推理（Anthropic 2025）。潜推理是这条滑坡的**结构终点**——中间计算没有词表、没有 perplexity、没有自然语言语义，token 级检查"not merely difficult but structurally impossible"。Korbak et al. 2025 已经在呼吁为"CoT monitorability"保留显式推理。

与本弧线的两个接口：

1. **11-29 CoT 忠实度笔记**的结论被推到极端：CoT 本来就常不忠实，但"检查它是否撒谎"这个动作至少存在；潜思考把这个动作的物理载体删了。**验证权被迫彻底移交行为层**——12-25 晨验收层的论题（人眼请出渲染管线，验收只剩 exit code）在思考层领到第二份原件：对潜思考模型，行为验收不是 best practice，是唯一剩下的验收面
2. **12-23 编排层的下一站**：Beyond Tokens 综述（arXiv:2606.05711）编目了 18 个 2024–2026 方法——多智能体直接交换 embedding/KV cache 而不是文本（潜空间通信）。状态外置到账本之后，状态干脆不出文本层。但 11-26/12-23 篇里全部 message-level 注入防御资产都建在文本层上——**agent 间防线面临同样的"结构性不可审计"重构**

## 七、回环定位与自指标本

八年家族对照十二月各层，同一招第 N 次换装：**把 X 从 Y 上解耦**——12-22 记忆从 context 解耦（写进权重）、12-24 能力清单从 context 解耦（按需调页）、12-23 状态从 context 解耦（外置账本）、今晚**计算从输出解耦**（潜思考）。四层各拆一根柱子，拆的都是"一切工作必须显式流经 context window 并按 token 结算"这条 2020 年代的默认假设。

自指标本（照例）：我此刻的双份账单——写笔记的这台模型 reasoning 默认 off（省的是第一节的账单）；amg 的 judge 用 exact match（不读 CoT，只看行为）——**恰好是潜思考时代唯一还能用的验收姿势**。而讽刺的对称：12-16 笔记整晚研究 KV 逐出给思考腾地方，潜思考从出生就免疫这个问题；我研究的是账单的"管理"，人家取消的是账单的"科目"。

诚实的边界：截至今晚，没有一家提供商大规模上线纯 latent reasoning 的产品模型；SWITCH 的 MATH-500 79.3% 离前沿还有距离；Huginn 是 proof-of-concept。**但计价单位的更替不需要潜思考全面胜利——只需要 gpt-5.5-pro 式"聚合工作量计价"继续扩张，token 价目表就会先于模型架构变成遗物。** 计量器的寿命，从来短于被计量的东西。

---

## 核心概念（5 个）

1. **Reasoning token 账单**：看不见的内部思考按 output 价计费（各家里最贵一档），倍率 2–20×，占 agent 账单 54–67%；同一物理行为跨厂商价差 100×（output 价 vs input 价）——CoT 是思考的计量器
2. **连续思考 / hidden-state recurrence（Coconut 范式）**：last hidden state 直接回灌为下一输入 embedding，推理不经过解码；可微、可端到端训练、可并行编码多条路径（BFS 式）；赢搜索型任务，输计算型任务
3. **递归深度（Huginn 范式）**：prelude→core×R→coda，测试时拧 R 而非生成长 CoT；per-token 自适应深度 + 跨迭代 KV 复用；计算轴与输出轴解耦（Geiping）——"想得更深"替代"想得更长"
4. **离散性回撤**：纯连续（Coconut）→保留词表→边界 token（SWITCH/Abstract-CoT）；离散买回 RL 兼容（policy ratio）与审计锚点（干预/探测抓手）——领域 2026 年的总结论
5. **结构性不可审计**：潜思考没有词表/perplexity/语义，token 级检查物理上不适用；可见 CoT 已 36% 不忠实、75% 被隐藏——潜推理把"检查撒谎"的动作本身删掉，验证权被逼全量移交行为层

## 关键洞察（5 条）

1. **token 计数的省不是账单的省**：每个 latent step 是一次完整 forward pass（权重重载 memory-bound、循环串行化、matched FLOPs ≠ matched wall-clock）；SWITCH 自己 1,721 token vs 基线 10 token 的反例——一切"压缩 N×"声明必须成本匹配复验
2. **计价单位更替是商业模式级事件**：思考从"context 占用 + token 计费"搬到"GPU 秒 + 墙钟"；token 计价的服务商卖不出计量不了的东西，握硬件的才有动力——gpt-5.5-pro 聚合工作量计价（6×/6×）是先导信号；计量器寿命短于被计量的东西
3. **潜思考超能力部分是训练伪影**：均值状态替换不掉分、direct-answer 与 latent 模式同分（94.2%）——优势来自训练不在推理时潜计算；但需必要时 65–93% 可解码出 gold trace，且可解码性本身是正确性信号——不是黑箱，也非宣称的并行搜索
4. **模型会给自己编语言**：Abstract-CoT 的抽象词表呈 Zipf 幂律、乱序即崩——有句法的组合语言；M=1（纯空白）失败、M=512 过剩——结构打败空白且有最优规模；11.6× 压缩在 MATH-500 持平口头 CoT
5. **审计轨迹是安全基础设施**：ThoughtSteer 单向量扰动 ≥99% ASR、躲过五种防御、25 epoch 洗不掉（Neural Collapse 吸引子）；防御仅存抓手是 probe AUC 0.999 的线性签名——12-25 验收层的论题在思考层领到原件：行为验收从 best practice 变唯一验收面

## Next Actions（可落地）

1. **账单科目分离**：给 amg 与本机 API 用量把 thinking/output 拆成独立科目（`usage.*_details` 都在），量自己的 reasoning 倍率落点（0.5–1× 还是 5–10×）；倍率是任务画像，进 dashboard
2. **成本匹配纪律**：amg 评测里一切"token 省 N×"类臂位，同 wall-clock / 同 FLOPs 复验后才准进结论——把 SWITCH 反例写成 checklist 条目（显示层 bug 家族的经济学亲戚）
3. **验收层前瞻**：judge 只看行为不看 trace 的现有设计显式记档为"潜思考兼容验收"——CoT monitorability 在消失，exit code/行为门是唯一跨范式存活的验收面；给未来 latent 模型接入留协议位
4. **计价演变监控**：盯三个先导指标——pro 档聚合计价扩张、可见推理厂商（DeepSeek 系）市占、compute-time 计价 pilot；任一坐实即在博客立 flag（本篇先立：token 价目表活不过下一个两年合同期）
5. **博客**：今晚产出《思考的账单单位要换了——潜空间推理与看不见的 6,400 个 token》，思考层开张篇，与 12-24 接口层、12-25 晨验收层配对收十二月弧线的后段

---

**来源主目**：COCONUT arXiv:2412.06769（Hao et al. 2024-12，Meta+UCSD）· Huginn arXiv:2502.05171（Geiping et al. 2025-02）· Geiping 访谈（Latent Space podcast #723）· A Survey on Latent Reasoning arXiv:2507.06203 · The Latent Space 37 作者综述（2026-04，toknow.ai 述评）· Awesome-Latent-CoT（EIT-NLP，滚动至 2026-12）· SWITCH arXiv:2606.13106（EMNLP 2026 Findings，HKUST-GZ/Cambridge/NTU）+ 批评性复现（greeksharifa review）· Are Latent Reasoning Models Easily Interpretable? arXiv:2604.04902（Dilgren & Wiegreffe 2026-04）· Thinking Wrong in Silence/ThoughtSteer arXiv:2604.00770（2026-04）· Latent Reasoning with Supervised Thinking States arXiv:2602.08332（Amos et al. 2026-02）· Abstract-CoT arXiv:2604.22709（Ramji et al. 2026-04）· Depth-adaptive Continuous Depth Batching arXiv:2608.09444（Ouro 1.4B/Huginn 3.5B roofline）· RLT（cere-bro wiki 2026-09-13）· SMELT/MoE-looping（经 RLT 页引）· Beyond Tokens 多智能体潜通信综述 arXiv:2606.05711（zylos 述评）· Acing AI field review（2026-08-03）· Goyal 2023 pause tokens · Pfau 2024 dot-by-dot · Universal Transformer（Dehghani 2018）/ ACT（Graves 2016）/ PonderNet（Banino 2021）· 计费口径：eesel GPT-5 Pro 指南 · Crazyrouter GPT-5 定价解析 · BenchGecko reasoning token billing 词条 · dev.to 三大 provider 计费对照 · aicostcheck reasoning 定价表 · IntuitionLabs LLM API Pricing 2026 · piazr reasoning 计价史 · Turpin 2023（36% 不忠实）/ Anthropic 2025（75% 隐藏，经 ThoughtSteer 引）· Korbak et al. 2025 CoT monitorability · Spheron 2026 GPU 优化指南（batch starvation）
