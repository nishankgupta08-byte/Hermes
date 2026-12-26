---
name: multi-agent-debate
description: "Two AI agents debate a topic with an AI judge."
version: 1.0.0
author: ashishpatel26
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [multi-agent, debate, reasoning, research, argumentation, langchain]
    category: research
---

# Multi-Agent Debate System

Two AI agents debate a topic from opposing sides, moderated by a judge who declares a winner and synthesizes the key arguments.

## Quick Start

```bash
cd ~/.hermes/skills/500-AI-Agents-Projects/agents/20-multi-agent-debate
pip install -r requirements.txt

# Run debate
python agent.py --topic "AI will eliminate more jobs than it creates"

# Custom rounds
python agent.py --topic "Remote work is better than office work" --rounds 3
```

## Usage in Hermes

```python
from hermes_tools import terminal

result = terminal(command="cd ~/.hermes/skills/500-AI-Agents-Projects/agents/20-multi-agent-debate && python agent.py --topic 'your topic'")
print(result["output"])
```

## Requirements

- Python 3.10+
- `OPENAI_API_KEY` in environment

## Input/Output

| Parameter | Type | Description |
|---|---|---|
| `--topic` | string | Debate topic |
| `--rounds` | int | Number of debate rounds (1-4, default: 2) |
| Output | stdout | Full debate transcript with judge verdict |

## Debate Structure

- **Pro Agent**: Dr. Alex Chen (technology economist, AI researcher)
- **Con Agent**: Prof. Sarah Martinez (labor economist, social policy expert)
- **Judge**: Impartial evaluator with structured verdict

## Judge Verdict Includes

- Winner declaration
- Score out of 10 for each side
- Strongest argument per side
- Key insights
- Balanced synthesis conclusion

## Files

- `agent.py` — Main agent code
- `requirements.txt` — Python dependencies
- `metadata.yaml` — Agent metadata

## Related Skills

- `web-research-agent` — Topic research
- `competitive-analysis-agent` — Structured analysis
