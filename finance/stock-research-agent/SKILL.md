---
name: stock-research-agent
description: "Real-time stock fundamentals with AI investment analysis."
version: 1.0.0
author: ashishpatel26
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [finance, stocks, investment, yfinance, analysis, langchain]
    category: finance
---

# Stock Research Agent

Fetches real-time stock fundamentals via yfinance and provides AI-powered investment analysis using LangChain.

## Quick Start

```bash
cd ~/.hermes/skills/finance/stock-research-agent
pip install -r requirements.txt

# Analyze a stock
python agent.py --symbol AAPL

# Compare multiple
python agent.py --symbols AAPL,MSFT,GOOGL
```

## Usage in Hermes

```python
from hermes_tools import terminal

result = terminal(command="cd ~/.hermes/skills/finance/stock-research-agent && python agent.py --symbol AAPL")
print(result["output"])
```

## Fallback: Web Search for Real-Time Quotes

The packaged agent implementation (`agent.py`) is not currently present in this skill directory (only `SKILL.md` exists). For real-time market summaries, use `web_search` with queries like:

```python
from hermes_tools import web_search

result = web_search(query="stock market summary today S&P 500 Nasdaq Dow Jones current levels", limit=5)
```

Then extract key sources with `web_extract` for detailed levels.

## Requirements

- Python 3.10+
- `OPENAI_API_KEY` in environment

## Input/Output

| Parameter | Type | Description |
|---|---|---|
| `--symbol` | string | Single stock symbol |
| `--symbols` | string | Comma-separated symbols |
| Output | stdout | Analysis with fundamentals, ratios, recommendation |

## Analysis Includes

- Company overview & business model
- Key financial ratios (P/E, P/B, ROE, debt/equity)
- Revenue & earnings trends
- Analyst consensus & price targets
- Risk factors
- Investment thesis & recommendation

## Files

- `agent.py` — Main agent code
- `requirements.txt` — Python dependencies
- `metadata.yaml` — Agent metadata

## Related Skills

- `web-research-agent` — General research
- `competitive-analysis-agent` — Competitor analysis
