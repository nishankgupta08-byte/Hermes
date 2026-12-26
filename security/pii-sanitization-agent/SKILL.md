---
name: pii-sanitization-agent
description: "Sanitizes PII from text using TrustBoost API."
version: 1.0.0
author: teodorofodocrispin-cmyk
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [privacy, pii, sanitization, compliance, security, safety]
    category: security
---

# PII Sanitization Agent

Removes sensitive data (emails, phones, national IDs, bank accounts, API keys) from text before it reaches an LLM or external API. Built for autonomous agent pipelines where human review is not possible. Uses the TrustBoost API with fail-closed design.

## Quick Start

```bash
cd ~/.hermes/skills/500-AI-Agents-Projects/agents/21-pii-sanitization-agent
pip install -r requirements.txt

# Sanitize text
python agent.py --text "Call me at 555-123-4567, email a@b.com"

# Sanitize file
python agent.py --file input.txt

# Run demo
python agent.py
```

## Usage in Hermes

```python
from hermes_tools import terminal

result = terminal(command="cd ~/.hermes/skills/500-AI-Agents-Projects/agents/21-pii-sanitization-agent && python agent.py --text 'your text with PII'")
print(result["output"])
```

## Requirements

- Python 3.10+
- `TRUSTBOOST_API_BASE` in environment (optional, defaults to https://api.trustboost.dev)
- `TRUSTBOOST_WALLET` in environment (optional)
- `TRUSTBOOST_TX_HASH` in environment (use "TRIAL" for free tier)

## Input/Output

| Parameter | Type | Description |
|---|---|---|
| `--text` | string | Text to sanitize |
| `--file` | string | Path to text file to sanitize |
| `--context` | string | general|financial|legal|medical|code (default: general) |
| `--tx-hash` | string | TRIAL for free tier, or Solana tx hash |
| Output | stdout | JSON with sanitized content and risk category |

## Fail-Closed Design

- Transport error → returns `[REDACTED — sanitization service unreachable]`
- Payment required (402) → returns `[REDACTED — payment required to sanitize]`
- Any other failure → returns `[REDACTED — unexpected response]`

## PII Types Handled

- Emails, phone numbers
- National IDs (RFC, SSN, etc.)
- Bank account numbers
- API keys
- Credit card numbers

## Files

- `agent.py` — Main agent code
- `requirements.txt` — Python dependencies
- `metadata.yaml` — Agent metadata

## Related Skills

- `code-review-agent` — Security code review
- `customer-support-agent` — PII handling in support
