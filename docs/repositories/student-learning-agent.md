# Student Learning Agent — Source-Backed Project Record

## Identity and attribution
- **Repository:** https://github.com/AliShah1029384756/student-learning-agent
- **Type:** Personal EdTech / AI learning-assistant prototype.
- **Domain:** Education technology, AI integration and student support.
- **Attribution:** Personal repository; exact commit-level authorship has not been audited.
- **Status:** Source inspected; local runtime and deployment are not verified.
- **Related work:** Shares an agent/tool architecture with Personal AI Agent but has a distinct student-learning audience and Gradio web interface.

## Product summary
A student-focused AI assistant intended to answer learning questions, explain computer-science concepts, suggest project ideas and learning paths, and provide access to web/Wikipedia search and simple computational tools.

## Source-confirmed capabilities
- LangGraph ReAct agent using a Groq chat model.
- Student-focused system prompt.
- DuckDuckGo web search and Wikipedia search.
- AST-based calculator with a restricted set of arithmetic operators and math functions.
- Time lookup using Python `zoneinfo`, defaulting to `Asia/Karachi`.
- Python snippet execution using a restricted builtins dictionary.
- Gradio Blocks chat interface with send, enter-to-submit and clear controls.
- Per-conversation thread identifier passed to LangGraph checkpointer.
- CLI entry point in addition to the Gradio web UI.
- Environment configuration through `GROQ_API_KEY` and optional model selection.

These findings come from repository README and inspected source; they do not verify a working deployed service.

## Technology inventory
| Area | Confirmed source evidence |
|---|---|
| Language/runtime | Python |
| Agent orchestration | LangGraph |
| LLM provider | Groq via `langchain-groq` |
| Agent/tool framework | LangChain, `langchain-core`, `langchain-community` |
| Web UI | Gradio |
| Search | DuckDuckGo integration and Wikipedia API wrapper |
| Calculation | Python AST, `operator`, `math` |
| Time zones | Python `zoneinfo` |
| Configuration | `python-dotenv` |
| Memory | LangGraph `MemorySaver` |
| Browser preview | Portfolio sample-data preview; not connected to this Python backend |

## Architecture
`app.py` creates the agent at startup and exposes a Gradio chat UI. Each chat receives a thread ID used in LangGraph configuration. `agent/graph.py` initializes the Groq model, tools and in-memory checkpointer. The CLI is provided through `main.py`.

## Security, privacy and limitations
- Keep Groq credentials in local environment configuration or deployment secrets; never commit a real key.
- The restricted-builtins Python executor is not a proven secure sandbox. Do not accept arbitrary untrusted code without a hardened execution boundary.
- The in-memory checkpointer is not durable storage; restarting the process may lose conversation state.
- Gradio UI and model calls require a running Python service and external Groq access.
- README describes Hugging Face Spaces as a possible deployment route, but no live deployment was confirmed in the inspected repository.
- The portfolio browser preview is a separate sample-data presentation, not a live backend connection.
- No account system, database-backed memory or production multi-tenant isolation was identified.

## Verification status
- **Completed:** README, tracked file tree, agent graph, tools, Gradio app and requirements inspected.
- **Pending:** dependency installation, local Gradio launch, Groq integration, per-tool tests, session isolation, executor security review, error handling and deployment verification.
- **Not claimed:** live hosting, production readiness, secure code sandbox or durable memory.

## Portfolio positioning
A distinct EdTech-oriented AI assistant prototype. It demonstrates agent orchestration, tool integration and a Python web interface; keep the scope and runtime status separate from Personal AI Agent.

## Relationships
- Related but distinct: [Personal AI Agent](personal-ai-agent.md).
- Intended to connect with educational hubs through a live URL, but no verified live service URL is recorded.
