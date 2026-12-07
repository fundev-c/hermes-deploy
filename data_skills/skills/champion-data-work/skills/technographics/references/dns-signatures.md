# DNS evidence: signatures, confidence, measured limits

Source: `dns-evidence-prover\prover\fingerprints.py` (111 signatures), `probe.py`, `report.py`, `README.md`.

## Record types and what they evidence

| Record | Example match | Column |
|---|---|---|
| SPF `include:` | `spf.protection.outlook.com` → Microsoft 365 | HCM, HR & Workplace Software |
| SPF `include:` | `_spf.salesforce.com` → Salesforce | Front-End CRM Platforms |
| SPF `include:` | `myworkdayjobs.com` / `workday.com` → Workday | HCM, HR & Workplace Software |
| MX | `fortimail.com` → FortiMail | Networking & Edge Connectivity |
| NS | `azure-dns.com` → Azure DNS | Enterprise Cloud Ecosystems |

The prover's six columns are `Core ERP Systems`, `Front-End CRM Platforms`, `HCM, HR & Workplace Software`, `Server Infrastructure`, `Enterprise Cloud Ecosystems` and `Networking & Edge Connectivity`.

To add a signature, append `("pattern-in-record", "Vendor", "Product", COLUMN)` to `SPF_SIGNATURES`, `MX_SIGNATURES` or `NS_SIGNATURES`. Add anything that only weakly indicates the stack to `WEAK_PRODUCTS`.

## WEAK_PRODUCTS → always `low`, excluded from strict coverage

Twilio SendGrid, Mailgun, Mailjet, SparkPost, Postmark, Intuit Mailchimp, Atlassian Cloud, GoDaddy DNS, GoDaddy Email, Network Solutions DNS, Namecheap DNS, Tucows DNS, ImprovMX, Wix, Squarespace, Shopify.

`SMB_INDICATOR_PRODUCTS` (GoDaddy DNS/Email, Namecheap DNS, Wix, Squarespace, Network Solutions DNS) is a company-size hint. Report it as an SMB signal, not as stack.

## Measured coverage (5,000 domains sampled from the 510k list, strict)

| Column | Strict coverage |
|---|---|
| HCM, HR & Workplace | 54.9% (M365 42%, Google Workspace 13%) |
| Networking & Edge | 21.5% |
| Enterprise Cloud | 9.0% |
| Front-End CRM | 6.0% |
| Core ERP | 0.6% |
| Server Infrastructure | 0.0% |
| ≥1 evidenced cell | 64.4% of probed domains |

About half of all input rows get at least one hard-evidenced cell. Of the 510k list, ~21% of rows have no usable URL.

## Performance limits (reference machine)

| Concurrency | Timeout | Rate | Resolved | Evidence |
|---|---|---|---|---|
| 150 | 8s | 24/s | 93.8% | 68% |
| 400 | 8s | 28/s | 72.6% | 50.9% |
| 800 | 8s | 35/s | 0% | 0% |

- Keep the defaults (`--concurrency 150 --timeout 8`). The code warns above `SAFE_CONCURRENCY_CEILING = 250`.
- Two processes on one network give 29/s combined and lower quality. The bottleneck is shared egress.
- Only independent egress IPs or a local recursive resolver (`unbound`) actually help.
- Queries rotate across 12 public resolvers (Cloudflare, Google, Quad9, OpenDNS, Verisign, Control D).
