# Data-job foundations

Rules every Champion data job follows, whatever its type. Read this before the job-specific skill. Where a job skill says something more specific, the job skill wins.

## 1. Intake: confirm before running

Before writing or running anything, establish:

- **Input file**: path, sheet, row count, and the header names actually used. Headers vary (`Company_name/website/country`, `PARTY_NAME/WEB_ADDRESS/COUNTRY`, `Company Name/WEB_ADDRESS/COUNTRY`), so detect them automatically and print the mapping.
- **Key column**: the stable ID (`AccountID`, `KEYID`, `ID`). If there is none, build one from a row index plus a normalised domain. Drop duplicate keys up front and report how many were dropped.
- **Target fields**: what the client wants added, in what column layout. If they supplied a sample output (e.g. `Sample_Intent.xlsx`), match its column order exactly.
- **Output folder**: write only where the user says. Never overwrite the input file or an earlier run folder.
- **Reuse first**: check the reference implementation named in the job skill before writing new code. Most jobs are a rerun or an adaptation of an existing script.

## 2. Staged rollout

1. **Smoke test** on 10–20 rows to check that it parses and the columns come out right.
2. **Pilot** on 100–1,000 rows, using `--sample N --seed S` or `--limit N` so the sample is reproducible. Report coverage per field, the confidence mix, rate/min and the projected ETA. Spot-check about 20 rows by hand against their sources.
3. **Full run** only after the user has seen the pilot numbers.

Run folders are named `smoke_*`, `pilot_*`, `speedtest_*`, `full_run`, or `*_v2`/`*_v3` for reruns after a logic change. Each run folder holds its own log, results and summary.

## 3. Resume and checkpoints

- Append every finished row to `results.jsonl` as you go: one JSON object per row, including evidence.
- On restart, skip any key already in `results.jsonl` unless it is marked `status: retry`. Rerunning the same command is how a run resumes.
- Every 500–1,000 rows, write a snapshot `checkpoint.csv` to a `.tmp` file, then rename it (`os.replace`) so a crash never leaves a half-written file.
- Cache fetches on disk (SQLite, or SHA-1-named files under `cache\<source>\`) so a rerun never refetches.
- Retry errors in a separate pass (`--retry-failures`, `rerun_*_errors.py`), never inline forever.
- For very large inputs (100k+ rows), stream the input and free memory after each checkpoint.

## 4. Politeness, rate limits, blocks

- Each source gets its own rate limiter in requests per second. Halve the rate on 429, 999, a CAPTCHA or a login wall, and creep back up on success.
- Proven ceilings on one IP: about 5 req/s on Yahoo search. At 7 req/s connections drop. LinkedIn ~1 req/s with cookies cleared on every request. Registries, SEC and Wikidata ~5 req/s. A crawl of company sites spreads across hosts, so allow about 1 request per second per host with high total concurrency.
- Judge throughput by **successful rows per minute**, not by the request rate or failure count. A silent slowdown is the usual sign of a block.
- To go faster, shard across IPs or machines (`--shard k/N`, split by a hash of the key) rather than pushing one IP harder.
- Use curl_cffi's Chrome impersonation for plain HTTP. Escalate to a real browser (Playwright, or Camoufox for Cloudflare) only for the hosts that need it. Never delete `%LOCALAPPDATA%\camoufox`.
- Bing serves decoy results to scripts, so don't trust Bing web results. Google is not scraped.
- Never log into LinkedIn or any other site to scrape it, and don't scrape LinkedIn at scale.

## 5. Confidence + source on every output value (mandatory)

Every output value you produce gets its confidence and source right next to it, whenever they are known.

**Column pattern**, placed immediately after each field:

```
<field> | <field>_confidence | <field>_source | <field>_source_url | <field>_evidence
```

- `_confidence`: `high`, `medium` or `low`. Blank only when the field itself is blank.
- `_source`: a short name from the job skill's fixed source list, e.g. `brreg`, `sec_xbrl`, `wikidata`, `yahoo:zoominfo`, `company_site`, `linkedin`, `wappalyzer`, `dns_mx`, `directory:<name>`, `llm`.
- `_source_url`: the exact page or API URL the value came from, when there is one.
- `_evidence`: the snippet, matched string or rule ID behind the value, trimmed to about 300 characters. Include it when it helps someone check the value. It can go only in the jsonl or the Evidence sheet if the client layout has no room.

**Default rubric.** Each job skill refines it for its own sources.

| Confidence | When |
|---|---|
| high | An authoritative source: a government registry, SEC filing, DNS record, or the company's own site stating the fact outright. Or two independent sources that agree. |
| medium | One reputable third-party source (Wikidata, a ZoomInfo/LinkedIn/RocketReach figure in a snippet, a Wappalyzer fingerprint). Or several sources that roughly agree. |
| low | One weak or indirect signal (a search snippet with no clear attribution, a keyword guess, an LLM pick). Or the value failed a sanity check. |

Rules:

- **Never fabricate.** No value means blank value, blank confidence and blank source. Never fill in a guess to raise coverage.
- **Values the LLM fills in** are always tagged `llm` and capped at `medium`.
- **Sanity checks lower confidence** rather than deleting the value. For example, an implausible revenue per employee sets confidence to `low` and puts the reason in a `_check` column.
- **When sources disagree**, pick the one with the highest weight, set confidence from how well the sources agree, and keep the losing candidates in the evidence.
- **If the client's column layout has no room** for these columns, deliver the client layout as the main sheet and add a sheet with the full `_confidence`/`_source` columns keyed by ID. Never drop them silently.
- **Keep the raw evidence** so confidence can be re-scored offline without refetching (a `--rescore` mode over `results.jsonl`).

## 6. Output workbook

The final deliverable is `results.xlsx` (or `<job>_<tag>.xlsx`), written with pandas and openpyxl, with these sheets:

- **Results**: the input columns, then each new field followed by its `_confidence`/`_source` columns.
- **Summary**: total rows; for each field, the fill rate, counts by confidence and counts by source; run date, run folder, and the command used.
- **Sources**: each source name, a description, how many values it supplied, and the confidence it usually earns.
- Add **Evidence**, **Removed/Rejects** (with a reason column) or **ByCountry** sheets when they are relevant.

Write CSVs as `utf-8-sig` so Excel opens them correctly. Also write a `summary.json` with the Summary numbers.

## 7. Long runs on this laptop

- Start long runs in the background with `python -u script.py ... > run.log 2> run.err`, and write the PID to a `.pid` file.
- Progress lines look like `i/N found=… rate=…/min eta=…h`, so a watcher or `block_guard.py` can read them.
- Keep the machine awake with `Companies_append\keep_awake.py`, since the laptop sleeps on battery.
- Run with a block guard (`Companies_append\block_guard.py`) that pauses on a slowdown and resumes after a cool-down.

## 8. LLM usage

- Use rules and deterministic matching first. The LLM runs only as a separate pass over rows the rules could not resolve.
- Route calls through OpenRouter, with DeepSeek or a local Ollama model as options. Keys come from `.env` and are never logged or committed.
- Limit answers to a fixed list (e.g. 23 sectors) and reject anything outside it.
- Cache results in a `.llm_results.jsonl` file, batch requests (about 40 per call, concurrency about 8), and enforce a budget cap stated up front (e.g. $5).

## 9. Handover

When a run finishes, report:

- Fill rate per field, the confidence mix and the top sources.
- Rows rejected or removed, and why.
- Known weaknesses (e.g. parent/subsidiary confusion).
- The exact command to resume or rerun.

Don't claim a coverage or accuracy figure you didn't measure.
