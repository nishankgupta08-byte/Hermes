---
name: social-media-agent
description: "Generates platform-optimized content for social media."
version: 1.0.0
author: ashishpatel26
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [social-media, content, marketing, crewai, copywriting]
    category: marketing
---

# Social Media Content Agent

Generates platform-optimized content for Twitter, LinkedIn, and Instagram using a CrewAI crew.

## Quick Start

```bash
cd ~/.hermes/skills/500-AI-Agents-Projects/agents/14-social-media-agent
pip install -r requirements.txt

# Run with topic
python agent.py --topic "AI productivity tools" --platforms twitter,linkedin
```

## Usage in Hermes

```python
from hermes_tools import terminal

result = terminal(command="cd ~/.hermes/skills/500-AI-Agents-Projects/agents/14-social-media-agent && python agent.py --topic 'your topic'")
print(result["output"])
```

## Requirements

- Python 3.10+
- `OPENAI_API_KEY` in environment

## Input/Output

| Parameter | Type | Description |
|---|---|---|
| `--topic` | string | Content topic |
| `--platforms` | string | Comma-separated: twitter,linkedin,instagram |
| Output | stdout | Platform-optimized posts |

## Crew Structure

Agents for each platform:
- Twitter: Threads, hashtags, character limits
- LinkedIn: Professional tone, longer form
- Instagram: Visual captions, hashtags

## Files

- `agent.py` — Main agent code
- `requirements.txt` — Python dependencies
- `metadata.yaml` — Agent metadata

## Related Skills

- `email-drafting-agent` — Professional communication
- `linkedin-post-writer` — LinkedIn-specific content
