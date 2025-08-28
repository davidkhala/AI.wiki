

# Vendor
- [google-adk](https://github.com/davidkhala/google/wiki/adk)
- [Microsoft autogen](https://github.com/davidkhala/AI/tree/main/autogen)
  - [source](https://github.com/microsoft/autogen)

## n8n




## LangChain
- 简单的线性任务流
### LangGraph
- part of LangChain ecosystem
- foundation of Klarna, Replit, Elastic

Feats
- 流程编排：支持状态管理，条件分支，循环，并行，错误处理与恢复

## OpenAI Swarm
- lightweight
  - for fast prototype
## [smolagents](https://github.com/huggingface/smolagents)


## [Microsoft semantic-kernel](https://github.com/microsoft/semantic-kernel)

## Tools4AI
lightweight Java Agent framework (anotation)
- 它支持自然语言 → Action 映射
- 可以通过 A2A Protocol 与其他 Agent 通信。


## [DB-GPT](https://github.com/eosphoros-ai/DB-GPT)
data app development framework
- using DSL: AWEL(Agentic Workflow Expression Language)
- support Generative BI


# types
LLM agent
- utilize Large Language Models (LLMs) as their core engine to understand natural language, reason, plan, generate responses
- It can dynamically decide how to proceed or which tools to use

Workflow agent
- control the execution flow of other agents in predefined, deterministic patterns without using an LLM for the flow control itself
- **Predictable execution (Deterministic)**: perfect for structured processes, orchestration