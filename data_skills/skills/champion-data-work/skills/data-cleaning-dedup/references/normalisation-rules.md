# Normalisation rules

Each rule has an ID. Write that ID into `<field>_rule`. Rules come from the existing code and outputs; any rule marked **(default)** is a sensible general rule that no Champion job has used yet.

## 1. Person last names (`LN-*`)

These rules are reconstructed from `ajay send\Lastname_correction_3m_merged.txt` (3,415,753 rows, columns `ID, lastname_original, lastname_cleaned, status, exclusion_reason`). Its status mix in the first 400k rows was about 72% unchanged, 27% changed and 1.5% excluded. The script that produced it is not in the repo.

### Changes (`status=changed`)

| Rule | What | Example |
|---|---|---|
| `LN-CASE` | All-upper or all-lower values become proper case | `KHENIFER` → `Khenifer`, `mbessa` → `Mbessa`, `DipMAP` → `Dipmap` |
| `LN-MC` | Capitalise after the Mc/Mac prefix | `Mchunga` → `McHunga`, `MCANIEL` → `McAniel` |
| `LN-INITIAL` | Drop a leading initial and its dot | `A.Rozzaq` → `Rozzaq` |
| `LN-HYPHEN-TRUNC` | A hyphenated name cut short by a fixed-width source field: keep the last part and put the original in parentheses | `Bokor-Ingram` → `Ingram (Bokor-Ingram)`, `Gonzalez-Cot` → `Cot (Gonzalez-Cot)` |
| `LN-HYPHEN-STUB` | The part after the hyphen is a 1–2 character stub: drop it | `Heidgerken-G` → `Heidgerken` |
| `LN-ASCII` | Fold diacritics to ASCII (only when the target needs ASCII) | `Schönmetzler` → `Schonmetzler` |
| `LN-SEP` | Separators such as `_` and trailing `.` become spaces | `Ddmeany_aol.` → `Ddmeany Aol` |

`LN-HYPHEN-TRUNC` is a convention specific to this client, so confirm it before reusing it. **(default)** For a hyphenated name that was not truncated, keep it whole (`Jones-Butler`).

### Exclusions (`status=excluded`, value blanked, `exclusion_reason` filled)

| Reason (use this exact text) | Examples |
|---|---|
| no vowels (acronym/keyboard mash) | `wrc`, `CDMP`, `(Wsd)` |
| contains digits | `Gomez1`, `capricalove5` |
| repeated characters | `Fff`, `Altaaaf`, `Loefffler` |
| initials only | `.V.M` |
| mojibake/lost characters | `?Khurana?`, `Rath?` |
| too short / not a name | `Fo)` |
| too short | `Y.S.P`, `Y.K.` |
| non-person word (business/role/placeholder) | `Space`, `(Ext)`, `dotloop)` |
| no letters | `(UST)`, `(HBO)` |
| keyboard mash | `randjsgradin`, `Msncmsrncapa` |
| special characters | `PO\CKPAS`, `Ice\|ton`, `A>M>U` |
| title/credential only | `Cdr`, `CISSP.`, `(BTech` |
| non-Latin script / symbols | `•gummadi`, `S£Lfish` |
| email/url | `Yahoo.Com`, `Class@comcas`, `Fuse.Net` |
| empty | `Ä.`, `Ôri` |
| particle only | `Von W`, `El-den` |

Known false positives in that output: `Dülk`, `Déat` tagged "initials only", and `Gréen`, `Grägg` tagged "too short / not a name". Diacritic stripping ran before the length and vowel checks. **(default)** Run validity checks on the folded string, but count accented vowels as vowels, and spot-check every reason.

## 2. Company names (`CN-*`)

| Rule | What | Source |
|---|---|---|
| `CN-CLEAN` | Unescape HTML, collapse whitespace, strip | `Homestay\common.clean` |
| `CN-TITLE` | Proper-case only if the whole name is upper or lower case; otherwise keep as given | `common.title` |
| `CN-KEY` | Match key only: NFKD → ASCII, lowercase, `[^a-z0-9]+` → space, join spaced single letters (`a b c` → `abc`), drop `LEGAL` tokens, expand `ABBREV` | `Companies_append\employees_pipeline.norm` |
| `CN-BUSINESS` | A "contact name" that looks like a business (legal form or agency word) is moved to Removed | `common.BUSINESS_RE`, `is_business` |

The `LEGAL` tokens include ltd, limited, llc, llp, lp, inc, corp, co, company, gmbh, mbh, ag, kg, sa, sas, sarl, srl, spa, sl, pvt, private, plc, ltda, bv, nv, ab, as, asa, aps, oy, kk, pte, pty, sdn, bhd, pt and cv, plus stop-words such as the/and/of/de/la/und. `GENERIC` words (group, holding, international, bank, university, city…) are not distinctive, so they can't be the match anchor.

## 3. Domains / websites (`WD-*`)

| Rule | What | Source |
|---|---|---|
| `WD-SCHEME` | Add `http://` to bare `www.x.com` / `x.com`; reject anything that isn't a URL | `common.norm_website` |
| `WD-EXCLUDE` | Social, booking and maps URLs (google, facebook, instagram, twitter, youtube, tripadvisor, booking.com, airbnb, vrbo, abritel, iubenda) are not a company website | `common.norm_website` |
| `WD-UTM` | Strip `?utm…` | `common.norm_website` |
| `WD-HOST` | Host key: strip scheme, path, port, dots and `www.`, then lowercase | `Tech_detect_2\scripts\dedupe_128k.clean_host` |
| `WD-REGDOM` | Registered domain via `tldextract.TLDExtract(suffix_list_urls=())` (offline) | `employees_pipeline.EXTRACT` |

## 4. Phones (`PH-*`)

`common.norm_phone(s, country)` uses the `COUNTRIES[country]` entries `cc`, `trunk` and `mobile`:

1. Strip `tel:` and `(0)`. Cut at an extension or separator (`ext`, `x`, `/`, `,`, `;`, ` or `, ` ou `, ` o `, ` - `).
2. Keep only digits and `+`. A leading `00` becomes `+`.
3. With no `+`: for NANP, drop a leading `1` from an 11-digit number. If the trunk is `0`, replace a leading `0` with `+cc`; otherwise prefix `+cc`.
4. Reject numbers with fewer than 8 or more than 15 digits, and numbers whose last 7 digits are all the same.

`PH-E164` covers the rule above. `PH-SPLIT` is `split_phones`: company phone = first landline, otherwise first mobile; direct phone = first mobile. **(default)** For Indian HR sheets, a mobile must be 10 digits starting 6–9 after stripping `+91` or a leading 0.

## 5. Emails (`EM-*`)

| Rule | What |
|---|---|
| `EM-LOWER` | Lowercase; strip `mailto:`, `?…` and trailing ` .,;` (`common.norm_email`) |
| `EM-VALID` | Must match `^[^@\s]+@[^@\s]+\.[a-z]{2,}$`, else blank and `excluded` |
| `EM-TYPO` | Fix the domain only from an explicit typo map (e.g. `gmial.com` → `gmail.com`), and log each fix. Evidence: the ESS change log "email domain typo". |
| `EM-SHARED` | The same email on 3 or more different records: move them to Removed ("Email shared by 3+ properties") |

## 6. Dates (`DT-*`)

| Rule | What |
|---|---|
| `DT-TEXT` | Text `dd/mm/yyyy`, `dd-mm-yyyy` or `14 May 2015` becomes a real date (ESS: "text date converted to a real date (dd/mm/yyyy)") |
| `DT-NOYEAR` | `17-Feb` or `08th May` has no year: blank it and flag it, never assume a year |
| `DT-AGE` | A cell holding a number such as `55` in a DOB column is an age entered instead of a date: blank it and flag it |
| `DT-WORD` | `Late`, `LATE` and similar words in a DOB column: blank them (deceased parent) |
| `DT-TODAY` | A `=TODAY()` formula is not data: blank it and flag it as an error |
| `DT-ORDER` | Confirmation date before joining date, or an implausible birth year: flag it |

## 7. Categorical consistency (`CAT-*`, from the ESS change log)

Map each column to one vocabulary and log every change:
- blood group (`A+`, `AB-`; a missing sign is flagged, not guessed);
- gender;
- marital status;
- relationship;
- mother tongue;
- shift name;
- office timings (`10:00 - 19:30`, 24-hour, no AM/PM);
- experience (`<years>.<months>`, or years as a decimal, one format per column);
- placeholders (`NA` or blank, one per column, as the client prefers).

The ESS run normalised a reporting manager to the employee's full name as written in the name column (`Sreedeep Surapaneni` → the exact sheet name).

## 8. Fixed-schema cleaning of scraped records (`FS-*`)

Taken from `clean_jobs.py`:
- **Fixed column order**: `OUTPUT_COLUMNS`, with `extrasaction="ignore"`.
- **An existing non-empty value always wins** (`prefer`).
- **Derived values** are added only when there is an explicit textual signal.
- **Skills lists** are de-duplicated case-insensitively.
- **Never compose** a qualification out of a generic type.
- Track a per-field `source` of `existing_column`, `derived_or_sidecar` or `abstain`, and use it as the `_source` value.
