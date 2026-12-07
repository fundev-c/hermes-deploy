---
name: data-cleaning-dedup
description: Clean, normalise, deduplicate, reconcile and audit Champion spreadsheet data. Use for cleaning person or company names (e.g. bulk last-name correction), normalising phones, emails, domains and dates, keeping the best row per website or company, forcing scraped data into a fixed schema, merging or matching two lists ("which of these are in the tracker", "highlight matches"), and auditing a workbook before import (bad dates, =TODAY() formulas, Aadhaar/PAN/IFSC checks, misaligned columns). Every change keeps the original value plus a status, rule, confidence and reason, and no row is ever dropped silently.
---

# Data cleaning, dedup, reconcile & audit

Read `../../foundations.md` first. Its §5 confidence + source rule applies here, with the column adaptations below.

## When to use

- **Clean**: bad person names, mixed-case company names, junk placeholders, phone/email/URL formats, dates stored as text.
- **Dedup**: several rows for the same company, website, contact or job, so you need one best row and the rest merged or recorded.
- **Reconcile**: list A against list B (tracker, CRM export, earlier delivery) to get matched, fuzzy and unmatched rows, plus a "not in B" sheet.
- **Audit**: a workbook another team filled in, checked before importing it into ESS or another system. You produce an issues report and a corrected copy with a change log.

Scraping jobs (Homestay, job-signal-scraper, technographics) also run the dedup and normalisation steps here as their final stage.

## Reference implementations

| What | Path (relative to `PS-2\Champion\`) | Reuse |
|---|---|---|
| Phone, email and website normalisation; business-name detection; merge by source priority; Removed sheet | `Homestay\common.py` (`norm_phone`, `norm_email`, `norm_website`, `is_business`, `merge`, `finalize`, `stats`) | Copy these functions. The `COUNTRIES` table holds the country code, trunk prefix and mobile regex for each country. |
| Company-name normalisation and fuzzy similarity | `Companies_append\employees_pipeline.py` (`LEGAL`, `GENERIC`, `ABBREV`, `norm`, `anchor_ok`, `name_score`) | The strongest name matcher in the repo. Use it for reconciliation. |
| Best row per website | `Tech_detect_2\scripts\dedupe_128k.py` | `clean_host` plus a rank of (status, −html_size, first seen) |
| Fixed-schema cleaner that never invents values | `ajay optimized\data_scraper090\job_data_cleaner\clean_jobs.py` | `EMPTY` placeholder set, `prefer()` (an existing value wins), SHA-256 `row_id`, per-field `source_breakdown` report, refuses to write over its input |
| Bulk last-name cleaning (output only; the script is missing) | `ajay send\Lastname_correction_3m_merged.txt` | 3.4M rows. The rules are reconstructed from this output in `references\normalisation-rules.md` §1. |
| Company-name variant list | `Employees\company_names_extracted.csv` (from `Employees\Web.xlsx`) | A sample of typo and legal-form variants ("Ameriife Group, LLC" / "Amerilife Group, LLC") |
| Pre-import workbook audit | `ESS\ESS\Excel auditing\NON CIPL MT-2026 (corrected).xlsx` (sheets `Sheet1` with an `Issues` column, and `Change Log`), `ESS\ESS\CIPL excel\CIPL-import-errors.md` | The model for the audit output. Check catalogue: `references\audit-checks.md`. |
| List reconciliation (outputs only) | `..\List\6 may - highlighted PS Tracker matches.xlsx`, `..\List\Companies_Not_In_PS_Tracker (1).xlsx` | Columns `Present in PS Tracker?`, `Matched PS Tracker Company`, `Match Confidence` (High/Medium/Review), `Match Method` (`exact:` / `prefix:` / `fuzzy:` plus the normalised strings) |

## Intake

Beyond foundations §1, confirm:

1. **Operation**: clean, dedup, reconcile, audit, or a chain of them. The order is always clean → dedup → reconcile.
2. **Fields in scope**, and which ones must never change (IDs, client-supplied keys).
3. **Dedup key and survivor rule**: what makes two rows "the same", and which row wins.
4. **Reconcile**: which list is the master (B), what the join keys are, and whether the user wants fuzzy matches or exact only.
5. **Audit**: the target system's import rules (e.g. the ESS bulk importer `parseHrTeamSheet`), and whether you may correct values or only report them.
6. **Output path**: never the input file. `clean_jobs.py` refuses `input == output`, so do the same.

## Normalisation rules

The full rule tables are in `references\normalisation-rules.md`. In summary:

- **Empty or placeholder values**: treat `""`, none, null, nan, n/a, na, "not specified", unknown, "-" and "No" (in count fields) as blank. Never turn a blank into a guess.
- **Whitespace and HTML**: unescape HTML, collapse runs of whitespace, strip. Use `common.clean`.
- **Person last names**: proper-case all-upper or all-lower values, keep Mc/Mac/O' capitalisation, and fold diacritics to ASCII when the target system needs it. Exclude anything that is not a name (13 exclusion reasons, see the reference).
- **Company names**: keep the display name as given. Build a separate match key with `employees_pipeline.norm`: NFKD to ASCII, lowercase, non-alphanumerics to spaces, legal suffixes in `LEGAL` dropped, `ABBREV` expanded. Proper-case only names that are entirely upper or lower case (`common.title`).
- **Domains**: use `tldextract` with `suffix_list_urls=()` (offline, as in `employees_pipeline.EXTRACT`), giving the registered domain. Strip the scheme, `www.`, port, path and `?utm`. For a quick host key with no tldextract, use `dedupe_128k.clean_host`. Social, booking and maps URLs are not company websites (`common.norm_website` exclusion regex).
- **Phones**: use `common.norm_phone(s, country)` to get E.164. It handles `00`, the trunk `0`, the leading `1` in NANP, strips extensions and rejects numbers that are too short, too long or fake (last 7 digits all the same). `split_phones` then picks a company line (landline first) and a direct line (mobile).
- **Emails**: use `common.norm_email`. Lowercase, strip `mailto:`, query strings and trailing punctuation, then check against a regex. Fix domain typos only from an explicit map, and log each fix.
- **Dates**: output real dates. Parse dd/mm/yyyy text, and leave the value blank and flag it when the year is missing ("17-Feb") or the cell holds an age ("55") or "Late". Never keep a `=TODAY()` formula; flag it.

## Dedup strategy

1. **Key ladder**. Use the strongest key available and fall back down the ladder, following `common.finalize`:
   - a national registration number (exact);
   - email plus lower-cased address line;
   - company phone plus address line (when there is no email);
   - otherwise the source URL, so the row is only ever merged with itself.
   - For companies: the registered domain, then the normalised name plus country. For jobs: SHA-256 of company + title + URL (`clean_jobs.row_id`).
2. **Survivor selection**:
   - Sort by **source priority** first: `finalize(source_priority=[...])`, a stable sort, with the most trusted source first.
   - Then **merge field by field**, filling each field from the first non-empty value in the group (`common.merge` / `first_nonempty`), so the survivor ends up with the most complete set of fields.
   - For fetch results, use `dedupe_128k`'s rank (status OK > EMPTY > FETCH_ERROR, then the larger html_size, then first seen).
3. **Shared-contact guard**: an email or phone shared by 3 or more different records is probably an agency or switchboard. Move those records to Removed with a reason (`common.finalize`).
4. **Record, don't vanish**: every merged-away row is written to a Duplicates sheet (or the jsonl) with `duplicate_of` = the survivor's key and `dedup_rule` = the key-ladder step that matched.

## Reconciliation (list A against master B)

Match in passes, and stop at the first pass that hits:

| Pass | Method | `match_confidence` | `match_source` example |
|---|---|---|---|
| 1 | Exact on a shared ID (Station ID, AccountID, domain) | high | `key:station_id` |
| 2 | Exact on the normalised name key (+ country/city if available) | high | `exact:aditya birla chemicals` |
| 3 | Prefix/anchor: the base name of A ("American Express - Data Science") equals B ("American Express") | medium | `prefix:american express data science<->american express` |
| 4 | Fuzzy: `employees_pipeline.name_score` ≥ 90 | medium | `fuzzy:91:<a><-><b>` |
| 5 | Fuzzy 80–89 (default band) | low, `match_status=review` | `fuzzy:84:...` |
| — | Below 80, or nothing matched | blank, `match_status=unmatched` | — |

- `name_score` already caps scores when the anchor word differs, when only one side is a government body, or when the only distinctive token is very short. Don't add your own looser scorer.
- When one A row matches several B rows, list all of them joined by `; ` (as the PS Tracker output does) and set confidence to no higher than `medium`.
- Deliver these sheets: `data` (all A rows plus `match_status`, `matched_<B>_key`, `matched_<B>_name`, `match_confidence`, `match_source`), `Matches`, `Unmatched` / `Not in <B>`, and `Review` (the 80–89 band, for a human to decide).
- Optional: highlight the matched rows in the original layout with openpyxl fills. Do this only on a copy.

## Pre-import audit checklist

The full catalogue, with severity and a suggested fix for each check, is in `references\audit-checks.md`. The groups are:

1. **Structure**: unlabelled or duplicate headers (`DOB` twice), rows shifted by one column (detect by checking the format of each ID column: an Aadhaar number sitting in the PAN column, and so on), unexpected sheets.
2. **Formulas**: volatile formulas in data columns (`=TODAY()`, and any `=(I-H)/365` built on them). Load with `openpyxl` `data_only=False` to see formulas.
3. **Dates**: text dates, ages entered as DOB, implausible birth dates, missing years, confirmation date before joining date.
4. **Identifiers**:
   - Aadhaar: 12 digits plus a Verhoeff checksum, stray apostrophes, duplicates across rows.
   - PAN: `[A-Z]{5}[0-9]{4}[A-Z]`.
   - IFSC: `[A-Z]{4}0[A-Z0-9]{6}`. The bank name should come from the IFSC.
   - UAN: 12 digits.
   - DL, Voter ID and passport formats.
5. **Contact**: mobile numbers that aren't 10 digits, official email not on the company domain or a personal mailbox, email domain typos.
6. **Consistency**: blood group (needs +/−), gender, marital status, office timings (no "19:30 PM"), experience in a single format, managers that match no name in the sheet, father name equal to the employee name, name as per bank differing from the employee name.
7. **Completeness**: missing DOJ, Aadhaar, bank account, IFSC, emergency contact or address.

Deliver two things:

- **(a) An `Issues` sheet**: `row, key, column, value, check, severity (error/warn/info), suggested_fix`. Also put a per-row `Issues` text column on the main sheet.
- **(b) A corrected copy with a `Change Log` sheet**: `Row, key, Name, Column, Old value, New value, Why`. Every automatic fix logs exactly one line.

Never "auto-repair" a sheet that has already been corrected by hand: a column-shift repair destroys good data (CIPL-import-errors.md B3). Check for an existing Change Log first.

## Output schema

These columns follow foundations §5, adapted for cleaning.

**Cleaned field**, right after the original column:
```
<field> | <field>_original | <field>_status | <field>_confidence | <field>_rule | <field>_reason
```
- `_status`: `unchanged`, `changed` or `excluded`. An excluded value becomes blank, and the reason is stated.
- `_rule`: the rule ID from `references\normalisation-rules.md` (e.g. `LN-CASE`, `PH-E164`, `EM-LOWER`). The rule is the source.
- `_confidence`:
  - `high` for deterministic formatting (case, E.164, lowercasing, removing stray characters);
  - `medium` for semantic fixes (a truncated hyphenated name reduced to one part, a mapped typo, a date reinterpreted);
  - `low` for heuristic or LLM fixes. LLM fixes are capped at `medium` per foundations.
- `unchanged` rows still get `_rule`/`_confidence` blank, or `high` if they passed validation. State which convention you used in the Summary.

**Dedup**: `dedup_key`, `dedup_rule`, `duplicate_of` (blank on the survivor), `duplicates_merged` (a count on the survivor).

**Reconcile**: `match_status` (matched/fuzzy/review/unmatched), `match_confidence`, `match_source`, `matched_<B>_key`, `matched_<B>_name`.

**Workbook sheets**:
- `Results` (or `data`)
- `Removed` (every dropped row + `Reason`: "No email or phone", "Business-form contact name", "Email shared by 3+ properties", …)
- `Duplicates`
- `Issues` / `Change Log` for audits
- `Summary`: counts by status, by rule and by confidence for each field; dupes merged; the reconcile pass mix
- `Sources`, listing the rules

For a very large text input (the 3.4M-row last-name file), deliver TSV/CSV with the same columns, plus a separate summary xlsx.

## QA

- **Row conservation**: input rows = Results + Removed + Duplicates. Assert it and print it.
- **Idempotence**: running the cleaner again on its own output must change nothing.
- **Spot checks**:
  - 30 random `changed` rows per rule;
  - every exclusion reason (at least 5 each);
  - 20 fuzzy and review matches;
  - all audit `error`s.
- **Coverage report** in the style of `clean_jobs.Stats.report`: filled, abstained, `source_breakdown`, `confidence_breakdown`, evidence examples for each field.
- **Collisions**: check for false merges. Sort the merged groups by the number of distinct original names and eyeball the largest.

## Pitfalls

- **Truncated source fields**: hyphenated last names cut at 12 characters ("MacArthur-Wa"). The output keeps the complete part and puts the original in parentheses ("Wa (MacArthur-Wa)"), or drops a tail that is too short ("Heidgerken-G" → "Heidgerken"). Agree this convention with the client before running.
- **Diacritics**: folding them is destructive (Schönmetzler → Schonmetzler). Do it only when the target system demands ASCII, and keep `_original`.
- **Legal suffixes are not noise for display**. Strip them only in the match key.
- **Group and subsidiary names** ("Aditya Birla Science & Technology" vs "Aditya Birla Chemicals") match on prefix and anchor but are different entities. Keep them at `medium` or send them to review, never `high`.
- **Excel**:
  - Write CSV as `utf-8-sig`, or mojibake appears (`gemeinn�tzige`).
  - Keep IDs as text so Aadhaar numbers and leading zeros survive.
  - Close the workbook before writing: `common.save` catches PermissionError for exactly this reason.
- **Merged-away rows** must be recorded with their survivor. A smaller row count is not proof that it worked.
- **Personal data** (Aadhaar, PAN, bank details): never paste values into chat, logs or commits. Show masked values (`XXXX-XXXX-7537`) in reports.

## Handover

Report:

- Rows in, out, removed and merged (with the conservation check).
- Counts per `_status` and per rule for each field, and the confidence mix.
- The reconcile pass mix (exact/prefix/fuzzy/review/unmatched).
- Audit errors by check.
- Which conventions need the client to sign off: truncation, diacritics, the fuzzy band.
- The exact command to rerun.
