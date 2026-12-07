---
name: firmographic-append
description: Append firmographics (employee count, annual revenue / FY25 revenue) to an existing company list keyed by an account ID, using government registries, SEC filings, Wikidata dumps, Yahoo search snippets, company websites and public LinkedIn pages, with weighted source voting and a confidence + source on every value. Use when the user has a spreadsheet of companies (name, website, country) and wants headcount, revenue or similar size fields filled in, re-run, resumed, sharded or re-scored.
---

# Firmographic append (employees + revenue)

Read `../../foundations.md` first. It covers intake, staged rollout, checkpoints, rate limits, the output workbook and the confidence/source rules. This file adds only what is specific to firmographics.

## When to use

- "Append employees / headcount / company size to this list."
- "Add revenue / FY25 revenue / turnover."
- Resuming, sharding, speeding up or re-scoring an existing `Companies_append` run.

Use another skill when the job is building the list itself (`directory-list-builder`) or checking companies against a brief (`list-verification`).

## Reference implementation

Everything lives in `C:\Users\harsh\OneDrive\Desktop\Downloads\PS-2\Champion\Companies_append\`. It is not under git, so never edit it while a run is live (check the `*.pid` files first).

| File | Role |
|---|---|
| `employees_pipeline.py` | Employee pass. Holds the shared network, name-matching and Wikidata index code. |
| `revenue_pipeline.py` | Revenue pass. Imports its helpers from `employees_pipeline.py`. Can merge employee results in. |
| `countries.py` | Maps country names to ISO2 codes, LinkedIn subdomains and Wikidata country QIDs. |
| `wikidata_employees.json`, `wikidata_revenue.json` | Local SPARQL dumps (P1128 headcount and P2139 revenue). If missing, they are rebuilt automatically on start. To refresh, rename the old file rather than deleting it. |
| `sec_company_tickers.json` | SEC CIK index, downloaded automatically if missing. |
| `block_guard.py` | Detached watchdog. It suspends a run on Yahoo failures, empty pages or a slowdown, with a cool-down that doubles from 10 to 60 min. The pid, log and results paths are hard-coded in `Run(...)` (around lines 201–203), so edit them if you use different `--out` names. |
| `keep_awake.py` | Stops Windows sleeping while any of the listed pid files is alive. |
| `run_revenue_full.ps1` | Watcher that starts the revenue full run once `full_run.pid` has been gone for 3 min. Parameters `-Rate` and `-Workers`, up to 4 retries. |
| `restart_after_cooldown.ps1` | Restarts the employee run, the watcher and the guard after a forced rest. |

**Input is hard-coded**: `INPUT = HERE / "Employees_Append.xlsx"`, with columns `AccountID, Company_name, website, country`, read as strings, duplicate AccountIDs dropped. For a new list, add an `--input` flag plus a header mapping (or work in a copy of the folder). Never overwrite `Employees_Append.xlsx`.

### Commands (run from the folder above, background per foundations §7)

```powershell
# employees: smoke, then pilot (seed 2026 = the same 1,000 rows as earlier pilots), then full
python -u employees_pipeline.py --sample 20 --no-news --out smoke_emp
python -u employees_pipeline.py --sample 1000 --seed 2026 --yahoo-rate 5 --no-news --workers 128 --out pilot_v4
python -u employees_pipeline.py --all --yahoo-rate 5 --no-news --workers 128 --out full_run > full_run.log 2> full_run.err

# resume = rerun exactly the same command (rows marked retry are fetched again)
# shard across IPs/machines, one process per IP, separate --out, merge results.jsonl afterwards
python -u employees_pipeline.py --all --shard 0/2 --yahoo-rate 5 --no-news --workers 128 --out full_run_s0
python -u employees_pipeline.py --all --shard 1/2 --yahoo-rate 5 --no-news --workers 128 --out full_run_s1

# revenue: pilot on the same seed, merging the employee columns in, then full
python -u revenue_pipeline.py --sample 1000 --seed 2026 --keep-snippets --employees pilot_v4/results.jsonl --out revenue_pilot_v3
python -u revenue_pipeline.py --all --yahoo-rate 4 --workers 112 --keep-snippets --employees full_run/results.jsonl --out revenue_full_run

# revenue rescore offline (no network): same selection flags as the run, writes results_rescored.xlsx
python -u revenue_pipeline.py --sample 1000 --seed 2026 --employees pilot_v4/results.jsonl --out revenue_pilot_v3 --rescore
```

Other flags:
- **Employees**: `--li-rate` (default 1), `--news-rate` (2), `--wd-live` (use the live Wikidata API instead of the dump; it returned 429 for 36% of requests at speed), `--checkpoint-every` (1000).
- **Revenue**: `--sec-rate` (5).
- **Defaults to override**: `--yahoo-rate 2` and `--workers 32` are deliberately slow. `--out` defaults to `pilot_v2` / `revenue_pilot`, so always pass `--out` to avoid appending into an old run.

**Re-scoring employees**: there is no flag. Load `results.jsonl`, call `employees_pipeline.decide(r["evidence"])` on each row (it recomputes the weights from `src`), and write the result to a new file. Never rewrite the original jsonl.

## Intake (in addition to foundations §1)

- **Unmapped countries**: count rows whose `country` has no entry in `COUNTRY_ISO2`. Those rows skip the registries and Wikidata's country check, so add the missing aliases to `countries.py` first.
- **Websites**: report the share of rows with a website. Coverage is about 90% with a website and about 58% without (`speedtest_v3`).
- **Target year**: ask which revenue year the client wants (`TARGET_FY = 2025` in the code), and whether estimates are acceptable. Estimates were kept on 20 Oct 2026, labelled `Estimate (<provider>)`.

## Sources: employees

Order per row:
1. Registry (NO/FR only). A hit stops the search: no other source is tried.
2. Yahoo `"{name} {country} number of employees"`.
3. Homepage, then one About-type page if the homepage has no count.
4. Wikidata.
5. Bing News, if not run with `--no-news`.
6. LinkedIn, only if nothing else produced a figure and a slug was found.

| `_source` value | Gives | Weight | Typical confidence | Rate (req/s) |
|---|---|---|---|---|
| `brreg.no` | exact headcount (Norway) | 4.0 | always high (registry) | 5 |
| `annuaire-entreprises.data.gouv.fr` | SIRENE size band (France) | 4.0 | always high (registry) | 5 |
| `wikidata.org` / `wikipedia.org` | P1128 latest value / snippet | 3.0 | high alone if nothing conflicts | local dump (5 if `--wd-live`) |
| `stockanalysis.com` | snippet count | 2.5 | medium–high | via Yahoo |
| `company_website` | own site (homepage, About page, or a Yahoo hit on their domain) | 2.0 | medium; high with support | not rate-limited, bounded by workers |
| `linkedin.com` | public page size band | 2.0 | medium | 1, cookieless, 5 subdomain tries |
| `reveliolabs.com`, `globaldatabase.com` | snippet count | 1.5 | medium | via Yahoo (5) |
| `zoominfo.com` | snippet count | 1.2 | medium if uncontested | via Yahoo |
| `contactout.com`, `rocketreach.co` | snippet count | 1.0 | low–medium | via Yahoo |
| other domains, `bing_news:<outlet>` | snippet count | 0.8 | low unless supported | via Yahoo / 2 |
| `tracxn.com`, `buzzfile.com`, `allbiz.com`, `zippia.com`, `craft.co`, `naicslist.com`, `easyleadz.com` | snippet count | 0.5 | low | via Yahoo |

**Matching rules** (do not loosen them without measuring false positives):
- A Yahoo result counts only if `title_score ≥ 80`.
- A registry match needs `name_score ≥ 90`.
- A Wikidata label must start with the normalised query, score ≥ 90, and match on domain or country.
- A LinkedIn page is accepted on a domain match, or score ≥ 90 with no country conflict, or score ≥ 80 with a country match.
- Count extraction rejects years (1950–2035) and layoff, hiring, salary or percentage contexts.

**`decide()` confidence for employees.** One vote per source, using the highest-weight item from that source.
- Two exact figures are "close" if they fall in the same LinkedIn band or within 1.5× of each other.
- **Exact figures:**
  - high if `(support ≥ 1.5 and conflict < support)` or `(weight ≥ 3 and conflict < 1.5)`.
  - medium if `(weight ≥ 1.2 and conflict < 1.5)` or `(support > 0 and support ≥ conflict)`.
  - otherwise low.
- **Ranges only:** high if from a registry; medium if overlapping support ≥ 1 or weight ≥ 1.5; otherwise low.
- **Output format:** an exact count as `1,234`, a range as `1,001-5,000`, an open top as `10,001+`.

## Sources: revenue

Order per row:
1. SEC (a CIK match needs score ≥ 92 for US companies, ≥ 97 otherwise; annual forms 10-K, 20-F and 40-F; us-gaap or ifrs revenue tags).
2. French or Norwegian registry. Norway's `regnskapsregisteret` needs `Accept: application/json`, or it returns XML.
3. Wikidata P2139.
4. Yahoo `"{name} {country} revenue 2025"`, only if there is no FY25 item of weight ≥ 3 yet.

| `revenue_source` value | Weight | Notes |
|---|---|---|
| `sec.gov` | 5.0 | readable name "SEC filing (10-K / 20-F)" |
| `brreg.no`, `annuaire-entreprises.data.gouv.fr` | 4.0 | registry accounts (`ca` = chiffre d'affaires) |
| `wikidata.org`, `company_website` | 3.0 | |
| financial sites (`stockanalysis.com`, `macrotrends.net`, `finance.yahoo.com`, …, the `FIN_SITES` list) | 2.5 | |
| `wikipedia.org` | 2.0 | |
| other web source with a stated year / without one | 1.5 / 1.0 | |
| estimate sites (`zoominfo.com`, `rocketreach.co`, `growjo.com`, …, the `ESTIMATE_SITES` list), or estimate wording | 0.8 | `revenue_type = estimate` |

**Revenue confidence:**
- **FY25 reported figures**, where two figures agree if within ±20%:
  - high if `(weight ≥ 3 and conflict < 1.5)` or `(support ≥ 1.5 and conflict < support)`.
  - medium if `conflict < max(1.5, support)`.
  - otherwise low.
- **No FY25 figure**: take the nearest year. Confidence is medium if weight ≥ 2.5 or support ≥ 1.5 (±25%), otherwise low.
- **Estimates only**: medium if support ≥ 1.5 (±30%), otherwise low.
- **Currency**: converted with the fixed `FX_PER_USD_2025` table. FY25 means a fiscal year ending in 2025.

## Output schema

What the scripts write today:

| Pass | Results columns |
|---|---|
| employees | `AccountID, Company_name, website, country, employees, source, confidence, source_url, website_found` |
| revenue | `…, employees, employees_source, employees_confidence, revenue_usd, revenue_source_name, revenue_reported, revenue_fiscal_year, revenue_is_fy25, revenue_type, revenue_source, revenue_confidence, revenue_source_url, revenue_check` |

The full per-source evidence (`via, src, value/lo/hi, weight, url, snippet`) is kept in `results.jsonl` and on the **Evidence** sheet. The workbook sheets are Results, Summary, Sources, ByCountry and Evidence, plus `summary.json` (or `results_rescored_summary.json` from a rescore).

**The client deliverable must follow foundations §5.** Build it as a merge/export step and leave the live scripts alone:

```
employees | employees_confidence | employees_source | employees_source_url | employees_evidence
revenue_usd | revenue_confidence | revenue_source | revenue_source_name | revenue_source_url | revenue_evidence
         | revenue_reported | revenue_fiscal_year | revenue_is_fy25 | revenue_type | revenue_check
website_found | website_found_source
```

- Rename the employee pass's `source/confidence/source_url` to `employees_*`, and fill in `employees_source_url`, which the revenue pass currently drops.
- Move `revenue_confidence` and `revenue_source` up to sit right after `revenue_usd`.
- Build `<field>_evidence` from the strongest evidence snippet (about 300 characters), or leave it on the Evidence sheet if the client layout has no room.
- Use the same names in every run. Never mix the old and new names in one deliverable.

## Process

1. Do the intake and check for unmapped countries. Confirm the target fields and year with the user.
2. Smoke test 20 rows, then a 1,000-row pilot (seed 2026). Report coverage overall and split by with/without website, the confidence mix, the chosen-source mix, rate/min and the Yahoo-floor ETA from the Summary sheet.
3. Spot-check about 20 pilot rows by hand: a few of each confidence level and several from the weak sources.
4. Full run in the background with `keep_awake.py` and `block_guard.py` running alongside. Watch the progress line `i/N found=… high=… retry=… yahoo_fail_last500=… yahoo_empty_last500=… rate=…/min eta=…h`.
5. Run the revenue pass after the employee run, or chain it with `run_revenue_full.ps1`. Pass `--employees <run>/results.jsonl` so the columns merge and `revenue_check` can run.
6. Optionally re-score offline from the saved evidence, then build the client export in the §5 layout.

## QA and sanity checks

- **`revenue_check`**: revenue per employee below $5k or above $10M is flagged `implausible`, and confidence is forced to low unless the figure came from SEC or a registry. About 12% of pilot rows were flagged.
- Compare the pilot against benchmarks:
  - **Employees** (`speedtest_v3`, 1,500 rows): 302 rows/min at 5 req/s, 71.3% coverage, 59.5% exact (not a range), confidence high 294 / medium 445 / low 331.
  - **Revenue** (`revenue_pilot_v2`): 45.8% any revenue, 18.3% FY25. India 82%, USA 69%, Brazil 13%.
- **Errors**: the `Errors` metric should be about 0, and a rising `retry=` count means Yahoo is blocking.
- **ByCountry sheet**: investigate any big country with coverage far below the others (usually a missing alias or a non-Latin name).

## Lessons and pitfalls

- **Yahoo is the bottleneck.** One IP holds about **5 req/s for hours**. At 7 req/s combined (employees 5 + revenue 2), Yahoo dropped 25–50% of connections after about 4.5 h. The pipeline retries silently, so the retry count stayed near 0 while speed halved. **Watch rows/min, not failures.** Keep the combined rate on one IP at 5 or below; to go faster, add IPs with `--shard`.
- **Bing**: web search serves decoys, and Bing News found employee counts for only ~1.4% of companies at 365 MB per 1,000 rows. Always use `--no-news`.
- **LinkedIn**: guest pages return 999 if cookies persist, so the cookieless sessions are mandatory. LinkedIn only gives size bands, so a LinkedIn-first design (v1) reached 55% coverage with a ~77 h projection and was dropped.
- **Wikidata**: short aliases ("Reliance") match long names falsely unless the label must start with the query. Keep the prefix rule.
- **Revenue**: parent vs subsidiary confusion and widely varying aggregator estimates are the known weak spots. Leave them at low or medium confidence; never upgrade them by hand.
- **Laptop**: on battery it sleeps after 10 minutes and Wi-Fi resets stall the run, so start `keep_awake.py` with every long run.
- **Resuming**: a half-written last jsonl line is skipped safely. Rows with a non-200 Yahoo response are not written (marked retry), so a rerun fetches them again.
- **Snippets**: `--keep-snippets` costs about 3.4 MB per 1,000 rows but is what makes `--rescore` possible. Use it on revenue runs.

## Handover

Report for each field:
- Fill rate, overall and with/without website.
- Confidence mix, and the top 10 chosen sources.
- ByCountry outliers.
- Count of rows flagged by `revenue_check`, and the FY25 share against the any-year share.
- Rows still marked retry, and the exact resume command.
- Known weaknesses (parent/subsidiary confusion, estimate spread).

Deliver the client export in the §5 layout alongside the raw `results.xlsx`.
