# LangChain Python Packages Reference

Almost every package below is developed and maintained by LangChain. The only exception is `tavily`, which is a third-party provider SDK.

## Outline

1. [`langchain-core` — Base abstractions](#1-langchain-core--base-abstractions)
2. [`langchain` — Main v1 package](#2-langchain--main-v1-package)
3. [`langchain-classic` — Legacy code](#3-langchain-classic--legacy-code)
4. [`langchain-community` — Community integrations](#4-langchain-community--community-integrations)
5. [LangGraph packages](#5-langgraph-packages)
6. [Partner and integration packages](#6-partner-and-integration-packages)
7. [Not developed by LangChain](#not-developed-by-langchain)
8. [References](#references)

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
