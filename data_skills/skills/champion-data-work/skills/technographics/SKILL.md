---
name: technographics
description: Detect the technology a company uses from its website (CMS, frameworks, analytics, CDN, hosting, web server, languages via the curated TechParser + Wappalyzer) and from public DNS (email/mailbox provider, security gateway, DNS host, SaaS senders via MX/SPF/NS), plus SSL issuer. Use for "tech stack", "technographics", "what does this company run", "Wappalyzer", "BuiltWith-style", "MX lookup", "email hosting", "SPF/DNS evidence", or filling a client's technology columns (e.g. the 42-column schema) for a company list.
---

# Technographics (website + DNS)

Read `../../foundations.md` first.

Two proven tools cover this job:
- **Web fetch**, in `Tech_detect_2\`: fetch the homepage, run the curated TechParser and Wappalyzer, then look up MX and the SSL certificate.
- **DNS only**, in `dns-evidence-prover\`: match SPF, MX and NS records against vendor signatures. No fetch, no LLM, no API keys.

Reuse these. Do not write a new detector.

## When to use

- The client wants the technologies a list of companies uses, by category or in their own column layout.
- The client wants email hosting, a security gateway, DNS hosting, or CRM/HR SaaS that sends mail for the domain.
- The client wants evidence behind existing tech claims. DNS gives facts anyone can re-check with `dig`.

Not for ERP, server hardware, desktops, printers or antivirus. Neither a homepage nor DNS can observe these (measured strict DNS coverage: ERP 0.6%, servers 0.0%). Leave those columns blank and say so. Never guess them from the company name. An earlier name-based approach got every cell wrong for a Toyota dealer that DNS showed was on M365 + FortiMail.

## Choosing DNS vs web vs both

| Situation | Use |
|---|---|
| Huge list (300k+), tight time or budget, or only email/security/DNS/SaaS-sender columns needed | **DNS only**: ~22–28 domains/s, ~5 h for 330k domains, near-zero RAM |
| Front-end stack needed (CMS, e-commerce platform, frameworks, analytics, CDN, web server, language) | **Web fetch** |
| Client 42-column schema or a "full stack" ask | **Both**: web for site tech, DNS for EMAIL_MESSAGING / IT_SECURITY / CRM / HR evidence |
| Re-verifying a delivered file | DNS (re-checkable) plus a spot sample with the web tool |

## Reference implementations + commands

All paths are relative to `C:\Users\harsh\OneDrive\Desktop\Downloads\PS-2\Champion\`. `Tech_detect_2` is the main copy. `github\` and `Tech detection accuracy\` are older copies.

**Web: Tech_detect_2.** Run from the repo root in PowerShell with `$env:PYTHONPATH = "."`. Use `.venv` to run and `.venv-1` for tests. `setuptools<81` must be pinned, or python-Wappalyzer silently does nothing (no `pkg_resources`).

| Script | Use for | Notes |
|---|---|---|
| `scripts\run_tech_detect_14k.py <in.xlsx/csv> --out X.csv [--limit N] [--concurrency 40] [--workers N] [--escalate] [--resume]` | **Default for new jobs.** Long format: one row per detection (`url, domain, status, technology, category, confidence, evidence_type, evidence, recommended, error`), plus one blank row per URL with no detections | Resumes by skipping domains already in `--out`. `--escalate` sends blocked pages to Playwright (5–12x slower). Statuses: `ok / blocked / failed / skipped` |
| `run_tech_detection.py <file>` | Small ad-hoc lists, wide format → `<input>_tech_stack.csv` | 20 concurrent, no resume |
| `scripts\run_tech_detection_264k.py`, `scripts\tech_detect_256k_v2.py` (pipelined, peak ~50 HTMLs in flight) | 100k+ rows, wide format | Input/output paths and column mapping are hard-coded at the top, so copy and edit them. Env vars: `SMOKE_LIMIT=10`, `WAPP_WORKERS` (default 7). Tunables: `FETCH_CONCURRENCY 250` (drop to 60 on low RAM), `FETCH_TIMEOUT 20`, `ENRICH_CONCURRENCY 100`, `CHECKPOINT_EVERY 500`. Appends to CSV, skips done hosts, and clones results for duplicate hosts. See `scripts\264k_changelog.md` |
| `scripts\rerun_264k_errors.py`, `scripts\retry_fetch_errors.py` | Error pass after the full run | Skip DNS failures (dead). Longer timeout (45 s, or 15 s connect / 60 s read), `verify=False` fallback, atomic rewrite. Paths hard-coded (`CSV_PATH`) |
| `scripts\dedupe_128k.py` | Best row per host: status rank `OK < EMPTY < FETCH_ERROR`, then largest `html_size` | Hard-coded paths |
| `scripts\remap_tech_categories.py <csv...> [--suffix S]` | Relabel `backend` rows into `web_server` / `programming_language` without refetching | |
| `scripts\client_columns_export.py <long.csv> --identity <input.xlsx> --web-column "web Address" --out X.csv` | Pivot long format → client 42-column schema, one row per input company | See `references\client-42-columns.md` |
| `scripts\compare_outputs.py`, `scripts\validate_tech_stack.py` | QA | Paths hard-coded (`companies_500_tech_stacks.csv` vs `deep.csv`; the validator still has `/Users/deep/...`), so edit before running |

Detection layers inside each fetch, strongest first:
1. Curated TechParser (`src\scraping\parser\tech_parser.py`, `src\data\tech_signatures.py`). It stops at the first layer that matches: `meta_generator` → `header` → `script_url`/`link_url` → `inline_script` → `html_fallback`.
2. Wappalyzer, with ~3,999 fingerprints (`src\scraping\parser\wappalyzer_runner.py`), run in a process pool. Refresh the snapshot with `scripts\update_wappalyzer_fingerprints.py`.
3. MX provider: `MX_PROVIDERS` substring map; an unmapped MX returns the raw host.
4. SSL issuer and expiry, from a TLS handshake on port 443.
5. The LLM fallback (`src\services\llm_extractor.py`, OpenRouter) runs only when there are zero recommended detections. Batch runs at 264k dropped it because Wappalyzer covers that gap.

**DNS: dns-evidence-prover.**

```
python run.py all <in.xlsx|csv> --limit 2000     # smoke: evenly sampled, ~90 s
python run.py all <in.xlsx|csv>                  # full
python run.py extract <in>  -> data\domains.csv (+ .stats.json)
python run.py probe [--concurrency 150] [--timeout 8] [--resume]  -> data\evidence.jsonl
python run.py report        -> data\evidence.csv + broad/strict coverage
```

The reader streams the xlsx with `iterparse`: 510k rows in about 80 s at constant memory. Headers are detected automatically, falling back to columns 3/4/5. Queries rotate across 12 public resolvers. Retry passes have been run as separate domain files (`domains_retry.csv`, `domains_sweep3.csv`), with the results merged afterwards (`evidence_merged.jsonl`). Signatures, weak products and coverage are in `references\dns-signatures.md`.

## Intake

Apply foundations §1, plus:
- **Website column**: the headers seen so far are `WEB_ADDRESS`, `Web_domain`, `website`, `web Address` and `Company_NAME/WEB_ADDRESS/COUNTRY`.
- **Normalise to a host**: lowercase, strip the scheme, path, port and `www.`. Reject blanks, `n/a`, IPs and strings with no dot.
- **Report up front**: total rows, rows with no usable URL (~21% on the 510k list), duplicate domains and unique domains. The 510k list had 332,991 unique hosts out of 510,422 rows.
- **Fetch and probe each unique host once**, then fan the results back out to every input row by host.
- **Ask which columns the client needs.** That decides DNS, web or both, and whether to produce the 42-column export.

## Process

1. **Smoke test.** Web: `SMOKE_LIMIT=10` or `--limit 20`. DNS: `--limit 2000`. Check the status mix and that the columns are filled.
2. **Pilot** on 500 web domains, or let the DNS smoke test act as the pilot. Report per-column fill, the confidence mix, the status mix (ok/blocked/failed, or resolved/nxdomain/timeout) and the ETA.
3. **Full run** in the background. Web: `python -u ... --resume > run.log 2> run.err`. DNS: `probe --resume`. Keep the laptop awake.
4. **Error pass.** Retry timeouts, SSL, connect, EMPTY and OK_NODETECT rows with the rerun scripts. Mark DNS-dead hosts `DEAD` and don't retry them.
5. **Dedupe** to the best row per host, then join back to every input row.
6. **Add the confidence/source columns** (see Output schema). Neither tool writes per-field source today, so derive it from `evidence_type` and the DNS `source`.
7. **Export**: per-company wide format and/or the client 42-column export, plus the `Confidence & Source` sheet, the Summary sheet and the Sources sheet (foundations §6).
8. **QA** (below), then hand over.

## Output schema

Full detail is in `references\output-schema.md`. The rule (foundations §5): every tech column carries its own confidence, source and evidence.

```
<col> | <col>_confidence | <col>_source | <col>_evidence
```

- Columns: `platform, frameworks, js_libraries, analytics, cdn, hosting, web_servers, os, programming_languages, widgets, email_hosting, ssl_issuer`, plus any DNS columns.
- Multi-valued cells are pipe-joined, and `_confidence`, `_source` and `_evidence` are pipe-aligned with them in the same order. Example:

```
analytics = Google Analytics|Hotjar
analytics_confidence = high|medium
analytics_source = curated_parser|wappalyzer
analytics_evidence = script_url:googletagmanager.com/gtag/js|wappalyzer
```

Source values: `curated_parser`, `wappalyzer`, `dns_mx`, `dns_spf`, `dns_ns`, `ssl_cert`, `llm`.

**Rubric:**

| Confidence | Evidence |
|---|---|
| high | A DNS record identifying the mailbox/DNS provider (`dns_mx`, core-mail `dns_spf`, `dns_ns`); `ssl_cert`; curated `meta_generator` or `header` match; curated `script_url` pointing at the vendor's own domain; curated and Wappalyzer agree on the same name |
| medium | A single Wappalyzer fingerprint; a curated `link_url` / `inline_script` / third-party-CDN `script_url` match; an SPF include for a SaaS sender (proves it sends mail for the domain, not that it is the system of record); an MX host that matches no known provider (raw host kept) |
| low | Curated `html_fallback` (substring anywhere in the HTML); DNS `WEAK_PRODUCTS` (transactional senders, registrar-default DNS/email, Wix/Squarespace/Shopify NS); anything from `llm` |

The long-format CSV is the master record. Add a `source` column next to `evidence_type` and derive the wide and client exports from it. The client 42-column layout has no room for these extra columns, so ship them on a companion sheet keyed by input ID (foundations §5).

## QA

- **Status sanity.** Web: the share of ok vs blocked vs failed. DNS: if more than 50% of results are `timeout`, it's a network failure, not a finding. Lower concurrency and rerun. Judge a DNS run by its RESOLUTION block, never by throughput.
- **Ground-truth validation.** `scripts\validate_tech_stack.py` re-fetches the HTML and checks each detection against literal rules (e.g. WordPress needs `wp-content`/`wp-includes`). Report high-confidence precision separately from overall precision.
- **Reference comparison.** `scripts\compare_outputs.py` diffs our results against another tool's output (`deep.csv`, the builtwith baseline in `richard_penman\`), reporting status and platform agreement, Jaccard overlap and what each side missed.
- **Manual precision sample.** Check about 30 random high-confidence and 20 medium cells by hand: view-source or headers for web, `nslookup -type=mx/txt/ns` for DNS. Report the numbers.
- **Quote strict DNS coverage externally**, never broad. Broad overstates the Cloud and CRM columns.

## Pitfalls

- **Linked CDN ≠ hosting.** A page that loads `cdnjs.cloudflare.com` is not behind Cloudflare. CDN and hosting signatures are header-only (`cf-ray`, `x-amz-cf-id`). This fix cut false positives from 23 to 6 on 84 sites (high-confidence accuracy 89.8% → 99.0%). Don't reintroduce URL signals for CDN or hosting.
- **DNS concurrency collapses past ~200.** At 800 concurrent queries, 0% resolve, even with a longer timeout, while the reported rate looks *higher*. Two processes on one network give no gain. Only separate egress IPs or a local `unbound` resolver help.
- **Memory on big web runs.** Stream the input, drop HTML before the MX/SSL step, and on a low-RAM machine use `FETCH_CONCURRENCY 60`, `WAPP_WORKERS 3`, `ENRICH_CONCURRENCY 30`. Prefer `tech_detect_256k_v2.py`.
- **Error reruns.** Retry in a separate pass with a longer timeout and `verify=False`. Never retry DNS-dead hosts. Rewrite the CSV atomically.
- **Parked or for-sale domains.** These show Wappalyzer "Domain parking" (routed to HOSTING_SW) or near-empty HTML. Flag them in `status`/notes and don't report a "stack" for them.
- **Redirects.** Fetches follow redirects and try `https://host` and then `https://www.host`. Record `final_url`. If the final host is a different company (an acquisition, or a group site), note it, because the tech belongs to the redirect target.
- **Blocked pages.** Escalate with `--escalate` only on the blocked subset. Keep a page under the minimum HTML size, or a CAPTCHA page, as `blocked`, not as "no tech".
- **Content cache.** In the live LakeStream app, an unchanged page skips extraction. Pass `force_refresh: true` to re-detect.
- **Registrar-bundled DNS or email** (GoDaddy, Wix, Squarespace; ~14% of domains) is an SMB sizing signal, not a stack signal. Keep it low-confidence.

## Handover

Report everything in foundations §9, plus:
- Unique hosts processed, the status mix and the no-URL count.
- Per-column fill split by confidence (and strict vs broad for DNS).
- Columns left blank by design (ERP, hardware and the like) and why.
- The precision-sample result.
- The resume command for each tool.

Label anything that is not directly observed as **Modeled**.
