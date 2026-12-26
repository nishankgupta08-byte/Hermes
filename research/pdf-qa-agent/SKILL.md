---
name: pdf-qa-agent
description: "Loads a PDF and answers questions with conversation history."
version: 1.0.0
author: ashishpatel26
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [pdf, rag, qa, document-analysis, llamaindex]
    category: research
---

# PDF Q&A Agent

Loads a PDF, indexes it with LlamaIndex, and answers questions about its content. Maintains conversation history for follow-up questions.

## Quick Start

```bash
cd ~/.hermes/skills/500-AI-Agents-Projects/agents/03-pdf-qa-agent
pip install -r requirements.txt

# Interactive mode
python agent.py --pdf path/to/document.pdf

# Single question
python agent.py --pdf report.pdf --question "What is the main finding?"
```

## Usage in Hermes

```python
from hermes_tools import terminal

result = terminal(command="cd ~/.hermes/skills/500-AI-Agents-Projects/agents/03-pdf-qa-agent && python agent.py --pdf report.pdf --question 'your question'")
print(result["output"])
```

## Requirements

- Python 3.10+
- `OPENAI_API_KEY` in environment

## Input/Output

| Parameter | Type | Description |
|---|---|---|
| `--pdf` | string | Path to PDF file (required) |
| `--question` | string | Single question (omit for interactive mode) |
| Output | stdout | Answer with source references |

## Architecture

- **Index**: LlamaIndex VectorStoreIndex from PDF chunks
- **Query**: gpt-4o-mini with ChatMemoryBuffer for history
- **Modes**: Interactive chat or single-question query engine

## Files

- `agent.py` — Main agent code
- `requirements.txt` — Python dependencies
- `metadata.yaml` — Agent metadata

## Related Skills

- `web-research-agent` — Web-based research
- `meeting-notes-agent` — Extract notes from transcripts
