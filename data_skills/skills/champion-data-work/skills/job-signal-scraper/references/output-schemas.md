# Output schemas

## data_scraper090: 54 columns (`ajay repo\data_scraper090\job_scraper\config.py` `OUTPUT_COLUMNS`)

There is one row per job. Company-level columns repeat on every job row. A company with no jobs gets a single status row.

| Group | Columns |
|---|---|
| Identity | `company_name, country, website` |
| Email | `company_email, company_emails_all, email_is_role_based, email_source, email_confidence, email_evidence` |
| Phone | `company_phone, company_phones_all, phone_source, phone_confidence, phone_evidence` |
| Contact page | `contact_page_url` |
| Career page | `career_page_url, career_page_status, career_page_discovery_method` |
| Board | `job_board_vendor, job_board_account, job_board_url, job_board_type (ats/aggregator/niche_board), job_board_detection_method, job_boards_all` |
| Job | `job_title, job_category, job_location, posted_date, application_deadline, closed_date, job_status` |
| Extraction | `extraction_status, extraction_confidence, extraction_evidence, last_checked_at` |
| Requirements | `education_stream, education_type, education_qualification, years_of_experience_min, years_of_experience_max, seniority_level, employment_type, skills` |
| Text | `description_language, job_description, job_description_clean, job_url` |
| Salary | `salary_disclosed, salary, min_salary, max_salary, currency` |
| Run | `source, scraped_at` |

Status values:

| Column | Values |
|---|---|
| `job_status` | `Active`, `No Jobs Found`, `Career Page Found - Extraction Unsupported`, `Career Page Not Found`, `Unreachable`, `Error` |
| `extraction_status` | `Job Detail Extracted`, `Explicit No-Openings Evidence`, `Extraction Unsupported`, `Career Page Not Found`, `Website Unreachable`, `Processing Error` |

`--retry-failures` reprocesses rows with `Unreachable`, `Career Page Not Found`, `Career Page Found - Extraction Unsupported` and `Error`.

Adding a column means editing four places:
- `OUTPUT_COLUMNS` (config)
- `_COMPANY_LEVEL_COLUMNS` (pipeline)
- the `harvest_company_contacts` return dict
- `empty_contacts()`

A test checks that they agree. After any schema change, use a fresh output file.

## Cleaned schema (`ajay optimized\data_scraper090\job_data_cleaner\clean_jobs.py` `OUTPUT_COLUMNS`)

The README says 26 columns, but the code currently lists 28:

`company_name, country, website, career_page_url, status, job_title, job_category, job_location, posted_date, application_deadline, closed_date, job_status, education_stream, education_type, education_qualification, years_of_experience, seniority_level, employment_type, skills, description_language, job_description, job_url, salary_disclosed, salary, min_salary, max_salary, currency, source`

The row ID is the sha256 of `company_name | job_title | job_url`. This schema has no contact or confidence columns. If the client wants confidence, append `extraction_confidence` and the contact columns from the 54-column file, joined on company_name and website.

## job-harvester (`job-harvester\job-harvester\src\state.py` `COLUMNS`) → `out\job_postings.xlsx`

`Company, Total Openings, Job Title, Posted Date, Deleted/Closed Date, Education Stream, Education Type, Education Qualification, Years of Experience, Seniority Level, Employment Type, Skills, Job Description, Country, Job Status, Salary_USD, Min Salary USD, Max Salary USD, Source, Job URL, Location Flag`

These are the 16 extracted fields plus bookkeeping columns. Text is normalised to English and salaries are converted to USD. Only jobs in the entity's country are kept. Jobs with an unknown location are kept and flagged.

## million/main.py: 25 columns

`company_name, country, website, career_page_url, status, job_title, job_category, job_location, posted_date, application_deadline, closed_date, job_status, education_stream, education_type, education_qualification, years_of_experience, seniority_level, employment_type, skills, description_language, job_description, job_url, salary, min_salary, max_salary`

There are also `pipeline_career_urls.csv` and `pipeline_failed.csv` side outputs, and checkpoints go in `pipeline_checkpoints\`. The script keeps at most 20 jobs per company.
