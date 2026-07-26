# Engineering Team — Multi-Agent Software Development Crew

A CrewAI-powered pipeline that takes a set of plain-English software requirements
and automatically produces a complete, working mini-project: a design document,
a backend Python module, a Gradio UI, and unit tests — with each AI agent
handing its work off to the next.

## What it does

Given natural-language requirements (see `src/team/main.py`), four specialized
agents collaborate sequentially:

1. **Engineering Lead** — designs the module architecture (classes, methods, 
   responsibilities) as a markdown spec
2. **Backend Engineer** — implements the design as a working Python module, 
   verifying its own code via sandboxed execution (Docker)
3. **Frontend Engineer** — builds a Gradio UI demonstrating the backend
4. **Test Engineer** — writes unit tests for the backend module

## Example: Trading Account Management System

The included example generates a simple trading simulation account system 
supporting deposits, withdrawals, buying/selling shares, portfolio valuation, 
profit/loss tracking, and transaction history — with built-in guardrails 
(no negative balances, no overselling shares).

## Tech stack

- [CrewAI](https://www.crewai.com/) — multi-agent orchestration
- OpenAI (`gpt-4o-mini`) / Anthropic (`claude-sonnet-4-5`) — LLM backends
- [Gradio](https://www.gradio.app/) — demo UI
- Docker — sandboxed code execution for agent-verified code
- `uv` — dependency management

## Setup

```bash
uv sync
```

Create a `.env` file in the project root:

OPENAI_API_KEY=your_key_here

ANTHROPIC_API_KEY=your_key_here

Make sure Docker Desktop is running (required for agents with code execution enabled).

## Running

```bash
crewai run
```

This generates output in `output/`:
- `{module_name}_design.md` — the design document
- `accounts.py` — the backend module
- `app.py` — the Gradio demo
- `test_accounts.py` — unit tests

To try the demo UI:

```bash
cd output
uv run app.py
```

## What I learned

Notes on real-world friction points working with this stack (optional section,
good for showing genuine hands-on experience):
- Debugging Windows-specific build issues (compiled Python dependencies)
- Managing Docker-sandboxed code execution for agent-verified output
- Coordinating multiple LLM providers within a single crew
- The gap between what an LLM "remembers" about a library's API and what's
  actually installed — and how giving an agent code execution closes that loop
