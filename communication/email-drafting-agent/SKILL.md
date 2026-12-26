---
name: email-drafting-agent
description: "Two-agent CrewAI system that drafts professional emails."
version: 1.0.0
author: ashishpatel26
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [email, communication, crewai, productivity]
    category: communication
---

# Email Drafting Agent

A two-agent CrewAI crew that drafts professional emails:
- **Analyst agent**: understands context and tone requirements
- **Writer agent**: drafts the final email

## Quick Start

```bash
cd ~/.hermes/skills/500-AI-Agents-Projects/agents/05-email-drafting-agent
pip install -r requirements.txt

# Run with defaults
python agent.py

# Custom context
python agent.py --context "Follow up on Q3 proposal" --tone "professional"
```

## Usage in Hermes

```python
from hermes_tools import terminal

result = terminal(command="cd ~/.hermes/skills/500-AI-Agents-Projects/agents/05-email-drafting-agent && python agent.py --context 'your context' --tone 'professional'")
print(result["output"])
```

## Requirements

- Python 3.10+
- `OPENAI_API_KEY` in environment

## Input/Output

| Parameter | Type | Description |
|---|---|---|
| `--context` | string | Email context/purpose |
| `--tone` | string | Email tone (default: "professional and friendly") |
| `--recipient` | string | Who the email is for (default: "a potential client") |
| Output | stdout | Complete formatted email |

## Crew Structure

1. **Analyze Task** — Extract purpose, key points, CTA, subject line
2. **Write Task** — Draft email with subject, greeting, body, closing

## Files

- `agent.py` — Main agent code
- `requirements.txt` — Python dependencies
- `metadata.yaml` — Agent metadata

## Related Skills

- `job-application-agent` — Cover letters and interview prep
- `social-media-agent` — Platform-optimized content
