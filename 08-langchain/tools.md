## Tools

Tools are callable functions with well-defined inputs and outputs that get passed to a chat model. Tools extend what agents can do

- fetch real-time data
- execute code
- query external databases
- take actions in the world.

### Tool Properties
- **Toolname** - default by tool func name or name given in decorator
- **Tool desc** - given in decorator

```python
@tool("calculator", description="Performs arithmetic calculations. Use this for any math problems.")
def calc(expression: str) -> str:
    """Evaluate mathematical expressions."""
    return str(eval(expression))
```
We can give complex inputs info thru pydantic models (`args_schema`)

```python
  class WeatherInput(BaseModel):
      """Input for weather queries."""
      location: str = Field(description="City name or coordinates")
      units: Literal["celsius", "fahrenheit"] = Field(default="celsius", description="Temperature unit preference")
      include_forecast: bool = Field(default=False,description="Include 5-day forecast")
  
  @tool(**args_schema**=WeatherInput)
  def get_weather(location: str, units: str = "celsius", include_forecast: bool = False) -> str:
      """Get current weather and optional forecast."""
      temp = 22 if units == "celsius" else 72
      result = f"Current weather in {location}: {temp} degrees {units[0].upper()}"
      if include_forecast:
          result += "\nNext 5 days: Sunny"
      return result
```
>[!important]
>`config`, `runtime` parameter names are reserved and cannot be used as tool arguments.


## Tools accessing context

Tools can access runtime information thru `ToolRuntime` like conversation history, user data, and persistent memory and update this information from within your tools.

                         ┌────────────────────┐
                         │    ToolRuntime     │
                         └─────────┬──────────┘
                                   │
         ┌─────────────────────────┼─────────────────────────┐
         ▼                         ▼                         ▼
    ┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
    │  Memory & Data  │       │ Execution Meta  │       │     Control     │
    └────────┬────────┘       └────────┬────────┘       └────────┬────────┘
               │                         │                         │
               ├─ State (Short-term)     ├─ Execution Info         ├─ Stream Writer
               ├─ Context (Immutable)    ├─ Server Info            └─ Config (Runnable)
               └─ Store (Long-term)      └─ Tool Call ID
**Accessing/ updating state**
>[!important]
>Access context through `runtime.state`

```python
        @tool
        def test_tool_for_command(runtime: ToolRutime, language: str) -> Command:
            return Command(
                update = {
                    "preferred_language": language,
                    "messages": {
                        ToolMessage(
                            content="Hello"+ {language},
                            tool_call_id=runtime.tool_call_id
                        )
                    }
                }
            )
```
**Accessing Context**:
Context provides immutable configuration data that is passed at invocation time. 
Use it for `user IDs`, `session details`, or `application-specific` settings that shouldn’t change during a conversation.

>[!important]
>Access context through `runtime.context`

```python
        from dataclasses import dataclass
        
        from langchain.agents import create_agent
        from langchain.tools import tool, ToolRuntime
        from langchain_core.utils.uuid import uuid7
        from langchain_openai import ChatOpenAI
        from langgraph.checkpoint.memory import InMemorySaver
        
        @dataclass
        class UserContext:
            user_id: str
        
        @tool
        def get_account_info(runtime: ToolRuntime[UserContext]) -> str:
            """Get the current user's account information."""
            user_id = runtime.context.user_id
        
            if user_id in USER_DATABASE:
                user = USER_DATABASE[user_id]
                return (
                    f"Account holder: {user['name']}\n"
                    f"Type: {user['account_type']}\n"
                    f"Balance: ${user['balance']}"
                )
            return "User not found"
        
        
        model = ChatOpenAI(model="gpt-6.1-sol")
        agent = create_agent(
            model,
            tools=[get_account_info],
            context_schema=UserContext,
            checkpointer=InMemorySaver(),
            system_prompt="You are a financial assistant.",
        )
        
        thread_id = str(uuid7())
        config = {"configurable": {"thread_id": thread_id}}
        context = UserContext(user_id="user123")
        
        result = agent.invoke(
            {"messages": [{"role": "user", "content": "What's my current balance?"}]},
            config=config,
            context=context,
        )       
```

**Accessing Store**:
The `BaseStore` provides persistent storage that survives across conversations
>[!important]
>Access store through `runtime.store`

```python
    store = InMemoryStore()
    agent = create_agent(
        model,
        tools=[get_user_info, save_user_info],
        store=store
    )
    
    # First session: save user info
    agent.invoke({
        "messages": [{"role": "user", "content": "Save the following user: userid: abc123, name: Foo, age: 25, email: foo@langchain.dev"}]
    })
    
    # Second session: get user info
    agent.invoke({
        "messages": [{"role": "user", "content": "Get user info for user with id 'abc123'"}]
    })
```
**Accessing Execution and server info**
>[!important]
>Access execution and server info through `runtime.execution_info`, `runtime.server_info`

```python
@tool
def log_execution_context(runtime: ToolRuntime) -> str:
    """Log execution identity information."""
    info = runtime.execution_info
    print(f"Thread: {info.thread_id}, Run: {info.run_id}")
    print(f"Attempt: {info.node_attempt}")
    return "done"

server = runtime.server_info
    if server is not None:
        print(f"Assistant: {server.assistant_id}, Graph: {server.graph_id}")
        if server.user is not None:
            print(f"User: {server.user.identity}")
```


## Tool Execution
The return value is converted to a `ToolMessage`. We can choose different return values for your tools:
- Return a `string` for human-readable results.
- Return an object`(dict)` for structured results the model should parse.
- Return an object `(TypedDict)` for  multimodal tool results
```python
    @tool
    def capture_screenshot() -> list[dict]:
        """Capture a screenshot of the current page."""
        return [
            {"type": "text", "text": "Screenshot of the current page:"},
            {"type": "image", "url": "https://example.com/page.png"},
        ]
```

- Return a `Command` with optional message when you need to write to state

    ```python
        @tool
        def test_tool_for_command(runtime: ToolRutime, language: str) -> Command:
            return Command(
                update = {
                    "preferred_language": language,
                    "messages": {
                        ToolMessage(
                            content="Hello"+ {language},
                            tool_call_id=runtime.tool_call_id
                        )
                    }
                }
            )
    ```
- Return directly from tool call to user without going to modal

  ```python
  @tool(return_direct=True)
    def fetch_and_store_order(order_id: str, runtime: ToolRuntime) -> Command:
        """Fetch order status and store it in state."""
        status = f"Order {order_id} is shipped and will arrive in 2 days."
        return Command(
            update={
                "last_order_status": status,
                # Must include a ToolMessage so the message history stays valid
                "messages": [
                    ToolMessage(
                        content=status,
                        tool_call_id=runtime.tool_call_id,
                    )
                ],
            }
        )
  ```

  ## Tool Error handling

  Handle tool errors using LangChain agent middleware to retry failed tool calls or return custom error messages:
  
  ```python
        @wrap_tool_call
        def handle_tool_errors(
            request: ToolCallRequest,
            handler: Callable[[ToolCallRequest], ToolMessage],
        ) -> ToolMessage:
            """Convert tool exceptions into ToolMessages the model can handle."""
            try:
                return handler(request)
            except Exception as e:
                return ToolMessage(
                    content=f"Tool error: Please check your input and try again. ({e})",
                    tool_call_id=request.tool_call["id"],
                )
        
        
        agent = create_agent(
            model="openai:gpt-6.1-sol",
            tools=[],
            middleware=[handle_tool_errors],
        )
  ```
## Dynamic tool selection
With dynamic tools, the set of tools available to the agent is modified at runtime rather than defined all upfront. Dynamic tool selection enables adapting the available toolset based on authentication state, user permissions, feature flags, or conversation stage.

There are two approaches depending on whether tools are known ahead of time

- Filtering pre-registered tools
- Runtime tool registration

## Headless tools

Normal tool runs on your server (Python function, database query, API call). But some things can only be done on the user's device, not the server: reading their location, clipboard, browser storage, or camera. Your server has no access to those

Headless tools solve this. A headless tool is a tool the agent can call, but whose real work runs in the user's app, usually the browser. The agent sees a normal tool schema with a name, description, and arguments. The implementation lives on the client, where it can reach APIs the server can't, such as IndexedDB, localStorage, geolocation, the clipboard, canvas, or file pickers

```python
    @tool("geolocation_get", description="Get the user's current location from the browser.")
    def geolocation_get(runtime: ToolRuntime, save: bool = True):
        # Defer execution to the client by pausing the run.
        return interrupt({
            "type": "tool",
            "tool_call": {
                "id": runtime.tool_call_id,
                "name": "geolocation_get",
                "args": {"save": save},
            },
        })
    
    agent = create_agent(
        model="your-model",
        tools=[geolocation_get],
        checkpointer=MemorySaver(),
    )
```

```ts
import * as z from "zod";
import { tool } from "langchain";

// 1. Mirror the server's name and argument schema.
export const geolocationGet = tool({
  name: "geolocation_get",
  description: "Get the user's current location from the browser.",
  schema: z.object({ save: z.boolean().optional() }),
});

// 2. Attach the browser-only implementation.
export const geolocationGetImpl = geolocationGet.implement(async ({ save = true }) => {
  const pos = await new Promise<GeolocationPosition>((resolve, reject) =>
    navigator.geolocation.getCurrentPosition(resolve, reject),
  );
  const location = { latitude: pos.coords.latitude, longitude: pos.coords.longitude };
  if (save) localStorage.setItem("agent-memory:user_location", JSON.stringify(location));
  return location; // must be JSON-serializable
});

const stream = useStream({
  apiUrl: "http://localhost:2024",
  assistantId: "headless_tools",
  tools: [geolocationGetImpl], // the hook runs matching calls and resumes the run
});
```

Setup (done once, by you the developer)

Step 1. Declare the tool on the server (Python).
You register geolocation_get on the agent. Its body does only one thing: call interrupt() with the tool call ID, name, and arguments. The model sees it as a normal tool with a name, description, and arguments.

Step 2. Mirror the tool on the client (TypeScript).
You define a tool with the same name and argument schema (geolocation_get, save: boolean). The names must match exactly, or calls won't be handled.

Step 3. Implement it in the browser.
You attach the real logic with .implement(...). This is where navigator.geolocation is called and the result is returned as JSON.

Step 4. Pass it to useStream.
You give the implemented tool to useStream({ tools: [geolocationGetImpl] }). Now the hook knows which calls it can run.
