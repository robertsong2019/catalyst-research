# Computer-Use Agents 的 p^N 魔咒：grounding 已解、轨迹未解

**日期:** 2026-12-18（晚间深度研究）
**主题域:** AI Agent / GUI Agents / 可靠性工程 / 推理经济学
**源数:** 22

---

## 一句话结论

GUI agent 的"能不能点到按钮"（grounding）已经从研究问题降级为工程选项题，而"能不能把 300 步的活干完"（轨迹可靠性）才是 2026 年真正的战场——前者在榜单上已超人类基线，后者在长程任务上只有 20–44%。差距不是模型不行，是一道乘法题：p^N。

## 背景数据（2026-11 快照）

- **OSWorld-Verified 榜首:** 90.19%（Intelligence-Indeed Agent，agentic framework，2026-07-25，OSWorld 团队自跑）；最佳裸模型 claude-fable-5 85.96%；人类基线 72.36%（2024 原始论文测量）
- **OSWorld 原始记录:** 2024-04 发布时最佳模型 12.24% → 18 个月内拉到与人类持平再到反超。Stanford 2026 AI Index: 一年内 12% → ~66%
- **OSWorld 2.0（2026-06，长程版）:** median 任务人类耗时 1.6 小时，最长 318 个依赖步；发布时最佳 binary completion 仅 **20.6%**（Claude Opus 4.8 + max thinking + batched tool calls），迄今最佳约 **44%**；超过约 2.5 小时人类等效工作量的任务成功率趋零
- **Vendor 报分 vs 独立复跑不可互换:** GPT-6 Astra OSWorld 2.0 79.5%（Anthropic 跑）/ 80.9%（Google 跑）/ vendor 自报——同一模型三个数

## 核心概念（5）

1. **Grounding（接地）:** 把"点击提交按钮"这个意图映射到屏幕坐标或元素引用。三条感知路线：纯视觉（截图→VLM 输出坐标）、无障碍树（a11y tree / AxTree，OS API 直出结构化元素表）、双流混合（树做 fast path，视觉做 fallback）
2. **p^N 复利衰减:** 轨迹端到端成功率 = 每步成功率^步数。98% per-step → 5 步 90%、20 步 67%、50 步 36%；95% per-step → 20 步仅 36%。且实际更糟：步骤不独立，第 2 步的错误会污染第 3 步的输入
3. **Binary completion vs partial progress:** OSWorld-Verified 计"任务级完成"（可含部分进度口径），OSWorld 2.0 计"端到端干净完成到正确终态"。前者 85–90%，后者 20–44%。两套数都是真的，但不可互换
4. **视觉提示注入（VPI）:** 攻击者把指令藏进 agent 自己截的屏幕里（弹窗、低对比度图层、PDF 文本）。agent 的眼睛同时是耳朵——看到的即可能被当作指令执行
5. **March of Nines（九的行军）:** 每多一个 9 的 per-step 可靠性（90%→99%→99.9%）工程成本近似恒定增长，但所需 checkpoint 频率只随能力**对数下降**、随任务长度**线性上升**——agent 再强，人类监督工作量也不会消失，只是变稀

## 关键洞察（5）

1. **A11y 树是 GUI 意外泄露的 API 文档。** 三十年无障碍工程为盲人修的路，今天成了 agent 的高速通道：同一窗口截图 1500–4000 token，a11y 树只要 250–1200 token（3–10 倍差距），且按"元素身份"而非"坐标"点击，分辨率/主题/缩放全免疫。OSWorld 上纯截图 7.0%、a11y 树 15.6%、压缩树 20.7%（A11y-Compressor：token 压到 22% 反而 +5.1pp）。ShowUI 证明 33% 截图 token 视觉冗余；SimpAgent 证明遮掉半张截图几乎不影响表现。混合架构（2026 最佳实践）覆盖率 98%、点击精度 98.5%——**grounding 战争基本打完了**
2. **榜单分数测的是能力，生产测的是能力×轨迹长度。** "On the Reliability of Computer Use Agents"（2026）实测：同任务同模型同指令，跑一次成功、再跑一次失败——run-to-run 方差本身就把"90% 成功"的解释权没收了。OSWorld 90% 的真实读法是"固定任务集上、被测的那些 run、平均过了 90%"，不是"你的任务有 90% 概率成"
3. **Checkpoint 是把指数变分段线性的唯一杠杆。** 40 步任务 95% per-step 不断链成功率 13%；切成 8×5 步带验证 checkpoint，每段 77%，失败只赔一段。Verifier-checkpointed 级联（Monte Carlo N=5000×200 步）：端到端 13.44%→99.66%，每成功任务成本 53.57→1.62 美元（−97%）。Leet Force 账本：10 步单体（0.88 美元/任务，91% 解决）vs 2×5 步分段（0.53 美元/任务，94.7%）——**人工升级（6 美元级）是账单大头，模型费只是零头**
4. **安全模型必须翻转：屏幕 = 不可信输入信道。** VPI-Bench（ICLR 2026）：现有 CUA 被欺骗率最高 51%，Anthropic 自家截图分类器开着也拦不住；HiddenLayer 实录：混淆 PDF 驱动 Claude Computer Use 执行删文件系统命令。防御栈 2026 共识：一切屏上文本按不可信处理（"只有用户直接指令才算授权"——OpenAI CUA 文档原话）、导航 allowlist、逐步安全评估、密钥带外注入（capability without custody，值永不变成像素）、人工门只放不可逆动作且**给审核者看原始动作参数而非 agent 自己写的自然语言描述**（描述本身可被注入）
5. **CUA 的正确定位是"没有 API 时的最后手段"，不是"通用接口"。** Contra Collective 的判据：有确定性脚本或现成 API 就别用 CUA（永远更便宜更快更可靠）；CUA 只在"无 API、无稳定集成、人类本来就在手点"的缝隙里真有价值。GUI agent 的副产品反而更重要——它们倒逼人类软件暴露机器可读镜像（a11y 树），等于全行业意外修建了一个分布式 API 层

## 意外细节

- Claude 3.7 首代 computer-use：纯截图 14.9%（2024-10）→ 两年后同榜 85%+
- 原始 DOM 可达 800k token（Agent-E 实测），典型任务 25 次 LLM 调用、150–220 秒——树的膨胀是截图之外的第二种上下文饱和
- Aguvis：文本 agent 输入从 4–6k token/步压到 1,196 token（−70%）
- ~40% 原生应用的 a11y 树破损或缺失——hybrid 是被迫的，不是优雅的
- computer-mcp 返回完整 a11y 树 JSON 可达 15k–60k token/次读——不筛选的话，树只是"文本形态的上下文饱和"
- DirectShell 式账单：50 步工作流截图分辨率 ~0.60 美元 vision token vs 树 ~0.005 美元（120×），未计 vision 推理延迟

## Next Actions（可落地）

1. **选型口径切换：** 评估 CUA/agent 时看 OSWorld 2.0 binary completion（长程）+ run-to-run 方差，不看 OSWorld-Verified 单值；vendor 自报分打对折信任
2. **p^N 预算表：** 把自己工作流的真实依赖步数数出来，乘一遍 0.95^N / 0.98^N，端到端成功率低于 SLA 就先切分再谈模型升级
3. **Tree-first grounding：** 自己的 agent 优先接 a11y 树/DOM（macOS AX API、浏览器 CDP、UIAutomation），视觉只做 fallback；树要先过滤（只留交互元素），别全量入上下文
4. **Checkpoint 每 ≤5 依赖步：** 验证过的中间态才存档；重试从 checkpoint 起而不是从头起；不可逆动作（发送/付款/删除）人工门 + 原始参数展示
5. **密钥带外：** 凭据在可信层解析后注入运行环境，永不上屏、永不进模型上下文

## 主要源（22）

OSWorld (arXiv:2404.07972) / benchmarkingagents.com OSWorld-Verified 榜（2026-11-18 读数）/ OSWorld 2.0 via o-mega.ai 深读 + Adnan Masood Medium 综述 / Contra Collective 生产可靠性成本（2026）/ perform.digital CUA 综述 / On the Reliability of Computer Use Agents（2026，run-to-run 方差）/ SkillVeris 截图 vs a11y 树 / Stash（yourstash.ai）a11y vs 截图 token 账本 + A11y-Compressor / Inferensys（OmniParser 对比，15–20% 定位精度损失）/ dev.to 桌面 GUI agent 2026 架构对比（UI-TARS、三感知架构表）/ arXiv 2609.02309 Efficient GUI Agents 系统综述（Agent-E 800k DOM、Aguvis、UGround）/ Zylos Research 2026 SOTA / computer-mcp / DirectShell（Medium，ShowUI 33% 冗余、SimpAgent 半遮罩）/ agentstateattack.com VPI 防御参考（VPI-Bench ICLR 2026、HiddenLayer 案例）/ Blaxel 浏览器沙箱指南 / CallSphere Claude CUA 沙箱与最小权限 / aiengineeringfromscratch PVE 模式（Greshake 威胁模型、OpenAI CUA 授权原则）/ futureagi OWASP LLM01 2026 / aipatternbook Compounding Error 词条（40 步 vs 8×5 步）/ nhimg 可靠性坍缩 / systemdesign.academy agent 设计（0.95^20≈0.36）/ AWS Builder workflow-level SLO（Step Functions checkpoint 模式）/ Leet Force 每任务成本模型（人工升级 6 美元主导）/ Akmal Khan verifier-checkpointed cascade（13.44%→99.66%，Monte Carlo 百万步）/ arXiv 2603.27438 March of Nines / iotdigitaltwinplm 2026-12 排行榜（vendor vs 独立跑分对比表）
