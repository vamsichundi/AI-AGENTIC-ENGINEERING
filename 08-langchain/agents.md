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
## Configuring the Agent Harness

<img width="750" height="360" alt="image" src="https://github.com/user-attachments/assets/5e79b3b5-c420-4c90-a820-dd941031875d" />


**Naming Agent**: 

use an identifier for the agent. This is especially useful when embedding the agent as a subgraph in multi-agent systems

**Execution Environment**:
The execution environment gives 
- the agent a workspace:
- tools it can call,
- a filesystem for reading and writing files across turns, and
- code execution for running scripts or
- shell commands
  
**Context Management**:
Every model call has a fixed context window. As an agent runs, that window fills with accumulating history, tool results, and intermediate steps

- `Summarization` compresses history before overflow hits;
- `memory` loads persistent instructions at startup so knowledge carries across sessions;
- `skills` surface domain knowledge on demand rather than loading everything upfront.

```python
from deepagents.backends import StateBackend
from deepagents.middleware import FilesystemMiddleware, MemoryMiddleware, SkillsMiddleware, SummarizationMiddleware

backend = StateBackend()
model = "openai:gpt-6.1-sol"

agent = create_agent(
    model=model,
    tools=[search],
    middleware=[
        FilesystemMiddleware(backend=backend),
        SummarizationMiddleware(model=model, backend=backend),
        MemoryMiddleware(backend=backend, sources=["./AGENTS.md"]),
        SkillsMiddleware(backend=backend, sources=["./skills/"]),
    ],
)
```
**Delegation**:(Planning & Subagents):
Complex tasks often exceed what one context window can handle. Delegation lets the main agent break work into pieces, hand them to subagents that each run in their own isolated context

```python
@tool
def search(query: str) -> str:
    """Search for a query and return a short summary."""
    return f"Search results for: {query}"


backend = StateBackend()

agent = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[search],
    middleware=[
        FilesystemMiddleware(backend=backend),
        TodoListMiddleware(),
        SubAgentMiddleware(
            backend=backend,
            subagents=[
                {
                    "name": "researcher",
                    "description": "Searches and returns a structured summary.",
                    "system_prompt": "Use the search tool to research the question and summarize key points.",
                    "tools": [search],
                    "model": "anthropic:claude-sonnet-4-6",
                    "middleware": [],
                }
            ],
        ),
    ],
)
```

**Steering(Human in the loop)**:

Full autonomy isn’t always appropriate. Steering lets you place humans at specific decision points—before destructive writes, expensive API calls, or anything requiring judgment—without restructuring your agent. The agent pauses and waits; a human approves, edits, or rejects; execution continue

```python
from langchain.agents import create_agent
from langchain.agents.middleware import HumanInTheLoopMiddleware
from langchain.tools import tool


@tool
def search(query: str) -> str:
    """Search for a query and return a short summary."""
    return f"Search results for: {query}"


agent = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[search],
    middleware=[HumanInTheLoopMiddleware(interrupt_on={"write_file": True})],
)
```

**Fault Tolerance**:
Agents in production encounter failures that rarely appear in development: rate limits, model timeouts, transient API errors. Fault tolerance middleware handles these at the infrastructure level 

```python
@tool
def search(query: str) -> str:
    """Search for a query and return a short summary."""
    return f"Search results for: {query}"


agent = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[search],
    middleware=[
        ModelRetryMiddleware(max_retries=3),
        ToolRetryMiddleware(max_retries=2),
    ],
)
```

**Guardrails**:
Guardrails intercept data as it flows through the agent loop, applying compliance rules or content policies 

```python
@tool
def search(query: str) -> str:
    """Search for a query and return a short summary."""
    return f"Search results for: {query}"
agent = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[search],
    middleware=[
        ModelRetryMiddleware(max_retries=3),
        ToolRetryMiddleware(max_retries=2),
    ],
)
```
