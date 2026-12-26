---
name: unit-test-generator
description: "Generates comprehensive pytest test suites from Python code."
version: 1.0.0
author: ashishpatel26
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [testing, pytest, code-quality, automation, software-development, langchain]
    category: software-development
---

# Unit Test Generator Agent

Generates comprehensive pytest test suites from Python code using LangChain.

## Quick Start

```bash
cd ~/.hermes/skills/500-AI-Agents-Projects/agents/15-unit-test-generator
pip install -r requirements.txt

# From file
python agent.py --file path/to/module.py

# From inline code
python agent.py --code "def add(a,b): return a+b"
```

## Usage in Hermes

```python
from hermes_tools import terminal

result = terminal(command="cd ~/.hermes/skills/500-AI-Agents-Projects/agents/15-unit-test-generator && python agent.py --file your_module.py")
print(result["output"])
```

## Requirements

- Python 3.10+
- `OPENAI_API_KEY` in environment

## Input/Output

| Parameter | Type | Description |
|---|---|---|
| `--file` | string | Python file to generate tests for |
| `--code` | string | Inline code to generate tests for |
| `--output` | string | Output file path (default: test_<name>.py) |
| Output | stdout | Generated test file content |

## Test Coverage

- Happy path cases
- Edge cases (empty, None, boundaries)
- Error conditions (exceptions, invalid input)
- Parametrized tests
- Fixtures for setup/teardown
- Mocking external dependencies

## Files

- `agent.py` — Main agent code
- `requirements.txt` — Python dependencies
- `metadata.yaml` — Agent metadata

## Related Skills

- `code-review-agent` — Review code before testing
- `documentation-writer` — Document tested code
