# Retrieval-Augmented Generation
> Is a total turn back for general purpose AI
Retrieving information from documents 
- pioneered by LangChain, LlamaIndex
- The thesis: [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
## Query Rewriting
关键词提取，子查询

Dify内部有一个Retrieval Query Optimization Prompt，如下
```
请从用户问题中提取最关键的检索短语。
请生成 1~3 个短句，用于向量检索。
短句必须简洁、名词化、去除无关信息。
```

## Retrieval Retry
多轮检索

Dify 会把 Top‑K 文档摘要给 LLM，然后问
```
这些文档是否足以回答用户问题？
如果不够，请生成新的检索短句。
```

## Vendor: Web as document

### You.com
YouChat: 最早把LLM和网络搜索结合的聊天机器人 （2022)

[pricing](https://you.com/pricing)

### Snowflake Neeva
https://www.neeva.ai/

### Tavily

### Exa



## Vendor: Platform
### RAGflow
No commercial offering
- [open source](https://github.com/infiniflow/ragflow)
- [demo web](https://demo.ragflow.io/)

requirements
- hardware:4cores,16GB memory, 50GB storage
- software: 
  - Docker 24.x
  - [gVisor](https://gvisor.dev/docs/)：required by code executor (sandbox) feature

### MaxKB
[open source](https://github.com/1panel-dev/MaxKB/)
- powered by Fit2Cloud
### [OpenRAG](https://www.openr.ag/)
- IBM community

- blog: https://developer.ibm.com/tutorials/nvidia-dgx-spark-openrag/