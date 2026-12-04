# LangChain Python Packages Reference

Almost every package below is developed and maintained by LangChain. The only exception is `tavily`, which is a third-party provider SDK.

## Outline

1. [`langchain-core` — Base abstractions](#1-langchain-core--base-abstractions)
2. [`langchain` — Main v1 package](#2-langchain--main-v1-package)
3. [`langchain-classic` — Legacy code](#3-langchain-classic--legacy-code)
4. [`langchain-community` — Community integrations](#4-langchain-community--community-integrations)
5. [LangGraph packages](#5-langgraph-packages)
6. [Partner and integration packages](#6-partner-and-integration-packages)
7. [Deep Agents packages](#7-deep-agents-packages)
8. [LangSmith SDK](#8-langsmith-sdk)
9. [Not developed by LangChain](#not-developed-by-langchain)
10. [References](#references)

---

## 1. `langchain-core` — Base abstractions

The foundational package with base interfaces and core abstractions.

- `langchain_core.prompts`
- `langchain_core.messages`
- `langchain_core.output_parsers`
- `langchain_core.exceptions`
- `langchain_core.tools`
- `langchain_core.embeddings`
- `langchain_core.documents`
- `langchain_core.runnables`
- `langchain_core.utils.function_calling`

## 2. `langchain` — Main v1 package

Focused on agents, messages, tools, chat models, and embeddings. `langchain.messages` and `langchain.tools` are re-exported from `langchain-core`.

- `langchain.agents`
  - `langchain.agents.middleware`
  - `langchain.agents.structured_output`
- `langchain.chat_models`
- `langchain.messages`
- `langchain.tools`

## 3. `langchain-classic` — Legacy code

Where legacy chains, retrievers, indexes, and `AgentExecutor` moved in v1.

```bash
pip install langchain-classic
```

- `langchain_classic.agents` — `AgentExecutor`, `create_tool_calling_agent`

## 4. `langchain-community` — Community integrations

- `langchain_community.utilities`

## 5. LangGraph packages

- `langgraph.types`
- `langgraph.runtime`
- `langgraph.checkpoint.memory` (from the `langgraph-checkpoint` package)
- `langgraph.graph.message` (`REMOVE_ALL_MESSAGES`)
- `langgraph.prebuilt` (`langgraph-prebuilt`) — high-level APIs for creating and running agents and tools
- `langgraph.checkpoint.postgres` (`langgraph-checkpoint-postgres`) — Postgres checkpoint saver
- `langgraph.checkpoint.sqlite` (`langgraph-checkpoint-sqlite`) — SQLite checkpoint saver
- `langgraph-sdk` — Python SDK for the Agent Server API
- `langgraph-cli` — official command-line interface

## 6. Partner and integration packages

Independently versioned integration packages maintained by LangChain.

- `langchain_openai` (`langchain-openai`) — OpenAI integrations
- `langchain_anthropic` (`langchain-anthropic`) — Anthropic integrations
- `langchain_google_genai` (`langchain-google-genai`) — Google Generative AI integrations
- `langchain_mcp_adapters` (`langchain_mcp_adapters.client`)
  - Superseded as of `langchain>=1.4.0` by the built-in `langchain.mcp` namespace with `MCPAdapter`:

    ```bash
    pip install "langchain[mcp]"
    ```
- `langchain-text-splitters` — text splitting utilities

## 7. Deep Agents packages

- `deepagents` — core framework for building deep agents with planning, filesystem, and subagent capabilities

## 8. LangSmith SDK

- `langsmith` — tracing and observability SDK for LangSmith

## Not developed by LangChain

- `tavily` — the Tavily search provider's own SDK; LangChain provides separate integration packages to use it

## References

- [LangChain v1 migration guide](https://docs.langchain.com/oss/python/migrate/langchain-v1)
- [Contributing code — repository structure](https://docs.langchain.com/oss/python/contributing/code#repository-structure)
- [Versioning](https://docs.langchain.com/oss/python/versioning)
- [Model Context Protocol (MCP)](https://docs.langchain.com/oss/python/langchain/mcp)
