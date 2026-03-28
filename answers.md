#Task-1 --Classify and Handle PII Fields
1. full_name
Type: Direct PII
Action:  Drop
Why: Directly identifies an individual. Not needed for analysis in most cases.

2. email
Type: Direct PII
Action:  Mask or Drop
Why: Uniquely identifies a person.
Mask if partial identification is needed (e.g., a***@gmail.com)
Otherwise, drop for maximum privacy.

 3. date_of_birth
Type: Indirect PII
Action: Pseudonymize / Generalize
Why: Can identify individuals when combined with other data.
Convert to age or age group (e.g., 20–30).

 4. zip_code
Type: Indirect PII
Action:  Mask / Generalize
Why: Can narrow down location significantly.
Use partial ZIP (e.g., first 3 digits) or region instead.

 5. job_title
Type: Indirect PII
Action:  Keep or Generalize
Why: Usually not identifying alone, but may be in small datasets.
Can group into categories (e.g., “Software Engineer” → “IT Professional”).

 6. diagnosis_notes
Type: Sensitive Personal Data (Indirect PII + Sensitive)
Action: Mask / Pseudonymize / Redact
Why: Contains health information (highly sensitive).
Remove names or identifiers inside text
Keep only necessary medical insights if required


Task-2 --Audit the API Script for Ethical Compliance :

Issue 1: Hardcoded API Key (Security + Misuse Risk)
Problem
API_KEY = "free_tier_key_abc123"
Exposes the API key in source code (especially risky if pushed to GitHub).
Violates security best practices and often API provider policies.
Others can steal and misuse the key → leading to quota exhaustion or legal issues.

Fix:
```python
import os
import requests

API_URL = "https://healthstats-api.example.com/records"
API_KEY = os.getenv("API_KEY")  # Secure retrieval

records = []
for page in range(1, 101):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    data = response.json()
    records.extend(data["results"]) 
```

Issue 2: Bulk Data Collection & Permanent Storage (TOS Violation) 
Problem
for page in range(1, 101):
save_to_database(records)
Collecting large volumes (100 pages) without checking API rate limits or usage terms.
“Free tier” APIs usually restrict:
Number of requests
Data storage duration
Redistribution of data
Storing data permanently may violate:
API licensing terms
Data privacy regulations (especially health-related data)

Fix 1: Respect Rate Limits + Add Delay
```python
import time

 for page in range(1, 101):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    
    if response.status_code != 200:
        break  # Stop if API fails
    
    data = response.json()
    records.extend(data.get("results", []))
    
    time.sleep(1)  # Respect API rate limits
```

Fix 2: Limit Storage (Minimize Data Retention)
```python
Instead of storing everything permanently:

# Store only required fields and avoid raw permanent storage
filtered_records = [
    {
        "age_group": r.get("age_group"),
        "region": r.get("region"),
        "summary": r.get("summary")
    }
    for r in records
]

save_to_database(filtered_records)
```