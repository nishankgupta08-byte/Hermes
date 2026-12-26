---
name: web-business-directory-research
version: 1.0.0
author: hermes-agent
license: MIT
description: Research companies or directories for a geographic area.
tags:
  - research
  - business-intelligence
  - web-search
  - india
related_skills:
  - web-research-agent
  - competitive-analysis-agent
---
# Web Business Directory Research

## Procedure

1. **Identify target geography** — city, district, state. For India: use both English and local spellings (e.g. "Paonta Sahib" AND "Poanta Sahib").

2. **Search primary directory sources** (batch these in one web_search call):
   - `"<city>" business directory companies list website`
   - `"<city>" manufacturing companies "<state>"`
   - `"<city>" startup founded 202 OR 203`
   - `site:thecompanycheck.com "<city>"`
   - `site:linkedin.com/company "<city>" "<state>"`
   - `site:ambitionbox.com "<city>"`
   - `site:justdial.com "<city>" corporate companies`
   - Government portals: `site:himachalpr.gov.in "<city>" industrial` (adapt per state)

3. **Extract & verify company details** — for each candidate:
   - Open TheCompanyCheck page → get CIN, incorporation date, registered website
   - Open LinkedIn page → get founding year, website link, employee count
   - Visit company website directly → confirm active, note industry
   - Cross-reference: at least 2 sources must agree on website URL

4. **Classify each company**:
   - **Startup/new** = founded ≥ 2020 (adjust threshold per user ask)
   - **Established** = founded < 2020
   - **Website status**: ✅ Active (loads, correct content) | ❌ None found | ⚠️ Unverified

5. **Output format** — default to markdown table with columns:
   Company | Founded | Industry | Website | Status | Sources
   User can request Excel/CSV via follow-up.

## Tool Pattern

```python
# Batch independent searches
web_search(query=..., limit=10)  # 5-8 queries in parallel
# Then extract key pages
web_extract(urls=[...])  # max 5 URLs per call
```

## Pitfalls

- **Directory sites block scrapers** — TheCompanyCheck, JustDial, IndiaMART often return 403/422. Use LinkedIn + MCA data as primary; treat directory pages as secondary confirmation only.
- **City name variations** — Always search alternate spellings (Paonta/Poanta, Sirmaur/Sirmour). Government sites use official spellings; directories use colloquial.
- **"Founded" vs "Incorporated"** — LinkedIn shows "Founded"; MCA shows "Incorporation Date". They can differ by 1-2 years. Record both, flag discrepancies.
- **Pharma dominance in Himachal** — Paonta Sahib/Baddi/Nalagarh are pharma hubs. Filter by industry if user wants non-pharma startups.
- **New companies (2023+) often lack websites** — Many register on LinkedIn/TheCompanyCheck first. "No website" ≠ not real; check ROC status (ACTIVE compliant).
- **Government press releases** — Best for *newly approved* projects (not yet operational). Search `site:<state>.gov.in "<city>" "approved" "industrial"`.

## User Preferences (from profile)
- Prefers structured data exports (Excel/CSV) for lists
- Wants website verification (not just directory claims)
- Concise tabular output first; detail on request
- No filler commentary — deliver the artifact

## References
- `references/indian-directory-sources.md` — curated list of reliable Indian business directories by state/sector
- `references/website-verification-checklist.md` — steps to confirm a company website is genuine and active