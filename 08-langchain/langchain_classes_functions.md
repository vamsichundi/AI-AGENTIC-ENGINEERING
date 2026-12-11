## LangChain & LangGraph Frequently Used Classes, Functions, and Types

### `langchain.chat_models`
- `init_chat_model` — Instantiates a chat model from a provider/model identifier.

### `langchain_openai`
- `ChatOpenAI` — Chat model wrapper for OpenAI models.

### `langchain.agents`
- `create_agent` — Creates an agent with a model, tools, middleware, checkpointer, and structured output config.
- `AgentState` — Default state definition carrying messages and agent state.

### `langchain.agents.middleware`
- `AgentMiddleware` — Base class for creating custom class-based agent middleware with hooks and state extensions.
- `AgentState` — Default agent state schema type re-exported for middleware hooks and state typing.
- `hook_config` — Decorator for attaching execution and routing configuration (such as jump/end targets) to middleware hook methods.
- `SummarizationMiddleware` — Summarizes older conversation history when token or message thresholds are reached while keeping recent context.
- `HumanInTheLoopMiddleware` — Pauses agent execution for human approval, editing, or rejection before running selected tools.
- `ToolErrorMiddleware` — Catches tool execution exceptions and converts them into error messages the model can recover from.
- `ToolRetryMiddleware` — Retries failed tool calls using configurable retry counts and exponential backoff.
- `ModelRetryMiddleware` — Retries failed model calls using configurable retry counts and exponential backoff.
- `ModelFallbackMiddleware` — Falls back to alternative models when the primary model fails or raises an error.
- `ModelRefusalMiddleware` — Raises `ModelRefusalError` when a model refuses a request instead of treating it as a normal response.
- `ModelCallLimitMiddleware` — Caps model calls per run or thread to prevent loops and control cost.
- `ToolCallLimitMiddleware` — Caps tool calls globally or per tool across a run or thread.
- `PIIMiddleware` — Detects and handles PII in messages using strategies such as redaction, masking, or hashing.
- `TodoListMiddleware` — Adds task planning and tracking support for multi-step agent execution.
- `LLMToolSelectorMiddleware` — Uses a model to filter or rank relevant tools before invoking the main model.
- `ModelChoice` — Represents a model selection option used in routing middleware.
- `ModelRouterMiddleware` — Dynamically routes model requests across candidate models.
- `AutoModeMiddleware` — Automatically toggles or manages execution mode behavior during agent runs.
- `ProviderToolSearchMiddleware` — Enables provider-side tool search/discovery for large toolsets.
- `ShellToolMiddleware` — Provides shell/command execution tool support with safety controls.
- `LLMToolEmulator` — Emulates tool execution with an LLM for testing or simulated runs.
- `dynamic_prompt` — Decorator for building prompts dynamically per model request.
- `ModelRequest` — Request object containing model inputs, messages, tools, and runtime context.
- `ModelResponse` — Response object returned from a model invocation or wrap handler.
- `before_model` — Decorator for running hook logic before each model call.
- `after_model` — Decorator for running hook logic after each model response.
- `wrap_model_call` — Decorator for intercepting, modifying, retrying, or handling errors around model calls.
- `wrap_tool_call` — Decorator for intercepting, modifying, retrying, or handling errors around tool calls.

### `langchain.agents.structured_output`
- `ProviderStrategy` — Uses native provider schema enforcement for structured responses.
- `ToolStrategy` — Extracts structured output via tool calling.
- `StructuredOutputValidationError` — Raised when structured output fails validation.
- `MultipleStructuredOutputsError` — Raised when multiple structured outputs are returned unexpectedly.

### `langchain.mcp`
- `MCPAdapter` — Adapts Model Context Protocol (MCP) servers/tools for use within LangChain workflows and agents.

### `langchain.messages`
- `AIMessage` — Message representing a response produced by a chat model.
- `AnyMessage` — Union or base type annotation covering standard chat message types in state and handlers.
- `HumanMessage` — Message representing input from a human user.
- `RemoveMessage` — Removes specific messages from state history by message ID.
- `SystemMessage` — Message setting system instructions or persona context for a model.
- `ToolMessage` — Message representing the result or error output returned from a tool call.

### `langchain.tools`
- `tool` — Decorator (`@tool`) for exposing a Python function as an agent tool.
- `ToolRuntime` — Runtime parameter injected into tools for accessing state, store, config, and stream capabilities.

### `langchain.tools.tool_node`
- `ToolCallRequest` — Request object passed into tool-wrapping or tool-execution handlers with tool call details.

### `langchain_core.exceptions`
- `ModelRefusalError` — Exception raised when a model refuses to fulfill a request.

### `langchain_core.output_parsers`
- `PydanticOutputParser` — Parses LLM output into a Pydantic model and formats prompt instructions.

### `langchain_core.prompts`
- `ChatPromptTemplate` — Constructs multi-role chat prompts with template variables.

### `langchain_core.runnables`
- `Runnable` — Base interface for composable LangChain units supporting `invoke`, `ainvoke`, `stream`, `astream`, and `batch`.
- `RunnableConfig` — Execution config dictionary (e.g., `thread_id`, callbacks, tags, metadata).

### `langchain_core.utils.uuid`
- `uuid7` — Generates a time-ordered UUIDv7 identifier.

### `langchain_classic.output_parsers`
- `OutputFixingParser` — Retries parsing by asking a model to fix invalid output formatting.

### `langchain_typesafe`
- `TypeSafeClassifier` — Type-safe classifier integration for categorizing inputs or outputs.

### `langgraph.graph`
- `START` — Entry point sentinel node in a LangGraph `StateGraph`.
- `StateGraph` — Graph builder defining typed state, nodes, and edges for agent or workflow execution.

### `langgraph.graph.message`
- `REMOVE_ALL_MESSAGES` — Sentinel value used with `RemoveMessage` to clear all messages in state.

### `langgraph.checkpoint.memory`
- `InMemorySaver` — In-memory checkpointer for thread persistence in local runs and tests.

### `langgraph.postgres.memory`
- `PostgresSaver` — PostgreSQL-backed checkpointer for persistent thread state.

### `langgraph.runtime`
- `Runtime` — Runtime context passed into nodes or middleware hooks.

### `langgraph.types`
- `Command` — Control object returned from a node or tool to update state and direct graph routing.
- `interrupt` — Pauses graph or agent execution and surfaces a payload to resume with user input.

### `collections.abc`
- `Callable`

### `dataclasses`
- `dataclass`

### `typing`
- `TypedDict`
- `Any`
- `Literal`
- `Dict`
- `Union`
- `Callable`

### `pydantic`
- `BaseModel`
- `Field`
