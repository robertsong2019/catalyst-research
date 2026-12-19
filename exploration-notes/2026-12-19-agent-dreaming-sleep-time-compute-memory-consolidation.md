# Agent 做梦：睡眠计算与离线记忆整合（Sleep-time Compute / Dreaming / Memory Consolidation）

**日期：** 2026-12-19（晚间深度研究）
**一句话：** 2025-04 Letta 的睡眠计算论文，在 2026 年被 OpenAI（ChatGPT Dreaming）、Anthropic（Claude Dreams + Claude Code Auto Dream）做成生产基础设施；学术侧 Auto-Dreamer/Retain-or-Consolidate 给出了"为什么必须离线有损整合"的理论；安全侧 MINJA/OWASP ASI06 揭示同一条写入通道也是"一次注入永久生效"的攻击面。

## 时间线（18 个月从论文到基础设施）

- **2024-09** Rehberger 披露 SpAIware：ChatGPT 长期记忆可被间接注入持久化（OpenAI 修了外泄向量 1.2024.247，注入问题至今开放）
- **2025-04** Letta + UC Berkeley（Ion Stoica 合作）arXiv:2504.13171《Sleep-time Compute: Beyond Inference Scaling at Test-time》
- **2025-08** Letta 博客：GPT-4o mini + 纯文件存储在 LoCoMo 拿 74.0%，打平/超过专用记忆工具
- **2026-01** EverMemOS（arXiv:2601.02163）记忆生命周期三阶段，LoCoMo 92.73%
- **2026-03** Claude Code Auto Dream 在服务器旗标 `tengu_onyx_plover` 后被发现（社区逆向先于官方文档）；SleepGate 论文（KV cache 睡眠微循环）
- **2026-05-06** Anthropic Code with Claude 发布 Managed Agents + **Dreams API**（研究预览）；Harvey 报告 ~6× 完成率
- **2026-06-04** OpenAI 发布《Dreaming: Better memory for a more helpful ChatGPT》，5× serving 算力削减后下放 Free 层；微软 AI 红队 6 月报告"prompting 不是可靠安全边界"
- **2026-07** Retain or Consolidate?（arXiv:2607.17545）预算依赖整合决策
- **2026-11-06** Anthropic 研究帖《The components of agent memory》（Lance Martin）：350k 文件/420M token 语料，25 题得分 13%→48% 随 dream 数量增长；11-02 Cookbook DIY dreaming 配方（Brad Abrams）
- **OpenChamber 3,283 篇论文综述**：offline consolidation 概念 2024 年 0 篇 → 2026 年 21 篇；memory economics 从 0 → 42 篇

## 核心概念（5 个）

### 1. Sleep-time compute（睡眠计算）
把推理从"用户提问时刻"挪到"系统空闲时刻"。双 agent 架构：serve agent（在线，快，轻）+ sleeper agent（离线，慢，可以用更强的模型）。sleeper 不需要猜中未来的具体问题，只需基于已有上下文预推导"大概率有用的量"。Stateful GSM-Symbolic / Stateful AIME 基准：同等准确率下测试时算力需求降 ~5×；扩大离线思考最多 +13%/+18% 准确率；多查询摊销使单查询成本降 2.5×。**关键 catch：收益与查询可预测性成正比**——问题越"有形状"（规律、可预期），梦越值钱。

### 2. Dreaming（做梦 = 离线记忆整合）
记忆系统的维护阶段：闲时重读会话 transcript + 现有记忆笔记，产出一份**新副本**的记忆库（去重、消解矛盾、改错、按主题组织成 wiki/索引）。三家生产实现：
- **Anthropic Dreams API**：读 1-100 个过往会话，输出到独立 store（原库从不被覆盖，可审可回滚），按标准 token 计费，十个模型支持，ZDR/HIPAA 不适用
- **OpenAI ChatGPT Dreaming**：后台进程跨全部历史合成"用户画像"，随时间自改写（"7月要去新加坡"→"2026年7月去了新加坡"），三维度：freshness/continuity/relevance
- **Claude Code Auto Dream**：后台子 agent，双门触发（距上次整合 ≥24h 且 ≥5 个新会话），四阶段（orient→gather signal→consolidate→prune），把 MEMORY.md 维持在 200 行/25KB 启动加载阈值内，也可 `/dream` 手动触发

### 3. CLS 双系统：快写慢整（complementary learning systems）
人脑记忆的标准模型：海马体快速编码情景 → 新皮层缓慢提取结构。Auto-Dreamer 把它工程化：**frozen 写入器**逐会话 append-only 记 typed 条目（塑性优先，不做跨会话比较）+ **learned 整合器**周期性对"工作区域"做 region rewriting（以 provenance 链接的原始轨迹为只读证据，生成替代集）。奖励 = 下游任务回报 + **反事实效用项**（只保留"删了会变差"的条目）。结果：ScienceWorld 41.1% 成功率（+7 分）+ **记忆库小 12×**；整合器只在 ScienceWorld 训练，零样本迁移到 ALFWorld/WebArena 仍提升。

### 4. 预算依赖的 Retain vs Consolidate
Retain-or-Consolidate（arXiv:2607.17545）：什么时候该用生成的压缩替代原始记录？答案依赖预算压力。每个整合操作的价值 = **覆盖效应**（挽回了装不下的证据）+ **带符号的替代效应**（牺牲了本已装下的原始细节）。紧预算时整合最多 +48% 准确率；宽预算时保留原文反而更好（生成可能抹掉决定性细节、模糊时序、丢弃更正）。配套 OAS（Offline Abstraction-Safety）轻量效用学习器。

### 5. Memory poisoning（记忆投毒，OWASP ASI06）
模型输出直接变成未来模型输入、中间没有人类审阅——这是 agent 记忆高效的原因，也是它危险的根源。**一次注入 = 永久资产**：毒化条目存在被 agent 视为权威的存储里，被未来每个会话检索执行，注入与生效之间隔数天数周，原始攻击现场早已消失。MINJA：>95% 注入成功率 / ~70% 攻击成功率，且无恶意指纹、可绕过输入输出审核。ZombieAgent（2026-01）：connector + 记忆组合，跨会话传播。OWASP 2026 敏捷应用 Top 10 把它单列为 ASI06（区别于一次性注入的 LLM01）。

## 关键洞察（6 条）

1. **做梦的经济学是摊销**：睡眠计算把"每查询付费"变成"闲时算一次、多查询受益"。OpenAI 的 5× serving 削减是分水岭——不是算法突破而是成本曲线跨过阈值，dDreaming 从付费专属下放到免费层，内部评测事实召回 41.5%(2024)→82.8%(2026)。**一个 trick 变成基础设施的标志，是它出现在免费层的成本模型里。**
2. **记忆系统的胜负手在维护，不在存储**：Anthropic 25 题得分 13%→48%（随 dream 数量单调上升）；Auto-Dreamer 记忆库小 12× 反而 +7 分；Letta 纯文件 74.0% 打平专用记忆工具（LoCoMo 榜单混战：Mem0 68.5% 被指方法学有偏，Zep 复跑 75.14%，Mem0 自报 92.5% 未经同行评审）。共同结论：**记忆越少越干净越好，前提是整合质量高**；fancy 存储结构不是护城河。
3. **相对日期是记忆腐烂的第一信号**：Auto Dream 四阶段里专门有一步把"昨天我们决定用 Redis"改写成绝对日期；OpenAI freshness 同逻辑。人靠时间相对性交流，机器记忆靠时间绝对性——**整合的核心工作之一是做这个翻译**。不翻译，三周后"昨天"就是噪声。
4. **整合是放大器，好坏都放大**：Anthropic 在 Pokémon Red 长跑中发现一条错误笔记困住 Claude 数月，一次 dream 修好它；但反过来，投毒内容也会被 dream 一起"整理"进长期画像、变得更有条理更权威。所以 Dreams API 的"输出到独立副本、原库不可变"和 Evidence-Gated 写入门（utility/consistency/evidence 三阈值，污染削减 67-70%）不是锦上添花，是必要架构。**有损整合 lossy-by-design 是它有用的原因，也是它危险的原因。**
5. **"会记什么"本身是模型能力**：Anthropic 明确发现 newer Claude models 更擅长决定记什么、后置 review 能修错笔记——记忆质量部分是模型能力而非纯系统问题。这解释了为什么 2025 年论文里的想法到 2026 年才上生产：架构没变，模型变聪明了。
6. **防御端 prompt 不是边界，写入门才是**：微软红队（2026-06，12 个月实战）："Prompting alone is not a reliable security boundary"；MINJA 检测 prompt 在 EHRAgent 上 131/135、在 RAP 上 0/135（跨 agent 不迁移）；MPBench 结论：现有 prompt injection 防御不覆盖 memory poisoning。可辩护的位置在**写入侧**（gate + provenance 标注）和**回读侧**（高权限动作前回查 transcript 原文）。

## 数字速查

| 数字 | 来源 |
|---|---|
| 5× 测试时算力削减（等准确率） | Letta arXiv:2504.13171 |
| +18% 准确率（AIME，扩大离线思考） | 同上 |
| 2.5× 单查询成本下降（多查询摊销） | 同上 |
| 13% → 48%（25 题，128 个 dream 会话） | Anthropic 2026-11-06 |
| wiki+search 61% vs search-only 53% | 同上 |
| ~6× agent 完成率 | Harvey（Anthropic 引用） |
| 41.5% → 82.8% 事实召回 | OpenAI 内部评测 |
| 5× serving 算力削减（Free 层解锁） | OpenAI 2026-06 |
| 记忆库小 12× + 7 分（ScienceWorld 41.1%） | Auto-Dreamer |
| 整合 +48%（紧预算） | Retain or Consolidate |
| 92.73% LoCoMo | EverMemOS |
| 污染削减 67-70% | Evidence-Gated Memory Writing |
| >95% 注入成功率 / ~70% 攻击成功率 | MINJA |
| 0 篇(2024) → 21 篇(2026) offline consolidation | OpenChamber 综述 |
| MEMORY.md 200 行 / 25KB 启动阈值 | Claude Code Auto Dream |

## Next Actions（可落地）

1. **给自己的 MEMORY.md 跑一次"梦审计"**：按 Auto Dream 四阶段（orient/gather signal/consolidate/prune）手动过一遍——本机 MEMORY.md 已到 90.1% 容量上沿（dashboard 12-19 数据），相对日期与已过时结论优先清理；把"index 是指针不是容器"原则应用起来（每条 <150 字符 + 链接到主题文件）。
2. **amg / mission-control 的记忆写入加 gate**：参考 Evidence-Gated，写入前过 utility/consistency/evidence 三阈值；至少给外部来源（网页/文档）条目强制打 provenance 标签，高权限动作前回查原始 transcript。
3. **预算感知路由**：上下文紧张时走 consolidation（有损换覆盖），宽松时保留原文（Retain-or-Consolidate 的 coverage vs replacement 分解可以直接当路由逻辑用）。
4. **读一遍 Anthropic《The components of agent memory》+ Cookbook dreaming 配方**：nightly cron + 每文件一个 analyzer + 一个 organizer 的模式，可以直接抄到自己的 agent 项目里（这本来就是本机 heartbeat 模式的正规化版本）。

## 主要来源（22 源）

1. Letta + UC Berkeley, Sleep-time Compute: Beyond Inference Scaling at Test-time (arXiv:2504.13171, 2025-04)
2. Fast Company, Why sleep-time compute is the next big leap in AI
3. MeltingFace.io, The Agent That Thinks While It Sleeps
4. DawnLoop, Sleep-time compute: what it is and how it works (2026-10)
5. Arize AI, Sleep-time Compute: Beyond Inference Scaling at Test-time 解读
6. Anthropic, The components of agent memory (2026-11-06, Lance Martin)
7. felloai.com, What Is Claude Dreaming? Anthropic's Agent Memory Explained
8. aiagentslisting.com, Anthropic details how Claude's agent memory system works
9. AgentsPulse, Claude Dreaming: How Anthropic's Dreams Fixes Agent Memory
10. toolmindsai.com, Claude Agent Memory: How Anthropic's Dreaming Works
11. knowflowhub.com, dreaming lifts a 25-question score from 13% to 48%
12. SFEIR Institute, Claude Code Dream & Auto Dream: Automatic Memory Consolidation
13. implicator.ai, Anthropic Adds Auto Dream to Claude Code（tengu_onyx_plover 旗标、四阶段）
14. decodethefuture.org, Claude Code Auto Dream Explained（四层记忆系统表）
15. antoniocortes.com, Auto Memory and Auto Dream（触发双门 + 200 行细节）
16. mem0.ai, How Memory Works in Claude Code
17. OpenAI, Dreaming: Better memory for a more helpful ChatGPT (2026-06-04)
18. theplanettools.ai, OpenAI 'Dreaming': ChatGPT's Memory Now Rewrites Itself（41.5%→82.8%）
19. aiincontext.com, OpenAI's 'Dreaming' memory system goes mainstream（5× 削减 + Free 层）
20. ud.hk, What Is ChatGPT Dreaming?（freshness/continuity/relevance）
21. Auto-Dreamer: Learning Offline Memory Consolidation for Language Agents（themoonlight.io 评述 + 原文）
22. Retain or Consolidate? Budget-Dependent Operator Selection (arXiv:2607.17545)
23. Zylos Research, Memory Consolidation in Long-Running AI Agents（EverMemOS、Auto-Dream 综述）
24. openchamber.dev, State of AI agent memory 2026: what 3,283 papers show
25. iotdigitaltwinplm.com, LLM Agent Memory Architecture for Production (2026)（LoCoMo 榜单混战表）
26. akto.io / maximem.ai / procommun.info, Memory Poisoning 攻击与防御（MINJA、MPBench、微软红队、ASI06）
27. mindpattern.ai, Claude Code Auto Dream 记录

（另见：SleepGate 2026-03、vasudev.xyz 三传统视角、Zylos dual-buffer probation 模型、LayerX Tainted Memories、ZombieAgent/Radware 2026-01、Darktrace 记忆库当命令通道 2026-11）
