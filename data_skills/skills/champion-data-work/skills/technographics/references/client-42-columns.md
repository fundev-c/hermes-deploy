# Client 42-column technology schema

Source of truth: `Tech_detect_2\scripts\client_columns_export.py` (`CLIENT_COLUMNS`, `WAPP_TO_CLIENT`). The list is also in `Tech_detect_2\tech-detect-again-main\client required columns.txt`.

## Columns (in this order)

```
ACCOUNTING_SW_MANUFACTURER, ANTIVIRUS_SW_MANUFACTURER, APPLICATION_SERVER_SW_MANUFACTURER,
BI_ANALYTICS, BUSINESS_INTEL_SW_MANUFACTURER, CLOUD_SW, CRM_SW_MANUFACTURER,
DATABASE_MANAGEMENT_SW_MANUFACTURER, DATAMANAGEMENT_SYSTEM, DESKTOP_VIRTUALIZATION_MANUFACTURER,
DOCUMENT_MANAGEMENT_SW_MANUFACTURER, E_COMMERCE_SW, EMAIL_MESSAGING_SW_MANUFACTURER,
ENTERPRISE_APPLICATION_SW, ERP_SW_MANUFACTURER, HARDWARE, HOSTING_SW, HR_SW, IT_MANAGEMENT_SW,
IT_SECURITY_SW, NETWORK_HW, NETWORK_PRINTER_MANUFACTURER, NETWORK_SW, OPERATING_SYSTEM_SW,
OS_MANUFACTURER, OS_MODEL, OTHER_TECHNOLOGIES_SW, PROGRAMMING_LANGUAGE_SW,
SERVER_VIRTUALIZATION_MANUFACTURER, STORAGE_SW, SUPPLY_CHAIN_SW_MANUFACTURER, WEBSERVER,
Server_HW_Manufacturer, Server_SW_Manufacturer, Server_HW_Series, Server_SW_Series,
DESKTOP_MANUFACTURER, DESKTOP_MANUFACTURER_BRAND, PC_MANUFACTURER, PC_MANUFACTURER_BRAND,
WORKSTATION_MANUFACTURER, WORKSTATION_MANUFACTURER_BRAND
```

## Routing rules (as implemented)

- **One column per detection.** Every detection goes to exactly one column, chosen by its primary Wappalyzer category via `WAPP_TO_CLIENT`. Curated-only names fall back to our canonical category. Where the client schema is finer than Wappalyzer, explicit name lists apply (application vs web servers, ERP, hardware management interfaces).
- **No-home categories.** Categories mapped to `None` (advertising, accessibility, affiliate, comments, etc.) go to `OTHER_TECHNOLOGIES_SW`.
- **`*_MANUFACTURER` columns** get the vendor name (`vendor(name)`). Other columns get the product name. Names are normalised through `ALIASES` first.
- **Derived columns:**
  - `OS_MODEL` holds the OS names and `OS_MANUFACTURER` their vendors.
  - `Server_SW_Manufacturer` holds the vendors of WEBSERVER plus application servers.
  - `Server_SW_Series` holds the first web server plus its version, parsed from the evidence.
  - `BUSINESS_INTEL_SW_MANUFACTURER` holds the vendors of BI_ANALYTICS.
- **Ordering.** Values in a cell are joined with ` | ` and sorted by confidence (`CONF_RANK`: high 0, medium 1, low 2), then by name.
- **Never guessed.** A homepage fetch cannot answer physical hardware, desktops, PCs, workstations, printers or antivirus, so those columns are **left empty**, not guessed.
- **DNS-evidenced columns.** EMAIL_MESSAGING_SW_MANUFACTURER, IT_SECURITY_SW (mail gateways such as Mimecast, Proofpoint, FortiMail), CRM_SW_MANUFACTURER and HR_SW (SPF senders) can be filled from the DNS prover. Tag those values `dns_*` in the confidence/source sheet.

## Related helpers (14k job, `Tech_detect_2\tech-detect-again-main\`)

- `classify_llm.py` uses the LLM, through OpenRouter, to classify technology names that have no column mapping. It caches answers in `classify_llm_cache.sqlite`, and it supports `--limit 200` (smoke test) and `--report-only`. **This classifies tech names into columns. It never invents techs for a company.**
- `fill_blanks_rules.py` is a rule set for unmapped tech → column.
- `dedupe_client_columns.py` builds a single-value-per-column variant of the export and writes `_changes` and `_distribution` audit CSVs.
- `tech_to_column.xlsx` is the tech-name → client-column mapping table.
