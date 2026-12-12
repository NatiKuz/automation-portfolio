# n8n automation: geo enrichment with PostgreSQL & Wikipedia data

**n8n · PostgreSQL · MediaWiki API**

> 🔒 Client project under NDA. Client name, data and internal details are left out. The description is generalized, and I don't show screenshots of the real workflows.

| | |
|---|---|
| **My role** | Lead n8n automation engineer (part of the [B2B sales pipeline](../ai-b2b-sales-pipeline/README.md) project) |

---

## The problem

A client's company list had postcodes but no region, so companies could not be grouped or shown on a map by region.

## How it works

- Workflow 1 fills a PostgreSQL table with regions.
- Workflow 2 runs every week. It reads each region's Wikipedia page through the MediaWiki API, saves its postcodes, updates the map URL and logs the run.
- Workflow 3 reads the company list, filters it by country, finds each company's region by postcode and writes back the region and the map link.

## The result

Every company gets its region and a map link, and the reference data refreshes every week.

---

## Skills shown

n8n · PostgreSQL · Data Scraping · API Integration · Automated Workflow

---

[← Back to portfolio](../../README.md)
