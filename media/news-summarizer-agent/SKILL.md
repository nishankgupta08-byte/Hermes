---
name: news-summarizer-agent
description: "Fetches news on a topic and produces a structured briefing."
version: 1.0.0
author: ashishpatel26
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [news, summarization, media, nlp, langchain]
    category: media
---

# News Summarizer Agent

Fetches news articles via NewsAPI and produces structured summaries with key insights using LangChain.

## Quick Start

```bash
cd ~/.hermes/skills/500-AI-Agents-Projects/agents/06-news-summarizer-agent
pip install -r requirements.txt

# Run with default topic
python agent.py --topic "artificial intelligence"

# Custom topic and count
python agent.py --topic "climate change" --count 5
```

## Usage in Hermes

```python
from hermes_tools import terminal

result = terminal(command="cd ~/.hermes/skills/500-AI-Agents-Projects/agents/06-news-summarizer-agent && python agent.py --topic 'your topic'")
print(result["output"])
```

## Requirements

- Python 3.10+
- `OPENAI_API_KEY` in environment
- `NEWS_API_KEY` in environment (optional; uses mock data if missing)

## Input/Output

| Parameter | Type | Description |
|---|---|---|
| `--topic` | string | News topic to search (default: "artificial intelligence") |
| `--count` | int | Number of articles to fetch (default: 5) |
| Output | stdout | Structured news briefing |

## Briefing Structure

1. **Top Story**
2. **Key Themes** (3 bullet points)
3. **What to Watch**
4. **Quick Headlines** list

## Files

- `agent.py` — Main agent code
- `requirements.txt` — Python dependencies
- `metadata.yaml` — Agent metadata

## Related Skills

- `web-research-agent` — General web research
- `competitive-analysis-agent` — Business-focused research
