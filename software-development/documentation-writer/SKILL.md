---
name: documentation-writer
description: "Generates README and docstrings for Python modules."
version: 1.0.0
author: ashishpatel26
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [documentation, docstrings, readme, software-development, langchain]
    category: software-development
---

# Documentation Writer Agent

Generates comprehensive documentation for Python modules: README, API reference, docstrings, and usage examples using LangChain.

## Quick Start

```bash
cd ~/.hermes/skills/500-AI-Agents-Projects/agents/16-documentation-writer
pip install -r requirements.txt

# Generate both README and docstrings
python agent.py --file path/to/module.py

# Generate only README
python agent.py --file src/utils.py --format readme
```

## Usage in Hermes

```python
from hermes_tools import terminal

result = terminal(command="cd ~/.hermes/skills/500-AI-Agents-Projects/agents/16-documentation-writer && python agent.py --file your_module.py")
print(result["output"])
```

## Requirements

- Python 3.10+
- `OPENAI_API_KEY` in environment

## Input/Output

| Parameter | Type | Description |
|---|---|---|
| `--file` | string | Python file to document |
| `--code` | string | Inline code to document |
| `--format` | string | readme, docstrings, or both (default: both) |
| Output | stdout | Generated documentation files |

## Output Files

- `README_<module>.md` — Complete README with API reference
- `documented_<module>.py` — Code with Google-style docstrings

## Files

- `agent.py` — Main agent code
- `requirements.txt` — Python dependencies
- `metadata.yaml` — Agent metadata

## Related Skills

- `code-review-agent` — Review before documenting
- `unit-test-generator` — Tests alongside docs
