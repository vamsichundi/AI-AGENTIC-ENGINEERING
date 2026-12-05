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
