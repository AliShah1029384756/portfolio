# Personal AI Agent — Source-Backed Project Record

## Identity and attribution
- **Repository:** https://github.com/AliShah1029384756/personal-ai-agent
- **Type:** Personal software project / CLI AI-agent prototype.
- **Domain:** AI integration, developer productivity and tool-using assistants.
- **Attribution:** Personal repository; exact commit-level authorship has not been audited.
- **Status:** Source inspected; runtime, dependency compatibility and security validation remain pending.
- **Related work:** Separate from Student Learning Agent; the two repositories share a similar LangGraph/tool foundation but have different audience and interface scope.

## Product summary
A command-line personal assistant built around a LangGraph ReAct agent and Groq-hosted language model. It can route requests to a small set of custom tools and maintain in-memory conversation state for a session.

## Source-confirmed capabilities
- LangGraph ReAct agent created through `create_react_agent`.
- Groq chat model configured from `GROQ_API_KEY`, with `GROQ_MODEL` override and a documented default model.
- DuckDuckGo web search and Wikipedia search tools.
- AST-based calculator supporting selected arithmetic operators and mathematical functions.
- Current date/time tool using Python `zoneinfo`, defaulting to `Asia/Karachi`.
- Small Python snippet execution with a restricted builtins dictionary.
- In-memory conversation checkpointing through LangGraph `MemorySaver`.
- Rich-formatted CLI entry point.
- Environment-based API key setup; `.env.example` and `.gitignore` are present.

These are source-level findings, not proof that external services, the current Groq model name, or all dependencies work at runtime.

## Technology inventory
| Area | Confirmed source evidence |
|---|---|
| Language/runtime | Python; README states Python 3.10+ |
| Agent orchestration | LangGraph |
| LLM provider | Groq via `langchain-groq` |
| Agent/tool framework | LangChain, `langchain-core`, `langchain-community` |
| Search | DuckDuckGo search integration; Wikipedia API wrapper |
| Calculation | Python AST parsing, `operator`, `math` |
| Time zones | Python `zoneinfo` |
| Configuration | `python-dotenv` |
| CLI presentation | Rich |
| Memory | LangGraph `MemorySaver` (process-memory/session checkpointing) |
| Browser preview | Separate static sample-data portfolio demo; not the original Python backend |

## Architecture
`main.py` loads and invokes the agent. `agent/graph.py` loads environment configuration, initializes the Groq chat model, creates the in-memory checkpointer and constructs the ReAct agent. `agent/tools.py` defines the five tools; `agent/prompts.py` contains the system prompt.

## Security and limitations
- The Groq API key is expected in a local environment file and should never be committed.
- The Python executor uses a restricted builtins dictionary, but this implementation has not undergone adversarial sandbox testing. Do not describe it as a secure isolation boundary or expose it to untrusted code without a dedicated sandbox.
- Web search and Wikipedia calls depend on external services and network availability.
- Conversation memory is in-process and is not durable storage.
- The browser preview is not the original Python agent or a live connection to its tools.
- No authentication, multi-user authorization, persistent database or hosted backend was identified in the inspected project structure.

## Verification status
- **Completed:** README, complete tracked file tree, agent graph, tools, prompt and requirements inspected.
- **Pending:** install/build/runtime test, Groq API integration, tool-by-tool tests, Python executor security review, error-path handling and current dependency/model compatibility.
- **Not claimed:** production readiness, secure arbitrary-code sandboxing, persistent memory or a live hosted Python service.

## Portfolio positioning
A useful personal AI-agent prototype demonstrating tool orchestration, LLM integration, Python utility design and CLI workflow development. Present as a learning/prototype project until runtime and security checks are completed.

## Relationships
- Related but distinct: [Student Learning Agent](student-learning-agent.md).
- Browser presentation: portfolio demo is a separate static preview, not the source runtime.
## Focused source re-audit — 25 December 2026

Re-read `agent/tools.py`, `agent/graph.py` and `requirements.txt`. Additional confirmed concerns:
- The tool named `run_python_code` uses Python `exec`. Restricting `__builtins__` is not a secure sandbox: untrusted code can still consume CPU or memory (for example, with unbounded loops or very large computations). It must not be exposed to untrusted users as safe code execution.
- The executor redirects process-global `sys.stdout` and restores it only on the success path. If execution raises, `sys.stdout` is not restored, potentially disrupting later CLI output.
- Calculator evaluation permits unrestricted exponent sizes and does not bound AST depth, numeric magnitude or execution time; crafted expressions can consume excessive resources.
- Web and Wikipedia tools return exception text directly to the model; this is useful for debugging but should be reviewed before exposing detailed upstream errors to end users.
- `MemorySaver` is in-process memory only; conversation state is not durable across process restarts.
- Requirements use open-ended minimum versions (for example `langgraph>=0.2.0`) without a lockfile, so reproducible dependency resolution is not established.

Recommended priority: remove or isolate arbitrary code execution, impose strict AST/resource limits on calculator inputs, restore stdout in a `finally` block, and pin a tested dependency set. No source files were changed. Runtime, dependency compatibility and adversarial tests were not run.
