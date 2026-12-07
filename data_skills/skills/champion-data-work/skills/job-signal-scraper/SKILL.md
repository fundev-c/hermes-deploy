---
name: job-signal-scraper
description: Scrape job postings and careers pages for a list of companies (name, website, country). Finds and validates each career page, detects the ATS or external job board behind it, writes one row per job, harvests company email and phone with confidence and evidence, cleans jobs into a fixed schema, and tracks jobs that close between runs. Use for "jobs data", "hiring signals", "careers page", "which ATS", "job board", "scrape openings", "closed jobs", "company contacts from website", or reruns of the data_scraper090 / job-harvester / million-company scrapers.
---

# Job signal scraper

Read `../../foundations.md` first. It covers intake, staged rollout, checkpoints, rate limits, the output workbook, and the mandatory confidence + source columns. This skill adds the job-specific parts.

## When to use

- A list of companies needs its open jobs, career-page URLs, ATS/board vendor, or hiring signals.
- You need company-level email or phone harvested from the company's own site. This scraper already collects them on every run.
- You want to recheck whether previously scraped jobs are still open, or to clean a scraped job file into the client schema.

Not for: contact lists built from directories (use `directory-list-builder`), or employee and revenue counts (use `firmographic-append`).

## Picking the implementation

Paths are relative to `C:\Users\harsh\OneDrive\Desktop\Downloads\PS-2\Champion\`.

| Need | Use | Why |
|---|---|---|
| **Default.** Depth plus contacts plus board attribution, up to ~100k companies, resumable | `ajay repo\data_scraper090\` | 54-column contract. Per-fact source/confidence/evidence. PSL domain boundaries. A resume ledger. No LLM in the main run. ~18 companies/min at 25 workers, so ~3.9 days per 100k. |
| Extraction quality matters more than contacts, or you need its fixes | `ajay optimized\data_scraper090\` (branch `fix/extraction-gaps`, partly uncommitted) | Taleo pagination, Workday/Dayforce canonical URLs, own-country row scoping, rejection of apply-button text and PDF noise, a recognised long-tail vendor tier. **It has no `contacts.py`, PSL or board registry.** The two copies have diverged (see Pitfalls). |
| Cleaning any scraped jobs file into the client schema | `ajay optimized\data_scraper090\job_data_cleaner\clean_jobs.py` | A post-processing step that keeps existing values and never invents any. |
| Recurring (daily) tracking of a smaller list (≤ ~10k), with closed-date history and English-normalised fields | `job-harvester\job-harvester\` | Detects jobs via ATS JSON APIs, uses the LLM for extraction, keeps SQLite snapshots, writes a review queue, and runs as a daily GitHub Action. |
| Breadth over 1M+ companies, shallow (≤20 jobs per company), no contacts | `URL & job scraper\million\main.py` | asyncio/aiohttp with a per-host delay. Checkpoints every 5,000 rows. 25 columns. |

If the user doesn't specify, use `ajay repo\data_scraper090` and run `clean_jobs.py` on its output when the client wants the slim schema.

## Commands (data_scraper090, the default)

Run from the project folder. Input is read **by column position** (name, website, country), not by header, so reorder the columns before running.

```powershell
# Smoke / pilot. A fixed seeded sample keeps runs comparable.
python run_scraper.py --input in.xlsx --output pilot_v1.csv --sample 100 --seed 42 --workers 25 --no-resume
python run_scraper.py --input in.xlsx --output smoke.csv --limit 20

# Full run. Resume is the same command with no flag (the ledger is <output>.csv.state).
python run_scraper.py --input in.xlsx --output company_jobs_output_v2.csv --workers 25

# Retry only transient failures (Unreachable / Career Page Not Found / Extraction Unsupported / Error)
python run_scraper.py --input in.xlsx --output company_jobs_output_v2.csv --workers 25 --retry-failures

# Inspect one company: career page, contacts, board, first 20 jobs
python run_scraper.py --input in.xlsx --verify "Example GmbH"
```

Other flags:
- `--offset N`: skip the first N companies.
- `--countries "Germany,USA"`: filter by country.
- `--no-search`: turn off the website lookup by company name.
- `--internet-job-fallback`: off by default because it attributed other companies' jobs. Don't turn it on.
- `--report-outbound-hosts hosts.csv`: rank job-board hosts the registry doesn't recognise yet.

Post-run tools:

```powershell
python tools/segregate_contacts.py out.csv --by best           # or --by email / --by phone; --outdir DIR
python -m job_scraper.llm_extract out.csv --output out_enriched.csv   # optional LLM pass, OPENROUTER_API_KEY; --model (default openai/gpt-4.1-mini)
python -m job_scraper.recrawl_closed_check out.csv --interval-days 7
python tools/benchmark.py before.csv after.csv --target 100000
python tools/diagnose.py out.csv --generic-only                # why "Extraction Unsupported" pages yield nothing
python tools/sample_unsupported.py out.csv sample.csv --n 100 --seed 42
python tools/harvest_public_suffix_list.py ; python tools/harvest_broadbean.py   # refresh bundled data on purpose only
```

Cleaner (from the `ajay optimized` folder). It refuses to overwrite its input. `--llm-results` reuses the sidecar and makes no API calls.

```powershell
python .\job_data_cleaner\clean_jobs.py in.csv --output .\job_data_cleaner\output\in_cleaned.csv `
  --llm-results in.csv.llm_results.jsonl --report .\job_data_cleaner\output\in_report.json
```

job-harvester takes `companies.csv` (`name,domain`; domain is optional):
- `python run.py --limit 10` for a smoke test.
- `python run.py` for a full run.
- `python run.py --retry-failures` to retry companies marked `review_needed`.

The model, `max_jobs_per_company` (200), `politeness_seconds` (1.0) and the browser setting all live in `config.yaml`.

million: `python main.py --input-csv in.csv --output-jobs jobs.csv --concurrency 150 --delay 0.4 --checkpoint-every 5000` (`--resume` is on by default; there are also `--start` and `--limit`). The input needs a `Company` or `Company Name` column.

## Intake

Beyond foundations §1:
- Confirm the input column order is name, website, country. The country column drives E.164 phone parsing and own-country job scoping, so fill it in.
- The website column is filled by hand. The scraper recovers domains from annotated values by reading only from the **start** of the value, and blanks anything it can't recover. Report how many rows have no usable website.
- Ask whether the client wants the 54-column contract, the cleaned slim schema, or job-harvester's 16-field English workbook.
- Ask whether jobs outside the company's own country should be kept. The optimized branch and job-harvester drop them or flag them.
- **Use a new output filename after any schema change.** Resume keys on company and website only, so an old CSV would leave the new columns blank. `--no-resume` *appends* rather than truncating, so it duplicates rows unless you also use a fresh `--output`.

## Process (data_scraper090)

1. **Normalise the website** (or look it up by name through web search, unless `--no-search` is set). Rows with no website end as `Website Unreachable`.
2. **Find the career page.** Candidates are tried in this order, and each one's `career_page_discovery_method` is recorded:
   1. `homepage_link`: career links on the homepage, up to `MAX_CAREER_LINKS` × 3, ranked.
   2. `common_path_probe`: the first 4 common paths (`/careers`, `/career`, `/jobs`, `/jobs/careers`, …, plus `/karriere`, `/stellenangebote` and others).
   3. `web_search`: used only when no strong homepage career link exists. There is a circuit breaker: after 5 transport failures in a row the search engine is skipped for 300 s.
   4. `homepage_jobposting`: JSON-LD job postings found on the homepage itself.

   Candidates are scored (career-path words, ATS URL, career root). A candidate must pass `validate_career_page` or be a recognised ATS. A page that explicitly says there are no openings ends as `No Jobs Found` with High confidence.
3. **Detect the ATS or board.** It checks three things:
   - 25 ATS URL patterns in `ats.ATS_URL_PATTERNS`. This is the only source of account slugs and the only route to a vendor API parser.
   - Seed board domains.
   - 1,748 boards in `job_scraper\data\job_boards.json`, matched by exact hostname.

   Detection methods, strongest first: `http_redirect`, `meta_refresh`, `iframe`, `js_redirect`, `career_url_pattern`, `script_embed`, `outbound_link`. A target on the company's own domain is never reported as an external board.
4. **Extract jobs.** Structured sources come first: vendor APIs, then JSON-LD/microdata, then the generic parser. Pagination and detail pages are followed up to `MAX_JOB_DETAIL_PAGES` (50 here, 30 in the optimized copy) and `MAX_JOBS_PER_COMPANY` (200). JavaScript-only or blocked pages are rendered in Playwright (`BROWSER_WORKERS` = 4), and renders are cached in `.browser_cache` for 7 days.
5. **Harvest contacts.** Pages already fetched are read first, then at most 3 more pages (`MAX_CONTACT_PAGES`). For DE/AT/CH it tries `/impressum` first; elsewhere it tries `/contact` first.
   - Emails: obfuscated addresses (`[at]`/`[dot]`) are expanded. `noreply@`, sprite filenames and placeholder domains are rejected.
   - Phones: VAT and trade-register numbers are stripped first. Numbers are validated with libphonenumber and normalised to E.164.
6. **Write rows.** The output is flushed after every company, and a torn final row is truncated on restart. Then the ledger entry is written. Companies with no jobs keep one status row each.

Concurrency: 25 company workers is the measured knee. With 4 parallel fetches per host and 24 per process inside each company, `CONNECT_TIMEOUT` is 10 s and `DEFAULT_TIMEOUT` is 18 s.

## Output schema

The full column lists for all four implementations are in `references\output-schemas.md`. The mapping to the foundations §5 pattern, and the rubric, are in `references\confidence-mapping.md`. In short:

| Fact | Value | `_confidence` | `_source` | `_source_url` | `_evidence` |
|---|---|---|---|---|---|
| email | `company_email` | `email_confidence` | `email_source` | `contact_page_url` | `email_evidence` |
| phone | `company_phone` | `phone_confidence` | `phone_source` | `contact_page_url` | `phone_evidence` |
| career page | `career_page_url` | *derived* (see reference) | `career_page_discovery_method` | `career_page_url` | `career_page_status` |
| ATS / board | `job_board_vendor` (+`_account`, `_type`) | *derived* from detection method | `job_board_detection_method` | `job_board_url` | `job_boards_all` |
| job row | the job fields | `extraction_confidence` | `source` | `job_url` | `extraction_evidence` |

The native scraper names differ from the foundations pattern. Its confidence values are Title Case (`High`/`Medium`/`Low`), and `contact_page_url` is shared by email and phone. When delivering:
- Keep the native columns.
- Add the derived career-page and board confidence columns.
- Write the confidence values in lowercase in the client sheet.

Fields filled by `llm_extract` are tagged `llm` and capped at `medium`.

**Never pattern-generate emails** (e.g. `firstname@domain`). Only addresses actually seen on a page are allowed. Named-person addresses carry `email_is_role_based = False`, so filter on that before any outreach.

## Cleaning

`clean_jobs.py` writes the fixed `OUTPUT_COLUMNS` schema. The README calls it 26 columns; the code currently lists 28, including `status`, `salary_disclosed` and `source`. Check `OUTPUT_COLUMNS` and match the client's sample.

How it cleans:
- Existing values are kept.
- Missing education, experience and seniority are extracted conservatively from the title and description.
- Education level, stream and qualification are classified independently. Ordinary workplace "training" does not become Vocational Training.
- Values like `none/null/nan/n/a/not specified/unknown` become blank.
- **Facts that aren't in the source stay blank.** Never invent salary, education, experience or dates.

The `--report` JSON gives coverage for each field, so put it in the Summary sheet.

## QA

- **Release gates** (PRD §4):
  - Offline tests pass: `python -m unittest discover -s tests`.
  - No net contact-fill loss against the previous run on the same sample. The noise floor is ±2 companies per 100, so check whether a "lost" company's `career_page_url` is empty before calling it a regression.
  - No company loses jobs it had before.
  - Throughput doesn't regress.
  - The `dns` failure count stays flat.
- **Measurement protocol:** use `--sample 100 --seed 42 --workers 25 --no-resume` and clear `.browser_cache` first. `benchmark.py` reports companies/min over the middle 20–70% of completions, plus `tail%` and `dns`. Total wall-clock on 100 rows is dominated by stragglers and is not a valid comparison.
- **Spot-check (skeptic pass):** check about 20 companies with jobs against their live pages. The known failure modes are:
  - apply-button text or "share your CV" picked up as job titles
  - PDF posters or CSR reports picked up as jobs
  - global Workday rows on a country entity
  - jobs from a similarly named company
  - the same job twice under two hosts or page aliases
  - dead detail URLs
- **Contact tiers:** `segregate_contacts.py --by best` collapses the output to one row per company and writes `_contacts_high/_medium/_low/_none.csv`, with counts per country. Report the weak markets. On the sample, usable contacts were US 74%, DE 43% and BR 12%.

## Recurring and closed-job tracking

- **data_scraper090:** `recrawl_closed_check` re-fetches active job URLs older than `--interval-days`. A job is closed only by a definite HTTP removal, explicit closed-job text, or a redirect to a generic career landing page. **A missing JSON-LD block alone does not close a job.**
- **job-harvester:**
  - `out\state.db` keeps snapshots. A job that disappears between runs gets `Job Status = Closed` and a `Deleted/Closed Date`.
  - Jobs whose description hash hasn't changed are not re-extracted.
  - `.github\workflows\harvest.yml` runs at 03:30 UTC (09:00 IST) and commits `state.db` and the xlsx back.
  - Never delete `state.db` or gitignore `out\`, or the closed-date history is lost.
  - Companies with no career page found go to `out\review_queue.csv` with a reason.

## Pitfalls

- **Two diverged copies.** `ajay repo` has contacts, PSL, the board registry and the resume ledger. `ajay optimized` has the extraction-quality fixes (`PROGRESS_NOTES.md` §4) and was tuned only on B-named companies. Before a production run, tell the user which one you're using. Run a held-out 100-company sample from another part of the alphabet first.
- **Concurrency:** don't raise company workers above 25. At 50 it was 13% faster but lost 35% of the data and doubled DNS failures. The other rejected ideas are in PRD §7; don't retry them.
- **TLS context:** keep urllib3's TLS context. With stdlib `ssl.create_default_context()`, WAFs returned 403 on 4 of 6 hosts.
- **Domain boundaries:** use the bundled Public Suffix List, never label counting. Label counting falsely merged 6,288 hosts (e.g. every `*.sch.uk` school treated as one organisation).
- **Off-domain emails:** these are capped at Medium. A `mailto:` link proves an address exists, not whose it is.
- **Caps:** some companies stop at exactly 50 detail pages. Note this in the handover.
- **Storage:** keep large outputs and `.browser_cache` outside OneDrive for full runs. A 100k output is about 1.3 GB.
- **LinkedIn:** never log in or scrape LinkedIn for jobs. It is recorded only as an aggregator board when a career page links there.

## Handover

Report:
- Companies processed, and the count for each `job_status`: jobs found, `No Jobs Found`, `Career Page Not Found`, `Extraction Unsupported`, `Website Unreachable`.
- Job rows, and companies with at least one job.
- Contact tiers overall and per country.
- The top ATS/board vendors.
- Companies that hit the caps.
- Which implementation and branch was used.
- The exact resume and `--retry-failures` commands.
