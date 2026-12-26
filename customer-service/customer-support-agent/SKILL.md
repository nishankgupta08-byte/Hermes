---
name: customer-support-agent
description: "RAG support agent with escalation routing via LangGraph."
version: 1.0.0
author: ashishpatel26
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [customer-support, rag, langgraph, faiss, escalation]
    category: customer-service
---

# Customer Support Agent

RAG-powered customer support agent with escalation routing using LangGraph and FAISS vector store.

## Quick Start

```bash
cd ~/.hermes/skills/500-AI-Agents-Projects/agents/13-customer-support-agent
pip install -r requirements.txt

# Run agent
python agent.py
```

## Usage in Hermes

```python
from hermes_tools import terminal

result = terminal(command="cd ~/.hermes/skills/500-AI-Agents-Projects/agents/13-customer-support-agent && python agent.py")
print(result["output"])
```

## Requirements

- Python 3.10+
- `OPENAI_API_KEY` in environment

## Architecture

- **RAG**: FAISS vector store for knowledge base
- **Graph**: LangGraph for routing and escalation logic
- **LLM**: gpt-4o-mini
- **Escalation**: Routes to human agents when needed

## Files

- `agent.py` — Main agent code
- `requirements.txt` — Python dependencies
- `metadata.yaml` — Agent metadata

## Related Skills

- `pdf-qa-agent` — Knowledge base Q&A
- `email-drafting-agent` — Response drafting
