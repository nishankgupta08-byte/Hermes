# Website Verification Checklist

For each company website candidate:

1. **Direct access** — Visit URL. Must load (200 OK), not redirect to parking/sales page.
2. **Content match** — Page mentions company name, location (city), and industry.
3. **Contact page** — Has physical address matching registered address (or same city).
4. **SSL/HTTPS** — Valid certificate (not self-signed expired).
5. **Freshness** — Copyright year ≥ current year - 2, or blog/news within 6 months.
6. **Cross-ref** — Domain WHOIS shows same entity name (optional, for high-stakes).

## Status Codes
- ✅ **Verified Active** — All 1-4 pass, 5 passes or N/A
- ⚠️ **Unverified** — Loads but 2/3/5 fail (stale site, generic template)
- ❌ **No Website** — No domain found across all sources, or domain redirects to unrelated
- 🔴 **Dead** — Domain exists but 404/500/timeout/parking page

## Common False Positives
- Directory profile pages (justdial.com/company/xyz) — NOT the company's website
- LinkedIn/Facebook pages — NOT a website
- Holding/group website — Only counts if subsidiary has dedicated subdomain/page
- Under construction / "coming soon" — Mark ⚠️ Unverified