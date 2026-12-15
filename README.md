# US Medicare Physician Supply, NUCC Taxonomy Crosswalk & Health System Benchmark (2026)

Open, aggregate public healthcare workforce tables compiled from the federal **CMS Doctors and Clinicians National Downloadable File** (1,617,149 distinct Medicare-enrolled clinicians collapsed to one record per Type-1 NPI), **US Census Bureau Vintage 2024 state populations**, and the **CMS Medicare-to-NUCC Healthcare Provider Taxonomy Crosswalk** (353 NUCC taxonomy codes).

> **Privacy note:** This repository contains **strictly aggregate statistical tables** (state, specialty, taxonomy code, and health-system domain totals). It contains zero individual clinician rows and zero email addresses.

## Files in `data/`

1. **`data/us-physician-shortage-by-state-2026.csv`** — State-by-state MD/DO supply per 100,000 residents, NP+PA to physician ratio (APP ratio), and 50+ clinician group consolidation rate across all 50 states and DC. Full methodology: [US Physician Supply, APP Ratio & Group Consolidation Report (2026)](https://doctor-email-list.com/reports/us-physician-shortage-2026).
2. **`data/doctors-per-capita-by-state-2026.csv`** — Per-100,000 resident clinician density by state and medical specialty. Interactive table: [Doctors Per Capita by State](https://doctor-email-list.com/doctors-per-capita-by-state).
3. **`data/medicare-specialty-nucc-taxonomy-crosswalk-2026.csv`** — 2-character Medicare specialty codes mapped to 353 10-character NUCC taxonomy codes with enrolled clinician counts. Browse individual codes: [NUCC Taxonomy Directory](https://doctor-email-list.com/taxonomy) and [Medicare Specialty Codes](https://doctor-email-list.com/medicare-specialty-codes).
4. **`data/medicare-clinicians-by-specialty-2026.csv`** — National distinct NPI counts across all 56 Medicare clinician specialty categories. Provenance: [Where the Data Comes From](https://doctor-email-list.com/data).
5. **`data/health-system-email-domain-benchmark-2026.csv`** — Aggregate SMTP catch-all server prevalence and domain naming conventions (`first.last` vs `flast`) across major US hospital employers. Analysis: [Health System Email Formats](https://doctor-email-list.com/health-system-email-formats) and [Physician Email Catch-All Rate](https://doctor-email-list.com/physician-email-catch-all-rate).

## NPI-to-Email Crosswalk & Masked Schema Samples (41 Specialties)

For 30-column masked schema sample CSVs keyed by 10-digit Type-1 NPI across **41 enriched medical specialties** (**140,037 SMTP-verified practice emails**), see:
- **NPI-to-Email Join Guide & Full Archive:** [https://doctor-email-list.com/npi-to-email](https://doctor-email-list.com/npi-to-email)
- **Masked 30-Column Sample Dataset Repo:** [github.com/rdoyle99/us-physician-npi-directory-sample](https://github.com/rdoyle99/us-physician-npi-directory-sample)

| Specialty | Distinct CMS NPIs | Verified Practice Emails | Directory Page |
|---|---:|---:|---|
| Nurse Practitioner | 286,770 | 29,801 | [doctor-email-list.com/nurse-practitioner-email-list](https://doctor-email-list.com/nurse-practitioner-email-list) |
| Physician Assistant | 140,206 | 15,154 | [doctor-email-list.com/physician-assistant-email-list](https://doctor-email-list.com/physician-assistant-email-list) |
| Physical Therapist | 97,420 | 11,286 | [doctor-email-list.com/physical-therapist-email-list](https://doctor-email-list.com/physical-therapist-email-list) |
| Internal Medicine Physician | 107,230 | 10,505 | [doctor-email-list.com/internal-medicine-email-list](https://doctor-email-list.com/internal-medicine-email-list) |
| Family Physician | 98,808 | 9,197 | [doctor-email-list.com/family-physician-email-list](https://doctor-email-list.com/family-physician-email-list) |
| CRNA | 58,803 | 5,542 | [doctor-email-list.com/crna-email-list](https://doctor-email-list.com/crna-email-list) |
| Anesthesiologist | 45,850 | 4,508 | [doctor-email-list.com/anesthesiologist-email-list](https://doctor-email-list.com/anesthesiologist-email-list) |
| OB/GYN | 34,867 | 4,142 | [doctor-email-list.com/obgyn-email-list](https://doctor-email-list.com/obgyn-email-list) |
| Radiologist | 38,313 | 3,969 | [doctor-email-list.com/radiologist-email-list](https://doctor-email-list.com/radiologist-email-list) |
| Cardiologist | 30,199 | 3,773 | [doctor-email-list.com/cardiologist-email-list](https://doctor-email-list.com/cardiologist-email-list) |
| Emergency Physician | 46,657 | 3,347 | [doctor-email-list.com/emergency-physician-email-list](https://doctor-email-list.com/emergency-physician-email-list) |
| Orthopedic Surgeon | 25,354 | 3,261 | [doctor-email-list.com/orthopedic-surgeon-email-list](https://doctor-email-list.com/orthopedic-surgeon-email-list) |
| Psychiatrist | 28,988 | 3,018 | [doctor-email-list.com/psychiatrist-email-list](https://doctor-email-list.com/psychiatrist-email-list) |
| Hospitalist | 24,559 | 2,592 | [doctor-email-list.com/hospitalist-email-list](https://doctor-email-list.com/hospitalist-email-list) |
| General Surgeon | 23,823 | 2,287 | [doctor-email-list.com/general-surgeon-email-list](https://doctor-email-list.com/general-surgeon-email-list) |
| Dermatologist | 13,757 | 2,046 | [doctor-email-list.com/dermatologist-email-list](https://doctor-email-list.com/dermatologist-email-list) |
| Neurologist | 19,061 | 2,029 | [doctor-email-list.com/neurologist-email-list](https://doctor-email-list.com/neurologist-email-list) |
| Oncologist | 17,346 | 1,968 | [doctor-email-list.com/oncologist-email-list](https://doctor-email-list.com/oncologist-email-list) |
| Ophthalmologist | 18,442 | 1,903 | [doctor-email-list.com/ophthalmologist-email-list](https://doctor-email-list.com/ophthalmologist-email-list) |
| Optometrist | 37,420 | 1,890 | [doctor-email-list.com/optometrist-email-list](https://doctor-email-list.com/optometrist-email-list) |
| Gastroenterologist | 16,187 | 1,655 | [doctor-email-list.com/gastroenterologist-email-list](https://doctor-email-list.com/gastroenterologist-email-list) |
| Clinical Psychologist | 28,385 | 1,585 | [doctor-email-list.com/clinical-psychologist-email-list](https://doctor-email-list.com/clinical-psychologist-email-list) |
| Nephrologist | 10,186 | 1,518 | [doctor-email-list.com/nephrologist-email-list](https://doctor-email-list.com/nephrologist-email-list) |
| Podiatrist | 16,197 | 1,301 | [doctor-email-list.com/podiatrist-email-list](https://doctor-email-list.com/podiatrist-email-list) |
| Pulmonologist | 11,888 | 1,264 | [doctor-email-list.com/pulmonologist-email-list](https://doctor-email-list.com/pulmonologist-email-list) |
| ENT (Otolaryngologist) | 10,086 | 1,225 | [doctor-email-list.com/ent-email-list](https://doctor-email-list.com/ent-email-list) |
| Urologist | 10,402 | 1,201 | [doctor-email-list.com/urologist-email-list](https://doctor-email-list.com/urologist-email-list) |
| Pediatrician | 12,735 | 984 | [doctor-email-list.com/pediatrician-email-list](https://doctor-email-list.com/pediatrician-email-list) |
| Physiatrist | 9,466 | 839 | [doctor-email-list.com/physiatrist-email-list](https://doctor-email-list.com/physiatrist-email-list) |
| Endocrinologist | 7,328 | 734 | [doctor-email-list.com/endocrinologist-email-list](https://doctor-email-list.com/endocrinologist-email-list) |
| Infectious Disease Physician | 7,310 | 706 | [doctor-email-list.com/infectious-disease-physician-email-list](https://doctor-email-list.com/infectious-disease-physician-email-list) |
| Rheumatologist | 5,577 | 646 | [doctor-email-list.com/rheumatologist-email-list](https://doctor-email-list.com/rheumatologist-email-list) |
| Neurosurgeon | 5,837 | 613 | [doctor-email-list.com/neurosurgeon-email-list](https://doctor-email-list.com/neurosurgeon-email-list) |
| Chiropractor | 40,041 | 590 | [doctor-email-list.com/chiropractor-email-list](https://doctor-email-list.com/chiropractor-email-list) |
| Radiation Oncologist | 5,447 | 555 | [doctor-email-list.com/radiation-oncologist-email-list](https://doctor-email-list.com/radiation-oncologist-email-list) |
| Pain Management Physician | 4,642 | 497 | [doctor-email-list.com/pain-management-physician-email-list](https://doctor-email-list.com/pain-management-physician-email-list) |
| Plastic Surgeon | 4,770 | 495 | [doctor-email-list.com/plastic-surgeon-email-list](https://doctor-email-list.com/plastic-surgeon-email-list) |
| Cardiothoracic Surgeon | 4,197 | 431 | [doctor-email-list.com/cardiothoracic-surgeon-email-list](https://doctor-email-list.com/cardiothoracic-surgeon-email-list) |
| Vascular Surgeon | 4,268 | 430 | [doctor-email-list.com/vascular-surgeon-email-list](https://doctor-email-list.com/vascular-surgeon-email-list) |
| Allergist | 3,619 | 338 | [doctor-email-list.com/allergist-email-list](https://doctor-email-list.com/allergist-email-list) |
| Dentist | 3,431 | 212 | [doctor-email-list.com/dentist-email-list](https://doctor-email-list.com/dentist-email-list) |

## Query Live via MCP (Zero Auth)

AI agents (Claude, ChatGPT, Cursor, Claude Code, Codex) can query these tables plus the live federal NPPES NPI Registry over stateless Streamable-HTTP:
- **MCP Endpoint:** `https://doctor-email-list.com/api/mcp`
- **Setup Guide:** [https://doctor-email-list.com/mcp](https://doctor-email-list.com/mcp)
- **Plugin Repo:** [github.com/rdoyle99/doctor-email-list-mcp](https://github.com/rdoyle99/doctor-email-list-mcp)

## License & Citation

Published under **CC BY 4.0** by [Doctor Email List](https://doctor-email-list.com). Please cite `https://doctor-email-list.com/reports/us-physician-shortage-2026` (see `CITATION.cff`).
