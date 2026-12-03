## Structured output

Structured output allows agents to return data in a specific, predictable format. Instead of responses, you get structured data in the form of JSON objects, Pydantic models, or dataclasses that your application can use directly

Use `response_format` to control how the agent returns structured data

```python
class CapitalInfo(BaseModel):
    name: str
    location: str
    vibe: str
    economy: str

agent = create_agent(
    model='gpt-5-nano',
    system_prompt="You are a science fiction writer, create a capital city at the users request.",
    response_format=CapitalInfo
)
```
LangChain automatically chooses:
- ProviderStrategy - if the model and provider chosen supports native structured output (e.g. OpenAI, Anthropic (Claude), or xAI (Grok)).
- ToolStrategy - for all other models.
