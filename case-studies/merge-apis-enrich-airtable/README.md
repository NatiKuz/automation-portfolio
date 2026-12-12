# n8n automation: merge 2 APIs, enrich & load 2,000 records to Airtable

**n8n · REST APIs · Airtable · JavaScript**

![n8n automation: merge 2 APIs, enrich & load 2,000 records to Airtable](images/cover.png)

> 🧪 Demo project. I built it on test data to show how the workflow works.

---

## The problem

Two sources sent transactions with different field names and no country details, and the data had to land clean in one database.

## How it works

- n8n pulls 1,000 records from each REST API.
- A 242-country reference list is cleaned of duplicates.
- Each source is joined to the country list on a different key (country in one, country_code in the other).
- Both lists get one schema and are merged into 2,000 records.
- Records go to Airtable in batches, with waits to respect rate limits.

## The result

2,000 records merged and loaded with no manual prep.

---

## Screenshots

**The full pipeline: 2 APIs, country list, merges, batch loop to Airtable**

![The full pipeline: 2 APIs, country list, merges, batch loop to Airtable](images/screen-01.png)

**Source 1: 1,000 records from a REST API (API key hidden)**

![Source 1: 1,000 records from a REST API (API key hidden)](images/screen-02.png)

**Join source 1 with countries by country name**

![Join source 1 with countries by country name](images/screen-03.png)

**Join source 2 with countries by country code**

![Join source 2 with countries by country code](images/screen-04.png)

**Both lists merged: 2,000 records**

![Both lists merged: 2,000 records](images/screen-05.png)

**Batch loop that creates records in Airtable**

![Batch loop that creates records in Airtable](images/screen-06.png)

---

## Skills shown

n8n · API Integration · Airtable · ETL · Automated Workflow · Data Analysis

---

[← Back to portfolio](../../README.md)
