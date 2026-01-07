



# Types
LLM agent
- utilize Large Language Models (LLMs) as their core engine to understand natural language, reason, plan, generate responses
- It can dynamically decide how to proceed or which tools to use

Workflow agent
- control the execution flow of other agents in predefined, deterministic patterns without using an LLM for the flow control itself
- **Predictable execution (Deterministic)**: perfect for structured processes, orchestration

## Vendor of Workflow agent

- [Microsoft semantic-kernel](https://github.com/microsoft/semantic-kernel)

- LlamaIndex

### [DB-GPT](https://github.com/eosphoros-ai/DB-GPT)
data app development framework
- using DSL: AWEL(Agentic Workflow Expression Language)
- support Generative BI
### n8n

### Tools4AI
lightweight Java Agent framework (anotation)
- 它支持自然语言 → Action 映射
- 可以通过 A2A Protocol 与其他 Agent 通信。



### LangChain
- 简单的线性任务流

#### LangGraph
- part of LangChain ecosystem
- foundation of Klarna, Replit, Elastic, Databricks Runtime


## Vendor of LLM agent
- [google-adk](https://github.com/davidkhala/google/wiki/adk)
- [Microsoft autogen](https://github.com/davidkhala/AI/tree/main/autogen)
  - [source](https://github.com/microsoft/autogen)
- OpenAI Swarm
- [smolagents](https://github.com/huggingface/smolagents)
- CrewAI
### opencode
- tags: code agent, MCP client, CLI, Desktop App

History
- created by Anomaly
  - Built by neovim users and terminal.shop creators
  - First released at 14 May, 2024
- as an open-source alternative to Claude Code                                                                                                                                                                               
  - Focus on terminal-based interfaces(TUI) and client/server architecture    


# Tool
enable AI agent to perform actions and interact with rest of the world (external systems or data)
- like oracle in blockchain world
- tools execute specific, developer-defined logic. 
  - They do not possess their own independent reasoning capabilities like the agent's core LLM.

How Does an Agent Let a Model Use Tools?
1. The function signature is sent to model
  - function body itself is not sent to the model
  - signature is also known as **function schema**, **tool specification**
    - It includes tool's name, desc, params(types,optional,mandatory)
  - the signature is embedded in *system prompt* or in other specific field (e.g. OpenAI `function_call`, Google tool spec)
2. if the model decides to call a tool, it will returns a *structured tool call* data field in response
3. The agent runtime will executes the actual function body
4. The agent will send back the function exec result to model, to continue the conversation
