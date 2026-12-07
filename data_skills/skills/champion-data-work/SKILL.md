---
name: champion-data-work
description: Master router for all Champion B2B data jobs. Use whenever the user wants to work on a company/contact list or spreadsheet. That includes appending or enriching firmographics (employees, revenue), building a lead list from directories or open data, verifying or qualifying companies against a brief, detecting website tech stacks or DNS/MX vendors, scoring intent, classifying accounts by sector or size, enriching against a client brief (e.g. Lenovo), scraping jobs/careers pages or harvesting contacts, and cleaning, deduplicating, reconciling or auditing spreadsheets. Triggers include "append", "enrich", "scrape", "build a list", "verify these companies", "tech stack", "technographics", "MX records", "intent", "sector", "jobs data", "careers page", "dedupe", "clean names", "reconcile", "audit this sheet", "pilot run", "full run". It loads the shared foundations, then the matching job skill.
---

# Champion data work

## Always do first

1. Read `foundations.md` in this folder. It covers intake, staged rollout, checkpoints, rate limits, the output workbook, LLM rules, and the mandatory confidence + source columns on every output value.
2. Identify the job type(s) from the table below and read each matching `skills\<name>\SKILL.md` in full before planning or writing code.
3. Check the reference implementation that skill names. Reuse or adapt the existing script rather than writing a new one from scratch.

## Routing

| The user wants to… | Read |
|---|---|
| Add employees, revenue or other firmographics to an existing company list | `skills\firmographic-append\SKILL.md` |
| Build a new contact/company list from directories, tourism or association sites, open-data portals or PDFs | `skills\directory-list-builder\SKILL.md` |
| Check whether companies in a list meet a brief (does X, is Y, is not Z) and fill gaps in contact details | `skills\list-verification\SKILL.md` |
| Find what technology a company's website uses, or its email, DNS or hosting vendors | `skills\technographics\SKILL.md` |
| Score intent, classify sector or size, or enrich accounts against a client brief with rules, then an LLM, then a review queue | `skills\intent-scoring\SKILL.md` |
| Scrape job postings or careers pages, detect the ATS, track closed jobs, or harvest company email/phone | `skills\job-signal-scraper\SKILL.md` |
| Clean, normalise, deduplicate, merge, reconcile or audit spreadsheet data | `skills\data-cleaning-dedup\SKILL.md` |

## Chaining

Many requests span several job types. Run them in this order and carry the key column through every step:

```
directory-list-builder → list-verification → data-cleaning-dedup → firmographic-append / technographics → intent-scoring
```

Every step keeps its own `_confidence`/`_source` columns. Later steps never overwrite an earlier step's value without recording the new source, and they keep the old value in the evidence.

## If nothing matches

Use `foundations.md` alone, follow its staged rollout and the confidence/source rules, and tell the user this job type has no dedicated skill yet. Offer to add one under `skills\`.
