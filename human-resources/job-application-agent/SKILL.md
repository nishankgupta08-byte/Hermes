---
name: job-application-agent
description: "Generates cover letter, interview prep, salary range."
version: 1.0.0
author: ashishpatel26
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [hr, job-search, cover-letter, interview-prep, recruitment, crewai]
    category: human-resources
---

# Job Application Agent

Analyzes a job description and candidate profile, then generates: tailored cover letter, resume bullet points to highlight, interview preparation questions, and negotiation range estimate using CrewAI.

## Quick Start

```bash
cd ~/.hermes/skills/500-AI-Agents-Projects/agents/18-job-application-agent
pip install -r requirements.txt

# Run with custom inputs
python agent.py --job-desc "Senior Python Engineer..." --candidate "7 years Python..."
```

## Usage in Hermes

```python
from hermes_tools import terminal

result = terminal(command="cd ~/.hermes/skills/500-AI-Agents-Projects/agents/18-job-application-agent && python agent.py --job-desc 'job description' --candidate 'your profile'")
print(result["output"])
```

## Requirements

- Python 3.10+
- `OPENAI_API_KEY` in environment

## Input/Output

| Parameter | Type | Description |
|---|---|---|
| `--job-desc` | string | Job description text |
| `--candidate` | string | Candidate profile summary |
| Output | stdout | Cover letter, resume bullets, interview Qs, salary range |

## Output Package

1. **Cover Letter** (250-300 words, 3 paragraphs)
2. **Top 5 Resume Bullets** tailored to role
3. **10 Interview Questions** (5 behavioral, 5 technical)
4. **Negotiation Range Estimate**

## Files

- `agent.py` — Main agent code
- `requirements.txt` — Python dependencies
- `metadata.yaml` — Agent metadata

## Related Skills

- `email-drafting-agent` — Follow-up emails
- `linkedin-profile-optimizer` — LinkedIn optimization
