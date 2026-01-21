# Lead Gen APIs Uncensored

<div align="center">

**The real guide to finding emails, contacts, and company data.**

![APIs](https://img.shields.io/badge/APIs-35+-blue?style=for-the-badge)
![Type](https://img.shields.io/badge/Type-B2B%20Lead%20Gen-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Production%20Tested-brightgreen?style=for-the-badge)

</div>

---

No bullshit. No affiliate links. Just the tools that actually work for finding leads, emails, and contact data.

**What's in here:**
- Email finder APIs (with accuracy comparisons)
- Company enrichment tools
- Contact databases
- Domain-to-employee pipelines
- Free alternatives to expensive tools
- The stuff they don't tell you

---

## Table of Contents

- [Email Finders](#email-finders)
- [Email Verification](#email-verification)
- [Company Data](#company-data)
- [Contact Enrichment](#contact-enrichment)
- [Phone Numbers](#phone-numbers)
- [LinkedIn Scrapers](#linkedin-scrapers)
- [Waterfall Strategy](#waterfall-strategy)
- [Free Alternatives](#free-alternatives)
- [The Real Talk](#the-real-talk)

---

## Email Finders

### The Big Players

| Tool | Price | Accuracy | Best For |
|------|-------|----------|----------|
| Hunter.io | $0-499/mo | 70-80% | Domain search |
| Apollo.io | $0-99/mo | 75-85% | Full prospecting |
| Clearbit | $99-999/mo | 80-90% | Enterprise |
| ZoomInfo | $15k+/yr | 85-95% | Enterprise |
| Lusha | $29-99/mo | 75-85% | Quick lookups |
| RocketReach | $39-249/mo | 70-80% | Bulk search |

---

### Hunter.io

**Best for:** Finding emails by domain

```python
import requests

api_key = "YOUR_HUNTER_API_KEY"

# Domain search - find all emails at a company
response = requests.get(
    "https://api.hunter.io/v2/domain-search",
    params={
        "domain": "stripe.com",
        "api_key": api_key
    }
)
emails = response.json()["data"]["emails"]
for email in emails:
    print(email["value"], email["confidence"])

# Email finder - find specific person's email
response = requests.get(
    "https://api.hunter.io/v2/email-finder",
    params={
        "domain": "stripe.com",
        "first_name": "Patrick",
        "last_name": "Collison",
        "api_key": api_key
    }
)
print(response.json()["data"]["email"])

# Email verifier
response = requests.get(
    "https://api.hunter.io/v2/email-verifier",
    params={
        "email": "patrick@stripe.com",
        "api_key": api_key
    }
)
print(response.json()["data"]["status"])  # valid, invalid, accept_all
```

**Pricing:**
- Free: 25 searches/mo
- Starter: $49/mo - 500 searches
- Growth: $149/mo - 5,000 searches
- Business: $499/mo - 50,000 searches

**Gotcha:** "Accept all" domains will show as valid but might bounce.

---

### Apollo.io

**Best for:** Full prospecting workflow (find + enrich + outreach)

```python
import requests

api_key = "YOUR_APOLLO_API_KEY"
headers = {
    "Content-Type": "application/json",
    "Cache-Control": "no-cache"
}

# Search for people
response = requests.post(
    "https://api.apollo.io/v1/mixed_people/search",
    headers=headers,
    json={
        "api_key": api_key,
        "q_organization_domains": "stripe.com",
        "page": 1,
        "per_page": 25
    }
)
people = response.json()["people"]
for person in people:
    print(person["name"], person["email"], person["title"])

# Enrich a person
response = requests.post(
    "https://api.apollo.io/v1/people/match",
    headers=headers,
    json={
        "api_key": api_key,
        "first_name": "Patrick",
        "last_name": "Collison",
        "organization_name": "Stripe"
    }
)
person = response.json()["person"]
print(person["email"], person["phone_numbers"])
```

**Pricing:**
- Free: 10,000 credits/mo (limited features)
- Basic: $49/mo - 24,000 credits/yr
- Professional: $99/mo - 60,000 credits/yr

**Best feature:** The free tier is actually usable for small-scale prospecting.

---

### Clearbit

**Best for:** Enterprise-grade enrichment

```python
import clearbit

clearbit.key = "YOUR_CLEARBIT_KEY"

# Find person by email
person = clearbit.Person.find(email="alex@clearbit.com", stream=True)
print(person["name"]["fullName"])
print(person["employment"]["title"])
print(person["employment"]["company"])

# Find company by domain
company = clearbit.Company.find(domain="clearbit.com", stream=True)
print(company["name"])
print(company["metrics"]["employees"])
print(company["category"]["industry"])

# Prospector - find people at a company
prospects = clearbit.Prospector.search(
    domain="clearbit.com",
    role="engineering",
    seniority="executive"
)
for prospect in prospects:
    print(prospect["name"], prospect["email"])
```

**Pricing:** Custom (starts ~$99/mo for startups)

**Reality:** Expensive but data quality is top tier.

---

### Snov.io

**Best for:** Budget-friendly alternative to Apollo

```python
import requests

# Get access token
auth_response = requests.post(
    "https://api.snov.io/v1/oauth/access_token",
    json={
        "grant_type": "client_credentials",
        "client_id": "YOUR_CLIENT_ID",
        "client_secret": "YOUR_CLIENT_SECRET"
    }
)
access_token = auth_response.json()["access_token"]

# Domain search
response = requests.post(
    "https://api.snov.io/v2/domain-emails-with-info",
    json={
        "access_token": access_token,
        "domain": "stripe.com",
        "type": "all",
        "limit": 100
    }
)
emails = response.json()["emails"]

# Email finder
response = requests.post(
    "https://api.snov.io/v1/get-emails-from-names",
    json={
        "access_token": access_token,
        "firstName": "Patrick",
        "lastName": "Collison",
        "domain": "stripe.com"
    }
)
```

**Pricing:**
- Free: 50 credits/mo
- Starter: $39/mo - 1,000 credits
- Pro: $99/mo - 5,000 credits

---

## Email Verification

Don't send to unverified emails. Bounce rates kill deliverability.

### Verification APIs Compared

| Tool | Price per 1k | Accuracy | Speed |
|------|--------------|----------|-------|
| ZeroBounce | $1.60 | 98%+ | Fast |
| NeverBounce | $3.00 | 97%+ | Fast |
| Hunter | $2.00 | 95%+ | Medium |
| Debounce | $1.00 | 96%+ | Fast |
| MillionVerifier | $0.50 | 94%+ | Slow |

---

### ZeroBounce

```python
import requests

api_key = "YOUR_ZEROBOUNCE_KEY"

# Single verification
response = requests.get(
    "https://api.zerobounce.net/v2/validate",
    params={
        "api_key": api_key,
        "email": "test@example.com"
    }
)
result = response.json()
print(result["status"])  # valid, invalid, catch-all, unknown
print(result["sub_status"])  # More detail

# Bulk verification
response = requests.post(
    "https://bulkapi.zerobounce.net/v2/sendfile",
    data={
        "api_key": api_key,
        "email_address_column": 1
    },
    files={"file": open("emails.csv", "rb")}
)
file_id = response.json()["file_id"]
```

---

### NeverBounce

```python
import requests

api_key = "YOUR_NEVERBOUNCE_KEY"

# Single verification
response = requests.post(
    "https://api.neverbounce.com/v4/single/check",
    json={
        "key": api_key,
        "email": "test@example.com"
    }
)
result = response.json()
print(result["result"])  # valid, invalid, disposable, catchall

# Bulk job
response = requests.post(
    "https://api.neverbounce.com/v4/jobs/create",
    json={
        "key": api_key,
        "input_location": "supplied",
        "input": [
            {"email": "test1@example.com"},
            {"email": "test2@example.com"}
        ],
        "auto_start": 1
    }
)
```

---

## Company Data

### Clearbit Company API

```python
import requests

api_key = "YOUR_CLEARBIT_KEY"

response = requests.get(
    "https://company.clearbit.com/v2/companies/find",
    params={"domain": "stripe.com"},
    auth=(api_key, "")
)
company = response.json()

print(f"Name: {company['name']}")
print(f"Industry: {company['category']['industry']}")
print(f"Employees: {company['metrics']['employees']}")
print(f"Revenue: {company['metrics']['estimatedAnnualRevenue']}")
print(f"Tech Stack: {company['tech']}")
```

---

### Crunchbase API

```python
import requests

api_key = "YOUR_CRUNCHBASE_KEY"

# Search companies
response = requests.get(
    "https://api.crunchbase.com/api/v4/searches/organizations",
    headers={"X-cb-user-key": api_key},
    json={
        "field_ids": ["name", "short_description", "num_employees_enum"],
        "query": [
            {"type": "predicate", "field_id": "location_identifiers", "operator_id": "includes", "values": ["san-francisco"]}
        ],
        "limit": 25
    }
)
```

**Pricing:** Starts at $99/mo

---

### BuiltWith

**Best for:** Finding what tech stack companies use

```python
import requests

api_key = "YOUR_BUILTWITH_KEY"

response = requests.get(
    f"https://api.builtwith.com/v20/api.json",
    params={
        "KEY": api_key,
        "LOOKUP": "stripe.com"
    }
)
tech = response.json()
# Returns: CMS, analytics, frameworks, hosting, etc.
```

**Use case:** Find all companies using Shopify, then sell them your service.

---

## Contact Enrichment

### Pipl

**Best for:** Finding personal info from minimal data

```python
import requests

api_key = "YOUR_PIPL_KEY"

response = requests.get(
    "https://api.pipl.com/search/",
    params={
        "key": api_key,
        "email": "john.smith@gmail.com"
    }
)
person = response.json()["person"]
print(person["names"])
print(person["phones"])
print(person["addresses"])
```

**Pricing:** Starts at $99/mo

---

### FullContact

```python
import requests

api_key = "YOUR_FULLCONTACT_KEY"

response = requests.post(
    "https://api.fullcontact.com/v3/person.enrich",
    headers={
        "Authorization": f"Bearer {api_key}"
    },
    json={
        "email": "test@example.com"
    }
)
person = response.json()
```

---

## Phone Numbers

### Cognism / Lusha / Seamless.AI

These are the main players for direct dial phone numbers. All are paid.

| Tool | Price | Phone Accuracy |
|------|-------|----------------|
| Cognism | $$$$ | 90%+ (Best for EU) |
| Lusha | $29-99/mo | 80-85% |
| Seamless.AI | $99+/mo | 75-85% |
| Apollo | $49+/mo | 70-80% |

**Reality:** Phone numbers are harder to find and verify than emails. Expect lower accuracy.

---

## LinkedIn Scrapers

### Proxycurl (Recommended)

```python
import requests

api_key = "YOUR_PROXYCURL_KEY"

# Person profile
response = requests.get(
    "https://nubela.co/proxycurl/api/v2/linkedin",
    headers={"Authorization": f"Bearer {api_key}"},
    params={"url": "https://linkedin.com/in/williamhgates"}
)
profile = response.json()
print(profile["full_name"])
print(profile["experiences"])
print(profile["education"])

# Company profile
response = requests.get(
    "https://nubela.co/proxycurl/api/linkedin/company",
    headers={"Authorization": f"Bearer {api_key}"},
    params={"url": "https://linkedin.com/company/microsoft"}
)

# Job listings
response = requests.get(
    "https://nubela.co/proxycurl/api/v2/linkedin/company/job",
    headers={"Authorization": f"Bearer {api_key}"},
    params={"url": "https://linkedin.com/company/microsoft"}
)
```

**Pricing:** $0.01-0.03 per profile

---

### Phantombuster

Pre-built "phantoms" for LinkedIn:
- LinkedIn Search Export
- LinkedIn Profile Scraper
- LinkedIn Network Booster
- Sales Navigator Search Export

**Pricing:** $59-399/mo

---

## Waterfall Strategy

Don't rely on one source. Use multiple APIs and merge results.

```python
import requests
from typing import Optional

def find_email_waterfall(
    first_name: str,
    last_name: str,
    domain: str
) -> Optional[str]:
    """Try multiple sources until we find an email"""

    # Try Hunter first (cheapest)
    email = try_hunter(first_name, last_name, domain)
    if email and email["confidence"] > 80:
        return email["email"]

    # Try Apollo
    email = try_apollo(first_name, last_name, domain)
    if email:
        return email

    # Try Snov.io
    email = try_snov(first_name, last_name, domain)
    if email:
        return email

    # Last resort: guess the pattern
    patterns = [
        f"{first_name}.{last_name}@{domain}",
        f"{first_name[0]}{last_name}@{domain}",
        f"{first_name}@{domain}",
    ]
    for pattern in patterns:
        if verify_email(pattern.lower()):
            return pattern.lower()

    return None

def try_hunter(first_name, last_name, domain):
    response = requests.get(
        "https://api.hunter.io/v2/email-finder",
        params={
            "domain": domain,
            "first_name": first_name,
            "last_name": last_name,
            "api_key": HUNTER_KEY
        }
    )
    data = response.json().get("data", {})
    if data.get("email"):
        return {"email": data["email"], "confidence": data.get("score", 0)}
    return None

# ... implement try_apollo, try_snov, verify_email
```

**Why waterfall?**
- Different APIs have different coverage
- No single source has everyone
- Verification catches bad data

---

## Free Alternatives

### Email Pattern Guessing

Most companies use predictable email patterns:

```python
def guess_email_patterns(first_name, last_name, domain):
    """Generate common email patterns"""
    f = first_name.lower()
    l = last_name.lower()
    fi = f[0]  # First initial
    li = l[0]  # Last initial

    patterns = [
        f"{f}.{l}@{domain}",      # john.smith@
        f"{f}{l}@{domain}",       # johnsmith@
        f"{fi}{l}@{domain}",      # jsmith@
        f"{f}_{l}@{domain}",      # john_smith@
        f"{f}@{domain}",          # john@
        f"{fi}.{l}@{domain}",     # j.smith@
        f"{l}.{f}@{domain}",      # smith.john@
        f"{l}{fi}@{domain}",      # smithj@
    ]
    return patterns
```

Then verify with a free tier email verifier.

---

### Google Dorking

```
site:linkedin.com/in "john smith" "stripe"
site:twitter.com "john smith" "stripe" email
"john smith" "@stripe.com"
```

---

### Hunter.io Free Tier

25 free searches/month. Use for the most important leads.

---

### Apollo.io Free Tier

10,000 credits/month. Actually usable for small operations.

---

## The Real Talk

### What Actually Works

1. **Apollo free tier** for prospecting (it's generous)
2. **Hunter** for domain-based email finding
3. **ZeroBounce** for verification (cheap, accurate)
4. **Proxycurl** for LinkedIn data
5. **Waterfall approach** for maximum coverage

### What's Overpriced

1. **ZoomInfo** - Unless you're enterprise, not worth it
2. **Cognism** - Great data but $$$
3. **Most "AI-powered" lead gen tools** - Just wrappers around these APIs

### Legal Stuff (CYA)

- GDPR: Need legitimate interest or consent for EU contacts
- CAN-SPAM: Must include unsubscribe, physical address
- CCPA: California has its own rules
- LinkedIn: Technically against TOS to scrape

**Reality:** Everyone does it. Don't be stupid about it. Don't spam.

---

## Want the Full System?

Join **The Agentic Advantage** - I'll show you how to build complete lead gen pipelines that find, verify, and reach prospects automatically.

[Join The Agentic Advantage](https://www.skool.com/ai-elite-9507/about?ref=67521860944147018da6145e3db6e51c)

---

## Contributing

Know a tool that should be here? Open a PR.

---

## License

MIT - Go make money.
