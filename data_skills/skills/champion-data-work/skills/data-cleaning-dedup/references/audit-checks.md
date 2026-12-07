# Pre-import workbook audit: check catalogue

This catalogue comes from the ESS employee-master audits:
- `ESS\ESS\Excel auditing\NON CIPL MT-2026 (corrected).xlsx`: an `Issues` column on `Sheet1`, and a `Change Log` sheet with 1,940 rows.
- `ESS\ESS\CIPL excel\CIPL-import-errors.md`

Severity: `error` blocks the import or corrupts data; `warn` needs a human to confirm; `info` is a cosmetic fix applied automatically.

**Output, one row per finding:** `row, key (Emp Code), column (letter + header), value (masked if it is an ID), check, severity, suggested_fix`.

**Auto-fixes go to the Change Log as** `Row, Emp Code, Name, Column, Old value, New value, Why`.

## Structure
| Check | Severity | Detect | Suggested fix |
|---|---|---|---|
| Duplicate or ambiguous headers (`DOB` used twice, `.1` suffixes) | error | Header names repeat after pandas dedup | Rename (`Father DOB`, `Mother DOB`); map by position in the importer |
| Unlabelled column (`s`, `Unnamed: n`) | warn | Header empty or a single character | Delete it or give it a header |
| Row shifted by N columns | error | ID-format checks fail together, e.g. Aadhaar-shaped value in the PAN column and PAN-shaped value in the UAN column | Realign the row (log "realigned: row was 1 column to the right from <col>"), **unless** the sheet already has a hand-made Change Log |
| Duplicate key column (two Emp Code columns) | warn | Two columns match the code regex | Choose the authoritative one; log which ("follows joining order") |
| Value in the wrong column (branch name in Bank Name) | warn | Cross-field lookup (bank derived from IFSC) | Move it and derive the correct value |

## Formulas
| Check | Severity | Detect | Suggested fix |
|---|---|---|---|
| `=TODAY()` or `=NOW()` in a data column | error | `openpyxl.load_workbook(data_only=False)`; a cell's `.data_type == 'f'` | Enter real values or leave blank; also flag dependent columns (`=(I-H)/365`) |
| Any formula in a column the importer reads as a value | warn | same | Paste as values |

## Dates
| Check | Severity | Suggested fix |
|---|---|---|
| Text date (`01/01/1973`) | info | Convert to a real date (dd/mm/yyyy) |
| Age entered instead of a date ("age (55) entered instead of a date") | error | Ask for the real DOB |
| Unreadable date / no year (`17-Feb`, `08th May`) | warn | Real date with a year, or blank |
| Word in a date column (`Late`) | info | Blank it (deceased) |
| Implausible birth date (future, age under 16 or over 100) | error | Re-check against documents |
| Date of Confirmation before Date of Joining | error | Correct one of the two |
| Required date missing (DOJ) | error | Fill it |

## Identifiers (India)
| Check | Rule | Severity |
|---|---|---|
| Aadhaar format | 12 digits, first digit 2–9, after removing spaces and stray `'` | error |
| Aadhaar checksum | Verhoeff checksum must pass (4 failed in CIPL) | error |
| Aadhaar duplicate | Same Aadhaar on two employees | error |
| PAN | `^[A-Z]{5}[0-9]{4}[A-Z]$` (upper-case it and remove spaces first) | error |
| IFSC | `^[A-Z]{4}0[A-Z0-9]{6}$` ("must be 4 letters + 0 + 6 characters") | error |
| Bank name vs IFSC | Derive the bank from the IFSC prefix and write it in one form | info |
| UAN | 12 digits | warn |
| DL / Voter ID / Passport | Each value matches its own format, not a neighbour's ("ID numbers in DL/Voter/Passport columns do not match their formats") | warn |

## Contact
| Check | Severity | Suggested fix |
|---|---|---|
| Mobile not 10 digits ("897135138 is 9 digits, not 10") | error | Correct it |
| Required contact missing (emergency number) | warn | Fill it |
| Emergency name, relationship and number crammed into one cell | info | Split into their own columns |
| Official email not on the company domain (`@championsmail.com`; also `@ampliz.com` / `@lakeb2b.com` for sister brands) | warn | Confirm the login email |
| Official email is a personal mailbox (gmail, yahoo…) | warn | Confirm |
| Email domain typo, or not lower case | info | Fix and log it |
| LinkedIn handle instead of URL | info | Write the full profile URL |

## Consistency
| Check | Severity |
|---|---|
| Blood group with no +/− ("Blood group 'B' has no +/- sign") | warn |
| Gender / marital status / relationship / shift not in the vocabulary | info (normalise) / warn (if unknown) |
| Office timings mix 24-hour and AM/PM ("10:00 AM - 19:30 PM") | warn |
| Experience in mixed formats ("12.3", "3 years 4 Months") | info |
| Manager name matches no employee in the name column | error |
| Father name equals the employee name | warn |
| Name as per bank differs from the employee name | warn |
| Placeholders written several ways (`-`, `NA`, `No`) | info |
| Text case / spelling variants | info |

## Completeness
Missing Date of Joining, Aadhaar, personal bank account, IFSC, emergency contact or addresses, or "all details from <col> onward are blank": `warn` (`error` if the importer requires the field).

## Importer interaction (reported separately, not as sheet fixes)
Note where the target importer would mis-handle the sheet even after it is cleaned. Examples from CIPL-import-errors.md §B:
- it ignores headers it can't map;
- its auto-repair damages hand-corrected rows;
- in fill-only-empty mode it won't apply corrections to existing records;
- some columns have no target field.

List these under a separate "Importer" heading in the handover. Never run SQL or scripts against production; use local dry runs only.
