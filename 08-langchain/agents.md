## Agents

An agent is a model calling tools in a loop until a given task is complete

A harness is everything around that loop: the prompt, the tools, and any middleware that shapes the model’s behavior.

<img width="450" height="460" alt="image" src="https://github.com/user-attachments/assets/5ed48c7f-4851-461e-8697-2bc5ca04c4c3" />

> [!IMPORTANT]
> Agent = Model + Harness

`create_agent` is a highly configurable harness. At its simplest, you can create one with:

```python
from langchain.agents import create_agent

agent = create_agent(model="openai:gpt-6.1-sol", tools=tools)
```
you can configure the basics directly with the `model=`, `tools=`, and `system_prompt=` parameters

## Core components

<img width="560" height="500" alt="image" src="https://github.com/user-attachments/assets/4cbc7afa-b2ff-4b61-82b0-b5d6dc8376ca" />


- **Model** - Pass a model identifier string (`"provider:model"`) or an initialized model instance to select the model for your agent.
- **Tools** -  Provide the agent with `tools`, pass any Python callable, LangChain tool, or tool dict
- **SystemPrompt** - Shape how the agent approaches tasks. The `system prompt` parameter accepts a string or SystemMessage
- **Structured Output** - Return a validated schema from the agent using `response_format=`
- **Memory** - Memory lets your application remember previous interactions within a single thread or conversatio
- **AgentState** - Every agent manages its execution context through AgentState, a typed dictionary that holds the current conversation history and any custom fields your tools and middleware need.
- **Context** - 

```python
from langchain.agents import create_agent
from langchain_core.utils.uuid import uuid7
from langgraph.checkpoint.memory import InMemorySaver

@tool
def search(query: str) -> str:
    """Search for information."""
    return f"Results for: {query}"

class Answer(BaseModel):
    summary: str
    confidence: float

class MyState(AgentState):
    user_id: str
    call_count: int

agent = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[search],
    system_prompt="You are a helpful assistant. Be concise and accurate.",
    response_format=Answer,
    checkpointer=InMemorySaver(),
    state_schema=MyState,
)

config = {"configurable": {"thread_id": str(uuid7())}}

result = agent.invoke(
    {"messages": [{"role": "user", "content": "What's the weather in San Francisco?"}]},
    config=config,
)

# A follow-up turn on the same conversation: reuse the same thread_id to keep history
result = agent.invoke(
    {"messages": [{"role": "user", "content": "What about tomorrow?"}]},
    config=config,
)
```
