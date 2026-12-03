# Middleware Overview

## Index

1. [Middleware Overview](#middleware-overview)
2. [Prebuilt Middleware](#prebuilt-middleware)
   - [Core Prebuilt Middleware Reference](#core-prebuilt-middleware-reference)
   - [Additional Middleware](#additional-middleware)
3. [Implementation Examples](#implementation-examples)
   - [Tool Execution & Limits](#tool-execution--limits)
     - [`ToolErrorMiddleware`](#toolerrormiddleware)
     - [`ToolRetryMiddleware`](#toolretrymiddleware)
     - [`ToolCallLimitMiddleware`](#toolcalllimitmiddleware)
   - [Model Resilience, Limits & Refusals](#model-resilience-limits--refusals)
     - [`ModelFallbackMiddleware`](#modelfallbackmiddleware)
     - [`ModelRetryMiddleware`](#modelretrymiddleware)
     - [`ModelCallLimitMiddleware`](#modelcalllimitmiddleware)
     - [`ModelFallbackMiddleware` and `ModelRefusalMiddleware`](#modelfallbackmiddleware-and-modelrefusalmiddleware)
   - [Context, Planning & Tool Selection](#context-planning--tool-selection)
     - [`SummarizationMiddleware`](#summarizationmiddleware)
     - [`TodoListMiddleware`](#todolistmiddleware)
     - [`LLMToolSelectorMiddleware`](#llmtoolselectormiddleware)
   - [Human Oversight & PII Safety](#human-oversight--pii-safety)
     - [`HumanInTheLoopMiddleware`](#humanintheloopmiddleware)
     - [`PIIMiddleware`](#piimiddleware)
     - [`PIIMiddleware` (Custom SSN Detector)](#piimiddleware-custom-ssn-detector)

# Middleware Overview

Middleware provides a way to more tightly control what happens inside the agent. It is useful for the following:

- **Observability:** Tracking agent behavior with logging, analytics, and debugging.
- **Transformation:** Modifying prompts, tool selection, and output formatting.
- **Control Flow:** Adding retries, fallbacks, and early termination logic.
- **Safety & Governance:** Applying rate limits, guardrails, and PII detection.


Middleware exposes hooks before and after each of those steps:
<img width="500" height="560" alt="image" src="https://github.com/user-attachments/assets/c5b77af6-fe08-482c-a898-0cc4406466c1" />

# Prebuilt Middleware

LangChain provides prebuilt middleware for common use cases. Each middleware is production-ready and configurable for your specific needs.

Example: 

```python
from langchain.agents.middleware import ToolErrorMiddleware, ToolCallRequest
```

| Key | Name | Description |
| ---- | --- | --- |
| Tool Error | `ToolErrorMiddleware` | Catch exceptions raised during tool execution and convert them into errors that the model can see and recover instead of halting the agent run. |
| Tool Retry | `ToolRetryMiddleware` | Automatically retry failed tool calls with configurable exponential backoff |
|.Tool Call Limit | `ToolCallLimitMiddleware` | Control agent execution by limiting the number of tool calls, either globally across all tools or for specific tools. |
| Modal Fallback | `ModelFallbackMiddleware` | Automatically fallback to alternative models when the primary model fails |
| Modal Retry | `ModelRetryMiddleware` | Automatically retry failed model calls with configurable exponential backoff. |
| Modal Call Limit | `ModelCallLimitMiddleware` | Limit the number of model calls to prevent infinite loops or excessive costs |
| Modal Refusal | `ModelRefusalMiddleware` | Raise ModelRefusalError when the model refuses, instead of returning the refusal as the agent’s final answer. Providers report a refusal, such as a safety-policy refusal, as a successful response, so without this middleware the agent run ends as if it succeeded |
| Summarization | `SummarizationMiddleware` | Automatically summarize conversation history when approaching token limits, preserving recent messages while compressing older context |
| Human-in-the-loop | `HumanInTheLoopMiddleware` | Pause agent execution for human approval, editing, or rejection of tool calls before they execute ( requires a checkpointer to maintain state across interruptions.)|
| To-Do list | `TodoListMiddleware` | Equip agents with task planning and tracking capabilities for complex multi-step tasks |
| LLM Tool Selector | `LLMToolSelectorMiddleware` | Use an LLM to intelligently select relevant tools before calling the main model. |
| LLM Tool Emulator | `LLMToolEmulatorMiddleware` | Emulate tool execution using an LLM for testing purposes, replacing actual tool calls |
| PII Detection | `PIIMiddleware` | Detect and handle Personally Identifiable Information (PII) in conversations using configurable strategies |


We have other middlewares 

| Key | Name |
| ---- | --- | 
| Model router | `ModelRouterMiddleware` | 
| Auto Mode | `AutoModeMiddleware` |
| Shell tool | `ShellToolMiddleware` |
| File System | `FileSystemMiddleware` |
| File Search | `FileSearchMiddleware` |
| Sub agent | `SubagentMiddleware` |
| Provider Tool Search | `ProviderToolSearch` |

### `ToolErrorMiddleware`

```python
def on_error(exc: Exception, request: ToolCallRequest) -> str | None:
    if isinstance(exc, ValueError):
        return f"`{request.tool_call['name']}` failed with {type(exc).__name__}."
    # propagate everything else


agent = create_agent(
    model="gpt-6.1-sol",
    tools=[your_tools],
    middleware=[ToolErrorMiddleware(on_error)],
)
```

### `ToolRetryMiddleware`

```python
agent = create_agent(
    model="gpt-6.1-sol",
    tools=[search_tool, database_tool],
    middleware=[
        ToolRetryMiddleware(
            max_retries=3,
            backoff_factor=2.0,
            initial_delay=1.0,
        ),
    ],
)
```

### `ToolCallLimitMiddleware`

```python

agent = create_agent(
    model="gpt-6.1-sol",
    tools=[search_tool, database_tool],
    middleware=[
        # Global limit
        ToolCallLimitMiddleware(thread_limit=20, run_limit=10),
        # Tool-specific limit
        ToolCallLimitMiddleware(
            tool_name="search",
            thread_limit=5,
            run_limit=3,
        ),
    ],
)
```

### `ModelFallbackMiddleware`

```python
agent = create_agent(
    model="gpt-6.1-sol",
    tools=[],
    middleware=[
        ModelFallbackMiddleware(
            "gpt-5.4-mini",
            "claude-sonnet-4-6",
        ),
    ],
)
```

### `ModelRetryMiddleware`

```python
agent = create_agent(
    model="gpt-6.1-sol",
    tools=[search_tool, database_tool],
    middleware=[
        ModelRetryMiddleware(
            max_retries=3,
            backoff_factor=2.0,
            initial_delay=1.0,
        ),
    ],
)
```

### `ModelCallLimitMiddleware`

```python
agent = create_agent(
    model="gpt-6.1-sol",
    checkpointer=InMemorySaver(),  # Required for thread limiting
    tools=[],
    middleware=[
        ModelCallLimitMiddleware(
            thread_limit=10,
            run_limit=5,
            exit_behavior="end",
        ),
    ],
)
```

### `ModelFallbackMiddleware` and `ModelRefusalMiddleware`

```python
agent = create_agent(
    model="claude-sonnet-5-5",
    tools=[],
    middleware=[
        ModelFallbackMiddleware("gpt-6.1-sol"),
        ModelRefusalMiddleware(),
    ],
)
```
List ModelRefusalMiddleware after ModelFallbackMiddleware so the fallback catches the error and retries on the next model. ModelRetryMiddleware does not retry refusals

**Handling a refusal** 
- Catch the error and continue
    ```python
    try:
      agent.invoke({"messages": [{"role": "user", "content": "..."}]}, config)
    except ModelRefusalError as error:
      print(error)  # Tell the user the request was refused
    ```
- Fall back to another model
- Reply to the user after fallback
   To reply to the user instead of failing the run when every model refuses, add a middleware before ModelFallbackMiddleware that catches the error:
  ```python
      @wrap_model_call
      def reply_on_refusal(request: ModelRequest, handler: Callable[[ModelRequest], ModelResponse],) -> ModelResponse:
        try:
            return handler(request)
        except ModelRefusalError:
            # Every model refused: reply to the user instead of failing the run
            return ModelResponse(result=[AIMessage("I cannot help with that request.")])
    
    
      agent = create_agent(
            model="claude-sonnet-5-5",
            tools=[],
            middleware=[
                reply_on_refusal,
                ModelFallbackMiddleware("gpt-6.1-sol"),
                ModelRefusalMiddleware(),
            ],
      )
  ```
- Write custom handling

### `SummarizationMiddleware`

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

### `HumanInTheLoopMiddleware`

```python
def your_read_email_tool(email_id: str) -> str:
    """Mock function to read an email by its ID."""
    return f"Email content for ID: {email_id}"

def your_send_email_tool(recipient: str, subject: str, body: str) -> str:
    """Mock function to send an email."""
    return f"Email sent to {recipient} with subject '{subject}'"

agent = create_agent(
    model="gpt-6.1-sol",
    tools=[your_read_email_tool, your_send_email_tool],
    checkpointer=InMemorySaver(),
    middleware=[
        HumanInTheLoopMiddleware(
            interrupt_on={
                "your_send_email_tool": {
                    "allowed_decisions": ["approve", "edit", "reject"],
                },
                "your_read_email_tool": False,
            }
        ),
    ],
)
```

### `TodoListMiddleware`

```python
agent = create_agent(
    model="gpt-6.1-sol",
    tools=[read_file, write_file, run_tests],
    middleware=[TodoListMiddleware()],
)
```

### `LLMToolSelectorMiddleware`

```python
agent = create_agent(
    model="gpt-6.1-sol",
    tools=[tool1, tool2, tool3, tool4, tool5, ...],
    middleware=[
        LLMToolSelectorMiddleware(
            model="gpt-5.4-mini",
            max_tools=3,
            always_include=["search"],
        ),
    ],
)
```

### `PIIMiddleware`

```python
agent = create_agent(
    model="gpt-6.1-sol",
    tools=[],
    middleware=[
        PIIMiddleware("email", strategy="redact", apply_to_input=True),
        PIIMiddleware("credit_card", strategy="mask", apply_to_input=True),
    ],
)
```
### `PIIMiddleware` (Custom SSN Detector)

```python
def detect_ssn(content: str) -> list[PIIMatch]:
    """Detect SSNs with validation."""
    matches: list[PIIMatch] = []
    pattern = r"\d{3}-\d{2}-\d{4}"
    for match in re.finditer(pattern, content):
        ssn = match.group(0)
        # Validate: first 3 digits shouldn't be 000, 666, or 900-999
        first_three = int(ssn[:3])
        if first_three not in [0, 666] and not (900 <= first_three <= 999):
            matches.append({
                "type": "ssn",
                "value": ssn,
                "start": match.start(),
                "end": match.end(),
            })
    return matches

agent3 = create_agent(
    model="gpt-6.1-sol",
    tools=[],
    middleware=[
        PIIMiddleware(
            "ssn",
            detector=detect_ssn,
            strategy="hash",
        ),
    ],
)
```
