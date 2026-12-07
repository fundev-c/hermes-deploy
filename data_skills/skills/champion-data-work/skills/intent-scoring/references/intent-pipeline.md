# AI intent search — stages, config, rules

Root: `C:\Users\harsh\OneDrive\Desktop\Downloads\PS-2\Champion\AI intent search\`. The full contract is in `PRD.md` and the measured tuning notes are in `README.md`.

## Stages (`run_pipeline.py`)

| Stage | Module | Does | Resume key |
|---|---|---|---|
| ingest | `stage00_ingest` | Reads the xlsx into the `companies` table and unique domains, matching headers by name. **It wipes and reloads the company tables, so leave it out of reruns.** | — |
| (sample) | `stage01_sample` | Freezes a reproducible sample: `--tag --size --seed 20260909 --country --web-only --replace --stats`. Every later stage takes `--sample <tag>`. | tag |
| firmographics | `stage05_firmographics` | Joins the D&B extract on `DUNS_NUMBER` to get employees and sector (NAICS/SIC via `rules\industry_map.yaml`). | KEYID |
| dns | `stage10_dns` | Async A/MX/NS/TXT lookups, 60 concurrent across 6 resolvers. A rerun retries timeouts. | domain |
| http | `stage20_http` | Async fetch of the homepage and careers page, 120 concurrent, with `HTTP_DEADLINE` 25 s per domain. A rerun retries deadline and timeout errors. | domain |
| probe | `stage12_probe` | DNS subdomain probe (Intune/Entra device enrolment and similar), with a wildcard canary. The only stage besides dns/http that makes new network calls. Very slow on the full set. | domain |
| asn | `stage15_asn` | Offline IP→ASN lookup to name the cloud host (AWS/Azure/GCP/OVH). | domain |
| fingerprint | `stage30_fingerprint` | Runs the rule pack over cached DNS/HTML and writes evidence and signals. It never crawls, so it is safe to repeat. `--refresh` rewrites only the domains it touches. | domain |
| llm_sector | `stage45_llm_sector` | Assigns a sector to unresolved rows only. Closed 23-value enum, batches of 40, concurrency 8, cached in the `llm_sector` table. `--dry-run` sizes the job; `--with-http` limits it to fetched sites. | KEYID |
| llm_check | `stage45_llm_sector.run_check` | Gets a second opinion from a different model family (`LLM_CHECK_MODEL` = `google/gemini-2.5-flash`). Agreement makes the sector `llm_agreed`. | KEYID |
| classify | `stage40_classify` | Sector from D&B, then name keywords, then site text, then TLD (`.gov`/`.edu`), then LLM. Size band from reported or cohort data, with a printed hold-out check. | KEYID |
| assemble | `stage60_assemble` | Merges evidence over the playbook defaults. Within a slot the best `rank` wins. Rank < 30 is recorded as "Observed But Not Used". | KEYID |
| score | `stage70_score` | Raw score, then percentile calibration, rescaling and the confidence grade. | KEYID |
| export | `stage80_export` | Writes the deliverable, audit and rejects files and applies the QA gate (`--strict`). | tag |

## Config (`pipeline\config.py`)
- `DATA = INTENT_DATA` or `C:\intent-data`. Keep it out of OneDrive.
- DNS_CONCURRENCY 60, HTTP_CONCURRENCY 120, HTTP_DEADLINE 25.0, PROBE_CONCURRENCY 60.
- LLM_BATCH_SIZE 40, LLM_CONCURRENCY 8, LLM_CHECK_MODEL `google/gemini-2.5-flash`.
- SCORE_BASE: Enterprise 80, MidMarket 70, SMB 65, Micro 50.
- BAND_TARGETS: Critical 0.05, High 0.20, Medium 0.50, Low 0.80, Very Low 1.00 (cumulative).
- `.env`: `LLM_PROVIDER` (deepseek | openai | openrouter | together | anthropic), the provider key, or `LLM_BASE_URL`/`LLM_MODEL`/`LLM_API_KEY`. Copy it from `.env.example`.

## Rules (`rules\`)
- `fingerprints.yaml`: 81 DNS and HTTP rules, each `{id, source (dns_mx|dns_txt|...), match, slot, value, vendor, tier (confirmed|probable|unverified), rank 0-100, also_signal}`.
- `playbook.yaml` has these sections:
  - `bands:` with defaults for Micro, SMB, MidMarket and Enterprise in each slot.
  - `sectors:` with sector overrides, optionally split by band, plus `new_prospect`.
  - `countries:`, a jurisdiction layer (TOTVS/Brazil, DATEV/Germany …) applied after sectors.
  - `default_new_prospect`.
- `sectors.yaml`: the 23-sector enum, `legal_suffixes`, `strong_keywords` (3× weight: bank, hospital, school, hotel, council) and multilingual or romanised `keywords`.
- `industry_map.yaml`: NAICS/SIC prefix → sector.

## Checkpointed full run (Git Bash)
Use the stage loop in `PRD.md` §11 for `dns http probe asn fingerprint llm_sector llm_check classify assemble score export`. It records each finished stage in `C:\intent-data\checkpoint_<RUN>.txt`, retries each stage 3 times, and logs to `C:\intent-data\<RUN>_run.log`. Run `powercfg /change standby-timeout-ac 0` first.

## Measured numbers worth quoting
- **Australia pilot (17,903 rows):** 78% of domains resolved, 78.3% of resolved sites fetched, 13.8% of cells evidence-backed, 0 QA rejects, 100% confirmed-tier replay.
- **Full 510k Data_Confidence:** High 27.6%, Medium 44.7%, Low 27.7%. 119k of the Low rows have no website.
- **LLM sector:** 0 invented sectors accepted, 0.6% of answers rejected as off-enum. The `llm_check` second opinion agrees 79.8% of the time; the full run costs about $9.

## Evidence rejected on measurement (don't re-propose; see PRD §15)
- crt.sh certificate-transparency enumeration: too slow and unreliable on free infrastructure.
- Apex OIDC probing: 3.3% hit rate.
- `sap`/`citrix`/`jira`/`erp` probe labels: they were measuring wildcard DNS.
- Careers-page prose promoted to claim cells: it matches vendor-reseller sites.
- Two-source corroboration upgrades: these were the same M365 fact counted twice.
