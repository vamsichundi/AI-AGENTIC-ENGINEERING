## Models

LLMs are powerful AI tools that can interpret and generate text like humans. Models are the reasoning engine of agents. They drive the agent’s decision-making

In addition to text generation, many models support:
1. Tool calling
2. Structured output
3. Multimodality
4. Reasoning

## Key methods

```
          Chat model
        /     |      \
   invoke   stream   batch
```

| Method | Meaning |
|---|---|
| `invoke` | One complete reply |
| `stream` | Live, token by token |
| `batch` | Many requests at once |
