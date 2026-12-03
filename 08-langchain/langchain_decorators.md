## Langchain Decorators (Frequently used)

```python

from dataclasses import dataclass

from langchain.tools import tool
from langchain.agents.middleware import
      before_model,
      after_model,
      before_agent,
      after_agent,
      wrap_model_call,
      wrap_tool_call,
      dynamic_prompt
```

- `@tool`
- `@dataclass`
- `@before_model`
- `@after_model`
- `@before_agent`
- `@after_agent`
- `@wrap_model_call`
- `@wrap_tool_call`
- `@dynamic_prompt`
