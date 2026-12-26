---
name: web-research-agent
description: "Searches web and synthesizes a structured research report."
version: 1.0.0
author: ashishpatel26
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [research, web-search, rag, langgraph, langchain]
    category: research
---

# Web Research Agent

A LangGraph-based agent that searches the web via Tavily and synthesizes findings into a structured research report with Summary, Key Findings, and Sources.

## Quick Start

```bash
# Install dependencies
cd ~/.hermes/skills/500-AI-Agents-Projects/agents/01-web-research-agent
pip install -r requirements.txt

# Run with default query
python agent.py

# Run with custom query
python agent.py --query "latest advances in quantum computing"
```

## Usage in Hermes

```python
from hermes_tools import terminal

result = terminal(command="cd ~/.hermes/skills/500-AI-Agents-Projects/agents/01-web-research-agent && python agent.py --query 'your research topic'")
print(result["output"])
```

## Requirements

- Python 3.10+
- `OPENAI_API_KEY` in environment
- `TAVILY_API_KEY` in environment

## Configuration

Set API keys in `~/.hermes/.env` or in the agent's `.env` file:
```
OPENAI_API_KEY=sk-...
TAVILY_API_KEY=tvly-...
```

## Input/Output

| Parameter | Type | Description |
|---|---|---|
| `--query` | string | Research topic (default: "latest advances in AI agents 2024") |
| Output | stdout | Structured markdown report |

## Architecture

- **Graph**: LangGraph StateGraph with 2 nodes (search → synthesize)
- **Search**: TavilySearch (max 5 results)
- **Synthesis**: gpt-4o-mini with system prompt for structured reports
- **State**: TypedDict with query, search_results, report, messages

## Files

- `agent.py` — Main agent code
- `requirements.txt` — Python dependencies
- `metadata.yaml` — Agent metadata
- `.env.example` — Environment template

## Related Skills

- `news-summarizer-agent` — News-focused summarization
- `competitive-analysis-agent` — Multi-step competitive research
- `stock-research-agent` — Financial research
