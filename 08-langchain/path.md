
## LangChain Learning Path

### Phase 1: Foundations & Core Primitives (`langchain-core`)
- [ ] **1. Introduction to the LangChain Framework** — Ecosystem overview (`langchain-core`, `langchain`, `langgraph`, `langsmith`) and architecture.
- [ ] **2. Building Blocks & Core Modules** — `Runnable` interface, model wrappers, prompts, and parsers.
- [ ] **3. Models & Model Configuration** — Initializing chat models (`init_chat_model`), temperature, max tokens, rate limiting, and fallbacks.
- [ ] **4. Messages & Multimodal Inputs** — `SystemMessage`, `HumanMessage`, `AIMessage`, `ToolMessage`, and passing images/audio/files.
- [ ] **5. Prompts & System Prompts** — `ChatPromptTemplate`, `MessagesPlaceholder`, dynamic prompt variables, and system instructions.

### Phase 2: Composition & Structured Data
- [ ] **6. Chains (LCEL)** — LangChain Expression Language (`|` pipe operator), `RunnableParallel`, `RunnablePassthrough`, and `RunnableLambda`.
- [ ] **7. Output Parsers** — `StrOutputParser`, `JsonOutputParser`, `PydanticOutputParser` and legacy parsing patterns.
- [ ] **8. Structured Output** — Enforcing schemas with `.with_structured_output()` using Pydantic models and TypedDicts.
- [ ] **9. Streaming Model Responses** — Synchronous and asynchronous streaming (`.stream()`, `.astream()`, and `.astream_events()`).

### Phase 3: Agents, Tools & State
- [ ] **10. Tools in LangChain** — Defining custom tools with `@tool`, Pydantic input schemas, and handling `ToolMessage` outputs.
- [ ] **11. Creating & Invoking Agents** — Building tool-calling loops with `create_agent` and handling agent execution steps.
- [ ] **12. State, Context & Short-Term Memory** — Managing conversation state, runtime context injection, and checkpointers (`InMemorySaver`).
- [ ] **13. Managing Long Conversations** — Message trimming (`trim_messages`), summarization buffers, and context window management.

### Phase 4: Production Agent Patterns
- [ ] **14. Middleware & Guardrails** — Intercepting model/tool calls for logging, retries, PII redaction, and rate limits.
- [ ] **15. Human-in-the-Loop (HITL)** — Pausing execution with `interrupt()`, approving/editing tool calls, and resuming state.
- [ ] **16. Dynamic Agents** — Runtime model routing, dynamic prompt/tool selection based on user state or context.
- [ ] **17. Multi-Agent Systems** — Supervisor patterns, sub-agents as tools, handoffs, and state sharing across agents.
- [ ] **18. AgentChat UI** — Connecting your agent backend to a streaming chat interface with tool-call and interrupt visualization.

### Phase 5: Data Ingestion, Retrieval & External Integrations
- [ ] **19. Document Loaders & Text Splitters** — Loading PDFs, web pages, and structured files, and chunking text with recursive/semantic splitters.
- [ ] **20. Embeddings, Vector Stores & Retrievers** — Generating embeddings, indexing documents in local vector stores (Chroma/Qdrant), and configuring similarity/MMR retrievers.
- [ ] **21. Agentic RAG & Tool-Based Retrieval** — Exposing retrievers as agent tools, query rewriting, and grounding responses with citations.
- [ ] **22. Model Context Protocol (MCP) Integrations** — Connecting LangChain agents to external MCP servers and reusable tool ecosystems.
- [ ] **23. Long-Term Memory (Cross-Thread Persistence)** — Storing and retrieving user facts, preferences, and semantic memories across separate sessions using persistent stores.

### Phase 6: Reliability, Scale & Observability
- [ ] **24. Async Execution & Batch Concurrency** — Running high-throughput pipelines with `ainvoke()`, `abatch()`, `astream()`, and concurrency limits.
- [ ] **25. Error Handling, Retries & Model Fallbacks** — Configuring `.with_retry()`, `.with_fallbacks()`, and graceful tool error recovery.
- [ ] **26. Observability & Tracing** — Inspecting multi-step agent runs, token usage, latency bottlenecks, and tool payloads with LangSmith/OpenTelemetry.
- [ ] **27. Evaluation & Guardrail Testing** — Building test datasets, running LLM-as-a-judge evaluators, and regression-testing agent trajectories.

1. Introduction to langchain framework
2. Building blocks of langchain
3. Core Modules in Langchain
4. Models & Model Config
5. Prompts
6. Chain (LCEL)
7. Output Parsers
8. Structured Output
9. Creating/Invoking agent in Langchain
10. Modules in langchain (LLM model wrappers)
11. Agents executor
12. Messages in Langchain
13. Multi Modal messages in Langchain
14. System Prompts in Langchain
15. Tools in Langchain
16. Short term Memory in langchain
17. Context
18. state
19. Streaming data From model response
20. Multi Agent systems
21. Middlewares
22. HumanIn Loop
23. Managing Long Conversations
24. Dynamic Agents
25. AgentChat UI
