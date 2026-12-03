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
print(result["structured_response"])
```
LangChain automatically chooses:
- ProviderStrategy - if the model and provider chosen supports native structured output (e.g. OpenAI, Anthropic (Claude), or xAI (Grok)).
- ToolStrategy - for all other models.


But before this

-> `None` - Structured output not explicitly requested

-> `type[StructuredResponseT]` - you pass your class directly, with no wrapper

LangChain looks at your model and decides:If the model supports native structured output, it uses ProviderStrategy. Otherwise it falls back to ToolStrategy.

```python
response_format=CapitalInfo
```
-> `ProviderStrategy[StructuredResponseT]` - send the schema to the provider, and the provider forces the model to produce matching JSON.

```python
response_format=ProviderStrategy(CapitalInfo)
```

-> `ToolStrategy[StructuredResponseT]` - Uses tool calling for structured output


More about ToolStrategy

```python
class ToolStrategy(Generic[SchemaT]):
    schema: type[SchemaT]
    tool_message_content: str | None
    handle_errors: Union[
        bool,
        str,
        type[Exception],
        tuple[type[Exception], ...],
        Callable[[Exception], str],
    ]

agent = create_agent(
    model="gpt-6.1-sol",
    tools=[],
    response_format=ToolStrategy(ProductReview)
)
# if we want to customize our own Toolstrategy
agent = create_agent(
    model="gpt-6.1-sol",
    tools=[],
    response_format=ToolStrategy(
        schema=MeetingAction,
        tool_message_content="Action item captured and added to meeting notes!"
    )
)
```
