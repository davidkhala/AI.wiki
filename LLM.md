# parameters
Temperature: Controls the randomness of the model's output. 
- range [0,1]
- lower values make the output more deterministic.

Top-P: Specifies the diversity of the model’s output. 
- Similar to temperature but more precise.

Top-K: Sample from the top k tokens. 
- Limits the model's choices to the **K most likely next tokens** at each step of generation.
- higher for stochastical

Frequency Penalty
- Reduce the likelihood of repeated words in a model line by penalizing words that are already used frequently.
# types
Reranker重排序模型
- 初步检索（如向量搜索）虽然快速，但可能遗漏关键信息或排序不准确。Reranker通过更复杂的语义理解，对这些候选文档重新评分，确保最相关的内容排在前面。
- 类型：BI-Encoder, Cross-Encoder
- vendor: Cohere Rerank, RankGPT, BAAI/bge-reranker series


# Best practices
- **Start a new conversation for each session**
  - Avoid reusing conversation threads across sessions, as this can reduce accuracy due to unintended context reuse.

# observability and evaluation
[Comet Opik](https://github.com/comet-ml/opik)
- natively support google-adk

# variant
naming
- `*-instruct`
  - no system prompt: 因此没有多轮对话