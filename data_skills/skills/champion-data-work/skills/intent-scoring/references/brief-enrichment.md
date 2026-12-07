# Client-brief enrichment: pipeline-v2 (Lenovo pattern)

Root: `C:\Users\harsh\OneDrive\Desktop\Downloads\PS-2\Champion\pipeline-v2\`. The specs are `Intern Playbook - Lenovo Enrichment (Internal Only).md` and `INTERN_HANDOFF_100_TEST.md`, both in the Champion root.

## Modules
| Module | Does | Method labels (use as `_source`) |
|---|---|---|
| `domains.py` | Resolves a domain. Never trusts search rank: the homepage must state the company name (title, og:site_name or copyright, in any language). Aggregator sites are blocklisted. Ambiguous cases go to the LLM and then the review queue. | `provided+verified`, `deterministic`, `llm`, `deterministic-low`, `not-found` (+ `domain_confidence` 0–1) |
| `careers.py` | Finds the careers page in this order: ATS detection (Greenhouse, Lever, Ashby, Workable, Recruitee, SmartRecruiters, BambooHR), then a multilingual homepage link scan, then sitemap.xml, then common paths. | `link-scan`, `common-path`, `not-found`, plus `ats` = `vendor:slug` |
| `jobs.py` | Extracts jobs in this order: ATS JSON, then JSON-LD JobPosting, then heuristics (≥3 jobs), then the LLM. Sets an `it_procurement` flag on each job. | `ats:<vendor>`, `jsonld`, `heuristic`, `llm`, `heuristic-weak`, `none` |
| `news.py` | Collects news for a rolling `NEWS_WINDOW_DAYS` (183; `NEWS_SINCE` overrides it). Matches the exact name on word boundaries with no translation, dedupes, and classifies events (funding, mna, leadership, layoffs, ipo, product, expansion). Short or generic names get an LLM confirm step. | `news_method` |
| `lenovo_match.py` | Deterministic keyword tagging on word boundaries, with a `RISKY` set of common words (aspire, rog, unity, yoga, legion, apollo, precision, predator) that must be capitalised. Gives each hit a ±90-character snippet and a crude read (`user`, `vendor_or_reseller` or `unclear`), and `rollup()` combines hits per segment. | `keyword:<term>` |
| `llm.py` | One `ask()` for everything, with a SQLite cache, a cost meter and a hard stop at `LLM_BUDGET_USD`. Past the budget it fails closed and pass 3 picks the row up. | `llm:<model>` |
| LakeStream (optional) | `/api/enrich` returns industry, NAICS/SIC, employee and revenue ranges and a description. `/api/scrape/execute` with `data_types:["tech_stack"]` returns the digital stack. Auth is the `X-API-Key` header, with `LAKESTREAM_URL` and `LAKESTREAM_API_KEY` set in the environment. Skip it with `--skip-lakestream`. | `lakestream:enrich`, `lakestream:tech_stack` |

## Knobs (env)
- `LLM_PROVIDER`: `openrouter` (default), `ollama` or `none`.
- `LLM_MODEL`: default `google/gemini-2.5-flash-lite`. `OLLAMA_MODEL`: default `qwen3:8b`.
- `LLM_BUDGET_USD`: default 5.0.
- `NEWS_WINDOW_DAYS` / `NEWS_SINCE`: the news window.

## Outputs (`--outdir`)
- `results.csv` (one row per company), `jobs.csv` (one row per job), `news.csv` (one row per article).
- `review_queue.csv` (rows with `needs_review` = 1), `qa_summary.txt` (scoreboard and LLM cost).
- `state.sqlite3` and `cache.sqlite3` for resume.

## Playbook target schema (what the client asked for)
- **Parent row:** `company_id, name, domain, resolved_url, crawl_status`, then the client's firmographics passed through.
- **Per segment** (`servers_`, `pc_workstation_`, `laptop_`, `storage_`): `brand, list_type, evidence, source_url, confidence`.
- **Job rollup:** `open_reqs, it_reqs, sample_titles, location_mix, dept_mix, hiring_hardware_signals`.
- **Assessment:** `install_base_read, displacement_flag, confidence_tier, sources, last_crawled`.
- **Child table** (one row per posting): `company_id, job_title, department, location, seniority, posted_date, employment_type, jd_text, hardware_mentions, source_url`.
- **Delivery:** Parquet or CSV, plus an Excel view.

## Test ladder (don't skip a gate)
| Gate | N | Pass bar | Measure |
|---|---|---|---|
| 1 | 100 | Schema 100%; website captured on ≥90; every tag has evidence; hand-checked precision ≥85% | careers-found rate, jobs-with-descriptions rate |
| 2 | 500 | Fill rates hold | pages per hour at N workers, error rate |
| 3 | 1,000 | Projects to the full list inside the deadline | cost per 1,000, wall-clock projection |
| Full | ~300K | Sharded into 10–25K batches, checkpointed | merged into one file |

Throughput formula: `wall_clock_days = companies × pages_each / (pages_per_hour × 24)`. If it's too slow, cut pages per company first, then add workers and proxies, then send the plain-page tail to Firecrawl or Apify.

## Adapting to a new client brief
1. Turn the client's term sheet into `keyword_dictionary.json`. The current file has 133 entries shaped `{term, segment, list_type 1-4, brand, aliases[], signal}`. Then do the alias and brand pass by hand.
2. If the segments change, update the segment list in `run_pipeline.py` (`servers, pc_workstation, laptops, storage`) and in `lenovo_match.rollup`.
3. Adjust the rollup weights if the brief ranks signals differently (e.g. which list type counts as displacement).
4. Run `smoke_test.py`, then `LLM_PROVIDER=none` on 100 rows, then with the LLM, then the gates.
5. Fix the source URL gap before delivery: tag each page separately so a hit's `source_url` is the page it came from, and write `<seg>_source_url` into `results.csv`.

## Policy (from the playbook and handoff)
- Evidence or it didn't happen: every tag has a source URL and a snippet.
- Respect robots.txt and use per-domain delays.
- No LinkedIn scraping at scale. LinkedIn is a manual spot-check or a licensed API, and Deep must be told before anything automated touches it.
- Use the LLM through OpenRouter only, and keep secrets in env.
- No em-dashes in text fields.
- Dedupe after ingest.
- Checkpoint everything.
