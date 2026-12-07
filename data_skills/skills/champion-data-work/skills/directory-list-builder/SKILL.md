---
name: directory-list-builder
description: Build a new B2B/B2C contact list from public directories, tourism-board listings, association member pages, government open-data portals (Socrata, ArcGIS, Opendatasoft, data.gouv), permit registers and PDFs, one source module at a time. It normalises phones and emails, separates businesses from private hosts, merges duplicates by source priority, and adds per-field confidence and source columns. Use for "scrape homestays/STRs/vacation rentals in <country/region>", "build a list from these directory URLs", "pull the permit register", "extract contacts from this PDF listing", or "add a new country/source to the Homestay scraper".
---

# Directory / open-data list building

Read `../../foundations.md` first. It sets the staged rollout, checkpoints, rate limits, the output workbook, and the mandatory confidence + source columns. This skill adds the directory-specific parts.

## When to use

- The client wants a **new** list of businesses or contacts, built from where they are publicly listed, such as tourism boards, STR permit registers, association member directories, or PDF permit lists.
- Someone hands over a set of directory URLs and asks for a contact sheet.
- You need to extend the Homestay scraper to a new country or source.

These cases belong to other skills:
- Checking companies already in a list against a brief → `list-verification`.
- Cleaning or deduping a list that already exists → `data-cleaning-dedup`.

## Reference implementation

Everything below lives under `C:\Users\harsh\OneDrive\Desktop\Downloads\PS-2\Champion\Homestay\`:

| File | Role |
|---|---|
| `run.py` | CLI. Loads `countries\<country>.py`, calls `collect()`, then saves with a checkpoint |
| `common.py` | Shared code: `COLUMNS`, `COUNTRIES` phone configs, `fetch()` (cached and polite), `download()` (resumable), `record()`, `norm_phone/norm_email/norm_website`, `property_type()`, `is_business()`, `run_pages()` (thread pool with checkpoint and Ctrl-C save), `merge()`, `finalize()`, `stats()`, `save()` |
| `countries\{usa,france,spain,italy,uk}.py` | One module per country, each with its own `PRIORITY` tuple and `collect(args, checkpoint)` |
| `scrape.py` | The original Sicily scraper (travelnostop, ragusawelcome). `countries\italy.py` reuses it |
| `new_companies.py` | Scrapes a client's URL list. Shows a **Camoufox** class for Cloudflare, **PyMuPDF** table parsing, an Associations sheet, and verification columns (the verification part is covered in `list-verification`) |
| `cache\<source>\` | SHA-1-named page cache, one folder per source. Reruns never refetch |
| `output\`, `output\final\` | `homestays_<country>[_<limit>].csv/.xlsx`, with Contacts, Removed and Stats sheets |

Commands (run from `Homestay\`):

```
python run.py uk --limit 50 --workers 4          # pilot: max 50 listings per source (random sample, seed 42)
python run.py uk                                  # full run
python new_companies.py --only vtstra hollywoodfl --limit 25 --name new_companies_25
python new_companies.py --only michigan --name new_companies_part_michigan
```

`--limit` caps listings **per source**, and `--only` limits the run to the named sources. For long runs, start them in the background with a log, as in foundations §7. Earlier logs are `output\full_run.log` and `New companies scrape\*.log`.

## Intake

Confirm these with the user before building:

1. **Geography**: countries, regions or cities. This decides which open-data portals and tourism boards to use.
2. **Entity type**: what counts. For example, holiday rentals, B&Bs or guest houses count, while hotels, hostels, campsites and caravan parks don't. Ask whether agencies and property managers are in or out, because this changed between jobs (see Lessons).
3. **Required fields**: the minimum a row needs to be kept. Earlier runs needed at least an email or a phone, while the new-companies run kept owner-name-only rows from PDFs.
4. **Source URLs**: if the client provided a list, save it next to the outputs (e.g. `New companies scrape\Company URLs.txt`).
5. **Output folder and filename**: write only where the user says.

## Sources and priority

Find the most structured source first and scrape HTML last:

1. **Government open data and permit registers**. These are the best: bulk CSV/JSON, with registration numbers and an active or expired status.
   - Socrata: `.../resource/<id>.json?$where=...&$limit=50000` (`socrata()` in `usa.py`, `italy.py`).
   - ArcGIS FeatureServer: paginate with `resultOffset` and `orderByFields`, honouring `maxRecordCount` and `exceededTransferLimit` (`arcgis()` in `usa.py`).
   - Opendatasoft `/exports/csv` (France PDL/CVL, Castilla y León), data.gouv DATAtourisme N-Triples zip (`france.py`), OpenDataHub API (South Tyrol), and plain CSV/JSON portals (Puglia, GVA, Euskadi, Menorca).
2. **Tourism boards and association directories**. Look for a sitemap first (`sitemap_urls()` in `uk.py` walks nested sitemaps), and look for embedded JSON before parsing HTML: `var data =` on Simpleview sites, `__NEXT_DATA__` on Next.js sites.
3. **PDF permit lists**: download with `download()` and parse with PyMuPDF (see below).
4. **Sites behind Cloudflare** only: use Camoufox.

The **`PRIORITY` tuple** in each module ranks its sources from most to least trusted. `finalize()` sorts rows by it before merging, so the highest-priority source supplies each field and lower ones only fill gaps (`first_nonempty`). Put registries and official boards first and aggregators last.

These are the source lists as they stand. Extend them; don't rewrite them:

- USA: `nola, hiltonhead, orlando, louisville, corpuschristi, cookcounty, ruidoso, pacificcounty, shreveport`
- France: `datatourisme, paysdelaloire, centrevaldeloire`
- Spain: `castilla-y-leon, gva, murcia, euskadi, menorca`
- Italy: `ragusawelcome, travelnostop, puglia, southtyrol, lombardia, fvg`
- UK: `discovernorthernireland, visitcornwall, wolseylodges, premiercottages, stayinwales, visitbelfast, cotswolds, visitsurrey, visitbristol, thenewforest`
- New-companies run: `vtstra, michigan, dogfriendly, hollywoodfl, doorcounty, rentresponsibly` (the last one goes to the Associations sheet only)

## Adding a new source or country module

Copy this pattern from the existing modules:

```python
from common import fetch, download, record, run_pages, title, clean

PRIORITY = ("<best_source>", "<next>")          # most → least trusted

def mysource(args):
    data = json.loads(fetch(URL, "mysource", 0.5, expect="features", ext="json"))
    rows = []
    for i, r in enumerate(data[: args.limit or None]):
        rows.append(record("<country>", phones=[r.get("tel")], type_hint=r.get("category"), **{
            "Company Name": title(r.get("name")),
            "Stay Type": "...", "Web Address": r.get("web"), "Email": r.get("email"),
            "Address1": title(r.get("street")), "City": title(r.get("city")), "Zip": r.get("zip"),
            "State": "...", "Registration No": r.get("licence"),
            "Source": "mysource", "Source URL": f"{PAGE_URL}#{i}",
        }))
    return rows

def collect(args, checkpoint):
    rows = mysource(args); checkpoint(rows)
    return rows, [("mysource: rows", len(rows))]
```

Checklist:

- For a new country, add it to `COUNTRIES` in `common.py`. You need `cc`, `trunk` (`"0"` strips the leading zero, `"keep"` keeps it, as in Italy), a `mobile` regex, and `digits`. Also add it to `run.py`'s `choices`.
- Give each source a short cache folder name, and set the `Source` value to that same name.
- `fetch(url, source, delay, trim=, expect=, ext=)`:
  - `delay` is seconds per request. The default is 1.0. Existing values: Simpleview 2.0, Premier Cottages 1.5, ArcGIS pages 0.5, bulk APIs 0.
  - `expect` is a string that must be on the page. A block page or soft error then gets retried instead of cached.
  - `trim` keeps only the fragment you need so the cache stays small.
- For HTML-heavy sources, cap the thread pool (UK uses `min(args.workers, 2)`). Call `run_pages(..., every=500, checkpoint=...)` so partial saves happen.
- Return `{"_skip": "agency"}` from a parser to drop a row and still count it in Stats.
- `Source URL` must point to the specific listing: a listing page, `layer/<objectid>`, `dataset#row`, or a PDF with the page number.
- If a source's TLS chain is broken, follow `trust_missing_intermediates()` in `uk.py` and add the missing certificate to a local bundle. Never turn off certificate verification.

### PDFs (PyMuPDF / `fitz`)

- Use `page.get_text("dict")` to get spans with bounding boxes. Find the header row by regex, then assign each span to a column by its x position (`hollywood_table()`), or to a band of y ranges (`doorcounty()`).
- Keep a row only if it has a valid key, such as a 12-character folio or a permit-number regex.
- Put the page number in `Source URL` (e.g. `...pdf#page=12`).
- Use `owner_name()` to separate a person ("LAST, FIRST" becomes "First Last") from an owner that is a business.

### Camoufox (Cloudflare sites only)

- Use the `Camoufox` class in `new_companies.py`: headless with `humanize=True`, one page reused, and `wait_until="domcontentloaded"`. It polls up to 30 s for the `expect` string, caches to `cache\<source>\`, retries 3 times with backoff, and waits out network drops.
- Close it in a `finally` block.
- Camoufox is heavy on this low-RAM laptop. Run it as its own part with `--only <source> --name ..._part_<source>`, and never delete `%LOCALAPPDATA%\camoufox`.

## Output schema

These are the base columns, from `common.COLUMNS`:

```
Company Name, Stay Type, Property Type, Web Address, Contact Full Name, Job Title, Email,
Address, Address1, City, State, Zip, Country, Company Phone, Direct Phone, Registration No,
Source, Source URL
```

`new_companies.py` adds `Short-Term Rental, Residential, Verification Note`. It also writes an **Associations** sheet with the columns `Association Name, Region, Country, Web Address, Email, Phone, Source, Source URL`.

### Confidence + source (required, and missing from the current code)

Homestay outputs have a record-level `Source`/`Source URL` but **no confidence**. After a merge, a field may have come from a lower-priority source, and the code doesn't record that. Fix both on the next run:

1. Carry per-field provenance through `record()` and `merge()`. Store each contact field's source alongside it, so that `first_nonempty` picks the value and its source together.
2. Write these columns right after their fields: `Email_Confidence, Email_Source`, `Company Phone_Confidence, Company Phone_Source`, `Direct Phone_Confidence, Direct Phone_Source`, `Web Address_Confidence, Web Address_Source`, `Contact Full Name_Confidence, Contact Full Name_Source`, `Property Type_Confidence, Property Type_Source`. Match the client's header style: Title Case columns get a Title Case suffix.
3. Add `Record Confidence` and `Record Sources` (every source merged into the row, joined with `; `).

Rubric for each field:

| Confidence | Field value came from |
|---|---|
| high | A government register or permit dataset, an official tourism-board or association listing submitted by the owner, or the company's own website |
| medium | A secondary or aggregator directory (cottage-agency listings, dogfriendly-type portals), or two lower sources that agree |
| low | Inferred. Examples: `Property Type` from the `property_type()` regex on the name, the default `Job Title` "Owner / Host", the mobile/landline split guessed from a pattern, or a contact copied from the same manager's other listing (`share_manager_contacts()`) |

Record Confidence:
- **high**: the row comes from a register with an active permit or registration number, and has at least one high-confidence contact field.
- **medium**: the row comes from a directory and has at least one contact field.
- **low**: the row has only an owner name, or only inferred contact details.

## Process

1. Do intake. Then choose sources and write or extend the module, with `PRIORITY` set.
2. Run a smoke test with `--limit 10` on each new source. Check the column mapping, the phone formats, and that `Source URL` points to the listing.
3. Run a pilot with `--limit 50–200`. Report per source: rows, % with Email / Company Phone / Direct Phone / Web Address / Contact Full Name / Zip (from the Stats sheet), rows removed by reason, and duplicates merged. Spot-check about 20 rows against their `Source URL`.
4. Run the full run in the background. `run_pages` checkpoints every 500 pages and `save()` writes after each source, so rerunning after a crash reuses the cache and finishes quickly.
5. Copy the final files to the delivery folder. For the country runs that was `output\final\`.

## QA

- **Dedup** (`common.finalize()`), in this order:
  1. By `Registration No`. A national ID such as the Italian CIN (`IT\d{6}[A-Z0-9]{6,}`) is matched across sources; other numbers are matched within a source only.
  2. By Email + Address1.
  3. By Company Phone + Address1, for rows with no email.
  - Report the "Duplicates merged" count.
- **The Removed sheet** always has a `Reason` column. The standard reasons are:
  - "No email or phone".
  - "Business-form contact name", from `BUSINESS_RE`, which matches legal suffixes like Ltd/SRL/SARL/LLC and words like agency, immo, property management.
  - "<col> shared by 3+ properties", which catches agencies hiding behind many listings.
  - The new-companies run uses its own reasons: "Not short-term", "Not residential", "Permit status: suspended/revoked/expired…", "No contact or owner name".
- **The Stats sheet** lists total contacts, duplicates merged, removed counts by reason, per-source fill rates, and the top State / Stay Type / Property Type values. Add counts by confidence and by source, as in foundations §6.
- **Normalisation**:
  - Phones go to E.164-style `+<cc>…`. `norm_phone` drops extensions, rejects lengths outside 8–15 digits, and rejects repeated-digit junk.
  - Emails are lowercased, `mailto:` is stripped, and the address is regex-checked.
  - Websites drop social, OTA and Google links (Facebook, Booking, Airbnb, VRBO, TripAdvisor…) and `?utm` tails.
- If Excel has the output open, `save()` prints a warning and skips the write. Close the file and rerun.

## Lessons and pitfalls

- **Agencies and managers.** The country runs dropped agencies (`AGENCY_RE`, `is_business`, the shared-contact rule). The new-companies run **kept property managers** and let them share email or phone, counting those rows in Stats instead. Ask every time.
- **The new-companies run's decisions** (from memory):
  - Keep rows from a PDF that have no contact details if they have an owner name.
  - Put associations on their own sheet.
  - Keep one row per property, not per company.
  - Verify each row against both its source and the company's website.
- **Where outputs go.** Write only where the user says. The new-companies outputs go only to `Homestay\New companies scrape\`, never to `output\`.
- Filter listings by status (active, unexpired) at the source when possible, e.g. ArcGIS `WHERE` or Socrata `$where`. Record "rows in layer" alongside "rows kept by filter".
- Sample `--limit` with `random.Random(42)` so pilots are reproducible.
- Excel can't open CSVs with accents correctly unless they are written as `utf-8-sig`.

## Handover

Report:
- Contacts delivered by country and by source.
- Fill rates for each contact field, and the confidence mix.
- Duplicates merged, and removals by reason.
- Associations count, if there is that sheet.
- Sources that failed or were blocked.
- The exact command to rerun or extend.
