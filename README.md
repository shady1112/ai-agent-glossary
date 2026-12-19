# AI Agent 术语与工作原理

> 面向有 Java / 后端经验的开发者：不堆词条，先讲清 Agent 如何工作，再把专有名词放回机制里理解。术语保留英文原名，解释用中文。

## 这是什么

AI Agent 是当下最容易被「名词轰炸」的领域：ReAct、MCP、RAG、Embedding、Handoff、Guardrails……每个词单独看都懂，拼起来却不知道系统到底怎么跑。

这个项目用九章把这件事讲透：

- **机制优先**：每章先讲「它如何工作」，再给术语表。读完你能画出一个 Agent 的完整运行图。
- **后端类比**：用你熟悉的概念锚定新概念——工具调用像 RPC、上下文像请求上下文、向量检索像倒排索引的语义版。
- **工程视角**：不止讲原理，还讲超时、重试、评测、护栏、成本这些上线真正会踩的坑。
- **可查可读**：既能顺读，也能当词典查（[第 8 章术语总表](docs/08-glossary.md)，120+ 条中英对照）。

## 阅读路线

| 路线 | 时间 | 读法 |
| --- | --- | --- |
| 速览 | 约 30 分钟 | 第 1 章全部 + 每章的「要点回顾」+ 第 9 章 FAQ |
| 精读 | 约半天 | 第 1–7 章顺序读，配合 Mermaid 图理解全链路 |
| 查词典 | 随用随查 | 第 8 章术语总表按分类/字母索引，每条指向详解章节 |
| 选型 | 按需 | 第 9 章 FAQ：何时不用 Agent、RAG vs 微调、要不要向量库等 |

## 目录

| 章 | 主题 | 一句话 |
| --- | --- | --- |
| [01 总览](docs/01-overview.md) | 什么是 Agent | 与 Chatbot/Workflow 的区别、感知-规划-行动-反思循环、ReAct 等范式 |
| [02 LLM 基础](docs/02-llm-basics.md) | 模型如何「思考」 | Token、上下文窗口、采样参数、CoT、幻觉、推理模型 |
| [03 工具调用](docs/03-tools.md) | Agent 如何动手 | Function Calling、MCP、沙箱、权限与幂等 |
| [04 记忆](docs/04-memory.md) | Agent 如何记住 | 短期/长期记忆、摘要压缩、用户画像、隐私 |
| [05 RAG 与检索](docs/05-rag.md) | Agent 如何查资料 | Embedding、向量库、混合检索、接地与拒答 |
| [06 多 Agent](docs/06-multi-agent.md) | 多个 Agent 协作 | Orchestrator、子 Agent、Handoff、A2A |
| [07 工程化](docs/07-engineering.md) | 上线要解决什么 | SSE、重试退避、评测、护栏、提示注入、成本预算 |
| [08 术语总表](docs/08-glossary.md) | 专有名词词典 | 120+ 条中英对照，一句话定义 + 章节索引 |
| [09 FAQ](docs/09-faq.md) | 误解与选型 | 何时不用 Agent、模型怎么选、成本怎么估 |

## 一张图看懂 Agent

```mermaid
flowchart LR
    U[用户目标] --> P[规划 Planning]
    P --> A[行动 Action<br/>调用工具]
    A --> O[观察 Observation<br/>工具结果]
    O --> R{目标达成?}
    R -- 否 --> P
    R -- 是 --> F[最终回答]
    M[(记忆 Memory)] -.读写.-> P
    K[(知识库 RAG)] -.检索.-> P
    G[护栏 Guardrails] -.约束.-> A
```

核心就一句话：**Agent = LLM（大脑）+ 工具（手脚）+ 记忆（经验）+ 循环（自主推进）**，再加上工程护栏让它可控。

## 配套实践

本仓库是概念篇。想看一个真实落地的企业级 Agent 项目（Java 21 + Spring Boot、词典 RAG、混合检索、SSE 流式、CI 全绿），见姊妹项目 [ai-agent-lexicon](https://github.com/shady1112/ai-agent-lexicon)，其中多个设计决策（无命中拒答、思考 token 预算、限流错误码区分）都对应本书第 5、7 章的机制。

## 说明

- 术语定义以主流共识为准；涉及具体产品/协议（MCP、A2A 等）注明提出方与状态。
- 模型与框架演进很快，涉及版本与价格处请以官方文档为准。
- 欢迎提 Issue 纠错与补充术语。
