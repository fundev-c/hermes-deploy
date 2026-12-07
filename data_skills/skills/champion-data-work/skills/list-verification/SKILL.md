---
name: list-verification
description: Verify or qualify each company in a list against a client brief, e.g. "does it offer short-term rentals, not long-term?", "residential, not commercial?", "is it a manufacturer?", "does it sell B2B?". Each criterion becomes a Yes/No/Unclear column with its own confidence, source, source URL and matched-phrase evidence, and missing email/phone is filled from the company website. Use for "verify these companies", "check whether each company does X", "qualify this list", "flag the ones that aren't Y", "update whether each offers…".
---

# List verification / qualification

Read `../../foundations.md` first. It covers intake, staged rollout, checkpoints, rate limits, the output workbook and the mandatory confidence + source columns.

## When to use

You already have a list of companies, or are building one with `directory-list-builder`, plus a brief with one or more yes/no criteria. The job is to decide each criterion for each row, with evidence, and to remove or flag the rows that fail.

Don't use this skill for:
- Numeric firmographics: use `firmographic-append`.
- Tech stack: use `technographics`.
- Free-form sector or intent classification: use `intent-scoring`.

## Reference implementation

`Homestay\new_companies.py`, written for the brief in `Homestay\New companies scrape\Company URLs.txt`: "verify whether each company offers short-term rentals (excluding long-term rentals) and residential properties (excluding commercial properties)". It reuses the helpers in `Homestay\common.py`.

| Piece | Where | What it does |
|---|---|---|
| Criterion regexes | `STR_RE`, `LONG_RE`, `COMMERCIAL_RE`, `LODGING_RE`, `RESIDENTIAL_RE` | A positive and a negative phrase list per criterion, case-insensitive |
| `hits(regex, text, n=3)` | | Up to 3 distinct matched phrases, which become the evidence |
| `site_fetch(url)` | | curl_cffi `impersonate="chrome"`, 25 s timeout, SHA-1 cache under `cache\websites\`, and waits for the network if the connection is down |
| `page_text(html)` | | Strips script, style, noscript and svg, then collapses whitespace |
| `website_evidence(url, country)` | | Fetches the homepage plus its same-domain "contact" link. Returns text, emails and phones. Skips social and OTA hosts (`SKIP_SITE`: facebook, airbnb, vrbo, booking, tripadvisor, linkedin…) |
| `site_contacts(html, base, country)` | | Emails from `mailto:` links and a regex over the text (drops image, sentry, wixpress and example addresses). Phones from `tel:` links, run through `norm_phone`. Also finds the contact-page link |
| `verify(row, str_src, res_src, note_src, country)` | | Combines the source page's verdict with the website signals into `Short-Term Rental`, `Residential` and `Verification Note`, and fills in email and phone |
| `Camoufox` class | | Headless, humanised Camoufox for Cloudflare-protected source pages (michigan.org). Waits for an `expect` marker, retries 3 times with backoff, and caches |
| `share_manager_contacts(rows)` | | If 3 or more listings share a brand prefix and one email, copies that contact into the members that have none, with a note |
| `finalize()` / `save()` | | Sorts by source priority, merges duplicates, moves failing rows to the Removed sheet with a `Reason`, and writes CSV plus xlsx (Contacts, Removed, Associations, Stats) to `New companies scrape\` |

How `verify()` decides, which is the pattern to generalise:

1. **Start from the source's verdict.** A listing under "Vacation Rentals", a vacation-rental permit registry or a self-catering directory starts STR as `Yes`. A general directory starts as `Unclear`. A source-specific structured field can set residential directly: Broward tax-roll use code (`FL_RESIDENTIAL`), Door County permit-type code (`DOOR_TYPES`), or the bedroom count.
2. **Then check the website.**
   - Positive hits set `Yes`.
   - Negative hits with no positives set `No` ("long-term only", "commercial").
   - When both kinds hit, the answer stays `Yes` and a note "also mentions long-term/commercial" is added.
   - No signal leaves the source's verdict, with the note "Website gives no rental-term signal".
3. **Check the company name.** A lodging-business word (hotel, motel, campground) without a residential word forces Residential to `No`.
4. **Write the notes.** Every step appends to `Verification Note`, joined with `; `, e.g. `Source: listed under michigan.org Vacation Rentals; Website STR signals: vacation rentals, sleeps 6; Email from website`. When nothing could be checked, the note is `Website unreachable` or `No website to check`.
5. **Fill gaps only.** Email and phone are taken from the site only when the field is empty, and the note records it (`Email from website`).

Results of the last run (`New companies scrape\final.log`, Stats sheet):
- 7,829 rows kept and 638 removed. The removal reasons were: no contact (297), not residential (244), inactive permit (97).
- Residential came out `Unclear` for 1,724 rows, mostly listings with no website.

**The gap.** The reference produces one free-text note, not separate confidence and source columns for each criterion. New runs must add them (see Output schema).

## Intake

Turn the brief into explicit criteria **before writing code**, and confirm them with the user.

1. **List each criterion** as a yes/no question with a short column name, e.g. `Short-Term Rental` = "rents for stays under ~30 nights, not only long-term leases".
2. **Write the phrase lists for each criterion:**
   - **Positive**: phrases that mean Yes (e.g. `per night`, `minimum stay`, `vacation rental`, `self-catering`, `book now`, `sleeps \d+`).
   - **Negative**: phrases that mean No (e.g. `12-month lease`, `tenant portal`, `unfurnished`, `office space`, `warehouse`).
   - **Name override**: words in the company name that decide the answer outright (e.g. `hotel`, `motel`, `campground`).
   Show the lists to the user. Domain words carry the accuracy here, so a quick review is worth it.
3. **Agree on the source-level prior.** For each input source, decide what being listed there already implies, and say which structured fields count as authoritative (permit type, tax-roll use code, a directory category).
4. **Agree on the edge cases** and record them. The Homestay decisions were:
   - Keep PDF rows that have owner names but no contact details.
   - Put associations on a separate sheet.
   - One row per property.
   - Keep property managers.
5. **Agree what happens to failing rows.** By default, a row that fails a criterion is moved to the Removed sheet with a reason, not deleted. `Unclear` rows stay in Contacts.
6. **Ask whether to fill contacts.** Ask whether missing email and phone should be filled from the website (default yes, gaps only).

## Process

1. **Load the list.** Detect headers and normalise websites. Skip social and OTA URLs as "company websites"; they belong in the evidence only.
2. **Smoke test** with `--limit 20`, then pilot with about 200 rows on a fixed seed (the reference uses `random.Random(42).sample`). Read every pilot row's evidence and adjust the phrase lists before the full run.
3. **Run the fetch ladder for each website:**
   1. Try curl_cffi with Chrome impersonation, 25 s timeout and an on-disk SHA-1 cache.
   2. Also fetch the same-domain contact page, plus about/services pages if a criterion depends on them.
   3. Only for hosts that block, retry with Camoufox (headless, `humanize=True`, wait for a marker, 3 attempts).
   4. If all of these fail, the website is `unreachable`: the criterion keeps the source's verdict, or `Unclear`. Never mark it `No`.
4. **Score each criterion:**
   - Take the source prior.
   - Apply the website's positive and negative hits.
   - Apply the name override.
   - Keep up to 3 matched phrases as evidence.
   - Set confidence using the rubric below.
5. **Fill contacts:** gaps only, tagged with their own confidence and source. Brand-group sharing (`share_manager_contacts`) is optional and medium confidence at best.
6. **Optional LLM pass,** only over rows left `Unclear` that have fetched page text:
   - Send a fixed prompt with the criterion definition, and accept only Yes, No or Unclear.
   - Tag the source as `llm` and cap confidence at `medium`.
   - Cache results in `.llm_results.jsonl` and enforce a budget cap.
7. **Finalize:**
   - Sort by source priority and merge duplicates. The key is source + registration number, otherwise source URL + name.
   - Assign removal reasons and write the workbook.
   - Save a checkpoint every about 500 rows through `run_pages(..., every=500, checkpoint=...)`.
   - Write only to the output folder the user named (Homestay: `New companies scrape\`, never `output\`).

### Confidence rubric (for each criterion)

| Verdict basis | Confidence | `_source` |
|---|---|---|
| The company's own site states it outright (e.g. "per night", "minimum 3 nights", "vacation rentals"), or an authoritative structured field (permit type, tax-roll use code) | high | `company_site`, `registry:<name>` |
| A third-party directory or listing category says so (e.g. listed under "Vacation Rentals"), or several indirect signals agree (bedrooms + "cottage" in the description) | medium | `directory:<name>` |
| A single keyword hit, the company name alone, or an LLM judgement | low (LLM: up to medium) | `company_name`, `keyword`, `llm` |
| Site unreachable or no website, and the source is silent | value `Unclear`, confidence blank | blank |

When the source and the website agree, raise confidence one level (to high at most). When they conflict, the website wins, confidence becomes `low`, and both are recorded in the evidence.

## Output schema

Start with the input columns, or the shared contact layout (`common.COLUMNS`: Company Name, Stay Type, Property Type, Web Address, Contact Full Name, Job Title, Email, Address, Address1, City, State, Zip, Country, Company Phone, Direct Phone, Registration No, Source, Source URL). Then, for **each criterion**:

```
<Criterion> | <Criterion>_confidence | <Criterion>_source | <Criterion>_source_url | <Criterion>_evidence
```

- `<Criterion>`: `Yes`, `No` or `Unclear`.
- `_evidence`: the matched phrases (`per night, sleeps 6`), the structured field (`Broward use code 01 Single family`), or `website unreachable`.

For each contact field filled during verification, add `Email_confidence`, `Email_source` (`company_site`, `company_site:contact_page`, `same_manager_listing`), and the same for `Company Phone`. Leave these blank when the value came from the input.

Keep a `Verification Note` column, a human-readable summary joined with `; `, for compatibility with past deliverables.

Workbook sheets:
- **Contacts**: rows that pass, plus `Unclear` rows.
- **Removed**: the same columns plus `Reason`.
- **Stats**: Yes/No/Unclear counts and the confidence mix per criterion, removals by reason, and per-source fill rates.
- **Sources**.
- Optionally a side sheet such as **Associations**.

## QA

- **Hand-check about 20 pilot rows**, spread across sources and across Yes, No and Unclear. Open the website and confirm the verdict and the evidence phrase. Report the agreement rate and fix the phrase lists before the full run.
- **Watch for these false-positive patterns:**
  - A positive phrase appearing in a negative context, e.g. "we do **not** offer nightly rentals" or "long-term rentals only, no vacation rentals". Check about 60 characters either side of a hit for `no|not|only long`.
  - Generic words that fit both sides: `homes`, `apartments` and `rentals` also appear on long-term property-management sites. Never let `RESIDENTIAL_RE`-style words alone decide STR.
  - Footer and nav boilerplate from website builders, or links to Airbnb/VRBO on unrelated sites.
  - Parking or holding pages, "domain for sale" pages, and redirects to a parent brand.
  - A source prior applied to an association, or to an umbrella listing that isn't the operator.
- **Watch for these false-negative patterns:**
  - Sites rendered by JavaScript with no text (escalate them to Camoufox).
  - Booking widgets hosted on a third-party domain.
  - Non-English sites. Add phrase lists in the local language (e.g. `location saisonnière`, `affitti brevi`, `alquiler vacacional`).
- **Check the shape:** the share of `Unclear` per source. A source that is 100% Unclear usually means its fetches are failing.

## Pitfalls

- An unreachable website is not evidence for `No`. It is `Unclear`, or the source prior.
- Don't overwrite an email or phone that came from the source with one from the website. Fill gaps only.
- Shared emails and phones across rows are normal for property managers (4,195 such rows in the Homestay run). Report them in Stats; don't dedup them away.
- Cache keys are hashes of the URL. Changing the URL form (http vs https, trailing slash) causes refetches, so normalise first.
- Close Excel before a save. The reference catches `PermissionError` and skips that write.
- Camoufox is slow on this low-RAM laptop. Use it only for the hosts that need it, with few workers, and never delete `%LOCALAPPDATA%\camoufox`.

## Handover

Report, per criterion:
- Yes/No/Unclear counts and the confidence mix.
- Removals by reason.
- Contacts filled from websites.
- The pilot hand-check agreement rate.
- The top false-positive patterns found.
- The exact rerun command (e.g. `python new_companies.py --only michigan --workers 4`).

State plainly which sources could not be verified at all (no website).
