---
name: code-review-agent
description: "Reviews code for bugs, security, performance, style issues."
version: 1.0.0
author: ashishpatel26
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [code-review, software-development, security, quality, langchain]
    category: software-development
---

# Code Review Agent

Reviews Python code for bugs, security issues, performance problems, and style violations. Accepts a file path or inline code snippet.

## Quick Start

```bash
cd ~/.hermes/skills/500-AI-Agents-Projects/agents/02-code-review-agent
pip install -r requirements.txt

# Review a file
python agent.py --file path/to/code.py

# Review inline code
python agent.py --code "def add(a,b): return a+b"
```

## Usage in Hermes

```python
from hermes_tools import terminal

result = terminal(command="cd ~/.hermes/skills/500-AI-Agents-Projects/agents/02-code-review-agent && python agent.py --file your_file.py")
print(result["output"])
```

## Requirements

- Python 3.10+
- `OPENAI_API_KEY` in environment

## Input/Output

| Parameter | Type | Description |
|---|---|---|
| `--file` | string | Path to file to review |
| `--code` | string | Inline code snippet |
| `--language` | string | Programming language (default: python) |
| Output | stdout | Structured markdown review with rating |

## Review Categories

1. **Bugs & Correctness** — logic errors, edge cases, exception handling
2. **Security Issues** — injection risks, secrets exposure, unsafe operations
3. **Performance** — inefficiencies, unnecessary computation, memory issues
4. **Code Style** — PEP 8 violations, naming conventions, readability
5. **Improvements** — refactoring suggestions, better patterns

## Rating Scale

- 🟢 Good
- 🟡 Needs Work
- 🔴 Critical Issues

## Files

- `agent.py` — Main agent code
- `requirements.txt` — Python dependencies
- `metadata.yaml` — Agent metadata

## Related Skills

- `unit-test-generator` — Generate tests for code
- `documentation-writer` — Generate docs for code
