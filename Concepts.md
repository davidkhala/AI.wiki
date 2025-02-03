# in GenAI
Temperature: Controls the randomness of the model's output. 
- range [0,1]
- lower values make the output more deterministic.

Top-P: Specifies the diversity of the model’s output. 
- Similar to temperature but more precise.

Top-K: Sample from the top k tokens. 
- Helps to speed up the generation process and can improve the quality of the generated text.

Frequency Penalty
- Reduce the likelihood of repeated words in a model line by penalizing words that are already used frequently.