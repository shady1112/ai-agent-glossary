# 专有名词总表（141 条）

中英对照，一句话定义，章节列指向详解。用法：先按分类找，再点章节读机制；也可以直接在页面内搜索英文原名。


## 第 1 章 · 总览（[详解](01-overview.md)）

| 英文术语 | 中文 | 一句话定义 |
| --- | --- | --- |
| Agent | 智能体 | 以 LLM 为核心、能自主规划并调用工具完成目标的系统 |
| Chatbot | 聊天机器人 | 以对话问答为主、不主动执行外部动作的应用 |
| Workflow | 工作流 | 步骤由代码预先编排确定的流程，模型只填空不决策路径 |
| RPA | 机器人流程自动化 | 按固定脚本操作界面/系统的自动化，无模型推理 |
| Autonomy | 自主性 | 系统自行决定下一步的程度，从全人工审批到全自动 |
| HITL (Human-in-the-Loop) | 人机协同 | 关键步骤由人确认或接管的运行模式 |
| Perception | 感知 | 接收用户输入、工具结果与环境状态 |
| Planning | 规划 | 把目标拆解为步骤并决定执行顺序 |
| Action | 行动 | 调用工具或对外产生效果的一步 |
| Reflection | 反思 | 评估已执行结果并修正后续计划 |
| Observation | 观察 | 行动后从环境/工具返回的结果信息 |
| ReAct | 推理-行动范式 | 交替进行 Thought→Action→Observation 的经典 Agent 循环 |
| Plan-and-Execute | 先规划后执行 | 先生成完整计划再逐步执行，适合长任务 |
| Reflexion | 反思学习范式 | 失败后生成文字反思存入记忆以改进重试 |
| Tree of Thoughts (ToT) | 思维树 | 对多个推理分支并行探索与评估再选优 |
| Agent Loop | 智能体循环 | 规划-行动-观察的重复执行直至终止条件 |
| Goal | 目标 | 用户给定的最终意图，循环的终止判据 |
| State | 状态 | 循环中累积的上下文、中间结果与进度 |
| Environment | 环境 | Agent 之外的一切：工具、数据、用户与外部系统 |
| Step Budget | 步数预算 | 限制循环最大步数以防失控与成本爆炸 |

## 第 2 章 · LLM 基础（[详解](02-llm-basics.md)）

| 英文术语 | 中文 | 一句话定义 |
| --- | --- | --- |
| LLM (Large Language Model) | 大语言模型 | 在海量文本上训练、按概率预测下一个 token 的模型 |
| Transformer | 变换器架构 | 以自注意力机制为核心的现代 LLM 基础架构 |
| Token | 词元 | 模型处理文本的最小单位，约等于词或子词片段 |
| Tokenizer | 分词器 | 把文本切成 token、并把 token 还原为文本的组件 |
| Context Window | 上下文窗口 | 单次请求模型能看到的最大 token 数 |
| Context Engineering | 上下文工程 | 系统化地组织喂给模型的信息以提升效果 |
| Temperature | 温度 | 采样随机性参数，越高越发散、越低越确定 |
| Top-p | 核采样 | 只在累积概率达 p 的候选集内采样 |
| Top-k | Top-k 采样 | 只在概率最高的 k 个候选中采样 |
| System Prompt | 系统提示 | 定义角色、规则与边界的最高优先级指令 |
| Prompt Engineering | 提示工程 | 设计输入文本以稳定获得期望输出的方法 |
| Zero-shot | 零样本 | 不给示例直接让模型完成任务 |
| Few-shot | 少样本 | 在提示中给少量示例引导输出格式与风格 |
| Chain-of-Thought (CoT) | 思维链 | 让模型先逐步推理再给答案，提升复杂题正确率 |
| Structured Output | 结构化输出 | 强制模型按 JSON Schema 等格式输出 |
| JSON Schema | JSON 模式 | 描述 JSON 结构与约束的规范，用于校验模型输出 |
| Hallucination | 幻觉 | 模型生成看似合理但与事实不符的内容 |
| Reasoning Model | 推理模型 | 生成答案前先内部长推理的模型 |
| Reasoning Tokens | 思考 token | 推理过程消耗的 token，计入输出额度 |
| Multimodal | 多模态 | 同时处理文本、图像、音频等多种输入 |
| Fine-tuning | 微调 | 用特定数据继续训练模型以适配任务/风格 |
| RLHF | 人类反馈强化学习 | 用人类偏好信号对齐模型行为的方法 |
| DPO | 直接偏好优化 | 不训练奖励模型、直接用偏好对优化的方法 |
| Inference | 推理 | 模型根据输入生成输出的运行过程 |
| Latency (TTFT/TPOT) | 延迟指标 | 首 token 时间与每 token 生成时间 |

## 第 3 章 · 工具调用（[详解](03-tools.md)）

| 英文术语 | 中文 | 一句话定义 |
| --- | --- | --- |
| Tool | 工具 | Agent 可调用的外部能力，如查库、发请求、跑代码 |
| Function Calling | 函数调用 | 模型输出结构化调用意图、宿主执行并回填结果的机制 |
| Tool Description | 工具描述 | 告诉模型工具用途与参数的说明文本，直接影响选择准确率 |
| Parameter Validation | 参数校验 | 执行前对模型给出的参数做类型与业务校验 |
| Parallel Tool Calls | 并行工具调用 | 一轮内同时发出多个无依赖的工具调用 |
| MCP (Model Context Protocol) | 模型上下文协议 | Anthropic 提出的工具/数据源标准化接入协议 |
| MCP Server/Client | MCP 服务端/客户端 | 暴露工具的一方与连接模型的一方 |
| API Orchestration | API 编排 | 组合多个接口完成复合任务 |
| Sandbox | 沙箱 | 隔离执行代码/命令的受限环境 |
| Least Privilege | 最小权限 | 工具只授予完成任务必需的权限 |
| Approval Gate | 审批门 | 高风险动作执行前需人工确认的关卡 |
| Idempotency | 幂等性 | 同一操作重复执行结果一致，防重试副作用 |
| Side Effect | 副作用 | 工具对外部世界产生的不可逆改变 |
| Tool Result | 工具结果 | 执行后回填给模型的观察信息 |
| Dry Run | 预演 | 只模拟不真正执行，用于确认影响范围 |
| Rate Limit (Tool) | 工具限流 | 对工具调用频率的上限控制 |
| Browser Agent | 浏览器智能体 | 通过操作网页完成任务的 Agent |
| Computer Use | 计算机操作 | 模型直接操作桌面/界面的能力统称 |

## 第 4 章 · 记忆（[详解](04-memory.md)）

| 英文术语 | 中文 | 一句话定义 |
| --- | --- | --- |
| Short-term Memory | 短期记忆 | 当前会话上下文内的信息 |
| Long-term Memory | 长期记忆 | 跨会话持久保存并可召回的信息 |
| Working Memory | 工作记忆 | 当前任务执行中维护的中间状态 |
| Episodic Memory | 情景记忆 | 对过往具体事件/对话的记录 |
| Semantic Memory | 语义记忆 | 抽象化的事实与知识 |
| Procedural Memory | 程序性记忆 | 做事的方法与流程经验 |
| Session State | 会话状态 | 一次会话的进度、变量与历史 |
| Compaction | 摘要压缩 | 把长历史压缩成摘要以腾出上下文 |
| User Profile | 用户画像 | 沉淀的用户偏好与背景信息 |
| Memory Recall | 记忆召回 | 按相关性把长期记忆取回上下文 |
| Forgetting | 遗忘机制 | 过期、降权或删除不再需要的记忆 |
| Memory Pollution | 记忆污染 | 错误信息被写入长期记忆并持续误导 |
| Vector Memory | 向量记忆 | 以向量形式存储并按语义召回的记忆 |
| Checkpoint | 检查点 | 任务状态快照，支持中断恢复 |
| PII | 个人可识别信息 | 需特别保护与最小化收集的个人数据 |

## 第 5 章 · RAG 与检索（[详解](05-rag.md)）

| 英文术语 | 中文 | 一句话定义 |
| --- | --- | --- |
| RAG (Retrieval-Augmented Generation) | 检索增强生成 | 先检索资料再让模型基于资料回答的架构 |
| Embedding | 向量嵌入 | 把文本映射为数字向量，语义相近则向量相近 |
| Vector Database | 向量数据库 | 存储向量并支持近似最近邻检索的数据库 |
| Chunking | 文本分块 | 把文档切成适合检索的片段 |
| Chunk Overlap | 分块重叠 | 相邻块保留重叠内容以免切断语义 |
| ANN | 近似最近邻 | 以少量精度换大幅速度的向量检索 |
| HNSW | 分层可导航小世界图 | 主流向量索引算法，查询快、构建占内存 |
| Cosine Similarity | 余弦相似度 | 以向量夹角衡量语义接近程度 |
| BM25 | BM25 算法 | 经典关键词相关性排序算法 |
| Full-text Search | 全文检索 | 基于倒排索引的关键词检索 |
| Hybrid Search | 混合检索 | 关键词与向量双通道召回再融合 |
| RRF (Reciprocal Rank Fusion) | 倒数排名融合 | 按排名倒数融合多路检索结果的方法 |
| Rerank | 重排 | 用更强的模型对召回候选精细排序 |
| Query Rewriting | 查询改写 | 把用户问题改写成更适合检索的形式 |
| HyDE | 假设文档嵌入 | 先生成假设答案再用其向量检索 |
| Grounding | 接地 | 回答严格锚定检索到的证据 |
| Citation | 引用出处 | 标注答案依据的来源片段 |
| Abstention | 拒答/弃权 | 无足够证据时明确说不知道而非编造 |
| Recall@K | 召回率@K | 前 K 条结果中包含正确证据的比例 |
| MRR | 平均倒数排名 | 衡量正确结果排名靠前程度的指标 |
| Indexing Pipeline | 索引管线 | 解析-分块-向量化-入库的离线流程 |
| Incremental Indexing | 增量索引 | 只处理新增/变更文档的索引更新 |
| Lemmatization | 词形还原 | 把 ran/children 还原为 run/child 再查 |
| Metadata Filtering | 元数据过滤 | 按来源/时间/权限等字段先过滤再检索 |

## 第 6 章 · 多 Agent（[详解](06-multi-agent.md)）

| 英文术语 | 中文 | 一句话定义 |
| --- | --- | --- |
| Multi-Agent | 多智能体 | 多个 Agent 分工协作完成任务 |
| Orchestrator | 编排者 | 负责拆任务、分派与汇总的主 Agent/程序 |
| Subagent | 子智能体 | 被主 Agent 派生执行子任务的 Agent |
| Handoff | 交接 | 把对话/任务控制权移交另一个 Agent |
| A2A (Agent2Agent) | 智能体间协议 | Google 提出、后捐赠 Linux Foundation 的跨 Agent 通信协议 |
| Blackboard Pattern | 黑板模式 | 多 Agent 通过共享状态区协作的模式 |
| Critic / Reviewer | 评审者 | 专门检查其他 Agent 输出质量的角色 |
| Debate | 辩论模式 | 多 Agent 互驳以提升结论可靠性的模式 |
| Race Condition | 竞态条件 | 并行执行时结果依赖时序的不确定性 |
| Failure Propagation | 失败传播 | 单个 Agent 错误放大到整体的现象 |
| Circuit Breaker | 熔断器 | 失败达阈值时快速切断以防雪崩 |
| Swarm | 群体智能体 | 大量同构 Agent 自组织协作的形态 |
| Supervisor Pattern | 主管模式 | 一个主管 Agent 统一调度下属的拓扑 |
| Context Isolation | 上下文隔离 | 子 Agent 独立上下文，避免主上下文污染 |

## 第 7 章 · 工程化（[详解](07-engineering.md)）

| 英文术语 | 中文 | 一句话定义 |
| --- | --- | --- |
| Streaming | 流式输出 | 边生成边返回，降低感知延迟 |
| SSE (Server-Sent Events) | 服务器推送事件 | 服务端单向推送的 HTTP 流式协议 |
| Timeout | 超时 | 等待超过上限即放弃并走降级/重试 |
| Retry | 重试 | 失败后再次尝试，需配合退避与幂等 |
| Exponential Backoff | 指数退避 | 重试间隔逐次翻倍并加随机抖动 |
| Jitter | 抖动 | 给重试间隔加随机量避免惊群 |
| Rate Limiting | 限流 | 控制请求速率，超限返回 429 等 |
| 429 | 状态码 429 | 请求过多；注意与余额不足等业务错误区分 |
| Prompt Cache | 提示缓存 | 复用相同前缀的计算以省时省钱 |
| Observability | 可观测性 | 通过日志/指标/追踪理解系统运行 |
| Trace / Span | 追踪/跨度 | 一次请求的全链路记录及其单个环节 |
| Eval | 评测 | 用数据集系统衡量 Agent 效果 |
| Golden Set | 黄金集 | 人工标注的标准评测样本集 |
| LLM-as-Judge | 模型评审 | 用 LLM 给输出打分，需防偏差 |
| Guardrails | 护栏 | 对输入/输出/工具行为的安全约束层 |
| Prompt Injection | 提示注入 | 用恶意文本劫持模型指令的攻击 |
| Indirect Injection | 间接注入 | 恶意指令藏在网页/文档等外部内容中 |
| Jailbreak | 越狱 | 绕过模型安全限制的提示技巧 |
| Token Budget | token 预算 | 单任务允许消耗的 token 上限 |
| Cost Budget | 成本预算 | 单任务/单用户费用上限与熔断 |
| Model Drift | 模型漂移 | 供应商更新模型后行为悄然变化 |
| Prompt Versioning | 提示版本管理 | 把提示当代码做版本与回滚 |
| Fallback | 降级/兜底 | 主路径失败时的备用模型或规则路径 |
| Human Escalation | 人工升级 | Agent 处理不了时转交真人 |
| Audit Log | 审计日志 | 记录关键动作以便追责与回放 |

## 字母索引（英文首字母）

- **4**：429（第7章）
- **A**：A2A (Agent2Agent)（第6章）、ANN（第5章）、API Orchestration（第3章）、Abstention（第5章）、Action（第1章）、Agent（第1章）、Agent Loop（第1章）、Approval Gate（第3章）、Audit Log（第7章）、Autonomy（第1章）
- **B**：BM25（第5章）、Blackboard Pattern（第6章）、Browser Agent（第3章）
- **C**：Chain-of-Thought (CoT)（第2章）、Chatbot（第1章）、Checkpoint（第4章）、Chunk Overlap（第5章）、Chunking（第5章）、Circuit Breaker（第6章）、Citation（第5章）、Compaction（第4章）、Computer Use（第3章）、Context Engineering（第2章）、Context Isolation（第6章）、Context Window（第2章）、Cosine Similarity（第5章）、Cost Budget（第7章）、Critic / Reviewer（第6章）
- **D**：DPO（第2章）、Debate（第6章）、Dry Run（第3章）
- **E**：Embedding（第5章）、Environment（第1章）、Episodic Memory（第4章）、Eval（第7章）、Exponential Backoff（第7章）
- **F**：Failure Propagation（第6章）、Fallback（第7章）、Few-shot（第2章）、Fine-tuning（第2章）、Forgetting（第4章）、Full-text Search（第5章）、Function Calling（第3章）
- **G**：Goal（第1章）、Golden Set（第7章）、Grounding（第5章）、Guardrails（第7章）
- **H**：HITL (Human-in-the-Loop)（第1章）、HNSW（第5章）、Hallucination（第2章）、Handoff（第6章）、Human Escalation（第7章）、HyDE（第5章）、Hybrid Search（第5章）
- **I**：Idempotency（第3章）、Incremental Indexing（第5章）、Indexing Pipeline（第5章）、Indirect Injection（第7章）、Inference（第2章）
- **J**：JSON Schema（第2章）、Jailbreak（第7章）、Jitter（第7章）
- **L**：LLM (Large Language Model)（第2章）、LLM-as-Judge（第7章）、Latency (TTFT/TPOT)（第2章）、Least Privilege（第3章）、Lemmatization（第5章）、Long-term Memory（第4章）
- **M**：MCP (Model Context Protocol)（第3章）、MCP Server/Client（第3章）、MRR（第5章）、Memory Pollution（第4章）、Memory Recall（第4章）、Metadata Filtering（第5章）、Model Drift（第7章）、Multi-Agent（第6章）、Multimodal（第2章）
- **O**：Observability（第7章）、Observation（第1章）、Orchestrator（第6章）
- **P**：PII（第4章）、Parallel Tool Calls（第3章）、Parameter Validation（第3章）、Perception（第1章）、Plan-and-Execute（第1章）、Planning（第1章）、Procedural Memory（第4章）、Prompt Cache（第7章）、Prompt Engineering（第2章）、Prompt Injection（第7章）、Prompt Versioning（第7章）
- **Q**：Query Rewriting（第5章）
- **R**：RAG (Retrieval-Augmented Generation)（第5章）、RLHF（第2章）、RPA（第1章）、RRF (Reciprocal Rank Fusion)（第5章）、Race Condition（第6章）、Rate Limit (Tool)（第3章）、Rate Limiting（第7章）、ReAct（第1章）、Reasoning Model（第2章）、Reasoning Tokens（第2章）、Recall@K（第5章）、Reflection（第1章）、Reflexion（第1章）、Rerank（第5章）、Retry（第7章）
- **S**：SSE (Server-Sent Events)（第7章）、Sandbox（第3章）、Semantic Memory（第4章）、Session State（第4章）、Short-term Memory（第4章）、Side Effect（第3章）、State（第1章）、Step Budget（第1章）、Streaming（第7章）、Structured Output（第2章）、Subagent（第6章）、Supervisor Pattern（第6章）、Swarm（第6章）、System Prompt（第2章）
- **T**：Temperature（第2章）、Timeout（第7章）、Token（第2章）、Token Budget（第7章）、Tokenizer（第2章）、Tool（第3章）、Tool Description（第3章）、Tool Result（第3章）、Top-k（第2章）、Top-p（第2章）、Trace / Span（第7章）、Transformer（第2章）、Tree of Thoughts (ToT)（第1章）
- **U**：User Profile（第4章）
- **V**：Vector Database（第5章）、Vector Memory（第4章）
- **W**：Workflow（第1章）、Working Memory（第4章）
- **Z**：Zero-shot（第2章）
