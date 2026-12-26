---
name: meeting-notes-agent
description: "Converts transcripts into structured notes with actions."
version: 1.0.0
author: ashishpatel26
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [productivity, meetings, summarization, action-items, langchain]
    category: productivity
---

# Meeting Notes Agent

Converts meeting transcripts into structured notes with action items and decisions using LangChain.

## Quick Start

```bash
cd ~/.hermes/skills/500-AI-Agents-Projects/agents/10-meeting-notes-agent
pip install -r requirements.txt

# Run with transcript file
python agent.py --file transcript.txt

# Run with inline transcript
python agent.py --text "Meeting transcript here..."
```

## Usage in Hermes

```python
from hermes_tools import terminal

result = terminal(command="cd ~/.hermes/skills/500-AI-Agents-Projects/agents/10-meeting-notes-agent && python agent.py --file transcript.txt")
print(result["output"])
```

## Requirements

- Python 3.10+
- `OPENAI_API_KEY` in environment

## Input/Output

| Parameter | Type | Description |
|---|---|---|
| `--file` | string | Path to transcript file |
| `--text` | string | Inline transcript text |
| Output | stdout | Structured notes with actions, decisions |

## Output Structure

- **Summary** — 2-3 sentence overview
- **Key Decisions** — numbered list
- **Action Items** — task, owner, deadline
- **Discussion Points** — topics covered
- **Next Steps** — follow-up items

## Files

- `agent.py` — Main agent code
- `requirements.txt` — Python dependencies
- `metadata.yaml` — Agent metadata

## Related Skills

- `email-drafting-agent` — Follow-up emails
- `pdf-qa-agent` — Q&A on meeting PDFs
