---
name: github-issue-triager
description: "Triages GitHub issues with severity, category, and routing."
version: 1.0.0
author: ashishpatel26
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [github, devops, triage, issue-management, automation, langgraph]
    category: software-development
---

# GitHub Issue Triager

Analyzes a GitHub issue and produces: severity label, category, reproduction steps summary, and suggested assignee type. Uses LangGraph for structured output.

## Quick Start

```bash
cd ~/.hermes/skills/500-AI-Agents-Projects/agents/07-github-issue-triager
pip install -r requirements.txt

# From title and body
python agent.py --title "Login fails on mobile Safari" --body "When I try..."

# From issue URL
python agent.py --issue-url https://github.com/owner/repo/issues/123
```

## Usage in Hermes

```python
from hermes_tools import terminal

result = terminal(command="cd ~/.hermes/skills/500-AI-Agents-Projects/agents/07-github-issue-triager && python agent.py --title 'Bug title' --body 'Bug details'")
print(result["output"])
```

## Requirements

- Python 3.10+
- `OPENAI_API_KEY` in environment
- `GITHUB_TOKEN` in environment (for issue URL mode)

## Input/Output

| Parameter | Type | Description |
|---|---|---|
| `--title` | string | Issue title |
| `--body` | string | Issue body |
| `--issue-url` | string | GitHub issue URL (alternative to title/body) |
| Output | stdout | JSON with severity, category, labels, etc. |

## Output JSON Schema

```json
{
  "severity": "critical|high|medium|low",
  "category": "bug|feature|documentation|question|performance|security",
  "priority_score": 1-10,
  "labels": ["list", "of", "suggested", "labels"],
  "summary": "one sentence summary",
  "reproduction_clear": true/false,
  "assignee_type": "frontend|backend|devops|documentation|security|any",
  "needs_more_info": true/false,
  "triage_notes": "2-3 sentences of triager notes"
}
```

## Files

- `agent.py` — Main agent code
- `requirements.txt` — Python dependencies
- `metadata.yaml` — Agent metadata

## Related Skills

- `code-review-agent` — Code quality review
- `unit-test-generator` — Test generation
