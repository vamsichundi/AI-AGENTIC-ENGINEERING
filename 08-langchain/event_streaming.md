## Event Streaming

Event Streaming returns a run object with typed projections, so each projection can be consumed independently instead of parsing stream-mode tuples

Event Streaming for agent-focused projections for messages, tool calls, state, and custom updates


```python
from langchain.agents import create_agent

agent = create_agent(
    model="gpt-5-nano",
    tools=[get_weather],
)

stream = agent.stream_events({
    "messages": [{"role": "user", "content": "What is the weather in SF?"}],
}, version="v3")

for message in stream.messages:
    for delta in message.text:
        print(delta, end="", flush=True)

final_state = stream.output
```

```python
  stream.messages - Model message streams, one per LLM call.
    - message.text
    - message.reasoning
    - message.tool_calls
    - message.output
  stream.values - Agent state snapshots.
  stream.output - Final agent state.
  stream.subgraphs - Nested graph runs
  stream.extensions - Custom transformer projections.
  stream.tool_calls - Tool execution lifecycle, inputs, output deltas, final output, and errors


  stream = agent.stream_events(input, version="v3")

for message in stream.messages:
    for delta in message.reasoning:
        print(f"[thinking] {delta}", end="", flush=True)

    for delta in message.text:
        print(delta, end="", flush=True)
for message in stream.messages:
    for chunk in message.tool_calls:
        print(f"tool call chunk: {chunk}")

    finalized = message.tool_calls.get()
    if finalized:
        print(f"finalized tool calls: {finalized}")

for call in stream.tool_calls:
    print(f"{call.tool_name}({call.input})")
    for delta in call.output_deltas:
        print(delta, end="", flush=True)
    print(call.output, call.error)
```
