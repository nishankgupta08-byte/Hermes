---
name: competitive-analysis-agent
description: "Multi-step LangGraph agent for competitive analysis."
version: 1.0.0
author: ashishpatel26
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [business, competitive-analysis, strategy, langgraph, market-research]
    category: business
---

# Competitive Analysis Agent

Multi-step LangGraph agent that analyzes competitors: identifies key competitors, analyzes each competitor's strengths/weaknesses, and generates competitive positioning recommendations.

## Quick Start

```bash
cd ~/.hermes/skills/500-AI-Agents-Projects/agents/19-competitive-analysis-agent
pip install -r requirements.txt

# Analyze a company
python agent.py --company "Notion" --industry "productivity software"
```

## Usage in Hermes

```python
from hermes_tools import terminal

result = terminal(command="cd ~/.hermes/skills/500-AI-Agents-Projects/agents/19-competitive-analysis-agent && python agent.py --company 'Your Company' --industry 'your industry'")
print(result["output"])
```

## Requirements

- Python 3.10+
- `OPENAI_API_KEY` in environment

## Input/Output

| Parameter | Type | Description |
|---|---|---|
| `--company` | string | Company to analyze (default: "Notion") |
| `--industry` | string | Industry (default: "productivity and collaboration software") |
| Output | stdout | Full competitive analysis report |

## Report Structure

1. **Executive Summary** (3 sentences)
2. **Competitive Landscape Table** (company, strength, weakness, price)
3. **Market Gaps & Opportunities** (3 bullet points)
4. **Strategic Recommendations** (5 action items)
5. **Threat Assessment** (High/Medium/Low per competitor)

## Architecture

LangGraph with 3 nodes:
1. **Identify** — Find 5 main competitors
2. **Analyze** — Analyze each competitor
3. **Report** — Generate final report

## Files

- `agent.py` — Main agent code
- `requirements.txt` — Python dependencies
- `metadata.yaml` — Agent metadata

## Related Skills

- `web-research-agent` — General research
- `stock-research-agent` — Financial analysis
