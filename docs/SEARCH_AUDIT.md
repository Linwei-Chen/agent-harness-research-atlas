# Agent Harness 检索与证据审计

> 最终覆盖等级：L2；研究与浏览器验收均已完成。

## 范围与截止日期

- 截止日期：2026-08-10，时区 Asia/Kuching。
- 研究问题：模型之上的哪些运行、控制和治理机制共同构成 Agent Harness；这些机制如何分流、组合、演化，直接证据、反证和生产边界分别是什么。
- 同义词与相邻词：agent runtime、agent framework、agent orchestration、tool-use agent、agent operating system、multi-agent framework、agent sandbox、agent observability、agent evaluation、agent protocol、scaffold、controller。
- 时间：从直接塑造当前运行语义的奠基工作到截止日；最终语料年份为 2023–2026。
- 成果类型：同行评议论文、预印本、正式规范、官方文档、作者项目、基准和工程报告。出版状态与证据等级独立记录。
- 纳入：直接定义或实现控制循环、工具接口、状态或记忆、执行与隔离、多代理协调、评测与可观测性、安全与治理，或对这些边界具有不可替代影响的桥接工作。
- 排除：纯模型优化、与运行层无关的提示技巧、普通检索增强、通用工作流、无方法细节的营销材料、重复版本、垂直场景重复和无法核验的一手线索。
- 操作性“全面”：七类查询家族、发现—核验—反证—补漏流程、版本族回扫、独立分支审计、61 条逐项证据卡、86 条纳排表和两轮低于 5% 的边际新增审计均留痕。不声称覆盖私有系统、未公开事故或所有长尾框架。

## 来源层级与使用规则

| 层级 | 来源 | 用途 |
|---|---|---|
| T1 | 正式会议或期刊页、arXiv/OpenReview 原始记录、标准正文、官方仓库与不可变发布页 | 元数据、机制、结果、版本和规范主张 |
| T2 | 高质量综述、机构指南、学术索引 | 发现同义词、候选与引用链，不替代一手证据 |
| T3 | 社区帖子、搜索摘要、产品汇总 | 只作发现线索；若无法回溯一手入口则排除 |

搜索结果摘要从未作为最终机制或数字证据。软件功能由官方文档证明“存在”，效果主张只能由明确实验支持。官方工程报告中的规模和生产率数字标为单组织自述，不提升为普遍因果结论。

## 查询家族与精确查询

根检索账本保存 33 个结构化查询事件；方法谱系审计另保存 45 条精确查询，运行时审计保存 Q001–Q140，评测与安全审计保存七类查询簇。由于不同搜索引擎不稳定地返回总命中数，`hits` 可为 `null`；`screened` 只计算实际打开并完成纳排的不同记录。

| 查询家族 | 代表性精确查询 | 主要来源 | 目标 |
|---|---|---|---|
| 术语与边界 | `"agent harness" LLM agent runtime orchestration` | Web、官方文档、OpenReview | 找到定义冲突和直接以 Harness 命名的工作 |
| 控制与状态 | `site:proceedings.iclr.cc agent state workflow handoff termination tool context` | ICLR、NeurIPS、ACL、PMLR | 回溯 ReAct、状态机、反思、图与上下文演进 |
| 工具与协议 | `Toolformer ToolLLM CodeAct official proceedings tool API action interface` | NeurIPS、ICLR、PMLR、MCP | 区分模型内工具触发、动作语言和开放协议 |
| 运行时与沙箱 | `HarnessX LLM-as-Code AOHP PhoneHarness AIOS agent harness runtime sandbox 2026` | arXiv、仓库、发布页、包注册表 | 核验执行、隔离、权限、生命周期和前沿原型 |
| 多代理 | `multi-agent orchestration context memory benchmark AutoGen MetaGPT A2A` | 正式论文页、OpenReview、规范 | 区分进程内协作算法与跨组织任务协议 |
| 评测与反证 | `agent benchmark evaluator bug reproducibility trajectory logs 2025` | NeurIPS、TMLR、ICML、ACL | 寻找评测器缺陷、成本、可靠性和负面结果 |
| 安全与治理 | `agent prompt injection memory poisoning sandbox escape tool security benchmark` | NeurIPS、ICLR、ACL、USENIX、NIST | 覆盖间接注入、恶意任务、越权、沙箱与实现漏洞 |
| 版本与弃用 | `MCP 2026-07-28 final A2A v1.0.1 Codex release Claude SDK ADK MAF LangGraph` | 规范发布、GitHub Releases、PyPI、NuGet | 把论文快照、滚动文档、稳定版与预发布分开 |

完整逐查询记录见 [`planning/search_ledger.jsonl`](../planning/search_ledger.jsonl)；候选纳排与中心主张分别见 [`planning/screening.csv`](../planning/screening.csv) 和 [`planning/claim_ledger.csv`](../planning/claim_ledger.csv)。并行路线研究中的有效结论已经合并到这些公开账本与最终条目，不另行发布内部执行记录。

## 纳入、排除与边界案例

最终筛选表共有 86 个规范化候选：61 条纳入，25 条排除，没有未决项。排除码包括证据不足、非目标成果类型、重复机制、被更新版本取代、路线转移、垂直场景重复和工程参考但非独立证据。

关键边界决定如下：

- Microsoft 与 Cloudflare 对 Harness/runtime 的宽窄定义并列保留，因为它们直接证明术语边界尚未统一。
- LangGraph 作为状态化编排运行时；上层 Deep Agents 才是预置 Harness，不把产品栈重复计数。
- AutoGen 论文作为多代理历史机制保留；当前软件维护状态和 Microsoft Agent Framework 后继关系写入版本说明，不另造同一谱系的重复学术节点。
- Toolformer 与 ToolLLM 主要是模型训练和数据框架，CodeAct 主要是动作接口；三者作为工具路线桥接节点，不标成完整生产 Harness。
- A-MEM 已有 NeurIPS 2025 正式版，但与已选记忆路线机制重叠，因此排除理由是信息增量不足，而不是错误地把它当预印本。
- ScienceAgentBench 与 Baselines Before Architecture 用于报告中的反证，但其核心主张已由更直接的 Harness 评价与方法论覆盖，不再重复占 atlas 节点。
- Task Shield 与 AgentSpec 保留为安全强候补；最终七条安全主路线优先覆盖风险模拟、间接注入、动态攻防、广谱攻击面、恶意任务、沙箱逃逸和真实实现模糊测试。

完整纳排、规范 ID、一手链接和理由见 [`planning/screening.csv`](../planning/screening.csv)。

## 去重与版本族

去重优先级依次为 DOI 或正式会议 ID、规范日期或发布标签、arXiv/OpenReview ID、规范化题名与作者组合、官方项目谱系。正式版本优先作为论文主入口；软件当前版本、预印本修订和工程后继写入同一工作族的版本字段或来源说明。

| 工作族 | 初始风险 | 截止日处理 |
|---|---|---|
| MCP | 旧索引仍显示 2025 会话规范 | 采用 2026-07-28 最终规范；旧版只作历史谱系 |
| A2A | 搜索常返回 0.3 页面 | 采用 v1.0.1 稳定发布；0.3 与 v1 兼容断点显式说明 |
| A-MEM | 早期预印本状态沿用 | 纠正为 NeurIPS 2025 正式论文，再按机制重叠排除 |
| OctoBench | arXiv 版本先被发现 | 采用 ACL 2026 长文 `2026.acl-long.269`，不重复计数 |
| HarnessFix | v1 与 v2 作者、方法和幅度变化 | 只引用 v2 的 6.3%–18.4%，记录实质修订 |
| OpenHands | 论文、平台包和拆分 SDK 不同节奏 | 论文作为正式机制入口，当前包版本仅写工程状态 |
| AIOS | OpenReview 与 arXiv 作者顺序不同 | 采用 COLM 2025 正式记录，不把 arXiv DOI当会议 DOI |
| SandboxEscapeBench | ICML 正式版与截止日前 arXiv v3 演进 | 正式出版状态保留，同时说明 v3 作者、预算和公开集结果变化 |
| AutoGen/MAF | 论文年代与当前产品谱系混杂 | 保留 AutoGen 论文机制，维护模式与 MAF 后继关系另记 |

跨片段合并后对 `id`、规范化题名和主入口 URL 进行全局唯一校验，并验证所有 `related_ids` 均指向最终语料中的既有记录。

## 反证与负面结果检索

反证不是附录，而是纳入标准的一部分。检索词包含 failure、limitation、negative result、evaluator bug、reproducibility、reliability、prompt injection、memory poisoning、sandbox escape、budget matched、held-out 和 cost。

独立审计确认的约束包括：

- 匹配反馈和推理预算后，自动 Harness 演化未稳定优于简单搜索，留出迁移有限。
- 评测器或任务设置缺陷可能造成极大的相对误估，必须验证评分器本身。
- OctoBench 的局部约束成功率约 80%，端到端指令成功率仍可低至约 10%–28%。
- τ-bench 的 pass^k 显示单次成功率会高估重复运行可靠性。
- NIST 对 AgentDojo 的定向复核显示，攻击适应、修错和重复尝试可显著改变攻击成功估计。
- HarnessFix 的 v1 与 v2 结果幅度发生实质变化，不能混用旧摘要数字。
- 工具确认、模型护栏、协议授权和操作系统隔离针对不同威胁，任何单项都不是完整安全边界。

所有高风险数字均绑定具体版本与证据位置；主张审计见 [`planning/claim_ledger.csv`](../planning/claim_ledger.csv)。

## 覆盖饱和

为避免把重复搜索结果伪装成新增证据，分母只计新打开并完成纳排的不同一手记录。

| 分支与轮次 | 查询家族 | 新筛查 | 新纳入 | 边际新增率 | 新一级路线 |
|---|---|---:|---:|---:|---:|
| 方法谱系补漏一 | 正式会议前向追踪 | 22 | 0 | 0% | 0 |
| 方法谱系补漏二 | 机制词与反向状态语义 | 19 | 0 | 0% | 0 |
| 运行时补漏一 | 2026 前沿、作者仓库与引用回溯 | 24 | 1 | 4.17% | 0 |
| 运行时补漏二 | 发布页、注册表、弃用与安全反证 | 32 | 0 | 0% | 0 |
| 评测安全补漏一 | 失败、复现与评测器缺陷 | 26 | 0 | 0% | 0 |
| 评测安全补漏二 | 标准、身份、协议与治理 | 24 | 0 | 0% | 0 |

不同来源和查询家族均连续低于 5%，没有出现新一级路线。定向共享的稳定 ID 在停止判定后仍可追补；这类精确追补不回写开放检索的饱和率。

五道研究闸门的证据为：查询账本非空且保留精确查询；筛选表无未决项；七条路线均有代表、前沿或部署节点并明确缺口；61 条详情均有机制、直接证据、局限、来源级别、核验状态和 V/D/P/Q；中央与高风险主张逐条进入主张账本。自动验证和真实浏览器验收属于独立交付闸门，不用研究饱和替代。

## 失败入口与覆盖限制

- 某些搜索引擎不提供稳定命中总数，因此不伪造 `hits`；以实际筛查数作为审计分母。
- 滚动云文档没有不可变版本时，记录抓取截止日，并优先用发布页、包注册表或规范日期交叉核验。
- 动态网站或旧索引更新滞后时，使用正式论文页、不可变标签或同组织的变更记录，不从缓存摘要推断状态。
- 英文一手来源占绝大多数；未发现改变路线结构的中文独立一手研究。
- 私有 Harness、企业事故、内部成本和未公开红队结果不可检索，不在“全面”声明内。
- 预印本在截止日后可能修订或正式发表；地图保留稳定 ID 和版本警报，后续更新应重新运行版本审计与边际补漏。
