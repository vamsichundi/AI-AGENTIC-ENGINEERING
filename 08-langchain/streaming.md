## Streaming in Langchain

Streaming is for enhancing the responsiveness of applications built on LLMs.

**with LangChain streaming**

- **Stream agent progress** — get state updates after each agent step.
- **Stream LLM tokens** — stream language model tokens as they’re generated.
- **Stream thinking / reasoning tokens** — surface model reasoning as it’s generated.
- **Stream custom updates** —emit user-defined signals (e.g., "Fetched 10/100 records").
- **Stream multiple modes** —choose from updates (agent progress), messages (LLM tokens + metadata), or custom (arbitrary user data).


**Supported stream modes:**

| Mode | What you receive | Use it for |
|---|---|---|
| `updates` | One chunk after each agent step | Showing progress (tool call, tool result, final answer) |
| `messages` | Each LLM token as it is generated | Typing effect in a chat UI |
| `custom` | Any data you send from inside your tools | Custom progress messages |

> [!important]
> `stream()` and `stream_events()` are two separate streaming APIs.
>
> stream_events() is the newer approach. You don't pick modes. It gives you ready-made, separate streams for each kind of thing


```python
from langchain.agents import create_agent
from langgraph.config import get_stream_writer  


def get_weather(city: str) -> str:
    """Get weather for a given city."""
    writer = get_stream_writer()
    # stream any arbitrary data
    writer(f"Looking up data for city: {city}")
    writer(f"Acquired data for city: {city}")
    return f"It's always sunny in {city}!"

agent = create_agent(
    model="claude-sonnet-4-6",
    tools=[get_weather],
)

for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "What is the weather in SF?"}]},
    stream_mode="custom",
    version="v2",
):
    if chunk["type"] == "custom":
        print(chunk["data"])

```
