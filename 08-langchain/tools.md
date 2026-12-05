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
