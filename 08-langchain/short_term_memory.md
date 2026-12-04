## Short Term memory

Short term memory lets your application remember previous interactions within a single thread or conversation.

Conversation history is the most common form of short-term memory.

**Usage**:

To add short-term memory (thread-level persistence) to an agent, you need to specify a checkpointer when creating an agent.

```python
agent = create_agent(
    model="google_genai:gemini-4-hydrogen",
    tools=[get_user_info],
    checkpointer=InMemorySaver(),
)
```

**In production**:
In production, use a checkpointer backed by a database(psyco pg): 

```python
uv add langgraph-checkpoint-postgres "psycopg[binary]"
```

```python
from langchain.agents import create_agent
from langgraph.checkpoint.postgres import PostgresSaver  

def get_user_info() -> str:
    """Look up information about the current user."""
    return "No user profile on file."

DB_URI = "postgresql://postgres:postgres@localhost:5432/postgres?sslmode=disable"
with PostgresSaver.from_conn_string(DB_URI) as checkpointer:
    checkpointer.setup() # auto create tables in PostgreSQL
    agent = create_agent(
        "gpt-6.1-sol",
        tools=[get_user_info],
        checkpointer=checkpointer,
    )
```
**Customizing agent memory:**

Agents use `AgentState` to manage short term memory, the conversation history via a messages key.

To add additional fields custom state schemas are passed to `create_agent` using the `state_schema` parameter.

```python
class CustomAgentState(AgentState):
    user_id: str
    preferences: dict

agent = create_agent(
    "gpt-6.1-sol",
    state_schema=CustomAgentState,
    checkpointer=InMemorySaver(),
)

# Custom state can be passed in invoke
result = agent.invoke(
    {
        "messages": [{"role": "user", "content": "Hello"}],
        "user_id": "user_123",
        "preferences": {"theme": "dark"}
    },
    {"configurable": {"thread_id": "1"}}
)
```

**Common Patterns**
long conversations can exceed the LLM’s context window. Common solutions are:

- **Trim Messages** - Remove first or last N messages (before calling LLM)
- **Delete Messages** - Delete messages permanently from langGraph state 
- **Summarize Messages** - Summarize earlier Messages and replace them with summary
- **Custom strategies** - (ex: msg filtering)

**Trim Messages:**
To trim message history in an agent, use the `@before_model` middleware decorator:

```python
from langchain.messages import RemoveMessage
from langgraph.graph.message import REMOVE_ALL_MESSAGES
from langgraph.checkpoint.memory import InMemorySaver
from langchain.agents import create_agent, AgentState
from langchain.agents.middleware import before_model
from langgraph.runtime import Runtime
from langchain_core.runnables import RunnableConfig
from typing import Any

@before_model
def trim_messages(state: AgentState, runtime: Runtime) -> dict[str, Any] | None:
    """Keep only the last few messages to fit context window."""
    messages = state["messages"]

    if len(messages) <= 3:
        return None  # No changes needed

    first_msg = messages[0]
    recent_messages = messages[-3:] if len(messages) % 2 == 0 else messages[-4:]
    new_messages = [first_msg] + recent_messages

    return {
        "messages": [
            RemoveMessage(id=REMOVE_ALL_MESSAGES),
            *new_messages
        ]
    }

agent = create_agent(
    "gpt-6.1-sol",
    tools=[...],
    middleware=[trim_messages],
    checkpointer=InMemorySaver(),
)
```
**Delete Messages:**
Useful when you want to remove specific messages or clear the entire message history

To remove specific messages:
```python
from langchain.messages import RemoveMessage  

def delete_messages(state):
    messages = state["messages"]
    if len(messages) > 2:
        # remove the earliest two messages
        return {"messages": [RemoveMessage(id=m.id) for m in messages[:2]]}
```

To remove all messages:

```python
from langgraph.graph.message import REMOVE_ALL_MESSAGES  

def delete_messages(state):
    return {"messages": [RemoveMessage(id=REMOVE_ALL_MESSAGES)]}
```

**Summarizing messages:**
Trimming or removing messages can drop useful context from the history. Summarizing older messages with a chat model avoids that loss while keeping the prompt compact.

To summarize message history in an agent, use the built-in `SummarizationMiddleware`:

```python
agent = create_agent(
    model="gpt-6.1-sol",
    tools=[your_weather_tool, your_calculator_tool],
    middleware=[
        SummarizationMiddleware(
            model="gpt-5.4-mini",
            trigger=("tokens", 4000),
            keep=("messages", 20),
        ),
    ],
)
```

**Accessing Short term memory:**
1. using tools
2. using prompts
3. using `@before_model`
4. using `@after_model`

**using tools** (read & write)

Access short term memory (state) in a tool using the runtime parameter (typed as ToolRuntime)

```python
class CustomState(AgentState):
    user_id: str

@tool
def get_user_info(runtime: ToolRuntime) -> str:
    """Look up user info."""
    user_id = runtime.state["user_id"]
    return "User is John Smith" if user_id == "user_123" else "Unknown user"

@tool
def update_user_info(runtime: ToolRuntime[CustomContext, CustomState],) -> Command:
    """Look up and update user info."""
    user_id = runtime.context.user_id
    name = "John Smith" if user_id == "user_123" else "Unknown user"
    return Command(update={
        "user_name": name,
        # update the message history
        "messages": [
            ToolMessage(
                "Successfully looked up user information",
                tool_call_id=runtime.tool_call_id
            )
        ]
    })

agent = create_agent(
    model="gpt-5-nano",
    tools=[get_user_info],
    state_schema=CustomState,
)

result = agent.invoke({
    "messages": "look up user information",
    "user_id": "user_123"
})
```

**using prompts** 

Access short term memory (state) in middleware to create dynamic prompts based on conversation history or custom state fields

> [!IMPORTANT]
> We can access memory only through context (ex: **request.runtime.context["user_name"]**)

```python
from langchain.agents.middleware import dynamic_prompt, ModelRequest

class CustomContext(TypedDict):
    user_name: str

@dynamic_prompt
def dynamic_system_prompt(request: ModelRequest) -> str:
    user_name = request.runtime.context["user_name"]
    system_prompt = f"You are a helpful assistant. Address the user as {user_name}."
    return system_prompt

agent = create_agent(
    model="gpt-5-nano",
    tools=[get_weather],
    middleware=[dynamic_system_prompt],
    context_schema=CustomContext,
)
```

**using `@before_model`**

Access short term memory (state) in @before_model middleware via `AgentState` to process messages before model calls.
```python
@before_model
def trim_messages(state: AgentState, runtime: Runtime) -> dict[str, Any] | None:
    """Keep only the last few messages to fit context window."""
    messages = state["messages"]
    return {
        "messages": [
            RemoveMessage(id=REMOVE_ALL_MESSAGES),
            *new_messages
        ]
    }
agent = create_agent(
    "gpt-5-nano",
    tools=[],
    middleware=[trim_messages],
    checkpointer=InMemorySaver()
)
```
**using `@after_model`**

Access short term memory (state) in @after_model middleware via `AgentState` to process messages before model calls.
```python
@after_model
def trim_messages(state: AgentState, runtime: Runtime) -> dict[str, Any] | None:
    """Keep only the last few messages to fit context window."""
    messages = state["messages"]
    return {
        "messages": [
            RemoveMessage(id=REMOVE_ALL_MESSAGES),
            *new_messages
        ]
    }
agent = create_agent(
    "gpt-5-nano",
    tools=[],
    middleware=[trim_messages],
    checkpointer=InMemorySaver()
)
```
