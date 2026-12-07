# Technographics output schema

## 1. Long format: the master record (one row per detection)

This is what `scripts\run_tech_detect_14k.py` writes today:

```
url, domain, status, technology, category, confidence, evidence_type, evidence, recommended, error
```

- A URL with no detections still gets one row, with the tech fields blank, so every input URL can be reconciled.
- `status` is `ok`, `blocked`, `failed` or `skipped`.
- Cells are guarded against Excel formula injection (a leading `= + - @` gets a `'` prefix), and `evidence` is trimmed to 200 characters.

**Required addition:** a `source` column after `evidence_type`, and a final `confidence` set by the rubric below. Add the DNS rows from the prover in the same layout (`technology` = product, `category` = DNS column, `evidence_type` = MX/SPF/NS, `evidence` = matched_on).

### evidence_type → source → confidence

| Producer | evidence_type / record | `source` | Confidence |
|---|---|---|---|
| TechParser | `meta_generator` | `curated_parser` | high |
| TechParser | `header` (e.g. `cf-ray`, `x-powered-by`) | `curated_parser` | high |
| TechParser | `script_url` on the vendor's own domain (googletagmanager.com, cdn.shopify.com, js.hs-scripts.com) | `curated_parser` | high |
| TechParser | `script_url` on a public CDN, `link_url`, `inline_script` | `curated_parser` | medium |
| TechParser | `html_fallback` | `curated_parser` | low |
| Wappalyzer only | `wappalyzer` | `wappalyzer` | medium |
| Curated and Wappalyzer agree (same name, case-insensitive) | either | `curated_parser+wappalyzer` | high |
| MX matched in `MX_PROVIDERS` / prover MX signature | MX | `dns_mx` | high |
| MX matched no provider (raw host kept) | MX | `dns_mx` | medium |
| SPF include for core mail (outlook, google, zoho …) | SPF | `dns_spf` | high |
| SPF include for a SaaS sender (salesforce, hubspot, workday …) | SPF | `dns_spf` | medium |
| NS (Azure DNS, Route 53, Cloudflare …) | NS | `dns_ns` | high |
| Any product in the prover's `WEAK_PRODUCTS` | any DNS | `dns_*` | low |
| SSL issuer / expiry | TLS handshake | `ssl_cert` | high |
| LLM fallback | `llm` | `llm` | low |

When one technology is found by more than one producer, keep the strongest row and append the others to `evidence` (e.g. `meta_generator:wordpress; wappalyzer`).

## 2. Wide format: one row per company

Base columns (from `run_tech_detection_264k.py` `FIELDS`):

```
PARTY_NAME, WEB_ADDRESS, COUNTRY, status, html_size, error,
platform, frameworks, js_libraries, analytics, cdn, hosting, web_servers, os,
programming_languages, widgets, email_hosting, ssl_issuer, ssl_expiry,
detection_count, recommended_count, detections,
high_confidence, medium_confidence, low_confidence, wappalyzer_techs
```

The wide status values are `OK`, `OK_NODETECT`, `EMPTY`, `FETCH_ERROR` and, after retry, `DEAD`.

**Required addition:** directly after each of `platform … widgets`, `email_hosting` and `ssl_issuer`:

```
<col>_confidence, <col>_source, <col>_evidence
```

These are pipe-aligned with the values in `<col>`. Today `merge_column` writes `Name (conf)|Name2`. Instead, write the bare names in `<col>` and move the conf/source/evidence into the aligned columns. Keep `high_confidence/medium_confidence/low_confidence` as the summary buckets.

Example row fragment:

```
platform=WordPress | platform_confidence=high | platform_source=curated_parser+wappalyzer | platform_evidence=meta_generator:wordpress
email_hosting=Microsoft 365 | email_hosting_confidence=high | email_hosting_source=dns_mx | email_hosting_evidence=mx:*.mail.protection.outlook.com
```

A blank value means blank `_confidence`, `_source` and `_evidence`.

## 3. Client 42-column export

`client_columns_export.py` writes `input columns + detected_url, domain, status, error, detection_count + 42 client columns`, with values joined by ` | ` and sorted by confidence rank (high → low). See `client-42-columns.md`.

The client layout has no room for extra columns, so add a **second sheet / CSV** `<name>_confidence_source` keyed by the input ID or domain. For each non-empty client column it holds `<COL>_confidence` (best rank among the values) and `<COL>_source` (pipe-joined distinct sources).

## 4. DNS evidence (dns-evidence-prover)

`data\evidence.csv`, one row per evidenced cell:

```
company_name, country, domain, status, column, vendor, product, source, matched_on, confidence
```

- `status` is `resolved`, `nxdomain`, `timeout` or `no_records`.
- `source` is the record type (MX/SPF/NS).
- Today `confidence` is `low` for `WEAK_PRODUCTS` and `high` for everything else. When merging into the company row, map it with the table in §1. SaaS-sender SPF becomes medium.

## 5. Workbook sheets

- **Results**: wide or client layout.
- **Confidence & Source**: when the layout is the client one.
- **Long**: the master detections.
- **Summary**: per-column fill × confidence × source; the status mix; strict and broad DNS coverage.
- **Sources**: `curated_parser, wappalyzer, dns_mx, dns_spf, dns_ns, ssl_cert, llm`, with counts.
