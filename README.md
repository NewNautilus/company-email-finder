[Company Email Finder](https://apify.com/nexgendata/company-email-finder?fpr=data)

## What does Company Email Finder do?

Company Email Finder discovers business email addresses and contact information for companies. It scrapes company websites, about pages, and contact pages to find verified email addresses.

## Why use Company Email Finder?

Finding the right contact email is the bottleneck in outbound sales. This tool automates email discovery, delivering verified business contacts for your prospecting workflows.

## Use cases

- **Sales Prospecting**: Find contact emails for target companies
- **PR Outreach**: Discover media contacts and press emails
- **Partnership Development**: Find business development contacts
- **Recruiting**: Locate HR and hiring manager emails
- **Link Building**: Find webmaster and content team emails for SEO outreach

## Input parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `domain` | String | Company domain (e.g., "example.com") |
| `companyName` | String | Company name for search |

## Pricing

Pay-Per-Event pricing: $5.00 per 1,000 results. Platform fee: $0.005 per start.

---

 

## 💻 Code Example — Python

```
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("nexgendata/company-email-finder").call(run_input={
    # Fill in the input shape from the actor's input_schema
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## 🌐 Code Example — cURL

```
curl -X POST "https://api.apify.com/v2/acts/nexgendata~company-email-finder/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ /* input schema */ }'
```

## ❓ FAQ

**Q: How do I get started?**
Sign up at [apify.com](https://www.apify.com/?fpr=2ayu9b), grab your API token from Settings → Integrations, and run the actor via the Apify console, API, Python SDK, or any integration (Zapier, Make.com, n8n).

**Q: What's the typical cost per run?**
See the pricing section below. Most runs finish under $0.10 for typical batches.

**Q: Is this actor maintained?**
Yes. NexGenData maintains 165+ Apify actors and ships updates regularly. Bug reports via the Apify console issues tab get responses within 24 hours.

**Q: Can I use the output commercially?**
Yes — you own the output data. Check the target site's Terms of Service for any usage restrictions on the scraped content itself.

**Q: How do I handle rate limits?**
Apify manages concurrency and retries automatically. For very large batches (10K+ items), run multiple smaller jobs in parallel instead of one mega-job for better reliability.

## 💰 Pricing

Pay-per-event pricing — you only pay for what you actually extract.

- **Actor Start:** $0.0001
- **result:** $0.0100

## 🔗 Related NexGenData Actors

- [Google Maps Lead Scraper](https://apify.com/nexgendata/google-maps-scraper?fpr=2ayu9b)
- [Lead List Enricher](https://apify.com/nexgendata/lead-list-enricher?fpr=2ayu9b)
- [Hiring Signal Detector](https://apify.com/nexgendata/hiring-signal-detector?fpr=2ayu9b)

## 🚀 Apify Affiliate Program

New to Apify? Sign up with our [referral link](https://www.apify.com/?fpr=2ayu9b) — you get free platform credits on signup, and you help fund the maintenance of this actor fleet.

## 📚 More From NexGenData

Explore the full catalog, tutorials, Gumroad data packs, and newsletter at **[thenextgennexus.com](https://thenextgennexus.com)** — the brand home for everything we ship.

- 📖 Tutorials & how-to guides
- 🗂️ Full actor catalog with usage examples
- 📦 Gumroad data packs (one-time purchases)
- 📬 Newsletter — monthly drops of new actors and revenue experiments

---

*Built and maintained by [NexGenData](https://apify.com/nexgendata?fpr=2ayu9b) — 165+ actors covering scraping, enrichment, MCP servers, and automation.*
🏠 Home: [thenextgennexus.com](https://thenextgennexus.com)