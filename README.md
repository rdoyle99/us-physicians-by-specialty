# US Medicare Physician Supply, NUCC Taxonomy Crosswalk & Health System Benchmark (2026)

Open, aggregate public healthcare workforce tables compiled from the federal **CMS Doctors and Clinicians National Downloadable File** (1,617,149 distinct Medicare-enrolled clinicians collapsed to one record per Type-1 NPI), **US Census Bureau Vintage 2024 state populations**, and the **CMS Medicare-to-NUCC Healthcare Provider Taxonomy Crosswalk** (353 NUCC taxonomy codes).

> **Privacy note:** This repository contains **strictly aggregate statistical tables** (state, specialty, taxonomy code, and health-system domain totals). It contains zero individual clinician rows and zero email addresses.

## Files in `data/`

1. **`data/us-physician-shortage-by-state-2026.csv`** — State-by-state MD/DO supply per 100,000 residents, NP+PA to physician ratio (APP ratio), and 50+ clinician group consolidation rate across all 50 states and DC. Full methodology: [US Physician Supply, APP Ratio & Group Consolidation Report (2026)](https://doctor-email-list.com/reports/us-physician-shortage-2026).
2. **`data/doctors-per-capita-by-state-2026.csv`** — Per-100,000 resident clinician density by state and medical specialty. Interactive table: [Doctors Per Capita by State](https://doctor-email-list.com/doctors-per-capita-by-state).
3. **`data/medicare-specialty-nucc-taxonomy-crosswalk-2026.csv`** — 2-character Medicare specialty codes mapped to 353 10-character NUCC taxonomy codes with enrolled clinician counts. Browse individual codes: [NUCC Taxonomy Directory](https://doctor-email-list.com/taxonomy) and [Medicare Specialty Codes](https://doctor-email-list.com/medicare-specialty-codes).
4. **`data/medicare-clinicians-by-specialty-2026.csv`** — National distinct NPI counts across all 56 Medicare clinician specialty categories. Provenance: [Where the Data Comes From](https://doctor-email-list.com/data).
5. **`data/health-system-email-domain-benchmark-2026.csv`** — Aggregate SMTP catch-all server prevalence and domain naming conventions (`first.last` vs `flast`) across major US hospital employers. Analysis: [Health System Email Formats](https://doctor-email-list.com/health-system-email-formats) and [Physician Email Catch-All Rate](https://doctor-email-list.com/physician-email-catch-all-rate).

## Query Live via MCP (Zero Auth)

AI agents (Claude, ChatGPT, Cursor, Claude Code, Codex) can query these tables plus the live federal NPPES NPI Registry over stateless Streamable-HTTP:
- **MCP Endpoint:** `https://doctor-email-list.com/api/mcp`
- **Setup Guide:** [https://doctor-email-list.com/mcp](https://doctor-email-list.com/mcp)
- **Plugin Repo:** [github.com/rdoyle99/doctor-email-list-mcp](https://github.com/rdoyle99/doctor-email-list-mcp)

## License & Citation

Published under **CC BY 4.0** by [Doctor Email List](https://doctor-email-list.com). Please cite `https://doctor-email-list.com/reports/us-physician-shortage-2026` (see `CITATION.cff`).
