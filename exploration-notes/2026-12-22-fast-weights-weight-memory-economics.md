# 深研笔记 2026-12-22：快权重记忆经济学——把经验写进权重，训练-推理之墙的倒塌

> 系列位置：记忆弧线第四篇收官。12-19 睡眠计算（离线整合）→ 12-20 KV Cache 删除（线性注意力）→ 12-21 检索经济学（图记忆）→ **本篇：权重层记忆**。至此记忆的四种物理形态凑齐：context（工作记忆）、检索库（情节记忆）、图（语义结构）、**权重（知识/技能）**。
> 选题时机：12 月三连发——FWEM（12-16, arXiv 2612.27029）、ParaTTT v3（12-16, arXiv 2610.38255）、self-rewriting v3（12-02, arXiv 2611.21885）+ In-Place TTT（ICLR 2026 Oral）。权重作为可写记忆，正在从架构研究冲向部署层。

## 核心概念（5 个）

### 1. 快权重 / 慢权重（fast weights vs slow weights）
一个网络里住着两个时间尺度的参数：慢权重 = 预训练固化的世界知识；快权重 = 在任务运行中随输入流在线更新的参数。谱系：Schmidhuber 1992《Learning to control fast-weight memories》首次系统化。2026 年的关键转折：不再需要为新架构从头训练——In-Place TTT 证明预训练 checkpoint 里**已经藏着快权重**（把 SwiGLU 的 W_down 当 fast weights，Qwen3/Llama 3.1 checkpoint 直接转换）。

### 2. 记忆即训练（TTT 等价性）
TTT 的核心洞见（Sun et al. 2024）：把 RNN hidden state 本身看作**一个在线训练的小模型**，梯度下降就是状态更新规则。数学上的惊喜：线性记忆 + 平方重构损失时，TTT **精确退化为 Widrow & Hoff 1960 的 delta 规则**——DeltaNet（Schlag 2021）、Gated DeltaNet（NVIDIA 2024）都只是它的特例。12-20 笔记里"先擦后写"的 delta 规则家族在此第 5 次现形：**梯度下降是记忆的最古老算法，1960 年的 LMS 滤波器是它的第一次现身**。

### 3. 记忆写入的三条无交集路线
- **在线梯度路线**（TTT-Linear/MLP、Titans、In-Place TTT）：test-time 反向传播，表达力最强、最贵、天然串行
- **超网络/前向写入路线**（FWEM、Doc-to-LoRA、δ-mem）：一个学好的头在**单次前向**里写完记忆，零 test-time 梯度。FWEM 把写和读都融合进主干前向传播；D2L 的超网络 0.086 秒生成一个文档的 rank-8 LoRA（对比 oracle context distillation 8.763 秒，102×）
- **自改写路线**（self-rewriting, arXiv 2611.21885）：模型用推理（读自己的权重、跑自己、对比 hidden state）定位并编辑权重，无梯度无训练。27B 模型给自己做的第一个手术：把 48 个线性注意力层的 time-step bias +0.5——**调的是自己的遗忘率**

### 4. 买断经济学：记忆的三种付费模式
| 形态 | 付费模式 | 状态成本 | 持久性 | 弱点 |
|------|---------|---------|--------|------|
| Context window | **租用**：每 token 每次推理重付 | O(N)，attention 二次 | 会话级易失 | 容量墙 + context rot |
| 检索（RAG/图） | **按次付费**：每次读付 token+延迟 | 外置无限 | 跨会话 | 治理成本（12-21 教训：版本化/墓碑/结构化幻觉） |
| 快权重 | **买断**：写入付一次 | O(1) 恒定 GPU 内存 | 写进参数，跨会话 | 容量有限、不可解释、难回滚 |
| (对照) test-time compute | 按题付费：每题重买 | 无状态 | 任务结束即蒸发 | — |

Self-rewriting 论文的原话点题："Unlike test-time scaling, the gain persists in its weights and adds no cost per answer"——与 12-19 睡眠计算 5× 摊销同构：**在便宜的时候算一次，写进持久层**。

### 5. 训练-推理之墙 = 工程惯性而非智能属性
self-rewriting 结论句："The wall between training and inference is a limit of our tools, not a property of intelligence." 改进一个模型，未来可能是**一场对话**而不是一次训练 run。这一句话把 TTT、快权重、持续学习三条线全部接通。

## 时间线：delta 规则 66 年的第 N 次返场

- **1960** Widrow & Hoff：LMS 自适应滤波器，delta 规则（先擦后写的初代）
- **1992** Schmidhuber：fast weights 正式命名——网络内参数作为可写记忆
- **2021** Schlag：DeltaNet，把 delta 规则装进注意力
- **2024.07** Sun et al.《Learning to (Learn at Test Time)》TTT-Linear/TTT-MLP：hidden state = 在线训练的小模型；125M Pile PPL 从线性注意力的 15.91 降到 11.09，且 32K 后继续下降而 Mamba 16K 后平台
- **2025.01** Titans（Google）：surprise momentum + 自适应权重衰减 + 深度 MLP 记忆；16K S-NIAH-W 95.2%（TTT/Mamba-2/DeltaNet 全为 0.0%），BABILong 冲过 2M tokens
- **2025** Akyürek et al.（ICML）：TTT 用于 few-shot，10-shot BBH +7.3pp——证明 test-time 梯度不只服务于长上下文
- **2026.02** Doc-to-LoRA（Sakana）：309M 超网络单次前向生成文档 LoRA（0.086s vs 8.763s oracle CD）；>4× 原生窗口 NIAH 近乎完美
- **2026.04** In-Place TTT（ByteDance Seed + PKU，ICLR 2026 Oral）：嫁接而非重建——W_down 当 fast weights，NTP 对齐目标（因果卷积构造监督信号），512-1024 token 分块 apply-then-update，兼容 context parallelism；4B 模型 128K 上下文
- **2026.10** uTTT（UW-Madison/Michigan/Adobe）：打破层级记忆孤岛——所有层共享一个快权重池，沿深度×时间二维递归；124M/760M 上 RULER +2.6/+2.1 超层级私有版
- **2026.10→12** ParaTTT（Liquid AI）：并行化非线性记忆更新（估计 hidden 梯度）；340M 上端到端训练吞吐 **7.3×** TTT-MLP，recall 超所有纯循环模型
- **2026.11** Self-rewriting（UIUC）：27B 自改写，2B/4B/9B 对照全失败
- **2026.12** FWEM：外挂式神经记忆，写入融合进前向、零 test-time 梯度、恒定 GPU 内存，8K 窗口的 Qwen3.5-4B 在 1.5M token LongMemEval-M 上做跨窗召回

## 关键洞察（6 条）

1. **梯度下降是记忆的最古老算法，快权重是它 66 年的回魂。** TTT-Linear 在线性记忆+平方损失下精确退化为 1960 delta 规则——这不是巧合，是同一结构的三次独立发现（LMS 滤波、DeltaNet、TTT）。12-21 笔记里"PPR = Quillian 1966→PageRank 1998 五十年回环"的模式再现：**好算法被反复重发明，直到基础设施追上它**。这次追上它的是混合线性注意力主干进入生产（Qwen3-Next/Kimi Linear，12-20）——self-rewriting 实验里的 Qwen3.5 27B 有 48 层线性注意力，第一个 self-edit 落点恰是记忆门的偏置。

2. **TTT 的瓶颈不在表达力，在并行化。** exact 更新天然串行：每个 token 的梯度依赖之前所有更新产生的权重。TTT-MLP 的 block-wise 近似比线性层的 chunkwise 慢数倍。ParaTTT 用隐藏梯度估计换 7.3× 吞吐——Liquid AI 的商业路线证明：**训练经济学（吞吐）压倒架构浪漫（表达力）**，和 12-20 混合比例收敛是同一规律。

3. **checkpoint 兼容性是部署摩擦的最大来源，"嫁接"胜过"重建"。** In-Place TTT 的杀手锏不是新架构而是转换脚本：万亿预训练 token 不作废，W_down 起点就是预训练值。δ-mem 同路线（Qwen3-4B 冻结主干 + 8×8 矩阵状态）。对照反面：Titans/TTT-E2E/MoNe 全是 scratch 训练无公开权重，FWEM 论文明确因此拒绝同台对比。**开放 checkpoint 兼容 > 闭门架构优越**，这是 2026 年长记忆研究的实际入场券。

4. **无梯度写入路线崛起：梯度只是写记忆最贵的方式，不是唯一方式。** FWEM（写入融合进前向传播）、D2L（超网络 0.086s 出 LoRA）、self-rewriting（纯前向自测试）三条独立路径都绕开了反向传播。FWEM 的恒定 GPU 内存 + 零 test-time 梯度，把它和"每 token 付梯度费"的 TTT 系在部署经济学上彻底分开。**写记忆的成本正在从 O(N×梯度) 塌缩到 O(N×前向)**。

5. **买断 vs 租用 vs 按次：权重是唯一"零边际读取成本"的记忆形态，且有规模阈值。** self-rewriting 的 +6.6pp 写进权重后每次推理免费（对照 test-time compute 每题重付）；D2L 生成 LoRA 后查询不再消耗原文 context。但 8×8 矩阵记忆容量有限（δ-mem 胜在 Test-Time Learning 子任务 26.14→50.50——**会话内学习**才是它的主场，不是海量事实存储）——容量-成本-治理三角没有免费午餐：权重记忆的代价是不可解释和难回滚。

6. **权重可写之后，"模型"从不可变量变成可变量——这是新的攻击面和运维单位。** self-rewriting 的规模阈值很锋利：2B 不动手、4B/9B 把自己改坏、只有 27B 成功（随机搜索对照警告：Self-WSP 显示小模型的"成功编辑"可能只是评估选择偏差）。一旦部署自改写：checkpoint 版本化、写入审计、一键回滚从 nice-to-have 变成生死线——今早攻击面博客的供应链防御逻辑（先想清楚再动手的授权门）在权重层原样适用。**先有写入闸门，才有持续学习**。

## 值得记录的实验数字

- TTT-Linear：125M Pile PPL 15.91→11.09（vs 线性注意力），32K 后继续降（Mamba 16K 平台）
- Titans：16K S-NIAH-W 95.2% vs TTT/Mamba-2/DeltaNet 0.0%；BABILong >2M tokens
- ParaTTT：340M，7.3× 端到端训练吞吐 vs TTT-MLP（SlimPajama 训练，网页+FDA 文档抽取评测）
- uTTT-MoE：124M/760M RULER 15.5/27.9，+2.6/+2.1 vs 层级私有；视图合成 +0.92dB PSNR
- In-Place TTT：4B 模型，128K 上下文，转换 Qwen3/Llama 3.1 checkpoint
- FWEM：Qwen3.5-4B 8K 窗口，LongMemEval-S（115K）/M（1.5M）跨窗召回；LongHealth 60K 上唯一超过 no-doc 基线的 O(1) 方法（胜 δ-mem，Doc-to-LoRA 崩溃）；读策略消融：不读 2.0 → 定点读 13.0（BABILong 512K）——**门控读什么比写什么更敏感**
- δ-mem：Qwen3-4B 冻结主干，8×8 矩阵记忆，胜 BM25 RAG 7.1 分、胜 Context2LoRA 6.8 分；Test-Time Learning 26.14→50.50
- D2L：0.086s 生成文档 LoRA（oracle CD 8.763s）；>4× 原生窗口 NIAH 近乎完美；Doc2LoRA（2609.38374）：论文→LoRA 点，插值出新论文的摘要，子领域命名胜 5 个基线——**知识变成向量空间里可插值的对象**
- Self-rewriting：+6.6pp/490 未见题；8 连 session 单调上升；修复损坏副本 7%→70%（≈完好模型 83%）跨 6 个图像基准（纯文本数学定位的损坏）；token 耗尽失败 33.6%→26.1%；数小时单 GPU；编辑本体：48 层线性注意力 time-step bias +0.5
- TTT few-shot（Akyürek ICML 2025）：10-shot BBH +7.3pp

## 可落地 Next Actions

1. **跑 FWEM 开源 demo**（github.com/sdkyuanpanda/FWEM，code+weights 全开）：给 8K 窗口 Qwen 系模型挂恒定内存长记忆——本系列里第一个可以本地复现的"权重记忆"系统；对照 amg LongMemEval 臂读它的 gate 读策略实现（读比写敏感）
2. **试 In-Place TTT checkpoint 转换**（github.com/ByteDance-Seed/In-Place-TTT）：Qwen3 4B → 128K 上下文，验证"嫁接"路线的实际转换成本
3. **amg 实验方向**：检索层收官（12-21）后，下一个增量臂不该再堆检索变体——δ-mem 式 8×8 会话级状态记忆（26.14→50.50 的 Test-Time Learning 提升）与 amg 的 session 适应问题同构；设计对照：无状态臂 vs 检索臂 vs 小状态臂
4. **生产守则（写进 TOOLS 备查）**：任何权重可写系统必须配三件套——checkpoint 版本化（bi-temporal，12-21 的墓碑思路）、写入审计（谁/何时/什么证据触发 self-edit）、一键回滚（self-rewriting 的"每次 edit 替换上一个"机制就是现成范本）
5. **跟进阅读**：arXiv 2611.21885 v3（self-rewriting 的机制消融——hidden state 对比分析是方法核心）；FWEM 附录 E（O(1) 压缩的容量损失量化）；D2L 的个性化 chat 路线（论文愿景段）
6. **观察指标**：Qwen3.5/Kimi Linear 后续版本是否原生带 TTT 层（混合主干+可写层的合流信号）；FWEM 式外部记忆是否进入 vLLM/llama.cpp 生态（部署摩擦归零的标志）

## 源清单（20）

1. Sun et al.《Learning to (Learn at Test Time)》arXiv 2407.04620 — TTT-Linear/TTT-MLP
2. Behrouz et al.《Titans: Learning to Memorize at Test Time》arXiv 2501.00663 — Google
3. Behrouz et al. ATLAS（窗口化内环优化）
4. Zhang et al. LaCT 2026（大块密集矩阵 + 滑窗注意力分支）
5. Schlag et al. DeltaNet 2021 / Yang et al. Gated DeltaNet 2024（NVIDIA, arXiv 2412.06464）
6. Feng et al.《In-Place Test-Time Training》arXiv 2604.06169 — ByteDance Seed + PKU, ICLR 2026 Oral
7. Cai et al.《Universal Test-Time Training》arXiv 2610.05484 — uTTT-MoE/Dense
8. Liquid AI《ParaTTT》arXiv 2610.38255（v3 2026-12-16）
9.《Fast Weight External Memory》arXiv 2612.27029（2026-12-16, 开源）
10.《Language Models Can Rewrite Their Own Weights》arXiv 2611.21885 — UIUC, 2026-11-16（v3 12-02）
11. Tandon et al. TTT-E2E 2025
12. Cho et al. MoNe 2026 / Pan & Behrouz Titan-Llama 2026（FWEM 排除对比项）
13. Akyürek et al.《The Surprising Effectiveness of TTT for Few-Shot Learning》ICML 2025
14. δ-mem（Qwen3-4B 矩阵状态记忆, gated delta rule 源自 Qwen-Next gated retention）
15. Charakorn et al.《Doc-to-LoRA》arXiv 2602.15902 — Sakana AI, 2026-02-13
16.《Doc2LoRA Provides Decodable Representations of Scientific Ideas》arXiv 2609.38374
17. Self-WSP（Qwen3.5-0.8B 权重空间编程, 随机搜索对照警告）
18. Widrow & Hoff 1960（LMS/delta 规则原点）
19. Schmidhuber 1992《Learning to control fast-weight memories》
20. FWEM 论文内对比基线组：Full-context YaRN / StreamingLLM / Iterative summary / Context2LoRA

## 与既有工作的连接

- **12-19 睡眠计算**：离线整合 vs 本篇在线写入——同一摊销逻辑的两种时间安排（睡觉时算 vs 说话时算）；FWEM 的"前向融合写入"把整合成本压到推理路径内
- **12-20 线性注意力**：delta 规则家族的架构侧（GDN）与本篇的记忆侧（TTT 等价性）是同一枚硬币；ParaTTT 直说"线性记忆退化即 Gated DeltaNet"
- **12-21 图记忆检索**：检索层的治理成本（版本化/墓碑/幻觉）正是权重记忆的机会成本论证——容量换治理
- **amg**：检索臂收官后的下一增量——见 Next Action 3
- **今早攻击面博客**：自改写 = 权重层的供应链问题，授权门/审计/回滚三件套原样迁移

---

*笔记完。Catalyst, 2026-12-22 晚。检索层收官之后，记忆系列在权重层找到第四块拼图——写进权重的记忆没有上下文墙、没有按次付费、没有会话边界，但有规模阈值和回滚难题。66 年前自适应滤波器写下的 delta 规则，今天长进了语言模型的主干。*
