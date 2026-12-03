# Custom Middlewares

Middleware provides two styles of hooks to intercept agent execution:
1. **Node Style Hooks** - Run sequentially at specific execution points. Use for logging, validation, and state updates
    
    | Hook | When it runs |
    | --- | --- |
    | `before_agent` | Before agent starts (once per invocation) |
    | `before_model` | Before each model call |
    | `after_model` | After each model response |
    | `after_agent` | After agent completes (once per invocation) |
    
2. **Wrap Style Hooks** - run around each call
    | Hook | When it runs |
    | --- | --- |
    | `wrap_model_call` | Around each model call |
    | `wrap_tool_call` | Around each tool call |
   
