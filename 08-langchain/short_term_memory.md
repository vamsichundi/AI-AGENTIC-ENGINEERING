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
