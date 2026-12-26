---
name: travel-planner-agent
description: "Creates personalized travel itineraries with budget."
version: 1.0.0
author: ashishpatel26
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [travel, planning, crewai, itinerary, budget]
    category: travel
---

# Travel Planner Agent

A multi-agent CrewAI system that creates personalized travel itineraries with budget planning.

## Quick Start

```bash
cd ~/.hermes/skills/500-AI-Agents-Projects/agents/12-travel-planner-agent
pip install -r requirements.txt

# Run with defaults
python agent.py

# Custom destination
python agent.py --destination "Tokyo, Japan" --days 7 --budget 3000
```

## Usage in Hermes

```python
from hermes_tools import terminal

result = terminal(command="cd ~/.hermes/skills/500-AI-Agents-Projects/agents/12-travel-planner-agent && python agent.py --destination 'Paris' --days 5")
print(result["output"])
```

## Requirements

- Python 3.10+
- `OPENAI_API_KEY` in environment

## Input/Output

| Parameter | Type | Description |
|---|---|---|
| `--destination` | string | Travel destination |
| `--days` | int | Number of days |
| `--budget` | int | Budget in USD |
| Output | stdout | Complete itinerary with budget breakdown |

## Crew Structure

Multiple agents collaborate on:
- Destination research
- Daily itinerary planning
- Budget optimization
- Local recommendations

## Files

- `agent.py` — Main agent code
- `requirements.txt` — Python dependencies
- `metadata.yaml` — Agent metadata

## Related Skills

- `web-research-agent` — Destination research
- `email-drafting-agent` — Travel confirmations
