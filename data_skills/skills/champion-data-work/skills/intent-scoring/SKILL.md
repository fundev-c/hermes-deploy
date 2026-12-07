---
name: intent-scoring
description: Score account intent, classify sector and size band, and enrich a company list against a client brief (e.g. Lenovo hardware keywords, careers/jobs, news). Use for "intent score", "technology intent", "sector classification", "size band", "fill the Sample_Intent layout", "510k accounts", "Lenovo enrichment", "hardware keyword tags", "client brief enrichment", "rules then LLM then review queue". It runs evidence first: deterministic rules, then a budget-capped LLM on failures only, then a human review queue.
---

# Intent scoring and client-brief enrichment

Read `../../foundations.md` first. It covers intake, the staged rollout, checkpoints and the mandatory confidence + source columns. This file only adds what is specific to intent and client-brief work.

## When to use

- The client wants every account graded or prioritised: an intent score, a status, a trend or a priority, plus technology columns (ERP, CRM, HCM, cloud, hardware) in a fixed layout. Use the **AI intent search** pipeline.
- The client hands over a brief (a keyword list, target product segments, "who is hiring IT", "recent news events") and wants per-company tags with evidence. Use the **pipeline-v2** pattern: rules, then LLM, then review.
- Sector or size classification on its own also lives here. Firmographic *values* such as raw employee or revenue numbers belong to `firmographic-append`. Pure tech detection without scoring belongs to `technographics`. Job-row scraping as the main deliverable belongs to `job-signal-scraper`.

## Reference implementations

| Implementation | Path | Use it for |
|---|---|---|
| Evidence-first intent pipeline (510k) | `AI intent search\` | intent score, sector, size band, the 10 tech columns, audit file, QA gate |
| Client-brief enrichment v2 (Lenovo) | `pipeline-v2\` | domain verify, careers/ATS, jobs, news events, hardware keyword tags, review queue |
| Specs | `Intern Playbook - Lenovo Enrichment (Internal Only).md`, `INTERN_HANDOFF_100_TEST.md` (root; an identical copy is in `pipeline-v2\`) | scope, policy, test ladder, output schema |
| v1 (superseded) | `100_test files\100_test-main\` | reference only |

All paths are relative to `C:\Users\harsh\OneDrive\Desktop\Downloads\PS-2\Champion\`. Stage-by-stage details, commands and config are in `references\intent-pipeline.md` and `references\brief-enrichment.md`. The column schemas and the confidence mapping are in `references\output-schema.md`.

Core commands:

```bash
# AI intent search
python -m pipeline.stage01_sample --tag pilot1k --size 1000 --seed 20260909   # freeze a reproducible sample
python run_pipeline.py --country Australia --firmographics /path/to/dnb.csv    # pilot one country
python run_pipeline.py --from-stage classify --to-stage export --sample sample10k --tag sample10k_v4b
python -m pipeline.stage45_llm_sector --country Australia --dry-run            # size the LLM bill, no calls
python run_pipeline.py --only llm_sector --country Australia --llm             # then --only classify
python subset_web_verified.py <tag>; python compare_sample.py; python audit_precision.py -n 80

# pipeline-v2
python smoke_test.py                                                           # offline, must pass
LLM_PROVIDER=none python run_pipeline.py --input companies_100.csv --outdir out_det   # deterministic baseline
python run_pipeline.py --input companies_100.csv --outdir out --workers 8
```

## Intake: from the client brief to signals and layout

1. **Input.** Use the key column (`KEYID`/`ID`), name, country and website. Optional inputs are `DUNS_NUMBER` and an employee size. AI intent search matches its columns by header name. pipeline-v2 accepts `Company_Name|name|company`, `WEBSITE|domain|website|url` and `COUNTRY|country`.
2. **Target layout.** Get the client's sample sheet (e.g. `Sample_Intent.xlsx`) and copy its column order and header rows. If the layout has no room for confidence/source columns, ship it as the main sheet and add the audit file or sheet keyed by ID (foundations §5).
3. **Split every requested column into one of three classes.** Record the class in the plan and tell the client.
   - **Observable**: DNS, HTTP or job text can prove it (ERP, CRM, HCM, cloud, analytics, networking, careers, news).
   - **Not observable**: only a sector × size inference can fill it (client fleets, workstations, server infra, CPU components). These are never `high`.
   - **Computed**: score, status, trend, priority.
4. **Turn the brief into machine-readable rules before any scraping.**
   - **Keyword brief** (pipeline-v2): build `keyword_dictionary.json`. Each entry is `{term, segment, list_type, brand, aliases[], signal}`. `list_type` 1 = the client's own brand, 2 = competitor brand, 3 = generic brand term, 4 = category. Clean `brand` and add short-form `aliases` (ProLiant, PowerEdge, ThinkPad) by hand. That pass is what makes the tagging accurate.
   - **Tech/intent brief** (AI intent search): edit `rules\fingerprints.yaml` (detection rules with `source, match, slot, value, vendor, tier, rank`) and `rules\playbook.yaml` (size-band defaults, sector overrides, `countries:` layer, `new_prospect`). Edit `rules\sectors.yaml` (the 23-sector enum, `strong_keywords`, multilingual keywords) only if the client's sector list differs.
5. **Fill-rate targets.** Agree per-field targets up front, not 100% everywhere. The Lenovo targets on 100 rows were: domain ≥90%, careers 55–70%, ≥1 job 45–60%, digital stack 80–90%, hardware tag 25–45%.

## Stages

**AI intent search** (`run_pipeline.py` STAGES, in order):
`ingest → firmographics → dns → http → probe → asn → fingerprint → llm_sector → llm_check → classify → assemble → score → export`.

- `firmographics` runs only with `--firmographics <D&B file>`.
- `llm_sector` and `llm_check` run only with `--llm`.
- `--no-probe` and `--skip-http` drop those stages.
- Every stage is idempotent and keyed on domain or `KEYID`. Rerunning resumes, and DNS and HTTP retry earlier timeouts.

**pipeline-v2**, per company:
`domain resolve+verify → (LakeStream /api/enrich + tech_stack, optional) → homepage fetch → careers/ATS find → job extract → news collect → keyword tag → rollup → needs_review flag`.

State is kept in `<outdir>\state.sqlite3`. Rerunning skips finished companies, and the page and LLM caches mean nothing is paid for twice.

**The three-pass rule** (both pipelines):

1. **Deterministic first.** ATS JSON feeds, JSON-LD, link scan, exact word-boundary name/keyword matching, DNS/HTTP fingerprints, name/site/TLD sector rules.
2. **LLM only on failures or ambiguity.**
   - It never sees a row that pass 1 already solved.
   - Answers are limited to a closed list; anything outside it is discarded.
   - Results are cached, and spending stops at a hard budget cap.
3. **Human review queue** for whatever is left (see below).

## Scoring (AI intent search, `pipeline\stage70_score.py`)

- **Raw score.** Start from the size-band base: Enterprise 80, MidMarket 70, SMB 65, Micro 50. Then apply modifiers that need something observable:
  - +8 migration in progress (mixed SPF, mixed ATS, mixed workplace)
  - +6 hiring active
  - +5 refresh due (stale stack, stale TLS, no HTTPS)
  - +4 data-intensive sector
  - +3 when there are ≥3 confirmed cells; −6 when a domain has 0 confirmed cells
  - −8 no web presence, or a shell entity (no MX and no HTTP)
  - −8 holding entity
  - Clamp the result to 0–100.
- **Calibration** uses percentile bands over the scored scope: Critical top 5%, High next 15%, Medium next 30%, Low next 30%, Very Low last 20%.
  - Cuts fall on raw-score *values*, so identical evidence never ends up in two bands.
  - The score is then rescaled into its band window so it agrees with the Status/Trend/Priority mapping (95–100 = 0-30 Days/Weekly/High … 0–49 = 6-12 Months/Yearly/Low).
  - `--absolute-bands` switches back to the prompt_4 fixed thresholds.
- **Scores are relative.** A per-country run ranks only within that country, so keep the scope the same for each delivery.
- **Sizing.** Use the reported size or the D&B join. Otherwise use `cohort_trusted`: the modal band of a cohort that is ≥80% one band. Otherwise use the country-sector median (fallback: country median, then global median; cohorts under 20 rows are ignored). Never infer size from the legal name. Never use how many companies share a domain as a size signal.
- **Client-brief tags** (pipeline-v2 `lenovo_match.rollup`): per segment, prefer list 1/2 brands and the `user` read over the vendor/reseller read. Confidence starts at 0.5, then +0.25 for list 1/2, +0.15 for a `user` read and +0.05 when there are several hits, capped at 0.95. A list-2 competitor hit is a displacement signal. A list-4 category hit is weak on its own.

## Output schema

Every value cell needs `_confidence`, `_source`, `_source_url` and `_evidence` (foundations §5). The pipelines already produce the raw material: the AI intent search audit file and the pipeline-v2 `domain_confidence`/`*_method`/`*_evidence` fields. Map them as follows; the full columns are in `references\output-schema.md`.

| Existing signal | → `_confidence` |
|---|---|
| Tech cell evidence tier `confirmed` | high |
| Tech cell tier `probable`, or a playbook default where size **and** sector are both strong (FR6 Medium) | medium |
| Any other playbook default (`unverified`) | low. Workstations/Components are never high. |
| Sector method `name` / `site` / `tld` | high |
| Sector method `llm_agreed` (two model families agree) | medium (LLM cap) |
| Sector method `llm` (one model) or `weak` | low |
| Size method `reported` | high (flag foreign subsidiaries; see pitfalls) |
| Size method `cohort_trusted` or `observed_*_saas` | medium |
| Size method `assumed_*` | low |
| Intent score / status / priority | the row's `Data_Confidence` (High/Medium/Low); source `stage70_score`; evidence = `Score Reasons` |
| pipeline-v2 `domain_confidence` | ≥0.75 high · 0.60–0.74 medium · <0.60 low (and goes to the review queue) |
| pipeline-v2 segment confidence | ≥0.90 high (named brand + user read) · 0.75–0.89 medium · <0.75 low |

Source names to use:
- `dns_mx`, `dns_txt`, `spf`, `http:<rule_id>`, `asn`
- `dnb`, `client_file`, `cohort`
- `playbook:<sector>/<band>`
- `llm:<model>`
- `ats:<vendor>`, `jsonld`, `link-scan`, `common-path`, `heuristic`
- `news:<feed>`, `keyword:<term>`

**The playbook exception to "never fabricate".** The intent deliverable's QA gate forbids blank cells. So cells that can't be observed are filled from the playbook, and they *must* carry the source `playbook:<sector>/<band>` and confidence `low` (or `medium` per FR6). The client must be told they are inferences. Brief-enrichment tags never use a playbook: no quote means no tag. Leave those cells blank and give a reason.

## QA

- **QA gate** (`stage80_export`): rejected rows go to `intent_<tag>_rejects.csv`. The gate checks:
  - No blanks, `N/A`, hedging words, pipes or newlines.
  - At most 6 words, except the Components column.
  - Score agrees with Status/Trend/Priority.
  - Every row and tech cell has a valid grade.
  - Row count and input order are preserved.
- **Compare to the sample:** `python compare_sample.py` gives agreement per column against `Sample_Intent.xlsx`. Expect high agreement only on observable columns (pilot: Cloud 68%, HCM 47%, others 0–6%). Report that split honestly.
- **Precision audit:** `python audit_precision.py --country <c> -n 50` replays confirmed-tier evidence against the raw captures. Anything under 100% means a rule bug.
- **Coverage delta:** `python coverage_report.py --tag sample10k --save-baseline before.json`, change the rules, rerun, then `--baseline before.json`. Measure every rule change on a frozen sample (`stage01_sample`).
- **Web-verified subset:** `python subset_web_verified.py <tag>` writes `intent_<tag>_web_verified.csv`, which has only the rows whose site was fetched. Lead with this file while the crawl is incomplete.
- **Tests:** `python -m pytest tests/ -q` (AI intent search) and `python smoke_test.py` (pipeline-v2) before any full run.
- **Hand check:** a precision check of ≥85% on 100 rows before scaling (playbook Gate 1). Then measure pages/hour at 500 rows and cost per 1,000 at 1,000 rows. The full run is sharded into 10–25k batches.

## Review queue

- pipeline-v2 writes `review_queue.csv` for rows where `domain_confidence < 0.6`, or where the careers page was not found and no jobs were found.
- In AI intent search, the reviewable rows are those with sector `llm` that `llm_check` didn't confirm, those using `assumed_*` size, and those with `Data_Confidence = Low`. Filter them from the audit file.
- In each queue row, put the candidate value, the evidence and the reason it was queued, so a reviewer can accept or reject it without refetching.
- Bring the list of ambiguous tags back to tune the keyword dictionary.

## Pitfalls

- **No LinkedIn scraping at scale** (playbook rule 3; handoff §6b). LinkedIn is a manual spot-check only. Google Jobs is supplementary and low volume through LakeStream. ATS boards are the legitimate job portals.
- **LLM goes through OpenRouter** (house rule), with Ollama as an option. Keys come from `.env` and never go into code or git. `LLM_PROVIDER=none` must always produce a full deterministic run.
- **Run `llm_sector` after the crawl, never before.** Crawling first leaves 14.7% residue against 59.8%, so it is about 4× cheaper. Batches are 40 rows mapped by index to `KEYID`. `llm_check` refuses to run if the second model is the same as the first.
- **Keep the intent DB outside OneDrive.** It defaults to `C:\intent-data` (`INTENT_DATA`) and grows to about 50 GB. Only one process may use it at a time; a "readonly database" error is a WAL race, so wait and rerun.
- **DNS concurrency ≤80.** Use 60 across 6 resolvers; at 250 the resolve rate silently falls to 39%. HTTP needs the per-domain `HTTP_DEADLINE`.
- **Fingerprint rules need a `rank`.** Below `MIN_RANK_FOR_CELL` (30), evidence is recorded as "Observed But Not Used". A Proofpoint MX is real but doesn't answer the networking question.
- **Keep the wildcard-DNS canary in `stage12_probe`.** Without it the probe fabricates evidence: 7.6% of domains answer every label.
- **Size can be wrong for subsidiaries.** Reported employee counts are often global-ultimate totals, which over-sizes foreign subsidiaries.
- **Hardware brand is the hard field.** Expect about ⅓ coverage from job text and case studies. Don't force it.
- **pipeline-v2 source URL gap.** Tags all get the homepage as `source_url`, even when the hit came from a job description. `results.csv` writes `*_evidence` but not `*_source_url`. Fix both (tag per page) before the next delivery.
- **No em-dashes in text fields the pipeline writes** (house rule). Dedupe after ingest, not before.

## Handover

Report the following, then give the exact resume command (AI intent search: the checkpointed stage loop in `PRD.md` §11; pipeline-v2: the same `--outdir`):

- Rows scored.
- Fill rate per column, split into observed / playbook / blank.
- Mix of `Data_Confidence` and cell grades.
- Band shares against the targets.
- Rejects and review-queue counts with reasons.
- LLM spend against the budget (`qa_summary.txt` cost report).
- Agreement with the client sample.
- Known limits: hardware columns are inferred, there is no ground truth for intent, the share of rows with no website by country, and that scores are relative.
