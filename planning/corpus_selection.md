# Agent Harness 最终语料选择记录

更新日：2026-08-10。正式真源为 `atlas.json`；本文件记录最终取舍及其逻辑。

## 选择原则

1. 每条记录必须改变 Harness 的运行语义、接口、状态、执行边界、协作方式、测量方法或治理机制。
2. 每项工作只按主要新增机制进入一个聚合格；辅助路线不重复计数。
3. 同一路线保留机制互补工作；只换模型、任务或品牌而不改变接口的候选排除。
4. 正式版本优先于预印本；软件当前状态、早期预印本和后继产品写入同一工作族的版本说明。
5. 同行评议、预印本和官方报告分别标记；工程成熟阶段不替代证据等级。
6. 预印本数字必须定位正文并保留预算、版本和迁移边界；官方功能表不能替代独立效果验证。

## 最终语料概览

最终纳入 61 条：同行评议 36、官方报告或规范 15、预印本 10；核心 47、桥接 12、背景 2。86 个规范化候选中另有 25 条明确排除，没有未决项。

### 控制循环与编排（9）

ReAct、CRITIC、LATS、StateFlow 与 AFlow 覆盖动作—观察循环、工具批评、树搜索、显式状态和工作流搜索；NLAH、Meta-Harness 与 HarnessX 把 Harness 外显为可迁移、可优化或可组合对象；OpenAI Agents SDK 提供当前工程边界。

### 工具接口与互操作（4）

Toolformer、ToolLLM、CodeAct 与 MCP 分别代表模型内工具触发、大 API 目录检索与路径搜索、代码动作语言以及开放客户端—服务器协议。前三者是桥接机制或评价对象，不误标为完整生产 Harness。

### 上下文、状态与记忆（10）

Reflexion、Generative Agents、Voyager、MemGPT、HiAgent、ACE 与 Context Folding 覆盖反馈记忆、记忆流、技能库、虚拟上下文、层次工作记忆和结构化压缩；MemoHarness 把经验用于修改 Harness；Anthropic 长任务报告和 AGENTS.md 代表可版本化外部工件与仓库上下文契约。

### 运行时、执行与沙箱（13）

LangGraph 以有状态图提供编排运行时；OpenHands、SWE-agent/SWE-ReX 与 AIOS 提供正式系统谱系；Codex、Claude Agent SDK、Google ADK/Agent Engine、E2B 和 Kubernetes Agent Sandbox 覆盖执行、审批、微虚拟机与生命周期；Microsoft 和 Cloudflare 保留宽窄两种边界；OpenAI Harness Engineering 提供单组织部署经验；SandboxEscapeBench 直接检验隔离突破。

### 多代理协作（4）

AutoGen、MetaGPT、MEO 和 A2A 分别覆盖可编程会话、角色与结构化工件、动态演化拓扑以及跨组织任务协议。CAMEL、ChatDev 与 AgentVerse 作为历史或垂直相邻证据排除，不重复占节点。

### 评测与可观测性（14）

AgentBoard、TravelPlanner、τ-bench、MAST、Harness-Bench、OctoBench、HarnessFix、HAL、AI Agents That Matter、Rigorous Agentic Benchmarks 与 AI Agent Reliability 覆盖进度、约束、重复运行、失败分类、配置效应、评分器和可靠性；Rethinking Harness Evolution 与 Stop Comparing 提供核心反证和披露要求；OpenTelemetry 提供轨迹语义与内容敏感性边界。

### 安全与治理（7）

ToolEmu、InjecAgent、AgentDojo、Agent Security Bench、AgentHarm、AgentFuzz 与 AOHP 覆盖风险模拟、间接注入、动态适应攻击、全栈攻防、恶意任务、真实实现漏洞和操作系统级强制原语。正式论文、独立 NIST 复核和早期原型的证据强度分别保留。

## 关键排除与合并

- Tree of Thoughts、Self-Refine：缺少不可替代的外部执行或状态接口，由 LATS、Reflexion 与 CRITIC 覆盖。
- GAIA、SWE-bench：作为任务背景引用，最终图优先纳入直接测量 Harness、接口或运行层效应的工作。
- A-MEM：已纠正为 NeurIPS 2025 正式论文；因记忆机制重叠排除，不以出版状态为理由。
- AgentVerse、CAMEL、ChatDev：分别因多代理机制重叠、历史桥接或垂直流程重复排除。
- Task Shield、AgentSpec：保留为安全强候补；最终安全集优先覆盖更互补的威胁与执行层。
- ScienceAgentBench、Baselines Before Architecture：用于报告反证，核心主张已由更直接的 Harness 评测与方法论覆盖。
- Agent libOS、LLM-as-Code、PhoneHarness：分别因运行时重叠、控制机制重叠和垂直移动端重复排除；HarnessX 与 AOHP 提供更不可替代的前沿增量。
- AutoGen、Semantic Kernel 与 Microsoft Agent Framework：论文机制、前代框架和后继产品按谱系记录，不按品牌重复计算。
- OpenAI Swarm 与 Assistants API：由当前 Agents SDK/Responses 路线接续。

所有逐条决定、稳定入口和排除码见 `screening.csv`；版本与高风险数字见 `claim_ledger.csv`。
