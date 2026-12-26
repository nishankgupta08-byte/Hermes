---
name: sql-query-agent
description: "Answers natural language questions about SQL databases."
version: 1.0.0
author: ashishpatel26
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [sql, database, natural-language, data-analysis, langchain]
    category: data-analytics
---

# SQL Query Agent

Connects to a SQLite database and answers natural language questions by generating and executing SQL queries. Includes a demo e-commerce database.

## Quick Start

```bash
cd ~/.hermes/skills/500-AI-Agents-Projects/agents/04-sql-query-agent
pip install -r requirements.txt

# Uses demo database
python agent.py

# Your database
python agent.py --db path/to/db.sqlite

# Single question
python agent.py --db mydb.sqlite --question "How many users signed up last month?"
```

## Usage in Hermes

```python
from hermes_tools import terminal

result = terminal(command="cd ~/.hermes/skills/500-AI-Agents-Projects/agents/04-sql-query-agent && python agent.py --db mydb.sqlite --question 'your question'")
print(result["output"])
```

## Requirements

- Python 3.10+
- `OPENAI_API_KEY` in environment

## Input/Output

| Parameter | Type | Description |
|---|---|---|
| `--db` | string | SQLite database path (default: demo.sqlite) |
| `--question` | string | Natural language question (omit for interactive) |
| `--allow-write` | flag | Open database read-write instead of read-only |
| Output | stdout | Answer with generated SQL |

## Demo Database

Includes sample e-commerce schema:
- `customers` (id, name, email, country, created_at)
- `products` (id, name, category, price, stock)
- `orders` (id, customer_id, product_id, quantity, total, order_date)

## Architecture

- **DB**: SQLDatabase from LangChain Community
- **Agent**: create_sql_agent with ZERO_SHOT_REACT_DESCRIPTION
- **LLM**: gpt-4o-mini
- **Security**: Read-only mode by default

## Files

- `agent.py` — Main agent code
- `requirements.txt` — Python dependencies
- `metadata.yaml` — Agent metadata

## Related Skills

- `stock-research-agent` — Financial data analysis
- `data-analysis-agent` — General data analysis
