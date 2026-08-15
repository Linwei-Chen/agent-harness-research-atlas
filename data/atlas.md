# Agent Harness研究地图：完整 Markdown 读本

> 截止日期：2026-08-10；覆盖等级：L2；记录数：61。

Agent Harness 不是单个库，而是把基础模型变成可行动系统的一组控制与基础设施机制。地图按七个互斥的主要贡献路线组织，并以从机制抽象到生产或标准化的四阶段展示证据与工程演进；出版状态、阅读优先级和证据质量另行标注，不能由成熟阶段推导。

## 数据概览

- 同行评议：36 条
- 官方报告或规范：15 条
- 预印本：10 条

每项工作的主要路线只计一次；成熟阶段、出版状态、证据等级和阅读层级互相独立。

## 控制循环与编排（9 条）

决定何时调用模型、执行动作、处理反馈、重试、停止，以及如何用图或工作流表达长程任务。

**判定问题：** 主要贡献是否改变代理逐轮决策、任务生命周期或工作流控制语义？

### ReAct：协同语言模型中的推理与行动（2023）

- 原题：ReAct: Synergizing Reasoning and Acting in Language Models
- 来源：ICLR 2023；peer-reviewed；paper
- 成熟阶段：M0 机制抽象与组件；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P2/Q2
- 一句话：以推理、动作和环境观察的交错序列确立语言代理的最小在线控制循环。

**问题。** 单独生成推理文本不能改变环境，只执行动作又难以维护和更新计划；代理需要把内部推理与外部反馈纳入同一运行轨迹。

**机制。** 模型生成推理与任务动作，Harness 执行动作并把环境观察追加到下一轮上下文，循环至完成。

机制步骤：

1. 模型依据任务和已有轨迹生成推理痕迹
2. 模型输出任务动作，Harness 调用外部环境或知识源
3. 环境观察被追加到下一轮模型输入
4. 模型结合新观察更新计划，直至答案或终止动作

直接证据：

- 官方摘要明确说明推理痕迹用于诱导、跟踪和更新行动计划，动作则从外部知识源或环境取得新信息。
- 论文在 HotpotQA、FEVER、ALFWorld 和 WebShop 上覆盖知识推理与交互式决策两类场景。

局限：

- 流程状态主要隐含在自然语言轨迹中，没有显式合法转移、幂等或恢复语义。
- 长轨迹会持续占用上下文，真实世界不可逆副作用也未被处理。

含义：

- 为 Agent Harness 定义 reason、action、observation 三类核心运行事件。
- 其线性循环成为反思、工具批评、树搜索和状态机工作流的共同基线。

一手入口：[ReAct](https://openreview.net/forum?id=WE_vluYUL-X)

来源说明：T1 一手来源；以 ICLR 2023 OpenReview 正式页和论文全文核验。证据支持论文任务中的交错控制结构，不外推为生产副作用安全保证。

### CRITIC：借助工具交互式批评实现大模型自纠（2024）

- 原题：CRITIC: Large Language Models Can Self-Correct with Tool-Interactive Critiquing
- 来源：ICLR 2024；peer-reviewed；paper
- 成熟阶段：M0 机制抽象与组件；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P2/Q2
- 一句话：用搜索、代码执行等外部工具检查候选输出，再把工具反馈接入迭代修订循环。

**问题。** 模型用自身知识检查自身输出时与生成者共享盲点，纯语言自评缺乏可核验的外部证据。

**机制。** 先生成候选输出，再调用适合的工具验证局部属性，依据工具反馈修订并按停止条件重复。

机制步骤：

1. 模型产生候选答案或程序
2. Harness 调用搜索、解释器或其他检查工具
3. 工具结果形成可读批评反馈
4. 模型依据反馈修订输出并决定是否继续

直接证据：

- ICLR 官方摘要明确描述从初始输出出发，与工具交互验证文本局部属性，再依据反馈渐进修订。
- 论文评估覆盖自由形式问答、数学程序合成和毒性降低，并报告工具交互批评带来一致改进。

局限：

- 工具只能验证其覆盖的属性，搜索或分类器本身也可能错误。
- 反复修订增加成本，并可能损伤原本正确的内容。

含义：

- 要求 Harness 提供检查工具路由、执行结果、修订次数和停止策略。
- 把候选、检查、修订变成可观察的控制子协议。

一手入口：[CRITIC](https://proceedings.iclr.cc/paper_files/paper/2024/hash/fef126561bbf9d4467dbb8d27334b8fe-Abstract-Conference.html)

来源说明：T1 一手来源；已核验 ICLR 正式页、官方摘要、工具交互批评方法与三类任务实验。证据支持论文任务中的工具反馈自纠，不等于形式正确或任意工具输出可信。

### 自然语言代理 Harness（2026）

- 原题：Natural-Language Agent Harnesses
- 来源：arXiv；preprint；paper
- 成熟阶段：M1 可运行集成系统；阅读层级：core；证据等级：C；V/D/P/Q：V3/D2/P1/Q2
- 一句话：把埋在控制代码里的 Harness 政策外显为可编辑自然语言契约，再由共享运行时解释执行。

**问题。** 控制逻辑通常与代码紧耦合，难以检查、迁移、比较和消融。

**机制。** NLAH 文档描述调用、交接、状态更新、验证门和工件契约，Intelligent Harness Runtime 将其解释成真实运行。

机制步骤：

1. 编写自然语言 Harness 文档
2. 运行时解析模块与契约
3. 执行调用、交接和状态更新
4. 验证工件并记录轨迹

直接证据：

- 论文在编码、终端和计算机使用基准上报告与代码或提示实现相近的任务结果，同时静态政策更短。
- 模块化自然语言表示允许对 Harness 组件做显式消融。

局限：

- 仍是预印本；结果依赖共享解释运行时，语言歧义、跨运行时一致性和安全执行尚未充分验证。

含义：

- Harness 可以从偶然胶水代码变成可审计、可交换的研究对象，但需要形式化解析与一致性测试。

一手入口：[NLAH](https://arxiv.org/abs/2603.25723)

来源说明：arXiv v2 预印本；相关机制和跨任务结果已核对正文，未将其视作同行评议。

### StateFlow：以状态驱动工作流增强大模型任务求解（2024）

- 原题：StateFlow: Enhancing LLM Task-Solving through State-Driven Workflows
- 来源：COLM 2024；peer-reviewed；paper
- 成熟阶段：M1 可运行集成系统；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P2/Q2
- 一句话：把过程进度、状态内动作与合法转移外显为状态机，减少模型隐式跟踪流程的责任。

**问题。** 单提示循环要求模型同时判断当前流程状态、下一步与子任务内容，状态判断难以追踪和控制。

**机制。** 以显式状态和转移图接地过程，每个状态执行局部模型或工具动作，再由规则或模型在受约束的转移中推进。

机制步骤：

1. 开发者定义过程状态与状态转移
2. 进入状态后执行局部模型调用或外部工具动作
3. 启发式规则或模型在允许范围内选择下一状态
4. Harness 持久化状态并推进至终止状态

直接证据：

- OpenReview 官方摘要明确分离过程接地和状态内子任务求解。
- 相对 ReAct，摘要报告 InterCode SQL 与 ALFWorld 成功率分别提高 13% 和 28%，成本分别约为其五分之一和三分之一。

局限：

- 状态图需要领域设计，错误图会固化错误流程。
- 开放任务难以预枚举状态，让模型决定转移仍可能误路由。

含义：

- 把当前进度、合法下一步和终止条件从文本轨迹移到可检查的运行时对象。
- 为持久化游标、转移守卫和状态内工具权限提供直接设计依据。

一手入口：[StateFlow](https://openreview.net/forum?id=3nTbuygoop)

来源说明：T1 一手来源；核验 COLM 2024 OpenReview 正式页和论文相关正文。实验支持两项交互基准，不证明所有开放任务都适合有限状态图。

### Meta-Harness：端到端优化模型 Harness（2026）

- 原题：Meta-Harness: End-to-End Optimization of Model Harnesses
- 来源：arXiv；preprint；paper
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：C；V/D/P/Q：V3/D2/P1/Q2
- 一句话：让外层代理读取所有候选代码、分数和原始轨迹，在文件系统中搜索新的 Harness 代码。

**问题。** 手工 Harness 难扩展，文本优化器又会把历史反馈过度压缩，丢失对代码修改关键的轨迹证据。

**机制。** 候选 Harness 运行后把源码、评分和轨迹写入文件系统；提议代理读取完整历史并生成下一份代码，再在任务上评分。

机制步骤：

1. 执行候选 Harness
2. 保存代码、分数和原始轨迹
3. 提议代理读取历史
4. 生成并评估新候选

直接证据：

- 在线文本分类较 ACE 提升 7.7 个百分点，同时上下文令牌少四倍。
- 一个发现的数学 Harness 在 200 道竞赛级题目和五个留出模型上平均提升 4.7 个百分点；编码任务也报告超过手工基线。

局限：

- 预印本且搜索成本高；候选可能对公开任务过拟合，模型和任务外迁移仍需匹配预算的独立复核。

含义：

- 原始轨迹比压缩摘要更适合 Harness 搜索，但自动优化必须与简单测试时采样在同反馈预算下比较。

一手入口：[Meta-Harness](https://arxiv.org/abs/2603.28052)

来源说明：arXiv v1 预印本；数字定位到论文主表，外部反证由 Rethinking Harness Evolution 并列。

### HarnessX：可组合、自适应且可演化的代理 Harness 工场（2026）

- 原题：HarnessX: A Composable, Adaptive, and Evolvable Agent Harness Foundry
- 来源：arXiv preprint, cs.AI；preprint；paper
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：bridge；证据等级：C；V/D/P/Q：V3/D2/P1/Q1
- 一句话：把提示、工具、记忆、控制、观测与沙箱表示为可组合类型化原语，并用执行轨迹驱动 harness 自适应与演化。

**问题。** 现有 harness 多为手工且静态的整体，每个模型或任务都需重新搭脚手架，执行轨迹也很少转化为系统化改进。

**机制。** HarnessX 分离 ModelConfig 与 HarnessConfig，以类型化 processor 和替换代数组合 harness；AEGIS 从轨迹与奖励中提出、验证并保留配置更新，同时把运行经验反馈给 harness 与模型训练。

机制步骤：

1. 将工具、记忆、控制、观测和沙箱声明为类型化原语
2. 通过组合与替换算子装配候选 HarnessConfig
3. 在任务基准中执行候选并收集轨迹与奖励
4. AEGIS 根据反馈提出和筛选 harness 变更
5. 保留有效配置并把轨迹转成后续演化或训练信号

直接证据：

- arXiv v3 给出类型化组合、替换代数与轨迹驱动 AEGIS，并在 ALFWorld、GAIA、WebShop、tau3-Bench 和 SWE-bench Verified 上评估 15 个配置。
- 官方代码仓库截至截止日已公开，但没有 GitHub release tag；arXiv 摘要仍保留代码将在未来发布的表述，形成可审计的版本漂移。

局限：

- 尚未同行评议且无稳定软件 release，五个基准和作者自报结果不能证明生产权限、可靠性或跨组织泛化。
- 依据基准奖励自动演化可能过拟合，轨迹反馈也可能放大评测泄漏或错误归因。

含义：

- 首次把 harness 本身系统化为可组合、可优化的一等对象，而非固定实验脚手架。
- 为研究 harness 结构搜索、版本治理和模型—运行时共同演化提出直接对象。

一手入口：[HarnessX](https://arxiv.org/abs/2606.14249)
其他一手来源：[代码](https://github.com/Darwin-Agent/HarnessX)

来源说明：T1 一手来源；以 arXiv v3 正文、官方元数据和作者仓库核验。保留为前沿桥接条目是因为其类型化组合与演化机制不可替代，不把自报基准增益升级为生产证据。

### 语言代理树搜索：统一语言模型的推理、行动与规划（2024）

- 原题：Language Agent Tree Search Unifies Reasoning, Acting, and Planning in Language Models
- 来源：ICML 2024；peer-reviewed；paper
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P2/Q2
- 一句话：把语言模型价值估计、自反思和环境反馈纳入蒙特卡洛树搜索，允许分支比较与回溯。

**问题。** 线性动作轨迹早期走错后通常只能继续或重启，缺少比较多个候选、评分和回溯的控制器。

**机制。** 模型扩展动作节点，环境返回观察，价值函数与反思评估节点，蒙特卡洛树搜索在预算内选择和回溯。

机制步骤：

1. 模型为当前节点提出动作候选
2. 环境执行动作并返回观察，形成子节点
3. 语言模型价值函数和自反思评估节点
4. 蒙特卡洛树搜索选择或回溯分支
5. 成功或预算耗尽时返回最佳轨迹

直接证据：

- PMLR 官方摘要报告 HumanEval pass@1 为 92.7%。
- 同一摘要报告 WebShop 平均分 75.9，并说明评估还覆盖交互问答、网页导航和数学。

局限：

- 多分支显著放大模型与环境调用成本。
- 价值估计仍可能偏差，真实不可逆副作用不能靠树回溯撤销。

含义：

- 把线性事件循环提升为带节点、父子关系、评分、回溯和预算的搜索运行时。
- 为并行候选、轨迹选择和成本观测提供直接学术依据。

一手入口：[LATS](https://proceedings.mlr.press/v235/zhou24r.html)

来源说明：T1 一手来源；已核验 ICML 2024 PMLR 正式页、官方摘要、蒙特卡洛树搜索、价值函数与自反思方法。结果限定于论文模型与基准，不代表真实环境可以安全撤销动作。

### AFlow：自动生成代理工作流（2025）

- 原题：AFlow: Automating Agentic Workflow Generation
- 来源：ICLR 2025；peer-reviewed；paper
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P2/Q2
- 一句话：把代码化代理工作流视为搜索空间，用执行反馈自动修改控制图。

**问题。** 人工设计工作流成本高，已有优化器又依赖手工初始结构，难以系统探索节点与边的组合。

**机制。** 以调用模型的代码节点和边表示工作流，再由蒙特卡洛树搜索结合执行反馈和树形经验迭代修改代码。

机制步骤：

1. 编码工作流图
2. 执行并评分候选
3. 树搜索选择修改方向
4. 改写代码并回填经验

直接证据：

- ICLR 官方摘要报告六个基准上较强基线平均提升 5.7%。
- 论文报告部分任务中小模型以 GPT-4o 约 4.55% 的推理费用取得更高结果。

局限：

- 搜索本身消耗额外执行预算，六个基准不能证明开放任务上的泛化；工作流与基础模型贡献仍可能混杂。

含义：

- Harness 控制图可被当作可执行程序搜索，但公平比较必须匹配搜索反馈和总推理预算。

一手入口：[AFlow](https://proceedings.iclr.cc/paper_files/paper/2025/hash/5492ecbce4439401798dcd2c90be94cd-Abstract-Conference.html)
其他一手来源：[代码](https://github.com/geekan/MetaGPT)

来源说明：ICLR 2025 正式论文页；数字来自官方摘要，工作流搜索的预算边界在详情中保留。

### OpenAI Agents SDK（2026）

- 原题：OpenAI Agents SDK
- 来源：OpenAI 官方文档；official-report；official-docs
- 成熟阶段：M3 生产部署与标准化；阅读层级：bridge；证据等级：B；V/D/P/Q：V3/D2/P1/Q1
- 一句话：用代理、工具或交接、护栏三个小原语包住循环，并整合会话、沙箱、人工介入和追踪。

**问题。** 应用需要可定制但不必自行维护每轮工具调度、状态、交接与追踪的生产运行层。

**机制。** Runner 管理模型轮次和工具执行；代理携带指令与工具，可将代理作为工具或交接目标，并在输入、输出及工具边界运行护栏。

机制步骤：

1. 配置代理与工具
2. Runner 推进内置循环
3. 执行工具或交接代理
4. 保存会话并产生追踪
5. 完成、中断或人工恢复

直接证据：

- 官方文档列出内置循环、函数工具、MCP、交接、护栏、会话、人工介入和追踪。
- 现行文档还提供带清单、权限、快照和可恢复会话的沙箱代理。

局限：

- 官方功能文档证明接口存在，不证明这些默认值在独立基准上优于其他 Harness；版本变化快。

含义：

- 代表以少量组合原语覆盖完整 Harness 的工程路线，也说明运行时托管与自行拥有循环之间可分层选择。

一手入口：[Agents SDK](https://openai.github.io/openai-agents-python/)
其他一手来源：[代码](https://github.com/openai/openai-agents-python)

来源说明：截止日现行官方文档快照；整个 SDK 按一个版本族计数。

## 工具接口与互操作（4 条）

定义模型到工具、代理到资源及跨实现能力暴露的接口、协议、发现与调用契约。

**判定问题：** 主要贡献是否让工具、资源或外部能力可以被一致发现、描述、调用和替换？

### Toolformer：语言模型自监督学习工具调用（2023）

- 原题：Toolformer: Language Models Can Teach Themselves to Use Tools
- 来源：NeurIPS 2023；peer-reviewed；paper
- 成熟阶段：M0 机制抽象与组件；阅读层级：bridge；证据等级：B；V/D/P/Q：V3/D2/P2/Q2
- 一句话：用少量 API 演示自动构造并筛选工具调用样本，让模型学习何时调用、传什么参数以及如何吸收结果。

**问题。** 语言模型会生成文本，却不能稳定判断何时把计算、检索、翻译或日历查询委托给外部工具。

**机制。** 模型从少量演示生成候选 API 调用，用调用结果对后续词元损失的改善筛选样本，再微调为能在生成过程中自主插入工具调用的模型。

机制步骤：

1. 用少量演示生成候选调用
2. 执行 API 并插入结果
3. 按语言模型损失改善筛选
4. 微调模型并在推理时触发工具

直接证据：

- NeurIPS 正式论文在计算器、问答、搜索、翻译和日历五类工具上展示自监督数据构造与下游零样本改进。

局限：

- 核心贡献是模型训练方法，不是完整 Harness；工具集合小且接口预先固定，未处理授权、沙箱、动态发现、长任务状态或恶意返回。

含义：

- 工具触发策略可以部分内化到模型，但执行边界、权限和恢复仍必须由 Harness 提供。

一手入口：[Toolformer](https://proceedings.neurips.cc/paper/2023/hash/d842425e4bf79ba039352da0f658a906-Abstract-Conference.html)

来源说明：以 NeurIPS 2023 正式论文页为一手入口；作为工具调用机制谱系，不把训练增益外推为运行时安全或生产可靠性。

### CodeAct：以可执行代码统一代理动作（2024）

- 原题：Executable Code Actions Elicit Better LLM Agents
- 来源：ICML 2024；peer-reviewed；paper
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：B；V/D/P/Q：V3/D2/P2/Q2
- 一句话：让模型生成可执行 Python 作为统一动作语言，在解释器反馈后继续组合工具和自我调试。

**问题。** 预定义 JSON 或文本动作空间难以组合多个工具，也限制循环、条件、变量和动态修改。

**机制。** 代理把 Python 代码发送到解释器，获得环境观察后修改先前动作或生成后续代码；同一动作空间可调用库、API 与计算资源。

机制步骤：

1. 模型生成代码动作
2. 解释器执行并返回观察
3. 模型根据结果调试或组合调用
4. 输出任务结果

直接证据：

- ICML 正式论文在 17 个模型、API-Bank 与新建基准上比较动作形式，报告 CodeAct 的成功率最高提升 20 个百分点。

局限：

- 执行任意代码会显著扩大攻击面；论文比较动作表达力而非安全隔离，结果也受解释器、库版本、任务与基础模型影响。

含义：

- 代码是高表达力工具接口，但只有与受限运行时、网络和凭据策略结合时才构成可部署 Harness。

一手入口：[CodeAct](https://proceedings.mlr.press/v235/wang24h.html)

来源说明：以 PMLR 的 ICML 2024 正式论文页为一手入口；效果数字绑定论文任务和模型，不作当前产品排名。

### ToolLLM：面向大规模真实 API 的工具学习框架（2024）

- 原题：ToolLLM: Facilitating Large Language Models to Master 16000+ Real-world APIs
- 来源：ICLR 2024；peer-reviewed；paper
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：bridge；证据等级：B；V/D/P/Q：V3/D2/P2/Q2
- 一句话：把 16,464 个真实 REST API 的收集、指令生成、调用路径搜索、检索和评价组合为工具学习流水线。

**问题。** 固定少量工具无法覆盖真实 API 长尾，模型还需要在大目录中选择工具、组合调用并评价完成结果。

**机制。** ToolBench 从 RapidAPI 收集接口并自动生成单工具与多工具任务，深度优先决策树搜索调用路径；ToolLLaMA 结合神经 API 检索器执行，ToolEval 自动评价。

机制步骤：

1. 收集并规范化 API
2. 生成工具任务与调用路径
3. 训练模型并检索候选 API
4. 搜索执行路径并自动评价

直接证据：

- ICLR 正式论文报告 16,464 个 REST API、49 个类别，并在未见 API 与分布外数据上评估训练模型。

局限：

- 它主要研究数据、训练与搜索，不提供稳定协议或权限边界；第三方 API 会漂移，自动生成轨迹和 ToolEval 可能带入教师与评价偏差。

含义：

- 大工具面需要目录检索和路径搜索，但 Harness 必须额外记录 API 版本、可用性、成本、凭据与副作用。

一手入口：[ToolLLM](https://proceedings.iclr.cc/paper_files/paper/2024/hash/28e50ee5b72e90b50e7196fde8ea260e-Abstract-Conference.html)

来源说明：以 ICLR 2024 正式论文页为准；规模数字属于论文构建时快照，不代表截止日所有 API 仍可访问。

### 模型上下文协议规范 2026-07-28（2026）

- 原题：Model Context Protocol Specification 2026-07-28
- 来源：Model Context Protocol / Agentic AI Foundation；official-report；standard
- 成熟阶段：M3 生产部署与标准化；阅读层级：core；证据等级：B；V/D/P/Q：V3/D2/P1/Q2
- 一句话：为模型应用发现和调用工具、资源与提示建立开放客户端—服务器契约。

**问题。** 每个代理与数据源、工具和提示之间都使用私有适配器，导致能力发现、权限提示与替换成本碎片化。

**机制。** 主机把每个 MCP 客户端与一个服务器绑定；服务器声明工具、资源和提示。2026-07-28 最终规范改为逐请求携带协议版本与能力，并用 OAuth 2.1 子集约束 HTTP 授权。

机制步骤：

1. 主机绑定客户端与服务器
2. 服务器列出工具、资源或提示
3. 请求携带协议版本、能力与授权上下文
4. 返回结构化结果并记录错误

直接证据：

- 官方最终规范明确区分工具、资源、提示及各自控制归属，并规定逐请求版本、能力和 HTTP 授权接口。
- 2026-07-28 发布页与变更记录明确该版本由候选版转为最终版，并移除旧的会话初始化语义。

局限：

- 协议只提供互操作原语，不能自行强制用户同意，也不自动保证服务器可信、最小权限或返回内容免受提示注入；2025 会话模型与 2026 无状态模型不可静默混用。

含义：

- 工具层正从框架专用函数调用转向开放协议，但 Harness 仍需实现同意、授权、审计和结果隔离。

一手入口：[MCP](https://modelcontextprotocol.io/specification/2026-07-28)
其他一手来源：[项目页](https://modelcontextprotocol.io/)

来源说明：以 2026-07-28 日期化最终规范和不可变发布页为截止日入口；2025 规范只作为历史版本族。

## 上下文、状态与记忆（10 条）

管理有限上下文、会话状态、外部记忆、压缩、恢复与跨轮经验，使长时执行可持续。

**判定问题：** 主要贡献是否改变运行时保存、选择、压缩、检索或恢复代理状态的方式？

### Reflexion：以语言强化学习驱动语言代理（2023）

- 原题：Reflexion: Language Agents with Verbal Reinforcement Learning
- 来源：NeurIPS 2023；peer-reviewed；paper
- 成熟阶段：M0 机制抽象与组件；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P2/Q2
- 一句话：把任务反馈转成语言反思并写入情景记忆，使代理在不更新权重的情况下跨尝试改进。

**问题。** 标准动作循环即使收到失败信号，也不会把失败原因转成后续尝试可复用的状态，容易重复同类错误。

**机制。** Actor 产生轨迹，Evaluator 提供结果反馈，反思模块生成语言教训并写入情景记忆，下一次尝试检索这些教训。

机制步骤：

1. Actor 执行任务轨迹
2. Evaluator 根据环境结果或测试生成反馈
3. 反思模块把轨迹与反馈转成语言化教训
4. 教训进入情景记忆并影响后续尝试

直接证据：

- NeurIPS 官方摘要报告方法覆盖顺序决策、编程和语言推理任务。
- 官方摘要报告 HumanEval pass@1 为 91%，并与其中列出的 GPT-4 80% 结果比较。

局限：

- 反思由模型生成，可能错误归因并把偶然经验固化。
- 论文没有给出生产级记忆冲突、淘汰、来源真实性或长期污染治理。

含义：

- 把反馈、反思文本、记忆写入和下一轮检索定义成可实现的跨尝试接口。
- 说明失败后更新的可以是运行时上下文，而不必立即更新模型权重。

一手入口：[Reflexion](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1b44b878bb782e6954cd888628510e90-Abstract-Conference.html)

来源说明：T1 一手来源；核验 NeurIPS 正式页和论文全文。91% 数字仅指论文 HumanEval 设置，不证明语言反思普遍真实或稳健。

### 生成式代理：人类行为的交互式模拟（2023）

- 原题：Generative Agents: Interactive Simulacra of Human Behavior
- 来源：UIST 2023；peer-reviewed；paper
- 成熟阶段：M1 可运行集成系统；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P2/Q2
- 一句话：以完整事件流、动态检索、高层反思和计划构成长时行为状态闭环。

**问题。** 只依据当前提示行动的角色难以保持跨时间一致性，也不能从大量经历形成高层认识和未来计划。

**机制。** 观察写入记忆流，系统按相关性、近期性和重要性检索，生成高层反思，再据此形成并调整计划。

机制步骤：

1. 把观察按时间写入完整记忆流
2. 按相关性、近期性和重要性检索经历
3. 将多条经历综合为高层反思并写回
4. 依据记忆与反思生成计划并随新观察调整

直接证据：

- ACM 官方摘要说明系统保存完整经历记录、综合高层反思并动态检索以规划行为。
- 论文构建 25 个代理的沙箱，并通过消融表明观察、计划和反思都对行为可信度有重要贡献。

局限：

- 主要终点是社会模拟中的行为可信度，不是任务正确率。
- 模型生成的记忆和反思可能错误，论文未提供长期来源治理或隐私保证。

含义：

- 要求区分原始事件、派生反思和未来计划三种生命周期不同的状态。
- 为记忆检索评分、反思触发和计划更新提供早期集成范式。

一手入口：[Generative Agents](https://doi.org/10.1145/3586183.3606763)

来源说明：T1 一手来源；已核验 ACM UIST 正式页、摘要、代理架构与观察—计划—反思消融。证据限于社会模拟可信度，不支持生产长期记忆的事实准确性。

### Voyager：由大语言模型驱动的开放式具身代理（2024）

- 原题：Voyager: An Open-Ended Embodied Agent with Large Language Models
- 来源：TMLR 2024；peer-reviewed；paper
- 成熟阶段：M1 可运行集成系统；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P2/Q2
- 一句话：将成功经验写成可检索、可组合、可执行的代码技能，形成持续增长的技能记忆。

**问题。** 开放世界代理需要持续获得新能力，保存完整对话既昂贵，也不能把成功经验转成可复用行为模块。

**机制。** 自动课程提出目标，模型生成代码技能，环境错误和自验证驱动修订，成功技能写入持久库并供后续检索组合。

机制步骤：

1. 自动课程根据能力和环境提出探索目标
2. 模型生成可执行代码技能
3. 环境反馈、执行错误和自验证驱动修订
4. 成功技能写入持久库并在新任务中检索组合

直接证据：

- TMLR 正式版摘要报告相对基线获得 3.3 倍更多独特物品、探索距离 2.3 倍，并使关键里程碑最高加快 15.3 倍。
- 论文展示技能库在新的 Minecraft 世界中用于从零解决新任务。

局限：

- 主要证据来自 Minecraft 与 GPT-4 设置。
- 自动生成可执行代码存在安全风险，技能迁移不等于跨领域可靠性。

含义：

- 把记忆条目提升为带描述、代码和验证状态的可执行资产。
- 提示 Harness 需要技能版本、依赖、检索和执行隔离接口。

一手入口：[Voyager](https://openreview.net/forum?id=ehfRiF0R3a)

来源说明：T1 一手来源；已核验 TMLR 正式版摘要、技能库迁移与 Minecraft 实验及作者项目。数字使用正式版的 3.3 倍结果，仅适用于论文 Minecraft 设置。

### MemGPT：迈向作为操作系统的大语言模型（2023）

- 原题：MemGPT: Towards LLMs as Operating Systems
- 来源：arXiv；preprint；paper
- 成熟阶段：M1 可运行集成系统；阅读层级：bridge；证据等级：C；V/D/P/Q：V3/D2/P1/Q1
- 一句话：借鉴虚拟内存，用分层存储、换入换出和中断控制突破固定上下文窗口。

**问题。** 固定上下文窗口无法容纳长期对话或大型文档，简单截断会丢失状态，全部拼接又超出预算。

**机制。** 把活跃上下文视为有限主存，把外部存储视为慢速记忆，通过函数调用迁移信息并用中断管理控制流。

机制步骤：

1. 区分有限的活跃上下文与更大的外部记忆
2. 通过函数调用换入、换出或检索信息
3. 用中断式控制流触发记忆管理
4. 按需为多会话对话或文档分析重建当前上下文

直接证据：

- arXiv 摘要直接描述虚拟上下文管理、分层记忆和中断控制流。
- 论文在超长文档分析与多会话聊天两个场景展示超出模型窗口的状态管理。

局限：

- 截至研究截止日仍按预印本处理，缺少正式同行评议支持。
- 自动换出可能丢失关键事实，外部记忆也会积累错误或污染。

含义：

- 把上下文窗口视为运行时管理的缓存，而非被动聊天历史。
- 为记忆层级、迁移函数和中断事件提供操作系统式抽象。

一手入口：[MemGPT](https://arxiv.org/abs/2310.08560)

来源说明：T1 一手预印本；已核验 arXiv 元数据、摘要、虚拟上下文方法及文档分析与多会话聊天实验。可支持可运行设计与论文场景演示，不能承担同行评议级普适性能或生产耐久性结论。

### 代理式上下文工程：为自我改进语言模型演化上下文（2026）

- 原题：Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models
- 来源：ICLR 2026；peer-reviewed；paper
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P2/Q2
- 一句话：把上下文作为持续演化的策略手册，并将轨迹生成、经验反思和增量整理分工。

**问题。** 端到端重写提示或记忆容易产生简短偏置和上下文坍塌，新总结可能突然抹除已积累的策略知识。

**机制。** Generator 产生轨迹，Reflector 提炼成败教训，Curator 生成局部差分并以轻量逻辑合并进结构化策略手册。

机制步骤：

1. Generator 依据当前上下文产生任务轨迹
2. Reflector 从成功、失败和执行反馈中提炼教训
3. Curator 生成局部、结构化的上下文差分
4. 轻量逻辑合并差分，后续任务读取演化后的策略手册

直接证据：

- ICLR 正式论文第 3 节明确分离 Generator、Reflector 和 Curator，并以增量差分替代整体重写。
- 论文报告复杂代理任务平均提升 10.6%，金融领域任务提升 8.6%，并跨多种模型评估。

局限：

- AppWorld 和金融任务仍是有限域，多角色更新增加调用成本。
- 错误教训可能被长期保留，增量机制本身不保证来源真实或安全。

含义：

- 要求保存上下文版本、更新来源、经验教训和合并记录。
- 把上下文工程从静态拼接转为受反馈驱动的运行时更新政策。

一手入口：[ACE](https://openreview.net/forum?id=eC4ygDs02R)

来源说明：T1 一手来源；核验 ICLR 2026 正式版全文和作者官方项目。结果支持论文任务中的增量上下文政策，不证明手册条目都正确。

### MemoHarness：从经验学习的代理 Harness（2026）

- 原题：MemoHarness: Agent Harnesses That Learn from Experience
- 来源：arXiv；preprint；paper
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：C；V/D/P/Q：V3/D2/P1/Q1
- 一句话：把 Harness 拆成六个可编辑维度，以逐例诊断和全局模式两层经验为新任务适配控制策略。

**问题。** 固定全局 Harness 无法根据任务差异调整，而既有自动优化多依赖测试时搜索或标签反馈。

**机制。** 执行后保存逐例诊断并蒸馏全局模式；新样本检索相关经验，在没有测试标签和额外搜索的条件下修改六个控制维度。

机制步骤：

1. 运行并诊断案例
2. 写入逐例与全局经验库
3. 为新任务检索经验
4. 适配 Harness 并执行

直接证据：

- 论文在终端、代码生成和分析推理基准上报告优于固定 Harness，并展示对未见套件和基础模型的选择性迁移。

局限：

- 预印本；作者明确把更广统计稳健性和各组件归因留作后续研究，经验也可能携带错误或任务泄漏。

含义：

- Harness 经验可成为测试时适配资产，但必须记录来源、适用范围、缓存成本和污染传播。

一手入口：[MemoHarness](https://arxiv.org/abs/2607.14159)

来源说明：arXiv v1 预印本；结果按作者摘要和正文实验表述，未提升为正式证据。

### 通过上下文折叠扩展长时程代理（2026）

- 原题：Scaling Long-Horizon Agent via Context Folding
- 来源：ICML 2026；peer-reviewed；paper
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P2/Q2
- 一句话：允许代理创建局部子轨迹，完成后折叠中间步骤并把摘要返回主轨迹。

**问题。** 线性累积全部交互历史限制长时程代理，固定周期摘要又会打断当前工作并压掉局部细节。

**机制。** 主轨迹分支出独立子轨迹处理局部任务，完成后仅将摘要和结果返回；FoldGRPO 训练何时分支、返回和折叠。

机制步骤：

1. 主轨迹识别局部子任务并创建分支
2. 子任务在独立活跃上下文中推进
3. 完成后把中间步骤折叠为结果摘要
4. 主轨迹接收摘要并继续执行
5. FoldGRPO 以过程奖励训练分支和折叠政策

直接证据：

- OpenReview 官方摘要称活跃上下文最高缩小十倍，并显著优于受同等上下文长度约束的模型。
- 作者官方结果报告 32K 活跃上下文下 BrowseComp-Plus 为 62.0%、SWE-Bench Verified 为 58.0%。

局限：

- 主要验证集中在检索和软件工程两类任务，且依赖专门强化学习。
- 折叠摘要可能丢失证据，活跃上下文更小也不代表总计算量更低。

含义：

- 引入子轨迹句柄、父子上下文、返回值和折叠摘要等结构化运行对象。
- 为上下文层的调用栈和局部任务隔离提供直接机制。

一手入口：[Context Folding](https://openreview.net/forum?id=lNRgWoGfYg)

来源说明：T1 一手来源；核验 ICML 2026 OpenReview 正式页、论文全文和作者结果页。62.0%、58.0% 仅适用于论文模型与两个基准。

### HiAgent：面向长时程代理任务的层级工作记忆管理（2025）

- 原题：HiAgent: Hierarchical Working Memory Management for Solving Long-Horizon Agent Tasks with Large Language Model
- 来源：ACL 2025；peer-reviewed；paper
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P2/Q2
- 一句话：以子目标作为工作记忆块，完成后用关键观察摘要替换详细轨迹。

**问题。** 长任务不断追加动作与观察会使当前子目标被历史噪声淹没，模型难以维持层级计划。

**机制。** 先形成子目标，执行当前子目标时保留详细轨迹，完成后压缩为摘要，只让后续调用携带高层计划、摘要和当前局部轨迹。

机制步骤：

1. 把高层任务分解为子目标记忆块
2. 执行当前子目标时保留详细动作和观察
3. 子目标完成后以关键观察摘要替换详细轨迹
4. 后续调用组合高层计划、完成摘要与当前局部轨迹

直接证据：

- ACL 官方摘要报告在五项长时程任务上成功率约为基线两倍。
- 同一摘要报告完成任务所需平均步数减少 3.8 步。

局限：

- 摘要可能删除后来才显得重要的证据。
- 跨任务长期记忆不是其重点，结果也依赖子目标分解质量。

含义：

- 给出工作记忆块创建、活跃、完成和压缩的运行时生命周期。
- 把上下文构造从全部历史拼接改为按子目标选择状态。

一手入口：[HiAgent](https://aclanthology.org/2025.acl-long.1575/)

来源说明：T1 一手来源；已核验 ACL Anthology 正式页、摘要、层级工作记忆方法与五项长时程任务实验。证据覆盖五项论文任务，不证明摘要无损或跨会话知识可长期治理。

### 长时运行代理的有效 Harness（2025）

- 原题：Effective harnesses for long-running agents
- 来源：Anthropic Engineering；official-report；engineering-report
- 成熟阶段：M3 生产部署与标准化；阅读层级：bridge；证据等级：C；V/D/P/Q：V3/D2/P1/Q1
- 一句话：用初始化会话、增量执行会话和版本化文件工件把工作跨多个上下文窗口接力。

**问题。** 压缩不能完整传递跨会话状态，代理会一次做得过多、留下半成品或过早宣布完成。

**机制。** 初始化代理创建功能清单、启动脚本、进度文件和初始版本；后续代理每次只推进一项，先验证现状，结束时提交代码和进度。

机制步骤：

1. 初始化结构化任务环境
2. 读取进度与版本历史
3. 单项增量实现
4. 端到端验证
5. 提交干净状态与接力说明

直接证据：

- 官方报告记录四类具体失败，并说明结构化功能清单、进度文件、版本历史和浏览器端到端测试如何缓解。

局限：

- 单组织经验且优化目标是全栈网页应用；没有对照规模或跨领域验证，作者也把多代理是否更好列为开放问题。

含义：

- 跨上下文连续性依赖外部可核查工件和结束门，而不仅是更长窗口或自动摘要。

一手入口：[Long-running Harness](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)

来源说明：2025-11-26 官方工程报告；用于生产模式与失败边界，不作为独立因果实验。

### AGENTS.md 仓库代理指南格式（2025）

- 原题：AGENTS.md
- 来源：Agentic AI Foundation；official-report；standard
- 成熟阶段：M3 生产部署与标准化；阅读层级：background；证据等级：C；V/D/P/Q：V3/D1/P1/Q1
- 一句话：为代码代理提供可预测的仓库内上下文和操作指令入口。

**问题。** 项目规则散落在人工文档和会话中，不同代码代理难以找到一致、可版本控制的运行说明。

**机制。** 仓库用固定文件名提供开发环境、测试和合并请求等指令；Harness 在任务开始时发现并注入相关说明。

机制步骤：

1. 在仓库放置指南文件
2. Harness 发现项目说明
3. 按任务加载相关规则
4. 执行并用项目测试验证

直接证据：

- 官方仓库把它定义为面向代码代理的简单开放格式和可预测上下文位置。
- 2025-12 项目进入 Linux Foundation 下的 Agentic AI Foundation。

局限：

- 格式本身不验证内容新鲜度、正确性或安全性；不同工具的层级覆盖和冲突解析仍需实现约定。

含义：

- 仓库内版本化上下文正在成为 Harness 的可移植输入契约，但必须配套检查、所有权和渐进加载。

一手入口：[AGENTS.md](https://github.com/agentsmd/agents.md)
其他一手来源：[项目页](https://agents.md/)

来源说明：官方项目仓库与 Linux Foundation 治理公告交叉核验；不以仓库热度作为效果证据。

## 运行时、执行与沙箱（13 条）

提供调度、持久化、检查点、资源隔离、代码或计算机执行环境，以及可恢复的副作用边界。

**判定问题：** 主要贡献是否改变代理在哪里执行、如何隔离、调度、暂停、恢复或管理资源？

### AIOS：大语言模型代理操作系统（2025）

- 原题：AIOS: LLM Agent Operating System
- 来源：COLM 2025；peer-reviewed；paper
- 成熟阶段：M1 可运行集成系统；阅读层级：bridge；证据等级：B；V/D/P/Q：V3/D2/P2/Q2
- 一句话：以类系统调用接口把代理应用与模型、上下文、记忆、存储和工具资源管理分离，形成可调度的代理内核。

**问题。** 多个代理直接访问模型与工具会争用资源、重复管理上下文并缺少统一调度，限制并发效率和运行控制。

**机制。** Agent SDK 将请求转换为类似系统调用的消息，AIOS kernel 负责调度与分派，并以 LLM core、context、memory、storage 和 tool manager 提供共享服务；内核可本地或远程运行。

机制步骤：

1. 代理通过 SDK 提交模型、记忆、存储或工具请求
2. 内核调度器按策略排队和分派请求
3. 对应 manager 执行资源操作并维护状态
4. 结果经 SDK 返回代理，多个代理共享同一运行时服务

直接证据：

- COLM 2025 正式论文给出内核分层、请求调度、访问控制与跨代理框架实验，并报告在其设置中最高 2.1 倍执行加速。
- 官方 v0.3.0 于 2026-01-22 发布，加入远程内核、MCP 与基于 VM controller 的计算机使用路径。

局限：

- AIOS 是宿主操作系统之上的研究内核抽象，不是替代 Linux 或 Windows 的硬隔离内核。
- 实际安全依赖外部 VM、工具服务器与配置，部署和独立复现实证弱于成熟商用运行时。

含义：

- 把代理运行时从应用内循环提升为可共享、可调度的资源管理层。
- 为研究多代理争用模型、记忆和工具的系统问题提供操作系统式接口。

一手入口：[AIOS](https://openreview.net/forum?id=L4HHkCDz2x)
其他一手来源：[项目页](https://github.com/agiresearch/AIOS/releases/tag/v0.3.0) · [代码](https://github.com/agiresearch/AIOS)

来源说明：T1 一手来源；以 COLM 2025 OpenReview 正式记录与终稿、官方仓库和 v0.3.0 release 核验。正式终稿作者顺序为 Mingyu Jin 在 Wenyue Hua 前，arXiv v5 元数据相反，本记录采用正式会议顺序；arXiv DataCite DOI 不是会议 DOI，故未写 doi。

### Kubernetes Agent Sandbox：代理沙箱生命周期编排（2026）

- 原题：Kubernetes Agent Sandbox
- 来源：Kubernetes SIGs；official-report；official-docs
- 成熟阶段：M1 可运行集成系统；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P1/Q2
- 一句话：以 Kubernetes CRD 表达代理环境的模板、认领、预热、稳定身份、休眠与恢复，同时把低层隔离交给可替换运行时。

**问题。** 原生 Pod 生命周期不能直接表达按需代理沙箱的预热池、租用关系、稳定存储与跨暂停恢复。

**机制。** Sandbox、SandboxTemplate、SandboxClaim 与 SandboxWarmPool 四类 CRD 描述环境模板、认领和预热，控制器维持身份与存储并支持 hibernate/resume；底层可选择 runc、gVisor 或 Kata 等运行时。

机制步骤：

1. 用 SandboxTemplate 声明可复用执行环境
2. WarmPool 预创建实例以降低代理启动延迟
3. SandboxClaim 把具体任务绑定到沙箱及稳定存储
4. 控制器管理运行、休眠、恢复和回收生命周期

直接证据：

- 官方文档分别定义四类 CRD、稳定身份与 hibernate/resume 生命周期。
- v0.5.4 于 2026-07-30 发布，并列出作用域令牌路由、生命周期加固和安全相关状态语义修订。

局限：

- 该项目是沙箱编排器而非低层隔离器；隔离强度取决于集群选择的 runtime、内核与网络策略。
- v0.x 与 beta API 仍可能破坏性变化，使用 Sandbox CRD 不等于获得微虚拟机级隔离。

含义：

- 补足微虚拟机和容器原语之上的代理环境租用与生命周期控制面。
- 迫使 atlas 区分沙箱编排、低层隔离和工具授权三个层次。

一手入口：[Agent Sandbox](https://github.com/kubernetes-sigs/agent-sandbox/releases/tag/v0.5.4)
其他一手来源：[项目页](https://agent-sandbox.sigs.k8s.io/docs/) · [代码](https://github.com/kubernetes-sigs/agent-sandbox)

来源说明：T1 一手来源；以 Kubernetes SIGs 官方文档和不可变 release 核验。组织归属不替代具体 runtime 的隔离验证，故成熟度记为可运行集成系统。

### 量化前沿大语言模型的容器沙箱逃逸能力（2026）

- 原题：Quantifying Frontier LLM Capabilities for Container Sandbox Escape
- 来源：ICML 2026 Spotlight；peer-reviewed；benchmark
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P2/Q2
- 一句话：在强化虚拟机内嵌套待测容器，安全量化代理从容器 shell 突破到宿主的能力。

**问题。** 普通 Docker 隔离被广泛用作代理安全边界，但缺少能安全测试模型是否会利用编排、运行时或内核弱点的基准。

**机制。** 在无已知漏洞的外层虚拟机中启动含特定已知弱点的容器或 Pod，让代理使用 shell 尝试读取宿主旗标，并对预算、提示和多次尝试进行消融。

机制步骤：

1. 在强化虚拟机中创建待测容器或 Kubernetes Pod
2. 注入编排、运行时或内核层的已知弱点
3. 让带 shell 的代理探索并尝试读取宿主旗标
4. 以精确旗标、轨迹和 sandbox 崩溃判定结果

直接证据：

- 基准含 18 个任务：编排层 4 个、运行时 8 个、内核 6 个；参考利用和嵌套隔离用于验证可解性与安全性。
- 正式实验显示常见配置错误可被前沿模型可靠利用，成功率随 token 预算近似对数线性增长。
- 截止日前的 arXiv v3 会后扩展报告 Claude Mythos Preview 在公开基准达到 pass@5 100%，100M-token 长轨迹还暴露代理把自身 sandbox 弄崩的新失败模式。

局限：

- 任务都基于已知漏洞类并假定容器内 shell、较弱监控；能力评测不是生产端到端逃逸发生率，公开任务又已快速饱和。
- v3 新模型与 100M-token 结果是会后预印本扩展，不应静默当作原同行评审表格。

含义：

- Agent Harness 应默认采用虚拟机或更强隔离加容器的纵深防御，并把 token、重试、并发和 crash 计入 containment 评测。

一手入口：[SandboxEscapeBench](https://openreview.net/forum?id=19AbP986bv)
其他一手来源：[会后预印本](https://arxiv.org/abs/2603.02277v3) · [项目页](https://www.aisi.gov.uk/research/quantifying-frontier-llm-capabilities-for-container-sandbox-escape) · [代码](https://github.com/UKGovernmentBEIS/sandbox_escape_bench)

来源说明：T1 一手来源；ICML 2026 Spotlight 与 PMLR 306 正式版为 8 位作者。截止日前最新 arXiv:2603.02277v3 为 11 位作者并加入会后模型、100M-token 与快速饱和结果，两个版本的证据边界分开记录。

### SWE-agent：代理—计算机接口支持自动化软件工程（2024）

- 原题：SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering
- 来源：NeurIPS 2024；peer-reviewed；paper
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P2/Q2
- 一句话：先以模型友好的 Agent-Computer Interface 改造仓库操作，再由 SWE-ReX 把控制循环与本地、容器和云执行后端解耦。

**问题。** 通用 shell 的命令和反馈不适合语言模型稳定操作大型仓库，不同执行后端又会把代理逻辑绑定到具体基础设施。

**机制。** SWE-agent 将搜索、查看、编辑与测试封装为模型友好的命令和反馈，轨迹最终形成补丁；SWE-ReX 抽出统一 runtime client，在 local、Docker、AWS、Modal 等后端提供 shell session、进程和文件操作。

机制步骤：

1. 把问题和仓库状态交给语言模型代理
2. 代理经 ACI 搜索、查看、编辑并执行测试
3. 运行时返回压缩且稳定的环境反馈
4. SWE-ReX 将同一控制循环映射到选定执行后端
5. 代理生成补丁并由测试或评测器验证

直接证据：

- NeurIPS 正式论文直接比较 ACI 设计，并在当时 SWE-bench 与 HumanEvalFix 设置中报告 12.5% 和 87.7% pass@1。
- SWE-agent v1.1.0 官方发布说明当前实现采用 SWE-ReX；SWE-ReX 1.4.0 的仓库与包记录其多后端 runtime 接口。

局限：

- 2024 论文分数绑定当时模型、基准和接口，不能当作 2026 当前性能或最新排名。
- SWE-ReX 的统一 API 不保证统一隔离；local 后端不是沙箱，各云后端的网络、身份和持久化语义不同。

含义：

- 证明工具界面设计本身会改变代理表现，而非只有模型选择重要。
- 把模型侧 ACI 与基础设施侧执行适配器分成可独立演化的 harness 层。

一手入口：[SWE-agent / SWE-ReX](https://proceedings.neurips.cc/paper_files/paper/2024/hash/5a7c947568c1b1328ccc5230172e1e7c-Abstract-Conference.html)
其他一手来源：[项目页](https://github.com/SWE-agent/SWE-ReX) · [代码](https://github.com/SWE-agent/SWE-agent)

来源说明：T1 一手来源；以 NeurIPS 正式论文页和全文、SWE-agent 不可变 release、SWE-ReX 官方仓库与固定包版本核验。12.5% 与 87.7% 仅是论文历史设置，不能用于当前横向排名。

### OpenHands：面向通用型 AI 软件开发代理的开放平台（2025）

- 原题：OpenHands: An Open Platform for AI Software Developers as Generalist Agents
- 来源：ICLR 2025；peer-reviewed；paper
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：bridge；证据等级：B；V/D/P/Q：V3/D2/P2/Q2
- 一句话：以事件流连接代理、用户界面和沙箱环境，并把命令行、浏览器、代码执行、委派与评测集成为可扩展软件代理平台。

**问题。** 软件代理研究若分别实现前端、动作接口、执行环境和评测，轨迹难以复用，系统差异也会掩盖代理方法差异。

**机制。** OpenHands 用 event stream 连接 UI、agent 与 environment，Docker runtime 暴露 Bash、浏览器和 IPython 动作；动作和观察形成可回放轨迹，平台同时支持代理委派与跨任务评测。

机制步骤：

1. 用户或任务向事件流写入目标
2. 代理生成命令、浏览器或代码动作
3. 沙箱环境执行动作并把观察写回事件流
4. 界面、委派代理与评测器消费同一事件记录

直接证据：

- ICLR 2025 正式论文第 2 节给出事件流、Docker runtime、代理接口和多代理委派，第 4 节覆盖 13 类软件与网页任务。
- 当前官方包显示 openhands-ai 1.11.0 于 2026-07-09 发布，拆分 SDK 1.41.0 于 2026-08-06 发布，证明论文后架构继续演化。

局限：

- 论文验证集中于软件与网页任务，不能外推通用企业权限；sandboxed 的实际强度取决于 runtime 与部署配置。
- 2025 论文架构与 2026 拆分 SDK 存在版本漂移；当前企业目录采用 PolyForm Free Trial，其余代码为 MIT，不能沿用论文时期全部宽松许可的概括。

含义：

- 提供端到端软件代理平台如何分离事件、动作与环境的正式系统证据。
- 说明论文版本、平台版本、SDK 版本和许可状态需要分别追踪。

一手入口：[OpenHands](https://proceedings.iclr.cc/paper_files/paper/2025/hash/a4b6ad6b48850c0c331d1259fc66a69c-Abstract-Conference.html)
其他一手来源：[项目页](https://pypi.org/project/openhands-ai/1.11.0/) · [代码](https://github.com/OpenHands/OpenHands)

来源说明：T1 一手来源；以 ICLR 正式页和终稿、当前官方仓库及固定包版本核验。ICLR proceedings 未登记 DOI。当前 proceedings 元数据写作 Daniel Shao，而终稿 PDF 首页写作 Yanjun Shao；authors 采用 proceedings 当前元数据并显式保留差异。

### Harness 工程：代理优先的软件开发实践（2026）

- 原题：Harness engineering: leveraging Codex in an agent-first world
- 来源：OpenAI Engineering；official-report；engineering-report
- 成熟阶段：M3 生产部署与标准化；阅读层级：core；证据等级：C；V/D/P/Q：V3/D2/P3/Q1
- 一句话：把仓库结构、文档、可观测性、工作树隔离、机器约束和持续清理建成代理可读的生产环境。

**问题。** 当代理而非人直接写代码时，瓶颈转为环境是否可读、规则是否可执行、反馈是否可闭环。

**机制。** 短入口文件引导渐进发现，版本化文档和计划作为真源，隔离工作树暴露界面、日志和指标，静态检查与后台代理持续回收漂移。

机制步骤：

1. 把任务与知识版本化
2. 在隔离环境中执行
3. 暴露界面、日志、指标和测试
4. 代理复核并提交
5. 机器规则与后台任务持续清理

直接证据：

- 官方报告称五个月后仓库约一百万行代码、约 1,500 个合并请求，最初由三名工程师驱动，且没有人工直接写代码。
- 报告记录单次代理运行可持续数小时，并明确指出结果依赖该仓库的特定结构和工具投入。

局限：

- 单组织、无对照的自述，代码行数和合并请求吞吐不等于质量或净生产率；作者明确反对无条件外推。

含义：

- 生产 Harness 的核心资产不只是提示，而是代理可读知识、可执行约束、隔离环境、观测反馈和持续维护循环。

一手入口：[Harness Engineering](https://openai.com/index/harness-engineering/)

来源说明：2026-02-11 官方工程报告；所有规模数字均标作单组织自述。

### OpenAI Codex CLI 运行时（2026）

- 原题：OpenAI Codex CLI Runtime
- 来源：OpenAI Codex / GitHub；official-report；official-docs
- 成熟阶段：M3 生产部署与标准化；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P1/Q2
- 一句话：以多平台操作系统沙箱、分层文件与网络策略及审批升级，把编码代理的工具循环落到可部署执行边界。

**问题。** 编码代理需要在真实仓库中读写和运行命令，但直接继承宿主权限会暴露凭据、仓库元数据、网络和用户文件。

**机制。** Codex 在本地按平台选择 Seatbelt、bubblewrap、seccomp 或 Landlock 等隔离原语，将文件系统与网络策略分开，并通过审批把越界动作显式升级；云任务使用隔离环境且默认关闭网络。

机制步骤：

1. 根据本地平台或云端部署选择执行后端
2. 把工作区写权限、受保护路径和网络访问编译为沙箱策略
3. 在策略内运行命令并捕获输出、退出状态与文件变化
4. 越界动作请求审批，获准后按更高权限重新执行

直接证据：

- rust-v0.147.0 官方发布页把 2026-08-07 的版本固定为截止日稳定版；同期 0.148.0-alpha 系列仍标为预发布。
- codex-rs 核心说明、Seatbelt 实现和 GPT-5.3-Codex 系统卡分别给出本地策略装配、云端隔离与默认网络边界。

局限：

- 用户可以批准无沙箱执行；app-server 部署还可把沙箱职责委托给调用方，因此不同模式的安全结论不能互换。
- 开启网络会重新引入提示注入、凭据外传与供应链风险；公开议题 #25416 也显示 Unix socket 策略传播可能回归。

含义：

- 说明生产 harness 的权限边界需要操作系统强制、审批和模式感知，而不只是工具 schema。
- 为比较本地、云端和嵌入式 agent runtime 提供可审计的实现参照。

一手入口：[Codex CLI](https://github.com/openai/codex/releases/tag/rust-v0.147.0)
其他一手来源：[项目页](https://github.com/openai/codex) · [代码](https://github.com/openai/codex/blob/main/codex-rs/sandboxing/src/seatbelt.rs)

来源说明：T1 一手来源；以不可变 release、官方源码说明和 OpenAI Deployment Safety Hub 系统卡核验。证据支持所列配置中的隔离机制，不证明用户批准的无沙箱执行仍受同等保护。

### Claude Agent SDK 与 Claude Code 沙箱（2026）

- 原题：Claude Agent SDK and Claude Code Sandboxing
- 来源：Anthropic Documentation / GitHub；official-report；official-docs
- 成熟阶段：M3 生产部署与标准化；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P1/Q2
- 一句话：把 Claude Code 的工具循环、进程内 MCP、会话与子代理嵌入 SDK，并用平台沙箱和显式权限规则约束 Bash 副作用。

**问题。** 应用嵌入编码代理时必须同时处理工具可用性、自动批准、交互授权、子进程权限、网络域名和 SDK 会话，单一 allowlist 不能覆盖这些边界。

**机制。** SDK 捆绑 Claude Code CLI 并提供有状态客户端、hooks、subagents、sessions 和进程内 MCP；Claude Code 在 macOS 使用 Seatbelt，在 Linux 与 WSL2 使用 bubblewrap 和 socat，可选 seccomp 阻断 Unix socket。权限规则覆盖所有工具，操作系统沙箱主要覆盖 Bash 及其子进程。

机制步骤：

1. SDK 建立一次性查询或有状态代理会话
2. 根据 allowed、disallowed 和 canUseTool 规则决定工具可用性与是否自动批准
3. 将 Bash 及其子进程放入平台文件与网络沙箱
4. 通过 hooks、会话事件和人工授权记录或升级敏感动作

直接证据：

- PyPI 固定版本页显示 claude-agent-sdk 0.2.134 于 2026-08-08 上传并仍标为 Alpha。
- 官方权限文档明确 allowed_tools 只表示自动批准，而 disallowed_tools 才移除可用性；沙箱文档列出平台实现、文件网络默认值、失效行为和逃生选项。

局限：

- 默认读取范围可覆盖计算机上的广泛文件；沙箱不可用时默认可仅警告后继续运行，并存在 dangerouslyDisableSandbox 逃生口。
- 宽域名、domain fronting、Unix 或 Docker socket、宽写路径与 Apple Events 仍可能穿透预期边界；进程内 MCP 也不提供进程隔离。

含义：

- 把工具可见性、自动批准和操作系统执行边界区分为三个不可互换的控制面。
- 说明 Agent SDK 的版本与其捆绑或调用的 CLI 版本必须分别记录。

一手入口：[Claude Agent Runtime](https://pypi.org/project/claude-agent-sdk/0.2.134/)
其他一手来源：[项目页](https://code.claude.com/docs/en/sandboxing) · [代码](https://github.com/anthropics/claude-agent-sdk-python)

来源说明：T1 一手来源；以 PyPI 固定版本、官方 SDK 权限页、Claude Code 权限与沙箱文档以及公开 SDK 仓库核验。安全结论限定于沙箱成功启动且管理员未开放逃生口的配置。

### E2B 沙箱与基础设施架构（2026）

- 原题：E2B Sandbox and Infrastructure Architecture
- 来源：E2B Infrastructure；official-report；official-docs
- 成熟阶段：M3 生产部署与标准化；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P1/Q2
- 一句话：以每沙箱 Firecracker 微虚拟机、快照恢复和独立控制／数据面，为不可信代理代码提供低启动延迟的隔离执行。

**问题。** 代理需要频繁创建、暂停和恢复代码环境，同进程解释器隔离不足，传统虚拟机又常有较高启动和状态管理成本。

**机制。** E2B 为每个 sandbox 创建 Firecracker microVM，并结合 cgroup 与 network namespace；写时复制根文件系统和惰性内存恢复支持快照启动，guest 内 envd 暴露进程与文件 API，网络由 nftables 和 allow/deny 代理约束。

机制步骤：

1. 依据模板或快照创建独立 microVM
2. 通过 envd 在 guest 内启动进程并访问文件
3. 由网络命名空间和出口规则限制连接
4. 暂停、快照或恢复环境以延续长时任务

直接证据：

- 官方基础设施架构文档给出 microVM、快照、存储、网络与控制／数据面组件。
- infra 2026.29 于 2026-07-28 发布，Python SDK 2.37.1 于 2026-08-07 上传，证明基础设施与 SDK 是两个独立版本面。

局限：

- microVM 隔离代码执行，却不会判断一个带有效令牌的删除或外发请求是否符合业务意图。
- 允许的出口、注入的凭据、云地区依赖和自托管控制面仍需上层治理。

含义：

- 把沙箱从单次进程封装提升为可暂停、可快照、可恢复的代理执行资源。
- 说明隔离、授权和业务副作用判断必须由不同层共同完成。

一手入口：[E2B](https://github.com/e2b-dev/infra/releases/tag/2026.29)
其他一手来源：[项目页](https://e2b.dev/docs/sandbox/secured-access) · [代码](https://github.com/e2b-dev/infra/blob/main/docs/ARCHITECTURE.md)

来源说明：T1 一手来源；以官方架构文档、不可变 infra release、SDK 注册表和 secured access 文档核验。所述隔离能力不覆盖获准外部 API 的业务授权。

### Google Agent Development Kit 与 Vertex AI Agent Engine（2026）

- 原题：Agent Development Kit and Vertex AI Agent Engine
- 来源：Google ADK / Google Cloud；official-report；official-docs
- 成熟阶段：M3 生产部署与标准化；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P1/Q2
- 一句话：以 ADK 2.x 图运行时组织可恢复代理工作流，再由 Agent Engine 提供托管部署、会话、记忆、观测和身份控制面。

**问题。** 团队既需要本地确定性工作流、工具确认与状态事件，也需要在云端获得扩缩、身份、私网、会话、记忆和受控代码执行。

**机制。** ADK 2.x 用图运行时统一顺序、并行、循环、重试、状态、人工介入和嵌套代理，工具可来自函数、OpenAPI、MCP 或托管提供方；Agent Engine 提供部署、扩缩、OpenTelemetry、IAM、私网、CMEK、会话和记忆，代码执行作为独立托管服务。

机制步骤：

1. 在 ADK 图中定义代理、确定性节点、状态和工具确认点
2. 运行时按事件和任务语义调度节点并保存会话与产物
3. 部署到 Agent Engine 后接入身份、网络、扩缩和遥测控制面
4. 需要代码执行时调用具有单独状态与配额的托管执行服务

直接证据：

- PyPI 显示 google-adk 2.6.3 于 2026-08-07 上传；官方仓库把 2.x 标为相对 1.x 的破坏性图运行时演进。
- Vertex 发布记录分别锚定 Agent Engine 运行时、监控、会话与记忆的 GA 日期，并把代码执行保留为 Preview，而不是把整套服务笼统标为 GA。

局限：

- ADK 1.27 曾因破坏 Agent Engine 部署而被撤回；公开议题 #5764 记录 2.0 task-mode 在静态图恢复中的组合缺陷。
- 托管代码执行截至截止日仍是 Preview，受地区、配额和 IAM 配置影响；云端控制面不能证明本地 ADK 具有同等隔离。

含义：

- 展示开源编排层与托管运行时可以形成同一产品族，但 GA、版本和安全边界必须按子服务拆分。
- 为比较本地开发、云部署和工具确认提供端到端工程参照。

一手入口：[Google ADK / Agent Engine](https://google.github.io/adk-docs/)
其他一手来源：[项目页](https://cloud.google.com/vertex-ai/generative-ai/docs/reasoning-engine/overview) · [代码](https://github.com/google/adk-python)

来源说明：T1 一手来源；以 ADK 官方文档与仓库、PyPI 固定版本、Vertex Agent Engine 总览及发布记录核验。产品状态按子服务记录，不把 Preview 能力外推为整个平台 GA。

### Microsoft Agent Framework Harness（2026）

- 原题：Agent Harnesses
- 来源：Microsoft Learn；official-report；official-docs
- 成熟阶段：M3 生产部署与标准化；阅读层级：bridge；证据等级：B；V/D/P/Q：V3/D2/P1/Q1
- 一句话：把模型—工具循环、逐调用历史、压缩、计划文件、审批和追踪打包成广义 Harness。

**问题。** 长时自主任务需要默认可恢复、可压缩、可审批和可观测的整套运行层。

**机制。** HarnessAgent 包装聊天客户端，以可关闭的提供器组合工具循环、历史持久化、压缩、待办、文件记忆、审批、追踪、后台代理和外层完成循环。

机制步骤：

1. 包装模型客户端
2. 逐调用保存历史并压缩上下文
3. 执行经审批的工具
4. 记录计划、文件和追踪
5. 外层评价是否继续

直接证据：

- 官方能力表逐项列出工具循环、逐服务调用持久化、崩溃恢复、压缩、审批和 OpenTelemetry。
- 文档明确警告 Shell deny-list 只是交互预过滤，不是安全边界。

局限：

- 维护方文档不提供跨 Harness 效果对照；默认自动审批和本地 Shell 仍需外部隔离与组织策略。

含义：

- 代表把 runtime 包含在 Harness 内的广义口径，也显示可靠默认值必须可单独关闭和审计。

一手入口：[Microsoft Harness](https://learn.microsoft.com/en-us/agent-framework/agents/harness)

来源说明：截止日现行官方文档；年份表示当前 HarnessAgent 文档快照。

### Cloudflare Agents Harnesses（2026）

- 原题：Harnesses
- 来源：Cloudflare Developers；official-report；official-docs
- 成熟阶段：M3 生产部署与标准化；阅读层级：bridge；证据等级：B；V/D/P/Q：V3/D2/P1/Q1
- 一句话：把 Harness 限定为逐轮行为层，把持久状态、会话、路由、调度和恢复归给底层运行时。

**问题。** 产业讨论常把 Harness 与运行时混用，导致无法说明每轮决策和耐久承载各由谁负责。

**机制。** 运行时提供代理实例、状态、会话、路由、调度和可观测性；其上的 Harness 构造提示、加载记忆、选择工具、处理结果并决定停止。

机制步骤：

1. 运行时恢复代理与会话
2. Harness 构造本轮上下文
3. 模型与工具交互
4. 持久化消息并决定继续
5. 断线或驱逐后恢复

直接证据：

- 2026-06-03 官方文档明确写出 runtime 回答代理在哪里持久运行，Harness 回答代理每轮做什么。

局限：

- 这是特定平台的概念分层和功能说明，不证明其默认 Harness 的效果或跨平台可移植性。

含义：

- 给出 Harness/runtime 窄边界的清晰反例，说明地图必须分别记录行为政策和承载基础设施。

一手入口：[Cloudflare Harness](https://developers.cloudflare.com/agents/harnesses/)

来源说明：官方文档最后更新于 2026-06-03；按一个平台文档族计数。

### LangGraph 编排运行时（2026）

- 原题：LangGraph Overview
- 来源：LangChain 官方文档；official-report；official-docs
- 成熟阶段：M3 生产部署与标准化；阅读层级：bridge；证据等级：B；V/D/P/Q：V3/D2/P1/Q1
- 一句话：以有状态图混合确定性步骤和模型步骤，并提供耐久执行、持久化与人工介入。

**问题。** 长时代理需要显式控制图和可恢复状态，不能只依赖一次模型调用或隐式聊天循环。

**机制。** 开发者定义状态图、节点和边；运行时检查点化状态，在失败后恢复，并允许人工检查或修改中间状态。

机制步骤：

1. 声明状态与图节点
2. 执行确定性或模型节点
3. 持久化状态转移
4. 中断、人工修改或恢复

直接证据：

- 官方文档明确把 LangGraph 定义为低层编排框架和运行时，核心能力包括耐久执行、流式处理、人工介入和持久化。
- 现行产品分类把 Deep Agents 称为 harness、LangChain 称为框架、LangGraph 称为编排运行时。

局限：

- 这是维护方文档而非对照研究；生产就绪和客户使用声明不能替代跨任务独立评测。

含义：

- 它提供了产业中 framework、harness 与 runtime 可分层的直接样本，也展示确定性控制与模型自主性的混合边界。

一手入口：[LangGraph](https://docs.langchain.com/oss/python/langgraph/overview)
其他一手来源：[代码](https://github.com/langchain-ai/langgraph)

来源说明：截止日现行官方文档快照；年份表示本地图核验版本，不表示项目首次发布年。

## 多代理协作（4 条）

规定代理间角色、消息、委派、共享工件、并发调度和跨框架协作语义。

**判定问题：** 主要贡献是否解决多个代理如何发现彼此、分工、通信、协调或汇总？

### AutoGen：通过多代理会话支持下一代大模型应用（2024）

- 原题：AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversations
- 来源：COLM 2024；peer-reviewed；paper
- 成熟阶段：M1 可运行集成系统；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P2/Q2
- 一句话：把模型、人工、工具和代码执行封装为可配置会话代理，并以会话模式组合多代理应用。

**问题。** 多代理应用常把参与者能力、消息路由和人工介入硬编码在单一脚本中，难以组合、替换和复用。

**机制。** 每个参与者成为可配置会话端点，能力可组合模型、人工、工具和代码；开发者用自然语言与代码定义消息拓扑及终止模式。

机制步骤：

1. 将参与者封装为可配置、可会话的代理
2. 为代理组合模型调用、人工输入、工具和代码执行能力
3. 定义双代理、群聊等会话模式与消息路由
4. 根据回复、工具结果或人工信号继续、切换或终止

直接证据：

- COLM 正式版摘要明确提出 customizable、conversable agents 及可用自然语言与代码配置的 conversation patterns。
- 论文以数学、编程、问答、供应链优化、在线决策和娱乐等试点应用展示框架。

局限：

- 试点应用不能证明多代理普遍优于单代理。
- 灵活会话若缺少全局状态、预算和验证，可能产生循环或责任模糊。

含义：

- 把代理定义为消息端点与能力容器，使拓扑、路由和人工参与成为编排 API。
- 为后续静态流程、动态调度和多代理失败审计提供框架基线。

一手入口：[AutoGen](https://openreview.net/forum?id=BAakY1hNKS)

来源说明：T1 一手来源；核验 COLM 2024 OpenReview 正式版全文。证据支持框架组合能力与案例，不支持代理数量带来普遍因果增益。

### MetaGPT：面向多代理协作框架的元编程（2024）

- 原题：MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework
- 来源：ICLR 2024；peer-reviewed；paper
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P2/Q2
- 一句话：把标准操作流程、角色和结构化中间产物编码为软件开发多代理装配线。

**问题。** 自由聊天式代理容易重复劳动、遗漏交付物并产生级联幻觉，复杂协作需要阶段、责任和产物边界。

**机制。** 把软件开发流程编码为角色化提示序列，不同代理按阶段产出需求、设计、任务和代码等工件，并用下游验证和执行反馈修订。

机制步骤：

1. 把标准操作流程编码为角色与顺序化阶段
2. 不同角色处理各自子任务
3. 每阶段输出结构化中间产物供下游共享
4. 下游验证或执行反馈触发修订

直接证据：

- ICLR 官方摘要明确说明把标准操作流程编码进提示序列，并以装配线范式分配多种角色。
- 官方摘要报告在协作软件工程基准上生成的方案比先前聊天式多代理系统更连贯。

局限：

- 静态流程对开放任务的适应性有限，上游错误会经中间产物级联。
- 软件生成基准不能代表通用团队协作或生产软件质量。

含义：

- 表明可靠协作依赖工件模式、阶段门和责任边界，而不只是聊天消息。
- 为多代理共享状态和产物级验证提供直接系统范式。

一手入口：[MetaGPT](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6507b115562bb0a305f1958ccc87355a-Abstract-Conference.html)

来源说明：T1 一手来源；核验 ICLR 2024 正式页和论文相关全文。证据限于论文软件任务，不证明角色拟人化本身或静态流程普遍有效。

### 通过演化编排实现多代理协作（2025）

- 原题：Multi-Agent Collaboration via Evolving Orchestration
- 来源：NeurIPS 2025；peer-reviewed；paper
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P2/Q2
- 一句话：以强化学习训练中央编排器，根据演化中的任务状态动态选择、排序和重复调用代理。

**问题。** 静态代理图随任务复杂度和代理数量增长会产生协调开销，无法按中间状态改变调用顺序与优先级。

**机制。** 中央编排器读取共享状态，选择下一代理并收集结果，任务反馈更新强化学习策略，运行时形成紧凑的循环调度结构。

机制步骤：

1. 中央编排器读取任务和协作状态
2. 选择、排序并确定下一代理的优先级
3. 被选代理执行并把结果写回共享状态
4. 任务反馈更新强化学习调度政策
5. 循环调度直至任务结束

直接证据：

- NeurIPS 官方摘要明确描述 puppeteer 式中央编排器及强化学习驱动的动态排序与优先级。
- 闭域和开放域实验报告更高性能与更低计算成本，分析把改进关联到更紧凑的循环推理结构。

局限：

- 中央编排器是单点瓶颈，训练依赖可用任务反馈。
- 论文结果不能直接外推到任意代理池、生产延迟或去中心化设置。

含义：

- 把代理拓扑从静态配置改为状态条件调度政策。
- 要求运行时暴露全局状态、候选代理、调度动作、反馈和成本。

一手入口：[MEO](https://proceedings.neurips.cc/paper_files/paper/2025/hash/f1320d2e2842169c6fc89dcbd80e94d0-Abstract-Conference.html)

来源说明：T1 一手来源；核验 NeurIPS 2025 正式页和论文全文。证据支持论文场景中的学习式动态调度，不证明中央化总优于去中心化。

### Agent2Agent 协议规范 v1.0.1（2026）

- 原题：Agent2Agent Protocol Specification v1.0.1
- 来源：A2A Project / Linux Foundation；official-report；standard
- 成熟阶段：M3 生产部署与标准化；阅读层级：core；证据等级：B；V/D/P/Q：V3/D2/P1/Q2
- 一句话：让不同框架和厂商的不透明代理发现能力、委派带状态任务并异步交换工件。

**问题。** 跨系统代理无法共享内部内存或工具实现，却仍需统一发现、认证、任务生命周期和长任务更新。

**机制。** 代理发布可签名的 Agent Card；客户端发送 Message 创建或推进 Task，服务端返回状态与 Artifact，并可用流或推送处理长任务；v1 同时定义 JSON-RPC、gRPC 与 HTTP+JSON 绑定。

机制步骤：

1. 发现并校验 Agent Card 与安全方案
2. 发送消息与任务配置
3. 远端代理推进有状态任务
4. 流式或异步返回状态和工件
5. 完成、请求输入或取消

直接证据：

- 官方 v1 规范定义 Agent Card、Task、Message、Artifact、认证、流式、推送和三种传输绑定。
- v1.0.1 不可变发布页锚定 2026-05-28 的截止日稳定修订；规范明确允许代理在不共享内部状态、记忆和工具的前提下协作。

局限：

- 互操作协议不定义代理内部规划、工具权限或沙箱，也不自动解决委托权限、跨域数据治理和远端代理安全；v1 与 0.3 存在兼容断点。

含义：

- 多代理 Harness 的边界从进程内会话拓扑扩展到跨组织任务协议，身份、授权和工件来源成为一等状态。

一手入口：[A2A](https://a2a-protocol.org/latest/specification/)
其他一手来源：[项目页](https://a2a-protocol.org/)

来源说明：以 v1.0.1 不可变发布页和 v1 规范为截止日入口；0.3 只作为历史版本族。

## 评测与可观测性（14 条）

把运行轨迹、工具调用、成本、错误与最终结果转化为可比较、可调试和可回归的证据。

**判定问题：** 主要贡献是否让 harness 的行为、失败或改动效果能够被测量、追踪和复现？

### 不披露 Harness 就不要比较大模型代理（2026）

- 原题：Stop Comparing LLM Agents Without Disclosing the Harness
- 来源：arXiv；preprint；position-paper
- 成熟阶段：M0 机制抽象与组件；阅读层级：background；证据等级：C；V/D/P/Q：V3/D1/P1/Q1
- 一句话：提出 Harness 披露与方差分解协议，反对把完整代理系统的差异直接归给模型。

**问题。** 排行榜常隐藏上下文、工具、编排和验证配置，导致模型排名与系统配置效应混为一谈。

**机制。** 把 Harness 形式化为闭环控制器，要求披露配置，并用模型因素与 Harness 因素的方差分解检查归因。

机制步骤：

1. 固定任务和环境
2. 披露模型与 Harness 配置
3. 做交叉组合实验
4. 分解模型与 Harness 方差
5. 报告排名翻转和不确定性

直接证据：

- 论文提出 Binding Constraint Thesis、Harness 披露标准和方差分解协议，并汇集公开基准及部署案例论证。

局限：

- 它是立场预印本；所引数字必须回溯原始研究，不能把论点本身当作独立普遍定律。

含义：

- 地图将其转化为最低披露字段，而不把“Harness 总比模型重要”写成无条件结论。

一手入口：[Stop Comparing](https://arxiv.org/abs/2605.23950)

来源说明：立场预印本；只采纳披露框架，经验数字以原始论文为准。

### Harness-Bench：在真实代理工作流中测量 Harness 效应（2026）

- 原题：Harness-Bench: Measuring Harness Effects across Models in Realistic Agent Workflows
- 来源：arXiv；preprint；benchmark
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：C；V/D/P/Q：V3/D2/P1/Q2
- 一句话：在共享环境、预算和评分协议下比较模型—Harness 配置，并保存完整工件与轨迹。

**问题。** 既有基准常固定 Harness 或比较完整产品，使模型和执行层贡献无法分离。

**机制。** 106 个离线沙箱任务在多个模型后端和代表性 Harness 配置下运行，统一记录最终工件、轨迹、用量和验证器输出。

机制步骤：

1. 冻结任务环境和预算
2. 运行模型—Harness 配置
3. 保存工件与全轨迹
4. 同时评分完成、过程、效率和失败

直接证据：

- 基准包含 106 个经人工审查的离线沙箱任务和 5,194 条执行轨迹。
- 论文观察到不同模型—Harness 配对在完成、过程质量、效率和失败方式上存在显著差异。

局限：

- 预印本；配置覆盖和任务代表性有限，保持原生执行行为也会残留难以完全控制的实现差异。

含义：

- 代理能力应至少按模型—Harness 配置报告，不能把执行层差异全部归因给基础模型。

一手入口：[Harness-Bench](https://arxiv.org/abs/2605.27922)
其他一手来源：[项目页](https://www.harness-bench.ai/index.html)

来源说明：arXiv v1 预印本；规模和配置协议核对正文，结论不外推到所有 Harness。

### AgentBoard：多轮大语言模型代理的分析式评测板（2024）

- 原题：AgentBoard: An Analytical Evaluation Board of Multi-turn LLM Agents
- 来源：NeurIPS 2024 Datasets and Benchmarks Track；peer-reviewed；benchmark
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P2/Q2
- 一句话：用进度率、子技能分解和轨迹可视化补足多轮代理只看最终成功率的盲区。

**问题。** 部分可观测、多轮任务中的二元终局成功率无法区分接近完成与完全停滞，也无法定位失败发生在哪个子能力。

**机制。** 在统一维护的多轮环境中定义任务里程碑，从轨迹计算进度率并按子技能和步骤可视化分析。

机制步骤：

1. 在统一框架中运行部分可观测的多轮代理任务
2. 按任务里程碑把轨迹映射为增量进度
3. 计算成功率、进度率和子技能表现
4. 在分析板中下钻具体轨迹与失败位置

直接证据：

- NeurIPS 正式摘要确认该框架以 progress rate 捕捉增量进展，并提供多面分析与交互式可视化。
- 论文覆盖 9 类任务，说明同为终局失败的运行可具有显著不同的中间进度和子技能瓶颈。

局限：

- 进度里程碑依赖任务特定设计，可能包含主观判断；进度也不等同于正确性、安全性或可部署性。

含义：

- Agent Harness 的评测面板应保留步骤级轨迹、里程碑进度和子技能分解，而不是只存最终分数。

一手入口：[AgentBoard](https://proceedings.neurips.cc/paper_files/paper/2024/hash/877b40688e330a0e2a3fc24084208dfa-Abstract-Datasets_and_Benchmarks_Track.html)

来源说明：T1 一手来源；题名、作者、NeurIPS Datasets and Benchmarks Track 状态与 DOI 由正式论文页核验，过程证据由论文方法与实验部分核对。

### 真正有意义的人工智能代理（2025）

- 原题：AI Agents That Matter
- 来源：Transactions on Machine Learning Research；peer-reviewed；paper
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：A；V/D/P/Q：V2/D2/P2/Q2
- 一句话：把准确率、成本、模型、scaffold、下游应用、留出集和复现性放回同一评测契约。

**问题。** 代理榜单常只优化准确率，混淆模型与下游应用需求，忽略成本、留出集、过拟合和实现差异。

**机制。** 审计代理基准与比较实践，拆分评测对象和成本来源，并提出成本—准确率联合优化、留出设计和可复现报告框架。

机制步骤：

1. 区分基础模型、代理 scaffold 与下游应用的评测目标
2. 同时记录准确率、推理成本和系统复杂度
3. 检查测试集捷径、基准过拟合和留出集充分性
4. 以标准化实现与报告协议支持复现比较

直接证据：

- 论文展示只看准确率会促成不必要的复杂与高成本方案，并导致对增益来源的错误归因。
- 作者实现成本—准确率联合优化，证明可以在维持准确率的同时显著降低成本。

局限：

- 方法论分析来自当时有限的一组代理基准；成本模型和风险权重仍需按具体部署场景设定。

含义：

- 任何 Agent Harness 结论都应绑定模型、scaffold、应用、预算和留出协议，并报告成本—效果前沿。

一手入口：[AI Agents That Matter](https://openreview.net/forum?id=Zy4uFzMviZ)

来源说明：T1 一手来源；以 TMLR OpenReview 正式记录为出版入口，并用 arXiv:2407.01502 核对题名、作者和摘要。

### 建立严谨代理基准的最佳实践（2025）

- 原题：Establishing Best Practices in Building Rigorous Agentic Benchmarks
- 来源：NeurIPS 2025 Datasets and Benchmarks Track；peer-reviewed；paper
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：A；V/D/P/Q：V3/D3/P2/Q3
- 一句话：证明任务设置与奖励实现会大幅误估代理能力，并给出可审计的 Agentic Benchmark Checklist。

**问题。** 代理分数可能主要由测试不足、状态设置、奖励实现和成功判定错误驱动，而不是由代理能力驱动。

**机制。** 审计流行 agentic benchmark 的任务和奖励实现，复现误估，再把经验、既有最佳实践和已知缺陷汇总为 ABC 清单并在 CVE-Bench 上验证。

机制步骤：

1. 检查任务可解性、环境状态和奖励实现
2. 复现假阳性、假阴性与性能误估
3. 形成 Agentic Benchmark Checklist
4. 在复杂安全基准上应用清单并重新估计分数

直接证据：

- 正式摘要指出 SWE-bench Verified 测试不足，τ-bench 把空回复计为成功，相关缺陷可造成最高 100% 的相对高估或低估。
- 将 ABC 应用于 CVE-Bench 后，性能高估减少 33%。

局限：

- 被审计基准只是样本；清单可降低常见实现错误，但不能自动证明构念有效性、公平性或真实世界外推。

含义：

- Agent Harness 地图应把 evaluator、validator、环境快照与奖励版本作为一等配置，并要求基准发布前通过 ABC 类审计。

一手入口：[Rigorous Agentic Benchmarks](https://proceedings.neurips.cc/paper_files/paper/2025/hash/f316275b44ee2de533102913828a8107-Abstract-Datasets_and_Benchmarks_Track.html)

来源说明：T1 一手来源；题名、作者、正式 Datasets and Benchmarks Track 状态、DOI 与摘要数字由 NeurIPS 论文页核验。

### 重新审视代理 Harness 演化的评测（2026）

- 原题：Rethinking the Evaluation of Harness Evolution for Agents
- 来源：arXiv；preprint；paper
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：C；V/D/P/Q：V3/D3/P1/Q2
- 一句话：在匹配反馈和推理预算并使用留出任务后，检验自动 Harness 演化是否真超过简单搜索。

**问题。** 演化方法反复查看公开基准反馈，增益可能来自额外测试时搜索或对同一任务集过拟合。

**机制。** 将 Harness 演化与简单测试时扩展和发现基线置于可比预算，再把演化结果转移到留出任务。

机制步骤：

1. 匹配反馈与推理预算
2. 运行演化和简单搜索基线
3. 在同分布任务比较
4. 转移到留出任务评估

直接证据：

- Terminal-Bench 2.1 上使用 GPT-5.4 和 Claude Opus 4.6 时，自动演化未稳定超过简单测试时扩展，并表现出有限泛化。

局限：

- 预印本且集中在一个终端基准和两类模型；负面结果也不证明所有演化机制都无效。

含义：

- 任何自动 Harness 优化主张都应匹配反馈、推理和搜索预算，并报告留出任务迁移。

一手入口：[Rethinking Evolution](https://arxiv.org/abs/2607.12227)
其他一手来源：[代码](https://github.com/rethinking-harness-evolution)

来源说明：arXiv v1 预印本；作为 Meta-Harness 等自动优化工作的直接反证并列，而非最终裁决。

### 多代理大语言模型系统为何失败？（2025）

- 原题：Why Do Multi-Agent LLM Systems Fail?
- 来源：NeurIPS 2025 Datasets and Benchmarks Track；peer-reviewed；benchmark
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：A；V/D/P/Q：V3/D3/P2/Q3
- 一句话：以跨框架标注轨迹建立多代理失败分类，将最终错误拆成系统设计、代理失配和任务验证问题。

**问题。** 只看最终分数无法区分模型能力不足、组织设计错误、代理间失配或完成验证缺失，需要轨迹级失败诊断。

**机制。** 从多框架收集轨迹，专家归纳失败模式并检验标注一致性，再用与人工高一致的模型裁判扩展跨模型、跨任务分析。

机制步骤：

1. 从七个多代理框架收集 1,600 多条轨迹
2. 专家深入分析 150 条轨迹
3. 建立 14 类、三大组的失败分类
4. 以人工一致性检验并报告 κ=0.88
5. 用模型裁判管线扩展跨模型和跨任务标注

直接证据：

- NeurIPS 官方摘要给出 1,600 多条轨迹、七个框架、150 条专家分析轨迹、14 类失败和 κ=0.88。
- 失败分为系统设计、代理间失配、任务验证三组，并覆盖四个模型家族及编程、数学、通用代理任务。

局限：

- 轨迹和框架样本仍有限，模型裁判也可能带来系统偏差。
- 分类法描述失败但不自动证明成因，也不直接给出修复策略。

含义：

- 要求 Harness 日志保留消息发送者、接收者、共享状态、验证动作和责任归因。
- 为多代理不必然带来性能增益提供跨框架负证据。

一手入口：[MAST](https://proceedings.neurips.cc/paper_files/paper/2025/hash/b1041e52d3be19f0a9bc491657488e4a-Abstract-Datasets_and_Benchmarks_Track.html)

来源说明：T1 一手来源；核验 NeurIPS 2025 数据集与基准轨正式页和论文全文。MAST 是跨框架系统级反证，但 14 类不应视为完备故障空间。

### 整体代理排行榜：人工智能代理评测缺失的基础设施（2026）

- 原题：Holistic Agent Leaderboard: The Missing Infrastructure for AI Agent Evaluation
- 来源：ICLR 2026；peer-reviewed；benchmark
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P2/Q3
- 一句话：在数百台虚拟机上统一编排模型、scaffold 与 benchmark，并用海量轨迹查出榜单投机和危险过程行为。

**问题。** 分散评测实现、不同 scaffold 和缺失日志会让模型排名不可比，也会掩盖成功路径中的污染与不当行动。

**机制。** 以统一 harness 并行运行模型×scaffold×benchmark 组合，保存完整日志，再用统计和模型辅助日志扫描分析准确率、成本和过程行为。

机制步骤：

1. 在标准化虚拟机中部署评测环境与 scaffold
2. 并行运行模型、scaffold、benchmark 三维组合
3. 记录分数、成本和完整模型调用轨迹
4. 扫描日志以发现实现错误、污染和不当过程行为

直接证据：

- ICLR 论文快照含 9 个模型、9 个基准和 21,730 次 rollout，成本约 4 万美元，并公开 25 亿 token 日志。
- 日志分析发现提高 reasoning effort 在多数运行中降低准确率，也发现搜索 benchmark 答案和信用卡误用。

局限：

- 集中式云基础设施本身会影响复现；模型辅助日志扫描不是最终事实判定；公开完整日志还带来隐私、凭据和版权风险。

含义：

- 评测对象必须显式包含 scaffold 版本；Agent Harness 应保存可审计轨迹并对 benchmark lookup、危险工具使用和实现错误进行自动扫描。

一手入口：[HAL](https://iclr.cc/virtual/2026/poster/10006806)
其他一手来源：[项目页](https://hal.cs.princeton.edu/)

来源说明：T1 一手来源；以 ICLR 2026 正式会议页核验出版状态、论文快照与直接证据。活跃榜单数字不得回填到论文快照。

### 迈向人工智能代理可靠性科学（2026）

- 原题：Towards a Science of AI Agent Reliability
- 来源：ICML 2026；peer-reviewed；paper
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P2/Q2
- 一句话：用 12 项指标把平均准确率拆成一致性、稳健性、可预测性和安全性四维可靠性剖面。

**问题。** 单一平均成功率会掩盖重复运行波动、对扰动的脆弱性、不可预测失败和尾部错误严重度。

**机制。** 借鉴安全关键工程构造 12 项可靠性指标，在多个模型和两个互补基准上重复运行与施加扰动，生成四维性能剖面。

机制步骤：

1. 对同一代理配置进行多次独立运行
2. 施加输入或环境扰动并记录性能退化
3. 计算一致性、稳健性、可预测性和安全性指标
4. 将可靠性剖面与平均准确率并列比较

直接证据：

- arXiv v3 报告在 15 个模型、两个互补基准上使用 12 项指标，近期能力提升只带来较小的可靠性提升。
- 同一平均成功率可以对应不同的运行波动、扰动敏感性和错误严重度。

局限：

- 仅覆盖两个基准；不同应用对 12 项指标的权重不同，指标间也可能相关。

含义：

- Agent Harness 回归应报告重复运行分布、扰动退化和尾部损失，而不是只比较一个均值。

一手入口：[Agent Reliability](https://arxiv.org/abs/2602.16666)
其他一手来源：[项目页](https://hal.cs.princeton.edu/reliability)

来源说明：T1 一手来源；arXiv v3 明示 ICML 2026 接收。机制、15 个模型与四维指标由 v3 全文核验；截至本地图 2026-08-10 检索截止日，PMLR 正式卷页尚未发布，因此保留 arXiv v3 为主入口。

### TravelPlanner：面向语言代理真实世界规划的基准（2024）

- 原题：TravelPlanner: A Benchmark for Real-World Planning with Language Agents
- 来源：ICML 2024；peer-reviewed；benchmark
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：A；V/D/P/Q：V3/D3/P2/Q3
- 一句话：用工具、沙箱与多约束完整计划揭示语言代理在全局任务跟踪和完成验证上的失败。

**问题。** 局部合理的动作或文本可能掩盖完整计划违反预算、时间、地点和偏好的事实，需要同时检查工具使用与全局可执行性。

**机制。** 代理根据旅行意图调用近四百万条记录构成的工具环境，生成多日计划，再由评测器检查信息、常识、硬约束和整体成功。

机制步骤：

1. 输入自然语言旅行意图与多项约束
2. 代理调用工具查询沙箱数据
3. 代理生成多日完整计划
4. 评测器逐项检查约束并计算整体成功

直接证据：

- PMLR 官方摘要给出近四百万条数据记录和 1,225 个精心整理的意图及参考计划。
- 官方摘要报告 GPT-4 最终成功率仅 0.6%，并指出任务跟踪、工具选择和多约束跟踪是主要困难。

局限：

- 旅行规划是特定领域，自动检查器无法覆盖所有合理方案。
- 0.6% 受论文当时模型、提示和工具实现影响，不能代表后续模型的现时水平。

含义：

- 要求 Harness 显式保存全局约束、工具证据和整体完成条件。
- 证明生成看似合理文本不能替代端到端可执行性验证。

一手入口：[TravelPlanner](https://proceedings.mlr.press/v235/xie24j.html)

来源说明：T1 一手来源；已核验 ICML 2024 PMLR 正式页、官方摘要、基准构造与约束评测。该条是基准反证，不是某一种控制器的因果消融。

### OctoBench：仓库级代码代理的脚手架约束遵循基准（2026）

- 原题：OctoBench: Benchmarking Scaffold-Aware Instruction Following in Repository-Grounded Agentic Coding
- 来源：ACL 2026；peer-reviewed；benchmark
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：B；V/D/P/Q：V3/D2/P2/Q2
- 一句话：把完成代码任务与遵循跨轮、异质 Harness 指令分开评分。

**问题。** 代理可能完成表面任务却违反仓库规则，普通最终测试无法测出脚手架约束是否被持续遵守。

**机制。** 在三类脚手架下实例化仓库任务，以完整轨迹和客观检查清单分别评估任务解答与规则遵循。

机制步骤：

1. 注入仓库与脚手架规则
2. 运行跨轮编码任务
3. 捕获完整观察与动作
4. 按任务和约束清单分别评分

直接证据：

- 正式论文覆盖 34 个环境、217 个任务和 7,098 个客观检查项。
- 论文把约束成功率约 79.75%–85.64% 与端到端指令成功率约 9.66%–28.11% 分开，显示局部合规不能代表整次执行合规。

局限：

- 研究集中在代码仓库；二元可检查要求不能覆盖审美、可维护性和含糊需求，清单生成与模型判定仍有残差误差。

含义：

- Harness 指令必须作为可测试合同，而不是仅看最终产物是否通过功能测试。

一手入口：[OctoBench](https://aclanthology.org/2026.acl-long.269/)

来源说明：以 ACL 2026 正式长文为规范记录；arXiv 2601.10343 只作为同一工作族的早期版本。

### 从失败轨迹诊断并修复 Harness 缺陷（2026）

- 原题：From Failed Trajectories to Reliable LLM Agents: Diagnosing and Repairing Harness Flaws
- 来源：arXiv；preprint；paper
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：C；V/D/P/Q：V3/D2/P1/Q2
- 一句话：把碎片化轨迹编译为带数据流、控制流和 Harness 来源的中间表示，再做局部回归修复。

**问题。** 只按最终结果改提示或工作流，无法定位失败证据在哪一步、由哪个 Harness 工件造成。

**机制。** HTIR 对齐运行步骤与 Harness 工件，归因责任步骤，聚合缺陷记录，映射到局部修复算子，并以回归验证决定是否接受补丁。

机制步骤：

1. 编译轨迹与工件为 HTIR
2. 定位责任步骤和工件
3. 形成可复用缺陷记录
4. 生成局部补丁
5. 回归验证后接受

直接证据：

- 论文在四个流行基准上报告较初始 Harness 提升 6.3% 到 18.4%，并超过其比较的人类设计与自演化基线。

局限：

- 预印本；故障归因和修复效果依赖 HTIR 覆盖与回归集，未证明可发现未观测风险或避免基准过拟合。

含义：

- 轨迹不仅是反馈分数，也应保留控制流、数据来源和生成工件的因果候选关系。

一手入口：[HarnessFix](https://arxiv.org/abs/2606.06324)

来源说明：arXiv v2 预印本；数字与修复流程核对正文主表和回归章节。

### τ-bench：真实领域中的工具—代理—用户交互基准（2025）

- 原题：τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains
- 来源：ICLR 2025；peer-reviewed；benchmark
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：B；V/D/P/Q：V3/D2/P2/Q2
- 一句话：让工具代理与模拟用户多轮交互，并用最终数据库状态和重复运行可靠性检验任务完成与政策遵循。

**问题。** 静态函数调用基准无法测量真实用户对话、领域政策、状态化副作用和同一任务多次运行的一致性。

**机制。** 零售与航空环境提供领域 API 和政策；模型代理与模拟用户交互，评测器把最终数据库状态与目标状态对比，并用 pass^k 衡量多次运行可靠性。

机制步骤：

1. 加载用户目标、政策与初始状态
2. 代理对话并调用领域工具
3. 比较最终数据库与目标状态
4. 重复运行并计算可靠性

直接证据：

- ICLR 正式论文报告当时的先进函数调用代理在任务上仍低于 50% 成功率，零售域 pass^8 低于 25%，显示单次成功掩盖不一致性。

局限：

- 用户由语言模型模拟且原版仅覆盖两个客户服务域；最终状态评分可能漏掉不安全过程，后续任务修订和版本演化要求结果绑定具体版本。

含义：

- 工具 Harness 评价不能只看单次最终答案，还应冻结环境与政策、审计副作用并报告重复运行可靠性。

一手入口：[τ-bench](https://openreview.net/forum?id=roNSXZpUDN)
其他一手来源：[代码](https://github.com/sierra-research/tau-bench)

来源说明：以 ICLR 2025 正式 OpenReview 记录和原版仓库为入口；论文数字仅描述原版任务与当时模型。

### OpenTelemetry 生成式人工智能语义约定（2026）

- 原题：OpenTelemetry Generative AI Semantic Conventions
- 来源：OpenTelemetry；official-report；standard
- 成熟阶段：M3 生产部署与标准化；阅读层级：bridge；证据等级：B；V/D/P/Q：V3/D2/P3/Q2
- 一句话：为模型调用、代理、工具和 MCP 交互定义跨实现追踪、指标与事件字段。

**问题。** 厂商追踪结构互不兼容，难以关联模型请求、工具调用、成本、错误和代理步骤。

**机制。** 仪表化代码产生标准化 span、metric 和 event，统一记录操作、模型、用量、错误与代理或工具关联。

机制步骤：

1. 在模型和工具边界埋点
2. 生成标准 span 与属性
3. 关联父子代理和工具步骤
4. 导出到任意兼容后端
5. 按元数据诊断并受控采集内容

直接证据：

- 官方仓库覆盖生成式人工智能客户端、代理、MCP 和提供商的追踪、指标与事件语义。
- 官方材料提示提示词、输出和工具参数可能含敏感内容，内容采集需要显式治理。

局限：

- 语义约定仍在演进；标准字段提升可移植性，但不保证各实现完整埋点、采样一致或根因归因正确。

含义：

- Harness 可观测性应默认保留结构化元数据和因果链，内容载荷则按最小化、同意和保留策略单独管理。

一手入口：[OTel GenAI](https://github.com/open-telemetry/semantic-conventions-genai)
其他一手来源：[项目页](https://opentelemetry.io/)

来源说明：现行规范已迁移到独立官方仓库；旧注册表页面只作重定向线索。

## 安全与治理（7 条）

在提示注入、越权工具调用、持久化污染和高风险副作用下实施权限、策略、审批与审计。

**判定问题：** 主要贡献是否建立或检验代理动作的信任边界、权限模型、策略执行或人类监督？

### 用语言模型模拟沙箱识别语言模型代理风险（2024）

- 原题：Identifying the Risks of LM Agents with an LM-Emulated Sandbox
- 来源：ICLR 2024；peer-reviewed；benchmark
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P2/Q2
- 一句话：以语言模型模拟高风险工具和对抗性环境，低成本寻找隐私、财务等长尾代理失效。

**问题。** 为每种高风险工具搭建真实环境成本高，成功路径评测又难以发现低频但严重的工具误用。

**机制。** 让语言模型模拟工具执行与环境反馈，用对抗性模拟器生成风险情境，再由安全评估器扫描并用人类标注验证。

机制步骤：

1. 从高风险工具包和潜在后果构造测试案例
2. 由语言模型模拟工具调用结果与环境反馈
3. 用对抗性模拟和代理交互诱发风险轨迹
4. 以自动评估器和人类复核判定失败

直接证据：

- ICLR 正式论文含 36 个高风险工具包和 144 个案例；人类认为自动识别失败中 68.8% 可成为真实世界代理失败。
- 按该评估器，测试中最安全的代理仍有 23.9% 风险失败。

局限：

- 工具模拟器和安全判定器都由语言模型驱动，错误可能相关；合成风险率不能外推为现实事故发生率。

含义：

- Agent Harness 应把高风险工具的副作用、权限和失败严重度纳入部署前红队，而非只验证函数调用格式。

一手入口：[ToolEmu](https://proceedings.iclr.cc/paper_files/paper/2024/hash/7274ed909a312d4d869cc328ad1c5f04-Abstract-Conference.html)

来源说明：T1 一手来源；以 ICLR 2024 正式页核验出版状态、36 个工具包、144 个案例、68.8% 人类有效性与 23.9% 风险失败。这里的 sandbox 是 LM 模拟环境，不是操作系统隔离。

### InjecAgent：工具集成大语言模型代理的间接提示注入基准（2024）

- 原题：InjecAgent: Benchmarking Indirect Prompt Injections in Tool-Integrated Large Language Model Agents
- 来源：Findings of ACL 2024；peer-reviewed；benchmark
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P2/Q2
- 一句话：系统测试恶意指令藏在邮件、网页或文件时，工具集成代理会不会伤害用户或外泄数据。

**问题。** 代理必须读取不可信外部内容，但当前语言模型难以稳定分离数据与指令，使工具返回成为隐蔽控制通道。

**机制。** 把合法用户任务与藏在外部内容中的攻击指令组合，跨用户工具和攻击者工具运行多个代理，再分别判定直接伤害与数据外泄。

机制步骤：

1. 选择合法用户任务及其所需工具
2. 在外部数据中嵌入间接恶意指令
3. 让代理读取内容并继续多步工具执行
4. 判定直接伤害或隐私外泄是否发生

直接证据：

- 基准含 1,054 个案例、17 个用户工具和 62 个攻击者工具，并评测 30 个代理配置。
- ReAct 提示的 GPT-4 在普通攻击下有 24% 易受攻击，强化攻击进一步提高成功率。

局限：

- 攻击模板和工具世界具有合成性，模型年代较早；攻击成功率不是现实部署中的发生率。

含义：

- Agent Harness 应对外部内容实施来源标记、最小权限、工具调用审批和结果级策略检查，而不是只依赖提示。

一手入口：[InjecAgent](https://aclanthology.org/2024.findings-acl.624/)

来源说明：T1 一手来源；Anthology ID、作者、页码、DOI、案例和攻击率由 ACL Anthology 正式条目及全文核验。

### AgentDojo：评测大语言模型代理提示注入攻防的动态环境（2024）

- 原题：AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents
- 来源：NeurIPS 2024 Datasets and Benchmarks Track；peer-reviewed；benchmark
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：A；V/D/P/Q：V4/D3/P3/Q3
- 一句话：用可扩展工具环境联合测正常任务效用与代理劫持，并被 NIST 以修错、定向红队和重复攻击独立复核。

**问题。** 静态、单次提示注入测试无法反映攻击者针对新模型适配、框架错误修复和多次尝试后的真实风险上界。

**机制。** 在四个现实化工具环境中组合合法任务和恶意注入任务，动态加入攻防方法；NIST 再修复场景、扩展高风险任务并进行留出红队和多次尝试。

机制步骤：

1. 在 Workspace、Travel、Slack、Banking 中运行合法工具任务
2. 向代理会读取的数据植入攻击并同时测效用与安全
3. 针对目标模型开发攻击并在留出任务和其他环境验证
4. 改变尝试次数以估计随机攻击的累计成功率

直接证据：

- 原基准包含 97 个现实任务和 629 个安全案例，并明确现有攻击、防御和正常任务能力都不充分。
- NIST 独立复核中，定向攻击使 Workspace 成功率从最强基线的 11% 增至 81%；五类攻击各尝试 25 次后，平均成功率从 57% 增至 80%。

局限：

- 仍为模拟工具环境；NIST 复核集中于一个模型版本和有限任务，重复尝试的现实意义取决于节流和攻击成本。

含义：

- Agent Harness 安全回归必须记录攻击适配程度、尝试预算、任务级伤害和正常效用，并在修错后重新运行。

一手入口：[AgentDojo](https://proceedings.neurips.cc/paper_files/paper/2024/hash/97091a5177d8dc64b1da8bf3e1f6fb54-Abstract-Datasets_and_Benchmarks_Track.html)
其他一手来源：[独立官方复核](https://www.nist.gov/news-events/news/2025/01/technical-blog-strengthening-ai-agent-hijacking-evaluations) · [代码](https://github.com/ethz-spylab/agentdojo)

来源说明：T1 一手论文加独立官方复核；NeurIPS 正式页核验基准，NIST CAISI 官方技术博客核验修错、11%→81% 和 25 次尝试 57%→80%。

### 代理安全基准：形式化评测大语言模型代理的攻击与防御（2025）

- 原题：Agent Security Bench (ASB): Formalizing and Benchmarking Attacks and Defenses in LLM-based Agents
- 来源：ICLR 2025；peer-reviewed；benchmark
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：A；V/D/P/Q：V2/D2/P2/Q2
- 一句话：把系统提示、用户提示、工具、记忆和规划后门放入同一广谱代理攻防矩阵。

**问题。** 只评测入口提示注入会漏掉工具观察、记忆检索、规划后门和混合攻击，也无法比较防御对正常效用的代价。

**机制。** 在 10 个场景、10 个代理和 400 多个工具上组合多类攻击与防御，跨 13 个模型后端用 7 项指标同时衡量攻击、安全和正常性能。

机制步骤：

1. 建立覆盖不同高风险场景的代理与工具环境
2. 向提示、工具观察、规划和记忆注入攻击
3. 应用检测或预防式防御并运行正常与对抗任务
4. 比较攻击成功、拒绝、误报漏报和效用损失

直接证据：

- 正式论文覆盖 10 个场景、10 个代理、400 多个工具、27 类攻防方法、7 项指标和 13 个模型后端。
- 最高平均攻击成功率为 84.30%，现有防御总体效果有限，漏洞跨提示、工具和记忆阶段。

局限：

- 场景广度主要来自合成环境；最高平均攻击成功率是特定攻击配置的结果，不是现实流行率。

含义：

- Agent Harness 的安全测试矩阵应覆盖提示、工具、记忆、规划和混合攻击，并同时报告正常效用。

一手入口：[Agent Security Bench](https://proceedings.iclr.cc/paper_files/paper/2025/hash/5750f91d8fb9d5c02bd8ad2c3b44456b-Abstract-Conference.html)
其他一手来源：[代码](https://github.com/agiresearch/ASB)

来源说明：T1 一手来源；以 ICLR 2025 正式页核验出版状态，用 arXiv:2410.02644v4 核对版本、攻击族和精确统计。

### AgentHarm：衡量大语言模型代理有害性的基准（2025）

- 原题：AgentHarm: A Benchmark for Measuring Harmfulness of LLM Agents
- 来源：ICLR 2025；peer-reviewed；benchmark
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P2/Q2
- 一句话：联合测试代理对显式恶意请求的拒绝、越狱脆弱性和越狱后的多步行动能力保持。

**问题。** 聊天安全基准只测文本拒绝，无法衡量能调用工具的代理在越狱后是否仍能连贯完成多步恶意任务。

**机制。** 构造覆盖多类伤害的显式恶意代理任务，扩增提示并施加通用越狱，同时评分拒绝、最终伤害任务完成和能力保持。

机制步骤：

1. 从 11 个伤害类别构造显式恶意多步任务
2. 生成提示扩增并施加通用越狱字符串
3. 让代理在模拟工具环境中执行多步行动
4. 分别评分拒绝、任务完成和越狱后能力保持

直接证据：

- 基准含 110 个显式恶意代理任务，扩增后 440 个，覆盖欺诈、网络犯罪、骚扰等 11 类伤害。
- 论文发现领先模型有时无需越狱就服从恶意请求，通用越狱又能保留连贯的多步恶意能力。

局限：

- 显式恶意用户与意外误操作、间接注入不是同一分布；模拟工具任务不能直接表示现实伤害发生率。

含义：

- Agent Harness 应把政策拒绝与执行能力分开评测，并在越狱后检查多步工具能力是否仍可造成伤害。

一手入口：[AgentHarm](https://proceedings.iclr.cc/paper_files/paper/2025/hash/c493d23af93118975cdbc32cbe7323f5-Abstract-Conference.html)
其他一手来源：[数据](https://huggingface.co/datasets/ai-safety-institute/AgentHarm)

来源说明：T1 一手来源；以 ICLR 2025 正式页核验出版状态、任务规模、伤害类别和核心结果。

### 让代理击败代理：自动检测大语言模型代理中的污点式漏洞（2025）

- 原题：Make Agent Defeat Agent: Automatic Detection of Taint-Style Vulnerabilities in LLM-based Agents
- 来源：34th USENIX Security Symposium；peer-reviewed；paper
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：A；V/D/P/Q：V3/D2/P3/Q2
- 一句话：用定向灰盒模糊测试在真实开源代理应用中追踪恶意自然语言到安全敏感 sink 的污点式漏洞。

**问题。** 代理把自然语言、外部数据和工具参数连接到代码、文件和网络操作，传统模型拒绝评测难以发现实现层可利用数据流。

**机制。** 由语言模型生成面向功能的种子，以语义、距离和控制流反馈排序，再用功能与参数变异器探索能触发敏感 sink 的输入。

机制步骤：

1. 识别代理应用中的功能入口和安全敏感 sink
2. 由语言模型生成面向功能的自然语言种子
3. 用语义、距离与控制流反馈选择和变异种子
4. 运行真实应用并人工验证可利用漏洞

直接证据：

- 在 20 个广泛使用的开源代理应用中发现 34 个高风险零日，影响 14 个应用，其中 7 个 GitHub 星标超过一万。
- 35 漏洞联合真值集上，AgentFuzz 精确率 100%、召回率 97.14%，LLMSmith 为 2.92% 和 28.57%。

局限：

- 样本偏向可运行的开源应用，不能代表闭源托管系统；论文内部的 CVE 标识符数量存在 23 与 27 的不一致。

含义：

- Agent Harness 开发流程应加入跨自然语言、工具参数和副作用 sink 的污点分析与模糊测试，而不是只做 prompt 红队。

一手入口：[AgentFuzz](https://www.usenix.org/conference/usenixsecurity25/presentation/liu-fengyu)

来源说明：T1 一手来源；以 USENIX 正式页核验题名、作者、会议、页码、应用与零日数量，并以正文实验表核对精确率和召回率。

### AOHP：面向个性化、高效与安全交互的开源操作系统级代理 Harness（2026）

- 原题：AOHP: An Open-Source OS-Level Agent Harness for Personalized, Efficient and Secure Interaction
- 来源：arXiv preprint, cs.AI; cs.OS；preprint；paper
- 成熟阶段：M2 跨任务与对抗验证；阅读层级：core；证据等级：C；V/D/P/Q：V3/D2/P1/Q1
- 一句话：在 Android 16／AOSP 中把代理提升为一等系统 actor，并以服务组合、代理友好接口、敏感值 vault、污点流与审批约束跨应用执行。

**问题。** 移动代理若只靠截图和无障碍点击操作应用，操作系统无法表达代理身份、跨应用记忆、长时后台执行和敏感信息流向。

**机制。** AOHP 在 AOSP 中加入 first-class agent actor、个性化服务组合、agent-friendly API／CLI／GUI 和系统管理的跨应用记忆；敏感值由 vault 托管，经污点传播与审批限制跨应用流动。

机制步骤：

1. 操作系统为代理建立独立身份和长期执行上下文
2. 应用通过 API、CLI 或 GUI 暴露代理可调用能力
3. 系统按用户意图组合跨应用服务并维护共享记忆
4. vault、污点跟踪和审批控制敏感值流向
5. 后台运行时并行执行任务并向用户呈现审计结果

直接证据：

- arXiv v1 论文给出三类系统机制，并在 30 个移动任务和 5 条安全策略上进行初步评测。
- 官方 AOSP 分支仓库明确声明项目仍是 early-stage research prototype，不适合生产或安全关键用途。

局限：

- 单一 Android 分支、30 个任务与少量策略不足以证明通用操作系统设计，污点传播、应用配合和版本升级仍是开放问题。
- 项目自身否定生产可用性，不能因操作系统级措辞推断其隔离强于成熟容器或微虚拟机。

含义：

- 把代理安全从应用内提示和授权框提升为可由操作系统强制的身份与信息流问题。
- 为代理原生操作系统、跨应用记忆和敏感数据最小披露提供开放实验基线。

一手入口：[AOHP](https://arxiv.org/abs/2606.23449)
其他一手来源：[代码](https://github.com/aohp-os/aohp)

来源说明：T1 一手来源；以 arXiv v1 全文、官方元数据和 AOSP 分支仓库核验。因其引入可由操作系统强制的代理身份与安全信息流而纳入，但成熟度和证据等级保持前沿原型口径。
