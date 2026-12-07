# Output schemas and the confidence/source mapping

## AI intent search deliverable: `output\intent_<tag>.csv`
It has two header rows, then one row per input company in input order, 40 columns in all:
- **Identity:** `Company Name Field, COUNTRY Field, Company Name, Country`.
- **Tech:** each of the 10 tech columns is split into `<column> - High | - Medium | - Low`, 30 columns in total. The value sits in the sub-column matching its grade and the other two are blank.
  - The 10 columns are: Core ERP Systems, Front-End CRM Platforms, HCM HR & Workplace Software, PC Laptop & Mobile Client Fleets, High-Performance Workstations, Server Infrastructure, Enterprise Cloud Ecosystems, Big Data & Analytics Nodes, Networking & Edge Connectivity, Core Hardware Component Specifications.
- **Intent:** `Account_Intent_Score, Account_Intent_Status, Account_Intent_Wkly/Mnthly/Yrly Trend, New_Prospect_This_Month, Industry Activity Priority`.
- **Row grade:** `Data_Confidence`.

The `- High/- Medium/- Low` split already *is* the per-cell confidence in the client layout. The `_source`, `_source_url` and `_evidence` columns live in the audit file.

## Audit: `output\intent_<tag>_audit.csv`
Columns:
- `KEYID, Company Name, Country, Domain, Sector, Size Band, Class Method, Class Confidence`
- `<col> [tier]` ×10, then `<col> [source]` ×10
- `Confirmed Cells, Single Vendor Stack, Intent Score, Score Reasons, Signals, Observed But Not Used, Data Confidence, Confidence Reasons`
- `<col> [confidence]` ×10

Other files:
- `intent_<tag>_rejects.csv`: rows that failed the QA gate.
- `intent_<tag>_web_verified.csv`: only rows whose site was fetched.

## Foundations columns: how to derive them
To deliver the foundations §5 pattern (`<field>_confidence/_source/_source_url/_evidence`), build an extra sheet keyed by `KEYID` from the audit file:

| Field | `_confidence` | `_source` | `_evidence` |
|---|---|---|---|
| each tech column | `<col> [confidence]` lower-cased (from the tier: confirmed→high, probable→medium, unverified→low, with the FR6 rule raising a playbook default to medium when size and sector are both strong) | `<col> [source]` (rule id, `dns_mx`/`http:...`, or `playbook:<sector>/<band>`) | matched snippet from the `evidence` table; `Observed But Not Used` for runners-up |
| Sector | name/site/tld→high · llm_agreed→medium · llm/weak→low | `Class Method` before `/` | matched keyword or the LLM answer |
| Size Band | reported→high · cohort_trusted / observed_*_saas→medium · assumed_*→low | `Class Method` after `/` (`dnb`, `client_file`, `cohort`) | headcount or cohort description |
| Intent score / status / trend / priority | `Data Confidence` | `stage70_score` | `Score Reasons` (e.g. `base:SMB=65; +6 expansion_hiring`) |
| New_Prospect_This_Month | low (always a playbook value) | `playbook:new_prospect` | sector |

The `_source_url` is `https://<domain>` for HTTP evidence, and blank for DNS evidence (the record is the evidence) and for playbook values.

**Grade inputs (FR6).**
- Size is strong when `reported`/`cohort_trusted`, partial when `observed_*_saas`, weak when `assumed_*`.
- Sector is strong when `name`/`site`/`tld`/`llm_agreed`, partial when `llm`, weak when `weak`.
- Evidence is strong with ≥1 confirmed cell, partial with probable only, weak with none.
- Row grade: High = all three strong. Low = no domain or no DNS, or ≥2 weak inputs. Medium = everything else.

## pipeline-v2 `results.csv` and what to add
Current columns:
- `name, input_domain, country, domain, domain_confidence, domain_method, site_title`
- `[industry, naics_code, sic_code, employee_range, revenue_range, company_description, digital_stack]`
- `careers_url, careers_method, ats, jobs_method, job_count, it_procurement_jobs, sample_titles`
- `news_found, news_kept, news_method, news_events, hw_tags`
- `<seg>_brand, <seg>_list_type, <seg>_confidence (0–0.95), <seg>_evidence`
- `needs_review, seconds, [error]`

Map them into the foundations pattern:
| Field | `_confidence` | `_source` | `_source_url` | `_evidence` |
|---|---|---|---|---|
| domain | ≥0.75 high · 0.60–0.74 medium · <0.60 low | `domain_method` | `https://<domain>` | `site_title` |
| careers_url | ATS feed→high · link-scan→medium · common-path→low | `careers_method` / `ats` | careers_url | matched anchor or ATS slug |
| job_count / jobs | ats:*/jsonld→high · heuristic→medium · llm/heuristic-weak→low | `jobs_method` | careers_url or ATS feed URL | sample_titles |
| news_events | exact-name match→medium · LLM-confirmed risky name→low | `news_method` | article URL (news.csv) | headline |
| <seg>_brand | ≥0.90 high · 0.75–0.89 medium · <0.75 low | `keyword:<term>` | **missing today. Add it (tag per page)** | `<seg>_evidence` |
| industry / employee_range / revenue_range | medium (third-party profile) | `lakestream:enrich` | — | — |
| digital_stack | medium | `lakestream:tech_stack` | `https://<domain>` | — |

Rows whose `_confidence` is low, or where the domain is below 0.6, belong in `review_queue.csv` along with their evidence.
