---
name: recipe-agent
description: "Suggests recipes from ingredients with nutrition info."
version: 1.0.0
author: ashishpatel26
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [recipes, food, nutrition, recommendation, langchain]
    category: food
---

# Recipe Recommendation Agent

Suggests recipes based on available ingredients, dietary restrictions, and time constraints. Returns structured JSON with 3 recipe options.

## Quick Start

```bash
cd ~/.hermes/skills/500-AI-Agents-Projects/agents/17-recipe-agent
pip install -r requirements.txt

# Run with ingredients
python agent.py --ingredients "chicken, garlic, lemon, rosemary"

# With dietary restrictions
python agent.py --ingredients "tofu, broccoli, soy sauce" --diet vegan --time 20
```

## Usage in Hermes

```python
from hermes_tools import terminal

result = terminal(command="cd ~/.hermes/skills/500-AI-Agents-Projects/agents/17-recipe-agent && python agent.py --ingredients 'chicken, rice, broccoli'")
print(result["output"])
```

## Requirements

- Python 3.10+
- `OPENAI_API_KEY` in environment

## Input/Output

| Parameter | Type | Description |
|---|---|---|
| `--ingredients` | string | Comma-separated ingredients |
| `--diet` | string | Dietary restriction (vegan, vegetarian, etc.) |
| `--time` | int | Max cooking time in minutes |
| `--servings` | int | Number of servings (default: 2) |
| Output | stdout | 3 recipes with instructions, nutrition, tips |

## Recipe JSON Structure

Each recipe includes: name, cuisine, difficulty, prep/cook time, servings, ingredients, missing ingredients, step-by-step instructions, nutrition per serving, chef's tip.

## Files

- `agent.py` — Main agent code
- `requirements.txt` — Python dependencies
- `metadata.yaml` — Agent metadata

## Related Skills

- `web-research-agent` — Recipe research
- `email-drafting-agent` — Meal planning emails
