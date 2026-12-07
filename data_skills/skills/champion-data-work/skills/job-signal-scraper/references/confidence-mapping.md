# Confidence + source mapping for job/contact outputs

This file explains how the scraper's own columns map onto the pattern in `foundations.md` §5 (`<field>_confidence | _source | _source_url | _evidence`). The scraper's columns stay as they are. Where the scraper gives no confidence, add a derived one as an extra column. In the client sheet, write confidence values in lowercase.

## Contacts (email, phone): native in data_scraper090

The scraper rates each contact by **how** it was found on the page:

| Native `email_source` / `phone_source` | Native confidence |
|---|---|
| `mailto_link`, `tel_link`, `structured_markup` (JSON-LD / schema.org) | High |
| `labeled_text` ("Email:", "Tel:") | Medium |
| `page_text` (bare prose) | Low |
| any address on a domain other than the company's | capped at Medium |

The skill rubric also weighs **where** the contact was found. Apply it on top of the native rating, and keep the lower of the two:

| Rubric | Condition |
|---|---|
| high | Found on the company's own contact, impressum or careers page, from an explicit link or markup, on the company's own domain (`email_evidence = own domain`). |
| medium | Found on a third-party directory or listing, or in schema.org markup that isn't on the company's own site, or a labelled-text match, or an off-domain address (`email_evidence = off domain: x`). |
| low | Bare prose, or a single mention in a footer elsewhere, or anything indirect. |

A pattern-generated address (`first.last@domain`, `info@` assumed) is **never allowed**. If an address wasn't seen on a page, it isn't output.

- `contact_page_url` is the page where the *first* accepted detail was found. Email and phone share it. If a client needs a separate URL for each, add `email_source_url` and `phone_source_url` in post-processing, and only when both came from different pages already recorded in the evidence. Otherwise leave the shared column.
- `phone_evidence` records which input set the E.164 region (`region from country US` / `region from ccTLD .de`). A region taken from the ccTLD is weaker. Treat it as one step lower when the country column was blank.
- `company_emails_all` / `company_phones_all` carry a rating inline for each item (`info@acme.com (High); x@partner.org (Medium)`). Don't split them into parallel columns.

## Career page: derived

| `career_page_discovery_method` + `career_page_status` | `career_page_confidence` |
|---|---|
| `homepage_link`, `common_path_probe`, `homepage_jobposting` and `Validated` | high |
| a recognised ATS URL (from any method) and `Validated` | high |
| `web_search` and `Validated` | medium |
| `internet_company_name_search` (only with `--internet-job-fallback`, which is off by default) | low |
| `Not Found`, `Search Completed - No Verified Jobs`, `Error` | blank (no value) |

`career_page_source` = `career_page_discovery_method`. `career_page_evidence` = `career_page_status`.

## ATS / job board: derived

| `job_board_detection_method` | `job_board_confidence` |
|---|---|
| `http_redirect`, `meta_refresh`, `iframe`, `js_redirect`, `career_url_pattern` (the career page *is* the board) | high |
| `script_embed` | medium |
| `outbound_link` (accepted only when the URL looks like a job URL) | medium |

`job_board_source` = `job_board_detection_method`, `job_board_source_url` = `job_board_url`, and `job_board_evidence` = `job_boards_all`. Only ATS vendors have an account slug (`job_board_account`). Aggregators and niche boards don't.

## Job rows: native, set per row

| Case | `extraction_confidence` |
|---|---|
| Job from a structured source (vendor API, JSON-LD) | High |
| Job from the generic HTML parser | Medium |
| Status row with explicit "no openings" text on the page | High |
| Status row: unsupported, not found, unreachable | Low |

`source` names the parser or vendor. `extraction_evidence` holds the source string or the rule used. `job_url` is the source URL.

Fields filled after extraction get their own tags:
- **Salary** parsed from the description text (`salary_evidence_from_text`) is at most medium.
- **Experience and seniority** derived from the title or description is at most medium.
- **Fields filled by `llm_extract` or job-harvester's LLM** get source `llm` and are capped at medium. Never present them as high.

## job-harvester and million

- **job-harvester** has no confidence column. Its `Source` column holds the ATS or scraper source, and `Location Flag` marks jobs with an unknown location.
  - When delivering, add `extraction_confidence`: high for ATS JSON API jobs, and medium for scraped pages extracted by the LLM.
  - Treat every LLM-normalised field as `llm`/medium.
- **million/main.py** has no confidence or evidence columns. Add `extraction_confidence` from the ATS-vs-generic source, and say in the handover that per-field evidence isn't available.
